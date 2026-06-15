# 函数调用与工具

在本章中，你将学习如何通过启用函数调用和工具来扩展 AI 能力，超越文本生成。你将了解 LLM 如何通过结构化参数调用函数，使用 Pydantic schema 创建类型安全的工具，以及构建 AI 可以触发实际操作的（如 API 调用、数据库查询或计算）系统。

**这是构建 AI agent 的基础章节。** 工具是赋予 agent 能力的构建块——没有工具，agent 只是文本生成器。在 [Agent 入门](../05-agents/README.md) 中，你将看到 agent 如何使用你在此创建的工具来自主决策和解决多步骤问题。

## 前置条件

- 已完成 [提示、消息与结构化输出](../03-prompts-messages-outputs/README.md)

## 🎯 学习目标

学完本章后，你将能够：

- ✅ 理解什么是函数调用及其重要性
- ✅ 使用 Pydantic schema 创建类型安全的工具
- ✅ 将工具绑定到聊天模型
- ✅ 调用工具并处理响应
- ✅ 构建多工具系统
- ✅ 应用工具设计的最佳实践

---

## 📌 关于代码示例

此 README 中的代码片段为清晰起见进行了简化。位于 `code/` 和 `solution/` 文件夹中的实际代码文件包括：

- ✨ **增强的错误处理**，包含全面的 try-except 块
- 🎨 **详细的控制台输出**，包含逐步解释和格式化
- 🔒 **安全最佳实践**，包括输入清理和验证
- 💡 **教学注释**，解释三步执行模式
- 📊 **额外示例**，演示边缘情况和最佳实践

当你运行这些文件时，期待比下面简化的片段更详细的输出和额外的安全措施。

---

## 📖 餐厅员工类比

**想象你是一个协调团队的餐厅经理。**

当顾客点单"我想要今日特供，不加洋葱，配沙拉，再加一瓶气泡水"时，你不会自己完成所有事情。相反：

1. **你理解请求**（他们想要什么）
2. **你将任务委派给专家**：
   - 👨‍🍳 主厨："做今日特供，不加洋葱"（函数：`prepare_meal`）
   - 🥗 沙拉区："准备一份配沙拉"（函数：`make_salad`）
   - 🍷 吧台："提供气泡水"（函数：`serve_beverage`）
3. **每个专家确认**他们在做什么
4. **你协调响应**返回给顾客

**AI 中的函数调用工作方式完全一样！**

LLM：
- **理解**用户请求
- **生成结构化的函数调用**，带有正确的参数
- **返回**函数调用详情（但不执行它们）
- **处理**函数结果以形成响应

关键：LLM 本身不*做*这些操作。相反，它*描述*要调用哪些函数以及使用什么参数。你的代码执行它们。

![餐厅员工类比](./images/restaurant-staff-analogy.png)

*函数调用就像餐厅经理委派给专家——LLM 生成函数调用，你的代码执行它们*

---

## 🎯 什么是函数调用？

