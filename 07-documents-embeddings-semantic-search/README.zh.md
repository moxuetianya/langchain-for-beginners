# 文档、嵌入与语义搜索

在本章中，你将学习在 AI 应用中处理文档的完整流程——从加载和准备文档到实现智能语义搜索。你将了解如何从各种来源加载内容，将其拆分为可管理的块，将文本转换为数值嵌入，并执行理解含义而不仅仅是匹配关键词的相似度搜索。

**为什么在 agent 之后学习这个？** 你已经构建了可以使用工具解决问题的 agent。现在你将学习如何创建**检索工具**，赋予 agent 智能搜索文档的能力。这种组合——agent 与检索能力相结合——实现了**agentic RAG 系统**，AI 可以自主决定何时以及如何搜索知识库来回答问题。你将在 [构建 Agentic RAG 系统](../08-agentic-rag-systems/README.md) 中构建这种强大的模式。

## 前置条件

- 已完成 [Agent 入门](../05-agents/README.md)
- 配置了环境变量（参见 [课程设置](../00-course-setup/README.md)）

## 🎯 学习目标

学完本章后，你将能够：

- ✅ 从各种来源加载文档（文本、PDF、网页）
- ✅ 将长文档拆分为可管理的块
- ✅ 理解分块策略及其权衡
- ✅ 处理文档元数据
- ✅ 理解什么是嵌入以及它们如何工作
- ✅ 使用 Azure AI 模型为文本创建嵌入
- ✅ 将嵌入存储在向量存储中
- ✅ 执行语义相似度搜索
- ✅ 为 RAG 系统打下基础

---

## 📌 关于代码示例

此 README 中显示的代码片段为清晰起见进行了简化，并侧重于核心概念。在 `code/`、`solution/` 和 `samples/` 文件夹中的实际代码文件包括：

- ✨ **增强的控制台输出**，包含表情符号、分隔线和详细格式化
- 📊 **额外的统计信息**和指标以更好地理解
- 🎯 **更全面的示例**，包含多样化的数据集和多个查询
- 💡 **扩展的教学内容**，包含关键洞察和观察
- 🛡️ **健壮的错误处理**，包含 try-except 块和安全操作

当你运行实际文件时，你将看到比下面示例中显示的更详细的输出。这是有意为之——README 侧重于教授概念，而代码展示了生产质量的实践。

---

## 📖 智能图书馆系统类比

**想象你正在构建一个现代化的智能图书馆系统。**

### 第 1 部分：组织图书馆（文档处理）

当有人向你的图书馆捐赠一本大型百科全书时，你不能：

- ❌ 把整本 2000 页的书交给读者
- ❌ 给他们随机的页面
- ❌ 只给他们看单个词

相反，你需要：

- 找到正确的章节（加载）
- 将其分解为可管理的章节（分块）
- 用元数据标记每一块（组织）
- 在章节之间保持一些重叠，以免丢失上下文

### 第 2 部分：智能搜索系统（嵌入与语义搜索）

现在想象每个书的章节都有一个代表其含义的特殊"数字标签"：

- 关于"光合作用"的章节：`[植物：0.9，生物：0.8，能量：0.7]`
- 关于"太阳能板"的章节：`[植物：0.1，技术：0.9，能量：0.8]`
- 关于"意大利面食谱"的章节：`[植物：0.2，食物：0.9，能量：0.3]`

> **💡 注意：** 这些简化的"命名标签"仅用于说明。真实的嵌入是 1536+ 个数字的密集向量，没有人类可读的标签。可以将它们想象成 1536 维语义空间中的坐标，类似于（纬度、经度）但具有更多维度！

当有人问"植物如何产生能量？"时，系统：

1. 将问题转换为数字：`[植物：0.9，生物：0.7，能量：0.8]`
2. 找到具有相似数字的章节
3. 返回光合作用章节（完美匹配！）

**这就是文档处理和语义搜索协同工作的方式！**

LLM 有上下文限制，这意味着它们一次只能处理有限的文本。文档处理准备你的内容，语义搜索帮助你根据*含义*找到所需内容，而不仅仅是关键词匹配。非常强大！

<img src="images/library-system-analogy.png" alt="智能图书馆系统类比" width="800"/>

*智能图书馆系统：将文档组织成带元数据的块（左），然后使用语义搜索按含义查找相关内容（右）。*

---

## 📄 第 1 部分：处理文档

### 为什么需要文档加载器？

LLM 需要文本输入，但数据以多种格式存在：文本文件、PDF、网站、JSON/CSV 等。**文档加载器处理读取不同格式的复杂性。**

<img src="images/document-processing-pipeline.png" alt="文档处理流程" width="800"/>

*文档处理流程：加载文档 → 拆分为块 → 创建嵌入 → 存储到向量数据库，准备好进行语义搜索。*

