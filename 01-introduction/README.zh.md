# LangChain 入门

欢迎来到使用 LangChain 构建 AI 驱动的应用程序的第一步！在本章中，你将学习什么是 LangChain，为什么它存在，探索其核心概念如模型、提示和工具，并使用 GitHub Models 进行你的首次 LLM 调用。在本章结束时，你将理解 LangChain 如何跨不同 AI 提供商提供一致的接口，使得仅通过环境变量就能轻松切换它们。

## 前置条件

- 已完成 [课程设置](../00-course-setup/README.md)

## 学习目标

学完本章后，你将能够：

- ✅ 理解什么是 LangChain 以及它为什么存在
- ✅ 认识常见的 AI 应用模式
- ✅ 设置开发环境
- ✅ 使用 GitHub Models 进行首次 LLM 调用

---

## 📖 引言：五金店类比

**想象你正在盖房子。** 你可以自己制造砖块，从零开始制作水泥，锻造自己的工具。或者，你可以使用一家提供优质材料和成熟工具的五金店。

**LangChain 就是 AI 开发的五金店。**

就像五金店提供：
- 🔨 **即用工具**（锤子、锯子、钻头）→ 这样你就不必从头构建工具
- 🔌 **通用适配器**（让任何插头适用于任何插座）→ 这样你可以在不同品牌之间切换
- 📋 **蓝图**（常见项目操作指南）→ 这样你遵循经过验证的设计
- 🧱 **可互换部件**（标准尺寸，相互配合）→ 这样你可以混搭

LangChain 提供：
- 🔨 **即用组件**（提示、记忆、工具）→ 这样你就不必从头构建一切
- 🔌 **聊天和 LLM 抽象**（一个接口适用于 OpenAI、Azure、Anthropic）→ 这样你可以轻松切换 LLM
- 📋 **模式**（agent、RAG、聊天机器人）→ 这样你遵循经过验证的 AI 应用设计模式
- 🧱 **可组合性**（组件无缝配合）→ 在项目中混搭数据库、向量存储等

**结果呢？** 你可以专注于构建应用，而不是重新发明轮子。

<img src="images/hardware-store-analogy.png" alt="五金店类比" width="800"/>

*LangChain 就像 AI 开发的五金店——提供预构建的组件和高质量的抽象*

---

## 🧠 什么是 LangChain？

LangChain 是一个使用大语言模型（LLM）**构建 AI 驱动的应用程序的框架**。

### 它解决的问题

没有 LangChain，你需要：
- 为每个 LLM 提供商（OpenAI、Anthropic、Azure 等）编写不同的代码
- 构建自己的提示管理系统
- 创建自定义工具和函数调用逻辑
- 从零开始实现记忆和对话处理
- 没有任何结构地构建 agent 系统

### LangChain 的解决方案

使用 LangChain，你将获得：

- **提供商抽象** - 只需最小的代码更改即可在 OpenAI、Azure、Anthropic 之间切换
- **提示模板** - 可重用、可测试的提示
- **工具** - 使用自定义函数和 API 扩展 AI
- **记忆** - 内置对话历史
- **Agent** - 可以使用工具的决策 AI

---

## 🏗️ 核心概念概览

LangChain 围绕 5 个核心概念构建，你将在本课程中学习：

- **模型**：处理输入并生成输出的 AI"大脑"。在本章学习。
- **提示**：如何使用可重用模板与 AI 模型沟通。参见 [提示、消息与结构化输出](../03-prompts-messages-outputs/README.md)。
- **工具**：使用外部函数和 API 扩展 AI 能力。在 [函数调用与工具](../04-function-calling-tools/README.md) 中构建。
- **Agent**：推理并自主决定使用哪些工具的 AI 系统。在 [Agent 入门](../05-agents/README.md) 中创建。
- **记忆**：跨交互记住上下文。在 [聊天模型与基本交互](../02-chat-models/README.md) 中实现。

---

### 这些概念如何协同工作

随着课程的进行，你将看到这些概念如何组合：

```mermaid
flowchart LR
    A[用户输入] --> B[记忆]
    B --> C[提示]
    C --> D[工具/Agent]
    D --> E[模型]
    E --> F[响应]
```

**现在不用担心理解所有内容！** 你将通过实践学习每个概念，逐步构建更复杂的应用。让我们从你的第一次 AI 调用开始。

---

## 💻 动手实践：你的首次 LLM 调用

