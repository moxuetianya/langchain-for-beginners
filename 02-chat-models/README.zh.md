# 聊天模型与基本交互

在本章中，你将学习与 AI 模型进行自然对话的技巧。你将了解如何在多次交流中保持对话上下文，实时流式传输响应以提升用户体验，以及通过重试逻辑优雅地处理错误。你还将探索温度等关键参数来控制 AI 的创造力，并理解 token 使用以优化成本。

## 前置条件

- 已完成 [LangChain 入门](../01-introduction/README.md)

## 学习目标

学完本章后，你将能够：

- ✅ 与 AI 进行多轮对话
- ✅ 流式传输响应以提升用户体验
- ✅ 优雅地处理错误
- ✅ 通过参数控制模型行为
- ✅ 理解 token 使用

---

## 📖 知识渊博的朋友类比

**想象你正在和一个知识渊博的朋友喝咖啡。**

当你和他们交谈时：

- 💬 **你们来回对话**（不仅仅是一个问题）
- 🧠 **他们记得你之前说过的话**（对话上下文）
- 🗣️ **他们边想边说**（流式响应）
- 😊 **他们根据你的偏好调整语气**（模型参数）
- ⚠️ **有时他们需要你澄清**（错误处理）

**聊天模型的工作方式完全一样！**

与简单的一次性提问不同，聊天模型擅长：

- 多轮对话
- 维护上下文
- 实时流式响应
- 调整自身行为

本章教你如何与 AI 进行自然、交互式的对话。

<img src="images/knowledgeable-friend-analogy.png" alt="知识渊博的朋友类比" width="800"/>

*聊天模型就像一个知识渊博的朋友——进行有上下文和适应性的来回对话*

---

## 💬 多轮对话

之前，我们发送单条消息。但真正的对话有多次交流。

### 对话历史的工作原理

聊天模型实际上并不"记住"之前的消息。相反，你需要在每条新消息中发送整个对话历史。

**可以这样理解**：每次你发送消息时，你都在向 AI 展示到目前为止的整个对话线程。

<img src="images/conversation-history-flow.png" alt="对话历史流程" width="800"/>

*消息列表在多次交流中如何构建——每次 invoke() 都会发送完整历史*

---

### LangChain 中的消息类型

LangChain 提供了三种核心消息类型来构建对话：

| 类型 | 用途 | 示例 |
|------|---------|---------|
| **SystemMessage** | 设置 AI 行为和个性 | `SystemMessage(content="你是一个有帮助的编程导师")` |
| **HumanMessage** | 用户输入和问题 | `HumanMessage(content="什么是 Python？")` |
| **AIMessage** | 带元数据的 AI 响应 | 由 `model.invoke()` 返回，包含 `content`、`usage_metadata`、`id` |

> **💡 展望**：在 [提示、消息与结构化输出](../03-prompts-messages-outputs/README.md) 中，你将学习何时使用消息 vs 模板，以及构建 agent 的其他模式。

---

### 创建消息

在本课程中，我们使用**消息类**来创建消息。这种方式明确且对初学者友好：

```python
from langchain_core.messages import SystemMessage, HumanMessage, AIMessage

messages = [
    SystemMessage(content="你是一个乐于助人的助手"),
    HumanMessage(content="你好！")
]
```

**为什么使用消息类？**

- ✅ **清晰明确** - 容易理解每条消息代表什么
- ✅ **类型提示** - Python 类型检查器帮助捕捉错误
- ✅ **更好的自动补全** - 编辑器帮助你更快编写代码
- ✅ **一致的模式** - 整个课程使用相同的方法

> **💡 其他方式也存在：** LangChain 也支持字典格式（`{"role": "system", "content": "..."}`）和简单场景的字符串快捷方式。你将在 [提示、消息与结构化输出](../03-prompts-messages-outputs/README.md) 中学习这些替代语法以及何时使用它们。

---

**为什么需要消息历史？**

**想象你正在构建一个编程导师聊天机器人。** 当学生问"什么是 Python？"，然后追问"你能给我看一个例子吗？"，LLM 需要记住他们在谈论 Python。没有对话历史，它不会知道"它"或"一个例子"指的是什么。

**这就是维护消息历史的作用。** 通过将所有之前的消息（系统、人类和 AI）存储在一个列表中，并在每次请求时发送完整历史，AI 可以引用对话中较早的部分并提供上下文相关的响应。

### 示例 1：多轮对话

让我们看看如何使用包含 `SystemMessage`、`HumanMessage` 和 `AIMessage` 的 `messages` 列表来维护对话上下文。

