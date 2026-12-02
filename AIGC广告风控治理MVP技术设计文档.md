# AIGC 广告风控治理工具 技术设计文档

## 文档信息

- 文档版本：v2.0（对齐当前代码 + v2 改造目标态）
- 更新日期：2026-12-01
- 定位：本地单用户 Streamlit MVP，协同工作台

## 一、技术栈

- **语言/框架**：Python 3.11+、Streamlit（前端）、importlib（动态加载）
- **模型**：火山方舟豆包多模态（默认 `doubao-seed-2-1-pro-260915`），经 `requests` 调用，temperature=0 保证可复现
- **数据/计算**：pandas、pyarrow（parquet）、scikit-learn（指标）、本地 OCR
- **配置**：根目录 `llm_config.txt`，支持 `ARK_API_KEY` / `ARK_MODEL` 环境变量覆盖
- **存储**：全部为本地文件（JSON / Markdown / parquet / 图片），无数据库

## 二、总体架构

```
app.py                 Streamlit 前端：4 入口工具台 + 页面编排
core/
  config.py            全局路径与常量
  llm_client.py        多模态调用：重试、缓存、配额熔断与自动恢复
  base_harness.py      Harness 抽象基类：统一接口 + 离线降级
  parser.py            模型输出解析
  offline_audit.py     离线规则审核（OCR + 关键词 + 阈值）
  version_manager.py   提示词/Harness/发布单元版本管理
  harness_registry.py  Harness 注册与动态加载
  dynamic_dataset.py   动态数据集：revision、增量、changelog
  eval_engine.py       独立评测引擎：任意组合、缓存、三态
  prediction_cache.py  逐条预测缓存
  metrics.py           指标计算与发布门槛
  precheck.py          迭代前规则检验
  iteration.py         迭代主流程（v2 拆分，插入人工卡点）
versions/              版本资产（prompt.md / harness.py / manifest / meta）
data/                  数据集、评测结果、缓存、日志
固定回归测试集/         只读锚点集（360 / 150）
```

## 三、核心模块

### 1. 版本管理（双维度正交）

- 两个独立维度：**提示词版本**（`prompt.md`）与 **Harness 版本**（继承 `BaseHarness` 的 Python 类），各自单维度演进；
- 发布单元是某次 `(prompt, harness)` 的固化快照，`active_version.json` 指向当前线上版本；
- `harness_registry` 用 importlib 动态加载指定 Harness，子类自带全部规则与阈值，版本间完全隔离、可复现；
- `BaseHarness` 统一 `audit()` 接口，标准返回 `is_violation / risk_type / confidence / reason / fine_labels`，并在基类统一处理离线降级。

### 2. 动态数据集

- 数据集按 **revision** 单调递增，物理上只存一份；
- 三类样本：**anchor**（只读锚点，防回归）、**dynamic**（反馈评审后进入）、**holdout**（隔离，不参与评测，防泄漏）；
- 变更分三类，成本不同：
  - **Add**：仅新增样本需要调模型；
  - **Relabel / Delete**：不调模型，预测结果 `y_pred` 已存，用新真值重算指标，成本约 0；
- 所有变更写 append-only `changelog` 与 `label_versions`，支持审计与回滚；
- 反馈经评审采纳后默认进入隔离集，避免"触发迭代的 case 又进评测集"的开卷考试。

### 3. 评测引擎（与训练解耦）

- 评测对象 = `EvalObject = (prompt_version, harness_version)`，`combo_key = "<pv>__<hv>"`，支持任意组合；
- `load_combo_harness` 动态加载 Harness 并显式注入指定 prompt，真值不参与缓存有效性判断；
- 逐条预测按（组合, 模式, 样本）缓存，分目录存 `eval_cache / eval_result / eval_archives`；
- 范围 `subset`（60 条快速子集）/ `full`；模式 `online` / `offline`；
- 结果三态：**none（未评测）/ stale（数据集已变更，需刷新）/ fresh（最新）**；
- 数据变更后**不自动回扫**，只标 stale，由用户手动点刷新，按钮给出成本预估。

### 4. 离线降级与熔断

- LLM 失败或配额耗尽时，基类统一降级到 `offline_audit`（OCR + 关键词 + 阈值），保证功能不中断；
- 降级放在基类而非 LLM 层，保证每个版本在自己的规则下被一致评测、跨版本可比；
- 客户端配额熔断避免空耗重试，冷却期后自动探测恢复；
- 在线评测强制不允许降级，整批口径一致，结果可复现。

### 5. 发布门槛

- 小样本口径（默认）：放弃不可测的"误伤率上涨 ≤0.5%"，改用可判定规则——目标 badcase 修复、**FP 条数不增加、FN 条数不增加、召回不降**；
- 正常样本 ≥200 时切大样本口径，恢复百分比阈值并要求准确率不降；
- 发布前置：该组合在当前 revision 为 **fresh** 且通过门槛，否则不允许发布。

## 四、v2 新增机制

### 1. Manifest 只读流程图

- 每个 Harness 版本声明 `flow_manifest.json`（有序步骤节点，含 rule/memory/llm/agent/confirm/fallback 等类型）；
- 生成 Harness 时同步产出 manifest，缺 manifest 视为生成不完整；
- 前端按 manifest 用 graphviz 渲染只读流程图，标注 revision 与"以代码为准"，**不展示 Harness 源码、不提供编辑**。

### 2. 人工决策卡点

- `iteration.py` 由一条龙拆为：precheck → 复现 → 归因 → **人工卡点（暂停）** → 生成 → 廉价校验；
- 三按钮：① 按机器建议（主按钮）② 改另一维度（带必填人工补充框）③ 存档不迭代；
- 人工补充文本直接拼入生成上下文，**不引入子 agent、不做意图识别**；
- 机器归因与人工选择不一致时留痕，用于校准归因。

### 3. 存档去重

- 存档库以"图片内容指纹 + 文案指纹"为键，记录真值、模型结果、原因、版本、时间；
- 相同图片再进检测/训练时先查存档，命中直接返回，不调模型；
- 与评测缓存分离：缓存服务跑分，存档服务人工判定 case 的复用。

## 五、关键数据流

**检测**：上传图文 → 加载 active Harness → 在线判定（失败则离线兜底）→ 结构化结果。

**迭代**：badcase 标注 → precheck 确认真问题 → 复现 → 归因 → 人工选择方向（+补充）→ 生成 prompt/harness + manifest → 廉价校验 → 待评测；评测在独立入口按需触发，通过 fresh 门槛后人工发布。

## 六、设计取舍

- **文件存储而非数据库**：MVP 规模下零依赖、可直接查看与打包；
- **只读流程图而非可拖拽画布**：自由代码无法可靠反向渲染成规范节点，单向渲染保证图与代码一致；
- **手动刷新而非自动回扫**：把评测成本与时机交给人，避免无效调用；
- **条数门槛而非百分比阈值**：小样本下百分比阈值物理不可测，条数规则可判定。
