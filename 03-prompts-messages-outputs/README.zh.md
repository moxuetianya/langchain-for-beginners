# 提示、消息与结构化输出

在本章中，你将学习在 LangChain 中使用 LLM 的三种基本技术：**消息**、**提示模板**和**结构化输出**。理解这些技术至关重要，因为现代 LangChain 应用会根据用例选择不同的方法。消息为灵活的 agent 工作流提供动态构建，模板提供带变量替换的可重用提示，结构化输出确保类型安全的数据提取。

本章为 **agent**（使用消息）和 **RAG 系统**（使用模板）做好准备。

## 前置条件

- 已完成 [聊天模型与基本交互](../02-chat-models/README.md)

## 🎯 学习目标

学完本章后，你将能够：

- ✅ 理解何时使用消息 vs 模板
- ✅ 为 agent 工作流构建消息数组
- ✅ 为 RAG 系统创建可重用的提示模板
- ✅ 在提示中使用变量和动态内容
- ✅ 实现少样本提示（通过示例教学）
- ✅ 使用 Pydantic 模型生成结构化输出
- ✅ 为你的用例选择正确的方法

---

## 🎯 决策框架：消息 vs 模板

**在深入代码之前，先了解何时使用每种方法**：

![消息 vs 模板决策框架](./images/messages-vs-templates.png)

| 方法 | 用于 | 章节 |
|----------|---------|---------|
| **消息** | Agent、动态工作流、多步推理、工具集成 | [Agent 入门](../05-agents/README.md) |
| **模板** | 可重用提示、变量替换、一致性、RAG 系统 | [文档、嵌入与语义搜索](../07-documents-embeddings-semantic-search/README.md) |

**两种方法都有价值**：消息用于动态工作流，模板用于可重用性和一致性。

---

## 第一部分：基于消息的提示

消息数组是 LangChain 中 agent 系统的基础。当你使用 agent 时，你将使用消息数组作为输入和输出。

### 对话类比

![对话类比](./images/conversation-analogy.png)

将与大模型的交流想象成一场对话。就像人类对话一样，有不同类型的消息：

- **系统消息**："基本规则"——就像在对话前告诉某人他们正在扮演一个角色
- **人类消息**：你说的话
- **AI 消息**：AI 回应的话

### 快速参考：消息类型

| 消息类型 | 用途 | 示例 |
|-------------|---------|---------|
| `SystemMessage` | 设置 AI 行为和上下文 | "你是一个有帮助的 Python 导师" |
| `HumanMessage` | 用户输入 | "如何写 for 循环？" |
| `AIMessage` | AI 响应（用于对话历史） | "以下是如何写 for 循环..." |

### 示例 1：消息 vs 模板

这个基础示例并排比较了两种方法，向你展示语法和用法的关键差异。

**代码**：[`code/01_messages_vs_templates.py`](./code/01_messages_vs_templates.py)  
**运行**：`python 03-prompts-messages-outputs/code/01_messages_vs_templates.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage
from langchain_core.prompts import ChatPromptTemplate
from dotenv import load_dotenv
import os

load_dotenv()

def main():
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    # 方法 1：消息（动态 - 非常适合 agent）
    print("方法 1：消息数组\n")

    messages = [
        SystemMessage(content="你是一个有帮助的翻译。"),
        HumanMessage(content="将 'Hello, world!' 翻译成法语"),
    ]

    message_response = model.invoke(messages)
    print("响应：", message_response.content)

    # 方法 2：模板（可重用 - 非常适合 RAG）
    print("\n方法 2：模板\n")

    template = ChatPromptTemplate.from_messages([
        ("system", "你是一个有帮助的翻译。"),
        ("human", "将 '{text}' 翻译成 {language}"),
    ])

    template_chain = template | model
    template_response = template_chain.invoke({
        "text": "Hello, world!",
        "language": "法语",
    })

    print("响应：", template_response.content)

if __name__ == "__main__":
    main()
```

### 预期输出

```text
方法 1：消息数组

响应："Bonjour, le monde !"

方法 2：模板

响应："Bonjour, le monde !"
```