**你将用到的关键代码：**

```python
# 构建对话列表
messages = [
    SystemMessage(content="你是一个有帮助的编程导师..."),
    HumanMessage(content="什么是 Python？"),
]

# 获取 AI 响应并将其添加到历史中
response1 = model.invoke(messages)
messages.append(AIMessage(content=response1.content))

# 继续对话 - AI 记住上下文
messages.append(HumanMessage(content="你能给我看一个简单的例子吗？"))
response2 = model.invoke(messages)
```

**代码**：[`code/01_multi_turn.py`](./code/01_multi_turn.py)  
**运行**：`python 02-chat-models/code/01_multi_turn.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, AIMessage, SystemMessage
from dotenv import load_dotenv
import os

load_dotenv()

def main():
    print("💬 多轮对话示例\n")

    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    # 以系统消息和第一个问题开始
    messages = [
        SystemMessage(content="你是一个提供清晰简洁解释的编程导师。"),
        HumanMessage(content="什么是 Python？"),
    ]

    print("👤 用户：什么是 Python？")

    # 第一次交流
    response1 = model.invoke(messages)
    print("\n🤖 AI：", response1.content)
    messages.append(AIMessage(content=response1.content))

    # 第二次交流 - AI 记住了上下文
    print("\n👤 用户：你能给我看一个简单的例子吗？")
    messages.append(HumanMessage(content="你能给我看一个简单的例子吗？"))

    response2 = model.invoke(messages)
    messages.append(AIMessage(content=response2.content))
    print("\n🤖 AI：", response2.content)

    # 第三次交流 - AI 仍然记得一切
    print("\n👤 用户：与其他语言相比有什么优势？")
    messages.append(HumanMessage(content="与其他语言相比有什么优势？"))

    # 第三个 AI 响应是对话中的最后一条，因此不添加到对话历史中
    response3 = model.invoke(messages)
    print("\n🤖 AI：", response3.content)

    print("\n\n✅ 注意 AI 如何在整个对话中维护上下文！")
    print(f"📊 历史中的消息总数：{len(messages)} 条消息，包括 1 条系统消息、3 条人类消息和 2 条 AI 响应")

if __name__ == "__main__":
    main()
```

> **🤖 尝试使用 [GitHub Copilot](https://github.com/features/copilot) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
>
> - "为什么每次响应后都需要将 AIMessage 追加到 messages 列表中？"
> - "如何实现一个循环，通过用户输入来保持对话进行？"

### 预期输出

当你使用 `python 02-chat-models/code/01_multi_turn.py` 运行此示例时，你将看到三轮对话：

```bash
💬 多轮对话示例

👤 用户：什么是 Python？

🤖 AI：[Python 的详细解释]

👤 用户：你能给我看一个简单的例子吗？

🤖 AI：[带解释的 Python 代码示例]

👤 用户：与其他语言相比有什么优势？

🤖 AI：[Python 优势的解释]

✅ 注意 AI 如何在整个对话中维护上下文！
📊 历史中的消息总数：6 条消息，包括 1 条系统消息、3 条人类消息和 2 条 AI 响应
```

注意每个响应如何引用之前的上下文——AI "记住"了，因为我们在每次调用时都发送了完整的消息历史！

### 工作原理

**关键点**：

1. **消息列表保存整个对话** - 我们创建一个 Python 列表来存储所有消息（系统、人类和 AI）
2. **每个响应都添加到历史中** - 获取响应后，我们将其追加到消息列表中
3. **AI 可以引用之前的消息** - 当我们问"你能给我看一个简单的例子吗？"时，AI 从第一次交流中知道我们在谈论 Python
4. **每次发送完整历史** - 每次 `invoke()` 调用时，我们发送完整的对话历史

**为什么这很重要**：AI 实际上并不"记住"任何东西。它只知道你发送的消息列表中的内容。这就是为什么维护对话历史对于多轮对话至关重要。

---

## ⚡ 流式响应

当你提出复杂问题时，等待整个响应可能会感觉很慢。流式传输会在响应生成时逐字发送。

**就像看着朋友边想边说**，而不是等待他们完成整个思路。

**你正在构建一个用户提出复杂问题的聊天机器人。** 使用常规响应时，用户盯着空白屏幕 5-10 秒，想知道是否有任何事情发生。使用流式传输时，他们立即看到文字出现——就像 ChatGPT 一样——即使总时间相同，感觉也更加响应迅速。

<img src="images/streaming-comparison.png" alt="流式 vs 非流式" width="800"/>

*非流式在等待后一次性显示完整响应，而流式则逐步显示文字以获得更好的用户体验*

### 示例 2：流式传输

让我们看看如何使用 `.stream()` 代替 `.invoke()` 来在响应生成时实时显示。

**你将用到的关键代码：**

在流式传输响应时，我们在 python 中使用以下格式：

```python
# 流式传输响应，而不是等待一次性全部返回
for chunk in model.stream("用三段话解释互联网是如何工作的。"):
    print(chunk.content, end="", flush=True)  # 立即显示，不换行
```

**代码**：[`code/02_streaming.py`](./code/02_streaming.py)  
**运行**：`python 02-chat-models/code/02_streaming.py`

**示例代码片段：**

> [!NOTE]
> 实际文件 [`02_streaming.py`](./code/02_streaming.py) 包含额外的时间测量以及流式和非流式方法的比较，以展示性能优势。下面的代码仅展示核心的流式概念以保持清晰。

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os

load_dotenv()

# 该函数在 02_streaming.py 中名为 streaming_example
def main():

    print("🤖 AI（流式）：")

    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY")
    )

    # 逐块流式传输响应
    for chunk in model.stream("用两段话解释互联网是如何工作的。"):
        # 逐块写入，不换行
        print(chunk.content, end="", flush=True)

    print("\n\n✅ 流式传输完成！")