[函数调用](../GLOSSARY.md#function-calling) 将 LLM 从文本生成器转变为操作协调器。LLM 不仅可以生成文本，还可以触发现实世界的操作——查询天气、查询数据库、调用 API 等等。

### 范式转变

**之前**：LLM 只能生成文本。"西雅图的天气怎么样？" → "我无法访问实时天气数据……"

**之后**：LLM 可以请求外部操作。"西雅图的天气怎么样？" → LLM 生成 `{ "function": "get_weather", "args": { "city": "Seattle" } }`，你的代码执行它，LLM 回复"西雅图目前 62°F，多云。"

### 理解执行模型

**关键概念：LLM 从不直接执行函数。** 以下是实际发生的情况：

**1. LLM 的角色（规划）**：
- 分析用户请求
- 确定要调用哪些函数
- 生成带参数的结构化函数调用
- 以 JSON 格式返回（不执行任何操作）

**2. 你的代码的角色（执行）**：
- 接收函数调用描述
- 实际执行函数
- 获取真实结果（API 调用、计算等）
- 将结果发送回 LLM

**3. LLM 再次的角色（沟通）**：
- 将函数结果整合为自然语言响应
- 向用户返回有用的回答

### 为什么这种分离很重要

**安全与控制**：你的代码决定存在哪些函数并控制执行。你可以拒绝危险操作。

![执行流程](./images/execution-flow.png)

*三步执行模型：LLM 规划（生成调用），你的代码执行（完成工作），LLM 响应（自然语言）*

**示例流程**："东京和巴黎的天气怎么样？"
```python
# 1. LLM 生成（不执行）：
{
    "tool_calls": [
        {"name": "get_weather", "args": {"city": "Tokyo"}},
        {"name": "get_weather", "args": {"city": "Paris"}}
    ]
}

# 2. 你的代码执行：
tokyo = get_weather("Tokyo")   # → "24°C，晴天"
paris = get_weather("Paris")   # → "18°C，雨天"

# 3. LLM 响应：
"东京 24°C 晴天。巴黎 18°C 雨天。"
```

### 关键特性

- ✅ LLM 生成函数调用（描述要做什么）
- ✅ 你的代码执行函数（完成实际工作）
- ✅ 你保持对安全和验证的控制
- ✅ LLM 处理关于何时使用函数的推理

---

## 🛠️ 使用 @tool 装饰器创建工具

在 LangChain Python 中，工具通过 `@tool` 装饰器和 Pydantic schema 创建，以确保类型安全。

如果你对 Pydantic 还不熟悉，它是一个使用 Python 类型注解进行数据验证的库。可以将其视为一种描述有效输入形式的方式——例如，"此参数必须是字符串"或"此数字必须在 1 到 100 之间"。Pydantic 在运行时验证数据并提供出色的类型推断。

**你想让你的 AI 具有实时计算能力。** 没有工具时，AI 只能猜测计算结果或说"我不能做数学"。使用计算器工具，AI 可以识别何时需要计算并请求执行实际的计算。

### 示例 1：简单计算器工具

让我们看看如何使用 `@tool` 装饰器和 Pydantic schema 创建类型安全参数的工具。

**你将用到的关键代码：**

```python
# 使用 Pydantic 定义输入 schema
class CalculatorInput(BaseModel):
    expression: str = Field(description="要计算的数学表达式")

# 使用 @tool 装饰器定义计算器工具
@tool(args_schema=CalculatorInput)
def calculator(expression: str) -> str:
    """用于执行数学计算。"""
    result = eval(expression, {"__builtins__": {}}, {})
    return f"结果是：{result}"
```

**代码**：[`code/01_simple_tool.py`](./code/01_simple_tool.py)  
**运行**：`python 04-function-calling-tools/code/01_simple_tool.py`

**示例代码：**

```python
from langchain_core.tools import tool
from pydantic import BaseModel, Field
from dotenv import load_dotenv

load_dotenv()

# 使用 Pydantic 定义输入 schema
class CalculatorInput(BaseModel):
    """计算器工具的输入 schema。"""
    expression: str = Field(
        description="要计算的数学表达式，如 '25 * 4'"
    )

# 使用 @tool 装饰器定义计算器工具
@tool(args_schema=CalculatorInput)
def calculator(expression: str) -> str:
    """用于执行数学计算。
    当需要计算数字时使用此工具。"""
    try:
        # 仅允许安全的数学运算
        allowed_names = {"abs": abs, "round": round, "min": min, "max": max}
        result = eval(expression, {"__builtins__": {}}, allowed_names)
        return f"结果是：{result}"
    except Exception as error:
        return f"计算表达式时出错：{error}"

def main():
    print("工具已创建：", calculator.name)
    print("描述：", calculator.description)
    
    # 直接测试工具
    result = calculator.invoke({"expression": "25 * 4"})
    print("结果：", result)

if __name__ == "__main__":
    main()
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "为什么在计算表达式之前需要清理输入？"
> - "Pydantic schema 如何在此计算器工具中帮助类型安全？"

### 预期输出

```text
工具已创建：calculator
描述：用于执行数学计算。当需要计算数字时使用此工具。
结果：结果是：100
```

### 工作原理

**发生了什么**：
1. **定义输入 schema**：使用 Pydantic `BaseModel` 和 `Field(description=...)` 定义参数
2. **创建工具**：使用 `@tool(args_schema=...)` 装饰器创建工具
3. **实现逻辑**：函数体包含实际的计算逻辑
4. **返回结果**：描述结果的字符串

> **安全说明**：代码示例使用带有受限内置函数的 `eval()`。对于生产环境，请使用适当的数学库如 `simpleeval` 或 `mathjs` 来防止任意代码执行。

**关键组件**：
- **实现函数**：工具实际做什么（`def calculator(expression):`）
- **名称**：LLM 如何引用工具（`"calculator"`）
- **描述**：帮助 LLM 决定何时使用（告诉 AI 这是用于数学的）
- **Schema**：定义参数的 Pydantic 模型（`CalculatorInput`）

**重要**：在此阶段，我们仅仅是*创建*了工具。我们还没有将它连接到 LLM——那将在示例 2 中实现！

---

## 🔗 将工具绑定到模型

使用 `bind_tools()` 使工具对 LLM 可用。

**你已经创建了一个计算器工具，但 AI 如何知道它的存在？** 工具位于你的代码中，与 AI 断开连接。你需要告诉 AI"这些是你可以使用的工具"，并让 AI 决定何时调用它们。这就是 `.bind_tools()` 的作用——它将工具连接到模型，使 AI 能够智能选择何时使用它们。

![工具绑定](./images/tool-binding.png)

*bind_tools() 将你的工具连接到模型，使 LLM 可以使用它们*

### 示例 2：绑定和调用工具

让我们看看如何使用 `.bind_tools()` 使工具可用，并观察 AI 如何生成结构化的 `tool_calls`。

**你将用到的关键代码：**

```python
# 创建模型并将工具绑定到它
model = ChatOpenAI(
    model=os.getenv("AI_MODEL"),
    base_url=os.getenv("AI_ENDPOINT"),
    api_key=os.getenv("AI_API_KEY"),
)

model_with_tools = model.bind_tools([calculator])  # 使工具对 LLM 可用

# LLM 生成工具调用（不执行！）
response = model_with_tools.invoke("25 * 17 等于多少？")
print(response.tool_calls)  # [{"name": "calculator", "args": {"expression": "25 * 17"}}]
```

**代码**：[`code/02_tool_calling.py`](./code/02_tool_calling.py)  
**运行**：`python 04-function-calling-tools/code/02_tool_calling.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from pydantic import BaseModel, Field
from dotenv import load_dotenv
import os

load_dotenv()

class CalculatorInput(BaseModel):
    expression: str = Field(description="要计算的数学表达式")

@tool(args_schema=CalculatorInput)
def calculator(expression: str) -> str:
    """执行数学计算。"""
    result = eval(expression, {"__builtins__": {}}, {})
    return str(result)

def main():
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    # 将工具绑定到模型
    model_with_tools = model.bind_tools([calculator])

    # 用一个问题调用
    response = model_with_tools.invoke("25 * 17 等于多少？")

    print("响应：", response)
    print("\n工具调用：", response.tool_calls)

if __name__ == "__main__":
    main()
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "response.tool_calls 列表中有什么，它与 response.content 有何不同？"
> - "为什么 LLM 返回结构化的工具调用而不是执行函数？"

### 预期输出

```text
🤖 询问：25 * 17 等于多少？

工具调用：[
  {
    "name": "calculator",
    "args": {"expression": "25 * 17"},
    "id": "call_abc123"
  }
]
```

### 工作原理

**发生了什么**：
1. **LLM 看到工具描述**：当我们绑定计算器工具时，LLM 了解到了它
2. **LLM 分析查询**："25 * 17 等于多少？" → 这需要计算器工具
3. **LLM 生成工具调用**：返回包含工具名称、参数和 ID 的结构化数据
4. **你的代码接收工具调用**：`response.tool_calls[0]` 包含结构化调用
5. **下一步**（此处未显示）：你使用这些参数执行工具

**重要**：LLM 实际上不做任何计算！它只是*描述*要调用哪个工具以及使用什么参数。你的代码必须执行该工具（参见示例 3）。

---

## 🔄 处理工具执行

### 示例 3：完整的工具调用循环

在此示例中，你将看到完整的流程：LLM 生成工具调用，你的代码执行工具，结果返回给 LLM 以生成最终响应。

![工具调用循环](./images/tool-call-loop.png)

*完整循环：用户请求 → LLM 生成调用 → 代码执行 → 结果发回 → LLM 响应*

**你将用到的关键代码：**

```python
# 步骤 1：LLM 生成工具调用（规划）
response1 = model_with_tools.invoke([HumanMessage(content=query)])
tool_call = response1.tool_calls[0]  # {"name": "get_weather", "args": {"city": "Seattle"}}

# 步骤 2：你的代码执行工具（执行）
tool_result = get_weather.invoke(tool_call["args"])

# 步骤 3：将结果发送回 LLM（沟通）
messages = [
    HumanMessage(content=query),
    AIMessage(content="", tool_calls=response1.tool_calls),
    ToolMessage(content=tool_result, tool_call_id=tool_call["id"]),
]
final_response = model.invoke(messages)  # "西雅图目前的温度是 62°F..."
```

**代码**：[`code/03_tool_execution.py`](./code/03_tool_execution.py)  
**运行**：`python 04-function-calling-tools/code/03_tool_execution.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage, AIMessage, ToolMessage
from pydantic import BaseModel, Field
from dotenv import load_dotenv
import os

load_dotenv()

class WeatherInput(BaseModel):
    city: str = Field(description="城市名称")

@tool(args_schema=WeatherInput)
def get_weather(city: str) -> str:
    """获取城市的当前天气。"""
    temps = {"Seattle": 62, "Paris": 18, "Tokyo": 24}
    temp = temps.get(city, 72)
    return f"{city} 的当前温度：{temp}°F"

def main():
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    model_with_tools = model.bind_tools([get_weather])

    # 步骤 1：从 LLM 获取工具调用
    query = "西雅图的天气怎么样？"
    response1 = model_with_tools.invoke(query)
    print("步骤 1 - 工具调用：", response1.tool_calls[0])

    # 步骤 2：执行工具
    tool_call = response1.tool_calls[0]
    tool_result = get_weather.invoke(tool_call["args"])
    print("步骤 2 - 工具结果：", tool_result)

    # 步骤 3：将结果发送回 LLM
    messages = [
        HumanMessage(content=query),
        AIMessage(content="", tool_calls=response1.tool_calls),
        ToolMessage(content=tool_result, tool_call_id=tool_call["id"]),
    ]

    final_response = model.invoke(messages)
    print("步骤 3 - 最终答案：", final_response.content)

if __name__ == "__main__":
    main()
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "为什么在步骤 3 中需要将工具结果发送回 LLM？"
> - "如何处理工具执行期间发生的错误？"

### 预期输出

```text
用户：西雅图的天气怎么样？

步骤 1：LLM 生成工具调用...
  工具：get_weather
  参数：{'city': 'Seattle'}
  ID：call_abc123

步骤 2：执行工具...
  结果：西雅图的当前温度：62°F，多云

步骤 3：将结果发送回 LLM...

最终答案：西雅图目前的温度是 62°F，多云。
```

### 工作原理

**完整流程**：
1. **步骤 1 - LLM 生成工具调用**：
   - 用户问"西雅图的天气怎么样？"
   - LLM 决定使用 `get_weather` 工具，参数为 `{"city": "Seattle"}`
2. **步骤 2 - 执行工具**：
   - 你的代码调用 `get_weather.invoke(tool_call["args"])`
   - 工具返回："西雅图的当前温度：62°F"
3. **步骤 3 - 将结果发送回 LLM**：
   - 构建对话历史：用户消息 + AI 工具调用 + 工具结果
   - LLM 接收天气数据
   - LLM 生成自然语言响应："西雅图目前的温度是 62°F，多云。"

**关键洞察**：这个三步模式（生成 → 执行 → 响应）是函数调用的核心！

---

## 🎛️ 多个工具

LLM 可以根据查询从多个工具中进行选择。

**你正在构建一个需要不同功能的 AI 助手——数学计算、网页搜索和天气查询。** 你想要一个 AI 智能地为每个任务选择正确的工具，而不是创建单独的 AI 实例或复杂的路由逻辑。AI 应该自动为"25 * 4 等于多少？"选择计算器，为"法国的首都是什么？"选择搜索，为"东京的天气怎么样？"选择天气。

### 示例 4：多工具系统

让我们看看如何使用 `.bind_tools([tool1, tool2, tool3])` 绑定多个工具，并让 AI 选择调用哪一个。

**你将用到的关键代码：**

```python
# 绑定多个工具 - LLM 自动选择正确的一个
model_with_tools = model.bind_tools([calculator, search, get_weather])

queries = [
    "125 * 8 等于多少？",            # LLM 选择：calculator
    "法国的首都是什么？",              # LLM 选择：search
    "东京的天气怎么样？",              # LLM 选择：get_weather
]

for query in queries:
    response = model_with_tools.invoke(query)
    print(response.tool_calls[0]["name"])  # 显示 LLM 选择的工具
```

**代码**：[`code/04_multiple_tools.py`](./code/04_multiple_tools.py)  
**运行**：`python 04-function-calling-tools/code/04_multiple_tools.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from pydantic import BaseModel, Field
from dotenv import load_dotenv
import os

load_dotenv()

class CalculatorInput(BaseModel):
    expression: str = Field(description="数学表达式")

class SearchInput(BaseModel):
    query: str = Field(description="搜索查询")

class WeatherInput(BaseModel):
    city: str = Field(description="城市名称")

@tool(args_schema=CalculatorInput)
def calculator(expression: str) -> str:
    """执行数学计算。"""
    return str(eval(expression, {"__builtins__": {}}, {}))

@tool(args_schema=SearchInput)
def search(query: str) -> str:
    """搜索事实信息。"""
    results = {"capital of france": "Paris", "population of tokyo": "14 million"}
    return results.get(query.lower(), "未找到结果")

@tool(args_schema=WeatherInput)
def get_weather(city: str) -> str:
    """获取城市的当前天气。"""
    return f"{city} 的天气：72°F，晴天"

def main():
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY"),
    )

    model_with_tools = model.bind_tools([calculator, search, get_weather])

    queries = [
        "125 * 8 等于多少？",
        "法国的首都是什么？",
        "东京的天气怎么样？",
    ]

    for query in queries:
        response = model_with_tools.invoke(query)
        if response.tool_calls:
            print(f"查询：{query}")
            print(f"  工具：{response.tool_calls[0]['name']}")
            print()

