# 作业：函数调用与工具

## 概述

练习使用 Pydantic schema 创建类型安全的工具，实现完整的工具执行模式，并构建扩展 AI 能力的多工具系统。

## 前置条件

- 已完成本章内容 [README.md](./README.md)
- 运行了本章中的所有代码示例
- 理解工具的创建、绑定和执行
- 完成了提示、消息与输出章节

---

## 挑战：带完整执行循环的天气工具 ⛅

**目标**：构建天气工具并实现完整的三步执行模式（生成 → 执行 → 响应）。

**任务**：
1. 在 `04-function-calling-tools/solution/` 文件夹中创建 `weather_tool.py`
2. 使用 Pydantic schema 构建天气工具，接受：
   - `city`（字符串，必需）- 城市名称
   - `units`（Literal["celsius", "fahrenheit"]，可选，默认："fahrenheit"）- 温度单位
3. 实现工具返回至少 5 个城市的模拟天气数据
4. 实现完整的三步执行模式：
   - **步骤 1**：从 LLM 获取工具调用
   - **步骤 2**：执行工具
   - **步骤 3**：将结果发送回 LLM 以生成最终响应
5. 使用不同城市和单位进行多次查询测试

**示例查询**：
- "东京的天气怎么样？"
- "告诉我巴黎的摄氏温度"
- "伦敦在下雨吗？"

**成功标准**：
- 工具使用正确的 Pydantic schema 和 `Field(description=...)` 定义参数
- 处理摄氏和华氏两种单位
- 实现工具执行的全部 3 个步骤
- LLM 基于工具结果生成自然语言响应
- 清晰的控制台输出显示每个步骤

**提示**：
```python
# 1. 导入所需模块
import os
from typing import Literal, Optional
from dotenv import load_dotenv
from langchain_core.messages import AIMessage, HumanMessage, ToolMessage
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field

# 2. 使用 Pydantic BaseModel 创建输入 schema
#    - city: str with Field(description="...")
#    - units: Optional[Literal["celsius", "fahrenheit"]] 带默认值

# 3. 使用 @tool 装饰器创建天气工具：
#    - 使用 args_schema 参数指定 Pydantic 模型
#    - 实现返回模拟天气数据的函数
#    - 添加详细的文档字符串作为工具描述

# 4. 使用 model.bind_tools() 将工具绑定到模型

# 5. 实现三步执行模式：
#    步骤 1：使用用户查询调用模型，检查 tool_calls
#    步骤 2：使用 tool.invoke(tool_call["args"]) 执行工具
#    步骤 3：创建包含 HumanMessage、AIMessage 和 ToolMessage 的消息列表
#            然后再次调用模型以获得最终的自然语言响应
```

> [!TIP]
> **🤖 从 [GitHub Copilot](../docs/copilot.md) 获取帮助：** 如果你在完成此挑战时需要帮助，请在编辑器中打开此文件并使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent) 获取个性化的帮助和解释。

---

## 附加挑战：多工具旅行助手 🌍

**目标**：构建一个多工具系统，LLM 自动为旅行相关查询选择合适的工具。

**任务**：
1. 创建 `travel_assistant.py`
2. 构建三个专业工具：
   - **货币转换器**：在不同货币之间转换金额（USD、EUR、GBP、JPY）
   - **距离计算器**：计算两个城市之间的英里或公里距离
   - **时区工具**：获取城市的当前时间并计算时差
3. 每个工具应具有：
   - 清晰、描述性的名称
   - 详细解释何时使用它的文档字符串
   - 带有参数描述的正确 Pydantic schema
4. 将所有三个工具绑定到模型
5. 使用需要不同工具的查询进行测试：
   - "将 100 USD 转换为 EUR"
   - "纽约和伦敦之间的距离是多少？"
   - "东京现在几点？"
   - "如果西雅图是下午 3 点，巴黎是几点？"

**成功标准**：
- 所有三个工具都正常工作
- LLM 自动为每个查询选择正确的工具
- 工具描述足够清晰以指导 LLM 的选择
- 返回准确的模拟结果
- 处理边缘情况（无效货币、未知城市）

**提示**：
```python
# 1. 导入所需模块
import os
from typing import Literal, Optional
from dotenv import load_dotenv
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field

# 2. 为每个工具创建 Pydantic 输入 schema

# 3. 使用 @tool 装饰器创建三个工具：
#    货币转换器 - 带 amount、from_currency、to_currency 参数
#    距离计算器 - 带 from_city、to_city、units 参数
#    时区工具 - 带 city 参数
#    确保每个都有：
#    - 清晰、描述性的文档字符串
#    - 对参数使用 Field(description="...") 的正确 Pydantic schema
#    - 返回适当数据的模拟实现

# 4. 使用 model.bind_tools([...]) 将所有三个工具绑定到模型

# 5. 使用不同的查询进行测试，观察 LLM 选择了哪个工具

# 6. 创建 tools_map 字典，通过名称查找工具函数
#    使用：tool_fn.invoke(tool_call["args"]) 执行
```

**附加功能**（可选）：
添加返回有用错误消息的错误处理，当：
- 提供无效货币代码
- 未知城市名称
- 无效输入格式

**示例输出**：
```
查询："将 50 EUR 转换为 JPY"
→ LLM 选择：currency_converter
→ 参数：{ "amount": 50, "from": "EUR", "to": "JPY" }
→ 结果："50 EUR 约等于 8,100 JPY"

查询："从巴黎到罗马的距离是多少？"
→ LLM 选择：distance_calculator
→ 参数：{ "from": "Paris", "to": "Rome", "units": "kilometers" }
→ 结果："从巴黎到罗马的距离约为 1,430 公里"
```

---

## 提交清单

在继续之前，请确保已完成：

- [ ] 挑战：带完整三步执行的天气工具
- [ ] 附加题：多工具旅行助手（可选）

---

## 解决方案

所有挑战的解决方案都可在 [`solution/`](./solution/) 文件夹中找到。请先尝试独立完成挑战！

---

## 需要帮助？

- **工具创建**：查看 [`code/01_simple_tool.py`](./code/01_simple_tool.py) 中的示例 1
- **执行模式**：查看 [`code/03_tool_execution.py`](./code/03_tool_execution.py) 中的示例 3
- **多个工具**：查看 [`code/04_multiple_tools.py`](./code/04_multiple_tools.py) 中的示例 4
- **Pydantic schema**：查看 README 中的 [Pydantic 部分](./README.md#🛠️-使用-tool-装饰器创建工具)
- **任何问题**：在 GitHub Copilot 中使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent)
- **仍然卡住**：加入我们的 [Discord 社区](https://aka.ms/foundry/discord)

---

## 下一步

完成这些挑战后，你已准备好学习：

**[Agent 入门](../05-agents/README.md)**

掌握函数调用和工具方面做得好！🚀