---

### 示例 1：加载文本文件

让我们看看如何使用 `TextLoader` 读取文本文件并访问 `page_content` 和 `metadata`。

**你将用到的关键代码：**

```python
# 使用文件路径初始化加载器
loader = TextLoader("./data/sample.txt")

# 加载文档 - 返回 Document 对象列表
docs = loader.load()

# 访问文档属性
print(docs[0].page_content)  # 实际文本内容
print(docs[0].metadata)       # 元数据如源路径
```

**代码**：[`code/01_load_text.py`](./code/01_load_text.py)  
**运行**：`python 07-documents-embeddings-semantic-search/code/01_load_text.py`

**示例代码：**

首先，创建一个示例文本文件：

```python
from langchain_community.document_loaders import TextLoader
from pathlib import Path

# 创建示例数据
data_dir = Path("./data")
data_dir.mkdir(exist_ok=True)

sample_text = """
LangChain 是一个用于构建大语言模型应用的框架。

它提供以下工具：
- 使用不同的 AI 提供商
- 管理提示和模板
- 处理和存储文档
- 构建 RAG 系统
- 创建 AI agent

该框架设计为模块化和可组合的。
"""

(data_dir / "sample.txt").write_text(sample_text.strip())

# 加载文档
loader = TextLoader("./data/sample.txt")
docs = loader.load()

print(f"加载了 {len(docs)} 个文档")
print(f"内容：{docs[0].page_content}")
print(f"元数据：{docs[0].metadata}")
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "如何使用 LangChain 加载 PDF 文件而不是文本文件？"
> - "如何一次性从目录中加载多个文本文件？"

### 预期输出

当你使用 `python 07-documents-embeddings-semantic-search/code/01_load_text.py` 运行此示例时，你将看到：

```text
加载了 1 个文档
内容：LangChain 是一个用于构建大语言模型应用的框架。

它提供以下工具：
- 使用不同的 AI 提供商
- 管理提示和模板
...

元数据：{'source': './data/sample.txt'}
```

### 工作原理

**发生了什么**：

1. **创建示例数据**：我们将文本文件写入 `./data/sample.txt`
2. **初始化 TextLoader**：将文件路径传递给加载器
3. **加载**：调用 `loader.load()` 读取文件
4. **结果**：返回 `Document` 对象列表

**关键点**：

- `TextLoader` 读取文本文件并处理文件 I/O
- 返回 `Document` 对象列表（即使是单个文件，为了一致性）
- 每个文档有两个主要属性：
  - `page_content`：实际文本内容
  - `metadata`：关于文档的信息（来源等）
- 元数据自动包含源文件路径

---

## ✂️ 拆分文档

### 为什么拆分文档？

- **LLM 上下文限制**：模型只能处理约 4,000-128,000 个 token
- **相关性**：较小的块 = 更精确的检索
- **成本**：较小的输入 = 更低的 API 成本

### 块大小权衡

| 小块（200-500 字符） | 大块（1000-2000 字符） |
|------------------------------|--------------------------------|
| ✅ 更精确 | ✅ 更多上下文 |
| ✅ 更适合具体问题 | ✅ 更适合复杂主题 |
| ❌ 可能丢失上下文 | ❌ 不太精确的匹配 |
| ❌ 需要处理更多块 | ❌ 较少的块 |

### 示例 2：文本拆分

在这里，你将使用 `RecursiveCharacterTextSplitter` 将长文档拆分为可管理的块，并可配置块大小和重叠。

**你将用到的关键代码：**

```python
# 创建带有块大小和重叠设置的拆分器
splitter = RecursiveCharacterTextSplitter(
    chunk_size=300,      # 目标大小（字符）
    chunk_overlap=50,     # 块之间的重叠（保留上下文）
)

# 将文本拆分为文档块
docs = splitter.create_documents([text])
```

**代码**：[`code/02_splitting.py`](./code/02_splitting.py)  
**运行**：`python 07-documents-embeddings-semantic-search/code/02_splitting.py`

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "如何确定我文档的最佳块大小？"
> - "我可以按特定分隔符拆分，如标题或段落吗？"

### 实用块大小指南

**起点**：对于大多数用例，使用 **500 个字符**和 **100 个字符重叠**（20%）。

**根据结果调整**：

- 结果太少 → 增加块大小
- 结果太通用 → 减少块大小
- 在边界处缺少上下文 → 增加重叠

---

## 🔄 块重叠

**为什么重叠块？** 没有重叠，"线粒体是细胞的 | 动力源"会在句子中间拆分，失去上下文。有重叠时，两个块都包含"是动力源"，保留了含义。

**推荐重叠**：从块大小的 20% 开始（例如，500 字符块的 100 个字符）。

### 示例 3：比较块重叠

**代码**：[`code/03_overlap.py`](./code/03_overlap.py)  
**运行**：`python 07-documents-embeddings-semantic-search/code/03_overlap.py`

此示例比较有重叠和没有重叠的块，以展示重叠如何保留上下文。

---

## 🏷️ 文档元数据

元数据帮助你：

- 跟踪文档来源
- 按类别、日期、作者筛选
- 理解上下文

### 示例 4：处理元数据

**代码**：[`code/04_metadata.py`](./code/04_metadata.py)  
**运行**：`python 07-documents-embeddings-semantic-search/code/04_metadata.py`

**你将用到的关键代码：**

```python
# 创建带有自定义元数据的文档
doc = Document(
    page_content="LangChain 是一个框架...",
    metadata={
        "source": "langchain-guide.md",
        "category": "教程",
        "date": "2024-01-15",
        "author": "技术团队",
    },
)

