# 构建 Agentic RAG 系统

在本章中，你将学习构建 **Agentic RAG** 系统——AI agent 智能地决定何时以及如何搜索文档来回答问题。与无论是否需要都始终搜索的传统 RAG 不同，agentic RAG 赋予你的 AI 自主权来确定是否需要检索——在具备知识时直接回答，或在需要额外上下文时搜索文档。

你将结合所学的一切来构建智能问答系统，从自定义知识库提供准确、有来源的答案。你将继续使用：

- 来自 [函数调用与工具](../04-function-calling-tools/README.md) 的工具
- 来自 [Agent 入门](../05-agents/README.md) 的 agent
- 来自 [文档、嵌入与语义搜索](../07-documents-embeddings-semantic-search/README.md) 的文档检索

## 前置条件

- 已完成 [函数调用与工具](../04-function-calling-tools/README.md)
- 已完成 [Agent 入门](../05-agents/README.md)
- 已完成 [文档、嵌入与语义搜索](../07-documents-embeddings-semantic-search/README.md)

## 🎯 学习目标

学完本章后，你将能够：

- ✅ 理解 Agentic RAG 与传统 RAG 之间的区别
- ✅ 构建决定何时搜索 vs 直接回答的 agent
- ✅ 从向量存储创建检索工具
- ✅ 通过 agent 决策实现智能文档搜索
- ✅ 在 agentic 系统中处理上下文和引用
- ✅ 应用决策框架（RAG vs 提示工程）

---

## 📖 聪明学生类比

**想象三种参加考试的学生类型：**

**闭卷考试（标准 LLM）**：

- ❌ 学生仅依赖记忆的知识
- ❌ 无法查找具体事实
- ❌ 可能自信地给出错误答案
- ❌ 知识截止（在训练时停止学习）

**无策略的开卷考试（传统 RAG）**：

- ✅ 学生可以在考试中参考教科书
- ❌ 对每个问题都搜索教科书，即使是"2+2 等于多少？"
- ❌ 在已知答案的情况下浪费时间搜索
- ✅ 更准确，可以引用来源
- ❌ 由于不必要的搜索，更慢且更昂贵

**聪明的开卷考试（Agentic RAG）**：

- ✅ 学生可以在考试中参考教科书
- ✅ **决定**何时查找资料 vs 凭知识回答
- ✅ "2+2 等于多少？" → 直接回答（不需要搜索）
- ✅ "我们公司 Q3 收入是多少？" → 搜索文档
- ✅ 简单问题快速，复杂问题全面
- ✅ 更准确，需要时可以引用来源

**这就是 Agentic RAG 的力量！** agent 对何时需要检索做出智能决策。

<img src="images/smart-student-analogy.png" alt="聪明学生类比" width="800"/>

*聪明学生类比：闭卷只依赖记忆，传统 RAG 搜索一切，Agentic RAG 智能决定何时搜索。*

---

## 🤖 Agentic RAG vs 传统 RAG

### 关键区别

**传统 RAG**：

```
用户问题 → 始终搜索 → 检索文档 → 生成答案
```

每个问题都触发搜索，即使 agent 已经知道答案。

**Agentic RAG**：

```
用户问题 → Agent 决定 → [需要时搜索] → 生成答案
```

Agent 使用推理来确定是否需要检索。

<img src="images/traditional-vs-agentic-rag.png" alt="传统 RAG vs Agentic RAG 比较" width="800"/>

*传统 RAG 始终搜索，而 Agentic RAG 智能决定何时需要搜索。*

### 示例：实际差异

**"2 + 2 等于多少？"**

- 传统 RAG：搜索向量存储，检索不相关的文档，回答"4"（浪费的搜索）
- Agentic RAG：立即回答"4"（不需要搜索）

**"我们公司 2024 年 Q3 收入是多少？"**

- 传统 RAG：搜索向量存储，检索财务文档，回答"120 万美元"
- Agentic RAG：搜索文档，回答"根据 Q3 财务报告，为 120 万美元"

### Agentic RAG 的优势

| 优势 | 传统 RAG | Agentic RAG |
|---------|-----------------|-------------|
| **效率** | 每次都搜索 | 仅在需要时搜索 |
| **速度** | 简单问题慢 | 简单问题快，复杂问题全面 |
| **成本** | 每次查询都有嵌入 + 搜索成本 | 成本更低——仅在必要时搜索 |
| **智能性** | 僵化、可预测 | 自适应、做出决策 |
| **复杂度** | 简单管道 | 需要 agent 循环 |