if __name__ == "__main__":
    main()
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "LLM 如何决定对每个查询使用哪个工具？"
> - "我可以通过调整工具描述来优先选择某些工具吗？"

### 预期输出

> **⚠️ 关于工具调用行为的说明：** 工具调用是概率性的，因模型而异。某些模型可能对简单查询（如数学运算）直接响应而不调用工具。天气工具通常调用最一致。要提高可靠性，请使用更明确的提示，如"使用计算器工具计算……"，或考虑使用 `tool_choice` 参数。

```text
查询："125 * 8 等于多少？"
  ℹ️ 可能直接响应或调用计算器工具

查询："法国的首都是什么？"
  ℹ️ 可能直接响应或调用搜索工具

查询："东京的天气怎么样？"
  ✓ 选择的工具：get_weather
  ✓ 参数：{"city": "Tokyo"}
```

### 工作原理

**发生了什么**：
1. **绑定多个工具**：所有三个工具（计算器、搜索、天气）对 LLM 都可用
2. **LLM 读取工具描述**：
   - calculator："执行数学计算"
   - search："搜索事实信息"
   - get_weather："获取当前天气"
3. **LLM 为每个查询选择合适的工具**：
   - 数学问题 → calculator
   - 事实性问题 → search
   - 天气问题 → get_weather
