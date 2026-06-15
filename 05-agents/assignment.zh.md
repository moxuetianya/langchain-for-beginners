# 作业：使用 Agent 与 ReAct 模式

## 概述

练习构建使用 ReAct 模式的自主 AI agent，实现迭代直至解决问题的 agent 循环，并创建 agent 决定使用哪些工具以及何时使用的多工具系统。

## 前置条件

- 已完成本章内容 [README.md](./README.md)
- 运行了本章中的所有代码示例
- 理解 ReAct 模式和 agent 循环
- 完成了函数调用与工具章节

---

## 挑战：研究 Agent 🔍

**目标**：使用 `create_agent()` 构建一个回答需要网页搜索和计算的问题的 agent。

**任务**：
1. 在 `05-agents/solution/` 文件夹中创建 `research_agent.py`
2. 创建两个工具：
   - **搜索工具**：模拟网页搜索（对常见查询返回预定义结果）
   - **计算器工具**：执行数学计算
3. 使用 `create_agent()` 和两个工具构建 agent
4. 使用需要多步的查询进行测试
5. 显示清晰的输出，展示 agent 使用了哪些工具

**示例查询**：
- "东京的人口乘以 2 是多少？"
  - 第 1 步：搜索东京人口
  - 第 2 步：计算人口 * 2
  - 第 3 步：提供答案
- "搜索法国的首都并告诉我其名称中有多少个字母"
  - 第 1 步：搜索法国首都
  - 第 2 步：计算 "Paris" 中的字母数
  - 第 3 步：提供答案

**成功标准**：
- Agent 使用 `create_agent()`（推荐的 LangChain 方法）
- 两个工具都正确定义并有清晰的描述
- Agent 自主决定对每个查询使用哪个工具
- Agent 正确处理需要使用两个工具的多步查询
- 清晰的控制台输出显示使用了哪些工具
- Agent 提供准确的最终答案

**提示**：
```python
# 1. 导入所需模块
import os
from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain_core.messages import AIMessage, HumanMessage
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field

# 2. 使用 @tool 装饰器定义搜索工具：
#    示例搜索数据供你开始：
#    {
#      "population of tokyo": "东京人口约为 1400 万……",
#      "capital of france": "法国的首都是巴黎。",
#      "capital of japan": "日本的首都是东京。",
#      "population of new york": "纽约市人口约为 830 万。",
#      # 添加更多……
#    }
#
#    实现提示：
#    - 创建一个包含搜索结果的字典
#    - 将查询转换为小写
#    - 遍历条目并检查查询是否包含键或键是否包含查询
#    - 返回匹配结果或"未找到结果"
#
#    使用 Pydantic BaseModel 作为 args_schema，包含：
#    - query: str = Field(description="搜索查询……")

# 3. 使用 @tool 装饰器定义计算器工具：
#    - 使用 Python 的 eval() 和受限内置函数进行安全的表达式求值
#    - 示例：eval(expression, {"__builtins__": {}}, {"abs": abs, ...})
#    - 将结果作为字符串返回
#    - 使用 try/except 处理错误
#
#    Schema 应包含：
#    - expression: str = Field(description="数学表达式……")

# 4. 使用你的环境变量创建 ChatOpenAI 模型

# 5. 使用 create_agent() 创建 agent：
#    agent = create_agent(model, tools=[search_tool, calculator_tool])

# 6. 在循环中使用多步查询进行测试：
#    queries = ["东京的人口乘以 2 是多少？", ...]
#    for query in queries:
#        response = agent.invoke({"messages": [HumanMessage(content=query)]})
#        last_message = response["messages"][-1]
#        print(last_message.content)

# 7. 可选：显示使用了哪些工具：
#    tool_calls = []
#    for msg in response["messages"]:
#        if isinstance(msg, AIMessage) and msg.tool_calls:
#            tool_calls.extend([tc["name"] for tc in msg.tool_calls])
#    print(f"使用的工具：{', '.join(set(tool_calls))}")
```

**预期行为**：
- 查询："东京的人口乘以 2 是多少？"
- Agent 自动：
  1. 使用搜索工具查找东京人口（约 1400 万）
  2. 使用计算器工具乘以 2
  3. 返回"东京的人口乘以 2 是 2800 万。"

**提示**：
- 按照章节中示例 1 和示例 2 的模式
- 使用 create_agent() - 它自动处理 ReAct 循环
- 专注于创建描述良好的工具，以便 agent 知道何时使用它们
- Agent 将迭代使用工具，直到它有足够的信息来回答

> [!TIP]
> **🤖 从 [GitHub Copilot](../docs/copilot.md) 获取帮助：** 如果你在完成此挑战时需要帮助，请在编辑器中打开此文件并使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent) 获取个性化的帮助和解释。

---

## 附加挑战：多步规划 Agent 🎯

**目标**：使用 `create_agent()` 构建一个具有多个专业工具的 agent，需要多步推理来解决复杂查询。