让我们使用 LangChain 和 GitHub Models 进行你的第一次 AI 调用！

### 示例 1：Hello World

在此示例中，你将创建第一个 LangChain 程序，向 AI 模型发送简单消息并显示响应。

让我们逐步了解然后运行代码：

#### **步骤 1：导入所需内容**

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os

load_dotenv()
```

#### **步骤 2：创建 AI 模型**

```python
model = ChatOpenAI(
    model=os.getenv("AI_MODEL"),
    base_url=os.getenv("AI_ENDPOINT"),
    api_key=os.getenv("AI_API_KEY")
)
```

#### **步骤 3：向 LLM 提问**

```python
response = model.invoke("用一句话解释什么是 LangChain？")
print("🤖 AI 响应：", response.content)
``` 

**代码**：[`code/01_hello_world.py`](./code/01_hello_world.py)
**运行**：`python 01-introduction/code/01_hello_world.py`

**完整示例代码**：

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os

load_dotenv()

def main():
    print("🦜🔗 你好 LangChain！\n")

    # 创建聊天模型实例
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY")
    )

    # 进行第一次 AI 调用！
    response = model.invoke("用一句话解释什么是 LangChain？")

    print("🤖 AI 响应：", response.content)
    print("\n✅ 成功！你刚刚完成了第一次 LangChain 调用！")

if __name__ == "__main__":
    main()
```

### 预期输出

当你使用 `python 01-introduction/code/01_hello_world.py` 运行此示例时，你将看到：

```bash
🦜🔗 你好 LangChain！

🤖 AI 响应：LangChain 是一个用于构建由大语言模型（LLM）驱动的应用程序的框架。

✅ 成功！你刚刚完成了第一次 LangChain 调用！
```

### 工作原理

#### **这里发生了什么？**
1. 我们从 `langchain_openai` 包导入 `ChatOpenAI`
2. 我们通过实例化 `ChatOpenAI` 并传入所需参数来创建模型实例
3. 我们使用简单的字符串提示调用 `invoke()`，这是 LangChain 中从 LLM 获取响应的标准方式
4. 我们获得包含 LLM 回答的响应

<img src="images/first-llm-call-flow.png" alt="首次 LLM 调用流程" width="800"/>

*你的首次 LLM 调用流程——从创建模型实例到接收响应*

#### **理解 ChatOpenAI 配置**：

`ChatOpenAI` 构造函数接收三个关键参数：`model`（使用哪个 AI 模型）、`base_url`（API 端点）和 `api_key`（身份验证）。

我们从 `.env` 文件中定义的环境变量（`AI_MODEL`、`AI_ENDPOINT`、`AI_API_KEY`）中读取这些信息。这样可以将凭据排除在代码之外，让你通过更新 `.env` 来切换提供商。

**为什么使用环境变量？**
- `AI_MODEL` 指定使用哪个 AI 模型（如 `gpt-5` 或 `gpt-5-mini`）
- `AI_ENDPOINT` 告诉应用在哪里找到 AI 服务
- `AI_API_KEY` 提供身份验证凭据

将这些存储在 `.env` 中意味着你可以仅通过更改配置文件而不是代码来在提供商之间切换（GitHub Models、Azure、OpenAI 等）。

---

## 💬 理解消息

LLM 在结构化对话中效果最好。LangChain 提供消息类型，将系统指令（`SystemMessage`）与用户输入（`HumanMessage`）分离，让你精确控制 AI 的个性和行为。

### 示例 2：消息类型

让我们看看如何使用 SystemMessage 和 HumanMessage 来控制 AI 行为并设置响应的语调。

**代码**：[`code/02_message_types.py`](./code/02_message_types.py)
**运行**：`python 01-introduction/code/02_message_types.py`

**完整示例代码**：

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage
from dotenv import load_dotenv
import os

load_dotenv()

def main():
    print("🎭 理解消息类型\n")

    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY")
    )

    # 使用结构化消息实现更好的控制
    messages = [
        SystemMessage(content="你是一个有帮助的 AI 助手，用简单的方式解释事物。"),
        HumanMessage(content="向 10 岁的孩子解释量子计算。"),
    ]

    response = model.invoke(messages)

    print("🤖 AI 响应：\n")
    print(response.content)
    print("\n✅ 注意 SystemMessage 如何影响了响应的风格！")

if __name__ == "__main__":
    main()