### 工作原理

**消息数组**：
- 使用 `SystemMessage()` 和 `HumanMessage()` 直接构建
- 直接传递给 `model.invoke(messages)`
- 无需模板或变量替换
- 被 LangChain 中的 agent 用于动态工作流

**模板**：
- 使用 `ChatPromptTemplate.from_messages()` 创建
- 使用 `{text}` 和 `{language}` 等变量
- 使用 `|` 操作符连接到模型：`template | model`
- 对于 RAG 系统的可重用性和一致性非常有价值

---

### 示例 2：动态消息构建

学习如何以编程方式构建消息数组，并使用消息进行少样本提示。

**代码**：[`code/02_message_construction.py`](./code/02_message_construction.py)  
**运行**：`python 03-prompts-messages-outputs/code/02_message_construction.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage, AIMessage, BaseMessage
from dotenv import load_dotenv
import os
from typing import List

load_dotenv()

def create_conversation(role: str, examples: List[dict], new_question: str) -> List[BaseMessage]:
    """以编程方式构建消息数组。"""
    messages: List[BaseMessage] = [SystemMessage(content=f"你是一个{role}。")]
    
    # 添加少样本示例
    for example in examples:
        messages.append(HumanMessage(content=example["question"]))
        messages.append(AIMessage(content=example["answer"]))
    
    messages.append(HumanMessage(content=new_question))
    return messages

def main():
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    # 使用消息进行少样本学习
    emoji_messages = create_conversation(
        "表情符号翻译",
        [
            {"question": "happy", "answer": "😊"},
            {"question": "sad", "answer": "😢"},
            {"question": "excited", "answer": "🎉"},
        ],
        "surprised",
    )

    print(f"构建的消息：{len(emoji_messages)}")
    response = model.invoke(emoji_messages)
    print(f"AI 响应：{response.content}")  # 预期：😮

if __name__ == "__main__":
    main()
```

### 预期输出

```text
构建的消息：8
AI 响应：😮
```

### 工作原理

1. **动态构建**：消息根据输入以编程方式构建
2. **少样本学习**：使用 `AIMessage` 作为过去的响应进行示例教学
3. **模式识别**：模型从示例中学习以产生类似的输出

---

## 第二部分：基于模板的提示

模板允许你创建可重用、可维护的带变量的提示。可以把它们想象成"邮件合并"——相同的格式，不同的值。

### 邮件合并类比

![邮件合并类比](./images/mail-merge-analogy.png)

模板的工作方式类似于文字处理器中的邮件合并：
- 使用占位符（`{name}`、`{product}`）一次性创建模板
- 用不同的值重复使用
- 非常适合一致、可重复的提示

### 示例 3：基础模板

创建带变量替换的可重用提示模板。

**代码**：[`code/03_basic_template.py`](./code/03_basic_template.py)  
**运行**：`python 03-prompts-messages-outputs/code/03_basic_template.py`

**示例代码：**

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os

load_dotenv()

def main():
    # 创建可重用模板
    template = ChatPromptTemplate.from_messages([
        ("system", "你是一个有帮助的助手，将 {input_language} 翻译成 {output_language}。"),
        ("human", "{text}"),
    ])

    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    # 使用不同的值多次使用模板
    chain = template | model

    result1 = chain.invoke({
        "input_language": "英语",
        "output_language": "法语",
        "text": "你好，最近怎么样？",
    })

    print("法语：", result1.content)

    result2 = chain.invoke({
        "input_language": "英语",
        "output_language": "西班牙语",
        "text": "你好，最近怎么样？",
    })

    print("西班牙语：", result2.content)

if __name__ == "__main__":
    main()
