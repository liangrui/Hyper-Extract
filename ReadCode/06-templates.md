# 06 · Templates 篇：6 域模板库与设计指南

> 一句话定位：HyperExtract 模板库是一组声明式 YAML 配方，覆盖 6 大垂直域 × 8 种 AutoType，将"抽取什么、如何抽取、如何标识、如何展示"四件事在一处声明完毕。

## 一、概述（总）

HyperExtract 在 [hyperextract/templates/presets/](file:///workspace/hyperextract/templates/presets) 下内置 **37 个预设模板**，分布在 6 个垂直域目录中：`general`（12）/ `finance`（5）/ `industry`（5）/ `legal`（5）/ `medicine`（5）/ `tcm`（5）。其中 `general/` 下包含 8 个 `base_*` 模板，分别对应 8 种 AutoType 的基线参考实现——它们既是最小可用样例，也是垂直域模板改造的起点。

模板本质上是一份**声明式配方**，由五大块组成：`output`（schema 定义"是什么"）、`guideline`（指导 LLM"如何做好"）、`options`（抽取策略开关）、`identifiers`（实体/关系的唯一标识与成员映射）、`display`（节点/边标签模板）。这五块共同决定了一次抽取任务的输入提示、输出校验与最终可视化。

下图展示 6 域与 8 AutoType 的覆盖关系。`general/base_*` 全覆盖 8 种类型；其余 5 个垂直域各有侧重——finance 偏 model/temporal_graph/graph/set，medicine/tcm 偏 hypergraph/graph，industry/legal 偏 graph/hypergraph/temporal_graph/list/set。

```mermaid
graph LR
    subgraph 域["6 大域"]
        general["general<br/>(8 base_* + 4 领域)"]
        finance["finance (5)"]
        industry["industry (5)"]
        legal["legal (5)"]
        medicine["medicine (5)"]
        tcm["tcm (5)"]
    end
    subgraph 类型["8 AutoType"]
        model["model"]
        list["list"]
        set["set"]
        graph["graph"]
        hyper["hypergraph"]
        tg["temporal_graph"]
        sg["spatial_graph"]
        stg["spatio_temporal_graph"]
    end
    general -.全类型基线.-> model & list & set & graph & hyper & tg & sg & stg
    finance --> model & tg & graph & set
    medicine --> hyper & graph & tg & model
    tcm --> hyper & graph & model
    industry --> graph
    legal --> hyper & tg & graph & list & set
```

## 二、六大域模板清单（分）

| 域 | 数量 | 模板 | 代表模板 |
|---|---|---|---|
| general | 12 | base_model / base_list / base_set / base_graph / base_hypergraph / base_temporal_graph / base_spatial_graph / base_spatio_temporal_graph / biography_graph / concept_graph / doc_structure / workflow_graph | base_graph（8 AutoType 规范基线） |
| finance | 5 | earnings_summary (model) / sentiment_model (model) / event_timeline (temporal_graph) / ownership_graph (graph) / risk_factor_set (set) | earnings_summary（财报会议关键指标） |
| medicine | 5 | treatment_map (hypergraph) / drug_interaction (graph) / anatomy_graph (graph) / hospital_timeline (temporal_graph) / discharge_instruction (model) | treatment_map（诊断-治疗-结果映射） |
| tcm | 5 | formula_composition (hypergraph) / syndrome_reasoning (hypergraph) / meridian_graph (graph) / herb_property (model) / herb_relation (graph) | formula_composition（君臣佐使方剂组成） |
| industry | 5 | operation_flow (graph) / safety_control (graph) / failure_case (graph) / equipment_topology (graph) / emergency_response (graph) | equipment_topology（设备层级） |
| legal | 5 | contract_obligation (hypergraph) / case_fact_timeline (temporal_graph) / case_citation (graph) / compliance_list (list) / defined_term_set (set) | contract_obligation（合同义务多方关系） |

每个域各司其职：general 提供"什么都能抽"的最小基线与若干通用业务模板；finance 偏重财务数据与事件时间线；medicine/tcm 用 hypergraph 表达"多方参与的临床决策或方剂配伍"；industry 几乎全是 graph（设备-危险源-控制结构天然二元）；legal 同时需要 hypergraph（合同多方）、temporal_graph（案件事实时序）、list/set（合规清单与术语集）。

## 三、模板 YAML 完整结构剖析（分）

以 [base_graph.yaml](file:///workspace/hyperextract/templates/presets/general/base_graph.yaml) 为例逐段剖析。该文件是 `graph` 类型的规范参考，结构最完整。

**元信息层**：`language: [zh, en]` 声明模板支持中英双语言；`name`/`type`/`tags`/`description` 描述模板自身——`description` 是 `{zh, en}` 字典，必须两种语言都写。`type` 取值限定为 8 种 AutoType 之一（见 [schemas/base.py](file:///workspace/hyperextract/utils/template_engine/parsers/schemas/base.py) 中的 `VALID_AUTOTYPES`）。

**output 层**：包含 `description` 与 `entities`/`relations` 两个子结构。每个子结构有 `description` 与 `fields[]`，每个 field 有 `name`/`type`/`description`/`required` 四个属性。`description` 可以是字符串也可以是 `{zh, en}` 字典，base_graph 中所有 description 都用字典形式以保证多语言纯净。

**guideline 层**：包含 `target`（角色设定）+ `rules_for_entities`（实体抽取规则）+ `rules_for_relations`（关系抽取规则）。三者都是 `{zh, en}` 双语言；rules 是字符串列表，每条规则一句话。

**identifiers 层**：`entity_id: name` 表示用实体的 name 字段做唯一标识；`relation_id: '{source}|{type}|{target}'` 是模板字符串，运行时用关系字段值替换占位符得到边的唯一 ID；`relation_members: {source: source, target: target}` 声明哪些字段参与构成边的成员。

**options 层**：`extraction_mode: two_stage` 表示先抽实体再抽关系（两阶段策略），是图类型的默认值。

**display 层**：`entity_label: '{name} ({type})'` 与 `relation_label: '{type}'` 用模板字符串渲染节点/边的展示标签，引用字段名作占位符。

下图将上述结构分解为树状：

```mermaid
graph TD
    root["base_graph.yaml"]
    root --> language["language: [zh, en]"]
    root --> meta["元信息<br/>name / type / tags / description{zh,en}"]
    root --> output["output"]
    output --> out_desc["description{zh,en}"]
    output --> entities["entities"]
    entities --> ent_desc["description{zh,en}"]
    entities --> ent_fields["fields[]<br/>name/type/description{zh,en}/required"]
    output --> relations["relations"]
    relations --> rel_fields["fields[]<br/>source/target/type/description"]
    root --> guideline["guideline"]
    guideline --> target["target{zh,en}"]
    guideline --> rfe["rules_for_entities{zh,en}[]"]
    guideline --> rfr["rules_for_relations{zh,en}[]"]
    root --> identifiers["identifiers<br/>entity_id / relation_id{模板} / relation_members"]
    root --> options["options<br/>extraction_mode: two_stage"]
    root --> display["display<br/>entity_label{模板} / relation_label{模板}"]
```

## 四、字段类型映射（分）

YAML 中 `type` 只允许 5 个值：`str`/`int`/`float`/`bool`/`list`（见 [schemas/base.py](file:///workspace/hyperextract/utils/template_engine/parsers/schemas/base.py) 中的 `VALID_FIELD_TYPES`）。这些字符串在运行时由 [parsers/output.py](file:///workspace/hyperextract/utils/template_engine/parsers/output.py) 中的 `TYPE_MAPPING` 字典映射为 Python 类型：

```python
TYPE_MAPPING = {
    "str": str,
    "int": int,
    "float": float,
    "bool": bool,
    "list": List[str],
}
```

`FieldSchema`（[schemas/base.py](file:///workspace/hyperextract/utils/template_engine/parsers/schemas/base.py)）是字段元信息的 Pydantic 模型，包含 `name`/`type`/`description`/`required`/`default` 五个字段。在 `build_naive_schema` 中，每个 `FieldSchema` 被转换为 Pydantic 字段：必填字段直接用 `base_type`，非必填字段包装为 `Optional[base_type]` 并设 `default=None`，从而保证 LLM 返回 `null` 时仍能通过校验。

下图展示从 YAML 类型到 Python 类型再到 Pydantic 字段的映射链：

```mermaid
graph LR
    yaml["YAML field.type"] -->|"str"| py1["str"]
    yaml -->|"int"| py2["int"]
    yaml -->|"float"| py3["float"]
    yaml -->|"bool"| py4["bool"]
    yaml -->|"list"| py5["List[str]"]
    py1 & py2 & py3 & py4 & py5 --> fs["FieldSchema<br/>name/type/description/required/default"]
    fs -->|"required=True"| pf1["field: T = Field(...)"]
    fs -->|"required=False"| pf2["field: Optional[T] = Field(default=None)"]
    pf1 & pf2 --> model["create_model<br/>动态 Pydantic 模型"]
```

## 五、类型决策树（分）

[DESIGN_GUIDE_zh.md](file:///workspace/hyperextract/templates/DESIGN_GUIDE_zh.md) 给出一份类型选择决策树，核心是先判断"是否需要建模关系"，再向下细分：

```mermaid
graph TD
    q1{"需要建模关系吗?"}
    q1 -->|否| rec["记录类型"]
    q1 -->|是| graph["图类型"]
    rec --> q2{"单对象?"}
    q2 -->|是| model["model"]
    q2 -->|否| q3{"顺序重要?"}
    q3 -->|是| list["list"]
    q3 -->|否| set["set"]
    graph --> q4{"二元 A→B?"}
    q4 -->|是| q5{"需要时间/空间?"}
    q4 -->|否| hyper["hypergraph<br/>(simple 或 nested)"]
    q5 -->|仅时间| tg["temporal_graph"]
    q5 -->|仅空间| sg["spatial_graph"]
    q5 -->|时空| stg["spatio_temporal_graph"]
    q5 -->|都不需要| g2["graph"]
```

决策树的关键判据：单对象→`model`；有序→`list`；去重→`set`；二元关系→`graph`；多元关系→`hypergraph`；关系上挂时间→`temporal_graph`；挂位置→`spatial_graph`；两者都挂→`spatio_temporal_graph`。

## 六、设计指南要点（分）

[DESIGN_GUIDE_zh.md](file:///workspace/hyperextract/templates/DESIGN_GUIDE_zh.md) 提炼了六条核心原则，每条都直接影响模板质量：

**1. Schema 与 Guideline 分离**：`output` 定义"是什么"（字段名、类型、描述、必填），`guideline` 定义"如何做好"（抽取策略、质量要求、创建条件、常见错误）。指南不应重复字段定义，而应解释如何把字段抽准。例如 [base_graph.yaml](file:///workspace/hyperextract/templates/presets/general/base_graph.yaml) 中 `rules_for_relations` 写的是"仅在文本明确表达语义联系时创建关系"，而不是再次描述 source/target 字段。

**2. 命名约定**：模板名用 CamelCase（如 `EarningsSummary`）；字段名用 snake_case（如 `company_name`）；关系类型字段必须叫 `type`（不是 `relation_type`）；时间字段必须叫 `time`（不是 `event_date`）；`tags` 全小写。Optimizer 步骤会自动把 `relation_type`→`type`、`event_date`→`time` 修复。

**3. 字段数上限**：实体/关系各 ≤5 个字段，list ≤3 个；优先级 Essential（source/target/participants）→ Important（type/time/location）→ Optional（description/metadata）。超过 5 个应拆分模板或将可选字段并入 description。[earnings_summary.yaml](file:///workspace/hyperextract/templates/presets/finance/earnings_summary.yaml) 有 11 个 fields 属于少数例外（model 类型且每个字段都是财务指标），垂直域模板改造时不应模仿这种密度。

**4. 多语言纯净性**：`zh` 字段必须纯中文，`en` 字段必须纯英文，禁止 `entity(实体)` 这种内联混写。Optimizer 会把 `zh` 中的 `entity(...)` 提取为"实体"，把 `en` 中的中文字符翻译为英文。base_graph 的所有 description 都是干净的 `{zh, en}` 字典，是模范。

**5. Hypergraph 两种 grouping**：simple 模式下 `relation_members` 是字符串（如 [treatment_map.yaml](file:///workspace/hyperextract/templates/presets/medicine/treatment_map.yaml) 的 `relation_members: conditions`，参与者角色相同）；nested 模式下 `relation_members` 是列表（如 [formula_composition.yaml](file:///workspace/hyperextract/templates/presets/tcm/formula_composition.yaml) 的 `relation_members: [sovereigns, ministers, assistants, envoys]`，参与者有明确的语义角色分组）。常见分组模式：方剂（君臣佐使）、战役（攻守方）、交易（买卖中介）、合同（当事人/见证人）。

**6. 工作流**：`brainstorm`（明确需求、确定类型）→ `designer`（生成 YAML 草稿）→ `optimizer`（自动修复命名/语言/字段数）→ `validator`（校验 language/name/type/tags/description/output/guideline 是否齐全）。四步串行，optimizer 可选，其余必走。

## 七、模板变量机制（分）

YAML 中三类占位符在运行时被注入：

- **时空上下文变量**：`{observation_time}` 注入 `rules_for_time`、`{observation_location}` 注入 `rules_for_location`。在 [base_temporal_graph.yaml](file:///workspace/hyperextract/templates/presets/general/base_temporal_graph.yaml) 中可见 `'当前观察日期：{observation_time}'`，让 LLM 据此把"去年/明年"等相对时间换算为绝对时间。
- **identifiers 模板变量**：`relation_id: '{source}|{type}|{target}'` 中 `{source}`/`{target}`/`{type}` 在运行时被关系字段值替换，生成边的唯一 ID。时空图扩展为 `'{source}|{type}|{target}|{time}'` 和 `'{source}|{type}|{target}|{time}|{location}'`。
- **display 标签变量**：`entity_label: '{name} ({type})'`、`relation_label: '{type}@{time}'`、`relation_label: '{type}@{location}({time})'` 等，引用字段值渲染节点/边标签。

变量注入流程：

```mermaid
graph LR
    ctx["运行时上下文<br/>observation_time / observation_location"] --> guideline["guideline.rules_for_time/location"]
    rel["关系字段值<br/>source/target/type/time/location"] --> rid["identifiers.relation_id 模板"]
    ent["实体/关系字段值<br/>name/type"] --> disp["display.entity_label / relation_label 模板"]
    rid --> final_id["最终关系唯一 ID"]
    disp --> final_label["最终展示标签"]
    guideline --> prompt["LLM 提示词"]
```

## 八、完整模板案例剖析（分）

以 [treatment_map.yaml](file:///workspace/hyperextract/templates/presets/medicine/treatment_map.yaml) 为例做完整剖析。该模板用 hypergraph 表达"诊断-治疗-结果"的临床决策映射，是 medicine 域的代表。

**类型选择**：临床指南中一条治疗建议往往同时涉及"患者特征（conditions）+ 诊断（diagnosis）+ 治疗方案（treatment）+ 结果（outcome）"多个参与方，是典型的多元关系，故选 `hypergraph` 而非 `graph`。

**实体设计**：实体字段 `name`/`type`/`description`，`type` 取值明确列举"患者特征/诊断/症状/体征/治疗/药物/手术/结果/预后"——通过枚举值约束 LLM 的分类粒度。

**关系设计**：5 个字段——`conditions`（list，适用条件）、`diagnosis`（str，必填）、`treatment`（str，必填）、`outcome`（str，可选）、`type`（str，关系类型，必填）。`type` 取值列举"适用于/禁忌联合/导致/改善/首选方案/替代方案"，覆盖临床决策的主要语义关系。

**identifiers 设计**：`relation_members: conditions` 采用 **simple 模式**——因为 conditions 列表中的患者特征角色相同，不需要分组。`relation_id: '{diagnosis}|{type}|{treatment}'` 用三个必填字段拼接，保证不同诊断/治疗/关系类型组合得到不同 ID。

**guideline 设计**：`rules_for_relations` 明确 `type` 的语义映射（"适用"→适应症，"禁忌"→禁忌组合），并要求 `conditions` 字段包含所有相关患者特征——这是"如何做好"的典型表达，而非重复字段定义。

**display 设计**：`entity_label: '{name}'` 简洁；`relation_label: '{type}'` 用关系类型作标签，因为 diagnosis/treatment 已在成员中体现。

对比 [formula_composition.yaml](file:///workspace/hyperextract/templates/presets/tcm/formula_composition.yaml) 的 **nested 模式**：`relation_members: [sovereigns, ministers, assistants, envoys]` 是列表，因为君臣佐使有明确的语义角色（核心/辅助/佐制/引经），分组而非扁平才能保留方剂学的结构信息。

## 九、小结（总）

HyperExtract 模板库的核心要点：（1）37 个预设覆盖 6 域 × 8 AutoType，`general/base_*` 是 8 种类型的规范基线；（2）模板由 `output`/`guideline`/`identifiers`/`options`/`display` 五块组成，前两块严格分离 WHAT 与 HOW；（3）字段类型仅 5 种，经 `TYPE_MAPPING` 映射为 Python 类型并动态生成 Pydantic 模型；（4）类型决策树以"是否需要关系"为根，逐层细化到 8 种 AutoType；（5）设计六原则——Schema/Guideline 分离、命名约定、字段数 ≤5、多语言纯净、Hypergraph simple/nested 二选一、四步工作流；（6）三类变量（时空上下文、identifiers 模板、display 模板）在运行时注入。

**关联阅读**：→ 04 TemplateEngine 篇看 YAML 如何被 `parsers/output.py`、`parsers/loader.py` 等解析为运行时 Pydantic 模型；→ 07 Skills 篇看 `brainstorm/designer/optimizer/validator` 四步工作流如何用 AI 辅助生成与修复模板。

**实践小贴士**：新建模板时，从最接近的 `base_*` 模板复制改造最快——改 `name`/`tags`/`description`、调整 `fields` 列表、补充 `guideline.rules`，最后用 validator 跑一遍校验即可。