```

### 预期输出

当你使用 `python 01-introduction/code/02_message_types.py` 运行此示例时，你将看到类似以下内容：

```bash
🎭 理解消息类型

🤖 AI 响应：

量子计算就像一个超级快的魔法盒子，可以同时尝试拼图的许多不同解法！普通计算机一次只能看一个答案，而量子计算机可以同时探索许多可能性，这帮助它们更快地解决非常难的问题。

✅ 注意 SystemMessage 如何影响了响应的风格！
```

### 工作原理

#### **消息类型**：
- **SystemMessage**：设置 AI 的行为和个性
- **HumanMessage**：用户输入
- **AIMessage**：AI 的响应（通常自动添加）

#### **发生了什么**：
1. SystemMessage 告诉 AI 以简单的方式解释事物（像对初学者一样）
2. HumanMessage 包含用户关于量子计算的问题
3. AI 制定一个匹配系统指令的响应（简单解释）
4. 因为我们在 SystemMessage 中设置了个性，响应适合年龄且清晰

<img src="images/message-types-flow.png" alt="消息类型流程" width="800"/>

*SystemMessage、HumanMessage 和 AIMessage 如何协同工作的对话流程*

#### **为什么使用消息而不是字符串？**
- 更好地控制 AI 行为
- 维护对话上下文
- 更强大和灵活

---

## 🔄 比较模型

GitHub Models 让你可以访问多个 AI 模型。让我们比较它们！

**你正在构建一个应用，需要选择使用哪个模型。** 你应该使用 `gpt-5`（能力更强但成本更高）还是 `gpt-5-mini`（更快且更便宜）？

可以将其想象成选择计算器：科学计算器可以处理复杂的方程，但需要更多时间和资源，而基础计算器对于简单数学快速高效。最好的决策方法是用你的实际提示测试两者并比较它们的响应。

### 示例 3：模型比较

让我们看看如何以编程方式并排比较不同的模型。

**代码**：[`code/03_model_comparison.py`](./code/03_model_comparison.py)
**运行**：`python 01-introduction/code/03_model_comparison.py`

**完整示例代码**：

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os
import time

load_dotenv()

def compare_models():
    print("🔬 比较 AI 模型\n")

    prompt = "用一句话解释编程中的递归。"
    models = ["gpt-5", "gpt-5-mini"]

    for model_name in models:
        print(f"\n📊 测试：{model_name}")
        print("─" * 50)

        model = ChatOpenAI(
            model=model_name,
            base_url=os.getenv("AI_ENDPOINT"),
            api_key=os.getenv("AI_API_KEY"),
        )

        start_time = time.time()
        response = model.invoke(prompt)
        duration = (time.time() - start_time) * 1000

        print(f"响应：{response.content}")
        print(f"⏱️  时间：{duration:.0f}ms")

    print("\n✅ 比较完成！")
    print("\n💡 关键观察：")
    print("   - gpt-5 能力更强、更详细")
    print("   - gpt-5-mini 更快且使用更少资源")
    print("   - 根据你的需求选择：速度 vs 能力")

if __name__ == "__main__":
    compare_models()
```

### 预期输出

当你使用 `python 01-introduction/code/03_model_comparison.py` 运行此示例时，你将看到：

```
🔬 比较 AI 模型


📊 测试：gpt-5
──────────────────────────────────────────────────
响应：递归是编程中一种技术，函数调用自身来解决同一问题的较小实例，直到达到基本情况。
⏱️  时间：2134ms

📊 测试：gpt-5-mini
──────────────────────────────────────────────────
响应：递归是函数调用自身通过将问题分解为更小、相似的子问题来解决问题。
⏱️  时间：1845ms

✅ 比较完成！

💡 关键观察：
   - gpt-5 能力更强、更详细
   - gpt-5-mini 更快且使用更少资源
   - 根据你的需求选择：速度 vs 能力
```

> **注意**：你的 LLM 响应可能与此示例略有不同，时间取决于你的网络连接和 API 负载。

### 工作原理

#### **发生了什么**：
1. 我们定义一个关于递归的单个提示
2. 我们循环遍历两个不同的模型：`gpt-5` 和 `gpt-5-mini`
3. 对于每个模型，我们使用该模型名称创建一个新的 `ChatOpenAI` 实例
4. 我们在每个模型上调用相同的提示
5. 我们显示每个模型的响应以进行比较