```

### 预期输出

```text
法语：Bonjour, comment allez-vous ?
西班牙语：¡Hola, cómo estás?
```

### 工作原理

1. **一次定义**：使用占位符创建模板
2. **多次重用**：使用不同的值调用 `.invoke()`
3. **链模式**：使用 `template | model` 创建可重用链

---

### 示例 4：模板格式

LangChain 支持不同的模板格式。比较 `ChatPromptTemplate`（用于聊天模型）和 `PromptTemplate`（用于单个提示）。

**代码**：[`code/04_template_formats.py`](./code/04_template_formats.py)  
**运行**：`python 03-prompts-messages-outputs/code/04_template_formats.py`

**示例代码：**

```python
from langchain_core.prompts import ChatPromptTemplate, PromptTemplate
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

    # ChatPromptTemplate - 用于多轮对话
    chat_template = ChatPromptTemplate.from_messages([
        ("system", "你是一个有帮助的{role}。"),
        ("human", "{question}"),
    ])

    chat_chain = chat_template | model
    result1 = chat_chain.invoke({"role": "数学导师", "question": "2+2 等于多少？"})
    print("ChatPromptTemplate：", result1.content)

    # PromptTemplate - 用于简单的单个提示
    simple_template = PromptTemplate.from_template(
        "简要回答这个{topic}问题：{question}"
    )

    simple_chain = simple_template | model
    result2 = simple_chain.invoke({"topic": "科学", "question": "为什么天空是蓝色的？"})
    print("PromptTemplate：", result2.content)

if __name__ == "__main__":
    main()
```

### 预期输出

```text
ChatPromptTemplate：2 + 2 等于 4。
PromptTemplate：天空呈现蓝色是因为瑞利散射...
```

### 工作原理

| 模板类型 | 用例 | 语法 |
|--------------|----------|--------|
| `ChatPromptTemplate` | 带角色的多轮对话 | `from_messages([("role", "content")])` |
| `PromptTemplate` | 简单的单个提示 | `from_template("text with {variables}")` |

---

### 示例 5：使用模板进行少样本提示

通过提供示例来教导 AI。这是最强大的提示技术之一。

![少样本提示](./images/few-shot-prompting.png)

**代码**：[`code/05_few_shot.py`](./code/05_few_shot.py)  
**运行**：`python 03-prompts-messages-outputs/code/05_few_shot.py`

**示例代码：**

```python
from langchain_core.prompts import ChatPromptTemplate, FewShotChatMessagePromptTemplate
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

    # 教学示例
    examples = [
        {"input": "happy", "output": "😊"},
        {"input": "sad", "output": "😢"},
        {"input": "excited", "output": "🎉"},
    ]

    # 示例模板
    example_template = ChatPromptTemplate.from_messages([
        ("human", "{input}"),
        ("ai", "{output}"),
    ])

    # 少样本模板
    few_shot_template = FewShotChatMessagePromptTemplate(
        example_prompt=example_template,
        examples=examples,
    )

    # 组合系统消息 + 示例 + 用户输入的最终模板
    final_template = ChatPromptTemplate.from_messages([
        ("system", "你是一个表情符号翻译器。将单词转换为表情符号。"),
        few_shot_template,
        ("human", "{input}"),
    ])

    chain = final_template | model

    # 用新的输入测试
    for word in ["angry", "love", "confused"]:
        result = chain.invoke({"input": word})
        print(f"{word} → {result.content}")

if __name__ == "__main__":
    main()
```

### 预期输出

```text
angry → 😠
love → ❤️
confused → 😕
```

### 工作原理

1. **定义示例**：创建演示模式的输入/输出对
2. **示例模板**：定义每个示例的格式
3. **少样本模板**：将示例包装在 `FewShotChatMessagePromptTemplate` 中
4. **组合**：将系统消息、示例和用户输入组合在一起

---

### 示例 6：模板组合

通过组合较小的模板来构建复杂的提示。

**代码**：[`code/06_composition.py`](./code/06_composition.py)  
**运行**：`python 03-prompts-messages-outputs/code/06_composition.py`

**示例代码：**

```python
from langchain_core.prompts import ChatPromptTemplate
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

    # 包含通用元素的基础模板
    base_instructions = """你是一个{role}助手。
你的沟通风格是{style}。
始终保持有帮助和专业。"""

    # 为不同用例组合模板
    educator_template = ChatPromptTemplate.from_messages([
        ("system", base_instructions),
        ("system", "专注于通过示例清晰地教授概念。"),
        ("human", "{question}"),
    ])

    support_template = ChatPromptTemplate.from_messages([
        ("system", base_instructions),
        ("system", "专注于高效解决问题。"),
        ("human", "{question}"),
    ])

    # 使用教育者模板
    educator_chain = educator_template | model
    result = educator_chain.invoke({
        "role": "Python 编程",
        "style": "友好且鼓励的",
        "question": "什么是列表推导式？",
    })

    print("教育者响应：")
    print(result.content)