if __name__ == "__main__":
    main()
```

### 预期输出

如果你只运行 `python 02-chat-models/code/02_streaming.py` 中的 `streaming_example` 函数，你将看到响应逐字出现，大致如下：

```bash
🤖 AI（流式）：
互联网是一个全球性的网络之网络：无数计算机、手机、服务器和其他设备通过物理链路（光纤和铜缆、手机信号塔和卫星）以及互联网服务提供商（ISP）运行的本地网络连接在一起。设备之间发送的数据被分解成称为数据包的小型标记单元，每个数据包携带源地址和目标地址（IP 地址）。沿途的路由器和交换机读取这些地址，并通过最快的可用路径将数据包转发到目的地，在较小的网络和大型骨干线路之间跳跃，直到数据包到达并被重新组装。

在这个物理和路由层之上是标准的通信规则，即协议，它们使数据包变得有意义：TCP/IP 管理可靠传递和寻址，DNS 将人类可读的域名转换为 IP 地址，而 HTTP/HTTPS 等应用协议定义了网页如何被请求和传递。当你输入一个网址时，你的设备向 DNS 服务器查询该网站的 IP，打开到该服务器的 TCP 连接，并使用 HTTP/HTTPS 请求内容，服务器以数据包的形式发回；缓存、内容分发网络和加密（TLS）等系统帮助使这个过程更快更安全。

