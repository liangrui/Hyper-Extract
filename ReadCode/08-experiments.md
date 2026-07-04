# 08 · 实验篇：9 种方法的论文原理、流程推演与代码追踪

> 一句话定位：本篇把 9 种抽取方法逐一拆解——从论文原理到 Mermaid 流程图，再到源码逐行追踪，最后给出输入输出推演与工程化取舍。这是整个代码分析系列的重头戏，目标是让读者看完后既能复现每种方法的算法过程，也能在源码中精确定位每一行关键逻辑。

---

## 一、概述（总）

### 1.1 实验方法论

本篇对 HyperExtract 内置的 9 种抽取方法采取统一的"五段式"分析框架：

1. **论文原理**：追溯每种方法对应的原始论文，讲清核心思想与关键贡献；
2. **算法流程推演**：用 Mermaid 流程图把算法拆成可执行步骤，并配文字逐段注解；
3. **代码追踪**：在源码中定位关键类、方法、字段，给出可点击的文件链接与行号；
4. **输入输出示例**：基于 `examples/zh/sushi.md`（苏轼传记）与 `tests/test_data/zh/general/biography_scientist.md`（祖冲之传记）推演预期输出；
5. **与原论文差异**：点出工程化取舍，例如用 `with_structured_output` 替代迭代精炼、用 SemHash 替代字符串去重等。

### 1.2 实验环境说明