if __name__ == "__main__":
    main()
```

### 预期输出

```text
教育者响应：
列表推导式是在 Python 中创建列表的简洁方法！

与以下写法不同：
squares = []
for x in range(5):
    squares.append(x**2)

你可以写：
squares = [x**2 for x in range(5)]

两者都产生 [0, 1, 4, 9, 16]。列表推导式更具可读性和 Pythonic！
```

### 工作原理

1. **基础指令**：定义跨模板使用的通用元素
2. **专用模板**：为每个用例添加特定指令
3. **组合**：结合基础 + 专用 + 用户输入

---

## 第三部分：使用 Pydantic 的结构化输出

使用 Pydantic 模型从 LLM 获取类型安全的结构化数据。这确保你获得所需的确切数据结构。

### Schema 类比

![结构化输出](./images/structured-output.png)

可以把结构化输出想象成一份表单：
- 你定义字段（姓名、邮箱、年龄）
- AI 填写表单
- 你获得经过验证的类型化数据

### 示例 7：基础结构化输出

使用 `with_structured_output()` 通过 Pydantic 模型提取结构化数据。

**代码**：[`code/07_structured_output.py`](./code/07_structured_output.py)  
**运行**：`python 03-prompts-messages-outputs/code/07_structured_output.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field
from dotenv import load_dotenv
import os

load_dotenv()

# 使用 Pydantic 定义你的输出 schema
class Person(BaseModel):
    """人物信息 schema。"""
    name: str = Field(description="人物的全名")
    age: int = Field(description="人物的年龄（岁）")
    occupation: str = Field(description="人物的职业")

def main():
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    # 创建结构化输出模型
    structured_model = model.with_structured_output(Person)

    text = "John Smith 是西雅图的一位 35 岁软件工程师。"

    result = structured_model.invoke(f"从以下文本中提取人物信息：{text}")

    # 直接访问类型化字段
    print(f"姓名：{result.name}")
    print(f"年龄：{result.age}")
    print(f"职业：{result.occupation}")

if __name__ == "__main__":
    main()
```

### 预期输出

```text
姓名：John Smith
年龄：35
职业：软件工程师
```

### 工作原理

1. **定义 Schema**：创建一个带有类型化字段的 Pydantic `BaseModel`
2. **添加描述**：使用 `Field(description="...")` 指导 AI
3. **创建结构化模型**：调用 `model.with_structured_output(Schema)`
4. **获取类型化数据**：结果是一个带有类型化属性的 Pydantic 模型实例

---

### 示例 8：复杂的 Pydantic Schema

使用嵌套对象、枚举和验证构建更复杂的 schema。

**代码**：[`code/08_pydantic_schemas.py`](./code/08_pydantic_schemas.py)  
**运行**：`python 03-prompts-messages-outputs/code/08_pydantic_schemas.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field
from typing import Literal
from dotenv import load_dotenv
import os

load_dotenv()

# 带有嵌套对象和枚举的复杂 schema
class Address(BaseModel):
    """地址信息。"""
    street: str = Field(description="街道地址")
    city: str = Field(description="城市名称")
    country: str = Field(description="国家名称")

class Company(BaseModel):
    """公司信息，包含嵌套地址。"""
    name: str = Field(description="公司名称")
    industry: Literal["科技", "金融", "医疗", "零售", "其他"] = Field(
        description="所属行业"
    )
    employee_count: int = Field(description="员工数量")
    headquarters: Address = Field(description="公司总部位置")
    is_public: bool = Field(description="公司是否公开上市")

