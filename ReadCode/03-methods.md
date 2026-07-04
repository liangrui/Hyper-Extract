# 03 · Methods 篇：9 种抽取算法

> 9 种论文级算法通过统一注册表挂载到 8 种 AutoType，让"换算法"变成一行 `Template.create("method/<name>")`。

本篇聚焦方法概览、注册机制、三种抽取范式对比与选择指南；每个方法的论文原理与流程推演详见 08 实验篇。

---

## 一、概述（总）

**Method 的定义**：针对某种 AutoType 实现的特定抽取算法。它决定"怎么抽"——分块策略、Schema 形状、合并策略、是否检索增强，全部封装在一个继承自 `AutoGraph` 或 `AutoHypergraph` 的类里。

**两大分类**：

- **典型方法（4 种）**：iText2KG / iText2KG_Star / KG_Gen / Atom —— **直接抽取**，无检索环节，文档被分块后一次性送给 LLM。
- **RAG 方法（5 种）**：Light_RAG / Graph_RAG / Hyper_RAG / HyperGraph_RAG / Cog_RAG —— **检索增强**，建图后还能基于图结构（社区、超边、主题层）做检索增强问答。

### 9 方法 × AutoType 绑定矩阵

| 方法 | 注册名 | AutoType | 抽取范式 | 论文来源 |
|---|---|---|---|---|
| iText2KG | `itext2kg` | AutoGraph | Two-Stage | iText2KG |
| iText2KG_Star | `itext2kg_star` | AutoGraph | One-Stage | iText2KG 增强 |
| KG_Gen | `kg_gen` | AutoGraph | Two-Stage | KG-Gen |
| Atom | `atom` | AutoGraph | Two-Stage (Facts→Edges) | ATOM |
| Light_RAG | `light_rag` | AutoGraph | Two-Stage | LightRAG |
| Graph_RAG | `graph_rag` | AutoGraph | Two-Stage | Microsoft GraphRAG |
| Hyper_RAG | `hyper_rag` | AutoHypergraph | Two-Stage | HyperRAG |
| HyperGraph_RAG | `hypergraph_rag` | AutoHypergraph | Edge-First | HyperGraphRAG |
| Cog_RAG | `cog_rag` | AutoHypergraph (双层) | Theme: Edge-First / Detail: Two-Stage | CogRAG |

**图解**：6 种方法绑定 AutoGraph（二值边），3 种绑定 AutoHypergraph（n-ary 超边）。Cog_RAG 是特例——它本身不继承 AutoHypergraph，而是包装了两个 AutoHypergraph 子层（ThemeLayer + DetailLayer）。

### 方法总览图

```mermaid
graph TB
    subgraph TYP[典型方法 · 直接抽取]
        T1[iText2KG<br/>Two-Stage · 嵌套节点]
        T2[iText2KG_Star<br/>One-Stage · SemHash 去重]
        T3[KG_Gen<br/>最简三元组]
        T4[Atom<br/>原子事实→边→节点]
    end
    subgraph RAG[RAG 方法 · 检索增强]
        R1[Light_RAG<br/>二值边 · 最快]
        R2[Graph_RAG<br/>Leiden 社区]
        R3[Hyper_RAG<br/>n-ary 超边]
        R4[HyperGraph_RAG<br/>knowledge_segment 超边]
        R5[Cog_RAG<br/>双层超图]
    end
    T1 & T2 & T3 & T4 --> AG[AutoGraph]
    R1 & R2 --> AG
    R3 & R4 --> AH[AutoHypergraph]
    R5 --> AH2[AutoHypergraph ×2]
```

**图解**：典型方法关注"抽得准"，RAG 方法关注"抽完还能查"。两条路最终都落到 AutoGraph 或 AutoHypergraph 两种容器上。

---

## 二、注册表机制（分）

