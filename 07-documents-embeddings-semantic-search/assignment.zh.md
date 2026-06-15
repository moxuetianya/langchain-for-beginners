# 作业：文档、嵌入与语义搜索

## 概述

练习构建理解含义的语义搜索系统。你将创建演示嵌入如何捕获语义关系的工具。

## 前置条件

- 已完成本章内容 [README.md](./README.md)
- 运行了本章中的所有代码示例
- 配置了环境变量

---

## 挑战 1：相似度探索器 🔍

构建一个工具，让用户探索相似度分数如何随不同查询和文档变化。

### 要求

- 创建包含多样化文档集的相似度探索器
- 允许用户测试不同的搜索查询
- 计算并显示查询和文档之间的相似度分数
- 按相似度分数排序显示前几个结果
- 展示语义相似的查询如何返回相似的结果

### 提示

1. 从导入和 Azure OpenAI 设置开始：

    ```python
    import os
    from dotenv import load_dotenv
    from langchain_core.documents import Document
    from langchain_core.vectorstores import InMemoryVectorStore
    from langchain_openai import AzureOpenAIEmbeddings
    ```

2. 创建涵盖不同主题的文档：

    ```python
    docs = [
        Document(page_content="机器学习模型可以识别数据中的模式"),
        Document(page_content="食谱需要面粉、鸡蛋和黄油"),
        Document(page_content="Python 是 AI 领域流行的编程语言"),
        Document(page_content="日落将天空染成了橙色"),
        # 添加更多多样化的文档...
    ]
    ```

3. 从文档构建向量存储：

    ```python
    vector_store = InMemoryVectorStore.from_documents(docs, embeddings)
    ```

4. 使用 `similarity_search_with_score` 获取相似度分数：

    ```python
    results = vector_store.similarity_search_with_score(query, k=5)
    for doc, score in results:
        print(f"分数：{score:.4f} - {doc.page_content}")
    ```

5. 使用不同查询测试相似度如何变化：

    ```python
    queries = [
        "AI 如何学习？",
        "烘焙需要什么原料？",
        "美丽的晚霞颜色",
    ]
    ```

> **💡 提示：** 注意相似度分数如何反映语义含义！"AI 如何学习？"应该与机器学习文档得分最高，即使词语不同。

---

## 挑战 2：图书搜索系统（附加题）📚

在图书描述集合上构建语义搜索系统。

### 要求

- 创建至少 5 个带有元数据的图书描述（标题、作者、类型）
- 创建嵌入并存储在向量存储中
- 实现返回相关图书的语义搜索
- 在结果中显示图书元数据（标题、作者、类型）
- 展示搜索如何基于主题和概念找到图书

### 提示

1. 创建带有丰富元数据的文档：

    ```python
    from langchain_core.documents import Document

    books = [
        Document(
            page_content="一个年轻的巫师发现他的魔法力量，在一所魔法学校与黑暗势力作战",
            metadata={"title": "哈利·波特", "author": "J.K.罗琳", "genre": "奇幻"}
        ),
        Document(
            page_content="一个霍比特人踏上穿越中土世界的史诗任务的征程，摧毁一枚强大的戒指",
            metadata={"title": "指环王", "author": "J.R.R.托尔金", "genre": "奇幻"}
        ),
        # 添加更多不同体裁和主题的图书...
    ]
    ```

2. 构建向量存储并搜索：

    ```python
    book_store = InMemoryVectorStore.from_documents(books, embeddings)
    results = book_store.similarity_search("儿童冒险故事", k=3)
    ```

3. 显示带有元数据的结果：

    ```python
    for doc in results:
        print(f"📖 {doc.metadata['title']} 作者 {doc.metadata['author']}")
        print(f"   类型：{doc.metadata['genre']}")
        print(f"   {doc.page_content[:100]}...")
    ```

4. 尝试不匹配确切词语的语义查询：

    ```python
    queries = [
        "关于魔法和巫师的故事",
        "史诗旅程冒险",
        "关于未来的书",
        "悬疑和侦探故事",
    ]
    ```

> **💡 提示：** 搜索应该找到相关图书，即使你的查询使用了与描述不同的词语！例如，"关于魔法的故事"应该找到哈利·波特和指环王。

---

## 提交清单

提交前，验证：

- [ ] 相似度探索器显示跨不同主题的多样化文档
- [ ] 相似度分数正确显示和排序
- [ ] 不同的查询返回语义上合适的结果
- [ ] （附加题）图书搜索包含至少 5 本带有元数据的图书
- [ ] （附加题）搜索结果显示正确的图书元数据

---

## 解决方案

所有挑战的解决方案都可在 [`solution/`](./solution/) 文件夹中找到。

- [`similarity_explorer.py`](./solution/similarity_explorer.py) - 挑战 1 解决方案
- [`book_search.py`](./solution/book_search.py) - 挑战 2（附加题）解决方案

---

## 需要帮助？

- 回顾 [章节 README](./README.md) 了解概念
- 查看 [`code/`](./code/) 中的代码示例
- 查看 [`samples/`](./samples/) 中的示例实现
- 在 [Discord](https://aka.ms/foundry/discord) 中提问

---

## 下一步

**[构建 Agentic RAG 系统](../08-agentic-rag-systems/README.md)**