# 拆分时保留元数据
split_docs = splitter.split_documents([doc])
# 每个块保留原始元数据！
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "如何根据类别或日期等元数据值筛选搜索结果？"
> - "我可以在文档加载后添加自定义元数据吗？"

---

## 🔢 第 2 部分：嵌入

### 什么是嵌入？

嵌入将文本转换为捕获语义含义的数值向量：

- 相似的概念 → 相似的向量
- "国王" - "男人" + "女人" ≈ "王后"

<img src="images/embeddings-visualization.png" alt="嵌入可视化" width="800"/>

*嵌入将文本映射到语义空间中的点，相似的含义聚集在一起。*

### 示例 5：使用 Azure AI 创建嵌入

**代码**：[`code/05_basic_embeddings.py`](./code/05_basic_embeddings.py)  
**运行**：`python 07-documents-embeddings-semantic-search/code/05_basic_embeddings.py`

**你将用到的关键代码：**

```python
import os
from dotenv import load_dotenv
from langchain_openai import AzureOpenAIEmbeddings

load_dotenv()

def get_embeddings_endpoint():
    """获取 Azure OpenAI 端点，如果存在则移除 /openai/v1 后缀。"""
    endpoint = os.getenv("AI_ENDPOINT", "")
    if endpoint.endswith("/openai/v1"):
        endpoint = endpoint.replace("/openai/v1", "")
    return endpoint

# 初始化 Azure OpenAI 嵌入模型
embeddings = AzureOpenAIEmbeddings(
    azure_endpoint=get_embeddings_endpoint(),
    api_key=os.getenv("AI_API_KEY"),
    model=os.getenv("AI_EMBEDDING_MODEL", "text-embedding-ada-002"),
    api_version="2024-02-01",
)

# 嵌入多个文本
texts = [
    "LangChain 让构建 AI 应用更容易",
    "LangChain 简化了 AI 应用开发",
    "我喜欢晚餐吃披萨",
    "今天天气晴朗",
]

all_embeddings = embeddings.embed_documents(texts)

print(f"创建了 {len(all_embeddings)} 个嵌入")
print(f"每个嵌入有 {len(all_embeddings[0])} 个维度")
```

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "如何比较两个嵌入以找出它们的相似度？"
> - "embed_query 和 embed_documents 有什么区别？"

### 余弦相似度

为了比较嵌入，我们使用余弦相似度：

```python
import math

def cosine_similarity(a: list[float], b: list[float]) -> float:
    """计算两个向量之间的余弦相似度。"""
    dot_product = sum(x * y for x, y in zip(a, b))
    mag_a = math.sqrt(sum(x * x for x in a))
    mag_b = math.sqrt(sum(x * x for x in b))
    return dot_product / (mag_a * mag_b)

# 相似的含义 → 高相似度分数（>0.8）
# 不同的主题 → 低相似度分数（<0.5）
```

---

## 🗄️ 第 3 部分：向量存储

### 什么是向量存储？

向量存储是优化用于存储和搜索嵌入的数据库：

- 存储：添加带有其嵌入的文档
- 搜索：使用向量相似度查找相似文档

### 示例 6：使用 InMemoryVectorStore

**代码**：[`code/06_vector_store.py`](./code/06_vector_store.py)  
**运行**：`python 07-documents-embeddings-semantic-search/code/06_vector_store.py`

**你将用到的关键代码：**

