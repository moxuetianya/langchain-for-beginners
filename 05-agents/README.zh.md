# Agent 入门

在本章中，你将学习构建能够推理问题、选择合适的工具，并迭代工作直至解决方案的 AI agent。你将通过逐步实现 agent 循环来理解 ReAct（推理 + 行动）模式，并了解 agent 如何自主选择工具来完成复杂任务。这些技能使你能够构建处理复杂、多步骤任务的自主 AI 系统。

## 前置条件

- 已完成 [函数调用与工具](../04-function-calling-tools/README.md)

## 🎯 学习目标

学完本章后，你将能够：

- ✅ 理解什么是 AI agent 以及它们如何工作
- ✅ 实现 ReAct（推理 + 行动）模式
- ✅ 构建迭代直至解决问题的 agent 循环
- ✅ 为 agent 提供多个工具并让它们选择正确的工具
- ✅ 使用 create_agent() 构建生产就绪的 agent 系统
- ✅ 实现 agent 自定义的中间件模式
- ✅ 构建多步骤、自主的 AI 系统

---

## 📖 经理与专家类比

**想象你是一个拥有专家团队的项目经理：**

- 📊 数据分析师 - 可以查询数据库
- 🔍 研究员 - 可以搜索网页
- 🧮 会计 - 可以做计算
- ✉️ 助理 - 可以发送邮件

当有人问：*"本季度我们相比去年的收入增长是多少？"*

你（经理）不会自己完成所有事情。你：
1. **推理**："我需要数据库中的数据和计算"
2. **行动**：向数据分析师请求收入数据
3. **观察**：审查收到的数据
4. **推理**："现在我需要计算百分比变化"
5. **行动**：让会计做数学运算
6. **观察**：获取计算结果
7. **推理**："现在我有了答案"
8. **响应**：给出最终答案

**AI Agent 的工作方式完全一样！**

它们：
- **思考**需要做什么（推理）
- **选择**正确的工具（决策）
- **使用**工具（行动）
- **评估**结果（观察）
- **重复**直到得到答案
- **响应**给用户

<img src="images/manager-specialists-analogy.png" alt="有专家的项目经理 vs 有工具的 AI Agent" width="800"/>

*项目经理和 AI agent 都将任务委派给专家/工具，遵循相同的迭代模式。*

---

## 🤖 什么是 Agent？

### 标准 LLM（没有自主性和工具）

```
用户："巴黎目前的天气怎么样？"
LLM："我无法访问实时天气数据。我只能提供一般信息……"
```

### 带工具的 Agent

```
用户："巴黎目前的天气怎么样？"
Agent：[思考]"我需要使用天气工具"
Agent：[使用] get_weather(city="Paris")
Agent：[观察]"18°C，多云"
Agent：[响应]"巴黎目前 18°C，多云"
```

<img src="images/llm-vs-agent.png" alt="标准 LLM vs 带工具的 Agent" width="800"/>

*带工具的 agent 可以访问实时数据并采取行动，而标准 LLM 仅限其训练数据。*

---

## 🧠 ReAct 模式

ReAct = **Rea**soning（推理） + **Act**ing（行动）

Agent 遵循此迭代循环：

```
1. 思考：我接下来应该做什么？
2. 行动：使用特定工具
3. 观察：工具返回了什么？
4. （根据需要重复 1-3）
5. 最终答案：响应用户
```

**示例**：
```
用户："计算 25 * 17，然后告诉我它是否是质数"

思考 1：我需要计算 25 * 17
行动 1：calculator(expression="25 * 17")
观察 1：425

思考 2：我需要检查 425 是否是质数
行动 2：is_prime(number=425)
观察 2：False（可被 5 整除）

最终答案："25 * 17 等于 425，这不是质数，
因为它可被 5 整除。"
```

<img src="images/react-pattern-flow.png" alt="ReAct 模式流程图" width="800"/>

*ReAct 模式：Agent 迭代推理要做什么，通过使用工具行动，观察结果，并重复直到得到答案。*

---

## 🚀 使用 create_agent() 构建 Agent

LangChain Python 从 `langchain.agents` 提供 `create_agent()` ——一个自动处理 ReAct 循环的高级 API。这是构建生产 agent 的**推荐方法**。

**create_agent() 为你做了什么**：
- ✅ 管理 ReAct 循环（思考 → 行动 → 观察 → 重复）
- ✅ 自动处理消息历史
- ✅ 实现迭代限制以防止无限循环
- ✅ 提供生产就绪的错误处理
- ✅ 返回清晰的结构化响应

