# 01 · 架构篇：三层架构、数据流与设计模式

> HyperExtract 用"接口层 / 核心层 / 基础层"三层架构，把 LLM、模板配置与知识数据结构 (KA) 解耦——上层入口共享同一套核心抽象，下层依赖被收口在 Client 与基础库中，使得"换模型、换模板、换数据结构"三件事彼此独立演进。

## 一、概述

本篇要回答三个问题：HyperExtract 整体分成哪几层、一次抽取从文本到落盘的数据如何流动、贯穿全框架的设计模式有哪些。核心结论先行：**框架以 [template.py](file:///workspace/hyperextract/utils/template_engine/template.py) 中的 `Template` API 为统一门面，以 [factory.py](file:///workspace/hyperextract/utils/template_engine/factory.py) 中的 `TemplateFactory` 为分发枢纽，将"模板配置"翻译成 8 种 AutoType 之一或 9 种 Method 之一的实例；所有 AutoType 共享 [base.py](file:///workspace/hyperextract/types/base.py) 中 `BaseAutoType` 的生命周期与抽取流水线，而 LLM/Embedder 等运行时依赖由 [client.py](file:///workspace/hyperextract/utils/client.py) 统一注入。**

下面这张图给出三层架构的总览，后续各节会逐层拆解。

```mermaid
graph TB
    subgraph IF["接口层 Interface"]
        CLI["CLI (he)"]
        MCP["MCP (he-mcp)"]
        SDK["Python SDK"]
    end
    subgraph CORE["核心层 Core"]
        TE["Template Engine<br/>(Template / Gallery / Factory / Parsers)"]
        AT["AutoType ×8<br/>(BaseAutoType + 8 subclasses)"]
        MTH["Methods ×9<br/>(_METHOD_REGISTRY)"]
    end
    subgraph BASE["基础层 Foundation"]
        CLT["Client<br/>(LLM / Embedder 抽象)"]
        OMEM["OMem / FAISS / SemHash"]
        GRP["graspologic / structlog"]
    end
    CLI --> TE
    MCP --> TE
    SDK --> TE
    TE --> AT
    TE --> MTH
    AT --> CLT
    MTH --> CLT
    AT --> OMEM
    AT --> GRP
```

接口层三个入口都汇聚到 `Template`，核心层完成"配置→实例"的翻译并依赖基础层注入的 Client 与向量化/图算法能力，自上而下单向依赖。

## 二、三层架构详解

### 接口层：三个入口共享核心

- **CLI (`he`)**：由 [cli/__init__.py](file:///workspace/hyperextract/cli/__init__.py) 暴露 `app`，提供 `parse / feed / search / talk / show / export` 等子命令，是面向终端用户的脚本入口。
- **MCP (`he-mcp`)**：[mcp_server.py](file:///workspace/hyperextract/mcp_server.py) 以 Model Context Protocol 暴露 `list_templates / info / search / ask / export_obsidian` 五个工具，**只读+导出**，不创建、不修改 KA，方便智能体消费已落盘的知识。
- **Python SDK**：[__init__.py](file:///workspace/hyperextract/__init__.py) 顶层导出 `Template` 与 8 种 AutoType、`create_client` 等工厂，是库式集成的入口。

三者都不直接造 LLM 实例，而是通过 `Template.create(...)` 进入核心层。

### 核心层：模板引擎为枢纽

核心层的关键在于"配置驱动实例化"。`Template Engine` 子包包含四个角色：`Template`（API 门面）、`Gallery`（模板库发现）、`TemplateFactory`（按 `type` 分发到 8 个 `create_<type>` 工厂方法）、`Parsers`（把 YAML 的 `output / guideline / identifiers / display / options` 五段翻译成 schema、prompt、提取器、选项）。结果产物是 `BaseAutoType` 的 8 个子类（`AutoModel / AutoList / AutoSet / AutoGraph / AutoHypergraph / AutoTemporalGraph / AutoSpatialGraph / AutoSpatioTemporalGraph`，见 [__init__.py#L25](file:///workspace/hyperextract/__init__.py#L25)）或 9 个 Method（见下文注册表）。

### 基础层：依赖收口

[client.py](file:///workspace/hyperextract/utils/client.py) 用 `provider:model@url` 字符串简写 + `PROVIDER_PRESETS` 预设，把 OpenAI、Bailian、vLLM、Anthropic 等供应商抽象成 `BaseChatModel` 与 `Embeddings` 两个 langchain 接口；上层只看到这两个抽象，不感知具体 SDK。其余基础能力包括 OMem（去重内存结构）、FAISS（向量索引）、SemHash（语义指纹）、graspologic（图聚类）、structlog（结构化日志）。

设计原则沿袭官方 [architecture.md](file:///workspace/docs/zh/concepts/architecture.md)：**类型安全**（Pydantic schema 全程贯穿）、**可扩展**（方法插件化）、**可用性**（预设模板库）、**性能**（分块+并行）、**互操作**（JSON/YAML 标准格式）。

## 三、核心数据流

完整链路是：用户调用 `Template.create(source, language, llm, emb, **kwargs)` → `TemplateFactory.create` 按 `source` 与 `type` 分发 → 得到 AutoType 实例 → 调用方调 `parse(text)` 或 `feed_text(text)` → 进入 `_extract_data` 完成 chunking → LLM batch → merge → 通过 `_set_data_state` / `_update_data_state` 写回内部状态 → 最后 `dump(folder)` 落盘成 `data.json + metadata.json + index/`。下面用时序图展示从用户调用到 KA 落盘的全过程。

```mermaid
sequenceDiagram
    participant U as User
    participant T as Template
    participant F as TemplateFactory
    participant K as BaseAutoType (KA)
    participant L as LLM Client
    participant FS as Filesystem

    U->>T: create(source, language, llm, emb, **kw)
    T->>F: create(source, language, llm, emb, **kw)
    F->>F: localize_template(cfg, language)
    F->>F: match cfg.type → create_<type>
    F-->>U: KA instance (Empty)

    U->>K: parse(text)
    K->>K: _extract_data(text)
    K->>K: chunking (RecursiveCharacterTextSplitter)
    K->>L: data_extractor.batch(chunks, max_concurrency)
    L-->>K: [Pydantic schema × N]
    K->>K: merge_batch_data(list) → merged
    K->>K: _set_data_state(merged) on new_instance
    K-->>U: NEW KA instance (Populated)

    U->>K: feed_text(text2)
    K->>K: _extract_data(text2) → incremental
    K->>K: _update_data_state(incremental)

    U->>K: dump(folder)
    K->>FS: data.json + metadata.json + index/*
```

逐步注解：第一步 `Template.create` 在 [template.py#L39](file:///workspace/hyperextract/utils/template_engine/template.py#L39) 处会先尝试 `get_client()` 兜底补齐 `llm_client`/`embedder`，再委派给 `TemplateFactory.create`。第二步在 [factory.py#L380](file:///workspace/hyperextract/utils/template_engine/factory.py#L380) 中先用 `match source`（[factory.py#L453](file:///workspace/hyperextract/utils/template_engine/factory.py#L453)）区分 `method/` 前缀、`.yaml` 文件、Gallery 名称三种来源，再做 `localize_template` 折叠多语言，最后用 `match template_cfg.type`（[factory.py#L466](file:///workspace/hyperextract/utils/template_engine/factory.py#L466)）分发到 8 个 `create_<type>`。第三步 `_extract_data`（[base.py#L248](file:///workspace/hyperextract/types/base.py#L248)）是核心流水线：若 `len(text) <= chunk_size` 走单块 `invoke`，否则 `text_splitter.split_text` 后 `data_extractor.batch(..., max_concurrency)` 并发；结果经 `_filter_none_results` 过滤 None，再由 `merge_batch_data` 聚合。第四步写入分两条路径：`parse`（[base.py#L354](file:///workspace/hyperextract/types/base.py#L354)）创建新实例并调 `_set_data_state`（全量替换），`feed_text`（[base.py#L376](file:///workspace/hyperextract/types/base.py#L376)）在当前实例上调 `_update_data_state`（增量合并）。第五步 `dump`（[base.py#L514](file:///workspace/hyperextract/types/base.py#L514)）依次写 `data.json` / `metadata.json` / `index/`，索引失败被捕获为非致命警告，可后续 `rebuild_index()`。

## 四、关键设计模式

### 1. 统一入口模式：三源分发

`Template.create` 对外只暴露一个签名，却接受三种 `source`：Gallery 预设名（`"general/graph"`）、方法名（`"method/light_rag"`）、本地文件（`"/path/to.yaml"`）。`TemplateFactory.create` 用 `match source` 把它们统一成 `TemplateCfg`，再用 `match template_cfg.type` 分发到具体工厂方法。这样用户层心智模型极简：一个 `create` 解决一切。

### 2. 生命周期钩子模式：四钩子统一写入路径

`BaseAutoType` 把"数据/索引状态"的初始化与变更抽成 4 个抽象钩子，由具体子类实现，使 `parse / feed_text / load` 三条入口共用同一条写入路径。`_init_internal_state`（[base.py#L172](file:///workspace/hyperextract/types/base.py#L172)）是总控，编排 `_init_data_state` + `_init_index_state` 两个钩子；`_set_data_state`（[base.py#L200](file:///workspace/hyperextract/types/base.py#L200)）负责 SET 语义（全量替换），`_update_data_state`（[base.py#L216](file:///workspace/hyperextract/types/base.py#L216)）负责 UPDATE 语义（增量合并）。所有钩子在写入后都会 `clear_index()` 让索引失效，保证读时重建。

```mermaid
stateDiagram-v2
    [*] --> Empty: __init__ → _init_internal_state
    Empty --> Populated: parse → _set_data_state
    Empty --> Populated: load → _set_data_state
    Populated --> Populated: feed_text → _update_data_state
    Populated --> Populated: __add__ → merge_batch_data + _set_data_state
    Populated --> Indexed: build_index
    Indexed --> Populated: clear_index (data 变更触发)
    Populated --> Dumped: dump
    Dumped --> Populated: load
```

钩子的精妙之处在于：`AutoSet` 用 OMem 做内部存储但对外暴露 List，`AutoGraph` 用 dict 加速查边——这些差异都被收口在钩子里，基类的 `parse/feed/load` 完全无需感知。

### 3. 注册表模式：方法即插件

[registry.py](file:///workspace/hyperextract/methods/registry.py) 用模块级字典 `_METHOD_REGISTRY`（[registry.py#L11](file:///workspace/hyperextract/methods/registry.py#L11)）+ `register_method`（[registry.py#L14](file:///workspace/hyperextract/methods/registry.py#L14)）+ 模块导入时执行的 `_init_registry`（[registry.py#L99](file:///workspace/hyperextract/methods/registry.py#L99)）注册了 9 个内置方法：`graph_rag / light_rag / hyper_rag / hypergraph_rag / cog_rag / itext2kg / itext2kg_star / kg_gen / atom`。`TemplateFactory.create_method` 通过 `get_method(name)["class"]` 动态取类并实例化，使新增方法只需 `register_method` 一行，无需改 Factory。

### 4. 三明治提示注入

提示构造遵循 Role → User Context → System Rules 的"三明治"层次：observation_time / observation_location 等 kwargs 作为 User Context 注入，schema 与 guideline 作为 System Rules 约束输出。这让同一份模板既能处理"无时间维度的静态图"，也能在传 `observation_time="2024-06-15"` 时切换为时序图行为，而无需改 prompt 模板。

### 5. Schema vs Guideline 分离

模板 YAML 里 `output` 段定义"抽什么"（schema，WHAT），`guideline` 段定义"怎么抽得好"（prompt 规则，HOW TO DO WELL）。`parse_output` 生成 Pydantic 类保证结构化输出可校验，`parse_guideline` 生成 prompt 保证质量。两者解耦意味着可以同一 schema 配多套 guideline（精排 vs 速抽）。

### 6. 配置多语言 + 运行单语言

YAML 中 prompt 与字段描述以 `{zh, en}` dict 形式存储所有语言版本；`localize_template(cfg, language)` 在创建实例时按目标语言"折叠"成单语言 `TemplateCfg`，运行时不再做语言判断。这样一份模板配置即可服务多语言用户，而运行期开销与单语言一致。

## 五、KA 生命周期状态机

下图的 `Empty / Populated / Indexed / Dumped` 是 KA 的四个核心状态，转换由用户主动调用触发。

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> Populated: parse(text) / load(folder)
    Populated --> Populated: feed_text(text) 增量合并
    Populated --> Indexed: build_index / 首次 search 触发
    Indexed --> Populated: feed_text → clear_index 失效
    Populated --> Empty: clear() → _init_internal_state
    Populated --> Dumped: dump(folder)
    Dumped --> Populated: load(folder) 重建
    Indexed --> Dumped: dump (含 index/)
```

状态转换的关键规则：`parse` 返回**新实例**（不污染原实例，便于预览/分支），`feed_text` 修改**当前实例**并支持链式调用；任何数据变更都会让索引失效（`clear_index`），由下一次 `search`/`build_index` 惰性重建；`clear()` 回到 `Empty` 是唯一的全量重置入口。

## 六、模块依赖关系

下图展示 `hyperextract` 内部子包的依赖方向。

```mermaid
graph LR
    CLI[cli] --> U[utils.template_engine]
    MCP[mcp_server] --> U
    SDK[__init__] --> U
    SDK --> T[types]
    U --> T
    U --> MTH[methods]
    MTH --> T
    T --> UC[utils.client]
    U --> UC
```

依赖方向收敛在 `types` 与 `utils.template_engine`，二者是核心：`methods` 依赖 `types`（因为每个 Method 继承自某个 AutoType），`template_engine` 同时依赖 `types`（实例化）与 `methods`（`method/` 分支）。解耦点有三处：CLI/MCP/SDK 互不依赖、只共享 `utils`；`types` 不反向依赖 `methods`，保证 AutoType 可独立用于自建流水线；`utils.client` 是唯一的运行时依赖收口，所有 LLM/Embedder 都从这里注入，便于 mock 与切换供应商。

## 七、小结

核心要点回顾：

1. **三层单向依赖**：接口层 → 核心层 → 基础层，无反向引用，替换任一层不波及其余。
2. **Template 为门面、Factory 为枢纽**：三源 `source` 统一成 `TemplateCfg`，再按 `type` 分发到 8 种 AutoType / 9 种 Method。
3. **四钩子统一写入路径**：`_init_data_state / _set_data_state / _update_data_state / _init_index_state` 让 `parse / feed / load / __add__` 共用一套状态机。
4. **注册表 + 多语言折叠**：方法即插件，配置存多语言、运行用单语言。
5. **Client 收口运行时依赖**：LLM/Embedder 一律注入，便于测试与换供应商。

与其他篇关联：本篇聚焦架构骨架，→ 02 AutoTypes 篇深入 8 种数据结构的内部表示与合并算法，→ 03 Methods 篇深入 9 种抽取方法的算法差异，→ 04 TemplateEngine 篇深入 YAML 解析与 prompt 构造管道。

实践小贴士：调试时优先用 `parse` 而非 `feed_text`，因为它不污染当前实例；大文档调小 `chunk_size` 并提高 `max_workers` 换吞吐；落盘后 `index/` 缺失可忽略，下次 `search` 会惰性重建；想新增方法只需写一个继承自合适 AutoType 的类并 `register_method`，无需碰 Factory。