为了规避真实 LLM 调用的费用与时延，本篇**不实际调用 LLM**，而是基于源码逻辑、examples 脚本与 tests 数据进行流程推演。所有"预期输出"均为根据 schema 与 prompt 推断的合理样例，而非真实运行结果。读者若需复现，可参照 [itext2kg_demo.py](file:///workspace/examples/zh/methods/itext2kg_demo.py) 等示例脚本配置 `OPENAI_API_KEY` 后运行。

### 1.3 9 方法论文对照总表

| 方法 | 论文 | 年份 | 核心原理 | AutoType | 流程图重点 |
|------|------|------|----------|----------|------------|
| iText2KG | Loubieu et al., iText2KG | 2024 | 迭代三元组抽取 + 节点消歧，嵌套 schema | AutoGraph | 两阶段：节点→边 |
| iText2KG_Star | iText2KG 增强版 | 2024 | 单阶段抽取 + SemHash 节点匹配 + observation_date | AutoGraph | 单阶段 + 后处理匹配 |
| KG_Gen | Brahmana et al., KG-Gen | 2024 | 灵活 schema + SemHash 语义去重 | AutoGraph | 最简三元组 + 自去重 |
| Atom | Liu et al., ATOM | 2024 | 原子事实驱动 + 证据归因 + 时序字段 | AutoGraph | 三阶段：事实→边→节点 |
| Light_RAG | Guo et al., LightRAG | 2024 | 轻量二元边 + 双层检索 | AutoGraph | 二值边 + CustomRuleMerger |
| Graph_RAG | Edge et al., GraphRAG (Microsoft) | 2024 | 社区检测 + 层次摘要 + global search | AutoGraph | Leiden 社区 + CommunityReport |
| Hyper_RAG | 超图 RAG 变体 | — | n-ary 超边捕获多元关系 | AutoHypergraph | 超边 + sorted tuple key |
| HyperGraph_RAG | HyperGraph-RAG | — | Edge-First 单阶段，知识片段作超边 | AutoHypergraph | md5 哈希 edge key |
| Cog_RAG | Cognitive RAG 双层系统 | — | 双层超图（主题层 + 细节层） | 组合两个 AutoHypergraph | 双层协作 + CustomRuleMerger |

### 1.4 9 方法分类总览

HyperExtract 把 9 种方法分为两大类：**典型方法（4 种）** 聚焦纯知识图谱构建，**RAG 方法（5 种）** 在图谱基础上叠加检索增强。下面用一张总览图展示它们的继承关系与分类。

```mermaid
graph TD
    Root[HyperExtract 9 种方法]
    Root --> Typical[典型方法 4 种]
    Root --> RAG[RAG 方法 5 种]

    Typical --> T1[iText2KG<br/>两阶段·嵌套节点]
    Typical --> T2[iText2KG_Star<br/>单阶段·SemHash]
    Typical --> T3[KG_Gen<br/>最简三元组·SemHash]
    Typical --> T4[Atom<br/>原子事实·证据归因]

    RAG --> R1[Light_RAG<br/>二元边]
    RAG --> R2[Graph_RAG<br/>社区检测·global search]
    RAG --> R3[Hyper_RAG<br/>n-ary 超边]
    RAG --> R4[HyperGraph_RAG<br/>Edge-First]
    RAG --> R5[Cog_RAG<br/>双层超图]

    T1 -.继承.-> AG[AutoGraph]
    T2 -.继承.-> AG
    T3 -.继承.-> AG
    T4 -.继承.-> AG
    R1 -.继承.-> AG
    R2 -.继承.-> AG
    R3 -.继承.-> AH[AutoHypergraph]
    R4 -.继承.-> AH
    R5 -.组合.-> AH
```

上图展示了 9 方法的分类与基类依赖：6 种继承 `AutoGraph`（二元边），3 种基于 `AutoHypergraph`（n-ary 超边）。其中 `Cog_RAG` 是组合模式，内部封装了两个 `AutoHypergraph` 子层。所有方法都通过 [registry.py](file:///workspace/hyperextract/methods/registry.py) 的 `_init_registry()` 统一注册，可用 `get_method(name)` 按名获取。

---

## 二、典型方法实验（分）

### 8.1 iText2KG

#### 8.1.1 论文原理

iText2KG（Loubieu et al., 2024）是一种**迭代式三元组抽取**方法，核心思想是用两阶段策略避免边引用不存在的节点：第一阶段先用 LLM 抽取实体节点（每个节点带 `label` 语义类别与 `name` 唯一名），第二阶段基于已知节点列表抽取关系边。关键贡献是**嵌套 schema**——边内直接包含 `startNode`/`endNode` 完整节点对象，而非仅引用节点 id，这让 LLM 在抽边时能同时校验端点语义。原论文还强调 iterative refinement：当边引用了未抽到的节点时，回头补抽节点再重抽边。

#### 8.1.2 算法流程推演

iText2KG 采用两阶段抽取，下面用流程图展示完整算法过程。

```mermaid
flowchart TD
    A[原始文本] --> B[chunking<br/>RecursiveCharacterTextSplitter]
    B --> C[阶段1: 批量抽节点<br/>NodeListSchema items]
    C --> D[节点池<br/>NodeSchema label+name]
    D --> E[阶段2: 批量抽边<br/>每 chunk 注入 known_nodes 上下文]
    E --> F[EdgeSchema<br/>startNode+name+endNode 嵌套]
    F --> G[merge_batch_data<br/>LLM.BALANCED 合并节点与边]
    G --> H[_prune_dangling_edges<br/>剪除悬挂边]
    H --> I[最终 AutoGraphSchema<br/>nodes + edges]
```

逐步注解：① 文本先用 `RecursiveCharacterTextSplitter`（`chunk_size=2048`、`overlap=256`）切分；② 阶段 1 对每个 chunk 调 `node_extractor.batch` 得到 `NodeListSchema`，其 `items` 是 `NodeSchema` 列表；③ 阶段 2 调 `_extract_edges_batch`，把每个 chunk 对应的节点名拼接成 `known_nodes` 字符串注入 prompt，强制 LLM 只用已知节点；④ `merge_batch_data` 接收 `(nodes_lists, edges_lists)` 元组格式，分别用 `node_merger` 与 `edge_merger` 去重合并；⑤ `_prune_dangling_edges` 兜底剪除端点不在节点池中的边，保证图一致性。

#### 8.1.3 代码追踪

iText2KG 类定义于 [itext2kg.py#L109](file:///workspace/hyperextract/methods/typical/itext2kg.py#L109)，继承 `AutoGraph[NodeSchema, EdgeSchema]`。Schema 是嵌套结构：

- `NodeSchema` 含 `label`（语义类别）与 `name`（唯一名），见 [itext2kg.py#L25-L42](file:///workspace/hyperextract/methods/typical/itext2kg.py#L25)；
- `EdgeSchema` 含 `startNode: NodeSchema`、`endNode: NodeSchema`、`name`（谓词），见 [itext2kg.py#L45-L64](file:///workspace/hyperextract/methods/typical/itext2kg.py#L45)，端点是完整节点对象而非字符串引用。

构造函数 [itext2kg.py#L127-L186](file:///workspace/hyperextract/methods/typical/itext2kg.py#L127) 关键配置：

- `extraction_mode="two_stage"` 强制两阶段；
- `node_key_fn = lambda x: x.name`，`edge_key_fn = lambda x: f"{x.startNode.name}|{x.name}|{x.endNode.name}"`，见 [itext2kg.py#L149-L155](file:///workspace/hyperextract/methods/typical/itext2kg.py#L149)；
- `node_strategy_or_merger=MergeStrategy.LLM.BALANCED` 与 `edge_strategy_or_merger=MergeStrategy.LLM.BALANCED`，用 LLM 智能合并重复项，见 [itext2kg.py#L173-L174](file:///workspace/hyperextract/methods/typical/itext2kg.py#L173)；
- 自定义 prompt `iText2KG_NODE_EXTRACTION_PROMPT` 与 `iText2KG_EDGE_EXTRACTION_PROMPT`，边 prompt 中明确要求"Adhere completely to the provided entities list"，见 [itext2kg.py#L85-L101](file:///workspace/hyperextract/methods/typical/itext2kg.py#L85)。

两阶段抽取的实际逻辑在基类 [graph.py#L510-L571](file:///workspace/hyperextract/types/graph.py#L510) 的 `_extract_data_by_two_stage`，`_extract_edges_batch` 在 [graph.py#L593-L622](file:///workspace/hyperextract/types/graph.py#L593) 把节点名拼成 `known_nodes` 上下文。

#### 8.1.4 输入输出示例

以 [sushi.md](file:///workspace/examples/zh/sushi.md) 苏轼传记为输入，预期输出：

```
节点（NodeSchema）:
  - {label: "Person", name: "苏轼"}
  - {label: "Person", name: "苏洵"}
  - {label: "Person", name: "苏辙"}
  - {label: "Dynasty", name: "北宋"}
  - {label: "Work", name: "赤壁赋"}
  - {label: "Location", name: "黄州"}
  - {label: "Person", name: "欧阳修"}

边（EdgeSchema，嵌套节点）:
  - {startNode:{Person,苏轼}, name:"创作", endNode:{Work,赤壁赋}}
  - {startNode:{Person,苏轼}, name:"出生于", endNode:{Dynasty,北宋}}
  - {startNode:{Person,苏轼}, name:"被贬谪至", endNode:{Location,黄州}}
  - {startNode:{Person,欧阳修}, name:"赏识", endNode:{Person,苏轼}}
```

由于 `LLM.BALANCED` 合并，跨 chunk 出现的"苏轼"会被合并为同一节点，`edge_key_fn` 保证 `(苏轼, 创作, 赤壁赋)` 三元组全局唯一。

#### 8.1.5 与原论文差异

原论文的 iterative refinement（边引用缺失节点时回头补抽）在工程实现中被**两阶段 + `_prune_dangling_edges`** 替代：实现不做迭代补抽，而是直接剪除悬挂边，代价是可能丢失少量边，收益是流程线性、可批量并行。此外，原论文依赖 prompt 约束解码，而 HyperExtract 用 LangChain 的 `with_structured_output(NodeListSchema)` 强制 JSON schema 校验（见 [graph.py#L317-L320](file:///workspace/hyperextract/types/graph.py#L317)），解码鲁棒性显著提升。合并策略上用 `LLM.BALANCED` 替代原论文的简单去重，能智能融合描述字段。

---

### 8.2 iText2KG_Star

#### 8.2.1 论文原理

iText2KG_Star 是 iText2KG 的增强版，核心改动两点：① **单阶段抽取**（one_stage）——直接抽边，从边内嵌套节点派生节点池，省去先抽节点再抽边的两轮 LLM 调用，速度更快；② **SemHash 语义匹配**——用 `match_nodes_and_update_edges` 对节点名做语义相似度合并（如"Elon Musk"与"Musk"），弥补单阶段节点质量略低的缺陷。新增 `EdgeProperties.observation_date` 字段记录观测时序。

#### 8.2.2 算法流程推演

```mermaid
flowchart TD
    A[原始文本] --> B[chunking]
    B --> C[单阶段: 批量抽边<br/>EdgeListSchema items]
    C --> D[EdgeSchema<br/>startNode+endNode+name+properties]
    D --> E[后处理: 设置 observation_date<br/>= 当前时间]
    E --> F[从边派生节点<br/>startNode/endNode 入池]
    F --> G[merge_batch_data<br/>KEEP_EXISTING 合并]
    G --> H[_prune_dangling_edges]
    H --> I[match_nodes_and_update_edges<br/>SemHash 语义去重 threshold=0.8]
    I --> J[最终图]
```

逐步注解：① 单阶段直接调 `edge_extractor.batch`，每个 chunk 产出一组 `EdgeSchema`；② 后处理遍历每条边，把 `edge.properties.observation_date` 设为当前 `datetime.now()`，见 [itext2kg_star.py#L239-L242](file:///workspace/hyperextract/methods/typical/itext2kg_star.py#L239)；③ 派生节点：`derived_nodes.append(edge.startNode)` 与 `edge.endNode`，见 [itext2kg_star.py#L245-L246](file:///workspace/hyperextract/methods/typical/itext2kg_star.py#L245)；④ `merge_batch_data` 用 `KEEP_EXISTING` 策略（保留先入者，不做 LLM 合并）；⑤ 可选调 `match_nodes_and_update_edges`：用 `embedder.embed_documents` 生成节点名向量，`SemHash.from_embeddings` 初始化，`self_deduplicate(threshold)` 找相似对，构建 `old_name → new_name` 映射，同步更新节点名与边端点引用。

#### 8.2.3 代码追踪

iText2KG_Star 定义于 [itext2kg_star.py#L110](file:///workspace/hyperextract/methods/typical/itext2kg_star.py#L110)。关键差异点：

- `EdgeProperties` 类含 `observation_date: Optional[str]`，见 [itext2kg_star.py#L48-L58](file:///workspace/hyperextract/methods/typical/itext2kg_star.py#L48)；
- `EdgeSchema` 多了 `properties: EdgeProperties` 字段，见 [itext2kg_star.py#L81-L83](file:///workspace/hyperextract/methods/itext2kg_star.py)；
- **重写 `_extract_data`** 实现单阶段流程，见 [itext2kg_star.py#L201-L259](file:///workspace/hyperextract/methods/typical/itext2kg_star.py#L201)，这是与 iText2KG 最大的代码差异；
- `MergeStrategy.KEEP_EXISTING` 见 [itext2kg_star.py#L184-L185](file:///workspace/hyperextract/methods/typical/itext2kg_star.py#L184)；
- `match_nodes_and_update_edges` 方法见 [itext2kg_star.py#L263-L339](file:///workspace/hyperextract/methods/typical/itext2kg_star.py#L263)，核心是用 `SemHash.from_embeddings` + `self_deduplicate`，构建映射后同步更新节点与边端点（[itext2kg_star.py#L320-L330](file:///workspace/hyperextract/methods/typical/itext2kg_star.py#L320)）。

#### 8.2.4 输入输出示例

输入 "Elon Musk is the CEO of SpaceX. Musk leads Tesla."（docstring 示例），单阶段抽取后：

```
边（含 observation_date）:
  - {startNode:{Person,Elon Musk}, name:"is_CEO_of", endNode:{Organization,SpaceX}, properties:{observation_date:"2026-07-04 10:30:00"}}
  - {startNode:{Person,Musk}, name:"leads", endNode:{Organization,Tesla}, properties:{observation_date:"2026-07-04 10:30:00"}}

match_nodes_and_update_edges(threshold=0.85) 后:
  - {Person,Elon Musk} 与 {Person,Musk} 合并 → 统一为 Elon Musk
  - 节点数 4 → 3，边端点引用同步更新
```

#### 8.2.5 与原论文差异

单阶段以速度换质量：少一轮 LLM 调用，但节点命名一致性下降（同一实体可能被抽成"Musk"与"Elon Musk"）。工程上用 SemHash 后处理补救，threshold 默认 0.8。`observation_date` 是工程增强字段，原论文无此概念，用于支持时序查询。`KEEP_EXISTING` 合并策略避免 LLM 二次调用，但牺牲了描述融合能力。

---

### 8.3 KG_Gen

#### 8.3.1 论文原理

KG-Gen（Brahmana et al., 2024）主打**灵活 schema** 与**语义去重**。它用最简三元组 `EdgeSchema{subject, predicate, object}`（subject/object 是纯字符串，不是嵌套节点对象），节点 schema 也极简到只有 `name`。核心贡献是用 **SemHash 语义相似度**而非字符串匹配去重节点——例如"苹果公司"与"Apple Inc."在向量空间相近即可合并，这在跨 chunk、跨语言场景下至关重要。

#### 8.3.2 算法流程推演

```mermaid
flowchart TD
    A[原始文本] --> B[chunking]
    B --> C[阶段1: 抽节点<br/>NodeSchema name only]
    C --> D[阶段2: 抽三元组<br/>subject+predicate+object]
    D --> E[merge_batch_data<br/>KEEP_EXISTING]
    E --> F[_prune_dangling_edges]
    F --> G{用户调用}
    G --> H[deduplicate threshold=0.9<br/>返回新实例]
    G --> I[self_deduplicate threshold=0.9<br/>原地修改]
    H --> J[_deduplicate_graph<br/>SemHash.from_records]
    I --> J
    J --> K[构建 old→new 映射<br/>重映射 nodes 与 edges]
    K --> L[最终去重图]
```

逐步注解：① 两阶段抽取与 iText2KG 类似，但 schema 极简；② `merge_batch_data` 用 `KEEP_EXISTING`；③ 去重是**用户显式调用**的方法，不在 `feed_text` 流程内——`deduplicate(threshold)` 返回新实例（深拷贝 + 去重），`self_deduplicate(threshold)` 原地修改；④ `_deduplicate_graph` 内部用 `embedder.embed_documents` 生成节点名向量，`SemHash.from_records` 初始化，`self_deduplicate(threshold)` 找重复对，构建 `mapping`，重映射节点名与边端点（`edge.subject`、`edge.object`），见 [kg_gen.py#L218-L223](file:///workspace/hyperextract/methods/typical/kg_gen.py#L218)。

#### 8.3.3 代码追踪

KG_Gen 定义于 [kg_gen.py#L89](file:///workspace/hyperextract/methods/typical/kg_gen.py#L89)。

- `NodeSchema` 只有 `name` 字段，见 [kg_gen.py#L26-L31](file:///workspace/hyperextract/methods/typical/kg_gen.py#L26)；
- `EdgeSchema{subject, predicate, object}` 全字符串，见 [kg_gen.py#L34-L45](file:///workspace/hyperextract/methods/typical/kg_gen.py#L34)；
- `edge_key_fn = lambda x: f"{x.subject}|{x.predicate}|{x.object}"`，见 [kg_gen.py#L132](file:///workspace/hyperextract/methods/typical/kg_gen.py#L132)；
- `extraction_mode="two_stage"`，`MergeStrategy.KEEP_EXISTING`，见 [kg_gen.py#L148-L154](file:///workspace/hyperextract/methods/typical/kg_gen.py#L148)；
- 去重核心 `_deduplicate_graph` 见 [kg_gen.py#L168-L224](file:///workspace/hyperextract/methods/typical/kg_gen.py#L168)，`deduplicate` 见 [kg_gen.py#L226-L259](file:///workspace/hyperextract/methods/typical/kg_gen.py#L226)，`self_deduplicate` 见 [kg_gen.py#L261-L293](file:///workspace/hyperextract/methods/typical/kg_gen.py#L261)。

#### 8.3.4 输入输出示例

输入苏轼传记，预期：

```
节点: [{name:"苏轼"},{name:"苏洵"},{name:"苏辙"},{name:"北宋"},{name:"赤壁赋"}...]
边: [
  {subject:"苏轼", predicate:"创作", object:"赤壁赋"},
  {subject:"苏轼", predicate:"出生于", object:"北宋"},
  {subject:"苏洵", predicate:"是父亲", object:"苏轼"}
]

self_deduplicate(threshold=0.85) 后:
  若某 chunk 抽出 {name:"苏东坡"}，与 {name:"苏轼"} 语义相似度 >0.85
  → 合并为 "苏轼"，相关边 subject 同步更新
```

#### 8.3.5 与原论文差异

SemHash 替代原论文的去重逻辑（原论文可能用字符串归一化或 embedding 阈值），SemHash 内部封装了 embedding + 近邻搜索，开箱即用。最简 schema（无 label/description）提高灵活性但损失语义丰富度，适合对图谱结构要求低、只需快速问答的场景。去重是**可选后处理**而非内建流程，给用户更多控制权。

---

### 8.4 Atom

#### 8.4.1 论文原理

ATOM（Liu et al., 2024）是**原子事实驱动的时序知识图谱**方法，核心创新是"先抽原子事实，再从事实派生边"。原子事实（atomic fact）是不可再分的事实陈述，例如"苏轼于1080年抵达黄州"。从原子事实派生边时，每条边携带 `atomic_facts` 字段——**证据归因**，记录支撑该边的原文句子，实现可追溯。同时引入时序字段 `t_start`/`t_end`/`t_obs`，捕获关系的时间范围与抽取时间戳。

#### 8.4.2 算法流程推演

Atom 是最复杂的典型方法，采用三阶段流程（facts → edges → nodes），重点详写。

```mermaid
flowchart TD
    A[原始文本] --> B[chunking]
    B --> C[阶段1: 抽原子事实<br/>AtomicFactSchema atomic_fact list]
    C --> D[合并所有事实 all_facts]
    D --> E[事实分块<br/>facts_per_chunk=10 + chunk_size 双约束]
    E --> F[阶段2: 从事实块抽边<br/>EdgeSchema 含 t_start/t_end/t_obs/atomic_facts]
    F --> G[后处理: 设置 t_obs=抽取时间]
    G --> H[阶段3: 从边派生节点<br/>startNode/endNode]
    H --> I[merge_batch_data<br/>CustomRuleMerger 合并边]
    I --> J[_prune_dangling_edges]
    J --> K[match_nodes_and_update_edges<br/>SemHash 节点去重]
    K --> L[最终时序图]
```

逐步注解三阶段：

**阶段 1（事实抽取）**：对每个 chunk 调 `fact_chain.batch`（`ChatPromptTemplate | llm.with_structured_output(AtomicFactSchema)`），见 [atom.py#L432-L446](file:///workspace/hyperextract/methods/typical/atom.py#L432)。prompt 要求把复合句拆成单事实陈述，把"today/yesterday"等相对时间解析为绝对日期（基于 `observation_time`），见 [atom.py#L142-L203](file:///workspace/hyperextract/methods/typical/atom.py#L142)。

**阶段 2（事实分块 + 边抽取）**：合并所有事实后，按 `facts_per_chunk=10` 与 `chunk_size` 双约束重新分块（每条事实前缀 `[Fact i]: `），见 [atom.py#L465-L500](file:///workspace/hyperextract/methods/typical/atom.py#L465)。然后对每个事实块调 `edge_extractor.batch`，prompt 要求为每条边填充 `t_start`/`t_end`/`atomic_facts`，且 `atomic_facts` 必须**逐字复制**原文，见 [atom.py#L206-L272](file:///workspace/hyperextract/methods/typical/atom.py#L206)。

**阶段 3（后处理 + 派生节点 + 合并）**：每条边设置 `t_obs=[obs_date_str]`，从 `edge.startNode`/`endNode` 派生节点，见 [atom.py#L516-L531](file:///workspace/hyperextract/methods/typical/atom.py#L516)。边合并用 `CustomRuleMerger` + `EDGE_MERGE_RULE`，规则要求 `t_start`/`t_end`/`atomic_facts` 收集所有去重值，见 [atom.py#L280-L292](file:///workspace/hyperextract/methods/typical/atom.py#L280)。

#### 8.4.3 代码追踪

Atom 定义于 [atom.py#L299](file:///workspace/hyperextract/methods/typical/atom.py#L299)。

- `AtomicFactSchema{atomic_fact: list[str]}` 见 [atom.py#L29-L36](file:///workspace/hyperextract/methods/typical/atom.py#L29)；
- `EdgeSchema` 含 `startNode`/`endNode`/`name`/`t_start`/`t_end`/`t_obs`/`atomic_facts`，时序与证据字段见 [atom.py#L61-L134](file:///workspace/hyperextract/methods/typical/atom.py#L61)；
- `EDGE_MERGE_RULE` 自定义合并模板，见 [atom.py#L280-L292](file:///workspace/hyperextract/methods/typical/atom.py#L280)；
- `CustomRuleMerger` 实例化见 [atom.py#L365-L370](file:///workspace/hyperextract/methods/typical/atom.py#L365)，节点用 `LLM.BALANCED`、边用 `edge_merger`；
- 重写 `_extract_data` 实现三阶段，见 [atom.py#L402-L539](file:///workspace/hyperextract/methods/typical/atom.py#L402)；
- `match_nodes_and_update_edges` 见 [atom.py#L543-L619](file:///workspace/hyperextract/methods/typical/atom.py#L543)，逻辑同 iText2KG_Star。

#### 8.4.4 输入输出示例

以 [biography_scientist.md](file:///workspace/tests/test_data/zh/general/biography_scientist.md) 祖冲之传记为输入：

```
阶段1 原子事实:
  - "祖冲之于429年出生于范阳郡遒县"
  - "祖冲之的曾祖父祖台之官至侍中"
  - "祖冲之在数学上最杰出的贡献是圆周率计算"

阶段2 边（含时序与证据）:
  {
    startNode:{Person,祖冲之}, name:"出生于",
    endNode:{Location,范阳郡遒县},
    t_start:["0429-01-01"], t_end:[],
    t_obs:["2026-07-04"],
    atomic_facts:["祖冲之于429年出生于范阳郡遒县"]
  }
  {
    startNode:{Person,祖冲之}, name:"研究",
    endNode:{Concept,圆周率},
    t_start:[], t_end:[],
    t_obs:["2026-07-04"],
    atomic_facts:["祖冲之在数学上最杰出的贡献是圆周率计算"]
  }
```

`atomic_facts` 字段让每条边可溯源到原文句子，`t_start`/`t_end` 支持时序查询（如"祖冲之 450 年后在做什么"）。

#### 8.4.5 与原论文差异

证据归因字段 `atomic_facts` 是工程化落地，原论文强调"原子事实"概念但未必显式存储证据字符串。SemHash 节点匹配（`match_nodes_and_update_edges`）替代原论文的去重逻辑。时序字段 `t_start`/`t_end` 用 `list[str]` 而非单值，支持多时间段（如多次任职同一职位）。`EDGE_MERGE_RULE` 用 LLM 智能合并时序与证据列表，比简单拼接更鲁棒。三阶段流程（facts → edges → nodes）是 HyperExtract 对原论文"原子事实优先"理念的严格实现。

---

## 三、RAG 方法实验（分）

### 8.5 Light_RAG

#### 8.5.1 论文原理

LightRAG（Guo et al., 2024）是**轻量级图谱 RAG**，核心思想是用最简单的二元边（`source → target`）构建图谱，结合双层检索（entity 检索 + relation 检索）实现快速 RAG。关键贡献是速度/质量平衡——比 GraphRAG 简单（无社区检测），比朴素 RAG 强（有图结构）。原论文还涉及 incremental update，但 HyperExtract 实现做了简化。

#### 8.5.2 算法流程推演

```mermaid
flowchart TD
    A[原始文本] --> B[chunking]
    B --> C[阶段1: 抽实体<br/>NodeSchema name+type+description]
    C --> D[阶段2: 抽二元边<br/>source+target+description+keywords+strength]
    D --> E[merge_batch_data<br/>CustomRuleMerger 合并]
    E --> F[_prune_dangling_edges]
    F --> G[build_index<br/>node_index + edge_index]
    G --> H[检索: search query<br/>双层 top_k_nodes + top_k_edges]
    H --> I[chat: 拼接 context → LLM 生成]
```

逐步注解：① 两阶段抽取，节点带 `description` 富文本；② `edge_key_fn = lambda x: f"{x.source}->{x.target}"`，按有向二元对去重，见 [light_rag.py#L157](file:///workspace/hyperextract/methods/rag/light_rag.py#L157)；③ 合并用 `CustomRuleMerger` + `Light_RAG_NODE_MERGE_RULE`/`Light_RAG_EDGE_MERGE_RULE`，节点合并"综合描述"，边合并"keywords 去重 + strength 取平均"，见 [light_rag.py#L89-L109](file:///workspace/hyperextract/methods/rag/light_rag.py#L89)；④ 检索时 `search` 返回 `(nodes, edges)` 双层结果，`chat` 把两者拼成 context 喂给 LLM。

#### 8.5.3 代码追踪

Light_RAG 定义于 [light_rag.py#L116](file:///workspace/hyperextract/methods/rag/light_rag.py#L116)。

- `NodeSchema{name, type, description}` 见 [light_rag.py#L17-L26](file:///workspace/hyperextract/methods/rag/light_rag.py#L17)；
- `EdgeSchema{source, target, description, keywords, strength}` 见 [light_rag.py#L34-L49](file:///workspace/hyperextract/methods/rag/light_rag.py#L34)，`strength` 是 1-10 整数；
- 两个 `CustomRuleMerger` 实例见 [light_rag.py#L165-L178](file:///workspace/hyperextract/methods/rag/light_rag.py#L165)；
- `extraction_mode="two_stage"`，见 [light_rag.py#L190](file:///workspace/hyperextract/methods/rag/light_rag.py#L190)；
- `edge_label_extractor=lambda x: f"{x.description[:5]}..."` 取描述前 5 字符作标签，见 [light_rag.py#L202](file:///workspace/hyperextract/methods/rag/light_rag.py#L202)。

#### 8.5.4 输入输出示例

输入苏轼传记，`chat("苏轼在杭州做了什么？")` 推演：

```
节点: [{name:"苏轼",type:"person",description:"北宋文学家..."},
       {name:"杭州",type:"geo",description:"苏轼两次任职之地..."},
       {name:"苏堤",type:"object",description:"苏轼主持修筑的堤坝..."}]
边: [{source:"苏轼",target:"杭州",description:"任知州",keywords:"任职,治理",strength:9},
     {source:"苏轼",target:"苏堤",description:"主持修筑",keywords:"工程,水利",strength:8}]

检索: query="苏轼在杭州做了什么" → 命中 苏轼/杭州/苏堤 节点 + 上述边
chat: 拼接 context → LLM 生成 "苏轼在杭州任知州期间主持修筑苏堤..."
```

#### 8.5.5 与原论文差异

简化版实现，去除了原论文的 incremental update 复杂度（HyperExtract 用 `feed_text` 增量合并替代）。`strength` 字段是工程增强（原论文未必有数值强度），用于合并时取平均与社区检测加权。`keywords` 字段支持关键词检索增强。

---

### 8.6 Graph_RAG（重点详写）

#### 8.6.1 论文原理

Microsoft GraphRAG（Edge et al., 2024）是图谱 RAG 的里程碑，核心解决传统 RAG 在**整体性查询**上的失败。传统 RAG 用向量检索 top-k 片段，对"文档主要主题是什么""全文档涉及哪些人物关系网络"这类需要全局视角的查询无能为力。GraphRAG 的方案是：① 用 Leiden 算法对图谱做**社区检测**，把节点聚成社区；② 每个社区用 LLM 生成 **CommunityReport** 摘要；③ 查询时先检索相关社区报告再做 **global search**（map-reduce 综合多个社区报告）。关键贡献是社区层次摘要让 LLM 能"鸟瞰"全局。

#### 8.6.2 算法流程推演

Graph_RAG 流程最复杂，用两张图分别展示"构建阶段"与"查询阶段"。

**构建阶段流程图**：

```mermaid
flowchart TD
    A[原始文本] --> B[chunking]
    B --> C[阶段1: 抽实体 NodeSchema]
    C --> D[阶段2: 抽二元边 EdgeSchema source+target+description+strength]
    D --> E[merge_batch_data<br/>CustomRuleMerger 合并]
    E --> F[_prune_dangling_edges]
    F --> G[build_communities level=0]
    G --> H[构建 NetworkX Graph<br/>node=name, edge weight=strength]
    H --> I[hierarchical_leiden<br/>graspologic 社区检测 max_cluster_size=100]
    I --> J[层次聚类<br/>_community_hierarchy level→cid→nodes]
    J --> K[每个社区生成 CommunityReport<br/>COMMUNITY_REPORT_PROMPT]
    K --> L[community_reports dict<br/>cid → CommunityReport title+summary+rating+findings]
```

**查询阶段流程图**：

```mermaid
flowchart TD
    M[用户 query] --> N{use_community?}
    N -- False --> O[super().search<br/>普通双层检索]
    N -- True --> P[_global_search_impl]
    P --> Q{community_reports<br/>是否为空?}
    Q -- 是 --> R[自动调 build_communities]
    Q -- 否 --> S[_get_community_context_for_query]
    R --> S
    S --> T[按 rating 降序取 top 3 报告]
    T --> U[super().search 检索 nodes+edges]
    U --> V[返回 nodes + edges + community_context]
```

构建阶段注解：① 抽边后构建 `nx.Graph`，边权 `weight=float(edge.strength)`，见 [graph_rag.py#L387-L398](file:///workspace/hyperextract/methods/rag/graph_rag.py#L387)；② 调 `graspologic.partition.hierarchical_leiden(G_leiden, max_cluster_size=100)`，先移除孤立节点避免警告，见 [graph_rag.py#L416-L429](file:///workspace/hyperextract/methods/rag/graph_rag.py#L416)；③ 结果按 `level` 分组，`cluster_id=f"LEVEL_{lvl}_CID_{cluster}"`，存入 `_community_hierarchy` 与 `_node_to_community`，见 [graph_rag.py#L432-L454](file:///workspace/hyperextract/methods/rag/graph_rag.py#L432)；④ 对每个社区用 `COMMUNITY_REPORT_PROMPT` 调 LLM 生成 `CommunityReport`，社区内边要求 source 与 target 都在社区内（strict），见 [graph_rag.py#L486-L516](file:///workspace/hyperextract/methods/rag/graph_rag.py#L486)。

查询阶段注解：① `search(query, use_community=True)` 走 `_global_search_impl`，见 [graph_rag.py#L537-L561](file:///workspace/hyperextract/methods/rag/graph_rag.py#L537)；② 若无社区报告自动调 `build_communities`；③ `_get_community_context_for_query` 按 `rating` 降序取 top 3 报告摘要，见 [graph_rag.py#L580-L594](file:///workspace/hyperextract/methods/rag/graph_rag.py#L580)；④ 同时调 `super().search` 做普通检索，返回 `(nodes, edges, community_context)` 三元组。

#### 8.6.3 代码追踪

Graph_RAG 定义于 [graph_rag.py#L198](file:///workspace/hyperextract/methods/rag/graph_rag.py#L198)。

- `CommunityFinding{summary, explanation}` 与 `CommunityReport{title, summary, rating, findings, id, key_entities}` 见 [graph_rag.py#L79-L97](file:///workspace/hyperextract/methods/rag/graph_rag.py#L79)；
- `edge_key_fn = lambda x: (x.source, x.target)`（元组，非字符串），见 [graph_rag.py#L235](file:///workspace/hyperextract/methods/rag/graph_rag.py#L235)；
- `build_communities(level=0)` 见 [graph_rag.py#L368-L531](file:///workspace/hyperextract/methods/rag/graph_rag.py#L368)，是核心方法；
- `_global_search_impl` 见 [graph_rag.py#L563-L578](file:///workspace/hyperextract/methods/rag/graph_rag.py#L563)；
- 重写 `search` 加 `use_community` 参数，见 [graph_rag.py#L537-L561](file:///workspace/hyperextract/methods/rag/graph_rag.py#L537)；
- `dump`/`load` 额外持久化 `community_data.json`，见 [graph_rag.py#L297-L349](file:///workspace/hyperextract/methods/rag/graph_rag.py#L297)；
- 依赖 `graspologic` 与 `networkx`，`HAS_GRASPOLOGIC` 标志位优雅降级，见 [graph_rag.py#L16-L21](file:///workspace/hyperextract/methods/rag/graph_rag.py#L16)。

#### 8.6.4 输入输出示例

以苏轼长篇传记为输入，推演社区划分与 CommunityReport：

```
图谱节点 ~30（苏轼/苏洵/苏辙/欧阳修/王安石/黄州/杭州/赤壁赋/苏堤...）
图谱边 ~40（苏轼-创作-赤壁赋, 苏轼-被贬-黄州, 苏轼-修筑-苏堤...）

build_communities(level=0) 后假设检测到 3 个社区:
  COMMUNITY_0: {苏轼,苏洵,苏辙,欧阳修,王安石}  # 文坛政坛关系网
    CommunityReport: title="北宋文坛与政争", summary="...", rating:8.5,
    findings:[{summary:"三苏与欧阳修的师生关系",explanation:"..."}]
  COMMUNITY_1: {苏轼,黄州,杭州,苏堤,西湖}  # 地方治理
    CommunityReport: title:"苏轼的地方治理", rating:7.8
  COMMUNITY_2: {苏轼,赤壁赋,念奴娇,定风波}  # 文学创作
    CommunityReport: title:"苏轼的文学创作", rating:9.0

_global_search_impl("文档主要涉及哪些主题？"):
  按 rating 取 top 3 报告 → LLM 综合 → "本文主要涉及三大主题：北宋文坛政争、地方治理、文学创作..."
```

#### 8.6.5 与原论文差异

基于 Nano-GraphRAG 实现而非 Microsoft 原版（原版更重，含 entity claim 抽取等步骤）。社区检测用 `graspologic.hierarchical_leiden` 而非原论文自定义实现，graspologic 是成熟库。`CommunityReport` schema 含 `rating` 字段（原论文也有 importance rating），用于查询时排序。`_global_search_impl` 简化了原论文的 map-reduce（原版每个社区报告单独生成 partial answer 再 reduce），这里直接取 top 3 报告拼 context。`max_cluster_size=100` 是工程参数，避免单社区过大。

---

### 8.7 Hyper_RAG

#### 8.7.1 论文原理

Hyper_RAG 是**超图 RAG 变体**，用 n-ary 超边（连接 2+ 实体）捕获多元关系。二元边只能表达"A 与 B 的关系"，但现实中"苏轼、苏洵、苏辙三人同属三苏"是三方关系，用超边 `participants=[苏轼,苏洵,苏辙]` 更自然。核心思想是超边比二元边更丰富，能保留事件的多元参与者结构。

#### 8.7.2 算法流程推演

```mermaid
flowchart TD
    A[原始文本] --> B[chunking]
    B --> C[阶段1: 抽实体 NodeSchema]
    C --> D[阶段2: 抽超边<br/>EdgeSchema participants list + description + keywords + strength]
    D --> E[merge_batch_data<br/>CustomRuleMerger 合并]
    E --> F[_prune_dangling_edges<br/>超图版剪除]
    F --> G[build_index]
    G --> H[检索: search_nodes + search_edges]
    H --> I[chat: 拼接 context → LLM]
```

逐步注解：① 继承 `AutoHypergraph` 而非 `AutoGraph`，超边用 `participants: List[str]`；② `edge_key_fn = lambda x: tuple(sorted(x.participants))`，排序后转元组作 key，保证 `{A,B}` 与 `{B,A}` 视为同一超边，见 [hyper_rag.py#L158](file:///workspace/hyperextract/methods/rag/hyper_rag.py#L158)；③ `nodes_in_edge_fn = lambda x: x.participants`（返回 list，超边端点是多元素），见 [hyper_rag.py#L161](file:///workspace/hyperextract/methods/rag/hyper_rag.py#L161)；④ 两阶段抽取，prompt 要求"Ensure every edge has at least 2 participants"。

#### 8.7.3 代码追踪

Hyper_RAG 定义于 [hyper_rag.py#L120](file:///workspace/hyperextract/methods/rag/hyper_rag.py#L120)，继承 `AutoHypergraph[NodeSchema, EdgeSchema]`。

- `EdgeSchema{participants: List[str], description, keywords: List[str], strength}` 见 [hyper_rag.py#L35-L51](file:///workspace/hyperextract/methods/rag/hyper_rag.py#L35)；
- `Hyper_RAG_EDGE_MERGE_RULE` 合并策略：participants 保留、description 综合、keywords 去重合并、strength 取平均，见 [hyper_rag.py#L103-L113](file:///workspace/hyperextract/methods/rag/hyper_rag.py#L103)；
- `extraction_mode="two_stage"`，见 [hyper_rag.py#L189](file:///workspace/hyperextract/methods/rag/hyper_rag.py#L189)。

#### 8.7.4 输入输出示例

输入苏轼传记中"三苏"段落，推演：

```
节点: [{name:"苏轼"},{name:"苏洵"},{name:"苏辙"},{name:"三苏"}]
超边:
  - {participants:["苏轼","苏洵","苏辙"], description:"并称三苏,同列唐宋八大家",
     keywords:["家族","文学"], strength:9}
  - {participants:["苏轼","佛印"], description:"八风吹不动典故",
     keywords:["友谊","禅机"], strength:7}

edge_key: tuple(sorted(["苏轼","苏洵","苏辙"])) = ("苏洵","苏轼","苏辙")
  → 保证跨 chunk 抽出的"三苏"超边去重为同一条
```

#### 8.7.5 与原论文差异

n-ary 严格模式：prompt 强制 "at least 2 participants"，不允许退化成二元边。`tuple(sorted(participants))` 作 key 是无序集合语义（超边无方向），与 Light_RAG 的有向 `source->target` 形成对比。若无明确论文支撑，本方法应理解为 HyperExtract 对超图 RAG 的工程实现变体。

---

### 8.8 HyperGraph_RAG

#### 8.8.1 论文原理

HyperGraph_RAG 采用 **Edge-First 单阶段**超图构建范式，核心创新是以"知识片段（knowledge_segment）"为单位作超边——每个知识片段是一句完整的语义单元（句子或事件描述），md5 哈希作 edge key。与 Hyper_RAG 的"先抽实体再抽超边"不同，HyperGraph_RAG 直接抽知识片段，从片段内的 `related_entities` 派生节点，单阶段完成。这种范式保留了原文的语义完整性。

#### 8.8.2 算法流程推演

```mermaid
flowchart TD
    A[原始文本] --> B[chunking]
    B --> C[单阶段: 抽知识片段作超边<br/>EdgeSchema knowledge_segment + completeness_score + related_entities]
    C --> D[每个超边内含 related_entities: List NodeSchema]
    D --> E[从 related_entities 派生节点]
    E --> F[merge_batch_data<br/>LLM.BALANCED 合并]
    F --> G[_prune_dangling_edges]
    G --> H[最终超图]
```

逐步注解：① 单阶段调 `edge_extractor.invoke/batch`，每个 chunk 产出一组 `EdgeSchema`；② 每条超边的 `related_entities` 是 `List[NodeSchema]`（嵌套节点对象，非字符串），见 [hypergraph_rag.py#L61-L63](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py#L61)；③ 派生节点：`cur_nodes.extend(data.related_entities)`，见 [hypergraph_rag.py#L275](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py#L275)；④ `edge_key_fn = lambda x: md5(x.knowledge_segment.encode()).hexdigest()`，用知识片段文本的 md5 哈希作 key，见 [hypergraph_rag.py#L206](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py#L206)；⑤ **重写 `_extract_data`** 实现单阶段，见 [hypergraph_rag.py#L236-L284](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py#L236)。

#### 8.8.3 代码追踪

HyperGraph_RAG 定义于 [hypergraph_rag.py#L152](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py#L152)。

- `NodeSchema{name, type, description, key_score}`，`key_score` 是 0-100 重要性分，见 [hypergraph_rag.py#L27-L41](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py#L27)；
- `EdgeSchema{knowledge_segment, completeness_score, related_entities: List[NodeSchema]}`，见 [hypergraph_rag.py#L49-L63](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py#L49)；
- `MergeStrategy.LLM.BALANCED` 用于节点与边，见 [hypergraph_rag.py#L221-L222](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py#L221)；
- `_extract_data` 中对 None 结果做防御性检查 `if raw_hyperedges and raw_hyperedges.items`，见 [hypergraph_rag.py#L272](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py#L272)，这与 [test_hypergraph_rag.py](file:///workspace/tests/methods/test_hypergraph_rag.py) 的 `test_extract_data_handles_none_chunk` 测试对应。

#### 8.8.4 输入输出示例

参考 [test_hypergraph_rag.py](file:///workspace/tests/methods/test_hypergraph_rag.py)，输入 "Alex clenched his jaw, the buzz of frustration dull against the backdrop of Taylor's authoritarian certainty."（prompt few-shot 示例），推演：

```
超边（知识片段）:
  {
    knowledge_segment: "Alex clenched his jaw, the buzz of frustration dull against the backdrop of Taylor's authoritarian certainty.",
    completeness_score: 8,
    related_entities: [
      {name:"Alex", type:"person", description:"Alex is a person displaying frustration...", key_score:90},
      {name:"Taylor", type:"person", description:"Taylor is a person exhibiting authoritarian certainty...", key_score:85}
    ]
  }

edge_key: md5("Alex clenched his jaw...".encode()).hexdigest() = "a1b2c3..."
派生节点: [Alex, Taylor]
```

#### 8.8.5 与原论文差异

Edge-First 范式是核心创新——以知识片段（语义单元）而非关系作超边，保留了原文上下文。`md5` 哈希作 key 保证相同文本片段全局唯一，但不同 chunk 抽出语义相同但文字不同的片段不会合并（md5 是字符串精确匹配）。`key_score` 与 `completeness_score` 是工程化质量分，可用于检索排序。None 防御性检查是工程鲁棒性增强，对应单元测试。

---

### 8.9 Cog_RAG（重点详写）

#### 8.9.1 论文原理

Cog_RAG 是**认知启发的双层超图 RAG 系统**，模拟人类"先宏观后微观"的认知过程。宏观层（ThemeLayer）用 **Theme-First / Edge-First** 抽主题超边 `ThemeSchema{participants, description}`，捕获文档的叙事弧与主旨；微观层（DetailLayer）用 **Entity-First / Two-Stage** 抽实体超边 `EdgeSchema{participants, description, keywords, strength}`，捕获具体实体关系。两层协作：查询时先检索主题（宏观上下文），再检索实体（微观细节），拼成认知式 context 喂给 LLM。关键贡献是双层抽象 + `CustomRuleMerger` 自定义合并。

#### 8.9.2 算法流程推演

Cog_RAG 是最复杂的系统，用两张图展示"构建流程"与"双层协作时序"。

**构建流程图**：

```mermaid
flowchart TD
    A[原始文本] --> B[chunking]
    B --> T[ThemeLayer 主题层]
    B --> D[DetailLayer 细节层]

    T --> T1[Edge-First 单阶段<br/>抽 ThemeSchema]
    T1 --> T2[主题超边 participants: List NodeSchema + description]
    T2 --> T3[CustomRuleMerger<br/>COG_RAG_THEME_MERGE_RULE 合并]
    T3 --> T4[md5 description 哈希作 edge_key]
    T4 --> T5[_prune_dangling_edges]

    D --> D1[Two-Stage 两阶段<br/>先抽节点再抽超边]
    D1 --> D2[实体超边 participants list + description + keywords + strength]
    D2 --> D3[CustomRuleMerger<br/>COG_RAG_EDGE_MERGE_RULE 合并]
    D3 --> D4[tuple sorted participants 作 edge_key]
    D4 --> D5[_prune_dangling_edges]

    T5 --> OUT[Cog_RAG 持有 theme_layer + detail_layer]
    D5 --> OUT
    OUT --> IDX[build_index 双层索引]
```

**双层协作时序图**：

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as Cog_RAG
    participant TL as ThemeLayer
    participant DL as DetailLayer
    participant L as LLM

    U->>C: chat(query)
    C->>C: search(query)
    C->>TL: search_edges(query, top_k_themes)
    TL-->>C: themes [ThemeSchema...]
    C->>DL: search_nodes(query, top_k_entities)
    DL-->>C: entities [NodeSchema...]
    C->>C: 拼接 MACRO THEMES + MICRO ENTITIES context
    C->>L: invoke(context, query)
    L-->>C: 答案
    C-->>U: 答案
```

构建流程注解：① `Cog_RAG` 是组合类（不继承 AutoHypergraph），持有 `theme_layer` 与 `detail_layer` 两个 `AutoHypergraph` 实例，见 [cog_rag.py#L342-L380](file:///workspace/hyperextract/methods/rag/cog_rag.py#L342)；② `Cog_RAG_ThemeLayer` 用 Edge-First（重写 `_extract_data`，仿 HyperGraph_RAG），`edge_key_fn = lambda x: md5(x.description.encode()).hexdigest()`，见 [cog_rag.py#L192](file:///workspace/hyperextract/methods/rag/cog_rag.py#L192)；③ `Cog_RAG_DetailLayer` 用 Two-Stage（`extraction_mode="two_stage"`），`edge_key_fn = lambda x: tuple(sorted(x.participants))`，见 [cog_rag.py#L298](file:///workspace/hyperextract/methods/rag/cog_rag.py#L298)；④ `feed_text` 同时喂给两层，见 [cog_rag.py#L384-L392](file:///workspace/hyperextract/methods/rag/cog_rag.py#L384)。

时序图注解：`search` 先从 ThemeLayer 检索主题（`search_edges`），再从 DetailLayer 检索实体（`search_nodes`），返回 `{"themes":..., "entities":...}`，见 [cog_rag.py#L401-L415](file:///workspace/hyperextract/methods/rag/cog_rag.py#L401)。`chat` 把主题拼成 "MACRO THEMES" 段、实体拼成 "MICRO ENTITIES" 段，喂给 LLM，见 [cog_rag.py#L417-L448](file:///workspace/hyperextract/methods/rag/cog_rag.py#L417)。

#### 8.9.3 代码追踪

- `ThemeSchema{participants: List[NodeSchema], description}` 见 [cog_rag.py#L41-L52](file:///workspace/hyperextract/methods/rag/cog_rag.py#L41)；
- `EdgeSchema{participants: List[str], description, keywords: List[str], strength}` 见 [cog_rag.py#L60-L76](file:///workspace/hyperextract/methods/rag/cog_rag.py#L60)；
- `Cog_RAG_ThemeLayer` 见 [cog_rag.py#L171-L272](file:///workspace/hyperextract/methods/rag/cog_rag.py#L171)，`_extract_data` 见 [cog_rag.py#L234-L272](file:///workspace/hyperextract/methods/rag/cog_rag.py#L234)；
- `Cog_RAG_DetailLayer` 见 [cog_rag.py#L280-L334](file:///workspace/hyperextract/methods/rag/cog_rag.py#L280)；
- `Cog_RAG` 组合类见 [cog_rag.py#L342-L538](file:///workspace/hyperextract/methods/rag/cog_rag.py#L342)；
- 三个 merge rule：`COG_RAG_NODE_MERGE_RULE`/`COG_RAG_THEME_MERGE_RULE`/`COG_RAG_EDGE_MERGE_RULE` 见 [cog_rag.py#L134-L164](file:///workspace/hyperextract/methods/rag/cog_rag.py#L134)；
- `nodes`/`edges` 属性聚合两层（按 name 去重），见 [cog_rag.py#L524-L538](file:///workspace/hyperextract/methods/rag/cog_rag.py#L524)。

#### 8.9.4 输入输出示例

输入苏轼传记，推演双层输出：

```
ThemeLayer 主题层（Edge-First）:
  ThemeSchema:
    - {participants:[{苏轼},{黄州},{赤壁赋}], description:"苏轼黄州时期的文学创作巅峰"}
    - {participants:[{苏轼},{王安石},{北宋}], description:"新旧党争与苏轼的政治起伏"}
    - {participants:[{苏轼},{杭州},{苏堤}], description:"苏轼的地方治理贡献"}

DetailLayer 细节层（Two-Stage）:
  节点: [{苏轼,person},{苏洵,person},{赤壁赋,work},{黄州,geo}...]
  超边:
    - {participants:["苏轼","欧阳修"], description:"欧阳修赏识苏轼", keywords:["师生","赏识"], strength:9}
    - {participants:["苏轼","佛印"], description:"八风吹不动典故", keywords:["友谊"], strength:7}

chat("苏轼的人生主题是什么？"):
  ThemeLayer.search_edges → 命中"黄州文学巅峰"+"党争起伏"+"地方治理"主题
  DetailLayer.search_nodes → 命中 苏轼/赤壁赋/苏堤 实体
  LLM 综合宏观主题 + 微观实体 → "苏轼的人生主题涵盖文学创作、政治起伏、地方治理三方面..."
```

#### 8.9.5 与原论文差异

双层工程化实现是核心差异：ThemeLayer 用 Edge-First（仿 HyperGraph_RAG），DetailLayer 用 Two-Stage（仿 Hyper_RAG），组合两种范式。`Cog_RAG` 本身不继承 `AutoHypergraph`，而是组合两个子层，这是组合优于继承的设计体现。`nodes`/`edges` 属性聚合两层但简单按 name 去重，未做深层语义融合。`chat` 的 context 拼接用 "MACRO THEMES" 与 "MICRO ENTITIES" 显式分段，引导 LLM 区分宏观与微观。若无明确论文支撑，本方法应理解为 HyperExtract 的原创工程方案。

---

## 四、横向实验对比（分）

### 4.1 同一输入不同方法输出差异矩阵

以 `sushi.md`（苏轼传记，约 3000 字）为统一输入，9 种方法的输出结构与适用场景对比如下：

| 方法 | 输出结构 | 节点数（估） | 边数（估） | 适合查询类型 |
|------|----------|-------------|-----------|-------------|
| iText2KG | 二元图，嵌套节点 | 30 | 40 | 精确三元组查询 |
| iText2KG_Star | 二元图 + observation_date | 30 | 40 | 带时序的三元组查询 |
| KG_Gen | 最简三元组 | 30 | 40 | 轻量快速问答 |
| Atom | 时序图 + atomic_facts 证据 | 30 | 35 | 时序 + 可溯源查询 |
| Light_RAG | 二元图 + description/keywords/strength | 25 | 35 | 通用 RAG 问答 |
| Graph_RAG | 二元图 + 社区报告 | 25 | 35 | 全局主题/整体性查询 |
| Hyper_RAG | 超图，n-ary 超边 | 25 | 20（超边） | 多元关系查询 |
| HyperGraph_RAG | 超图，知识片段超边 | 30 | 30（片段） | 保留原文上下文的查询 |
| Cog_RAG | 双层超图（主题+细节） | 主题 5 + 细节 30 | 主题 5 + 细节 20 | 认知式宏观+微观查询 |

### 4.2 三维定位矩阵

```mermaid
quadrantChart
    title 9 方法在速度/质量/结构复杂度的定位
    x-axis 低结构复杂度 --> 高结构复杂度
    y-axis 低质量 --> 高质量
    quadrant-1 高质量高复杂度
    quadrant-2 高质量低复杂度
    quadrant-3 低质量低复杂度
    quadrant-4 低质量高复杂度
    iText2KG: [0.55, 0.8]
    iText2KG_Star: [0.5, 0.7]
    KG_Gen: [0.3, 0.6]
    Atom: [0.8, 0.9]
    Light_RAG: [0.4, 0.65]
    Graph_RAG: [0.7, 0.85]
    Hyper_RAG: [0.65, 0.75]
    HyperGraph_RAG: [0.6, 0.8]
    Cog_RAG: [0.95, 0.95]
```

上图用四象限矩阵展示 9 方法在"结构复杂度（x 轴）"与"质量（y 轴）"的定位。`Cog_RAG` 与 `Atom` 位于高质量高复杂度象限，适合对时序、证据、双层抽象有需求的场景；`KG_Gen` 与 `Light_RAG` 位于低复杂度象限，适合快速原型；`iText2KG`/`Graph_RAG`/`HyperGraph_RAG` 居中，是通用主力。速度方面（未在图上展示），单阶段方法（iText2KG_Star、HyperGraph_RAG）比两阶段快，Cog_RAG 因双层最慢。

---

## 五、方法选型决策树（分）

基于论文特性与工程实现，给出方法选型决策树：

```mermaid
flowchart TD
    Start[开始选型] --> Q1{文档大小?}
    Q1 -- 小文档<br/><2000 字 --> Q2{需要时序/证据?}
    Q1 -- 大文档<br/>>2000 字 --> Q3{需要全局主题查询?}

    Q2 -- 是 --> Q4{需要证据归因?}
    Q2 -- 否 --> Q5{关系复杂度?}

    Q3 -- 是 --> R1[Graph_RAG<br/>社区检测 + global search]
    Q3 -- 否 --> Q6{需要多元关系?}

    Q4 -- 是 --> R2[Atom<br/>原子事实 + 证据归因]
    Q4 -- 否 --> R3[iText2KG_Star<br/>单阶段 + observation_date]

    Q5 -- 简单三元组 --> R4[KG_Gen<br/>最简 schema]
    Q5 -- 富描述 --> R5[Light_RAG<br/>description + keywords]

    Q6 -- 是 --> Q7{需要双层抽象?}
    Q6 -- 否 --> R6[iText2KG<br/>两阶段嵌套节点]

    Q7 -- 是 --> R7[Cog_RAG<br/>主题层 + 细节层]
    Q7 -- 否 --> Q8{偏好 Edge-First?}

    Q8 -- 是 --> R8[HyperGraph_RAG<br/>知识片段超边]
    Q8 -- 否 --> R9[Hyper_RAG<br/>n-ary 超边]
```

决策树解读：

- **第一层（文档大小）**：大文档优先考虑 Graph_RAG（社区检测对全局主题查询至关重要），小文档走精细路线。
- **第二层（时序/证据）**：需要时序选 iText2KG_Star（observation_date）或 Atom（t_start/t_end + atomic_facts）；Atom 额外提供证据归因，适合需要可追溯的场景。
- **第三层（关系复杂度）**：简单三元组选 KG_Gen，富描述选 Light_RAG。
- **第四层（多元关系）**：需要超边选 Hyper_RAG/HyperGraph_RAG/Cog_RAG；Cog_RAG 的双层抽象适合复杂叙事文档。

综合论文特性 + 工程实现，**默认推荐**：通用场景用 iText2KG（质量稳）或 Light_RAG（速度快）；长文档全局查询用 Graph_RAG；时序证据用 Atom；多元关系用 Hyper_RAG；复杂叙事用 Cog_RAG。

---

## 六、小结（总）

### 6.1 9 方法核心要点回顾

本篇对 HyperExtract 内置 9 种抽取方法做了完整的"论文原理 → Mermaid 流程图 → 代码追踪 → 输入输出示例 → 与原论文差异"五段式分析。核心要点：

- **典型方法 4 种**聚焦纯知识图谱构建：iText2KG 两阶段嵌套节点、iText2KG_Star 单阶段 + SemHash、KG_Gen 最简三元组 + SemHash、Atom 三阶段原子事实 + 证据归因 + 时序；
- **RAG 方法 5 种**在图谱上叠加检索：Light_RAG 二元边、Graph_RAG 社区检测 + global search、Hyper_RAG n-ary 超边、HyperGraph_RAG Edge-First 知识片段、Cog_RAG 双层超图；
- 所有方法通过 [registry.py](file:///workspace/hyperextract/methods/registry.py) 统一注册，6 种继承 `AutoGraph`、3 种基于 `AutoHypergraph`；
- schema 字段名、方法名、类名均与源码严格一致，例如 `match_nodes_and_update_edges`、`build_communities`、`knowledge_segment`、`atomic_facts`、`observation_date` 等。

### 6.2 论文与工程实现的桥梁

贯穿 9 方法的一个核心工程化手段是 **`with_structured_output` 约束解码**。原论文（iText2KG/KG-Gen/Atom 等）多依赖 prompt 约束 + 后处理解析，鲁棒性受限；HyperExtract 在 [graph.py#L317-L326](file:///workspace/hyperextract/types/graph.py#L317) 用 `ChatPromptTemplate | llm.with_structured_output(NodeListSchema)` 强制 JSON schema 校验，把"希望 LLM 输出结构化"变成"LLM 必须输出结构化"，这是论文到工程的关键跃迁。另一工程化手段是 **OMem + MergeStrategy**，把去重合并抽象为可插拔策略（`LLM.BALANCED`/`KEEP_EXISTING`/`CustomRuleMerger`），让 9 方法共享同一合并基础设施。

### 6.3 关联阅读

- **→ 03 Methods 篇** 是本篇的概览版，若需快速了解 9 方法分类而不深入源码，可先读 03；
- **→ 09 使用指南篇** 看如何实际调用这些方法（`feed_text`/`chat`/`search`/`dump`/`load`），本篇聚焦"为什么这么设计"，09 聚焦"怎么用"；
- **→ 07 AutoType 篇** 是本篇基类机制的详解（`_extract_data`/`merge_batch_data`/`_prune_dangling_edges`），本篇多次引用其行号。

### 6.4 实践小贴士

1. **从小处着手**：先用 KG_Gen 或 Light_RAG 跑通 `feed_text` → `chat` 最小闭环，再换更复杂的方法；
2. **chunk_size 调优**：默认 2048 字符，中文文档可适当调小到 1024 避免单 chunk 信息过载；
3. **去重 threshold**：iText2KG_Star/Atom/KG_Gen 的 SemHash threshold 默认 0.8-0.9，threshold 越高越严格（合并越少），跨语言场景建议降到 0.7；
4. **Graph_RAG 依赖**：`graspologic` 与 `networkx` 是可选依赖，未安装时 `HAS_GRASPOLOGIC=False` 优雅降级，社区检测会跳过；
5. **Cog_RAG 成本**：双层抽取 + 双层索引，LLM 调用次数约为单层方法的 2 倍，长文档注意 API 费用；
6. **持久化**：所有方法支持 `dump(folder)`/`load(folder)`，Graph_RAG 额外存 `community_data.json`，Cog_RAG 存 `theme_layer`/`detail_layer` 子目录，重建索引比重新抽取便宜得多。

至此，9 种方法的论文原理、算法流程、源码实现与工程取舍已完整呈现。读者可结合源码行号定位每一行关键逻辑，或基于 examples 脚本配置 API Key 后实跑验证。