注册表是 Method 体系的"户籍科"，把 9 个互不相关的算法类统一成 `method/<name>` 命名空间。代码见 [registry.py](file:///workspace/hyperextract/methods/registry.py)。

### 核心数据结构

```python
_METHOD_REGISTRY: Dict[str, Dict[str, Any]] = {}  # 第 11 行
```

每个条目形如 `{"class": MethodClass, "type": autotype, "description": str}`，由 `register_method(name, method_class, autotype, description)`（[L14-32](file:///workspace/hyperextract/methods/registry.py)）写入。

### 启动时批量注册

`_init_registry()`（[L99-171](file:///workspace/hyperextract/methods/registry.py)）在模块导入末尾被调用一次（[L174](file:///workspace/hyperextract/methods/registry.py)），把 9 个方法按 `graph_rag → light_rag → hyper_rag → hypergraph_rag → cog_rag → itext2kg → itext2kg_star → kg_gen → atom` 顺序注册。每个 `register_method` 调用都把方法类、AutoType 名（`"graph"` / `"hypergraph"`）和一句英文描述写入字典。

### MethodCfg：把方法包装成"伪模板"

为了让方法能与 YAML 模板共用同一套 `Template.create()` 接口，注册表提供了 Pydantic 模型 `MethodCfg`（[L56-62](file:///workspace/hyperextract/methods/registry.py)）：

```python
class MethodCfg(BaseModel):
    name: str
    type: str
    description: str = ""
```

`get_method_cfg(name)`（[L64-80](file:///workspace/hyperextract/methods/registry.py)）和 `list_method_cfgs()`（[L83-96](file:///workspace/hyperextract/methods/registry.py)）把字典条目包装成 `MethodCfg`，后者返回的 key 形如 `method/light_rag`，与 YAML 模板的 `general/graph` 命名风格对齐。

### Template.create("method/<name>") 分发逻辑

`Template.create` 在 [template.py](file:///workspace/hyperextract/utils/template_engine/template.py) 中识别 `method/` 前缀（L101-103），交给 `TemplateFactory.create_method`（[factory.py L38-87](file:///workspace/hyperextract/utils/template_engine/factory.py)）处理：

1. 调用 `get_method(method_name)` 查注册表；
2. 取出 `method_class` 和 `autotype`；
3. `instance = method_class(llm_client=..., embedder=..., **kwargs)` 实例化；
4. 给 `instance.metadata` 打上 `template=method/<name>`、`lang="en"`、`type=autotype` 三种标记后返回。

### 调用时序

下图展示用户调用 `Template.create("method/light_rag")` 到拿到 AutoGraph 实例的完整链路：

```mermaid
sequenceDiagram
    participant U as 用户
    participant T as Template.create
    participant F as TemplateFactory.create_method
    participant R as registry.get_method
    participant M as Light_RAG 类
    participant A as AutoGraph 实例
    U->>T: Template.create("method/light_rag", llm, emb)
    T->>T: 识别 "method/" 前缀
    T->>F: create_method("light_rag", llm, emb)
    F->>R: get_method("light_rag")
    R-->>F: {class: Light_RAG, type: "graph", description}
    F->>M: Light_RAG(llm_client=llm, embedder=emb)
    M->>A: super().__init__(...) 构建抽取器/索引/OMem
    A-->>M: 实例就绪
    M-->>F: instance
    F->>F: instance.metadata["template"]="method/light_rag"
    F-->>U: AutoGraph 实例
```

**图解**：注册表只负责"按名取类"，实例化和 Schema 注入都由方法类自己的 `__init__` 完成。这就是为什么新增一个方法只需写一个类 + 注册一行。

---

## 三、典型方法（4 种，分）

### 1. iText2KG：嵌套节点 + Two-Stage + LLM 合并

代码：[itext2kg.py](file:///workspace/hyperextract/methods/typical/itext2kg.py)。

- **NodeSchema**（[L25-42](file:///workspace/hyperextract/methods/typical/itext2kg.py)）：`{label, name}` —— label 是语义类别（Person/Event/...），name 是唯一标识。
- **EdgeSchema**（[L45-64](file:///workspace/hyperextract/methods/typical/itext2kg.py)）：`{startNode: NodeSchema, endNode: NodeSchema, name}` —— **节点对象嵌套在边里**，这是 iText2KG 的标志特征。
- **抽取模式**：`extraction_mode="two_stage"`（[L168](file:///workspace/hyperextract/methods/typical/itext2kg.py)）—— 先抽节点，再把已知节点列表喂给 LLM 抽边，节点质量高。
- **合并策略**：`MergeStrategy.LLM.BALANCED`（[L173-174](file:///workspace/hyperextract/methods/typical/itext2kg.py)）—— 节点和边的去重都用 LLM 做"平衡合并"。
- **edge_key_fn**：`f"{x.startNode.name}|{x.name}|{x.endNode.name}"`（[L152](file:///workspace/hyperextract/methods/typical/itext2kg.py)），三元组完全相同才视为重复。

### 2. iText2KG_Star：One-Stage + observation_date + SemHash 去重

代码：[itext2kg_star.py](file:///workspace/hyperextract/methods/typical/itext2kg_star.py)。

- **EdgeProperties**（[L48-58](file:///workspace/hyperextract/methods/typical/itext2kg_star.py)）：`{observation_date}` —— 边带观测日期，prompt 明确要求"不要从上下文推断日期，留 null 由用户后填"，但 `_extract_data` 会把 `observation_date` 自动设为抽取时刻（[L239-242](file:///workspace/hyperextract/methods/typical/itext2kg_star.py)）。
- **One-Stage 抽取**：重写 `_extract_data`（[L201-259](file:///workspace/hyperextract/methods/typical/itext2kg_star.py)），直接抽边，再从 `edge.startNode/endNode` **派生**节点 —— 比 two_stage 更快。
- **合并策略**：`MergeStrategy.KEEP_EXISTING`（[L184-185](file:///workspace/hyperextract/methods/typical/itext2kg_star.py)）—— 冲突时保留先到者，避免 LLM 合并开销。
- **match_nodes_and_update_edges(threshold=0.8)**（[L263-339](file:///workspace/hyperextract/methods/typical/itext2kg_star.py)）：用 `SemHash.from_embeddings` 对节点名做语义去重，把 `Elon Musk` 和 `Musk` 合并，并同步更新边的 startNode/endNode 引用。

### 3. KG_Gen：最简三元组 + SemHash 双接口

代码：[kg_gen.py](file:///workspace/hyperextract/methods/typical/kg_gen.py)。

- **NodeSchema**（[L26-31](file:///workspace/hyperextract/methods/typical/kg_gen.py)）：只有 `{name}` 一个字段 —— **9 方法中最简节点**。
- **EdgeSchema**（[L34-45](file:///workspace/hyperextract/methods/typical/kg_gen.py)）：`{subject, predicate, object}` —— 经典 SPO 三元组，subject/object 是字符串而非嵌套对象。
- **抽取模式**：`two_stage`（[L148](file:///workspace/hyperextract/methods/typical/kg_gen.py)），合并策略 `KEEP_EXISTING`（[L153-154](file:///workspace/hyperextract/methods/typical/kg_gen.py)）。
- **去重双接口**：
  - `deduplicate(threshold=0.9)`（[L226-259](file:///workspace/hyperextract/methods/typical/kg_gen.py)）—— 深拷贝后返回**新实例**，原实例不变。
  - `self_deduplicate(threshold=0.9)`（[L261-293](file:///workspace/hyperextract/methods/typical/kg_gen.py)）—— **原地**去重，重建 OMem 索引。
  - 两者都走 `_deduplicate_graph`（[L168-224](file:///workspace/hyperextract/methods/typical/kg_gen.py)），用 `SemHash.from_records`（注意：与 iText2KG_Star 的 `from_embeddings` 不同）。

### 4. Atom：原子事实 → 边 → 节点 + 时序 + 证据归因

代码：[atom.py](file:///workspace/hyperextract/methods/typical/atom.py)。最复杂的典型方法。

- **两阶段重写**：`_extract_data`（[L402-539](file:///workspace/hyperextract/methods/typical/atom.py)）把流程改为 **Phase 1 抽原子事实 → Phase 2 把事实分块抽边 → 派生节点**。`AtomicFactSchema`（[L29-36](file:///workspace/hyperextract/methods/typical/atom.py)）只有一个 `atomic_fact: list[str]` 字段。`facts_per_chunk=10`（[L333](file:///workspace/hyperextract/methods/typical/atom.py)）控制每批事实数。
- **EdgeSchema**（[L61-134](file:///workspace/hyperextract/methods/typical/atom.py)）：在嵌套节点 + name 基础上加了 4 个时序/证据字段：
  - `t_start` / `t_end`：关系起止时间列表，prompt 详尽列出 "today/yesterday/this week/..." 的相对时间解析规则（[L85-118](file:///workspace/hyperextract/methods/typical/atom.py)）。
  - `t_obs`：抽取时间戳，由 `_extract_data` 在 [L523](file:///workspace/hyperextract/methods/typical/atom.py) 自动填 `[obs_date_str]`。
  - `atomic_facts`：**证据归因** —— 要求"原样复制源文本字符串，不得改写"（[L127-134](file:///workspace/hyperextract/methods/typical/atom.py)）。
- **合并策略**：节点用 `LLM.BALANCED`（[L385](file:///workspace/hyperextract/methods/typical/atom.py)），边用 `CustomRuleMerger` + `EDGE_MERGE_RULE`（[L365-370](file:///workspace/hyperextract/methods/typical/atom.py)），合并规则把多条同 key 边的 `t_start/t_end/t_obs/atomic_facts` 全部收集去重（[L280-292](file:///workspace/hyperextract/methods/typical/atom.py)）。
- 同样提供 `match_nodes_and_update_edges(threshold=0.8)`（[L543-619](file:///workspace/hyperextract/methods/typical/atom.py)）做 SemHash 节点去重。

---

## 四、RAG 方法（5 种，分）

### 1. Light_RAG：二值边 · 最快

代码：[light_rag.py](file:///workspace/hyperextract/methods/rag/light_rag.py)。

- **NodeSchema**（[L17-26](file:///workspace/hyperextract/methods/rag/light_rag.py)）：`{name, type, description}` —— 描述字段较丰富。
- **EdgeSchema**（[L34-49](file:///workspace/hyperextract/methods/rag/light_rag.py)）：`{source, target, description, keywords, strength}` —— 二值有向边，`strength` 1-10。
- **edge_key_fn**：`f"{x.source}->{x.target}"`（[L157](file:///workspace/hyperextract/methods/rag/light_rag.py)）—— 仅按端点去重，同一对实体只保留一条边。
- 节点/边都用 `CustomRuleMerger`（[L165-178](file:///workspace/hyperextract/methods/rag/light_rag.py)），`two_stage` 抽取。**9 方法中最快的 RAG 方案**。

### 2. Graph_RAG：Microsoft GraphRAG · 社区检测

代码：[graph_rag.py](file:///workspace/hyperextract/methods/rag/graph_rag.py)。最重的 RAG 方法。

- **Schema**：节点同 Light_RAG；EdgeSchema（[L59-71](file:///workspace/hyperextract/methods/rag/graph_rag.py)）少了 `keywords`，`strength` 同样 1-10。`edge_key_fn = (x.source, x.target)`（[L235](file:///workspace/hyperextract/methods/rag/graph_rag.py)）—— 元组形式。
- **CommunityReport**（[L84-97](file:///workspace/hyperextract/methods/rag/graph_rag.py)）：`{title, summary, rating, findings: List[CommunityFinding], id, key_entities}`，社区级摘要报告。
- **build_communities(level=0)**（[L368-531](file:///workspace/hyperextract/methods/rag/graph_rag.py)）：
  1. 用 networkx 构建 `Graph`，边权来自 `edge.strength`；
  2. 调 `graspologic.partition.hierarchical_leiden(G, max_cluster_size=100)`（[L429](file:///workspace/hyperextract/methods/rag/graph_rag.py)）做**层次 Leiden 社区检测**；
  3. 按 level 分组，每社区生成一份 `CommunityReport`（用 `COMMUNITY_REPORT_PROMPT`）。
- **_global_search_impl**（[L563-578](file:///workspace/hyperextract/methods/rag/graph_rag.py)）：`search(use_community=True)` 时触发，按 `rating` 取 top3 社区报告作为上下文，叠加常规向量检索结果。
- 自带 `dump/load`（[L297-349](file:///workspace/hyperextract/methods/rag/graph_rag.py)）持久化 `community_data.json`。

### 3. Hyper_RAG：n-ary 超边

代码：[hyper_rag.py](file:///workspace/hyperextract/methods/rag/hyper_rag.py)。

- 继承 `AutoHypergraph`（[L120](file:///workspace/hyperextract/methods/rag/hyper_rag.py)）。
- **EdgeSchema**（[L35-51](file:///workspace/hyperextract/methods/rag/hyper_rag.py)）：`{participants: List[str], description, keywords: List[str], strength}` —— participants 至少 2 个，是 n-ary 超边。
- **edge_key_fn**：`tuple(sorted(x.participants))`（[L158](file:///workspace/hyperextract/methods/rag/hyper_rag.py)）—— **集合语义**，参与者相同（不分顺序）即视为同一条超边。
- `two_stage` + `CustomRuleMerger`，与 Light_RAG 同构，但容器换成了超图。

### 4. HyperGraph_RAG：Edge-First · knowledge_segment 作超边

代码：[hypergraph_rag.py](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py)。

- **NodeSchema**（[L27-41](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py)）：多了 `key_score`（0-100，实体在该上下文的重要度）。
- **EdgeSchema**（[L49-63](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py)）：`{knowledge_segment, completeness_score, related_entities: List[NodeSchema]}` —— **超边 = 一句完整的知识片段**，节点嵌套在 `related_entities` 里。
- **Edge-First 单阶段**：重写 `_extract_data`（[L236-284](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py)），一次性抽超边，从 `related_entities` 派生节点。Prompt（[L70-145](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py)）带 few-shot 示例。
- **edge_key_fn**：`md5(x.knowledge_segment.encode()).hexdigest()`（[L206](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py)）—— 用知识片段文本的 md5 作 key，保证语义唯一。
- 合并用 `LLM.BALANCED`（[L221-222](file:///workspace/hyperextract/methods/rag/hypergraph_rag.py)）。

### 5. Cog_RAG：双层超图系统

代码：[cog_rag.py](file:///workspace/hyperextract/methods/rag/cog_rag.py)。最特殊——**Cog_RAG 类不继承 AutoHypergraph**，而是组合两个子层。

- **Cog_RAG_ThemeLayer**（[L171](file:///workspace/hyperextract/methods/rag/cog_rag.py)）：`AutoHypergraph[NodeSchema, ThemeSchema]`，宏观主题层。
  - **ThemeSchema**（[L41-52](file:///workspace/hyperextract/methods/rag/cog_rag.py)）：`{participants: List[NodeSchema], description}` —— 主题连接多实体。
  - **Edge-First**：重写 `_extract_data`（[L234-272](file:///workspace/hyperextract/methods/rag/cog_rag.py)），同 HyperGraph_RAG 模式。
  - `edge_key_fn = md5(x.description)`（[L192](file:///workspace/hyperextract/methods/rag/cog_rag.py)）。
- **Cog_RAG_DetailLayer**（[L280](file:///workspace/hyperextract/methods/rag/cog_rag.py)）：`AutoHypergraph[NodeSchema, EdgeSchema]`，微观关系层。
  - **EdgeSchema**（[L60-76](file:///workspace/hyperextract/methods/rag/cog_rag.py)）：`{participants: List[str], description, keywords: List[str], strength}` —— 同 Hyper_RAG。
  - **Two-Stage**：`extraction_mode="two_stage"`（[L323](file:///workspace/hyperextract/methods/rag/cog_rag.py)）。
  - `edge_key_fn = tuple(sorted(x.participants))`（[L298](file:///workspace/hyperextract/methods/rag/cog_rag.py)）。
- **CustomRuleMerger** 三套（节点/主题/关系），合并规则各不相同（[L134-164](file:///workspace/hyperextract/methods/rag/cog_rag.py)）。
- **Cog_RAG 包装类**（[L342-538](file:///workspace/hyperextract/methods/rag/cog_rag.py)）：`feed_text` 同时喂两层；`search` 先查主题层（宏观），再查 DetailLayer 节点（微观）；`chat` 把两层结果拼成 context 喂 LLM。

---

## 五、三种抽取范式对比（分）

源码中实际存在三种范式，决定了"先有鸡还是先有蛋"：

```mermaid
graph LR
    subgraph TS[Two-Stage · 先节点后边]
        TS1[文本] --> TS2[抽节点]
        TS2 --> TS3[已知节点+文本]
        TS3 --> TS4[抽边]
    end
    subgraph OS[One-Stage · 直接抽边派生节点]
        OS1[文本] --> OS2[抽边<br/>边内含节点对象]
        OS2 --> OS3[从边派生节点]
    end
    subgraph EF[Edge-First · 超边优先]
        EF1[文本] --> EF2[抽超边<br/>knowledge_segment/theme]
        EF2 --> EF3[从超边 related_entities 派生节点]
    end
```

**图解**：三栏并排，左列 Two-Stage 走两轮 LLM，节点质量最高但最慢；中列 One-Stage 一轮 LLM 出边，节点从边派生，更快但节点定义可能不一致；右列 Edge-First 是 One-Stage 的超图变体，超边本身承载完整语义（一句话/一个主题），节点是其参与者。

| 范式 | 代表方法 | 优点 | 代价 |
|---|---|---|---|
| Two-Stage | iText2KG / KG_Gen / Atom / Light_RAG / Graph_RAG / Hyper_RAG / Cog_RAG DetailLayer | 节点先确立，边严格引用已知节点，**节点质量高** | 两轮 LLM 调用，慢 |
| One-Stage | iText2KG_Star / HyperGraph_RAG | 一轮 LLM，**更快** | 节点定义可能跨块不一致，需后处理 SemHash 去重 |
| Edge-First | HyperGraph_RAG / Cog_RAG ThemeLayer | 超边保留完整上下文，**语义完整** | 节点是派生品，需 `key_score` 评估重要度 |

---

## 六、方法对比矩阵（分）

下表综合 [docs/zh/concepts/methods.md](file:///workspace/docs/zh/concepts/methods.md) 的比较表与源码特征，⭐ 越多越优（速度/质量），越多越耗（内存）：

| 方法 | 速度 | 质量 | 内存 | AutoType | 论文来源 | 最佳用途 |
|---|:---:|:---:|:---:|---|---|---|
| iText2KG | ⭐⭐⭐ | ⭐⭐⭐ | ⭐ | AutoGraph | iText2KG | 知识库构建 |
| iText2KG_Star | ⭐⭐⭐ | ⭐⭐⭐ | ⭐ | AutoGraph | iText2KG 增强 | 生产质量 |
| KG_Gen | ⭐⭐⭐ | ⭐⭐ | ⭐ | AutoGraph | KG-Gen | 灵活原型 |
| Atom | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ | AutoGraph | ATOM | 时序事实 |
| Light_RAG | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ | AutoGraph | LightRAG | 通用 RAG |
| Graph_RAG | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ | AutoGraph | Microsoft GraphRAG | 大型文档 + 社区问答 |
| Hyper_RAG | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | AutoHypergraph | HyperRAG | n-ary 复杂关系 |
| HyperGraph_RAG | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | AutoHypergraph | HyperGraphRAG | 语义完整超边 |
| Cog_RAG | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ | AutoHypergraph ×2 | CogRAG | 宏观+微观双层检索 |

**补充说明**：
- Graph_RAG / Cog_RAG 速度最慢（⭐），因为前者要做 Leiden 社区检测 + 每社区生成报告，后者要跑两层超图。
- 内存 ⭐⭐⭐ 集中在三种超图方法和 Graph_RAG —— 社区报告 + 超边参与者列表都吃内存。
- 典型方法整体比 RAG 方法轻量，因为不带检索/社区基础设施。

---

## 七、选择指南（分）

### 按文档大小

| 文档规模 | 推荐 | 理由 |
|---|---|---|
| 小型（< 1K 词） | iText2KG / kg_gen | 文本短，两轮 LLM 也能秒出，质量优先 |
| 中型（1-10K 词） | light_rag / itext2kg_star | 单轮抽取 + 必要去重，平衡速度与质量 |
| 大型（10-50K 词） | light_rag / graph_rag | light_rag 仍能扛；graph_rag 开始发挥社区优势 |
| 超大型（> 50K 词） | graph_rag | 社区摘要把"全书"压成可问答的层次结构 |

### 按用例

| 用例 | 推荐 | 关键能力 |
|---|---|---|
| 快速提取 | light_rag | 二值边 + 端点去重，最快 RAG |
| 最佳质量 | itext2kg_star | One-Stage + SemHash 去重 + LLM.BALANCED |
| 大型文档 | graph_rag | Leiden 社区 + CommunityReport |
| 复杂关系 | hyper_rag | n-ary 超边，多方协作 |
| 时序事实 | atom | t_start/t_end + atomic_facts 证据归因 |
| 知识库 | iText2KG | Two-Stage 节点质量最高 |
| 宏观+微观检索 | cog_rag | 双层超图，主题+实体 |

### 按优先级

| 优先级 | 推荐 |
|---|---|
| 速度 | light_rag |
| 质量 | itext2kg_star |
| 成本 | light_rag（合并用 KEEP_EXISTING/CustomRule 而非 LLM.BALANCED 时更省） |
| 完整性 | graph_rag（社区报告覆盖全局） |

### 决策树

```mermaid
graph TD
    Q1{需要检索增强?}
    Q1 -- 否 --> Q2{需要时序/证据?}
    Q1 -- 是 --> Q3{文档规模?}
    Q2 -- 否 --> Q4{质量优先?}
    Q2 -- 是 --> A1[atom]
    Q4 -- 是 --> A2[itext2kg_star]
    Q4 -- 否 --> A3[iText2KG / kg_gen]
    Q3 -- <50K词 --> Q5{需要复杂关系?}
    Q3 -- >50K词 --> A4[graph_rag]
    Q5 -- 是 --> Q6{n-ary 还是知识片段?}
    Q5 -- 否 --> Q7{需要宏观主题?}
    Q6 -- n-ary --> A5[hyper_rag]
    Q6 -- 知识片段 --> A6[hypergraph_rag]
    Q7 -- 是 --> A7[cog_rag]
    Q7 -- 否 --> A8[light_rag]
```

**图解**：从"是否检索增强"切入，先分典型/RAG 两大支；典型支再按时序/质量分流，RAG 支按文档规模与关系复杂度分流。最终 9 个叶子节点对应 9 种方法。

---

## 八、小结（总）

### 核心要点

1. **9 方法统一注册**：`_METHOD_REGISTRY` + `register_method` 把异构算法类收编为 `method/<name>` 命名空间，`Template.create` 一行调用。
2. **两大分类**：典型方法（4 种，直接抽取）追求"抽得准"，RAG 方法（5 种，检索增强）追求"抽完还能查"。
3. **三种抽取范式**：Two-Stage（节点优先，质量高）、One-Stage（边优先，更快）、Edge-First（超边优先，语义完整）。
4. **Schema 决定算法形状**：从 KG_Gen 的最简 `{subject,predicate,object}` 到 Atom 的 `{t_start,t_end,t_obs,atomic_facts}`，字段越丰富越能承载论文级语义。
5. **去重三件套**：`MergeStrategy.LLM.BALANCED`（LLM 合并）、`KEEP_EXISTING`（保留先到）、`CustomRuleMerger`（自定义规则）；节点语义去重统一用 `SemHash`。

### 关联

- → **08 实验篇** 将深入每个方法的论文原理、流程推演与代码级实验，本篇仅做概览。
- → 04 TemplateEngine 篇将拆解 `Template.create("method/...")` 的完整管道。
- → 02 AutoTypes 篇详解 `AutoGraph` / `AutoHypergraph` 容器如何承接这些方法。

### 实践小贴士

- **不确定选哪个**：先用 `light_rag` 跑通流程，再按需升级到 `itext2kg_star`（要质量）或 `graph_rag`（要社区）。
- **节点去重要手动**：iText2KG_Star / Atom / KG_Gen 都暴露 `match_nodes_and_update_edges` / `self_deduplicate`，`feed_text` 后记得调用一次。
- **Cog_RAG 不能直接 dump 单图**：它是包装类，`dump` 会生成 `theme_layer/` 和 `detail_layer/` 两个子目录。
- **Graph_RAG 必须装 graspologic**：否则 `build_communities` 会静默跳过社区检测，只留普通图。
- **方法 prompt 强制英文**：[factory.py L48](file:///workspace/hyperextract/utils/template_engine/factory.py) 注释明确"Method templates use English prompts only"，`lang` 硬编码为 `"en"`。