✅ 流式传输完成！
```

你会注意到文字是逐步出现的，逐字逐字，而不是一次性全部出现！

### 工作原理

**发生了什么**：

1. 我们调用 `model.stream()` 而不是 `model.invoke()`
2. 这会返回一个生成器，在生成时产生块
3. 我们用 for 循环遍历每个块
4. 每个块包含响应的一部分（通常是几个词）
5. 我们使用 `flush=True` 立即显示文本，创建流式效果

**流式传输的好处**：

- 更好的用户体验（即时反馈）
- 感觉更响应——用户立即看到进展
- 用户可以在 AI 生成其余部分时开始阅读
- 即使总时间相同，也改善了感知性能

**何时使用**：

- ✅ 长响应（文章、解释、代码）
- ✅ 面向用户的聊天机器人和交互式应用
- ✅ 当你想要向用户显示进度时
- ❌ 当你首先需要完整响应时（解析、验证、后处理）

> **🤖 尝试使用 [GitHub Copilot](https://github.com/features/copilot) Chat：** 想进一步探索这段代码？在编辑器中打开 [`02_streaming.py`](./code/02_streaming.py) 并询问 Copilot：
>
> - "for 循环如何与 stream 生成器一起工作？"
> - "我可以在流式传输时将所有的块收集到一个字符串中吗？"

> **💡 额外提示**：要跟踪流式传输时的 token 使用，一些提供商支持在最后一个块中包含使用元数据。这取决于提供商——请查看提供商文档了解可用性。

---

## 🎛️ 模型参数

你可以通过调整参数来控制 LLM 的响应方式。这些参数可能因提供商/模型而异，因此始终要查看文档。

### 两个关键参数

#### i. 温度（0.0 - 2.0）

温度控制随机性和创造力：

- **0.0 = 确定性**：相同的问题 → 相同的答案
  - 用于：代码生成、事实性回答
- **1.0 = 平衡**（默认）：一致性和多样性的混合
  - 用于：一般对话
- **2.0 = 创造性**：某些模型支持高达 2.0 以获得更随机和更有创意的响应，但通常更不可预测
  - 用于：创意写作、头脑风暴

> **⚠️ 提供商和模型差异**：
>
> - **GitHub Models（OpenAI）**：大多数模型支持 0.0 到 2.0
> - **Microsoft Foundry**：通常根据模型将温度限制在 0.0-1.0
> - **某些模型**：可能只支持默认温度值（1），拒绝其他值
>
> 温度演示代码包含错误处理，可以优雅地跳过不支持的值，因此你可以使用任何模型运行而不会崩溃。

#### ii. 最大 Token 数

**什么是 token？** Token 是 AI 模型处理的基本文本单元。可以将其视为单词的片段——大约 1 token ≈ 4 个字符或 ¾ 个单词。例如，"Hello world!" 大约是 3 个 token。

限制响应长度：

- 控制响应的长度上限
- 设置 `max_tokens=100` 将响应限制为大约 75 个词
- 通过限制输出长度防止成本失控

<img src="images/tokenization-puzzle.png" alt="Token 化可视化" width="800"/>

*文本如何分解为 token 的可视化表示——拼图的每块代表一个 token*

**你需要生成创意故事的开头，但不确定应该使用什么 `temperature` 值。** 应该使用 0（确定性）、1（平衡）还是 2（创造性）？理解的最佳方式是用不同温度测试相同的提示，看响应如何变化。请记住，某些模型可能不支持所有温度值。

### 示例 3：模型参数

让我们看看如何通过调整 `ChatOpenAI` 中的 `temperature` 参数来控制创造力，以及通过调整 `max_tokens` 参数来控制响应长度。

**你将用到的关键代码：**

对于温度：

```python
temperatures = [0, 1, 2]

for temp in temperatures:
    # 创建具有特定温度的模型
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        temperature=temp,  # 控制随机性/创造力
        # ... 其他配置
    )

    # 用同一个提示尝试两次以查看变化
    response = model.invoke(prompt)
```

对于最大 token：

```python
for max_tokens in token_limits:

    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        max_tokens=max_tokens,
        # ... 其他配置
    )

    # 获取字符数
    response = model.invoke(prompt)
```

**代码**：[`code/03_parameters.py`](./code/03_parameters.py)  
**运行**：`python 02-chat-models/code/03_parameters.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os

load_dotenv()

def temperature_comparison():
    prompt = "写一个关于时间旅行的科幻故事的开场白。"
    temperatures = [0, 1, 2]

    for temp in temperatures:
        print(f"\n🌡️ 温度：{temp}")
        print("-" * 80)

        model = ChatOpenAI(
            model=os.getenv("AI_MODEL"),
            base_url=os.getenv("AI_ENDPOINT"),
            api_key=os.getenv("AI_API_KEY"),
            temperature=temp,
        )

        try:
            for i in range(1, 3):
                response = model.invoke(prompt)
                print(f"  尝试 {i}：{response.content}")
        except Exception as e:
            # 某些模型可能不支持特定的温度值
            print(f"  ⚠️  此模型不支持 temperature={temp}。跳过...")
            print(f"  💡 错误：{e}")

    print("\n💡 通用温度指南：")
    print("   - 较低值（0-0.3）：更确定、更一致的响应")
    print("   - 中等值（0.7-1.0）：创造力和一致性的平衡")
    print("   - 较高值（1.5-2.0）：更有创意和多样化的响应")

if __name__ == "__main__":
    temperature_comparison()
```

> **🤖 尝试使用 [GitHub Copilot](https://github.com/features/copilot) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
>
> - "对于客户服务聊天机器人，我应该使用什么温度值？"
> - "如何添加 max_tokens 参数来限制响应长度？"

### 预期输出

当你使用 `python 02-chat-models/code/03_parameters.py` 运行此示例时，输出取决于你的模型：

**使用支持所有温度值的模型：**

```bash
🌡️ 温度：0
────────────────────────────────────────────────────────────
  尝试 1："在 2157 年，人类终于摆脱了地球的束缚。"
  尝试 2："在 2157 年，人类终于摆脱了地球的束缚。"

🌡️ 温度：1
────────────────────────────────────────────────────────────
  尝试 1："星星透过观测甲板的强化玻璃低语着秘密，但里夫斯船长多年前就停止了倾听。"
  尝试 2："时间像折纸一样在陈博士的实验室里折叠..."

