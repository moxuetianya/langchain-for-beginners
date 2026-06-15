# 作业：提示、消息与结构化输出

## 概述

练习使用模板、少样本学习和结构化输出技术创建可重用、可维护的提示。本次作业侧重于**模板和结构化输出**（本章的第二和第三部分）。

## 前置条件

- 已完成本章内容 [README.md](./README.md)
- 运行了本章中的所有代码示例（包括结构化输出示例）
- 理解模板语法和组合

---

## 挑战：少样本格式教师 🎓

**目标**：使用少样本提示教 AI 自定义输出格式。

**任务**：
1. 创建 `format_teacher.py`
2. 教 AI 将产品描述转换为特定的 JSON 格式：
   ```json
   {
     "name": "产品名称",
     "price": "$XX.XX",
     "category": "类别",
     "highlight": "关键特性"
   }
   ```
3. 提供 3-4 个示例转换
4. 用新的产品描述进行测试
5. 解析并验证 JSON 输出

**教学示例**（将其作为少样本示例提供）：
- 输入："Premium wireless headphones with noise cancellation, $199"
- 输入："Organic cotton t-shirt in blue, comfortable fit, $29.99"
- 输入："Gaming laptop with RTX 4070, 32GB RAM, $1,499"

**成功标准**：
- AI 持续输出有效的 JSON
- 格式与你的示例匹配
- 适用于各种产品描述

**提示**：
```python
# 1. 导入所需模块
import json
import os
from dotenv import load_dotenv
from langchain_core.prompts import ChatPromptTemplate, FewShotChatMessagePromptTemplate
from langchain_openai import ChatOpenAI

# 2. 加载环境变量并使用 temperature 0 创建模型

# 3. 定义包含输入/输出对的教学示例列表
#    - 每个示例应展示产品描述作为输入
#    - 以及相应的 JSON 格式作为输出（使用 json.dumps 格式化）

# 4. 使用 ChatPromptTemplate.from_messages 创建示例模板
#    包含 ("human", "{input}") 和 ("ai", "{output}")

# 5. 使用你的示例创建 FewShotChatMessagePromptTemplate

# 6. 构建包含少样本模板的最终提示

# 7. 用新的产品描述进行测试，并使用 json.loads() 解析 JSON 输出
```

> [!TIP]
> **🤖 从 [GitHub Copilot](../docs/copilot.md) 获取帮助：** 如果你在完成此挑战时需要帮助，请在编辑器中打开此文件并使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent) 获取个性化的帮助和解释。

---

## 附加挑战：使用结构化输出的产品数据提取器 🏷️

**目标**：构建一个将产品信息提取为经过验证的类型化数据结构的系统。

**任务**：
1. 创建 `product_extractor.py`
2. 定义一个用于产品信息的 Pydantic 模型：
   ```python
   class Product(BaseModel):
       name: str
       price: float
       category: Literal["电子产品", "服装", "食品", "书籍", "家居"]
       in_stock: bool
       rating: float  # 1-5
       features: list[str]
   ```
3. 使用 `with_structured_output()` 提取产品数据
4. 用各种格式的产品描述进行测试：
   - 正式产品列表
   - 随意的市场描述
   - 混合内容（评论 + 规格）
5. 验证所有输出符合你的 schema
6. 处理边缘情况（缺失信息）

**示例输入**：
- "MacBook Pro 16 英寸，配备 M3 芯片，$2,499。目前有库存。用户评分 4.8/5。特性：Liquid Retina 显示屏、18 小时电池续航、1TB SSD"
- "舒适羊毛毛衣，蓝色，中号。$89，现在有货！顾客喜欢它 - 4.5 星。可手洗，爱尔兰制造"
- "《了不起的盖茨比》，作者 F. Scott Fitzgerald。经典小说，平装版，$12.99。有库存。评分 4.9 星。180 页，出版于 1925 年"

**成功标准**：
- 所有输出都是正确类型的
- Schema 验证正常工作
- 处理各种输入格式
- 正确分类产品
- 优雅处理缺失数据

**提示**：
```python
# 1. 导入所需模块
import os
from typing import Literal
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from pydantic import BaseModel, Field

# 2. 加载环境变量并创建 ChatOpenAI 模型

# 3. 定义包含所有必需字段的 Pydantic 模型：
#    - name: str with Field(description="...")
#    - price: float
#    - category: Literal["电子产品", "服装", "食品", "书籍", "家居"]
#    - in_stock: bool
#    - rating: float with Field(ge=1, le=5)
#    - features: list[str]
#    使用 Field(description="...") 为每个字段添加描述

# 4. 使用 model.with_structured_output(Product) 创建结构化输出模型

# 5. 创建要求提取产品信息的提示模板

# 6. 通过管道 template | structured_model 创建链

# 7. 用各种产品描述进行测试，并处理边缘情况
#    使用 result.name、result.price 等访问字段
#    使用 result.model_dump_json(indent=2) 格式化 JSON 输出
```

---

## 提交清单

在继续之前，请确保已完成：

- [ ] 挑战：带 JSON 输出的少样本格式教师
- [ ] 附加题：带结构化输出的产品数据提取器（可选）

---

## 解决方案

所有挑战的解决方案都可在 [`solution/`](./solution/) 文件夹中找到。请先尝试独立完成挑战！

**其他示例**：查看 [`samples/`](./samples/) 文件夹以获取更多示例，包括邮件生成、翻译系统、动态提示构建器和模板库！

> **💡 注意**：本次作业侧重于模板（本章的第二部分）。对于基于消息的模式（第一部分），请在课程后面练习构建 agent！

---

## 需要帮助？

- **模板语法**：查看 [`code/`](./code/) 中的示例
- **少样本问题**：查看示例 5（[`code/05_few_shot.py`](./code/05_few_shot.py)）
- **组合**：查看示例 6（[`code/06_composition.py`](./code/06_composition.py)）
- **任何问题**：在 GitHub Copilot 中使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent)
- **仍然卡住**：加入我们的 [Discord 社区](https://aka.ms/foundry/discord)

---

## 下一步

完成这些挑战后，你已准备好学习：

**[函数调用与工具](../04-function-calling-tools/README.md)**

进步非常出色！你正在掌握提示工程！🚀