def main():
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    structured_model = model.with_structured_output(Company)

    text = """
    Microsoft Corporation 是一家总部位于美国华盛顿州雷德蒙德的科技巨头。
    该公司全球约有 220,000 名员工，并在 NASDAQ 公开上市。
    """

    result = structured_model.invoke(f"从以下文本中提取公司信息：{text}")

    print(f"公司：{result.name}")
    print(f"行业：{result.industry}")
    print(f"员工：{result.employee_count:,}")
    print(f"位置：{result.headquarters.city}，{result.headquarters.country}")
    print(f"上市：{result.is_public}")

if __name__ == "__main__":
    main()
```

### 预期输出

```text
公司：Microsoft Corporation
行业：科技
员工：220,000
位置：雷德蒙德，美国
上市：True
```

### 工作原理

1. **嵌套模型**：定义 `Address` 并在 `Company` 中使用它
2. **Literal 类型**：使用 `Literal["A", "B", "C"]` 实现枚举式约束
3. **验证**：Pydantic 自动验证类型
4. **访问嵌套数据**：使用点号表示法如 `result.headquarters.city`

---

## ✅ 进度检查点

在继续之前，确保你能做到：

| 技能 | 检查 |
|-------|-------|
| 使用 `SystemMessage`、`HumanMessage`、`AIMessage` 构建消息数组 | ⬜ |
| 使用 `ChatPromptTemplate` 创建可重用模板 | ⬜ |
| 使用 `{placeholder}` 语法在模板中使用变量 | ⬜ |
| 使用 `FewShotChatMessagePromptTemplate` 实现少样本提示 | ⬜ |
| 为结构化输出定义 Pydantic schema | ⬜ |
| 使用 `with_structured_output()` 提取类型化数据 | ⬜ |
| 为不同用例在消息和模板之间做出选择 | ⬜ |

---

## 🧭 概念地图

```mermaid
graph TD
    A[提示与消息] --> B[消息]
    A --> C[模板]
    A --> D[结构化输出]
    
    B --> B1[SystemMessage]
    B --> B2[HumanMessage]
    B --> B3[AIMessage]
    B --> B4[动态构建]
    
    C --> C1[ChatPromptTemplate]
    C --> C2[PromptTemplate]
    C --> C3[FewShotChatMessagePromptTemplate]
    C --> C4[模板组合]
    
    D --> D1[Pydantic BaseModel]
    D --> D2[字段描述]
    D --> D3[with_structured_output]
    D --> D4[嵌套 Schema]
    
    B4 --> E[Agent]
    C4 --> F[RAG 系统]
    D4 --> G[数据提取]
```

---

## 🎓 关键要点

### 消息 vs 模板

| 方面 | 消息 | 模板 |
|--------|----------|-----------|
| **最适合** | Agent、动态工作流 | RAG、可重用提示 |
| **灵活性** | 高 - 以编程方式构建 | 中 - 预定义结构 |
| **可重用性** | 较低 - 通常一次性使用 | 高 - 一次定义，多次使用 |
| **复杂度** | 长历史可能变得复杂 | 更容易维护 |

### 结构化输出

- **Pydantic** 是 Python 中相当于 JavaScript 中 Zod 的工具
- 使用 `Field(description="...")` 指导 AI
- 嵌套模型允许复杂的数据结构
- `Literal` 类型将值约束到特定选项

### 何时使用什么

1. **构建 agent？** → 使用消息数组
2. **构建 RAG？** → 使用模板
3. **需要一致的数据？** → 使用结构化输出
4. **通过示例教学？** → 使用少样本提示

---

## 🎯 作业

准备好练习了吗？完成 [`assignment.md`](./assignment.md) 中的挑战：

1. **少样本格式教师** - 教 AI 自定义 JSON 格式
2. **产品数据提取器** - 使用 Pydantic 提取结构化产品数据

---

## 🗺️ 导航

[← 上一章：聊天模型](../02-chat-models/README.md) | [返回主页](../README.md) | [下一章：函数调用与工具 →](../04-function-calling-tools/README.md)

---

## 💬 有问题？

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)