---

### 示例 1：使用 create_agent() 构建基础 Agent

让我们看看如何使用 `create_agent()` 创建一个自动处理 ReAct 循环（思考 → 行动 → 观察）的自主 agent。

**你将用到的关键代码：**
```python
# 使用 create_agent() 创建 agent - 就这么简单！
agent = create_agent(
    model,
    tools=[calculator],  # 将工具传递给 agent
)

# 使用消息数组调用 agent
response = agent.invoke({"messages": [HumanMessage(content=query)]})

# 从最后一条消息获取最终答案
last_message = response["messages"][-1]
```

**代码**：[`code/01_create_agent_basic.py`](./code/01_create_agent_basic.py)  
**运行**：`python 05-agents/code/01_create_agent_basic.py`

**示例代码：**

```python
from langchain.agents import create_agent
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage
from dotenv import load_dotenv
import os

load_dotenv()

# 为 agent 定义计算器工具
@tool
def calculator(expression: str) -> str:
    """可以执行基本算术运算的计算器。
    
    Args:
        expression: 要计算的数学表达式
    """
    result = eval(expression, {"__builtins__": {}}, {})
    return str(result)

def main():
    # 使用 create_agent() 创建 agent - 就这么简单！
    agent = create_agent(
        model=os.getenv("AI_MODEL"),
        tools=[calculator],
        system_prompt="你是一个有帮助的数学助手。",
    )

    # 使用消息数组调用 agent
    query = "125 * 8 等于多少？"
    response = agent.invoke({
        "messages": [HumanMessage(content=query)]
    })

    # 从最后一条消息获取最终答案
    last_message = response["messages"][-1]
    print(f"Agent：{last_message.content}")

if __name__ == "__main__":
    main()
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "create_agent() 在底层做了什么？"
> - "create_agent() 如何处理迭代限制并防止无限循环？"

### 预期输出

```
🤖 使用 create_agent() 的 Agent 示例

👤 用户：125 * 8 等于多少？

🤖 Agent：125 × 8 = 1000

✅ 底层原理：
   create_agent() 实现 ReAct 模式（思考 → 行动 → 观察）
   并为你处理所有模板代码。
```

### 工作原理

**背后发生了什么**：
1. **Agent 接收查询**："125 * 8 等于多少？"
2. **推理**：确定需要计算器工具
3. **行动**：执行 `calculator(expression="125 * 8")`
4. **观察**：获得结果 "1000"
5. **响应**：格式化自然语言响应

---

### 示例 2：使用 create_agent() 的多工具 Agent

让我们看看如何使用 `tools=[tool1, tool2, tool3]` 为 agent 提供多个工具，并观察它如何自主选择正确的工具。

**你将用到的关键代码：**
```python
# 使用所有三个工具创建 agent - agent 自动选择正确的工具
agent = create_agent(
    model,
    tools=[calculator, get_weather, search],  # 多个工具！
)

# Agent 自动为每个查询选择正确的工具
queries = [
    "50 * 25 等于多少？",              # → 使用 calculator
    "东京的天气怎么样？",              # → 使用 get_weather
    "告诉我关于 LangChain 的信息",       # → 使用 search
]
```

**代码**：[`code/02_create_agent_multi_tool.py`](./code/02_create_agent_multi_tool.py)  
**运行**：`python 05-agents/code/02_create_agent_multi_tool.py`

**示例代码：**

```python
from langchain.agents import create_agent
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage
from dotenv import load_dotenv
import os

load_dotenv()

@tool
def calculator(expression: str) -> str:
    """执行数学计算。"""
    result = eval(expression, {"__builtins__": {}}, {})
    return str(result)

@tool
def get_weather(city: str) -> str:
    """获取城市的当前天气。"""
    temps = {"Seattle": 62, "Paris": 18, "Tokyo": 24}
    temp = temps.get(city, 72)
    return f"{city} 的当前天气：{temp}°F"

@tool
def search(query: str) -> str:
    """搜索关于某个主题的信息。"""
    return f"LangChain 是一个用于构建 LLM AI 应用的 Python 框架。"

