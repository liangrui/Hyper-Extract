# 05 · 接口层篇：CLI、MCP 与 Provider 系统

> 一句话定位：HyperExtract 用 CLI（he）、MCP Server（he-mcp）、Python SDK 三种接口共享同一套 Provider 抽象与 Template Engine 核心，让同一份配置驱动命令行、AI Agent 与脚本三种调用方式。

## 一、概述（总）

HyperExtract 把"算法核心"（AutoType + Template Engine + Methods）与"用户入口"彻底分层。三种接口形式各异，但都向下汇聚到 [hyperextract/utils/template_engine](file:///workspace/hyperextract/utils/template_engine/) 与 [hyperextract/utils/client.py](file:///workspace/hyperextract/utils/client.py)：CLI 用 Typer+Rich 提供人机交互，MCP Server 用 FastMCP 暴露给 AI Agent，Python SDK 直接调用 `Template.create`。三者读取同一份 `~/.he/config.toml`，由 Provider 系统统一抽象 LLM/Embedder 的差异。

```mermaid
flowchart TB
    CLI[CLI: he<br/>Typer + Rich]
    MCP[MCP Server: he-mcp<br/>FastMCP stdio]
    SDK[Python SDK<br/>Template.create]
    CLI --> Config[~/.he/config.toml]
    MCP --> Config
    SDK --> Config
    Config --> Provider[Provider 系统<br/>create_llm / create_embedder]
    Provider --> Core[Template Engine 核心层]
    CLI --> Core
    MCP --> Core
    SDK --> Core
```

本篇先逐一拆解三大接口，再深入 Provider 系统的 preset、字符串简写、兼容性封装与校验规则，最后讲清三接口共享客户端的机制。

## 二、CLI 详解（分）

### 2.1 Typer app 结构

入口在 [cli.py](file:///workspace/hyperextract/cli/cli.py)，主 app `typer.Typer(name="he", ...)`（[L34](file:///workspace/hyperextract/cli/cli.py#L34)）挂载三个子 app：`list_app`（[commands/list.py](file:///workspace/hyperextract/cli/commands/list.py)）、`config_app`（[commands/config.py](file:///workspace/hyperextract/cli/commands/config.py)）、`export_app`（cli.py 内部 [L446](file:///workspace/hyperextract/cli/cli.py#L446)）。`@app.callback()` 在无子命令时打印 LOGO（[utils.py L13](file:///workspace/hyperextract/cli/utils.py#L13)）与分 section 的命令面板。`__main__.py` 仅一行 `from .cli import app; app()`，对应 `python -m hyperextract.cli`。

### 2.2 命令矩阵

| 命令 | 作用 | 需要 LLM | 需要索引 | 校验级别 |
| --- | --- | --- | --- | --- |
| `he parse` | 抽取新 KA，可选自动建索引 | 是 | 否（可选） | `validate_config` |
| `he feed` | 向已有 KA 追加文档 | 是 | 否 | `validate_ka_path` |
| `he build-index` | 构建语义检索索引 | 是（embedder） | 否 | `validate_ka_with_data` |
| `he show` | 用 OntoSight 可视化 KA | 是 | 否 | `validate_ka_with_data` |
| `he info` | 查看 KA 元数据与节点/边计数 | 否 | 否 | `validate_ka_with_data` |
| `he search` | 语义检索节点/边 | 是（embedder） | 是 | `validate_ka_with_index` |
| `he talk` | RAG 问答（单次或交互） | 是 | 是 | `validate_ka_with_index` |
| `he clean` | 删除索引或整个 KA | 否 | 否 | `validate_ka_with_data` |
| `he export obsidian` | 导出为 Obsidian vault | 否 | 否 | `validate_ka_with_data` |

`talk` 的交互模式由 `chat_loop`（[L653](file:///workspace/hyperextract/cli/cli.py#L653)）实现，逐行读取 `> ` 提示，遇到 `exit/quit/q` 或 `KeyboardInterrupt` 退出。`select_template_interactive`（[L161](file:///workspace/hyperextract/cli/cli.py#L161)）支持按编号或关键字搜索 `Gallery.list()` 返回的模板。

```mermaid
flowchart TD
    he[he 主 app]
    he --> parse[parse]
    he --> show[show]
    he --> info[info]
    he --> search[search]
    he --> talk[talk]
    he --> feed[feed]
    he --> build[build-index]
    he --> clean[clean]
    he --> list_app[list app]
    he --> config_app[config app]
    he --> export_app[export app]
    list_app --> list_t[template]
    list_app --> list_m[method]
    config_app --> cfg_show[show]
    config_app --> cfg_llm[llm]
    config_app --> cfg_emb[embedder]
    config_app --> cfg_init[init]
    export_app --> exp_obs[obsidian]
```

### 2.3 配置管理

配置文件位于 `~/.he/config.toml`（[config.py L12-13](file:///workspace/hyperextract/cli/config.py#L12)），用 `tomllib` 读、`tomli_w` 写。`ConfigManager`（[L114](file:///workspace/hyperextract/cli/config.py#L114)）持有 `LLMConfig` 与 `EmbedderConfig` 两个 dataclass（均含 `provider/model/api_key/base_url` 四字段）。`_load`/`_save` 在 toml 文件与 dataclass 间双向同步，`get_llm_config`/`get_embedder_config` 在返回时叠加环境变量回退（`_env_api_key` + `OPENAI_BASE_URL`）。

### 2.4 config init 三种模式

`he config init`（[commands/config.py L272](file:///workspace/hyperextract/cli/commands/config.py#L272)）按参数组合分三种模式：

```mermaid
flowchart TD
    Start[he config init] --> Check{provider + api_key?}
    Check -->|两者都有| Quick[快速模式<br/>按 preset 填默认 LLM/Embedder]
    Check -->|仅 api_key| Legacy[遗留模式<br/>provider=openai 默认值]
    Check -->|都没有| Interactive[交互式三步]
    Interactive --> S1[Step1 选 provider<br/>openai/bailian/vllm/custom]
    S1 --> S2[Step2 配 LLM<br/>model/base_url/api_key]
    S2 --> S3[Step3 配 Embedder<br/>model/base_url/api_key]
    S3 --> Save[ConfigManager.set_llm/set_embedder]
    Quick --> Save
    Legacy --> Save
```

交互式中 vLLM 走特殊分支：模型与 base_url 必须手填，api_key 留空时自动填 `"dummy"`（[L417](file:///workspace/hyperextract/cli/commands/config.py#L417)、[L456](file:///workspace/hyperextract/cli/commands/config.py#L456)）。

### 2.5 模板回退机制

`get_template_from_ka`（[utils.py L109](file:///workspace/hyperextract/cli/utils.py#L109)）实现可移植性：先读 KA 目录下 `metadata.json` 的 `template` 字段，若 `Gallery.get(template)` 命中预设则直接用预设名；否则在 KA 目录下查找 `{template}.yaml`，命中则返回本地路径。这样自定义模板随 KA 目录一起拷贝即可复现，无需安装到 presets。

### 2.6 三级路径校验

[utils.py](file:///workspace/hyperextract/cli/utils.py) 提供三级递进校验：`validate_ka_path`（[L36](file:///workspace/hyperextract/cli/utils.py#L36)，仅校验目录存在）→ `validate_ka_with_data`（[L61](file:///workspace/hyperextract/cli/utils.py#L61)，加 `data.json`）→ `validate_ka_with_index`（[L85](file:///workspace/hyperextract/cli/utils.py#L85)，加非空 `index/`）。`clean --all` 也走 `validate_ka_with_data`，确保 `shutil.rmtree` 永远不会误删一个误输入的普通目录。`validate_config`（[L144](file:///workspace/hyperextract/cli/utils.py#L144)）独立于路径校验，先确认 LLM/Embedder 配置有效再放行。

## 三、Provider 系统（分）

### 3.1 PROVIDER_PRESETS

[client.py](file:///workspace/hyperextract/utils/client.py) 的 `PROVIDER_PRESETS`（[L31](file:///workspace/hyperextract/utils/client.py#L31)）与 [config.py](file:///workspace/hyperextract/cli/config.py) 中重复定义，内容一致：

| provider | base_url | 默认 LLM | 默认 embedder |
| --- | --- | --- | --- |
| `openai` | `https://api.openai.com/v1` | `gpt-4o-mini` | `text-embedding-3-small` |
| `bailian` | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen3.6-plus` | `text-embedding-v4` |
| `vllm` | `None`（必须显式） | `None` | `None` |
| `anthropic` | `""`（原生 SDK 默认） | `claude-opus-4-8` | `None` |
| `claude` | `""` | `claude-opus-4-8` | `None` |

注意 `anthropic`/`claude` 没有 embedder——Anthropic 不提供嵌入 API，必须另配 OpenAI 兼容 embedder。

### 3.2 字符串简写解析

`_parse_client_spec`（[L238](file:///workspace/hyperextract/utils/client.py#L238)）支持 `provider:model@base_url` 简写，三种形态都可：

```mermaid
flowchart LR
    Spec[spec 字符串] --> Split[按 ':' 分割<br/>provider | rest]
    Split --> HasRest{rest 非空?}
    HasRest -->|否| UsePreset[用 preset 默认 model]
    HasRest -->|是| HasAt{rest 含 '@'?}
    HasAt -->|否| Model[rest 全部为 model<br/>base_url 用 preset]
    HasAt -->|是| SplitAt[按 '@' 分割<br/>model | base_url]
    UsePreset --> Merge[合并 preset 默认值]
    Model --> Merge
    SplitAt --> Merge
    Merge --> Out[provider/model/base_url/api_key dict]
```

dict 形态直接透传，保留 spec 中额外的 kwargs（如 `temperature`）。

### 3.3 API key 环境变量回退

`PROVIDER_API_KEY_ENV`（[L68](file:///workspace/hyperextract/utils/client.py#L68)）只显式登记 `anthropic`/`claude` → `(ANTHROPIC_API_KEY, CLAUDE_API_KEY)`，其余 provider 经 `_env_api_key` 默认回退到 `OPENAI_API_KEY`。这意味着百炼/vLLM 等兼容服务可直接复用 OpenAI key 环境变量。

### 3.4 CompatibleEmbeddings

`CompatibleEmbeddings`（[L86](file:///workspace/hyperextract/utils/client.py#L86)）专门解决 Bailian/DashScope 等 OpenAI 兼容服务不接受预分词输入的问题。`langchain_openai` 的 `OpenAIEmbeddings` 在 `tiktoken_enabled=True` 时会把文本预编码为整数列表发给 API，OpenAI 官方接受，但 DashScope 等会拒绝。`CompatibleEmbeddings` 直接用 `openai.OpenAI` 客户端发字符串，并用 tiktoken 在客户端侧做分块（`_split_texts` [L138](file:///workspace/hyperextract/utils/client.py#L138)，`_max_tokens=8191`），同时把每批限制在 `max_batch_size=10`（DashScope 上限）。多块文本按 chunk 计数求真实均值，空白文本跳过请求并在事后用零向量回填，避免对空字符串触发 400。

`create_embedder`（[L368](file:///workspace/hyperextract/utils/client.py#L368)）的分支逻辑：Anthropic provider 直接抛 `ValueError`；`base_url` 与 `OPENAI_API_URL` 不一致时返回 `CompatibleEmbeddings`，否则返回原生 `OpenAIEmbeddings`。

### 3.5 json_schema 兼容性硬约束

部分模型仅支持 `json_object` 而不支持 `json_schema` 结构化约束（如 `qwen-max`、`deepseek-v3`），故未列入官方验证矩阵；推荐使用 `qwen-plus`/`qwen-turbo`/`deepseek-r1` 等已验证模型，避免约束解码失败。

### 3.6 Anthropic 特殊性

`ANTHROPIC_PROVIDERS = ("anthropic", "claude")`（[L65](file:///workspace/hyperextract/utils/client.py#L65)）。`create_llm`（[L307](file:///workspace/hyperextract/utils/client.py#L307)）命中 Anthropic 时改走 `langchain_anthropic.ChatAnthropic`，跳过 `base_url`（SDK 默认 `api.anthropic.com`），并把 `max_tokens` 默认提到 4096（Anthropic 强制要求该参数，1024 会截断大结构化抽取）。需安装 `pip install 'hyperextract[anthropic]'`。

### 3.7 配置优先级

`ConfigManager._resolve_base_url`（[config.py L148](file:///workspace/hyperextract/cli/config.py#L148)）与 `get_llm_config`/`get_embedder_config` 共同决定取值顺序：

```mermaid
flowchart LR
    Explicit[显式 base_url / api_key] -->|有则用| Final[最终值]
    Explicit -->|无| Preset[provider preset]
    Preset -->|有则用| Final
    Preset -->|无| Env[OPENAI_BASE_URL / OPENAI_API_KEY]
    Env --> Final
```

vLLM 的 preset `base_url=None` 是特例——若用户未显式提供，`_resolve_base_url` 会抛 `ValueError` 提示必须显式设置。

### 3.8 validate 规则

`ConfigManager.validate`（[config.py L241](file:///workspace/hyperextract/cli/config.py#L241)）规则简洁：vLLM provider 仅要求 `base_url` 非空（api_key 可空或 dummy）；其余 provider 必须有 `api_key`，否则提示运行 `he config llm --api-key`。LLM 与 embedder 各自独立校验。

## 四、MCP 服务器（分）

[mcp_server.py](file:///workspace/hyperextract/mcp_server.py) 用 FastMCP 暴露只读工具集，`SERVER_NAME = "hyper-extract"`（[L33](file:///workspace/hyperextract/mcp_server.py#L33)）。`build_server`（[L233](file:///workspace/hyperextract/mcp_server.py#L233)）遍历五个函数 `list_templates/info/search/ask/export_obsidian` 调 `server.tool()` 注册。模块 docstring 明确强调"Read + export only — it never creates, mutates, or deletes a KA"。

### 4.1 五工具矩阵

| 工具 | 签名要点 | 需要 LLM | 需要索引 | 只读 |
| --- | --- | --- | --- | --- |
| `list_templates` | 无参，返回 JSON 数组 | 否 | 否 | 是 |
| `info` | `ka_path` | 否 | 否 | 是 |
| `search` | `ka_path, query, top_k=5` | 是 | 是 | 是 |
| `ask` | `ka_path, question, top_k=5` | 是 | 是 | 是 |
| `export_obsidian` | `ka_path, output, vault_name="", overwrite=False` | 否 | 否 | 仅写目标 vault |

### 4.2 内部辅助与客户端来源

`_get_clients`（[L41](file:///workspace/hyperextract/mcp_server.py#L41)）直接调 `get_client()`，与 CLI 共享 `~/.he/config.toml`。`_template_and_lang`（[L48](file:///workspace/hyperextract/mcp_server.py#L48)）从 KA 的 `metadata.json` 读 `template` 与 `lang`。`_load_ka`（[L60](file:///workspace/hyperextract/mcp_server.py#L60)）用 `Template.create(template, lang, llm_client=llm, embedder=emb)` 显式传入客户端，再 `ka.load(path)`。注意 `_load_ka` 要求 `data.json` 存在，但 `search`/`ask` 内部仍 catch `ValueError` 提示先 `he build-index`。

### 4.3 ask 调用时序

```mermaid
sequenceDiagram
    participant Agent as 外部 Agent
    participant Server as FastMCP Server
    participant Load as _load_ka
    participant Core as Template Engine
    Agent->>Server: ask(ka_path, question, top_k)
    Server->>Load: _load_ka(ka_path)
    Load->>Load: _template_and_lang 读 metadata.json
    Load->>Load: _get_clients 取 llm/embedder
    Load->>Core: Template.create + ka.load
    Core-->>Load: KA 实例
    Load-->>Server: ka
    Server->>Core: ka.chat(question, top_k)
    Core-->>Server: response.content
    Server-->>Agent: 答案文本
```

启动方式为 `he-mcp` 或 `python -m hyperextract.mcp_server`，默认 stdio transport，依赖 `pip install 'hyperextract[mcp]'`。

## 五、Obsidian 导出（分）

[obsidian.py](file:///workspace/hyperextract/utils/obsidian.py) 的 `export_to_obsidian`（[L379](file:///workspace/hyperextract/utils/obsidian.py#L379)）把图型 KA 转成 Obsidian vault：每个节点写成一份 Markdown 笔记，YAML front-matter 装载节点字段，边以 `[[wikilink]]` 形式列在源节点的 Relationships 区。仅 graph 家族（graph/hypergraph/temporal/spatial/spatio-temporal）支持，因为只有图型才有节点+边结构。

```mermaid
flowchart LR
    Nodes[节点列表] --> Resolve[_resolve_notes<br/>解析 title + 去重 stem]
    Edges[边列表] --> Rel[_build_relationships<br/>按源节点分组]
    Resolve --> Render[_render_note<br/>front-matter + # title + Relationships]
    Rel --> Render
    Render --> Files[*.md 笔记文件]
    Resolve --> Idx[_render_index<br/>map-of-content 索引]
    Idx --> IndexFile[index 笔记]
```

`_resolve_notes`（[L189](file:///workspace/hyperextract/utils/obsidian.py#L189)）用 `sanitize_filename` 把标题转成文件名 stem 并解决冲突（追加 `(2)/(3)` 后缀）。`_build_relationships`（[L251](file:///workspace/hyperextract/utils/obsidian.py#L251)）对超图把首个 incident 节点当源、其余当目标。`_render_frontmatter`（[L115](file:///workspace/hyperextract/utils/obsidian.py#L115)）用极简手写 YAML 序列化（`_needs_quote` 判断是否需引用），零额外依赖。导出整体只依赖 Python 标准库 + pydantic。

## 六、三接口共享客户端机制（分）

CLI、MCP、SDK 三种入口最终都汇聚到 `get_client()`（[client.py L493](file:///workspace/hyperextract/utils/client.py#L493)）或 `Template.create` 的默认参数。`get_client` 内部构造 `ConfigManager`，读 `~/.he/config.toml`，调 `create_llm`/`create_embedder` 产出 `(llm, embedder)` 元组。`Template.create` 在 `llm_client`/`embedder` 缺省时也会回落到 `get_client()`。

```mermaid
flowchart TB
    CLI[CLI 命令] --> VC[validate_config<br/>ConfigManager]
    MCP[MCP _get_clients] --> GC[get_client]
    SDK[SDK Template.create] --> GC
    VC --> CM[ConfigManager<br/>读 ~/.he/config.toml]
    GC --> CM
    CM --> CL[create_llm]
    CM --> CE[create_embedder]
    CL --> TE[Template Engine]
    CE --> TE
    TE --> AT[AutoType 实例]
```

这种设计意味着用户只需 `he config init` 一次，三种接口即可共享同一套 provider/model/key，无需在每个入口重复配置。

## 七、小结（总）

### 核心要点

1. **三接口同构**：CLI/MCP/SDK 共享 `~/.he/config.toml` 与 Template Engine，差异只在入口层。
2. **Provider 抽象统一差异**：`PROVIDER_PRESETS` + `_parse_client_spec` + `CompatibleEmbeddings` 把 OpenAI/百炼/vLLM/Anthropic 四类后端收敛到统一的 `(llm, embedder)` 接口。
3. **CLI 校验分级**：路径三级 + 配置一级，避免误操作；`clean --all` 也要先过 `validate_ka_with_data`。
4. **MCP 严格只读**：五工具只读 + 导出，永不创建/修改/删除 KA，安全暴露给外部 Agent。
5. **模板回退保可移植**：preset 名优先、本地 yaml 兜底，自定义模板随 KA 拷贝即可复现。

### 关联

→ 09 使用指南篇可看具体使用案例（首次 `he config init`、`he parse` 全流程、`he-mcp` 接入 Claude Desktop 等）。

### 实践小贴士

- **vLLM 本地部署建议关闭 thinking 模式**：避免 `<think>` 标签与 json_schema 约束解码冲突，导致结构化输出失败。
- **Anthropic 必须另配 embedder**：`anthropic`/`claude` 无嵌入 API，建议搭 `openai:text-embedding-3-small` 或本地 `vllm:bge-m3@http://localhost:8001/v1`。
- **百炼用户**：embedder 自动走 `CompatibleEmbeddings`，无需手动处理分块；模型选 `qwen-plus`/`qwen-turbo` 而非 `qwen-max`，确保 json_schema 可用。
- **`he config init` 推荐交互式**：三步引导比单纯 `--api-key` 更不易漏配 embedder。
