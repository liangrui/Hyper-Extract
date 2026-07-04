# 04 · Template Engine 篇：YAML → AutoType 实例管道

> 一句话定位：Template Engine 是 HyperExtract 声明式抽取的核心引擎，把一份 YAML 模板解释为带动态 Pydantic schema 的 AutoType 实例。

## 一、概述（总）

Template Engine 把"抽取什么 / 怎么抽取 / 如何合并 / 怎么展示"四件事完全外置到 YAML，使算法骨架（AutoType 八种）与领域知识（YAML 模板）彻底解耦。整个引擎位于 [hyperextract/utils/template_engine/](file:///workspace/hyperextract/utils/template_engine/)，对外只暴露极简的 `Template.create/get/list` 三入口，内部却走完一条相当复杂的解析管道。

管道总览：YAML 文件 → `load_template` 构造 `TemplateCfg`（多语言）→ `localize_template` 折叠为目标语言单语言 cfg → 各 parser（output/guideline/identifiers/options/display）解析为 schema/prompt/extractor/options → `TemplateFactory.create_<type>` 装配 → AutoType 实例。

```mermaid
flowchart LR
    YAML[YAML 模板文件] --> Loader[load_template<br/>TemplateCfg]
    Loader --> Localize[localize_template<br/>多语言折叠]
    Localize --> Factory[TemplateFactory.create]
    Factory --> P1[parse_output<br/>动态 Pydantic schema]
    Factory --> P2[parse_guideline<br/>三明治 prompt]
    Factory --> P3[parse_identifiers<br/>key extractor]
    Factory --> P4[parse_option<br/>merge strategy]
    Factory --> P5[parse_display<br/>label extractor]
    P1 --> Auto[AutoType 实例]
    P2 --> Auto
    P3 --> Auto
    P4 --> Auto
    P5 --> Auto
```

## 二、顶层 API：Template 三入口（分）

[template.py](file:///workspace/hyperextract/utils/template_engine/template.py) 中的 `Template` 类是用户唯一接触的入口，对外暴露三个静态方法。

**`Template.create(source, language, llm_client, embedder, **kwargs)`**（[L39-89](file:///workspace/hyperextract/utils/template_engine/template.py#L39)）：主入口，处理三类 source——预设名（如 `"general/graph"`）、方法名（`"method/light_rag"`）、文件路径（`"/path/to.yaml"`）。`llm_client` / `embedder` 缺省时从 `get_client()` 读全局配置（[L82-87](file:///workspace/hyperextract/utils/template_engine/template.py#L82)），随后透传给 `TemplateFactory.create`。kwargs 用于覆盖 options（如 `observation_time="2024-06-15"`）。

**`Template.get(path)`**（[L91-104](file:///workspace/hyperextract/utils/template_engine/template.py#L91)）：按 `"{domain}/{name}"` 取预设 `TemplateCfg`；`method/` 前缀走 [hyperextract/methods](file:///workspace/hyperextract/methods/) 下的 `get_method_cfg`，否则走 `Gallery.get`。

**`Template.list(filter_by_*)`**（[L106-138](file:///workspace/hyperextract/utils/template_engine/template.py#L106)）：先调 `Gallery.list`，再可选合并 `list_method_cfgs()`，把方法模板也并入返回字典。

```mermaid
flowchart TD
    Call[Template.create / get / list]
    Call --> Check{source 前缀?}
    Check -->|method/| Method[registry.get_method / list_method_cfgs]
    Check -->|preset name| Gallery[Gallery.get / list]
    Check -->|.yaml 路径| Loader[load_template]
    Method --> AutoType
    Gallery --> TemplateCfg
    Loader --> TemplateCfg
    TemplateCfg --> Factory[TemplateFactory.create]
    Factory --> AutoType[AutoType 实例]
```

## 三、Gallery 单例（分）

[gallery.py](file:///workspace/hyperextract/utils/template_engine/gallery.py) 实现模板注册表。模块加载时即执行 `_init_gallery()`（[L113-123](file:///workspace/hyperextract/utils/template_engine/gallery.py#L113)），自动扫描 `templates/presets/**/*.yaml`，对每个文件调 `_load_config`：解析为 `TemplateCfg`，按文件相对路径的首段取 domain，组装成 key `"{domain}/{config.name}"` 写入 `_configs` 字典。`Gallery._instance` 在模块尾部被立即赋值，实现懒单例。

`Gallery.get(path)`（[L34-51](file:///workspace/hyperextract/utils/template_engine/gallery.py#L34)）支持两种调用：含 `/` 时按完整 key 取（如 `"general/graph"`），不含 `/` 时默认补 `"general/"` 前缀。`Gallery.list`（[L53-101](file:///workspace/hyperextract/utils/template_engine/gallery.py#L53)）支持按 query / type / tag / language 四维过滤，其中 `language` 字段兼容 `str` 与 `list` 两种声明。

```mermaid
flowchart LR
    Start[模块加载] --> Scan[扫描 templates/presets/**/*.yaml]
    Scan --> Load[_load_config]
    Load --> Key["key = {domain}/{config.name}"]
    Key --> Dict[_configs: Dict str, TemplateCfg]
    Dict --> GetAPI[Gallery.get / list / filter]
```

## 四、Factory 分发（分）

[factory.py](file:///workspace/hyperextract/utils/template_engine/factory.py) 中的 `TemplateFactory.create`（[L379-503](file:///workspace/hyperextract/utils/template_engine/factory.py#L379)）是整个引擎的"调度中心"。它先做三件事：(1) 若 source 以 `method/` 开头则直接走 `create_method`（不经本地化，方法模板固定英文）；(2) 若 language 为 None 直接报错；(3) 用 `match source` 把字符串 source 解析成 `TemplateCfg`（`.yaml` 路径走 `load_template`，否则走 `Gallery.get`），随后调 `localize_template` 折叠多语言。

接着用 `match template_cfg.type` 把 8 种 autotype 分发到 8 个 `create_<type>` 类方法（[L466-494](file:///workspace/hyperextract/utils/template_engine/factory.py#L466)）：`model / list / set / graph / hypergraph / temporal_graph / spatial_graph / spatio_temporal_graph`。最后给实例 `metadata` 写入 `template / lang / type` 三个字段（[L496-501](file:///workspace/hyperextract/utils/template_engine/factory.py#L496)）。

```mermaid
flowchart TD
    Create[TemplateFactory.create]
    Create --> M1{source 类型}
    M1 -->|method/| CM[create_method<br/>registry 取 class]
    M1 -->|yaml 路径| Load[load_template]
    M1 -->|preset 名| Gal[Gallery.get]
    Load --> Loc[localize_template]
    Gal --> Loc
    Loc --> M2{template_cfg.type}
    M2 -->|model| CModel[create_model]
    M2 -->|list| CList[create_list]
    M2 -->|set| CSet[create_set]
    M2 -->|graph| CGraph[create_graph]
    M2 -->|hypergraph| CHyper[create_hypergraph]
    M2 -->|temporal_graph| CTG[create_temporal_graph]
    M2 -->|spatial_graph| CSG[create_spatial_graph]
    M2 -->|spatio_temporal_graph| CSTG[create_spatio_temporal_graph]
```

每个 `create_<type>` 内部套路一致：解析 output/guideline/identifiers/options/display 五段，再调对应 AutoType 构造器。例如 `create_graph`（[L166-204](file:///workspace/hyperextract/utils/template_engine/factory.py#L166)）：`parse_output` 拆出 `(entity_schema, relation_schema)`，`parse_identifiers` 拆出三元组 `(entity_key, relation_key, entities_in_relation)`，`parse_guideline` 拆出 `(prompt, prompt_for_node, prompt_for_edge)`，`parse_display` 拆出 `(node_label, edge_label)`，`parse_option` 产出 options dict，最终灌入 `AutoGraph(...)`。`create_temporal_graph` / `create_spatial_graph` / `create_spatio_temporal_graph` 只是在 `parse_identifiers` 上多解出 `time_in_edge_extractor` / `location_in_edge_extractor`。

## 五、解析管道六剑客（分）

### 1. loader：TemplateCfg + 多语言折叠

[loader.py](file:///workspace/hyperextract/utils/template_engine/parsers/loader.py) 定义顶层 `TemplateCfg`（[L25-37](file:///workspace/hyperextract/utils/template_engine/parsers/loader.py#L25)），10 个字段：`language / name / type / tags / description / output / guideline / identifiers / options / display`。`output` 与 `guideline` 用 union（Naive | Graph），由 Pydantic 自动按字段匹配判定。

`localize_template(config, language)`（[L128-155](file:///workspace/hyperextract/utils/template_engine/parsers/loader.py#L128)）的核心是 `_localize_data`（[L40-64](file:///workspace/hyperextract/utils/template_engine/parsers/loader.py#L40)）：str 原样返回；list 用 `"\n".join("i. item")` 编号展开；dict 取 `language` 键，缺失时回退 `en`。`_localize_output` 与 `_localize_guideline` 按 autotype 分支——naive 类型走 `_localize_naive_output`，graph 类型递归折叠 `entities` / `relations` 子结构。`load_template` 在加载阶段会对所有声明语言尝试 localize 以提前校验（[L173-179](file:///workspace/hyperextract/utils/template_engine/parsers/loader.py#L173)）。

```mermaid
flowchart LR
    Raw[原始多语言字段<br/>{zh: ..., en: ...}] --> Pick[_localize_data]
    Pick --> Lang{取 language 键}
    Lang -->|命中| Hit[目标语言 str]
    Lang -->|缺失| Fallback[回退 en]
    Hit --> Join[list 展开为编号文本]
    Fallback --> Join
    Join --> Single[单语言 str]
```

### 2. output：动态 Pydantic schema

[output.py](file:///workspace/hyperextract/utils/template_engine/parsers/output.py) 用 `pydantic.create_model` 在运行时建类。`TYPE_MAPPING`（[L12-18](file:///workspace/hyperextract/utils/template_engine/parsers/output.py#L12)）把 YAML 字符串 `"str/int/float/bool/list"` 映射到 Python 类型。`build_naive_schema(name, fields, description)`（[L21-46](file:///workspace/hyperextract/utils/template_engine/parsers/output.py#L21)）遍历 `FieldSchema`：非必填字段包成 `Optional[base_type]` 并设 `default=None`，最后 `create_model(name, __doc__=description, **schema_fields)`。

`build_graph_schema`（[L49-65](file:///workspace/hyperextract/utils/template_engine/parsers/output.py#L49)）复用 `build_naive_schema` 分别构造 `"NodeSchema"` 与 `"EdgeSchema"`，返回二元组。`parse_output(output, autotype)` 按 autotype 选择走 naive 还是 graph 分支。

### 3. guideline：三明治提示

[guideline.py](file:///workspace/hyperextract/utils/template_engine/parsers/guideline.py) 的 `LABEL_MAPPING`（[L6-27](file:///workspace/hyperextract/utils/template_engine/parsers/guideline.py#L6)）为 zh/en 各提供 8 个章节标签。`parse_guideline(guideline, autotype, language)`（[L30-102](file:///workspace/hyperextract/utils/template_engine/parsers/guideline.py#L30)）的逻辑：

- **naive 类型**（model/list/set）：返回单个 main_prompt，结构为 `# 角色与任务 + ## 提取规则 + ## 源文本 {source_text}`。
- **graph 类型**：返回三元组 `(main_prompt, node_prompt, edge_prompt)`。main_prompt 含全部规则（entity/relation/time/location 按需追加）；node_prompt 只含 entity 规则；edge_prompt 含 relation 规则 + `{known_nodes}` 占位符 + `{source_text}`——这就是"三明治"结构：先抽实体，再把已知实体喂回去抽关系。`temporal_graph` / `spatio_temporal_graph` 追加 time 规则；`spatial_graph` / `spatio_temporal_graph` 追加 location 规则。

### 4. identifiers：key extractor 生成器

[identifiers.py](file:///workspace/hyperextract/utils/template_engine/parsers/identifiers.py) 把字符串配置编译成闭包。`_extractor(field_or_template)`（[L13-40](file:///workspace/hyperextract/utils/template_engine/parsers/identifiers.py#L13)）支持两种格式：

- 简单字段 `"name"` → `lambda x: str(x.name)`
- 模板 `"{source}|{type}"` → `lambda x: f"{x.source}|{x.type}"`，用正则 `\{(\w+)\}` 提取占位符并在运行时校验字段存在。

`_members_extractor(members)`（[L43-80](file:///workspace/hyperextract/utils/template_engine/parsers/identifiers.py#L43)）处理三类输入：graph 用 dict `{source, target}` → 返回 `tuple(sorted([x.source, x.target]))`；hypergraph 用 str `"members"` → `tuple(sorted(x.members))`；nested list 处理多重成员。`parse_identifiers`（[L83-128](file:///workspace/hyperextract/utils/template_engine/parsers/identifiers.py#L83)）按 autotype 装配：set 返回单个 item_id；graph 系列返回 `(entity, relation, members)` 三元组，temporal/spatio 再追加 time，spatial/spatio 再追加 location，最长可达五元组。

### 5. options：策略与字段映射

[options.py](file:///workspace/hyperextract/utils/template_engine/parsers/options.py) 的核心是两套映射。`resolve_merge_strategy(name)`（[L15-22](file:///workspace/hyperextract/utils/template_engine/parsers/options.py#L15)）：`"llm_*"` 前缀切掉后大写化，用 `getattr(MergeStrategy.LLM, ...)` 取嵌套枚举（如 `"llm_balanced"` → `MergeStrategy.LLM.BALANCED`）；其他直接 `MergeStrategy[name.upper()]`。

`YAML_TO_AUTOTYPE_MAPPING`（[L60-66](file:///workspace/hyperextract/utils/template_engine/parsers/options.py#L60)）把 YAML 字段名翻译成 AutoType 构造器参数名：`merge_strategy → strategy_or_merger`、`entity_merge_strategy → node_strategy_or_merger`、`relation_merge_strategy → edge_strategy_or_merger`、`entity_fields_for_search → node_fields_for_index` 等。`parse_option`（[L69-122](file:///workspace/hyperextract/utils/template_engine/parsers/options.py#L69)）先 `model_dump` 再做字段名映射，再用 `Options` 统一模型接收 override，最后按 autotype 调 `_build_kwargs` 只挑相关参数（如 `GRAPH_PARAMS` 含 `extraction_mode / node_strategy_or_merger / edge_strategy_or_merger / node_fields_for_index / edge_fields_for_index`，`temporal_graph` 追加 `observation_time`，`spatio_temporal_graph` 同时追加 `observation_time` + `observation_location`）。

### 6. display：label extractor

[display.py](file:///workspace/hyperextract/utils/template_engine/parsers/display.py) 极简，直接复用 identifiers 的 `_extractor`。`parse_display`（[L13-32](file:///workspace/hyperextract/utils/template_engine/parsers/display.py#L13)）：naive 类型返回单个 `extractor(display.label)`；graph 类型返回二元组 `(extractor(display.entity_label), extractor(display.relation_label))`。

## 六、Schema 定义体系（分）

Schema 层用 Pydantic BaseModel 严格约束 YAML 结构。[schemas/base.py](file:///workspace/hyperextract/utils/template_engine/parsers/schemas/base.py) 定义三类 Literal：`VALID_AUTOTYPES`（8 种）、`VALID_MERGE_STRATEGIES`（6 种）、`VALID_FIELD_TYPES`（5 种），以及 `FieldSchema(name, type, description, required, default)`。

[schemas/naive.py](file:///workspace/hyperextract/utils/template_engine/parsers/schemas/naive.py) 定义 naive 五件套：`NaiveGuidelineSchema(target, rules)`、`NaiveOutputSchema(description, fields)`、`NaiveOptionsSchema(chunk_size/.../merge_strategy/fields_for_search)`、`NaiveDisplaySchema(label)`、`NaiveIdentifierSchema(item_id)`。

[schemas/graph.py](file:///workspace/hyperextract/utils/template_engine/parsers/schemas/graph.py) 定义 graph 五件套，特点是大量可选字段：`GraphGuidelineSchema` 带 `rules_for_time` / `rules_for_location`（仅 temporal/spatial 系用）；`GraphOutputSchema` 内嵌两个 `NaiveOutputSchema`（entities/relations）；`GraphOptionsSchema` 带 `observation_time` / `observation_location`；`GraphIdentifiersSchema` 带 `time_field` / `location_field`。这种"可选字段 + autotype 运行时校验"的设计让一份 schema 覆盖全部 graph 变体。

```mermaid
classDiagram
    class FieldSchema {
        +str name
        +str type
        +str|dict description
        +bool required
        +Any default
    }
    class NaiveOutputSchema {
        +str|dict description
        +List~FieldSchema~ fields
    }
    class GraphOutputSchema {
        +str|dict description
        +NaiveOutputSchema entities
        +NaiveOutputSchema relations
    }
    class NaiveGuidelineSchema {
        +target
        +rules
    }
    class GraphGuidelineSchema {
        +target
        +rules_for_entities
        +rules_for_relations
        +rules_for_time?
        +rules_for_location?
    }
    class TemplateCfg {
        +language
        +name
        +type
        +output
        +guideline
        +identifiers?
        +options?
        +display
    }
    TemplateCfg --> NaiveOutputSchema
    TemplateCfg --> GraphOutputSchema
    GraphOutputSchema --> NaiveOutputSchema
    NaiveOutputSchema --> FieldSchema
```

## 七、完整管道时序（分）

把六剑客串成一条完整的 sequenceDiagram：

```mermaid
sequenceDiagram
    participant U as 用户
    participant T as Template
    participant F as TemplateFactory
    participant L as loader
    participant O as output
    participant G as guideline
    participant I as identifiers
    participant P as options
    participant D as display
    participant A as AutoType

    U->>T: Template.create("general/graph", "zh", llm, emb)
    T->>F: create(source, language, llm, emb)
    F->>L: load_template(yaml_path)
    L-->>F: TemplateCfg (多语言)
    F->>L: localize_template(cfg, "zh")
    L-->>F: TemplateCfg (单语言 zh)
    F->>O: parse_output(cfg.output, "graph")
    O-->>F: (entity_schema, relation_schema)
    F->>G: parse_guideline(cfg.guideline, "graph", "zh")
    G-->>F: (main_prompt, node_prompt, edge_prompt)
    F->>I: parse_identifiers(cfg.identifiers, "graph")
    I-->>F: (entity_key, relation_key, members)
    F->>D: parse_display(cfg.display, "graph")
    D-->>F: (node_label, edge_label)
    F->>P: parse_option(cfg.options, "graph", override)
    P-->>F: options dict
    F->>A: AutoGraph(node_schema, edge_schema, ...)
    A-->>F: 实例
    F-->>T: 实例 + metadata
    T-->>U: AutoType 实例
```

文字注解：① 用户调 `Template.create`；② `Template` 补全 llm/embedder 后转交 Factory；③ Factory 解析 source 得 TemplateCfg（多语言）；④ `localize_template` 折叠为单语言；⑤ 五个 parser 并行解析五段配置；⑥ Factory 按 type 选 `create_<type>` 装配；⑦ 写回 metadata（template/lang/type）；⑧ 返回 AutoType 实例。整个过程对用户是黑盒，只需一行 `Template.create(...)`。

## 八、小结（总）

**核心要点**：Template Engine 用"YAML 配置 + Pydantic 动态建类 + match 分发"三件套实现了声明式抽取——YAML 描述 What，AutoType 实现 How，Template Engine 负责把 What 翻译成 How。`TemplateCfg` 是贯穿全管道的核心数据结构，`localize_template` 是多语言支持的关键折叠点，`TemplateFactory.create` 的 match 八分支是类型分发的枢纽，六剑客 parser 各司其职把配置段编译成 schema/prompt/extractor/options。

**关联阅读**：→ 06 Templates 篇看真实 YAML 模板长什么样；→ 07 Skills 篇看如何设计一份新模板；→ 03 AutoType 篇看 `AutoGraph` 等构造器内部如何消费这些参数。

**实践小贴士**：自定义模板时遵循"schema 与 guideline 分离"原则——`output` 段只描述数据形状（字段名/类型/必填），`guideline` 段只描述抽取规则（角色/任务/规则），两者不要互相塞内容；`identifiers` / `display` 中优先用简单字段名而非模板字符串，模板字符串虽灵活但会增加调试成本；`options` 中只写该 autotype 真正消费的参数（如 graph 不需要 `merge_strategy`，应写 `entity_merge_strategy` / `relation_merge_strategy`），多余字段会被 `Options` 静默忽略但会让模板可读性下降。