def main():
    # 使用所有三个工具创建 agent
    agent = create_agent(
        model=os.getenv("AI_MODEL"),
        tools=[calculator, get_weather, search],
        system_prompt="你是一个有帮助的助手，可以使用多个工具。",
    )

    # Agent 自动为每个查询选择正确的工具
    queries = [
        "50 * 25 等于多少？",              # → 使用 calculator
        "东京的天气怎么样？",              # → 使用 get_weather
        "告诉我关于 LangChain 的信息",       # → 使用 search
    ]

    for query in queries:
        response = agent.invoke({
            "messages": [HumanMessage(content=query)]
        })
        last_message = response["messages"][-1]
        print(f"用户：{query}")
        print(f"Agent：{last_message.content}\n")

if __name__ == "__main__":
    main()
```

### 预期输出

```
🎛️  使用 create_agent() 的多工具 Agent

👤 用户：50 * 25 等于多少？
🤖 Agent：50 乘以 25 等于 1250。

👤 用户：东京的天气怎么样？
🤖 Agent：东京的当前天气：24°F

👤 用户：告诉我关于 LangChain 的信息
🤖 Agent：LangChain 是一个用于构建大语言模型（LLM）应用的 Python 框架。

💡 刚才发生了什么：
   • agent 自动为每个查询选择了正确的工具
   • 计算器用于数学（50 * 25）
   • 天气工具用于东京天气
   • 搜索工具用于 LangChain 信息
   • 全部使用同一个 agent 实例！
```

### 工作原理

**发生了什么**：
1. **Agent 接收查询**："50 * 25 等于多少？"
2. **读取工具描述**：查看所有可用工具
3. **选择最佳匹配**：计算器工具（描述中提到"数学计算"）
4. **执行工具**：用表达式运行计算器
5. **返回自然语言响应**：以自然语言格式化结果

**工具选择逻辑**：
- Agent 使用工具**名称**和**描述**将查询与工具匹配
- 更具体的描述 → 更好的工具选择
- LLM 根据语义含义决定哪个工具最适合
- 你可以给 agent 多个工具，它将智能地为每个任务选择正确的工具

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？
> 在编辑器中打开此文件并询问 Copilot：
> - "agent 如何决定使用哪个工具？"
> - "如果工具失败，我如何添加错误处理？"

---

### 示例 3：手动 ReAct 循环（理解模式）

为了理解 `create_agent()` 在底层做什么，让我们手动实现 ReAct 循环。

**代码**：[`code/03_manual_react.py`](./code/03_manual_react.py)  
**运行**：`python 05-agents/code/03_manual_react.py`

**示例代码：**

```python
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage, AIMessage, ToolMessage
from dotenv import load_dotenv
import os

load_dotenv()

@tool
def calculator(expression: str) -> str:
    """执行数学计算。"""
    result = eval(expression, {"__builtins__": {}}, {})
    return str(result)

@tool
def is_prime(number: int) -> str:
    """检查一个数是否是质数。"""
    if number < 2:
        return "False"
    for i in range(2, int(number ** 0.5) + 1):
        if number % i == 0:
            return f"False（可被 {i} 整除）"
    return "True"

def run_react_loop(query: str, tools: list, max_iterations: int = 5):
    """手动实现 ReAct 循环。"""
    
    model = ChatOpenAI(
        model=os.getenv("AI_MODEL"),
        base_url=os.getenv("AI_ENDPOINT"),
        api_key=os.getenv("AI_API_KEY")
    )
    
    # 创建工具查找
    tools_by_name = {t.name: t for t in tools}
    
    # 将工具绑定到模型
    model_with_tools = model.bind_tools(tools)
    
    # 初始化消息
    messages = [HumanMessage(content=query)]
    
    for iteration in range(max_iterations):
        print(f"\n--- 迭代 {iteration + 1} ---")
        
        # 步骤 1：调用模型
        response = model_with_tools.invoke(messages)
        messages.append(response)
        
        # 步骤 2：检查是否有工具调用
        if not response.tool_calls:
            print("没有更多工具调用 - 最终答案就绪")
            return response.content
        
        # 步骤 3：执行每个工具调用
        for tool_call in response.tool_calls:
            tool_name = tool_call["name"]
            tool_args = tool_call["args"]
            
            print(f"行动：{tool_name}({tool_args})")
            
            # 执行工具
            tool_result = tools_by_name[tool_name].invoke(tool_args)
            print(f"观察：{tool_result}")
            
            # 将工具结果添加到消息中
            messages.append(
                ToolMessage(content=str(tool_result), tool_call_id=tool_call["id"])
            )
    
    return "达到最大迭代次数"

