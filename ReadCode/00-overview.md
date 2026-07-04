# 00 · 总览篇：HyperExtract 项目全景

> "Stop reading. Start understanding." —— 让非结构化文本一目了然。

本篇是整个代码分析系列的"总起"。我们先用最短篇幅建立全局认知，再由后续 10 篇分述各模块，最后由总结篇收束。如果你只读一篇，就读这一篇。

---

## 一、概述（总）：HyperExtract 是什么

HyperExtract 是一个 **LLM 驱动的"知识抽象 (Knowledge Abstract, KA)"抽取与演化框架**，版本 v0.3.0，Apache-2.0 协议。它的核心使命是把高度非结构化的文本（论文、财报、判决书、病历、手册……）一次性转化为**强类型、可持久化、可检索、可演化的结构化知识**——从最简单的列表/集合，到复杂的知识图谱、超图、时空图谱。

核心理念可归纳为三点：

1. **声明式抽取**：用一份 YAML 模板描述"抽什么、怎么抽好"，框架自动完成分块、并行调用 LLM、合并、建索引。
2. **约束解码**：依赖 LLM 的 `json_schema` / Function Calling 能力，输出严格匹配 Pydantic schema，杜绝幻觉字段。
3. **类型即容器**：8 种 `AutoType` 智能数据结构，每种自带 `parse / feed_text / search / chat / dump / load / show` 全生命周期方法。

> 一句话定位：**给 LLM 装上"结构化记忆"，让一份文档变成一个可对话、可查询、可生长的知识对象。**

---

## 二、四大核心概念