```python
import os
from dotenv import load_dotenv
from langchain_core.documents import Document
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_openai import AzureOpenAIEmbeddings

load_dotenv()

# 创建嵌入模型
embeddings = AzureOpenAIEmbeddings(
    azure_endpoint=get_embeddings_endpoint(),
    api_key=os.getenv("AI_API_KEY"),
    model=os.getenv("AI_EMBEDDING_MODEL", "text-embedding-ada-002"),
    api_version="2024-02-01",
)

# 创建示例文档
docs = [
    Document(page_content="LangChain 是一个用于构建 AI 应用的框架"),
    Document(page_content="Python 是一种流行的编程语言"),
    Document(page_content="Agent 可以使用工具解决复杂问题"),
    Document(page_content="向量数据库存储嵌入以实现快速相似度搜索"),
    Document(page_content="RAG 结合检索和生成以提供准确的答案"),
]

# 从文档创建向量存储
vector_store = InMemoryVectorStore.from_documents(docs, embeddings)
print(f"创建了包含 {len(docs)} 个文档的向量存储")

# 执行相似度搜索
query = "如何构建 AI 应用？"
results = vector_store.similarity_search(query, k=2)

print(f"\n查询：{query}")
print(f"\n前 {len(results)} 个结果：")
for i, doc in enumerate(results):
    print(f"  {i + 1}。{doc.page_content}")
```

### 预期输出

```text
创建了包含 5 个文档的向量存储

查询：如何构建 AI 应用？

前 2 个结果：
  1。LangChain 是一个用于构建 AI 应用的框架
  2。RAG 结合检索和生成以提供准确的答案
```

---

## 🎯 第 4 部分：语义搜索

### 关键词 vs 语义搜索

<img src="images/semantic-search-comparison.png" alt="语义搜索比较" width="800"/>

*关键词搜索匹配确切的词语，而语义搜索理解含义，即使措辞不同也能找到相关内容。*

### 示例 7：带相似度分数的搜索

**代码**：[`code/07_similarity_scores.py`](./code/07_similarity_scores.py)  
**运行**：`python 07-documents-embeddings-semantic-search/code/07_similarity_scores.py`

**你将用到的关键代码：**

```python
# 带分数搜索，查看每个结果的匹配程度
results_with_scores = vector_store.similarity_search_with_score(
    "需要较少关注的宠物",
    k=4
)

for doc, score in results_with_scores:
    print(f"分数：{score:.4f} - {doc.page_content}")
```

### 理解分数

- 接近 1.0 = 更相似
- 接近 0.0 = 不太相似
- 通常使用阈值（例如，> 0.7）来筛选结果

---

## ⚡ 第 5 部分：批处理

### 示例 8：批量嵌入

**代码**：[`code/08_batch_embeddings.py`](./code/08_batch_embeddings.py)  
**运行**：`python 07-documents-embeddings-semantic-search/code/08_batch_embeddings.py`

```python
texts = ["文本 1", "文本 2", "文本 3", ...]

# 慢：一次一个
for text in texts:
    embedding = embeddings.embed_query(text)  # ❌ 低效

# 快：批处理
batch_embeddings = embeddings.embed_documents(texts)  # ✅ 快得多！
```

**关键要点：**

- 批处理通常更快
- 减少 API 调用（降低成本）
- 始终使用 `embed_documents()` 处理多个文本

---

## 🧮 第 6 部分：嵌入关系（附加）

### 示例 9：向量数学演示

**代码**：[`code/09_embedding_relationships.py`](./code/09_embedding_relationships.py)  
**运行**：`python 07-documents-embeddings-semantic-search/code/09_embedding_relationships.py`

嵌入捕获可以通过向量算术操作的语义关系：

```text
Embedding("小狗") - Embedding("狗") + Embedding("猫") ≈ Embedding("小猫")
```

这是因为嵌入将物种和生命阶段等关系编码为独立的维度。

---

## 🎓 关键要点

- **文档加载器**将各种文件格式读取为 Document 对象
- **文本拆分器**将文档分解为可管理的块
- **块重叠**保留块之间的上下文
- **嵌入**使用 Azure AI 将文本转换为数值向量
- **向量存储**实现快速相似度搜索
- **语义搜索**按含义查找内容，而不是关键词
- **元数据**帮助组织和筛选文档
- **批处理**比单个调用更高效

---

## 📦 依赖

本课程使用 `langchain-openai` 进行 Azure OpenAI 嵌入：

```bash
pip install langchain langchain-openai langchain-core langchain-text-splitters langchain-community python-dotenv
```

---

## 🔧 环境变量

确保设置了以下环境变量：

```bash
AI_ENDPOINT=your-azure-endpoint
AI_API_KEY=your-api-key
AI_EMBEDDING_MODEL=text-embedding-ada-002
```

---

## 🏆 作业

准备好练习了吗？完成 [assignment.md](./assignment.md) 中的挑战！

作业包括：

1. **相似度探索器** - 了解嵌入如何捕获语义相似性
2. **语义图书搜索**（附加题）- 使用语义搜索构建图书推荐系统

---

## 🗺️ 导航

[← 上一章：MCP](../06-mcp/README.md) | [返回主页](../README.md) | [下一章：Agentic RAG 系统 →](../08-agentic-rag-systems/README.md)

---

## 💬 有问题？

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)