### 何时使用每种方法

**使用传统 RAG 当**：

- 每个问题都需要搜索你的文档
- 示例："在我们的法律数据库中搜索关于 X 的案例"
- 你想要可预测的简单行为

**使用 Agentic RAG 当**：

- 问题混合了一般知识和自定义数据
- 示例："法国的首都是什么，我们巴黎办公室的地址是什么？"
  - Agent 从一般知识回答首都（巴黎）
  - Agent 搜索文档获取办公室地址
- 你想要最佳性能和成本

**对于大多数应用，Agentic RAG 是更好的选择**，因为它结合了灵活性和效率。

---

## 🏗️ Agentic RAG 架构

<img src="images/agentic-rag-architecture.png" alt="Agentic RAG 架构" width="800"/>

*Agentic RAG 架构：Agent 决定是检索文档还是直接回答，然后在需要时生成带有引用的响应。*

**关键组件**：

1. **Agent**：决定何时搜索
2. **检索工具**：在需要时搜索向量存储
3. **向量存储**：包含你的文档嵌入
4. **智能决策**：Agent 决定搜索 vs 直接回答

### 何时使用 RAG vs 提示工程

**决策树：**

1. 容易放入提示中？→ **提示工程**
2. 大型知识库不适合提示？→ **RAG**
3. 频繁更新？→ **RAG**
4. 需要来源引用？→ **RAG**

<img src="images/rag-vs-prompt-engineering.png" alt="RAG vs 提示工程决策树" width="800"/>

*选择提示工程（小型、静态数据）和 RAG（大型、动态知识库带引用）的决策树。*

**提示工程**：小型数据、静态内容（例如，包含 20 个问题的 FAQ 机器人）。简单、快速、无需基础设施。

**RAG**：大型知识库、频繁更新、需要引用（例如，包含 10,000 份手册的客户支持）。可扩展、最新、提供来源归属。

---

## 💻 构建你的第一个 RAG 系统

在构建 RAG 系统之前，让我们确保 RAG 是正确的选择！让我们看看决策框架的实际应用。

### 示例 1：选择正确的方法（RAG vs 替代方案）

此示例演示了我们刚学到的决策框架，并排比较提示工程和 RAG 以理解每种方法何时合理。

**你将用到的关键代码：**

```python
# 将向量存储包装为 agent 的检索工具
@tool
def search_docs(query: str) -> str:
    """搜索公司文档以获取技术信息..."""  # Agent 通过此描述决定何时调用
    results = vector_store.similarity_search(query, k=2)  # 搜索前 2 个匹配
    return "\n\n".join([f"[{doc.metadata['source']}]：{doc.page_content}" for doc in results])

# 使用检索工具创建 agent - agent 决定何时使用它
agent = create_agent(model, tools=[search_docs], system_prompt="...")
```

**代码**：[`code/01_when_to_use_rag.py`](./code/01_when_to_use_rag.py)  
**运行**：`python 08-agentic-rag-systems/code/01_when_to_use_rag.py`

此演示展示了两个真实场景：

1. **场景 1：小型 FAQ 机器人** → 使用**提示工程**（5 个问答适合放入提示中）
2. **场景 2：大型文档机器人** → 使用 **Agentic RAG**（数千个文档，agent 决定何时搜索）

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "agent 的决策如何提高 agentic RAG 的效率？"
> - "在选择 RAG 和提示工程时应考虑什么因素？"

---

**你已经了解了 agentic RAG，但"传统 RAG"到底长什么样？** 在构建智能系统之前，让我们看看传统模式——一种对每个查询（甚至是"2+2 等于多少？"）都搜索文档的简单方法。这帮助你理解 agent 解决的低效问题。

### 示例 1a：传统 RAG（始终搜索模式）

让我们看看始终搜索的传统 RAG，无论是否需要。

**你将用到的关键代码：**

```python
# 传统 RAG：始终检索，然后生成（没有 agent 决策！）
def traditional_rag(question: str) -> str:
    # 步骤 1：始终检索文档（即使不需要！）
    retrieved_docs = vector_store.similarity_search(question, k=2)
    context = "\n".join([doc.page_content for doc in retrieved_docs])
    
    # 步骤 2：使用上下文生成答案
    messages = [
        SystemMessage(content="基于提供的上下文回答。"),
        HumanMessage(content=f"上下文：\n{context}\n\n问题：{question}")
    ]
    return model.invoke(messages).content
```