#### **你会注意到的**：
- 不同的模型有不同的响应风格
- `gpt-5` 倾向于更详细和复杂
- `gpt-5-mini` 更简洁但仍然准确
- 两个答案都正确，只是表达方式不同

---

## 🔄 切换到 Microsoft Foundry

**想使用 Microsoft Foundry 而不是 GitHub Models？** 你刚写的所有代码无需任何更改就能工作！

只需使用你的 Azure 端点和 API 密钥更新 `.env` 文件。有关详细设置说明，请参见 [Microsoft Foundry 设置](../00-course-setup/APPENDIX.md#azure-ai-foundry-设置)。

---

## 🗺️ 概念地图

本章向你介绍了 LangChain 的核心概念：

```mermaid
graph LR
    A[LangChain] --> B[模型]
    A --> C[提示]
    A --> D[工具]
    A --> E[Agent]
    A --> F[记忆]
    B --> G[提供商抽象]
    G --> H[GitHub Models]
    G --> I[Microsoft Foundry]
```

*这些概念协同工作以创建强大的 AI 应用。你将在课程中深入学习每个概念。*

---

## 🎮 自己尝试更多

**快速挑战**：在转到下一节之前，尝试修改示例 1：

1. 打开 `code/01_hello_world.py`
2. 将问题从"用一句话解释什么是 LangChain？"改为"用简单的术语解释 AI"
3. 再次运行：`python 01-introduction/code/01_hello_world.py`
4. 注意 AI 如何适应不同的问题

**额外挑战**：尝试询问你最喜欢的编程概念或爱好！

---

## 🌟 真实世界应用

#### **你将在哪里看到这些概念的实际应用：**

- **聊天机器人和虚拟助手**：使用模型、记忆和系统消息来维护有帮助的对话
- **内容生成工具**：使用提示和模板来创建一致、高质量的内容
- **代码助手**：使用工具和 agent 来搜索文档、运行测试和建议改进
- **客户支持系统**：使用消息类型来设置语调，使用记忆来跨对话维护上下文

既然你了解了这些概念如何应用于实际应用，让我们回顾一下所学内容。

---

## 🎓 关键要点

让我们回顾你学到的内容：

- **LangChain 是一个抽象层** - 它提供跨不同 LLM 提供商的一致接口
- **基于可组合组件构建** - 模型、提示、工具、agent 和记忆协同工作
- **GitHub Models 提供免费访问** - 非常适合学习和原型设计
- **Microsoft Foundry 是生产就绪的** - 通过更改 `.env` 文件中的环境变量随时切换
- **消息有类型** - SystemMessage、HumanMessage 和 AIMessage 服务于不同目的

---

## 🏆 作业

练习越多，进步越大！我们准备了更多挑战供你练习。完成 [assignment.md](./assignment.md) 中的挑战！

作业包括：
1. **系统提示实验** - 了解 SystemMessage 如何影响 AI 行为
2. **模型性能比较**（附加题）- 在同一任务上比较多个模型

---

## 📚 额外资源

- [LangChain Python 文档](https://python.langchain.com/)
- [GitHub Models 市场](https://github.com/marketplace/models)
- [聊天模型文档](https://python.langchain.com/docs/integrations/chat/)

---

## 🚀 下一步？

做得好！你已经学习了 LangChain 的**基础概念**——从它是什么以及为什么存在，到设置环境并理解驱动 AI 应用的关键抽象。

你在本章中奠定了基础。接下来，你将开始基本的 AI 对话，学习使用提示和结构化数据控制输出，添加工具能力，使 agent 自主运作，连接到外部服务，添加语义搜索，最后将所有内容结合到智能 RAG 系统中。

---

## 🗺️ 导航

[← 上一章：课程设置](../00-course-setup/README.md) | [返回主页](../README.md) | [下一章：聊天模型与基本交互 →](../02-chat-models/README.md)

---

## 💬 有问题或卡住了？

如果你遇到问题或对构建 AI 应用有任何疑问，请加入：

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

如果你有产品反馈或在构建过程中遇到错误，请访问：

[![Microsoft Foundry 开发者论坛](https://img.shields.io/badge/GitHub-Azure_AI_Foundry_开发者论坛-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)

如果你在课程资料中遇到问题，请在 GitHub 仓库中提交 issue：

[![课程 Issues](https://img.shields.io/badge/GitHub-LangChain_for_Beginners_Issues-blue?style=for-the-badge&logo=github&color=green&logoColor=fff)](https://github.com/microsoft/langchain-for-beginners/issues)
