# 09 · 使用指南篇：从安装到实战

> 一句话定位：本篇把 HyperExtract 的安装、配置与三条使用路径（CLI / Python SDK / MCP）串成可上手的工作流，配 5+ 真实案例与故障排查，读完即可跑通"文档 → 知识摘要 → 检索问答 → 导出"的完整闭环。

## 一、概述（总）

HyperExtract 提供**三条互补的使用路径**，三者共享同一份 `~/.he/config.toml` 配置与同一套 Template Engine 核心，差异只在入口形态：

- **CLI（`he`）**——最常用，零代码即可完成解析、检索、对话、可视化、导出，适合一次性任务、批处理脚本与不写代码的使用者。
- **Python SDK**——最灵活，能直接实例化 AutoType、链式 `feed_text`、序列化 `dump`/`load`、自定义 Provider，适合嵌入业务管线、做研究复现。
- **MCP Server（`he-mcp`）**——面向 Agent 集成，把已构建的 KA 以只读工具暴露给 Claude Desktop / IDE Agent，适合把知识库接入对话式 AI。

下图对比三路径的入口、典型调用与适用场景：

```mermaid
flowchart LR
    subgraph 入口["三种入口"]
        CLI["CLI: he<br/>命令行零代码"]
        SDK["Python SDK<br/>Template.create / AutoGraph"]
        MCP["MCP: he-mcp<br/>stdio 服务"]
    end
    Config["~/.he/config.toml<br/>Provider + api_key"]
    Core["Template Engine 核心<br/>AutoType + Methods"]
    CLI --> Config
    SDK --> Config
    MCP --> Config
    Config --> Core
    CLI -.批量/一次性.-> Scene1["研究/财报/批量脚本"]
    SDK -.嵌入业务.-> Scene2["研究复现/自定义类型"]
    MCP -.Agent 集成.-> Scene3["Claude Desktop/IDE"]
```

选型建议：**首次体验 → CLI**；**要嵌入代码或自定义 schema → SDK**；**要让 AI 助手查询已有 KA → MCP**。三条路径并不互斥，常常组合使用（CLI 解析 + SDK 二次处理 + MCP 暴露给 Agent）。

## 二、安装（分）

HyperExtract 要求 **Python ≥ 3.11**，依赖 LLM 的结构化输出能力（`json_schema` 或 Function Calling）。安装分两种形态：CLI 工具与 Python 库。

```bash
# 方式一：安装为 CLI 工具（推荐 uv，全局可用 he 命令）
uv tool install hyperextract
# 或 pipx install hyperextract

# 方式二：安装为 Python 库（SDK 用）
uv pip install hyperextract
# 或 pip install hyperextract
```