**代码**：[`code/01a_traditional_rag.py`](./code/01a_traditional_rag.py)  
**运行**：`python 08-agentic-rag-systems/code/01a_traditional_rag.py`

**传统 RAG 模式**：

1. 用户提问（任何问题）
2. 系统始终搜索向量存储
3. 系统将检索到的文档 + 问题传递给 LLM
4. LLM 基于检索到的上下文生成答案

**问题所在**：

```text
问题："法国的首都是什么？"
传统 RAG：🔍 正在搜索文档...（浪费时间和 API 调用）
Agent：我可以直接回答——是巴黎！（不需要搜索）
```

此示例演示：

- 使用简单的两步检索-然后-生成模式
- 系统如何甚至对一般知识问题也搜索
- 比较成本：传统 RAG vs agentic 方法
- 何时传统 RAG 有意义（查询始终需要文档搜索）

**关键洞察**：传统 RAG 简单且可预测，但低效。它每次都搜索，即使回答"2+2 等于多少？"时也是如此。这浪费了 API 调用、时间和金钱在不必要的检索操作上。

---

**传统 RAG 通常为每个问题搜索浪费时间，甚至一般知识问题也是如此。** 如何构建一个足够智能的系统，仅在需要时搜索——直接回答"2+2 等于多少？"，但对"我们 Q3 收入是多少？"搜索文档？这就是 agentic RAG：将你的向量存储包装在一个工具中，让 agent 决定何时使用它。

### 示例 2：带检索工具的 Agentic RAG

让我们看看如何使用 `@tool` 从向量存储创建检索工具，并将其传递给 `create_agent()` 以实现智能决策。

**你将用到的关键代码：**

```python
# 创建一个 agent 可以选择使用的检索工具
@tool
def search_langchain_docs(query: str) -> str:
    """搜索 LangChain 文档以获取特定信息..."""  # Agent 根据此描述决定何时调用
    results = vector_store.similarity_search(query, k=2)  # 语义搜索
    return "\n\n".join([f"[{doc.metadata['source']}]：{doc.page_content}" for doc in results])

# Agent 自主决定：一般知识？直接回答。需要文档？使用工具。
agent = create_agent(model, tools=[search_langchain_docs], system_prompt="...")
```

**代码**：[`code/02_agentic_rag.py`](./code/02_agentic_rag.py)  
**运行**：`python 08-agentic-rag-systems/code/02_agentic_rag.py`

**示例代码：**

> **📝 注意**：下面的代码片段为清晰起见进行了简化。实际代码文件包含更多文档，测试多个问题以展示 agent 何时搜索 vs 直接回答，并提供详细的控制台输出显示 agent 的决策过程。