🌡️ 温度：2
────────────────────────────────────────────────────────────
  尝试 1："Zyx-9 恰好在一个错误的时刻闪烁出现——就在时间裂缝和关博士的早晨咖啡之间。"
  尝试 2："计时器以尚未发明的颜色尖叫..."

💡 通用温度指南：
   - 较低值（0-0.3）：更确定、更一致的响应
   - 中等值（0.7-1.0）：创造力和一致性的平衡
   - 较高值（1.5-2.0）：更有创意和多样化的响应
```

**使用仅支持默认温度的模型（如 gpt-4-mini）：**

```bash
🌡️ 温度：0
────────────────────────────────────────────────────────────
  ⚠️  此模型不支持 temperature=0。跳过...
  💡 错误：400 不支持的值：此模型不支持 'temperature' 为 0。

🌡️ 温度：1
────────────────────────────────────────────────────────────
  尝试 1：在日历自行拆解的那天早晨，我伸手穿越昨日，带回了一张明天的照片。
  尝试 2：我第一次穿越回去时，发现未来的自己正等着我，眼神疲惫，手里拿着一份关于如何不成为他的指令清单。

🌡️ 温度：2
────────────────────────────────────────────────────────────
  ⚠️  此模型不支持 temperature=2。跳过...
  💡 错误：400 不支持的值：此模型不支持 'temperature' 为 2。
```

> **⚠️ 模型特定行为**：错误处理允许脚本无论你的模型支持哪些温度值都能成功运行。这展示了真实世界的 AI 应用如何需要优雅地处理参数约束。

### 工作原理

**温度参数**：

1. 我们用三个不同的温度设置（0、1、2）测试相同的提示
2. 代码将每次模型调用包装在 try-except 中以处理不支持的温度值
3. 如果模型不支持特定温度，它会显示警告并继续到下一个值
4. 温度 0 产生最可预测的响应（当支持时）
5. 温度 1（默认）平衡一致性和创造力
6. 温度 2 产生更不寻常和有创意的变化

**最大 Token 参数**：

1. 脚本还演示了 `max_tokens` 参数，它限制响应长度
2. 较低的限制（50）通常会导致不完整、被截断的响应
3. 较高的限制（500）允许完整、详细的响应

---

## 🔌 提供商无关的初始化

LangChain 提供 `init_chat_model()` 用于提供商无关的初始化。可以将其想象成通用电源适配器——为每个设备（Microsoft Foundry、OpenAI、Anthropic、Google）使用不同的充电器不同，你有一个适用于所有设备的适配器。

### 为什么使用 init_chat_model()？

- 🔄 **轻松切换提供商**：通过更新单个字符串来更改提供商
- 🏗️ **框架构建**：创建支持多种提供商的库
- 🎯 **统一接口**：相同的代码模式适用于所有提供商
- ✅ **Microsoft Foundry 支持**：通过 `langchain-azure-ai` 与 Microsoft Foundry 和 GitHub Models 配合使用

### 设置 LangChain Azure AI

对于 Azure AI Foundry 和 GitHub Models，使用 `langchain-azure-ai` 包。该包已通过 requirements.txt 文件安装在你的开发环境中，但以下是单独安装它的命令：

```bash
pip install langchain-azure-ai
```

**端点格式**：

使用 LangChain Azure AI 时需要 `\models` 端点。

| 提供商 | 端点格式 | 示例 |
|----------|-----------------|---------|
| GitHub Models | 直接使用 | `https://models.inference.ai.azure.com` |
| Microsoft Foundry | 使用 `/models` 端点 | `https://your-resource.openai.azure.com/models` |

> **⚠️ 注意**：LangChain Azure AI 期望 `/models` 端点格式，而不是 `/openai/v1`。示例代码会根据需要自动将 `/openai/v1` 端点转换为 `/models` 格式。

### 示例 4：提供商无关的初始化

此示例展示了如何使用 `init_chat_model()` 与 Azure AI 实现简洁、提供商无关的方法。

**你将用到的关键代码：**

```python
from langchain.chat_models import init_chat_model

# 设置 Azure AI 的环境变量
os.environ["AZURE_AI_ENDPOINT"] = os.getenv("AI_ENDPOINT")
os.environ["AZURE_AI_CREDENTIAL"] = os.getenv("AI_API_KEY")

# 使用 azure_ai 提供商前缀初始化
model = init_chat_model("azure_ai:gpt-5-mini")

response = model.invoke("什么是 LangChain？")
```

