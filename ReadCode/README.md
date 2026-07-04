# HyperExtract 代码分析文档系列

> "Stop reading. Start understanding." —— 一套从总览到细节再到总结的代码分析文档。

本目录是 [HyperExtract](file:///workspace/hyperextract) 项目的完整代码分析文档系列，采用**"总-分-总"**写作风格：以 00 总览篇起，01–09 分述各模块，10 总结篇收束。每篇配 Mermaid 流程图与文字说明，关键代码均带可点击源码链接。

---

## 文档导航

```mermaid
graph TD
    O[00 总览篇<br/>项目全景+核心概念] --> A[01 架构篇<br/>三层架构+数据流+设计模式]
    A --> B[02 AutoTypes篇<br/>8种智能数据结构]
    B --> C[03 Methods篇<br/>9种抽取算法概览]
    C --> D[04 TemplateEngine篇<br/>YAML→实例管道]
    D --> E[05 接口层篇<br/>CLI+MCP+Provider]
    E --> F[06 Templates篇<br/>6域模板库+设计指南]
    F --> G[07 Skills篇<br/>6个模板设计助手]
    G --> H[08 实验篇 ★<br/>9方法论文原理+流程图+代码追踪]
    H --> I[09 使用指南篇<br/>CLI/Python/MCP实战案例]
    I --> J[10 总结篇<br/>设计哲学+最佳实践+扩展点]
    style O fill:#fef3c7
    style J fill:#fef3c7
    style H fill:#fecaca
```

**图解**：黄色为"总"（00 起、10 收），红色为重头戏实验篇。三色编码对应"总-分-总"结构。

---

## 篇目清单

| # | 篇名 | 定位 | 角色 |
|---|---|---|:---:|
| 00 | [总览篇](file:///workspace/ReadCode/00-overview.md) | 项目全景、四大核心概念、三层架构、能力矩阵、文档导航 | 总 |
| 01 | [架构篇](file:///workspace/ReadCode/01-architecture.md) | 三层架构详解、核心数据流、六大设计模式、KA 生命周期状态机 | 分 |
| 02 | [AutoTypes 篇](file:///workspace/ReadCode/02-autotypes.md) | BaseAutoType 基类、4 生命周期钩子、8 种数据结构、类层次、索引与序列化 | 分 |
| 03 | [Methods 篇](file:///workspace/ReadCode/03-methods.md) | 注册表机制、9 种方法、三种抽取范式对比、选择指南 | 分 |
| 04 | [TemplateEngine 篇](file:///workspace/ReadCode/04-template-engine.md) | Template API、Gallery、Factory 分发、解析管道六剑客、Schema 体系 | 分 |
| 05 | [接口层篇](file:///workspace/ReadCode/05-interfaces.md) | CLI 命令矩阵、Provider 系统、MCP 服务器、Obsidian 导出 | 分 |
| 06 | [Templates 篇](file:///workspace/ReadCode/06-templates.md) | 6 域 37 模板、YAML 结构剖析、设计指南、模板变量机制 | 分 |
| 07 | [Skills 篇](file:///workspace/ReadCode/07-skills.md) | 6 个 Skill、元工作流、cases/references 哲学、与核心层解耦 | 分 |
| 08 | [实验篇 ★](file:///workspace/ReadCode/08-experiments.md) | 9 方法论文原理 + Mermaid 流程推演 + 源码追踪 + 输入输出推演 | 分 |
| 09 | [使用指南篇](file:///workspace/ReadCode/09-usage-guide.md) | 安装配置、CLI/Python/MCP 三路径、5+ 实战案例、故障排查 | 分 |
| 10 | [总结篇](file:///workspace/ReadCode/10-conclusion.md) | 设计哲学、架构亮点、10 条最佳实践、5 大扩展点、横向定位 | 总 |

---

## 阅读路径建议

### 按角色

```mermaid
graph LR
    R[研究者/分析师<br/>想快速上手] --> R1[00 → 09]
    D[开发者<br/>想深入原理] --> D1[00 → 01 → 02 → 03 → 08]
    E[二次开发者<br/>想扩展框架] --> E1[02 → 03 → 04 → 10]
    style R1 fill:#dbeafe
    style D1 fill:#dbeafe
    style E1 fill:#dbeafe
```

### 按目标

| 你的目标 | 推荐阅读顺序 |
|---|---|
| 5 分钟建立全局认知 | 00 总览篇 |
| 立刻跑通第一个 KA | 00 → 09 使用指南篇 |
| 理解整体架构与数据流 | 00 → 01 架构篇 |
| 深入某种数据结构 | 02 AutoTypes 篇 |
| 理解某方法的论文原理 | 08 实验篇 |
| 设计自定义模板 | 06 → 07 → 04 |
| 二次开发/扩展框架 | 02 → 03 → 04 → 10 扩展点指南 |
| 对比同类项目 | 00 横向对比表 → 10 横向定位 |

---

## 系列特色

1. **总分总贯穿**：系列层面（00 总 → 01-09 分 → 10 总）+ 每篇内部（概述 → 详解 → 小结）双重总分总。
2. **图文并茂**：全系列 50+ 张 Mermaid 图（架构图/流程图/类图/时序图/状态图/决策树），每张图前后配文字解读。
3. **源码可溯**：所有代码引用均为可点击 `file:///` 链接，关键位置带行号锚点，直达源文件。
4. **实验为重**：08 实验篇为重头戏，9 种方法各按"论文原理 → 流程推演 → 代码追踪 → 输入输出 → 与原论文差异"五段式详写。
5. **实战导向**：09 使用指南篇含 5+ 可操作案例，覆盖 CLI/Python/MCP 三路径。

---

## 项目快速画像

| 维度 | 内容 |
|---|---|
| 项目 | HyperExtract v0.3.0，Apache-2.0 |
| 定位 | LLM 驱动的知识抽象 (KA) 抽取与演化框架 |
| 架构 | 三层：接口层 (CLI/MCP/SDK) / 核心层 (Template Engine + AutoType + Methods) / 基础层 (Client/OMem/FAISS/SemHash) |
| 能力 | 8 种 AutoType × 9 种 Method × 6 域 37 模板 |
| 技术栈 | Pydantic + LangChain + FAISS + Typer/Rich + FastMCP + structlog + OMem + SemHash + graspologic |
| 论文基础 | GraphRAG / LightRAG / iText2KG / KG-Gen / ATOM / Cog-RAG |

---

## 源码入口速查

| 入口 | 文件 | 说明 |
|---|---|---|
| 包导出 | [__init__.py](file:///workspace/hyperextract/__init__.py) | 对外 API：AutoType 8 种 + Template + create_client |
| 类型基类 | [base.py](file:///workspace/hyperextract/types/base.py) | BaseAutoType，4 生命周期钩子 |
| 方法注册表 | [registry.py](file:///workspace/hyperextract/methods/registry.py) | 9 方法注册 |
| 模板 API | [template.py](file:///workspace/hyperextract/utils/template_engine/template.py) | Template.create/get/list |
| CLI 入口 | [cli.py](file:///workspace/hyperextract/cli/cli.py) | Typer app `he` |
| MCP 入口 | [mcp_server.py](file:///workspace/hyperextract/mcp_server.py) | FastMCP 5 工具 |
| Provider | [client.py](file:///workspace/hyperextract/utils/client.py) | create_client/create_llm/create_embedder |
| 设计指南 | [DESIGN_GUIDE_zh.md](file:///workspace/hyperextract/templates/DESIGN_GUIDE_zh.md) | 模板设计方法论 |

---

> 本系列文档基于 HyperExtract v0.3.0 源码分析撰写，所有内容均 grounded 于实际源文件。