```python
import os
from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain_core.documents import Document
from langchain_core.messages import HumanMessage
from langchain_core.tools import tool
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_openai import AzureOpenAIEmbeddings, ChatOpenAI

load_dotenv()


def get_embeddings_endpoint():
    """获取 Azure OpenAI 端点，如果存在则移除 /openai/v1 后缀。"""
    endpoint = os.getenv("AI_ENDPOINT", "")
    if endpoint.endswith("/openai/v1"):
        endpoint = endpoint.replace("/openai/v1", "")
    return endpoint


# 创建嵌入
embeddings = AzureOpenAIEmbeddings(
    azure_endpoint=get_embeddings_endpoint(),
    api_key=os.getenv("AI_API_KEY"),
    model=os.getenv("AI_EMBEDDING_MODEL", "text-embedding-ada-002"),
    api_version="2024-02-01",
)

# 创建示例文档
docs = [
    Document(page_content="我们 2024 年 Q3 收入为 120 万美元", metadata={"source": "financials.txt"}),
    Document(page_content="该 API 使用 OAuth 2.0 身份验证", metadata={"source": "api-docs.txt"}),
    Document(page_content="公司总部位于华盛顿州西雅图", metadata={"source": "about.txt"}),
]

# 创建向量存储
vector_store = InMemoryVectorStore.from_documents(docs, embeddings)

# 创建检索工具 - agent 决定何时使用它！
@tool
def search_company_docs(query: str) -> str:
    """搜索公司文档以获取关于收入、API 详情、公司信息等特定信息。
    当你需要查找特定公司数据时使用此工具。
    """
    results = vector_store.similarity_search(query, k=2)
    return "\n\n".join([
        f"[{doc.metadata['source']}]：{doc.page_content}" 
        for doc in results
    ])

# 使用检索工具创建 agent
model = ChatOpenAI(
    model=os.getenv("AI_MODEL"),
    base_url=os.getenv("AI_ENDPOINT"),
    api_key=os.getenv("AI_API_KEY"),
)
agent = create_agent(
    model,
    tools=[search_company_docs],
    system_prompt="你是一个可以访问公司文档的有用助手。当你需要特定公司信息时使用搜索工具。对于一般知识问题，直接回答。",
)

# 测试：Agent 决定何时搜索
queries = [
    "2 + 2 等于多少？",           # Agent 直接回答（不搜索）
    "Q3 收入是多少？",             # Agent 搜索文档
    "法国的首都是什么？",            # Agent 直接回答
    "公司总部在哪里？",             # Agent 搜索文档
]

for query in queries:
    print(f"\n🔍 查询：{query}")
    response = agent.invoke({"messages": [HumanMessage(content=query)]})
    print(f"答案：{response['messages'][-1].content}")
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "agent 如何决定何时使用检索工具 vs 直接回答？"
> - "如何向检索工具添加元数据过滤？"

### 预期输出

当你使用 `python 08-agentic-rag-systems/code/02_agentic_rag.py` 运行此示例时，你将看到：

```text
🔍 查询：2 + 2 等于多少？
🧠 Agent 根据知识回答
答案：4

🔍 查询：Q3 收入是多少？
📚 Agent 搜索了文档
答案：根据我们的财务文档，2024 年 Q3 收入为 120 万美元。

🔍 查询：法国的首都是什么？
🧠 Agent 根据知识回答
答案：法国的首都是巴黎。

🔍 查询：公司总部在哪里？
📚 Agent 搜索了文档
答案：公司总部位于华盛顿州西雅图。
```

---

## 📋 何时使用 RAG vs 提示工程

| 标准 | 提示工程 | RAG |
|----------|-------------------|-----|
| **数据大小** | 小（适合放入提示中） | 大（数千个文档） |
| **更新频率** | 很少改变 | 频繁更新 |
| **需要引用** | 否 | 是 |
| **示例** | 包含 20 个问题的 FAQ 机器人 | 包含 10,000 份手册的客户支持 |

**决策树**：
1. 容易放入提示中？→ **提示工程**
2. 大型知识库不适合提示？→ **RAG**
3. 频繁更新？→ **RAG**
4. 需要来源引用？→ **RAG**

---

## 🎓 关键要点

- **传统 RAG** 始终搜索，即使不必要（简单的两步：检索 → 生成）
- **Agentic RAG** 让 agent 决定何时搜索
- 使用 `@tool` 从向量存储创建**检索工具**
- 使用 `langchain.agents` 的 `create_agent()` 构建智能决策 agent
- 使用检索到的信息时**引用来源**
- 根据数据大小和更新频率选择 **RAG vs 提示工程**

---

## 📦 依赖

```bash
pip install langchain langchain-openai langchain-core langgraph python-dotenv
```

---

## 🗺️ 导航

[← 上一章：文档与嵌入](../07-documents-embeddings-semantic-search/README.md) | [返回主页](../README.md)

---

## 🎉 恭喜！

你已经完成了 LangChain 入门课程！你已经学到了：

1. ✅ 为 LangChain 设置 Python 环境
2. ✅ 理解 LangChain 的架构和组件
3. ✅ 使用聊天模型和多轮对话
4. ✅ 创建提示、模板和结构化输出
5. ✅ 使用函数调用构建工具
6. ✅ 使用 ReAct 模式创建自主 agent
7. ✅ 连接到 MCP 服务器获取外部工具
8. ✅ 使用嵌入和向量存储处理文档
9. ✅ 构建智能 Agentic RAG 系统

**接下来是什么？**
- 探索更多 [LangChain 集成](https://python.langchain.com/docs/integrations/)
- 学习 [LangGraph](https://langchain-ai.github.io/langgraph/) 用于复杂工作流
- 使用 [LangSmith](https://docs.smith.langchain.com/) 构建生产应用

---

## 💬 有问题？

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)