4. **LLM 为每个工具生成正确的参数**

**关键洞察**：LLM 根据不同因素自动选择合适的工具：
- 工具名称
- 工具描述
- 参数 schema
- 用户的问题

**最佳实践**：编写清晰、具体的工具描述，以便 LLM 做出正确的选择！

---

## ✅ 最佳实践

### 1. 清晰的工具描述

```python
# ❌ 差
description = "处理天气方面的东西"

# ✅ 好
description = "获取特定城市的当前天气。返回温度、状况和湿度。"
```

### 2. 描述性的参数名称

```python
# ❌ 差
class InputSchema(BaseModel):
    x: str
    y: int

# ✅ 好
class WeatherInput(BaseModel):
    city: str = Field(description="城市名称，例如 'Paris' 或 'Tokyo'")
    units: Literal["celsius", "fahrenheit"] = Field(description="温度单位")
```

### 3. 错误处理

```python
@tool(args_schema=InputSchema)
def safe_tool(param: str) -> str:
    """使用错误处理执行操作。"""
    try:
        result = dangerous_operation(param)
        return result
    except Exception as error:
        return f"错误：{error}。请使用不同的参数重试。"
```

### 4. 验证

```python
class EmailInput(BaseModel):
    email: str = Field(description="有效的邮箱地址")
    subject: str = Field(min_length=1, description="邮件主题")
    body: str = Field(description="邮件正文内容")

@tool(args_schema=EmailInput)
def send_email(email: str, subject: str, body: str) -> str:
    """发送邮件。"""
    if "@" not in email:
        raise ValueError("无效的邮箱格式")
    return f"邮件已发送至 {email}"
```