def main():
    tools = [calculator, is_prime]
    
    query = "计算 25 * 17，然后告诉我结果是否是质数"
    print(f"查询：{query}")
    
    result = run_react_loop(query, tools)
    print(f"\n🤖 最终答案：{result}")

if __name__ == "__main__":
    main()
```

### 预期输出

```
查询：计算 25 * 17，然后告诉我结果是否是质数

--- 迭代 1 ---
行动：calculator({'expression': '25 * 17'})
观察：425

--- 迭代 2 ---
行动：is_prime({'number': 425})
观察：False（可被 5 整除）

--- 迭代 3 ---
没有更多工具调用 - 最终答案就绪

🤖 最终答案：25 * 17 等于 425，这不是质数
因为它可被 5 整除。
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？
> 在编辑器中打开此文件并询问 Copilot：
> - "逐步引导我了解此循环的每次迭代中发生了什么"
> - "agent 如何知道何时停止调用工具？"

---

## 🔧 额外 Agent 模式

既然你了解了如何构建单工具和多工具的基础 agent，让我们探索一个用于生产应用的模式：**中间件**。中间件让你可以添加日志记录、错误处理和动态模型选择等行为，而无需修改工具或 agent 核心逻辑。

### 示例 4：使用中间件的 create_agent()

此示例展示了如何将**中间件**与 `create_agent()` 一起用于生产场景，如基于对话复杂性进行动态模型选择和优雅的错误处理。

**你将用到的关键代码：**
```python
# 中间件在不改变工具的情况下拦截 agent 行为
class DynamicModelMiddleware(AgentMiddleware):
    def wrap_model_call(self, request, handler):
        if len(request.state["messages"]) > 10:
            # 为复杂对话切换到更强大的模型
            return handler(request.override(model=advanced_model))
        return handler(request)

# 使用中间件创建 agent - 添加日志记录和错误处理等行为
agent = create_agent(
    model,
    tools=[calculator, search],
    middleware=[DynamicModelMiddleware(), ToolErrorMiddleware()],  # 插件式行为！
)
```

**代码**：[`code/04_agent_with_middleware.py`](./code/04_agent_with_middleware.py)  
**运行**：`python 05-agents/code/04_agent_with_middleware.py`

**示例代码：**

**什么是中间件？** 中间件拦截并修改 agent 行为，而无需更改你的工具或 agent 逻辑。可以将其视为 agent 的"插件"。

```python
from langchain.agents import create_agent
from langchain.agents.middleware import AgentMiddleware, ModelRequest
from langchain.agents.middleware.types import ModelResponse
from langchain_core.messages import ToolMessage
from typing import Callable, Any

# 中间件 1：动态模型选择
# 为复杂对话切换到更强大（也更昂贵）的模型
class DynamicModelMiddleware(AgentMiddleware):
    def __init__(self, messages_threshold: int = 10):
        super().__init__()
        self.messages_threshold = messages_threshold

    def wrap_model_call(
        self,
        request: ModelRequest,
        handler: Callable[[ModelRequest], ModelResponse],
    ) -> ModelResponse:
        message_count = len(request.state["messages"])
        print(f"  [中间件] 消息计数：{message_count}")
        
        # 复杂对话的选项（>threshold 条消息）
        if message_count > self.messages_threshold:
            print("  [中间件] 切换到更强大的模型")
            # return handler(request.override(model=advanced_model))
        
        return handler(request)


# 中间件 2：自定义错误处理
# 捕获工具失败并提供有用的回退消息
class ToolErrorMiddleware(AgentMiddleware):
    def wrap_tool_call(
        self,
        request: Any,
        handler: Callable[[Any], ToolMessage],
    ) -> ToolMessage:
        try:
            return handler(request)
        except Exception as e:
            tool_name = request.tool_call.get("name", "unknown")
            print(f"  [中间件] 工具 '{tool_name}' 失败：{e}")
            # 返回优雅的回退而不是崩溃
            return ToolMessage(
                content=f"我遇到一个错误：{e}。让我尝试另一种方法。",
                tool_call_id=request.tool_call.get("id", ""),
            )


# 使用两个中间件创建 agent
agent = create_agent(
    model,
    tools=[calculator, search],
    middleware=[DynamicModelMiddleware(), ToolErrorMiddleware()]
)
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "我如何添加请求日志中间件？"
> - "中间件可以在执行之前修改工具参数吗？"

### 预期输出

当你运行 `python 05-agents/code/04_agent_with_middleware.py`：

```
🔧 带中间件的 Agent 示例

