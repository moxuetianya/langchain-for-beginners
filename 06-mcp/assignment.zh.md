# 作业：模型上下文协议（MCP）

## 概述

在本作业中，你将练习使用模型上下文协议（MCP）将 AI agent 连接到外部服务。你将使用 MCP 服务器，将其工具与 agent 集成，并构建多服务应用程序。

---

## 挑战 1：连接到 Context7 MCP 服务器

**目标**：设置并使用 Context7 MCP 服务器来检索库文档。

**要求**：
1. 连接到公共 Context7 服务器 `https://mcp.context7.com/mcp`
2. 列出服务器上所有可用工具
3. 创建一个使用 Context7 工具的 agent
4. 查询你选择的 JavaScript 库的文档（例如 "如何使用 Express.js 中间件？"）
5. 以正确的格式显示响应

**预期输出**：
```
🔧 Context7 的可用工具：
   • resolve-library-id：将库名称转换为 Context7 ID
   • get-library-docs：检索库文档

👤 用户：如何使用 Express.js 中间件？
🤖 Agent：[来自 Context7 的 Express.js 中间件的详细文档]
```

**提示**：
- 使用 `langchain_mcp_adapters.client` 中的 `MultiServerMCPClient`
- 使用 `streamable_http` 传输连接到 Context7
- 记得使用 `async/await`，因为 MCP 操作是异步的

> [!TIP]
> **🤖 从 [GitHub Copilot](../docs/copilot.md) 获取帮助：** 如果你在完成此挑战时需要帮助，请在编辑器中打开此文件并使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent) 获取个性化的帮助和解释。

---

## 挑战 2：使用 MCP 构建多工具 Agent

**目标**：将 MCP 工具与手动创建的工具组合在一个 agent 中。

**要求**：
1. 连接到 Context7 MCP 服务器（用于文档）
2. 手动创建自定义计算器工具（如同你在 agent 章节中所做的那样）
3. 创建一个同时可以访问 MCP 工具和自定义工具的 agent
4. 使用需要不同工具的查询进行测试：
   - "125 * 8 等于多少？"（应使用计算器）
   - "如何使用 React hooks？"（应使用 Context7）
   - "计算 50 + 25，然后查找结果的文档"（应使用两者）

**预期输出**：
```
🎛️  多工具 Agent（MCP + 自定义工具）

👤 用户：125 * 8 等于多少？
🤖 Agent：125 × 8 = 1000

👤 用户：如何使用 React hooks？
🤖 Agent：[来自 Context7 的关于 React hooks 的文档]

👤 用户：计算 50 + 25，然后查找该数字的文档
🤖 Agent：50 + 25 = 75。[如果相关，搜索"75"的文档]
```

**提示**：
- 组合工具：`all_tools = [*mcp_tools, calculator_tool]`
- Agent 将根据查询自动选择正确的工具
- 清晰的工具描述帮助 agent 做出更好的选择

---

## 挑战 3（附加题）：多服务器集成

**目标**：同时连接到多个 MCP 服务器并使用它们的所有工具。

**要求**：
1. 连接到 Context7 获取文档
2. 连接到你选择的另一个 MCP 服务器（参见 MCP 注册表：https://github.com/mcp）
3. 创建一个可以使用两个服务器工具 agent
4. 演示 agent 在同一对话中使用不同服务器的工具

**示例配置**：
```python
client = MultiServerMCPClient(
    {
        "context7": {
            "transport": "streamable_http",
            "url": "https://mcp.context7.com/mcp"
        },
        # 在此添加另一个服务器
        "myServer": {
            "transport": "streamable_http",
            "url": "https://your-server-url.com/mcp"
        }
    }
)
```

**预期输出**：
```
🌐 多服务器 MCP Agent

📋 可用工具：
   来自 context7：
   • resolve-library-id
   • get-library-docs

   来自 myServer：
   • [第二个服务器的工具列表]

👤 用户：[使用不同服务器工具的查询]
🤖 Agent：[使用多个服务器的协调响应]
```

**提示**：
- 所有服务器的所有工具都对 agent 可用
- Agent 根据描述选择工具，无论它们来自哪个服务器
- 你可以在 [MCP 注册表](https://github.com/mcp) 中找到可用的 MCP 服务器

---

## 🎯 涵盖的学习目标

完成这些挑战后，你将：
- ✅ 使用流式 HTTP 传输连接到外部 MCP 服务器
- ✅ 将 MCP 工具与 LangChain agent 集成
- ✅ 将 MCP 工具与手动创建的工具组合
- ✅ 同时使用多个 MCP 服务器
- ✅ 构建生产就绪的 MCP 集成

---

## 📂 解决方案

查看 [`solution/`](./solution/) 获取所有挑战的参考实现。

**注意**：在查看解决方案之前，请先尝试自己解决挑战！

---

## 需要帮助？

- **Agent 基础**：回顾 [Agent 入门](../05-agents/README.md)
- **任何问题**：在 GitHub Copilot 中使用 [挑战导师 agent](../docs/copilot.md#challenge-tutor-agent)
- **仍然卡住**：加入我们的 [Discord 社区](https://aka.ms/foundry/discord)

---

## 💡 成功提示

1. **从简单开始**：从挑战 1 开始理解基础知识
2. **清晰的描述**：好的工具描述帮助 agent 正确选择
3. **错误处理**：始终用 try-except 块包装 MCP 调用
4. **Async/Await**：记住 MCP 操作是异步的
5. **逐步测试**：在组合之前单独测试每个工具

---

## 🐛 常见问题

### "无法连接到 MCP 服务器"
- 检查你的互联网连接
- 验证服务器 URL 是否正确
- 确保服务器正在运行（对于本地服务器）

### "工具未找到"
- 验证工具已被获取：`print(await client.get_tools())`
- 检查工具名称是否与服务器提供的匹配
- 确保 MCP 客户端已正确初始化

### "Agent 没有使用正确的工具"
- 改进工具描述使其更具体
- 检查工具是否正确绑定到 agent
- 验证查询是否清楚地指示了要使用哪个工具

---

## 🚀 进一步探索

完成这些挑战后，尝试：
- 构建你自己的 MCP 服务器（参见 [MCP 入门](https://github.com/microsoft/mcp-for-beginners)）
- 连接到生产 MCP 服务（GitHub、Slack、数据库）
- 为 MCP 服务器实现身份验证
- 使用 stdio 传输进行本地开发

---

[← 返回模型上下文协议（MCP）](./README.md)