---

## 🗺️ 概念地图

本章教你完整的函数调用工作流程：

```mermaid
graph LR
    A[查询] --> B[LLM 规划]
    B --> C[生成工具调用]
    C --> D[执行工具]
    D --> E[获取结果]
    E --> F[LLM 响应]
```

*LLM 规划，你的代码执行，然后 LLM 传达结果。*

---

## ✅ 进度检查点

在继续之前，确保你能做到：

| 技能 | 检查 |
|-------|-------|
| 使用 `@tool` 装饰器和 Pydantic schema 创建工具 | ⬜ |
| 使用 `bind_tools()` 将工具绑定到模型 | ⬜ |
| 理解三步执行模式 | ⬜ |
| 执行工具并将结果发送回 LLM | ⬜ |
| 构建多工具系统 | ⬜ |
| 编写清晰的工具描述 | ⬜ |

---

## 🎓 关键要点

- **函数调用**让 LLM 触发现实世界的操作
- **LLM 生成**函数调用，但不执行它们
- **工具**通过 `@tool` 装饰器和 Pydantic schema 创建
- **bind_tools()** 使工具对模型可用
- **Pydantic 类型安全**防止错误
- **清晰的描述**帮助 LLM 选择正确的工具
- **错误处理**使工具健壮
- **多个工具**实现复杂功能
- **工具是 agent 的基础**——接下来，你将看到 agent 如何使用工具来自主解决问题