测试 1：简单计算
────────────────────────────────────────────────────────────
👤 用户：25 * 8 等于多少？

  [中间件] 消息计数：1
  [中间件] ✓ 使用当前模型

🤖 Agent：25 乘以 8 等于 200。


测试 2：带错误处理的搜索
────────────────────────────────────────────────────────────
👤 用户：搜索关于错误处理的信息

  [中间件] 消息计数：1
  [中间件] ✓ 使用当前模型
  [中间件] ⚠️  工具 "search" 失败：搜索服务暂时不可用
  [中间件] 🔄 返回回退消息

🤖 Agent：我在使用搜索工具时遇到错误。让我尝试另一种方法来回答你关于错误处理的问题。

💡 中间件优势：
   • 动态模型选择 → 成本优化
   • 错误处理 → 优雅降级
   • 日志记录 → 易于调试
   • 灵活性 → 在不改变工具的情况下自定义行为

✅ 生产用例：
   • 对简单查询切换到更便宜的模型
   • 带有指数退避的自动重试
   • 用于监控的请求/响应日志记录
   • 用户上下文注入（认证、权限）
   • 速率限制和配额管理
```

### 中间件如何工作

**中间件流程**：
```mermaid
flowchart TD
    A[用户查询] --> B[中间件：动态模型选择]
    B -->|选择正确的模型| C[Agent 决策：使用哪个工具？]
    C --> D[中间件：错误处理]
    D -->|包装工具执行| E[工具执行]
    E -->|可能在此失败| F[中间件：错误处理]
    F -->|捕获错误，返回回退| G[Agent 响应]
```

**两种中间件类型**：

1. **wrap_model_call** - 拦截对模型的调用
   - 基于对话长度的动态模型选择
   - 请求日志记录和监控
   - 上下文注入（用户权限、会话数据）

2. **wrap_tool_call** - 拦截工具执行
   - 错误处理和重试
   - 工具结果转换
   - 工具执行前的权限检查

**生产优势**：
- ✅ **成本优化**：简单任务使用便宜的模型，复杂任务使用昂贵的
- ✅ **弹性**：优雅的错误处理防止 agent 崩溃
- ✅ **可观测性**：记录所有请求用于调试和监控
- ✅ **灵活性**：在不修改工具或 agent 核心逻辑的情况下添加行为

**何时使用中间件**：
- 需要可靠性的生产 agent
- 多租户应用（不同用户，不同权限）
- 成本敏感的应用
- 需要审计日志的系统

---

## 🔧 工具选择逻辑

Agent 使用工具**名称**和**描述**将查询与工具匹配：

| 用户查询 | 选择的工具 | 原因 |
|-----------|---------------|-----|
| "50 * 25 等于多少？" | calculator | 匹配"数学计算" |
| "东京的天气？" | get_weather | 匹配"城市的天气" |
| "告诉我关于 X" | search | 匹配"搜索信息" |

**更好工具选择的提示**：
1. 使用**描述性名称** - `get_weather` 而不是 `tool1`
2. 编写**清晰的描述** - 解释工具的作用
3. 文档化**参数** - 使用带 Args 部分的文档字符串
4. 保持**具体** - 更多细节帮助 LLM 正确选择

<img src="images/tool-selection-logic.png" alt="Agent 工具选择过程" width="800"/>

*Agent 基于查询和工具描述之间的语义匹配智能选择正确的工具。*

---

## 🎓 关键要点

- **Agent 做出自主决策** - 它们选择使用哪些工具以及何时使用
- **ReAct 模式是核心**：推理 → 行动 → 观察 → 重复直至解决
- **create_agent() 是生产就绪的** - 自动处理 ReAct 循环，内置错误处理
- **工具描述很重要** - 清晰的描述帮助 agent 选择正确的工具
- **中间件增加灵活性** - 用于日志记录、错误处理、动态模型选择的插件式行为
- **从简单开始，逐步扩展** - 从基础 agent 开始，为生产需求添加中间件

---

## 🗺️ 概念地图

本章教你 agent 如何使用 ReAct 模式进行自主推理：

```mermaid
graph TD
    A[用户查询] --> B[思考]
    B --> C{需要工具？}
    C -->|是| D[行动]
    D --> E[观察]
    E --> B
    C -->|否| F[答案]
