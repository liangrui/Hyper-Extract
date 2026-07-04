# 07 · Skills 篇：模板设计助手体系

> 一句话定位：Skills 把 DESIGN_GUIDE 的方法论操作化为 LLM Agent 可调用的分步流程，以 6 个 Skill + 一条元工作流，把"设计一份高质量 YAML 模板"这件事从手工试错变成可复用的流水线。

## 一、概述（总）

[hyperextract-skills/](file:///workspace/hyperextract-skills/) 是独立于 `hyperextract` Python 包的"模板设计助手"集合。它把 DESIGN_GUIDE 中关于"如何选型 / 如何设计字段 / 如何写 guideline / 如何校验"的方法论，操作化为 LLM Agent 可逐个调用的 Skill。每个 Skill 是一个目录，内含一份 [SKILL.md](file:///workspace/hyperextract-skills/SKILL.md) 描述工作流，可选地附带 `cases/`（分类型的完整范例）与 `references/`（按需查阅的规则细节）。

体系由 6 个 Skill 构成：brainstorm（需求探索 + 类型判定）、record-designer（model/list/set 设计）、graph-designer（graph 家族设计）、template-optimizer（5 规则 lint + 3 级修复）、yaml-validator（4 步校验 + 3 级问题）、multilingual（单语→双语转换）。6 个 Skill 由根 [SKILL.md](file:///workspace/hyperextract-skills/SKILL.md) 编排成一条元工作流。

关键设计：Skills 与 CLI / TemplateEngine 完全解耦——它们只产出或校验 YAML 文本，从不直接构造 `AutoType` 实例。产出的 YAML 再由 04 篇的 Template Engine 加载为 `AutoType`。这让 Skills 可独立演进，甚至能用于其他兼容框架。

元工作流总览如下：

```mermaid
flowchart LR
    User[用户需求] --> Brain[brainstorm<br/>需求探索+类型判定]
    Brain --> Design{designer 分叉}
    Design -->|model/list/set| Rec[record-designer]
    Design -->|graph 家族| Graph[graph-designer]
    Rec --> Opt[template-optimizer<br/>5 规则 lint]
    Graph --> Opt
    Opt --> Val[yaml-validator<br/>4 步校验]
    Val --> Multi[multilingual<br/>单语→双语]
    Multi --> YAML[最终 YAML 模板]
```

## 二、元 Skill 工作流（分）

根 [SKILL.md](file:///workspace/hyperextract-skills/SKILL.md) 定义了核心工作流 `User → brainstorm → designer → validator → multilingual`，并在 [README_ZH.md](file:///workspace/hyperextract-skills/README_ZH.md) 中扩展为推荐顺序：`brainstorm → designer → optimizer → validator → multilingual`，其中 optimizer 强烈推荐，validator 与 multilingual 可选。

`designer` 阶段存在分叉：根据 brainstorm 输出的"设计草稿"中的 Type，分流到 record-designer（model/list/set）或 graph-designer（graph/hypergraph/temporal_graph/spatial_graph/spatio_temporal_graph）。两条支线产物结构不同——record 产出 `output.fields`，graph 产出 `output.entities` + `output.relations` + `identifiers.relation_members`，但都遵循"Schema 定义 WHAT，Guideline 定义 HOW TO DO WELL"的同一原则。

完整工作流与分叉如下：

```mermaid
flowchart TD
    Start([用户提出抽取需求]) --> BS[brainstorm<br/>澄清输入输出<br/>走类型决策树]
    BS --> Draft[设计草稿<br/>Type/Fields 或 Entities/Relations/Identifiers]
    Draft --> Branch{Type?}
    Branch -->|model/list/set| RD[record-designer<br/>设计 output.fields<br/>配置 item_id(set)]
    Branch -->|graph 家族| GD[graph-designer<br/>设计 entities+relations<br/>配置 relation_members]
    RD --> YAML1[单语 YAML]
    GD --> YAML1
    YAML1 --> Opt[template-optimizer<br/>5 规则 lint + 3 级修复]
    Opt --> Val[yaml-validator<br/>syntax→types→identifiers→errors]
    Val --> Multi[multilingual<br/>可翻译字段双语化]
    Multi --> Final([最终 YAML 模板])
```

Skill 之间的数据传递采用 Markdown 草稿约定（见根 SKILL.md 的"Skill Calling Conventions"）：brainstorm → designer 传递 `## Type / ## Fields / ## Entities / ## Relations / ## Identifiers` 的结构化草稿；designer → validator 传递 `## Generated YAML` 块。这种约定让 Skill 之间无需共享内存，仅靠文本衔接。

## 三、六大 Skill 详解（分）

### 1. brainstorm：需求探索 + 类型判定

[brainstorm/SKILL.md](file:///workspace/hyperextract-skills/brainstorm/SKILL.md) 是入口 Skill，工作流三步：澄清输入输出 → 讨论类型细节 → 输出"设计草稿"转交 designer。其核心是一棵类型决策树：

```
Need to model relationships?
├─ No → Record types
│   ├─ Single object → model
│   ├─ Ordered list → list
│   └─ Deduplicated set → set
└─ Yes → Graph types
    ├─ Binary (A→B) → graph
    └─ Multi-entity → hypergraph
        ├─ Flat list → hypergraph (simple)
        └─ Role groups → hypergraph (nested)
+ time → temporal_graph
+ space → spatial_graph
+ both → spatio_temporal_graph
```

决策树先按"是否需要建模关系"二分到 Record / Graph，再按"二元 vs 多元"、"扁平 vs 角色分组"细分；最后叠加时间/空间维度。设计草稿对 Record 类型输出 `Type / Fields / Notes`，对 Graph 类型输出 `Type / Entities / Relations / Identifiers / Notes`，并附 Type-Specific Fields 表（如 hypergraph 需 Participants/Groups，temporal 需 time_field）。

### 2. record-designer：model/list/set 模板

[record-designer/SKILL.md](file:///workspace/hyperextract-skills/record-designer/SKILL.md) 接收 brainstorm 的草稿，工作流六步：确认类型 → 设计 `output.fields` → 配置 identifiers（仅 set 需要 `item_id`）→ 设 display.label → 写 guideline → 复核输出。Skill 强调"Output vs Guideline"分离：guideline 应写抽取策略与质量要求，不应重复字段定义。

cases/ 按类型各提供一个范例：[earnings-summary.yaml](file:///workspace/hyperextract-skills/record-designer/cases/earnings-summary.yaml)（model，5 字段 + `identifiers: {}`）、product-features.yaml（list）、entity-registry.yaml（set，含 `item_id` 去重）。references/ 含 [field.md](file:///workspace/hyperextract-skills/record-designer/references/field.md)（字段类型 str/int/float/list 选型与 Information Card / Structured Record / Ordered List 三种模式）和 [identifier.md](file:///workspace/hyperextract-skills/record-designer/references/identifier.md)（set 单字段/多字段去重 key 与 label 模板语法）。

### 3. graph-designer：graph 家族模板

[graph-designer/SKILL.md](file:///workspace/hyperextract-skills/graph-designer/SKILL.md) 工作流七步：确认类型 → 设计 entities → 设计 relations → 配置 identifiers → 设 display → 写 guideline → 复核输出。Skill 在 Type Confirmation 表中区分 `relation_members` 的三种形态：graph 用 `{source, target}`，hypergraph simple 用 `participants`（string），hypergraph nested 用 `[group_a, group_b]`（list）；temporal/spatial 再追加 `time_field` / `location_field`。

display 设计是该 Skill 的特色：edge 已隐含 source/target 连接，`relation_label` 不应重复节点信息，而应表达"关系类型 + 可选维度"（如 spatio_temporal 推荐 `{relation_type}@{location}({event_date})`）。cases/ 含 [corporate-ownership.yaml](file:///workspace/hyperextract-skills/graph-designer/cases/corporate-ownership.yaml)（graph，二元股权）、[battle-analysis.yaml](file:///workspace/hyperextract-skills/graph-designer/cases/battle-analysis.yaml)（hypergraph nested，`relation_members: [attackers, defenders]`）、biography-events.yaml（spatio_temporal_graph）。references/ 含 [entity.md](file:///workspace/hyperextract-skills/graph-designer/references/entity.md)、[relation.md](file:///workspace/hyperextract-skills/graph-designer/references/relation.md)（含常见关系类型表与 `{source}|{relation_type}|{target}` 模板语法）、[hypergraph.md](file:///workspace/hyperextract-skills/graph-designer/references/hypergraph.md)（含"如果有 role 字段就该改用 nested grouping"的反模式警示）、[dimensions.md](file:///workspace/hyperextract-skills/graph-designer/references/dimensions.md)（temporal/spatial/spatio-temporal 三种维度配置与判断清单）。

### 4. template-optimizer：5 规则 lint + 3 级修复

[template-optimizer/SKILL.md](file:///workspace/hyperextract-skills/template-optimizer/SKILL.md) 工作流四步：Parse YAML → Analyze Issues → Apply Fixes → Generate Report。它检查 5 条规则并按 3 级修复策略处理：

```mermaid
flowchart TD
    YAML[输入 YAML] --> Analyze[Analyze Issues]
    Analyze --> R1[rules-naming<br/>relation_type→type 等]
    Analyze --> R2[rules-multilingual<br/>zh 中混入 entity(实体)]
    Analyze --> R3[rules-field-count<br/>entities/relations > 5 字段]
    Analyze --> R4[rules-consistency<br/>guideline 重复 schema]
    Analyze --> R5[rules-hypergraph-grouping<br/>role 字段+string members]
    R1 --> Fix{修复级别}
    R2 --> Fix
    R3 --> Fix
    R4 --> Fix
    R5 --> Fix
    Fix -->|安全| Auto[Auto-fix<br/>relation_type→type]
    Fix -->|需审视| Suggest[Suggest<br/>字段数>5]
    Fix -->|设计决策| Review[Review<br/>关系类型开放性]
    Auto --> Report[Optimization Report]
    Suggest --> Report
    Review --> Report
```

5 条规则分别对应一份 reference：[rules-naming.md](file:///workspace/hyperextract-skills/template-optimizer/references/rules-naming.md)（relation_type/event_date/entity_type 等标准化为 type/time）、[rules-multilingual.md](file:///workspace/hyperextract-skills/template-optimizer/references/rules-multilingual.md)（检测 zh 中的 `[a-zA-Z]+\([^)]+\)` 模式与 en 中的中文字符）、[rules-field-count.md](file:///workspace/hyperextract-skills/template-optimizer/references/rules-field-count.md)（entities/relations 各 ≤5，按 Essential/Important/Optional 优先级裁剪）、[rules-consistency.md](file:///workspace/hyperextract-skills/template-optimizer/references/rules-consistency.md)（Schema 定义 WHAT，Guideline 定义 HOW）、[rules-hypergraph-grouping.md](file:///workspace/hyperextract-skills/template-optimizer/references/rules-hypergraph-grouping.md)（role 字段 + string relation_members 是反模式，应改 nested grouping）。

### 5. yaml-validator：4 步校验 + 3 级问题

[yaml-validator/SKILL.md](file:///workspace/hyperextract-skills/yaml-validator/SKILL.md) 按"Validation Order"执行 4 步校验，每步对应一份 reference，问题分 ERROR/WARNING/INFO 三级：

```mermaid
flowchart LR
    Start([输入 YAML]) --> S1[1. Syntax<br/>rules-syntax.md<br/>必填字段+命名规范]
    S1 --> S2[2. Structure/Types<br/>rules-types.md<br/>8 种 AutoType+graph 用 entities/relations]
    S2 --> S3[3. Identifiers<br/>rules-identifiers.md<br/>relation_members 形态+time/location_field]
    S3 --> S4[4. Errors<br/>rules-errors.md<br/>查表修复]
    S4 --> Result{结果}
    Result -->|ERROR| Block[必须修复<br/>否则无法运行]
    Result -->|WARNING| Warn[应修复<br/>影响质量]
    Result -->|INFO| Info[参考性建议]
    Block --> Done([校验报告])
    Warn --> Done
    Info --> Done
```

关键校验点：[rules-syntax.md](file:///workspace/hyperextract-skills/yaml-validator/references/rules-syntax.md) 检查 language/name(PascalCase)/type(8 种 AutoType)/tags(lowercase)/description/output/guideline 七个必填项；[rules-types.md](file:///workspace/hyperextract-skills/yaml-validator/references/rules-types.md) 强制 graph 家族一律用 `entities`/`relations` 而非 `nodes`/`hyperedges`，set 必须有 `identifiers.item_id`；[rules-identifiers.md](file:///workspace/hyperextract-skills/yaml-validator/references/rules-identifiers.md) 校验 relation_members 的 string/list 形态与 time_field/location_field 存在性；[rules-errors.md](file:///workspace/hyperextract-skills/yaml-validator/references/rules-errors.md) 给出每类错误的修复模板。

### 6. multilingual：单语→双语转换

[multilingual/SKILL.md](file:///workspace/hyperextract-skills/multilingual/SKILL.md) 支持三种转换模式：Single → Bilingual、Expand Existing Translation、Add New Language。核心是字段的可翻译/不可翻译分类：

- **可翻译字段**：`description`、`output.description`、`fields[].description`、`guideline.target`、`guideline.rules`
- **不可翻译字段**：`name`、`type`、`tags`、字段名（fields 中的 name）、`identifiers`、`display`

转换后 `language` 字段用 YAML list 格式（`language: [zh, en]`），每个可翻译字段从字符串展开为 `{zh: ..., en: ...}` 映射。Skill 特别强调"语言纯净性"——枚举值如 `类型：实体/抽象` 在 zh 中保留中文、在 en 中译为 `Type: entity/abstract`，禁止内联混写 `类型：entity(实体)`。翻译清单要求保持术语一致、字段名保留源语言、专业领域术语到位。

## 四、cases/ + references/ 结构哲学（分）

每个 designer / optimizer / validator Skill 内部都遵循"SKILL.md 主体 + cases/ + references/"的三层结构，这是一种上下文经济学：

- **cases/** 是分类型的完整范例，承担 few-shot 学习角色。record-designer 按 model/list/set 各放一个；graph-designer 按 graph/hypergraph/spatio_temporal_graph 各放一个。SKILL.md 明确"Load only the case matching user's selected type"——只加载匹配类型的那一份，避免一次性灌入全部范例。
- **references/** 是按需查阅的规则细节，承担 reference 手册角色。设计字段时才查 field.md，做 hypergraph 才查 hypergraph.md，校验出错才查 rules-errors.md。SKILL.md 统一标注"Check these files only when needed"。

这种"主流程在 SKILL.md、范例按类型分文件、规则按主题分文件"的分层，让 LLM 在调用时只加载当下需要的上下文，避免 token 浪费：

```mermaid
flowchart TD
    Call[Agent 调用某 Skill] --> Main[加载 SKILL.md 主体<br/>工作流+决策树+checklist]
    Main --> Need1{需要范例?}
    Need1 -->|是| Case[按类型加载单一 cases/*.yaml<br/>few-shot 学习]
    Need1 -->|否| Skip1[跳过]
    Main --> Need2{遇到具体规则问题?}
    Need2 -->|是| Ref[按需加载 references/*.md<br/>查规则细节]
    Need2 -->|否| Skip2[跳过]
    Case --> Out[生成/校验 YAML]
    Ref --> Out
    Skip1 --> Out
    Skip2 --> Out
```

## 五、Skills 与 CLI/TemplateEngine 的解耦（分）

Skills 层与运行时层是单向流：Skills 只产出/校验 YAML 文本，YAML 再由 Template Engine 加载为 `AutoType` 实例。Skills 不 import `hyperextract`，不构造 Pydantic schema，不调 LLM/embedder；Template Engine 也不读 SKILL.md。两者仅以 YAML 文本为契约。

```mermaid
flowchart LR
    subgraph Skills[Skills 层 独立演进]
        BS[brainstorm] --> RD[record/graph-designer]
        RD --> Opt[optimizer]
        Opt --> Val[validator]
        Val --> Multi[multilingual]
    end
    subgraph Runtime[运行时层 04 篇]
        Load[load_template] --> Loc[localize_template]
        Loc --> Fac[TemplateFactory.create]
        Fac --> AT[AutoType 实例]
    end
    Multi -->|YAML 文本契约| Load
```

这种解耦带来三点好处：① Skills 可独立迭代规则与 prompt，不影响运行时；② Skills 产出的 YAML 可被任何兼容框架消费（只要遵循同一 schema）；③ 运行时层无需关心模板是怎么"想"出来的，只负责把 YAML 编译成 AutoType。Skill 之间也通过 Markdown 草稿文本衔接，无共享状态，便于单测与并行调用。

## 六、完整 Skill 调用案例（分）

以"从企业年报中提取公司间股权关系"为例，推演 graph-designer 设计 [corporate-ownership.yaml](file:///workspace/hyperextract-skills/graph-designer/cases/corporate-ownership.yaml) 的全过程：

1. **brainstorm**：用户说"提取公司股权关系"。Agent 走决策树——需要建模关系 → 二元（A 持股 B）→ 命中 `graph`。产出草稿：`## Type: graph`、`## Entities: name/category/description`、`## Relations: source/target/relation_type/ownership_percentage`、`## Identifiers: entity_id=name, relation_id={source}|{relation_type}|{target}`。
2. **graph-designer**：接收草稿，按七步工作流展开。设计 entities.fields（name + category + description，category 用 `parent_company/subsidiary/affiliate` 枚举）；设计 relations.fields（source/target/relation_type/ownership_percentage/description）；配置 `relation_members: {source: source, target: target}`；设 `display: entity_label: '{name}', relation_label: '{relation_type}'`；写 guideline（rules_for_entities 强调"统一公司名称"，rules_for_relations 强调"仅提取明确声明的股权关系"）。
3. **template-optimizer**：5 规则 lint——发现 `relation_type` 命中 rules-naming 的 Suggest（部分团队保留以突出语义，故非 Auto-fix）；检查字段数 entities=3/relations=5 均 ≤5 通过；guideline 无重复 schema 通过。
4. **yaml-validator**：4 步校验——Syntax 通过（7 必填项齐全）；Structure 通过（type=graph 用 entities/relations 而非 nodes/hyperedges）；Identifiers 通过（relation_members 为 `{source, target}` map 形态）；无 ERROR。
5. **multilingual**：将 description/output.description/各字段 description/guideline.target/guideline.rules_for_entities/relations 双语化，`language: [zh, en]`，字段名（name/category/source 等）与 identifiers 保持英文不译。

最终产物即 [corporate-ownership.yaml](file:///workspace/hyperextract-skills/graph-designer/cases/corporate-ownership.yaml)，可直接被 `Template.create("...", "zh", llm, emb)` 加载为 `AutoGraph` 实例投入抽取。

## 七、小结（总）

**核心要点**：Skills 体系用"6 个 Skill + 一条元工作流"把模板设计操作化为可调用的分步流程——brainstorm 做类型判定（决策树）、record/graph-designer 按类型分叉设计、template-optimizer 做 5 规则 lint 与 3 级修复、yaml-validator 做 4 步校验、multilingual 做双语转换。每个 Skill 用 SKILL.md + cases/ + references/ 三层结构实现上下文按需加载。整套体系与 CLI/TemplateEngine 完全解耦，仅以 YAML 文本为契约，可独立演进。

**关联阅读**：→ 06 Templates 篇看真实 YAML 模板长什么样；→ 04 Template Engine 篇看 Skills 产出的 YAML 如何被 `load_template` → `localize_template` → `TemplateFactory.create` 加载为 `AutoType` 实例；→ 02 AutoType 篇看 8 种 AutoType 的内部结构，理解 Skills 设计时所服务的目标类型。

**实践小贴士**：自定义模板时按 `brainstorm → designer → optimizer → validator` 流程走质量最高——先让 brainstorm 走完决策树确定类型（避免在 graph 与 hypergraph 之间反复改结构），再让 designer 严格遵循"Schema 定义 WHAT、Guideline 定义 HOW"分离原则，然后用 optimizer 自动修掉命名/多语言/字段数等共性问题，最后用 validator 把 identifiers/relation_members 这类结构性错误拦在加载前。hypergraph 设计时若发现自己在加 `role` 字段，立即停下来改用 nested grouping（`relation_members: [group_a, group_b]`）；graph 家族一律用 `entities`/`relations` 而非 `nodes`/`hyperedges`，否则 validator 会报 ERROR。