---

## 🏆 作业

准备好练习了吗？完成 [assignment.md](./assignment.md) 中的挑战！

作业包括：
1. **带完整执行循环的天气工具** - 构建天气工具并实现完整的三步执行模式
2. **多工具旅行助手**（附加题）- 构建多工具系统，LLM 自动选择合适的工具

---

## 📚 额外资源

- [工具调用文档](https://python.langchain.com/docs/how_to/tool_calling/)
- [自定义工具指南](https://python.langchain.com/docs/how_to/custom_tools/)
- [Pydantic 文档](https://docs.pydantic.dev/)

---

## 🚀 下一步

做得好！你已经学会了如何创建 LLM 可以调用来执行现实世界操作的**工具**——但你还需手动处理执行循环（调用模型 → 执行工具 → 再次调用）。

### 从手动工具到自主 Agent

**如果 LLM 可以自行决定使用哪些工具以及何时使用，而不需要你编写控制流程呢？**

接下来，你将学习 agent 如何自主决定使用哪些工具，并编排复杂的多步工作流——将你的工具转变为真正智能的系统！

---

## 🗺️ 导航

[← 上一章：提示、消息与结构化输出](../03-prompts-messages-outputs/README.md) | [返回主页](../README.md) | [下一章：Agent 入门 →](../05-agents/README.md)

---

## 💬 有问题？

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)
