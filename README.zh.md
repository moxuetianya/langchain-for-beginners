# LangChain 入门 - 课程

<img src="images/lc-beginners-cover.png" alt="LangChain 封面图片" width="800"/>

一门教你开始使用 LangChain 构建 AI Agent 所需的一切知识的课程

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/microsoft/langchain-for-beginners/blob/main/LICENSE)
[![GitHub contributors](https://img.shields.io/github/contributors/microsoft/langchain-for-beginners.svg)](https://github.com/microsoft/langchain-for-beginners/graphs/contributors/)
[![GitHub issues](https://img.shields.io/github/issues/microsoft/langchain-for-beginners.svg)](https://github.com/microsoft/langchain-for-beginners/issues/)
[![GitHub pull-requests](https://img.shields.io/github/issues-pr/microsoft/langchain-for-beginners.svg)](https://github.com/microsoft/langchain-for-beginners/pulls/)

[![GitHub watchers](https://img.shields.io/github/watchers/microsoft/langchain-for-beginners.svg?style=social&label=Watch)](https://github.com/microsoft/langchain-for-beginners/)
[![GitHub forks](https://img.shields.io/github/forks/microsoft/langchain-for-beginners.svg?style=social&label=Fork)](https://github.com/microsoft/langchain-for-beginners/)
[![GitHub stars](https://img.shields.io/github/stars/microsoft/langchain-for-beginners.svg?style=social&label=Star)](https://github.com/microsoft/langchain-for-beginners/)

## 🦜🔗 欢迎

欢迎来到 **LangChain 入门课程**！本课程将涵盖使用 LangChain 和 Python 构建的基础知识。它包含 [**9 个章节**](#-目录)，每个章节侧重于一个特定的概念。要立即**开始使用**，你可以导航到 [课程设置](/00-course-setup/) 章节，但建议你先阅读下面的概述。

### 你将学习和构建的内容

本课程带你从零开始构建健壮的 AI 应用：

- **对话式 AI** - 构建带有流式响应和可定制行为的上下文感知聊天机器人
- **语义搜索** - 创建理解含义而不仅仅是关键词的搜索系统
- **函数调用与工具** - 赋予 AI 使用工具和提取结构化数据的能力
- **自主 Agent** - 构建推理、决策和自主选择工具的 agent
- **MCP 集成** - 使用模型上下文协议标准将 AI 连接到外部服务
- **Agentic RAG** - 构建智能问答系统，agent 决定何时搜索知识库

**最终**，你将对 LangChain 有扎实的理解，并知道如何构建可以部署的真正的 AI 应用！

> **教学方法：** 我们采用 agent 优先的递进方式。你将先学习工具，然后是 agent，然后将它们与文档检索相结合以构建 agentic RAG 系统。这反映了现代生产 AI 系统的构建方式。

别忘了 [star（🌟）](https://github.com/microsoft/langchain-for-beginners/stargazers) 和 [fork 此仓库](https://github.com/microsoft/langchain-for-beginners/fork) 来运行代码。

---

## 📚 目录

本课程包含 **9 个章节**（设置 + 8 个章节），每个章节都在前一个的基础上构建，从头开始教你 LangChain。每个章节包括概念解释、可运行的代码示例和动手挑战。

| # | 章节 | 描述 | 关键概念 |
|---|---------|-------------|--------------|
| 0 | [课程设置](./00-course-setup/README.md) | 设置你的开发环境（本地或云端） | Python、Azure AI Foundry、Codespaces、环境变量 |
| 1 | [LangChain 入门](./01-introduction/README.md) | 理解框架和核心概念 | LangChain 基础、首次 LLM 调用 |
| 2 | [聊天模型与基本交互](./02-chat-models/README.md) | 聊天模型、消息和对话 | 消息类型、流式传输、错误处理、温度 |
| 3 | [提示、消息与结构化输出](./03-prompts-messages-outputs/README.md) | 使用提示、消息数组和类型安全输出 | 消息、模板、结构化输出、Pydantic schema |
| 4 | [函数调用与工具](./04-function-calling-tools/README.md) | 使用函数调用和工具扩展 AI 能力 | Pydantic schema、工具绑定、类型安全 |
| 5 | [Agent 入门](./05-agents/README.md) | 构建推理和选择工具的自主 agent | ReAct 模式、agent 循环、create_agent()、中间件 |
| 6 | [模型上下文协议（MCP）](./06-mcp/README.md) | 使用 MCP 标准将 AI 连接到外部服务 | MCP 服务器、stdio 传输、工具集成、多服务器模式 |
| 7 | [文档、嵌入与语义搜索](./07-documents-embeddings-semantic-search/README.md) | 加载文档、创建嵌入和构建语义搜索 | 文档加载、分块、向量嵌入、相似度搜索 |
| 8 | [构建 Agentic RAG 系统](./08-agentic-rag-systems/README.md) | 构建 agent 智能决定何时搜索文档的 RAG 系统 | Agentic RAG（agent 决定何时搜索）、检索工具、智能问答 |

每个章节包括：
- 📖 **概念解释**，配合现实世界的类比
- 💻 **代码示例**，你可以立即运行
- 🎯 **动手挑战**，测试你的理解
- 🔑 **关键要点**，强化学习

我们计划随着时间的推移扩展本课程，增加更多主题。敬请关注更新！

---

## 📋 前置条件

在开始本课程之前，你应该熟悉：

- **Python 基础** - 变量、函数、对象、async/await、pip 包安装
- **基本的生成式 AI 概念** - 基本理解 LLM、提示、token，这些在我们的 [GenAI 入门](https://github.com/microsoft/generative-ai-for-beginners) 课程中有所涵盖

### 所需工具

- [Python 3.10 或更高版本](https://python.org/)
- GitHub 账号
- 代码编辑器（推荐使用 [VS Code](https://code.visualstudio.com/)）（如果在本地运行课程）

## 👫 认识其他学习者，解答你的问题

如果你遇到问题或对构建 AI Agent 有任何疑问，请加入我们在 [Microsoft Foundry 社区 Discord](https://aka.ms/langchain-foundry/discord) 中的专用 LangChain Discord 频道。

## 🙏 想帮忙？

你有建议或发现了拼写或代码错误？[提交 issue](https://github.com/microsoft/langchain-for-beginners/issues) 或 [创建 pull request](https://github.com/microsoft/langchain-for-beginners/pull)。

## 📖 课程资源和其他示例

- **[术语表](./GLOSSARY.md)** - 课程中使用的所有术语的全面定义
- **[LangChain 文档](https://docs.langchain.com/oss/python/langchain/overview)** - 官方 LangChain 文档，用于深入学习
- **[LangChain 销售分析 Agent 示例](https://github.com/Azure-Samples/langchain-agent-python)** - 学习如何使用 LangChain、MCP 和 PostGreSQL 构建销售分析 agent
- **[邮件 Agent 示例](https://github.com/microsoft/local-email-agent/)** - 学习如何使用 LangChain 和 MCP 构建可在本地使用 phi-4 运行或部署到云端的邮箱 agent

---

## 额外资源

### LangChain
[![LangChain.js 入门](https://img.shields.io/badge/LangChain.js%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchainjs-for-beginners?WT.mc_id=m365-94501-dwahlin)
[![LangChain4j 入门](https://img.shields.io/badge/LangChain4j%20for%20Beginners-22C55E?style=for-the-badge&&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchain4j-for-beginners)

---

### Azure / Edge / MCP / Agents

[![AZD 入门](https://img.shields.io/badge/AZD%20for%20Beginners-0078D4?style=for-the-badge&labelColor=E5E7EB&color=0078D4)](https://github.com/microsoft/AZD-for-beginners?WT.mc_id=academic-105485-koreyst)
[![Edge AI 入门](https://img.shields.io/badge/Edge%20AI%20for%20Beginners-00B8E4?style=for-the-badge&labelColor=E5E7EB&color=00B8E4)](https://github.com/microsoft/edgeai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![MCP 入门](https://img.shields.io/badge/MCP%20for%20Beginners-009688?style=for-the-badge&labelColor=E5E7EB&color=009688)](https://github.com/microsoft/mcp-for-beginners?WT.mc_id=academic-105485-koreyst)
[![AI Agents 入门](https://img.shields.io/badge/AI%20Agents%20for%20Beginners-00C49A?style=for-the-badge&labelColor=E5E7EB&color=00C49A)](https://github.com/microsoft/ai-agents-for-beginners?WT.mc_id=academic-105485-koreyst)

---

### 生成式 AI 系列

[![生成式 AI 入门](https://img.shields.io/badge/Generative%20AI%20for%20Beginners-8B5CF6?style=for-the-badge&labelColor=E5E7EB&color=8B5CF6)](https://github.com/microsoft/generative-ai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![生成式 AI（.NET）](https://img.shields.io/badge/Generative%20AI%20(.NET)-9333EA?style=for-the-badge&labelColor=E5E7EB&color=9333EA)](https://github.com/microsoft/Generative-AI-for-beginners-dotnet?WT.mc_id=academic-105485-koreyst)
[![生成式 AI（Java）](https://img.shields.io/badge/Generative%20AI%20(Java)-C084FC?style=for-the-badge&labelColor=E5E7EB&color=C084FC)](https://github.com/microsoft/generative-ai-for-beginners-java?WT.mc_id=academic-105485-koreyst)
[![生成式 AI（JavaScript）](https://img.shields.io/badge/Generative%20AI%20(JavaScript)-E879F9?style=for-the-badge&labelColor=E5E7EB&color=E879F9)](https://github.com/microsoft/generative-ai-with-javascript?WT.mc_id=academic-105485-koreyst)

---

### 核心学习

[![ML 入门](https://img.shields.io/badge/ML%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=22C55E)](https://aka.ms/ml-beginners?WT.mc_id=academic-105485-koreyst)
[![数据科学入门](https://img.shields.io/badge/Data%20Science%20for%20Beginners-84CC16?style=for-the-badge&labelColor=E5E7EB&color=84CC16)](https://aka.ms/datascience-beginners?WT.mc_id=academic-105485-koreyst)
[![AI 入门](https://img.shields.io/badge/AI%20for%20Beginners-A3E635?style=for-the-badge&labelColor=E5E7EB&color=A3E635)](https://aka.ms/ai-beginners?WT.mc_id=academic-105485-koreyst)
[![网络安全入门](https://img.shields.io/badge/Cybersecurity%20for%20Beginners-F97316?style=for-the-badge&labelColor=E5E7EB&color=F97316)](https://github.com/microsoft/Security-101?WT.mc_id=academic-96948-sayoung)
[![Web 开发入门](https://img.shields.io/badge/Web%20Dev%20for%20Beginners-EC4899?style=for-the-badge&labelColor=E5E7EB&color=EC4899)](https://aka.ms/webdev-beginners?WT.mc_id=academic-105485-koreyst)
[![IoT 入门](https://img.shields.io/badge/IoT%20for%20Beginners-14B8A6?style=for-the-badge&labelColor=E5E7EB&color=14B8A6)](https://aka.ms/iot-beginners?WT.mc_id=academic-105485-koreyst)
[![XR 开发入门](https://img.shields.io/badge/XR%20Development%20for%20Beginners-38BDF8?style=for-the-badge&labelColor=E5E7EB&color=38BDF8)](https://github.com/microsoft/xr-development-for-beginners?WT.mc_id=academic-105485-koreyst)

---

### Copilot 系列

[![Copilot AI 结对编程](https://img.shields.io/badge/Copilot%20for%20AI%20Paired%20Programming-FACC15?style=for-the-badge&labelColor=E5E7EB&color=FACC15)](https://aka.ms/GitHubCopilotAI?WT.mc_id=academic-105485-koreyst)
[![Copilot for C#/.NET](https://img.shields.io/badge/Copilot%20for%20C%23/.NET-FBBF24?style=for-the-badge&labelColor=E5E7EB&color=FBBF24)](https://github.com/microsoft/mastering-github-copilot-for-dotnet-csharp-developers?WT.mc_id=academic-105485-koreyst)
[![Copilot 冒险](https://img.shields.io/badge/Copilot%20Adventure-FDE68A?style=for-the-badge&labelColor=E5E7EB&color=FDE68A)](https://github.com/microsoft/CopilotAdventures?WT.mc_id=academic-105485-koreyst)

---

## 获取帮助

如果你遇到问题或对构建 AI 应用有任何疑问，请加入：

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

如果你有产品反馈或在构建过程中遇到错误，请访问：

[![Microsoft Foundry 开发者论坛](https://img.shields.io/badge/GitHub-Azure_AI_Foundry_开发者论坛-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)

---

## 贡献

本项目欢迎贡献和建议。大多数贡献要求你同意贡献者许可协议（CLA），声明你有权并确实授予我们使用你的贡献的权利。详情请访问 <https://cla.opensource.microsoft.com>。

当你提交 pull request 时，CLA 机器人会自动确定你是否需要提供 CLA，并相应地装饰 PR（例如状态检查、评论）。只需按照机器人提供的说明进行操作。你只需要在我们使用 CLA 的所有仓库中执行一次此操作。

本项目已采用 [Microsoft 开源行为准则](https://opensource.microsoft.com/codeofconduct/)。更多信息请参见 [行为准则 FAQ](https://opensource.microsoft.com/codeofconduct/faq/) 或联系 [opencode@microsoft.com](mailto:opencode@microsoft.com) 提出任何其他问题或意见。

## 商标

本项目可能包含项目、产品或服务的商标或徽标。Microsoft 商标或徽标的授权使用受限于并且必须遵循 [Microsoft 商标与品牌指南](https://www.microsoft.com/legal/intellectualproperty/trademarks/usage/general)。在本项目的修改版本中使用 Microsoft 商标或徽标不得引起混淆或暗示 Microsoft 赞助。任何第三方商标或徽标的使用均受这些第三方的政策约束。