可选 extras 按需安装（详见 [installation.md](file:///workspace/docs/zh/getting-started/installation.md)）：

| extras | 作用 |
| --- | --- |
| `[anthropic]` | 启用 Anthropic Claude 作为 LLM |
| `[google]` | 启用 Google Gemini |
| `[mcp]` | 启用 MCP Server（`he-mcp`） |
| `[all]` | 一次性安装全部 extras |
| `[dev]` | 开发贡献用，可编辑模式 `pip install -e ".[dev]"` |

验证安装：CLI 跑 `he --version`，Python 跑 `import hyperextract; print(hyperextract.__version__)`。

下图给出按用途选择安装方式的决策路径：

```mermaid
flowchart TD
    Start["需要使用 HyperExtract"] --> Q1{"主要用法?"}
    Q1 -->|"命令行为主/零代码"| CLI["uv tool install hyperextract"]
    Q1 -->|"嵌入 Python 代码"| SDK["uv pip install hyperextract"]
    Q1 -->|"AI Agent 集成"| Both["先 pip install hyperextract<br/>再 pip install 'hyperextract[mcp]'"]
    CLI --> Q2{"要 Claude/Gemini?"}
    Q2 -->|"是"| Extra1["追加 [anthropic] / [google]"]
    Q2 -->|"否"| Done["完成"]
    SDK --> Q2
    Both --> Done
```

## 三、配置（分）

### 3.1 三种配置模式

`he config init` 是首次配置的入口，支持三种模式（详见 [cli-quickstart.md](file:///workspace/docs/zh/getting-started/cli-quickstart.md)）：

- **快速模式**：`he config init -p <provider> -k <api_key>`，一次写入 provider 与密钥。
- **遗留模式**：`he config init -k <api_key>`，仅写 api_key，provider 默认走 OpenAI。
- **交互式模式**：`he config init` 不带参数，三步交互式分别选 LLM provider、embedder provider、填写密钥与 base_url。

```bash
# OpenAI 快速配置
he config init -p openai -k YOUR_OPENAI_API_KEY

# 百炼（阿里云）快速配置
he config init -p bailian -k YOUR_BAILIAN_API_KEY
```

### 3.2 环境变量与配置文件

除 CLI 配置外，也可用环境变量（参考 [.env.example](file:///workspace/.env.example)）：`OPENAI_API_KEY`、`OPENAI_BASE_URL`（代理时配置）、`ANTHROPIC_API_KEY`（或别名 `CLAUDE_API_KEY`）。配置最终落到 `~/.he/config.toml`，包含 `[llm]` / `[embedder]` / `[defaults]` 等段，CLI 与 MCP 共享此文件。`he config show` 可查看当前生效配置。

### 3.3 本地 vLLM 部署

数据不出本机时推荐 vLLM 部署 Qwen3.5-9B + bge-m3（参考 [vllm_demo.py](file:///workspace/examples/providers/vllm_demo.py) 与 [provider-system.md](file:///workspace/docs/zh/concepts/provider-system.md)）：

```bash
# 1. 启动 LLM（关闭 thinking 模式，避免与约束解码冲突）
vllm serve /path/to/qwen3.5-9b-gptq-marlin \
  --served-model-name Qwen/Qwen3.5-9B \
  --trust-remote-code --quantization gptq_marlin --dtype bfloat16 \
  --max-model-len 8192 --gpu-memory-utilization 0.90 \
  --default-chat-template-kwargs '{"enable_thinking": false}' \
  --port 8000 --api-key dummy

# 2. 启动 Embedding 服务
vllm serve BAAI/bge-m3 --task embed --dtype float16 \
  --max-model-len 8192 --port 8001

# 3. CLI 写入配置
he config llm -p vllm -u http://localhost:8000/v1 -k dummy -m Qwen/Qwen3.5-9B
he config embedder -p vllm -u http://localhost:8001/v1 -k dummy -m BAAI/bge-m3
```

### 3.4 Provider 兼容矩阵

| 平台 | LLM | Embedder | `json_schema` | 备注 |
| --- | --- | --- | :---: | --- |
| OpenAI | gpt-4o / gpt-4o-mini / gpt-5 | text-embedding-3-small | ✅ | 官方原生支持，推荐 |
| Anthropic | claude-opus-4-8 / sonnet-4-6 / haiku-4-5 | ❌（无嵌入接口） | ✅（工具调用） | 需 `[anthropic]`，嵌入搭配 OpenAI 兼容 |
| 阿里云百炼 | qwen-plus / qwen-turbo / deepseek-r1 | text-embedding-v4 | ✅ | 直接可用 |
| 阿里云百炼 | qwen-max / deepseek-v3 | — | ❌ | 仅 `json_object`，不可用 |
| 本地 vLLM | Qwen3.5-9B (GPTQ-Marlin) | bge-m3 | ✅ | 必须关闭 thinking 模式 |

配置优先级如下图所示：CLI 参数 > 环境变量 > `~/.he/config.toml` > 代码默认值。

```mermaid
flowchart TD
    A["CLI 参数 -p / -k / -u"] --> Win["最高优先级"]
    B["环境变量 OPENAI_API_KEY 等"] --> Mid
    C["~/.he/config.toml"] --> Low
    D["代码内 create_client 默认"] --> Lowest
    Win --> Mid["次高"]
    Mid --> Low["次低"]
    Low --> Lowest["最低"]
```

## 四、CLI 完整使用流程（含 5 个案例，分）

CLI 是最常用的入口。完整生命周期为：`parse` → `feed` → `build-index` → `search`/`talk` → `show`/`export` → `clean`。下面用 5 个案例覆盖每个环节。

### 案例 1：研究论文 → 知识图谱

最经典的"一文一图谱"场景（参考 README 30 秒快速开始）：

```bash
he parse examples/en/tesla.md -t general/biography_graph -o ./output/ -l en
he show ./output/
```

`-t general/biography_graph` 用传记图谱模板，`-o ./output/` 指定输出目录，`-l en` 声明语言。`he show` 会在浏览器打开交互式可视化。流程如下：

```mermaid
flowchart LR
    Doc["tesla.md"] --> Parse["he parse -t general/biography_graph"]
    Parse --> KA["./output/<br/>data.json + metadata.json"]
    KA --> Show["he show<br/>浏览器可视化"]
```

### 案例 2：财报 → 实体抽取

金融域模板直接给出实体与关系（参考 [finance_template.py](file:///workspace/examples/zh/templates/finance_template.py) 与 README 案例）：

```bash
he parse earnings.md -t finance/earnings_graph -o ./finance_kb/
he search ./finance_kb/ "关键风险因子有哪些"
```

finance 域还提供 `finance/earnings_summary`（电话会议摘要）、`finance/event_timeline`（重大事件时间线）、`finance/ownership_graph`（股权结构图）、`finance/risk_factor_set`（风险因子集合）、`finance/sentiment_model`（市场情绪模型）等模板，按场景替换 `-t` 即可。

### 案例 3：增量更新已有 KA

无需重新解析即可追加文档（参考 [cli-quickstart.md](file:///workspace/docs/zh/getting-started/cli-quickstart.md) 第 7 步）：

```bash
he feed ./output/ new_doc.md        # 追加新文档
he info ./output/                   # 查看节点/边计数变化
he build-index ./output/ -f         # 强制重建索引
```

`he feed` 复用原模板与 provider，对增量文本做抽取并与已有节点去重合并；`-f` 触发完全重建索引。

```mermaid
flowchart LR
    KA["已有 KA ./output/"] --> Feed["he feed new_doc.md"]
    NewDoc["new_doc.md"] --> Feed
    Feed --> Merge["去重合并<br/>节点/边增量"]
    Merge --> Info["he info 查看计数"]
    Info --> Build["he build-index -f"]
```

### 案例 4：搜索与问答

检索与对话需要索引先行（参考 [workflow.md](file:///workspace/docs/zh/cli/workflow.md)）：

```bash
he search ./output/ "苏轼的代表作有哪些" -n 5    # 语义检索节点/边
he talk ./output/ -q "用三句话总结生平"          # 单次 RAG 问答
he talk ./output/ -i                             # 交互式对话
```

`he search` 即便关键词不完全匹配也能命中；`he talk -i` 进入 REPL，输入 `exit`/`quit` 退出。

### 案例 5：Obsidian 导出

把图谱导出为 Markdown + `[[wikilinks]]` 的 vault（README PR #37 新功能）：

```bash
he export obsidian ./output/ -o ./vault/
```

导出后用 Obsidian 打开 `./vault/` 即可获得节点为笔记、关系为双链的知识网络。

完整 CLI 生命周期一图概览：

```mermaid
flowchart LR
    Parse["he parse"] --> Feed["he feed"]
    Feed --> Build["he build-index"]
    Build --> Search["he search"]
    Build --> Talk["he talk"]
    Search --> Show["he show"]
    Talk --> Show
    Show --> Export["he export obsidian"]
    Export --> Clean["he clean<br/>删索引或整个 KA"]
```

## 五、Python SDK 使用（含案例，分）

SDK 把 CLI 的所有能力开放为可编程接口。最简用法（参考 [python-quickstart.md](file:///workspace/docs/zh/getting-started/python-quickstart.md)）：

```python
from dotenv import load_dotenv
load_dotenv()
from hyperextract import Template

ka = Template.create("general/biography_graph", language="zh")
result = ka.parse(text)        # 返回 KnowledgeAbstract
print(len(result.nodes), len(result.edges))
result.build_index()           # 构建检索索引
result.show()                  # 浏览器可视化
```

### 自定义 AutoType

绕过模板，直接实例化 AutoGraph 等 AutoType（参考 [graph_demo.py](file:///workspace/examples/zh/autotypes/graph_demo.py)）：

```python
from pydantic import BaseModel, Field
from hyperextract.types import AutoGraph

class Entity(BaseModel):
    name: str = Field(description="实体名称")
    type: str = Field(description="实体类型")
    description: str = Field(description="实体描述")

class Relation(BaseModel):
    source: str; target: str; type: str; description: str

graph = AutoGraph[Entity, Relation](
    node_schema=Entity, edge_schema=Relation,
    node_key_extractor=lambda x: x.name,
    edge_key_extractor=lambda x: f"{x.source}-{x.type}-{x.target}",
    nodes_in_edge_extractor=lambda x: (x.source, x.target),
    llm_client=llm, embedder=embedder,
)
graph.feed_text(text)
graph.build_index()
graph.chat("问题")
```

### 增量更新与序列化

链式 `feed_text` 累积知识，`dump`/`load` 持久化（参考 [python-quickstart.md](file:///workspace/docs/zh/getting-started/python-quickstart.md) 第 6-7 步）：

```python
result.feed_text(text1).feed_text(text2)   # 链式追加
result.dump("./my_ka/")                     # 保存
new_ka = Template.create("general/biography_graph", language="zh")
new_ka.load("./my_ka/")                     # 加载
```

### 直接调用 Method

无需模板，直接用方法实现（参考 [itext2kg_demo.py](file:///workspace/examples/zh/methods/itext2kg_demo.py) 与 [light_rag_demo.py](file:///workspace/examples/zh/methods/light_rag_demo.py)）：

```python
from hyperextract.methods.typical import iText2KG
from hyperextract.methods.rag import Light_RAG

ka = iText2KG(llm_client=llm, embedder=embedder)
ka.feed_text(text)
ka.chat(question)
```

### 自定义 Provider

通过 `create_client` 切换 Provider（参考 [vllm_demo.py](file:///workspace/examples/providers/vllm_demo.py)、[openai_demo.py](file:///workspace/examples/providers/openai_demo.py)、[bailian_demo.py](file:///workspace/examples/providers/bailian_demo.py)）：

```python
from hyperextract import create_client, AutoGraph

# OpenAI / 百炼
llm, emb = create_client("openai", api_key="sk-xxx")
llm, emb = create_client("bailian", api_key="sk-xxx")

# 本地 vLLM（字符串简写）
llm, emb = create_client(
    llm="vllm:Qwen3.5-9B@http://localhost:8000/v1",
    embedder="vllm:bge-m3@http://localhost:8001/v1",
    api_key="dummy",
)

graph = AutoGraph(instruction="Extract people and their relationships",
                  llm_client=llm, embedder=emb, ...)
graph.parse(text)
```

SDK 典型流程一图概括：

```mermaid
flowchart TD
    Create["create_client / Template.create"] --> Parse["parse / feed_text"]
    Parse --> Build["build_index"]
    Build --> Use["chat / search / show"]
    Use --> Dump["dump / load 持久化"]
```

## 六、MCP 使用（分）

MCP Server 把已构建的 KA 以**只读 + 导出**工具暴露给 AI Agent（参考 [mcp.md](file:///workspace/docs/zh/mcp.md)）。

```bash
# 安装（追加 mcp extra）
pip install 'hyperextract[mcp]'

# 启动（stdio 传输，前台运行）
he-mcp
# 等价于 python -m hyperextract.mcp_server
```

服务器读取 `~/.he/config.toml`（与 CLI 同源），因此**先跑 `he config init` 再启动 `he-mcp`**。Claude Desktop 风格的接入配置：

```json
{
  "mcpServers": {
    "hyper-extract": { "command": "he-mcp" }
  }
}
```

5 个工具的调用示例（参考 [mcp.md](file:///workspace/docs/zh/mcp.md) 示例会话）：

| 工具 | 调用示例 | 需要索引 | 需要 LLM |
| --- | --- | :---: | :---: |
| `list_templates` | `list_templates()` | — | — |
| `info` | `info(ka_path="./tesla_kb")` | — | — |
| `search` | `search(ka_path="./tesla_kb", query="War of Currents")` | ✓ | 嵌入器 |
| `ask` | `ask(ka_path="./tesla_kb", question="Who were Tesla's rivals?")` | ✓ | ✓ |
| `export_obsidian` | `export_obsidian(ka_path="./tesla_kb", output="./vault")` | — | 嵌入器 |

MCP 集成架构如下：外部 Agent 通过 stdio 调用 `he-mcp`，后者复用 CLI 的 Provider 与 Template Engine 查询/导出 KA，但不会创建或修改 KA。

```mermaid
flowchart LR
    Agent["Claude Desktop / IDE Agent"] -->|MCP stdio| Server["he-mcp"]
    Server --> Config["~/.he/config.toml"]
    Server --> KA["已构建的 KA 目录<br/>he parse 产物"]
    KA --> Tools["list_templates / info / search / ask / export_obsidian"]
    Tools -->|只读| Result["返回结果给 Agent"]
```

## 七、进阶：自定义模板（分）

最快路径：从 [hyperextract/templates/presets/general/](file:///workspace/hyperextract/templates/presets/) 下的 `base_*.yaml` 复制改造。完整 YAML 结构含 `output`（schema）、`guideline`（抽取指引）、`options`（策略开关）、`identifiers`（去重标识）、`display`（可视化标签）五大块，详见 → 06 篇。

简化版自定义 graph 模板（参考 README 中的模板示例）：

```yaml
language: en
name: Knowledge Graph
type: graph
tags: [general]
description: 'Extract entities and their relationships.'
output:
  entities:
    fields:
    - {name: name, type: str}
    - {name: type, type: str}
    - {name: description, type: str}
  relations:
    fields:
    - {name: source, type: str}
    - {name: target, type: str}
    - {name: type, type: str}
identifiers:
  entity_id: name
  relation_id: '{source}|{type}|{target}'
```

若要从需求反推模板设计，可用 Skills 工作流辅助生成 schema 与 guideline，详见 → 07 篇。模板写好后放到 `~/.he/templates/` 或项目内自定义路径，`he list template` 即可看到。

## 八、故障排查（分）

以下问题取自 [troubleshooting.md](file:///workspace/docs/zh/resources/troubleshooting.md) 与 [provider-system.md](file:///workspace/docs/zh/concepts/provider-system.md)，按发生频率排列：

**1. LLM 不支持 `json_schema`**
现象：百炼 `qwen-max` / `deepseek-v3` 报 `messages must contain the word 'json'` 或不返回 JSON。解决：切换到 `qwen-plus` / `qwen-turbo` / `deepseek-r1`（这三种已验证支持 `json_schema`）。

**2. vLLM thinking 模式冲突**
现象：本地 Qwen3.5 thinking 模式输出 `<think>...</think>` 标签，与约束解码"从首 token 起 JSON 合规"冲突，导致解析失败。解决：启动 vLLM 时加 `--default-chat-template-kwargs '{"enable_thinking": false}'`。百炼渠道的 DeepSeek-R1 已在后端过滤 `<think>`，可正常使用。

**3. 索引加载失败 / 搜索无结果**
现象：`he search` 报 `Search index not built` 或返回空。解决：先 `he info ./output/` 确认 `Index: Built`，未构建则 `he build-index ./output/`；已构建仍无果则 `-f` 强制重建；同时检查 `Nodes > 0`。

**4. 节点去重不理想**
现象：同一实体被抽成多个节点。解决：检查模板的 `identifiers` 段，`entity_id` 应选稳定唯一字段（如 `name`）；自定义 AutoType 时确保 `node_key_extractor` 返回归一化键值（如小写化、去空格）。

**5. 模板未找到 / 输出目录已存在**
前者用 `he list template` 核对名称（注意 `general/biography_graph` 不能简写为 `general/biography`）；后者加 `-f` 强制覆盖或换输出目录。

**6. 提取速度慢 / 内存不足**
长文档会被自动分块；批量处理时用 `--no-index` 跳过解析阶段索引，最后统一 `he build-index`；Python 端可调 `ka.chunk_size = 1024` 与 `ka.max_workers = 5`，并定期 `dump` 中间结果做检查点。

## 九、小结（总）

三条路径各司其职：**CLI 适合一次性任务与脚本化批处理**，**SDK 适合嵌入业务与自定义 schema**，**MCP 适合把已有 KA 暴露给 AI Agent**。配置一次 `~/.he/config.toml`，三路径共享同一 Provider 抽象，可按场景自由切换。

实践小贴士：

- **先跑通最小闭环**：`he config init` → `he parse` → `he show` → `he search`，再加 `feed`、`talk`、`export`。
- **本地部署优先 vLLM**：数据不出本机，Qwen3.5-9B + bge-m3 已验证可用，务必关闭 thinking 模式。
- **增量更新用 `feed` 而非重 `parse`**：保留已有去重结果，仅追加差异。
- **索引是检索/对话的前置条件**：`search`/`talk`/MCP 的 `ask` 都依赖 `build-index`。
- **自定义模板从 `base_*` 复制改造**：5 大块结构固定，改 `output` schema 与 `guideline` 即可覆盖大多数场景。

关联阅读：接口实现的源码细节见 → 05 接口层篇；模板 YAML 完整结构与 6 域模板库见 → 06 篇；用 Skills 工作流反推模板设计见 → 07 篇。