**任务**：
1. 创建 `planning_agent.py`
2. 创建四个专业工具：
   - **搜索工具**：查找事实信息
   - **计算器工具**：执行计算
   - **单位转换器工具**：在不同单位之间转换（英里/公里、USD/EUR 等）
   - **比较工具**：比较两个值并确定哪个更大/更小
3. 使用 `create_agent()` 和所有四个工具创建 agent
4. 添加有用的控制台输出，显示：
   - 使用了哪些工具
   - 结束时显示总工具调用次数的摘要
5. 使用复杂的多步查询进行测试

**复杂查询示例**：
- "伦敦到巴黎的距离是多少英里，是否超过或少于 500 英里？"
  - 第 1 步：搜索距离（获得：约 343 公里）
  - 第 2 步：将公里转换为英里（获得：约 213 英里）
  - 第 3 步：与 500 英里比较（获得：少于）
  - 第 4 步：用完整信息回答

- "查找纽约和东京的人口，计算差异，并以百万为单位告诉我结果"
  - 第 1 步：搜索纽约人口
  - 第 2 步：搜索东京人口
  - 第 3 步：计算差异
  - 第 4 步：转换为百万单位
  - 第 5 步：回答

**成功标准**：
- 所有四个工具都正确定义并有清晰的描述
- Agent 使用 `create_agent()` 处理多工具选择
- Agent 自主按顺序使用多个工具
- 处理需要 3+ 次工具调用的查询
- 清晰的输出显示使用了哪些工具
- 摘要显示总工具使用情况

**提示**：
```python
# 1. 导入所需模块
import os
from typing import Literal
from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain_core.messages import AIMessage, HumanMessage
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field

# 2. 定义四个专业工具：

# 搜索工具（重用挑战 1）
# 计算器工具（重用挑战 1）

# 单位转换器工具 - 示例转换数据：
#    conversions = {
#      "km": {"miles": {"rate": 0.621371, "unit": "英里"}},
#      "miles": {"km": {"rate": 1.60934, "unit": "公里"}},
#      "usd": {"eur": {"rate": 0.92, "unit": "EUR"}},
#      "eur": {"usd": {"rate": 1.09, "unit": "USD"}},
#    }
#
#    Schema 需要：value（float）、from_unit（str）、to_unit（str）

# 比较工具 - 处理操作：
#    "less" -> 检查 value1 < value2
#    "greater" -> 检查 value1 > value2
#    "equal" -> 检查 value1 == value2
#    "difference" -> 返回 abs(value1 - value2)
#
#    Schema 需要：value1（float）、value2（float）、operation（Literal 枚举）

# 3. 创建 ChatOpenAI 模型

# 4. 使用 create_agent() 创建 agent：
#    传递模型和所有四个工具

# 5. 在循环中使用复杂查询进行测试并显示结果

# 6. 显示使用了哪些工具：
#    过滤 messages 中的 AIMessage 和 tool_calls
#    提取工具名称并显示唯一工具 + 总计数
```

**附加功能**（可选）：
- 添加详细的控制台输出显示每次工具调用
- Agent 完成后显示所有使用工具的摘要
- 跟踪并显示总执行时间
- 添加工具失败的错误处理

**示例输出**：
```
🤖 规划 Agent：多步查询

查询："从伦敦到巴黎的距离是多少英里，是否超过或少于 500 英里？"

🤖 Agent：从伦敦到巴黎的距离约为 213 英里，少于 500 英里。

─────────────────────────────────────────────
📊 Agent 摘要：
   • 使用的工具：search, unit_converter, comparison_tool
   • 总工具调用次数：3
   • 查询成功解决！
```

**注意**：Agent 内部处理 ReAct 循环，因此除非添加自定义日志记录，否则你不会看到单独的迭代。

---

## 提交清单

在继续之前，请确保已完成：

- [ ] 挑战：带 ReAct 循环的研究 agent
- [ ] 附加题：多步规划 agent（可选）

---

## 解决方案

所有挑战的解决方案都可在 [`solution/`](./solution/) 文件夹中找到。请先尝试独立完成挑战！

---

## 需要帮助？

- **create_agent() 基础**：查看 [`code/01_create_agent_basic.py`](./code/01_create_agent_basic.py) 中的示例 1
- **多工具 agent**：查看 [`code/02_create_agent_multi_tool.py`](./code/02_create_agent_multi_tool.py) 中的示例 2
- **ReAct 模式**：重新阅读 README 中的 [ReAct 部分](./README.md#🧠-react-模式)
- **手动 agent 循环**：查看 [`samples/`](./samples/) 文件夹中的手动循环实现
- **任何问题**：在 GitHub Copilot 中使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent)
- **仍然卡住**：加入我们的 [Discord 社区](https://aka.ms/foundry/discord)

---

## 下一步是什么？

既然你可以构建自主 agent，你已经准备好将它们连接到外部服务！

**[模型上下文协议（MCP）](../06-mcp/README.md)**

在下一章中，你将学习如何使用 MCP 将你的 agent 连接到外部工具提供商，而无需编写自定义集成。之后，你将添加文档搜索和检索能力！

做得很好！🚀
