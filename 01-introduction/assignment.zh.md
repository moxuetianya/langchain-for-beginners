# 作业：LangChain 入门

## 概述

现在你已经学习了 LangChain 的基础知识，是时候练习了！这些挑战将帮助你巩固关于模型、消息和首次 LLM 调用所学的内容。

## 前置条件

- 已完成 [课程设置](../00-course-setup/README.md)
- 阅读并学习了本章内容 [README.md](./README.md)
- 运行了本课程中的所有代码示例

---

## 挑战：系统提示实验 🎭

**目标**：了解系统消息如何影响 AI 行为。

**任务**：
1. 创建一个名为 `personality_test.py` 的文件
2. 使用三种不同的系统提示测试同一个问题：
   - 海盗个性
   - 专业商业分析师
   - 面向儿童的友好教师
3. 并排显示所有三种响应

**示例系统提示**：
- 海盗：`"你是一个海盗。用海盗语言回答所有问题，使用 'Arrr！' 和航海术语。"`
- 分析师：`"你是一个专业的商业分析师。给出精确、数据驱动的答案。"`
- 教师：`"你是一位友好的老师，向 8 岁儿童解释概念。"`

**测试问题**："什么是人工智能？"

**成功标准**：
- 相同的问题获得三种非常不同的响应风格
- 你理解 SystemMessage 如何塑造 AI 的个性

**提示**：
```python
# 1. 导入所需模块
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage
from dotenv import load_dotenv

# 2. 加载环境变量
load_dotenv()

# 3. 创建 ChatOpenAI 模型（对所有个性重用）

# 4. 定义包含名称和系统提示的个性列表

# 5. 定义要测试的问题

# 6. 遍历每个个性：
#    - 使用 SystemMessage 和 HumanMessage 创建消息列表
#    - 使用消息调用模型
#    - 显示带有个性名称的响应
```

> [!TIP]
> **🤖 从 [GitHub Copilot](../docs/copilot.md) 获取帮助：** 如果你在完成此挑战时需要帮助，请在编辑器中打开此文件并使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent) 获取个性化的帮助和解释。

---

## 附加挑战：模型性能比较 🔬

**目标**：在同一任务上比较多个模型。

**任务**：
1. 创建一个名为 `model_performance.py` 的文件
2. 测试 GitHub Models 上至少 2 个可用模型：
   - `gpt-5`
   - `gpt-5-mini`
3. 对于每个模型，测量：
   - 响应时间
   - 响应长度（字符数）
   - 响应质量（你的主观评估）
4. 创建一个显示结果的简单表格

**测试问题**："解释机器学习和深度学习之间的区别。"

**预期输出**：
```
📊 模型性能比较
─────────────────────────────────────────────
模型            | 时间    | 长度   | 质量
─────────────────────────────────────────────
gpt-5-mini    | 567ms   | 234字符 | ⭐⭐⭐⭐
gpt-5         | 1234ms  | 456字符 | ⭐⭐⭐⭐⭐
```

**成功标准**：
- 脚本比较至少 2 个模型
- 结果以清晰的格式显示
- 你可以解释对于不同用例你会选择哪个模型

**提示**：
```python
# 1. 导入所需模块
import time
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

# 2. 加载环境变量
load_dotenv()

# 3. 定义问题和模型列表
question = "解释机器学习和深度学习之间的区别。"

models = [
    {"name": "gpt-5", "description": "能力最强"},
    {"name": "gpt-5-mini", "description": "快速高效"},
]

# 4. 创建测试每个模型的函数：
#    - 接受 model_name 作为参数
#    - 使用该模型创建 ChatOpenAI 实例
#    - 使用 time.time() 测量开始时间
#    - 使用问题调用模型
#    - 测量结束时间并计算持续时间
#    - 返回包含名称、时间、长度和响应的字典

# 5. 遍历模型列表：
#    - 为每个模型调用 test_model()
#    - 在格式化表格中显示结果
#    - 使用 .ljust() 实现一致的列宽
```

---

## 提交清单

在继续之前，请确保已完成：

- [ ] 挑战：系统提示实验显示个性差异
- [ ] 附加题：模型比较显示结果（可选）

---

## 解决方案

所有挑战的解决方案都可在 [`solution/`](./solution/) 文件夹中找到。在查看解决方案之前，请先尝试独立完成挑战！

**其他示例**：查看 [`samples/`](./samples/) 文件夹以获取更多示例解决方案，展示其他有用的概念！

---

## 需要帮助？

- **代码卡住了**：查看 [`code/`](./code/) 中的示例
- **错误消息**：查看 [课程设置](../00-course-setup/README.md) 故障排除
- **概念不清楚**：重新阅读并学习本章 [README.md](./README.md)
- **任何问题**：在 GitHub Copilot 中使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent)
- **仍然卡住**：加入我们的 [Discord 社区](https://aka.ms/foundry/discord)

---

## 下一步

完成这些挑战后，你已准备好学习：

**[第 2 章：聊天模型与基本交互 →](../02-chat-models/README.md)**

做得很好！你已经迈出了 LangChain 的第一步！🎉