| 概念 | 定义 | 代码位置 |
|---|---|---|
| **Knowledge Abstract (KA)** | 一次抽取产出的自包含知识对象（数据 + 元数据 + 向量索引） | [base.py](file:///workspace/hyperextract/types/base.py) |
| **AutoType** | 8 种智能数据结构容器（model/list/set/graph/hypergraph/ temporal/spatial/spatio_temporal） | [types/](file:///workspace/hyperextract/types) |
| **Method** | 针对某 AutoType 的特定抽取算法（9 种内置，源自各论文） | [methods/](file:///workspace/hyperextract/methods) |
| **Template** | 声明式 YAML 配置，描述 schema + guideline + 选项（37 个预设，6 域） | [templates/](file:///workspace/hyperextract/templates) |

下图刻画四者关系：Template（配方）经 Template Engine 解释后，结合 Method（算法）实例化出某个 AutoType（容器），对文本执行 parse 后产出 KA（成品）。

```mermaid
graph LR
    T[Template YAML<br/>配方] --> TE[Template Engine<br/>解释器]
    M[Method<br/>算法] --> TE
    TE --> AT[AutoType 实例<br/>容器]
    Doc[原始文本] --> AT
    AT --> KA[Knowledge Abstract<br/>数据+索引+元数据]
    KA --> Ops[search / chat / show / dump]
```

**图解**：Template 与 Method 是两个正交的输入维度——前者描述"目标结构长什么样"，后者描述"用什么算法去抽"。Template Engine 把两者统一到 `Template.create()` 一个入口，对调用方完全透明。

---

## 三、三层架构总览

HyperExtract 采用清晰的三层架构，自上而下是接口层、核心层、基础层。

```mermaid
graph TB
    subgraph IF[接口层]
        CLI[CLI `he`<br/>Typer+Rich]
        MCP[MCP Server `he-mcp`<br/>FastMCP]
        SDK[Python SDK<br/>Template API]
    end
    subgraph CORE[核心层]
        TE[Template Engine<br/>YAML→实例]
        AT[AutoType 8 种<br/>数据结构+生命周期]
        ME[Methods 9 种<br/>抽取算法]
    end
    subgraph BASE[基础层]
        CL[Client<br/>LLM/Embedder 抽象]
        OM[OMem<br/>去重记忆]
        FA[FAISS<br/>向量索引]
        SH[SemHash<br/>语义去重]
        GR[graspologic<br/>社区检测]
        SL[structlog<br/>结构化日志]
    end
    CLI --> TE
    MCP --> TE
    SDK --> TE
    TE --> AT
    TE --> ME
    ME --> AT
    AT --> CL
    AT --> OM
    AT --> FA
    ME --> SH
    ME --> GR
    AT -.日志.-> SL
```

**图解**：接口层三个入口共享同一核心层；核心层中 Template Engine 是枢纽，它把 Template + Method 编排成 AutoType 实例；基础层提供 LLM 抽象、向量检索、去重、社区检测等能力，AutoType 与 Method 都依赖它们。这种分层让"换 LLM 厂商""换向量库""加新算法"互不干扰。

---

## 四、能力矩阵：8 × 9 × 6

```mermaid
graph LR
    subgraph AT[8 种 AutoType]
        AT1[AutoModel]
        AT2[AutoList]
        AT3[AutoSet]
        AT4[AutoGraph]
        AT5[AutoHypergraph]
        AT6[AutoTemporalGraph]
        AT7[AutoSpatialGraph]
        AT8[AutoSpatioTemporalGraph]
    end
    subgraph ME[9 种 Method]
        ME1[iText2KG]
        ME2[iText2KG_Star]
        ME3[KG_Gen]
        ME4[Atom]
        ME5[Light_RAG]
        ME6[Graph_RAG]
        ME7[Hyper_RAG]
        ME8[HyperGraph_RAG]
        ME9[Cog_RAG]
    end
    subgraph TP[6 域 Template]
        TP1[finance 5]
        TP2[general 12]
        TP3[industry 5]
        TP4[legal 5]
        TP5[medicine 5]
        TP6[tcm 5]
    end
```

**图解**：8 种 AutoType 是数据结构的"形状"，9 种 Method 是抽取的"算法"，6 域 37 个 Template 是"配方预设"。三者正交组合：任一 Method 都绑定到一种 AutoType（如 Graph_RAG→AutoGraph，Cog_RAG→AutoHypergraph），任一 Template 也声明一种 AutoType。Method 与 Template 通过 `Template.create("method/<name>")` 统一调用。

---

## 五、技术栈依赖

```mermaid
graph LR
    HE[HyperExtract] --> Py[Pydantic<br/>动态 schema]
    HE --> LC[LangChain<br/>LLM/Embedder 抽象]
    HE --> FA[FAISS<br/>向量索引]
    HE --> TX[Typer+Rich<br/>CLI]
    HE --> FM[FastMCP<br/>MCP server]
    HE --> SL[structlog<br/>日志]
    HE --> OM[ontomem/OMem<br/>去重记忆]
    HE --> SH[semhash<br/>语义去重]
    HE --> GR[graspologic<br/>Leiden 社区检测]
    HE --> OS[ontosight<br/>可视化]
```

**图解**：关键依赖各司其职。Pydantic 的 `create_model` + `with_structured_output` 是约束解码的根基；LangChain 提供 provider 无关的 LLM/Embedder 抽象；FAISS 做语义检索；OMem 支撑 AutoSet 的去重与合并策略；SemHash 用于 KG_Gen/Atom 的节点语义去重；graspologic 仅 Graph_RAG 用于社区检测。

---

## 六、横向对比定位

HyperExtract 与同类开源项目相比，最大差异是**结构多样性与开箱即用的模板生态**：

| 能力 | GraphRAG | LightRAG | KG-Gen | ATOM | **Hyper-Extract** |
|:---|:---:|:---:|:---:|:---:|:---:|
| 知识图谱 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 时序图谱 | ✅ | ❌ | ❌ | ✅ | ✅ |
| 空间图谱 | ❌ | ❌ | ❌ | ❌ | ✅ |
| 超图 | ❌ | ❌ | ❌ | ❌ | ✅ |
| 领域模板 | ❌ | ❌ | ❌ | ❌ | ✅ (37 个) |
| 交互式 CLI | ✅ | ❌ | ❌ | ❌ | ✅ |
| 多语言 | ✅ | ❌ | ❌ | ❌ | ✅ |

**图解**： Hyper-Extract 是表中唯一同时支持空间图谱、超图、领域模板与交互式 CLI 的框架——它把多篇论文（GraphRAG/LightRAG/iText2KG/KG-Gen/ATOM）的方法统一到一个可组合的类型体系中。

---

## 七、文档导航（11 篇阅读路径）

本系列遵循"总-分-总"。建议阅读顺序如下：

```mermaid
graph TD
    O[00 总览篇<br/>你现在在这里] --> A[01 架构篇<br/>三层架构+数据流]
    A --> B[02 AutoTypes篇<br/>8种数据结构]
    B --> C[03 Methods篇<br/>9种抽取算法]
    C --> D[04 TemplateEngine篇<br/>YAML→实例管道]
    D --> E[05 接口层篇<br/>CLI+MCP+Provider]
    E --> F[06 Templates篇<br/>6域模板库]
    F --> G[07 Skills篇<br/>模板设计助手]
    G --> H[08 实验篇 ★<br/>9方法论文+流程+代码]
    H --> I[09 使用指南篇<br/>CLI/Python/MCP案例]
    I --> J[10 总结篇<br/>设计哲学+扩展点]
    style O fill:#fef3c7
    style H fill:#fecaca
    style J fill:#fef3c7
```

**图解**：黄色为"总"（00 起、10 收），红色为重头戏实验篇。若你想快速上手，可跳读 00 → 09；若想深入原理，按顺序读 01→08；若想二次开发，重点读 02/03/04 + 10 的扩展点指南。

---

## 八、本篇小结（总）

- HyperExtract = **声明式 YAML 模板** + **8 种强类型 AutoType** + **9 种论文级 Method** + **三层可插拔架构**。
- 四大概念正交：Template（配方）、Method（算法）、AutoType（容器）、KA（成品）。
- 价值锚点：把"读文档"变成"查知识"——一份文档一次性变成可对话、可查询、可生长的知识对象。
- 接下来：[01 架构篇](file:///workspace/ReadCode/01-architecture.md) 将拆解三层架构与核心数据流。

> 实践小贴士：想立刻体验，跳到 [09 使用指南篇](file:///workspace/ReadCode/09-usage-guide.md)，三条命令即可跑通第一个 KA。