```

*Agent 迭代（思考 → 行动 → 观察）直到解决问题。*

---

## 🏆 作业

准备好练习了吗？完成 [assignment.md](./assignment.md) 中的挑战！

作业包括：
1. **带 ReAct 循环的研究 Agent** - 从头构建一个使用 ReAct 模式回答问题的 agent
2. **多步规划 Agent**（附加题）- 构建一个具有多个专业工具并需要多步推理的 agent

---

## 📚 额外资源

- [LangChain Agents 文档](https://docs.langchain.com/oss/python/langchain/agents)
- [LangChain 中间件指南](https://docs.langchain.com/oss/python/langchain/middleware/custom) - 自定义中间件模式
- [ReAct 论文](https://arxiv.org/abs/2210.03629) - 关于推理 + 行动模式的原始研究
- [LangChain create_agent() API](https://docs.langchain.com/oss/python/releases/langchain-v1) - 官方 API 参考

**💡 想看手动 agent 实现？** 查看 [`samples/`](./samples/) 文件夹了解：
- **手动 ReAct 循环示例** - 在不使用 `create_agent()` 的情况下了解 agent 如何在底层工作
- **逐步 agent 模式** - 自定义循环逻辑和详细调试
- 这些对于在使用 `create_agent()` 之前理解基础知识非常有用

---

## 🚀 下一步

做得好！你已经学会了如何构建**自主 AI agent**，使用 ReAct 模式推理问题并决定使用哪些工具——无需硬编码逻辑或手动控制流程。

### 在 Agent 基础上构建

**你的 agent 可以选择和使用工具，但这些工具从哪里来？**

接下来，你将通过 Model Context Protocol（MCP）将 agent 连接到外部服务，使用嵌入和语义搜索从文档创建检索工具，最后构建 agent 智能搜索知识库的 agentic RAG 系统。

### 项目想法（目前为止）

使用你学到的知识，你可以构建：
- 🧮 **智能计算器** - 知道何时使用数学 vs 搜索工具的 agent
- 🌤️ **天气助手** - 协调多个数据源的 agent
- 📋 **任务协调器** - 管理多个工具完成复杂工作流的 agent
- 🔍 **研究助手** - 结合计算、搜索和分析工具的 agent

完成剩余章节后，你将添加外部服务集成（MCP）和文档搜索能力！

---

## 🐛 故障排除

构建 agent 时可能遇到的常见问题：

### "Agent 无限循环或达到最大迭代次数"

**原因**：Agent 没有停止条件或工具没有返回有用的结果

**修复方法**：
1. 检查你的停止条件：
```python
if not response.tool_calls or len(response.tool_calls) == 0:
    # Agent 已完成 - 不需要更多工具
    break
```

2. 降低 `max_iterations` 以便在开发期间快速失败：
```python
max_iterations = 3  # 从小的开始，需要时增加
```

3. 确保工具返回有意义的结果 - 模糊的输出会让 agent 感到困惑

### "工具未找到" 错误

**原因**：LLM 生成的工具名称与你定义的名称不匹配

**修复**：验证工具名称完全匹配：
```python
@tool
def calculator(expression: str) -> str:  # 名称必须完全匹配
    """执行数学计算。"""
    # ...
```

### Agent 做出错误的工具选择

**原因**：工具描述不够清晰

**修复**：使用具体的用例改进工具描述：
```python
# ❌ 模糊
"""执行计算"""

# ✅ 清晰
"""执行数学计算，如加法、乘法、百分比。
当你需要计算数字时使用此工具。"""
```

### Agent 重复使用同一个工具卡住

**原因**：工具没有为 agent 提供足够的信息来进展

**修复**：确保工具结果是描述性的：
```python
# ❌ 没有帮助
return "42"

# ✅ 描述性
return "计算结果是 42。这是 6 * 7 的答案。"
```

---

## 📦 依赖

确保你已安装所需的包：

```bash
pip install langchain langchain-openai python-dotenv
```

---

## 🗺️ 导航

[← 上一章：函数调用与工具](../04-function-calling-tools/README.md) | [返回主页](../README.md) | [下一章：模型上下文协议（MCP） →](../06-mcp/README.md)

---

## 💬 有问题或卡住了？

如果你遇到问题或对构建 AI 应用有任何疑问，请加入：

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Microsoft_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

如果你有产品反馈或在构建过程中遇到错误，请访问：

[![Microsoft Foundry 开发者论坛](https://img.shields.io/badge/GitHub-Microsoft_Foundry_开发者论坛-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)