**代码**：[`code/04_init_chat_model.py`](./code/04_init_chat_model.py)  
**运行**：`python 02-chat-models/code/04_init_chat_model.py`

**示例代码：**

```python
from langchain.chat_models import init_chat_model
from langchain_core.messages import HumanMessage
from dotenv import load_dotenv
import os

load_dotenv()

def main():
    print("🔌 使用 Azure AI 的提供商无关初始化\n")

    # 设置 LangChain Azure AI 所需的环境变量
    os.environ["AZURE_AI_ENDPOINT"] = os.getenv("AI_ENDPOINT", "")
    os.environ["AZURE_AI_CREDENTIAL"] = os.getenv("AI_API_KEY", "")

    model_name = os.getenv("AI_MODEL", "gpt-5-mini")

    # 使用 azure_ai 提供商前缀初始化模型
    model = init_chat_model(f"azure_ai:{model_name}")

    response = model.invoke([
        HumanMessage(content="用一句话概括什么是 LangChain？")
    ])

    print("✅ 响应：", response.content)

if __name__ == "__main__":
    main()
```

> **🤖 尝试使用 [GitHub Copilot](https://github.com/features/copilot) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
>
> - "如何使用 init_chat_model 从 Azure AI 切换到 Anthropic？"
> - "langchain-azure-ai 需要哪些环境变量？"

### 预期输出

当你使用 `python 02-chat-models/code/04_init_chat_model.py` 运行此示例时，你将看到：

```bash
🔌 使用 LangChain Azure AI 的提供商无关初始化

============================================================

=== init_chat_model() 与 Azure AI ===

📝 注意：已将端点从 /openai/v1 格式转换为 /models 格式
🔗 使用端点：https://your-resource.openai.azure.com/models
🤖 使用模型：gpt-5-mini

✅ 响应：LangChain 是一个用于开发由语言模型驱动的应用程序的框架，提供构建链、agent 和检索系统的工具和抽象。

=== 提供商切换概念 ===

init_chat_model() 让提供商之间的切换变得简单：

  # Azure AI（本课程推荐）
  model = init_chat_model("azure_ai:gpt-5-mini")

  # 标准 OpenAI
  model = init_chat_model("openai:gpt-5-mini")

  # Anthropic
  model = init_chat_model("anthropic:claude-3-5-sonnet-20241022")

  # Google
  model = init_chat_model("google-genai:gemini-pro")

💡 相同的接口，不同的提供商——只需更改模型字符串！
```

> **📝 注意**：如果你使用带有 `/openai/v1` 端点的 Azure AI Foundry，脚本会自动将其转换为 `langchain-azure-ai` 所需的 `/models` 格式。

### 工作原理

**发生了什么**：

1. **端点转换**：如果你的端点以 `/openai/v1` 结尾，它会自动转换为 `/models`
2. **环境设置**：从你的 `.env` 文件设置 `AZURE_AI_ENDPOINT` 和 `AZURE_AI_CREDENTIAL`
3. **提供商前缀**：使用 `azure_ai:<model_name>` 格式指定 Azure AI 提供商
4. **统一接口**：相同的 `invoke()` 方法适用于所有提供商
5. **轻松切换**：通过更新模型字符串更改提供商

**提供商字符串格式**：

| 提供商 | 格式 | 示例 |
|----------|--------|--------|
| Azure AI | `azure_ai:<model>` | `azure_ai:gpt-5-mini` |
| OpenAI | `openai:<model>` | `openai:gpt-4` |
| Anthropic | `anthropic:<model>` | `anthropic:claude-3-5-sonnet` |
| Google | `google-genai:<model>` | `google-genai:gemini-pro` |

Microsoft Foundry 和 GitHub models 都提供对 OpenAI、Anthropic、DeepSeek、Qwen、Mistral 等模型的内置访问！只需更改你正在使用的模型名称 `azure_ai:claude-4-5-sonnet`

---

## 🛡️ 内置重试的错误处理

API 调用可能因速率限制、网络问题或临时服务问题而失败。LangChain 提供内置的带有指数退避的重试逻辑。

### 你会遇到的常见错误

- **429 Too Many Requests**：超出速率限制（免费层最常见）
- **401 Unauthorized**：无效的 API 密钥
- **500 Server Error**：临时提供商问题
- **网络超时**：连接问题

### 示例 5：使用内置重试逻辑

与其实现手动重试逻辑，不如使用 LangChain 的 `with_retry()` 方法，它会自动处理指数退避：

**你将用到的关键代码：**

```python
model = ChatOpenAI(
    model=os.getenv("AI_MODEL"),
    # ... 其他配置
)

# 添加自动重试逻辑和指数退避
model_with_retry = model.with_retry(stop_after_attempt=3)  # 最多重试 3 次

# 像普通模型一样使用 - 重试自动发生
response = model_with_retry.invoke("什么是 LangChain？")
```

**代码**：[`code/05_error_handling.py`](./code/05_error_handling.py)  
**运行**：`python 02-chat-models/code/05_error_handling.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os

load_dotenv()

def main():
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    # 使用内置重试逻辑 - 自动处理 429 错误
    model_with_retry = model.with_retry(stop_after_attempt=3)  # 最大重试次数

    try:
        print("正在进行 API 调用并使用自动重试...\n")
        response = model_with_retry.invoke("什么是 LangChain？")
        print("✅ 成功！")
        print(response.content)
    except Exception as error:
        print(f"❌ 错误：{error}")

        # 处理特定错误类型
        error_msg = str(error)
        if "429" in error_msg:
            print("\n💡 命中速率限制。请稍后再试。")
        elif "401" in error_msg:
            print("\n💡 检查 .env 文件中的 API 密钥")

if __name__ == "__main__":
    main()
```

> **🤖 尝试使用 [GitHub Copilot](https://github.com/features/copilot) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
>
> - "with_retry() 如何实现指数退避？"
> - "我可以使用 with_retry() 自定义重试延迟和最大尝试次数吗？"

### 工作原理

**内置重试的好处**：

- ✅ **自动指数退避**：每次重试之间等待更长的时间（1秒、2秒、4秒...）
- ✅ **适用于所有 LangChain 组件**：与 agent、RAG 和链兼容
- ✅ **优雅处理 429 错误**：自动重试速率限制错误
- ✅ **更少的代码**：不需要手动重试循环

**发生了什么**：

1. `with_retry()` 用重试逻辑包装模型
2. 如果请求失败（429、500、超时），它会自动重试
3. 指数退避增加重试之间的等待时间
4. 达到最大尝试次数后，它会抛出错误供你处理

**为什么使用内置重试？**

- 更简单的代码——不需要手动循环
- 生产级测试——处理边缘情况
- 在后续章节中与 agent 和 RAG 无缝配合
- 在 LangChain 生态系统中标准化

> **⚠️ 已知限制**：`with_retry()` 目前在流式传输（`.stream()`）中存在已知问题。重试逻辑在 `.invoke()` 中正常工作，但在 `.stream()` 中可能无法执行。对于需要重试逻辑的关键操作，请使用 `.invoke()` 而不是 `.stream()`。

---

## 📊 Token 追踪与成本

Token 驱动 AI 模型，它们直接影响成本和性能。让我们追踪它们！

### 示例 6：追踪 Token 使用

此示例向你展示如何追踪 token 使用以进行成本估算和监控，帮助你优化 AI 应用开支。

**你将用到的关键代码：**

```python
# 发出请求
response = model.invoke("用两句话解释什么是 Python。")

# 从响应元数据中提取 token 使用情况
usage = response.usage_metadata

print(f"  提示 token：     {usage.get('input_tokens')}")   # 你的输入
print(f"  补全 token：     {usage.get('output_tokens')}")  # AI 的响应
print(f"  总 token：       {usage.get('total_tokens')}")   # 总成本基础
```

**代码**：[`code/06_token_tracking.py`](./code/06_token_tracking.py)  
**运行**：`python 02-chat-models/code/06_token_tracking.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os

load_dotenv()

def track_token_usage():
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY")
    )

    print("📊 Token 使用追踪示例\n")

    # 发出请求
    response = model.invoke("用两句话解释什么是 Python。")

    # 从元数据中提取 token 使用情况
    usage = response.usage_metadata

    if usage:
        print("Token 分解：")
        print(f"  提示 token：     {usage.get('input_tokens', 'N/A')}")
        print(f"  补全 token：     {usage.get('output_tokens', 'N/A')}")
        print(f"  总 token：       {usage.get('total_tokens', 'N/A')}")
    else:
        print("⚠️  响应元数据中没有 token 使用信息。")

    print("\n📝 响应：")
    print(response.content)

if __name__ == "__main__":
    track_token_usage()
```

> **🤖 尝试使用 [GitHub Copilot](https://github.com/features/copilot) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
>
> - "如何在对话中跨多个 API 调用追踪 token 使用？"
> - "如何根据 token 使用计算成本？"

### 预期输出

当你使用 `python 02-chat-models/code/06_token_tracking.py` 运行此示例时，你将看到：

```
📊 Token 使用追踪示例

Token 分解：
  提示 token：      16
  补全 token：      216
  总 token：        232

📝 响应：
Python 是一种高级解释型编程语言，以其清晰的语法和可读性著称，是初学者和有经验的开发者的理想选择。它支持多种编程范式，并拥有丰富的库生态系统，适用于 Web 开发、数据科学、机器学习和自动化。
```

### 工作原理

**发生了什么**：

1. **发出 API 调用**：向模型发送提示
2. **提取元数据**：获取 `response.usage_metadata`
3. **计算成本**：将 token 乘以提供商费率
4. **追踪支出**：监控每次请求的成本

**关键洞察**：

- **提示 token**：你的输入（问题 + 对话历史）
- **补全 token**：AI 的输出（响应）
- **总 token**：两者之和（你付费的部分）

**为什么追踪 token？**

- 💰 **成本监控**：了解你的 API 支出
- ⚡ **性能**：更多 token = 更慢的响应
- 📊 **优化**：识别昂贵的查询
- 🎯 **预算**：预测生产环境的成本

### 成本优化策略

两种降低成本的策略：

**1. 使用 max_tokens 限制响应长度：**

```python
model = ChatOpenAI(
    model=os.getenv("AI_MODEL"),
    base_url=os.getenv("AI_ENDPOINT"),
    api_key=os.getenv("AI_API_KEY"),
    max_tokens=1000  # 限制响应长度
)
```

**2. 修剪对话历史：**

```python
# 仅保留最近的消息以减少输入 token
recent_messages = messages[-10:]
response = model.invoke(recent_messages)
```

**为什么这很重要**：模型有上下文窗口限制（4K-200K+ token），更多 token = 更高的成本和更慢的响应。

---

## 🗺️ 概念地图

本章涵盖了创建交互式 AI 对话的基本构建块：

```mermaid
graph LR
    A[聊天模型] --> B[多轮对话]
    A --> C[流式传输]
    A --> D[参数]
    A --> E[提供商无关]
    A --> F[错误处理]
    A --> G[Token 追踪]
```

*掌握这些概念以构建健壮的 AI 应用。*

---

## 🎓 关键要点

- **多轮对话**：每次调用时发送完整的消息历史
- **流式传输**：在响应生成时实时显示以获得更好的用户体验
- **温度**：控制随机性（0 = 一致，2 = 有创意）
- **提供商无关**：使用 `init_chat_model()` 配合 `langchain-azure-ai` 轻松切换提供商
- **错误处理**：始终使用 try-except 并实现重试
- **Token 追踪**：监控使用情况并估算成本以进行预算
- **成本优化**：选择合适的模型，限制响应，缓存结果
- **Token**：影响成本和限制（1 token ≈ 4 个字符）
- **上下文窗口**：模型只能处理有限的对话历史

---

## 🏆 作业

准备好练习了吗？完成 [assignment.md](./assignment.md) 中的挑战！

作业包括：

1. **多轮聊天机器人** - 构建一个带历史记录的对话机器人
2. **温度实验**（附加题） - 比较不同设置下的创造力

---

## 📚 额外资源

- [LangChain 聊天模型文档](https://python.langchain.com/docs/integrations/chat/)
- [流式传输指南](https://python.langchain.com/docs/how_to/streaming/)
- [模型参数](https://platform.openai.com/docs/api-reference/chat/create)

💡 **想要更多示例？** 查看 [samples/](./samples) 文件夹中的其他代码示例，包括流式响应、错误处理和 token 追踪！

---

## 🚀 下一步

做得好！你已经学会了如何与 AI 聊天模型交互——从基本调用到使用消息历史进行对话。你现在可以与 AI 进行来回对话了！

### 从基本对话到受控输出

你可以与 AI 聊天，但如何控制它说的话并获得可靠的、结构化的响应呢？

接下来，你将学习如何通过提示控制这些对话，并获得你的代码可以依赖的结构化、可靠的输出！

---

## 🗺️ 导航

[← 上一章：入门](../01-introduction/README.md) | [返回主页](../README.md) | [下一章：提示、消息与输出 →](../03-prompts-messages-outputs/README.md)

---

## 💬 有问题或卡住了？

如果你遇到问题或对构建 AI 应用有任何疑问，请加入：

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

如果你有产品反馈或在构建过程中遇到错误，请访问：

[Microsoft Foundry 开发者论坛](https://aka.ms/foundry/forum)
