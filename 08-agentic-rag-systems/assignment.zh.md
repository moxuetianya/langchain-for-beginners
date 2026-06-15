# 作业：构建 Agentic RAG 系统

## 概述

练习构建现代 Agentic RAG 系统，其中 AI agent 智能地决定何时搜索文档 vs 根据一般知识回答，将检索与自主决策相结合。

## 前置条件

- 已完成本章内容 [README.md](./README.md)
- 运行了本章中的所有代码示例
- 理解 agentic RAG 架构
- 熟悉来自 [Agent 入门](../05-agents/README.md) 的 agent

---

## 挑战：个人知识库问答 📚

**目标**：在你自己的文档上构建一个 agentic RAG 系统，agent 决定何时搜索。

**任务**：

1. 在 `08-agentic-rag-systems/solution/` 文件夹中创建 `knowledge_base_rag.py`
2. 收集 5-10 个关于你熟悉的主题的文档：
   - 个人笔记
   - 你写的博客文章
   - 你创建的文档
   - 或使用关于某个爱好/兴趣的示例文本
3. 构建一个 agentic RAG 系统：
   - 加载并将文档分块存入向量存储
   - 为 agent 创建检索工具
   - 使用 `create_agent()` 构建自主 agent
   - Agent 决定何时搜索 vs 直接回答
4. 使用 5+ 个问题进行测试——混合一般知识和文档特定问题

**成功标准**：

- 成功加载文档
- Agent 不搜索就能回答一般问题
- Agent 对文档特定问题使用检索工具
- 通过智能决策提供准确的答案
- 优雅处理知识库中不存在的问题

**提示**：

```python
# 1. 导入所需模块
from langchain.agents import create_agent
from langchain_openai import AzureOpenAIEmbeddings, ChatOpenAI
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_core.documents import Document
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage
from dotenv import load_dotenv
import os

load_dotenv()

# 2. 创建 AzureOpenAIEmbeddings 和 ChatOpenAI 实例

# 3. 创建 Document 对象数组：
#    - 使用你自己的内容作为 page_content
#    - 添加元数据（标题、来源等）

# 4. 从文档创建 InMemoryVectorStore

# 5. 使用 @tool 装饰器创建检索工具：
#    - 定义搜索向量存储的函数
#    - 提供清晰的名称和描述
#    - 格式化结果并包含来源归属

@tool
def search_my_notes(query: str) -> str:
    """搜索我的个人知识库以获取信息。"""
    results = vector_store.similarity_search(query, k=3)
    return "\n\n".join(
        f"[{doc.metadata['title']}]：{doc.page_content}"
        for doc in results
    )

# 6. 使用 create_agent() 创建 agent：
#    - 传递模型和工具列表
#    - 添加 system_prompt 提供上下文
#    - Agent 将决定何时使用检索工具

agent = create_agent(
    model,
    tools=[search_my_notes],
    system_prompt="你是一个可以访问我的知识库的有用助手..."
)

# 7. 使用展示 agent 决策的问题进行测试：
#    - 一般知识（agent 直接回答）
#    - 文档特定（agent 搜索）
#    - 文档中没有的问题（agent 可能搜索但找不到）

response = agent.invoke({
    "messages": [HumanMessage(content="你的问题在这里")],
})
```

> [!TIP]
> **🤖 从 [GitHub Copilot](../docs/copilot.md) 获取帮助：** 如果你在完成此挑战时需要帮助，请在编辑器中打开此文件并使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent) 获取个性化的帮助和解释。

---

## 附加挑战：对话式 Agentic RAG 💬

**目标**：构建一个维护对话历史的 agentic RAG 系统。

**任务**：

1. 在 `08-agentic-rag-systems/solution/` 文件夹中创建 `conversational_rag.py`
2. 将 agentic RAG 与对话记忆结合起来
3. 允许引用先前上下文的追问问题：

   ```text
   用户："什么是 Python？"
   Agent："Python 是..."
   用户："它的主要优势是什么？" ← Agent 理解"它"指的是 Python
   ```

4. 实现对话历史管理
5. 添加交互式 CLI 进行多轮对话
6. 添加开始新对话的选项

**成功标准**：

- 在多轮对话中维护对话上下文
- Agent 正确处理追问问题
- Agent 基于对话历史决定何时搜索
- 清晰指示对话状态
- 重置对话的选项

**提示**：

```python
# 1. 如同挑战 1 创建检索工具

# 2. 使用 create_agent() 创建 agent

# 3. 初始化空的消息历史列表
conversation_history: list[HumanMessage | AIMessage] = []

# 4. 对于每个用户问题：
#    - 将新的 HumanMessage 添加到历史中
#    - 使用完整消息历史调用 agent
#    - 显示 agent 的响应
#    - 将 agent 的响应添加到历史中
#    - 继续对话循环

conversation_history.append(HumanMessage(content=user_input))

response = agent.invoke({
    "messages": list(conversation_history),
})

agent_message = response["messages"][-1]
conversation_history.append(AIMessage(content=agent_message.content))

# 5. 处理特殊命令：
#    - "exit" 或 "quit" 结束对话
#    - "reset" 清除历史并重新开始

# 6. Agent 将自主：
#    - 从对话历史中理解上下文
#    - 决定何时搜索文档
#    - 智能回答追问问题
```

---

## 提交清单

在完成本章之前：

- [ ] 挑战：个人知识库 agentic RAG 正常工作
- [ ] Agent 展示了智能决策（在需要时搜索，可能时直接回答）
- [ ] 附加题：对话式 agentic RAG 维护上下文（可选）

---

## 解决方案

解决方案可在 [`solution/`](./solution/) 文件夹中找到。请先尝试自己完成！

- [`knowledge_base_rag.py`](./solution/knowledge_base_rag.py) - 挑战解决方案
- [`conversational_rag.py`](./solution/conversational_rag.py) - 附加挑战解决方案

**注意**：提供的解决方案使用带有 `create_agent()` 的现代 agentic RAG 方法。与传统 RAG 模式的比较，请参阅 [`code/`](./code/) 文件夹中的代码示例。

**其他示例**：查看 [`samples/`](./samples/) 文件夹以获取更多示例，包括带引用的 agentic RAG、多源 agentic RAG 和混合搜索技术！

---

## 需要帮助？

- **Agentic RAG 基础**：回顾 `02_agentic_rag.py`
- **Agent 基础**：回顾 [Agent 入门](../05-agents/README.md)
- **检索工具**：查看 samples 中的 `citation_rag.py`
- **任何问题**：在 GitHub Copilot 中使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent)
- **仍然卡住**：加入我们的 [Discord 社区](https://aka.ms/foundry/discord)

---

## 下一步

恭喜！你已经完成了 LangChain 入门课程！🎉

你现在知道如何：

- ✅ 使用提示和消息数组与 LLM 交互
- ✅ 管理对话历史和状态
- ✅ 使用函数调用创建和使用工具
- ✅ 构建做出决策的自主 agent
- ✅ 处理文档并执行语义搜索
- ✅ 构建智能检索信息的 agentic RAG 系统

### 继续学习

- 探索 [LangChain Python 文档](https://python.langchain.com/)
- 构建你自己的 agentic 应用
- 尝试不同的向量存储（Pinecone、Chroma、Weaviate）
- 尝试扩展 agent 模式和多 agent 系统
- 集成 MCP 服务器以获得扩展能力
- 将你的 agent 部署到生产环境

---

构建 agentic RAG 系统做得很棒！🎉

继续构建和探索！
