# 02 · AutoTypes 篇：8 种智能数据结构

> 一句话定位：**8 种 AutoType = 1 套统一 API + 8 种内部数据结构与合并策略**，让"把文本变成知识"这件事可以一行 `ka.parse(text)` 完成全生命周期。

本篇深入 [hyperextract/types/](file:///workspace/hyperextract/types) 目录下的 8 种智能数据结构，剖析它们如何共享 [base.py](file:///workspace/hyperextract/types/base.py) 中的 `BaseAutoType[T]` 抽象基类，又如何在数据结构与合并策略上各显神通。读完本篇，你将能够根据业务场景精准选型，并理解每种类型背后生命周期钩子的执行轨迹。

---

## 一、概述（总）

HyperExtract 的 8 种 AutoType 按结构复杂度分为两大族系：

- **记录型（3 种）**：`AutoModel` / `AutoList` / `AutoSet`——抽取扁平的对象或对象集合，无显式关系。
- **图谱型（5 种）**：`AutoGraph` / `AutoHypergraph` / `AutoTemporalGraph` / `AutoSpatialGraph` / `AutoSpatioTemporalGraph`——抽取带结构的节点与边，并支持时空维度。

后三种图谱型实为 `AutoGraph` 的子类，通过"组合 key"和"提示注入"扩展维度感知能力。下面的决策树可帮助选型：

```mermaid
graph TD
    Q1{目标结构?}
    Q1 -->|单个对象| M[AutoModel]
    Q1 -->|对象集合| Q2{需要去重?}
    Q1 -->|节点+边| Q3{边连接几个节点?}
    Q2 -->|否，保序| L[AutoList]
    Q2 -->|是，按 key| S[AutoSet]
    Q3 -->|2 个| Q4{需要时空维度?}
    Q3 -->|2+ 个| H[AutoHypergraph]
    Q4 -->|否| G[AutoGraph]
    Q4 -->|仅时间| TG[AutoTemporalGraph]
    Q4 -->|仅空间| SG[AutoSpatialGraph]
    Q4 -->|时间+空间| STG[AutoSpatioTemporalGraph]
```

**图解**：选型路径先按"目标结构"分叉到记录型或图谱型，再在族内按"是否去重/边元数/是否需要时空维度"逐级细分。一旦选定类型，所有类型共享 [base.py#L354](file:///workspace/hyperextract/types/base.py#L354) `parse`、[base.py#L376](file:///workspace/hyperextract/types/base.py#L376) `feed_text`、[base.py#L434](file:///workspace/hyperextract/types/base.py#L434) `search`、[base.py#L454](file:///workspace/hyperextract/types/base.py#L454) `chat`、[base.py#L514](file:///workspace/hyperextract/types/base.py#L514) `dump`、[base.py#L547](file:///workspace/hyperextract/types/base.py#L547) `load` 等统一 API 表面，差异完全隐藏在内部数据结构与合并策略中。

---

## 二、BaseAutoType 基类剖析（分）

### 2.1 泛型设计

[base.py#L24](file:///workspace/hyperextract/types/base.py#L24) 定义 `class BaseAutoType(ABC, Generic[T])`，其中 `T = TypeVar("T", bound=BaseModel)`。这意味着每个 AutoType 实例都绑定一个具体的 Pydantic schema，框架通过 `self.llm_client.with_structured_output(self._data_schema)` 让 LLM 输出严格匹配该 schema（约束解码），杜绝幻觉字段。

### 2.2 四个生命周期钩子

BaseAutoType 把"数据状态"的演化抽象为四个钩子，由 [base.py#L172](file:///workspace/hyperextract/types/base.py#L172) `_init_internal_state` 统一编排：

| 钩子 | 触发场景 | 语义 |
|---|---|---|
| `_init_data_state` | INIT/RESET（`__init__` 与 `clear`） | 把数据结构置空 |
| `_set_data_state` | SET（`parse`、`load`） | 用新数据**整体替换**当前状态 |
| `_update_data_state` | UPDATE（`feed_text`） | 把增量数据**合并**进当前状态 |
| `_init_index_state` | INIT/RESET | 把向量索引置空 |

下图刻画四态转换关系：

```mermaid
stateDiagram-v2
    [*] --> INIT: __init__
    INIT --> SET: parse / load_data
    SET --> UPDATE: feed_text
    UPDATE --> UPDATE: feed_text (链式)
    SET --> SET: parse (新实例)
    UPDATE --> INIT: clear
    SET --> INIT: clear
    INIT --> [*]: 析构
    note right of SET
        整体替换
        _set_data_state(data)
        + clear_index()
    end note
    note right of UPDATE
        增量合并
        _update_data_state(incoming)
        子类实现最优合并
    end note
```

**图解**：实例创建即进入 INIT；`parse` 会在新实例上触发 SET；`feed_text` 在当前实例上触发 UPDATE 且支持链式调用；`clear` 一键回到 INIT。SET 与 UPDATE 两个钩子都会调用 `clear_index()` 让向量索引失效，从而保证下一次 `search` 必然重建索引，避免脏读。

### 2.3 核心方法矩阵

| 方法 | 位置 | 说明 |
|---|---|---|
| `parse(text)` | [base.py#L354](file:///workspace/hyperextract/types/base.py#L354) | 抽取到**新实例**，不修改当前对象 |
| `feed_text(text)` | [base.py#L376](file:///workspace/hyperextract/types/base.py#L376) | 抽取并合并进**当前实例**，支持链式 |
| `search(query, top_k)` | [base.py#L434](file:///workspace/hyperextract/types/base.py#L434) | 子类实现，FAISS 语义检索 |
| `chat(query, top_k)` | [base.py#L454](file:///workspace/hyperextract/types/base.py#L454) | 检索 + QA prompt + LLM，注入 `retrieved_items` |
| `dump(folder)` | [base.py#L514](file:///workspace/hyperextract/types/base.py#L514) | 写出 `data.json` + `metadata.json` + `index/` |
| `load(folder)` | [base.py#L547](file:///workspace/hyperextract/types/base.py#L547) | 从目录恢复整个 KA |
| `clear / clear_index` | [base.py#L161](file:///workspace/hyperextract/types/base.py#L161) | 重置数据+索引 / 仅重置索引 |
| `merge_batch_data` | [base.py#L401](file:///workspace/hyperextract/types/base.py#L401) | 抽象方法，子类实现具体合并策略 |
| `__add__` | [base.py#L670](file:///workspace/hyperextract/types/base.py#L670) | 运算符重载，合并两个 KA |

### 2.4 `_extract_data` 内部流程

[base.py#L248](file:///workspace/hyperextract/types/base.py#L248) `_extract_data` 是 `parse` 与 `feed_text` 共同调用的核心抽取逻辑，自动处理分块与并行：

```mermaid
flowchart TD
    A[输入 text] --> B{len ≤ chunk_size?}
    B -->|是| C[data_extractor.invoke<br/>单块抽取]
    B -->|否| D[text_splitter.split_text<br/>RecursiveCharacterTextSplitter]
    D --> E[data_extractor.batch<br/>max_concurrency=max_workers]
    C --> F[extracted_data_list]
    E --> F
    F --> G[_filter_none_results<br/>替换 None 为空对象]
    G --> H[merge_batch_data<br/>子类合并策略]
    H --> I[merged_data]
```

**图解**：短文本走单块 `invoke` 路径；长文本被 `RecursiveCharacterTextSplitter`（分隔符优先级 `\n\n` → `\n` → 句末标点 → 空格）切分后，由 LangChain 原生 `batch` 并发抽取。所有结果先经 [base.py#L304](file:///workspace/hyperextract/types/base.py#L304) `_filter_none_results` 过滤——LLM 偶尔因上下文超限或 schema 校验失败返回 `None`，此处用 `default_factory` 替换为空对象以维持与 chunks 列表的索引对齐——再交给子类的 `merge_batch_data`。

### 2.5 `__add__` 运算符重载

[base.py#L670](file:///workspace/hyperextract/types/base.py#L670) 实现了 `+` 运算符：先做类型检查（`isinstance(other, self.__class__)`）和 schema 检查（`self._data_schema != other._data_schema`），再调用 `merge_batch_data([self._data, other._data])` 合并数据，最后通过 `_set_data_state` 装入新实例。新实例的 `created_at` 取两者较早值，`updated_at` 刷新为当前时间。子类 `AutoModel` / `AutoList` 还各自重写 `__add__` 以支持跨类型组合（如 `AutoModel + AutoModel → AutoList`）。

---

## 三、记录型三剑客（分）

### 3.1 AutoModel：单对象抽取

[model.py#L32](file:///workspace/hyperextract/types/model.py#L32) `AutoModel` 面向"一份文档 → 一个对象"场景，例如抽取论文摘要、报告元数据。其核心巧思在于 [model.py#L104](file:///workspace/hyperextract/types/model.py#L104) 把 `_key_extractor` 设为常量 `lambda x: "singleton"`——所有分块的抽取结果都被视为"同一个对象的多个视角"，从而触发 [model.py#L209](file:///workspace/hyperextract/types/model.py#L209) `merge_batch_data` 的合并逻辑。合并策略由 `strategy_or_merger` 参数指定，默认 `MergeStrategy.LLM.BALANCED`，让 LLM 智能综合多块视角。

### 3.2 AutoList：有序集合

[list.py#L48](file:///workspace/hyperextract/types/list.py#L48) `AutoList` 抽取对象列表，保持顺序、不去重。它用 [list.py#L42](file:///workspace/hyperextract/types/list.py#L42) `AutoListSchema[ItemSchema]` 作为容器（含单一 `items` 字段），并在 [list.py#L101](file:///workspace/hyperextract/types/list.py#L101) 用 `pydantic.create_model` 动态生成名为 `{ItemSchema}List` 的具体容器类。

合并策略极简——[list.py#L212](file:///workspace/hyperextract/types/list.py#L212) `merge_batch_data` 就是把所有容器的 `items` 平铺 `extend` 成一个新列表。`AutoList` 还原生支持 Pythonic 序列操作：[list.py#L390](file:///workspace/hyperextract/types/list.py#L390) `__getitem__` 同时支持 int 索引（返回单 item）和 slice（返回新 `AutoList` 实例），[list.py#L599](file:///workspace/hyperextract/types/list.py#L599) `append`、[list.py#L620](file:///workspace/hyperextract/types/list.py#L620) `extend`、`insert` / `remove` / `pop` / `sort` / `reverse` 一应俱全，且每次修改都会 `clear_index()` 让索引失效。[list.py#L448](file:///workspace/hyperextract/types/list.py#L448) 重写的 `__add__` 支持 `AutoList + AutoList`（拼接）和 `AutoList + AutoModel`（追加）。

### 3.3 AutoSet：基于 OMem 的去重集合

[set.py#L54](file:///workspace/hyperextract/types/set.py#L54) `AutoSet` 在 `AutoList` 之上引入按 `key_extractor` 去重，内部存储不是 list 而是 [set.py#L182](file:///workspace/hyperextract/types/set.py#L182) `OMem[ItemSchema]` 实例（来自 `ontomem` 库），提供 O(1) 查询、自动合并、内建 FAISS 索引。`data` 属性 [set.py#L235](file:///workspace/hyperextract/types/set.py#L235) 在返回时把 OMem 转回 `AutoSetSchema` 以匹配外部 schema T。

合并策略通过 `strategy_or_merger` 参数注入，可以是 `MergeStrategy` 枚举或预配置的 `BaseMerger` 实例。`MergeStrategy` 提供七种策略：

```mermaid
flowchart LR
    DUP[检测到同 key 重复项] --> ST{strategy?}
    ST -->|KEEP_EXISTING| KE[保留原数据，丢弃新值]
    ST -->|KEEP_INCOMING| KI[用新值覆盖原数据]
    ST -->|MERGE_FIELD| MF[非空字段覆盖，列表追加]
    ST -->|LLM.BALANCED| LB[LLM 综合两者]
    ST -->|LLM.PREFER_EXISTING| LPE[LLM 综合，偏向原数据]
    ST -->|LLM.PREFER_INCOMING| LPI[LLM 综合，偏向新数据]
    ST -->|LLM.CUSTOM_RULE| LCR[用户自定义规则]
```

**图解**：前三者是无 LLM 调用的轻量策略（适合大批量、低成本场景），后四者借助 LLM 智能合成（适合高质量融合）。`AutoSet` 还实现了完整的集合运算：[set.py#L616](file:///workspace/hyperextract/types/set.py#L616) `__or__`（并）、[set.py#L648](file:///workspace/hyperextract/types/set.py#L648) `__and__`（交）、[set.py#L687](file:///workspace/hyperextract/types/set.py#L687) `__sub__`（差）、[set.py#L726](file:///workspace/hyperextract/types/set.py#L726) `__xor__`（对称差），以及 `__le__` / `__lt__` / `__ge__` / `__gt__` / `isdisjoint` 等比较运算——注意所有比较基于 key 集合，不比较 item 内容。

---

## 四、图谱型家族（分）

### 4.1 AutoGraph：二元关系与两阶段抽取

[graph.py#L107](file:///workspace/hyperextract/types/graph.py#L107) `AutoGraph` 抽取标准知识图谱（节点 + 二元边），同时维护两个 OMem：`_node_memory` 与 `_edge_memory`，分别由 `node_merger` 和 `edge_merger` 去重。其最关键的设计是 `extraction_mode` 参数，决定抽取流水线形态：

```mermaid
flowchart LR
    subgraph ONE[one_stage 模式]
        T1[文本] --> E1[data_extractor<br/>一次抽 nodes+edges]
        E1 --> M1[merge_batch_data]
    end
    subgraph TWO[two_stage 模式]
        T2[文本] --> S2[分块]
        S2 --> N2[node_extractor.batch<br/>先抽节点]
        N2 --> K2[把已知节点 key<br/>注入 edge prompt]
        K2 --> E2[edge_extractor.batch<br/>基于已知节点抽边]
        E2 --> M2[merge_batch_data<br/>tuple 格式]
    end
    M1 --> P[_prune_dangling_edges]
    M2 --> P
```

**图解**：`one_stage` 模式（[graph.py#L468](file:///workspace/hyperextract/types/graph.py#L468)）单次提示同时抽节点和边，速度快但易出现"边引用未抽到的节点"；`two_stage` 模式（[graph.py#L510](file:///workspace/hyperextract/types/graph.py#L510)）先把每个分块的节点抽出来，再把"已知节点列表"作为上下文喂给边抽取器（[graph.py#L593](file:///workspace/hyperextract/types/graph.py#L593) `_extract_edges_batch`），准确度显著提升。两种模式最终都汇入 [graph.py#L624](file:///workspace/hyperextract/types/graph.py#L624) `_prune_dangling_edges`，根据 `nodes_in_edge_extractor` 校验每条边的两端是否存在于节点集，悬挂边被剪除以保证图一致性。

检索方面，[graph.py#L828](file:///workspace/hyperextract/types/graph.py#L828) `search_nodes` 与 [graph.py#L840](file:///workspace/hyperextract/types/graph.py#L840) `search_edges` 分别走 `_node_memory.search` / `_edge_memory.search`；[graph.py#L777](file:///workspace/hyperextract/types/graph.py#L777) `search` 把两者组合为 `(nodes, edges)` 元组返回，`top_k_nodes` 与 `top_k_edges` 可独立设置。`merge_batch_data` [graph.py#L669](file:///workspace/hyperextract/types/graph.py#L669) 支持两种入参格式：`List[AutoGraphSchema]`（标准）或 `Tuple[List[List[Node]], List[List[Edge]]]`（两阶段批处理优化路径，省去中间 Schema 装箱）。

### 4.2 AutoHypergraph：n-ary 超边

[hypergraph.py#L109](file:///workspace/hyperextract/types/hypergraph.py#L109) `AutoHypergraph` 把"边"从二元升级为 n-ary：一条超边可连接 2 个及以上节点，适合建模会议、交易、合作等多参与方事件。关键差异在于 `nodes_in_edge_extractor` 返回 `Tuple[str, ...]`（变长），[hypergraph.py#L540](file:///workspace/hyperextract/types/hypergraph.py#L540) `_prune_dangling_edges` 采用**严格模式**——所有参与者必须全部存在于节点集，否则整条超边被剪除。文档（[hypergraph.py#L186](file:///workspace/hyperextract/types/hypergraph.py#L186)）特别强调 `edge_key_extractor` 必须对参与者排序（如 `f"{label}_{sorted(participants)}"`），否则 `{A,B}` 与 `{B,A}` 会被当成两条不同的超边，破坏去重。

### 4.3 时空感知图谱

`AutoTemporalGraph` / `AutoSpatialGraph` / `AutoSpatioTemporalGraph` 均继承 `AutoGraph`，不引入新数据结构，而是通过两条机制扩展维度感知：

1. **组合 key**：把维度信息编入边的去重键。例如 [temporal_graph.py#L209](file:///workspace/hyperextract/types/temporal_graph.py#L209) `temporal_edge_key_extractor` 产出 `f"{raw_key} @ {time_val}"`，[spatial_graph.py#L192](file:///workspace/hyperextract/types/spatial_graph.py#L192) 产出 `f"{raw_key} at {loc_val}"`，[spatio_temporal_graph.py#L211](file:///workspace/hyperextract/types/spatio_temporal_graph.py#L211) 产出 `f"{raw_key} @ {time_val} at {loc_val}"`。这样 `(A, rel, B)@2020` 与 `(A, rel, B)@2021` 自然成为两条不同边，无需改 OMem。
2. **提示注入**：三个子类都重写 `_extract_edges_batch` 与 `_extract_data_by_one_stage`，把 `observation_time` / `observation_location` 注入提示上下文（见 [temporal_graph.py#L268](file:///workspace/hyperextract/types/temporal_graph.py#L268)）。提示采用"三明治"结构：`Role Prefix → 用户自定义 Context → Rules Suffix`，让 LLM 能解析"昨天"/"附近"等相对时空表达。`observation_time` 默认取今天，`observation_location` 默认 `"Unknown Location"`。

---

## 五、类层次结构（分）

```mermaid
classDiagram
    class BaseAutoType~T~ {
        <<abstract>>
        +parse(text) BaseAutoType
        +feed_text(text) BaseAutoType
        +search(query, top_k) List
        +chat(query, top_k) AIMessage
        +dump(folder) void
        +load(folder) void
        #_init_data_state()*
        #_set_data_state(data)*
        #_update_data_state(incoming)*
        #_init_index_state()*
        #merge_batch_data(data_list)*
    }
    class AutoModel
    class AutoList~ItemSchema~
    class AutoSet~ItemSchema~
    class AutoGraph~NodeSchema, EdgeSchema~
    class AutoHypergraph~NodeSchema, EdgeSchema~
    class AutoTemporalGraph
    class AutoSpatialGraph
    class AutoSpatioTemporalGraph

    BaseAutoType <|-- AutoModel
    BaseAutoType <|-- AutoList
    BaseAutoType <|-- AutoSet
    BaseAutoType <|-- AutoGraph
    BaseAutoType <|-- AutoHypergraph
    AutoGraph <|-- AutoTemporalGraph
    AutoGraph <|-- AutoSpatialGraph
    AutoGraph <|-- AutoSpatioTemporalGraph
```

**图解**：5 个叶子类直接继承 `BaseAutoType`，3 个时空图谱继承 `AutoGraph`。`AutoHypergraph` 虽然与 `AutoGraph` 行为相近，但因为是 n-ary 而非二元，作者选择平行继承而非子类化，避免 `nodes_in_edge_extractor` 返回类型在父类被锁死为 `Tuple[str, str]`。子类通过重写 `_extract_data` / `_extract_edges_batch` / `_create_empty_instance` 等方法扩展行为，复用 `BaseAutoType` 的 `parse / feed_text / dump / load / chat` 等通用流程——这就是"统一 API 表面，差异在内部"的代码组织体现。

---

## 六、索引与检索机制（分）

所有类型的向量索引都基于 `langchain_community.vectorstores.FAIISS`。`build_index` 由子类实现：

- `AutoModel` [model.py#L247](file:///workspace/hyperextract/types/model.py#L247)：每个非空字段一个 Document。
- `AutoList` [list.py#L233](file:///workspace/hyperextract/types/list.py#L233)：每个 item 一个 Document，`page_content` 为 `model_dump_json`，`metadata.raw` 存原始 dict 以便还原。
- `AutoSet` 与图谱型：把建索引委托给底层 OMem，OMem 内部同样走 FAISS。

`search` 标准流程是"确保索引 → `similarity_search` → 还原原始结构"。`chat` 流程如下图：

```mermaid
flowchart LR
    Q[用户 query] --> S[search query, top_k]
    S --> FMT{item 类型?}
    FMT -->|BaseModel| F1[model_dump_json indent=2]
    FMT -->|dict| F2[json.dumps]
    FMT -->|str| F3[原样]
    F1 --> C["\n---\n".join]
    F2 --> C
    F3 --> C
    C --> P[QA PromptTemplate<br/>context + question]
    P --> LLM[llm_client]
    LLM --> R[AIMessage]
    R --> INJ[additional_kwargs<br/>retrieved_items 注入]
    INJ --> OUT[返回]
```

**图解**：[base.py#L454](file:///workspace/hyperextract/types/base.py#L454) `chat` 是通用实现——检索结果按类型格式化为 JSON 字符串，用 `\n---\n` 连接成上下文，套用固定 QA 模板 `"Based on the following context..."` 调用 LLM。返回的 `AIMessage` 通过 `additional_kwargs["retrieved_items"]` 把检索到的原对象回挂，方便上游（如 `show` 的 `chat_callback`）二次使用。图谱型 `AutoGraph` [graph.py#L852](file:///workspace/hyperextract/types/graph.py#L852) 重写 `chat`，把上下文分成 `=== Relevant Nodes ===` 与 `=== Relevant Edges ===` 两段，并分别注入 `retrieved_nodes` / `retrieved_edges`。

---

## 七、序列化机制（分）

[base.py#L514](file:///workspace/hyperextract/types/base.py#L514) `dump` 把整个 KA 写成一个目录三件套：

```mermaid
flowchart LR
    ROOT[/folder_path/] --> D[data.json]
    ROOT --> M[metadata.json]
    ROOT --> I[/index/]
    I --> I1[node_index/]
    I --> I2[edge_index/]
```

**图解**：

- `data.json` 由 [base.py#L577](file:///workspace/hyperextract/types/base.py#L577) `dump_data` 写出，内容为 `self.data.model_dump()`，用 `json.dump(..., default=str)` 处理 datetime 等非原生类型。
- `metadata.json` 由 [base.py#L609](file:///workspace/hyperextract/types/base.py#L609) `dump_metadata` 写出，含 `created_at` / `updated_at`（ISO 字符串）。
- `index/` 子目录由子类的 `dump_index` 写出。`AutoModel` / `AutoList` 直接 `FAISS.save_local`；`AutoGraph` [graph.py#L942](file:///workspace/hyperextract/types/graph.py#L942) 进一步细分为 `node_index/` 与 `edge_index/` 两个子文件夹；`AutoSet` 委托给 OMem。

`load` 反向执行：[base.py#L592](file:///workspace/hyperextract/types/base.py#L592) `load_data` 用 `model_validate` 反序列化后调用 `_set_data_state`（SET 钩子，会触发 `clear_index`）；[base.py#L619](file:///workspace/hyperextract/types/base.py#L619) `load_metadata` 关键细节是把 `created_at` / `updated_at` 从 ISO 字符串恢复为 `datetime`——否则当加载的实例与新鲜实例通过 `__add__` 合并时，`min(created_at, ...)` 会因 `str` 与 `datetime` 不可比较而抛 `TypeError`（见 [base.py#L630](file:///workspace/hyperextract/types/base.py#L630) 注释）。索引加载失败被 `try/except` 包成 warning，用户可随时 `build_index` 重建，不影响数据可用性。

---

## 八、小结（总）

### 8.1 核心要点回顾

1. **8 种类型共享一套 API**：`parse / feed_text / search / chat / dump / load / show / clear`，差异完全封装在 4 个生命周期钩子与 `merge_batch_data` 中。
2. **记录型靠合并策略分化**：`AutoModel` 用常量 key 强制合并；`AutoList` 平铺追加；`AutoSet` 借 OMem + `MergeStrategy` 七种策略智能去重。
3. **图谱型靠抽取流水线与维度扩展**：`AutoGraph` 的 `one_stage` / `two_stage` 决定准确度与成本权衡；`_prune_dangling_edges` 保证一致性；三个时空子类通过组合 key + 提示注入实现维度感知，零侵入复用父类。
4. **`__add__` 是统一合并入口**：所有类型都支持 `+` 运算符，跨类型组合（如 `AutoModel + AutoModel → AutoList`）也由子类重载实现。

### 8.2 关联阅读

- **→ 03 Methods 篇**：本篇只讲"容器"，Methods 篇会讲"算法"——9 种内置抽取算法如何针对不同 AutoType 调优提示与 schema。
- **→ 04 Templates 篇**：Template 是声明式配方，描述"抽什么、怎么抽好"，最终经 Template Engine 解释为某个 AutoType 实例。本篇的 schema 与 `strategy_or_merger` 参数正是 Template 的核心字段。

### 8.3 实践小贴士

- **选型决策**：先按"目标结构"分流（单对象 / 集合 / 图），再按"是否需要去重/时空维度"细分。`AutoSet` 永远比 `AutoList` 更贵，只在确实需要去重时使用。
- **`chunk_size` 调优**：默认 2048。`two_stage` 模式下，过小的 chunk 会让节点抽取不完整，导致边端点缺失、悬挂边被大量剪除；过大的 chunk 易触发 LLM 上下文上限导致 `None` 结果增多（虽被 `_filter_none_results` 兜底，但有效信息流失）。
- **`max_workers` 与 LLM 限流**：`data_extractor.batch` 的并发由 `max_workers` 控制，实际并发还受 LLM provider 限流约束，建议从 10 起步按响应延迟调整。
- **合并策略选择**：低成本批量场景用 `MERGE_FIELD` 或 `KEEP_EXISTING`；高质量融合用 `LLM.BALANCED`；明确偏向某侧用 `LLM.PREFER_*`；规则明确时用 `LLM.CUSTOM_RULE` 注入领域逻辑。
- **时空图谱的 observation 上下文**：务必显式传入 `observation_time` / `observation_location`，否则默认值（"今天" / "Unknown Location"）会让相对时空表达解析失真。
