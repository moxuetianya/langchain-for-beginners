# 模型上下文协议（MCP）

在本章中，你将学习如何使用**模型上下文协议（MCP）**将 AI agent 连接到外部服务——这是一个开放标准，为 AI 应用提供通用接口来访问工具和数据源。你将了解 MCP 如何简化与 GitHub、数据库和文档系统等服务的集成，以及如何将 MCP 工具与你之前在 [Agent 入门](../05-agents/README.md)中构建的 agent 无缝配合使用。

## 前置条件

- 已完成 [Agent 入门](../05-agents/README.md)

## 🎯 学习目标

学完本章后，你将能够：

- ✅ 理解什么是模型上下文协议（MCP）及其重要性
- ✅ 使用**流式 HTTP 传输**连接到外部 MCP 服务器
- ✅ 使用 **stdio 传输**进行子进程通信
- ✅ 将 MCP 工具与 LangChain agent 集成（相同的 `create_agent()` 模式！）
- ✅ 在一个 agent 中**同时使用多个 MCP 服务器**
- ✅ 实现**健壮的错误处理**（重试、超时、回退）
- ✅ 为你的用例选择合适的传输类型
- ✅ 构建和部署**自定义 MCP 服务器**来公开你自己的工具
- ✅ 排查常见的 MCP 连接和集成问题

---

## 📌 关于代码示例

此 README 中显示的代码片段为清晰起见进行了简化，并侧重于核心概念。在 `code/`、`solution/` 和 `samples/` 文件夹中的实际代码文件包括：

- ✨ **增强的控制台输出**，包含详细的日志记录和格式化
- 🛡️ **生产就绪的错误处理**，包含全面的 try-except 块
- 🔧 **环境变量支持**，实现灵活配置
- 💡 **扩展的教学注释**，解释 MCP 概念

当你运行实际文件时，你将看到比下面示例中显示的更详细的输出。

---

## 📖 AI 的 USB-C 类比

**想象你正在构建一台需要连接各种外设的笔记本电脑：**

### USB-C 之前（自定义集成）
- 🔌 每个设备使用不同的端口（HDMI、DisplayPort、USB-A、以太网、电源）
- 🔧 每种设备使用自定义驱动程序和协议
- 📦 带有许多专用端口的笨重笔记本电脑
- ⏱️ 添加对新设备的支持需要大量工作

### 使用 USB-C（MCP 标准）
- ⚡ 一个通用端口适用于一切
- 🔄 所有设备都理解的标准化协议
- ✨ 端口更少的轻薄笔记本电脑
- ⏰ 更快地添加对新设备的支持

<img src="images/usb-c-analogy.png" alt="MCP 就像 AI 的 USB-C" width="800"/>

*MCP 为 AI agent 连接到工具提供了一种标准化的方式——就像 AI 应用的 USB-C。*

---

## 🌐 模型上下文协议（MCP）

**你已经构建了带有手动创建工具的 agent，但如何连接到外部服务？**

在 [Agent 入门](../05-agents/README.md) 中，你通过自己编写实现代码来创建工具（计算器、天气、搜索）。这对于你的应用程序特定的自定义工具非常有效。

**但是，如何连接到现有服务，或者在工具需要在不同 AI 应用之间使用的场景下？** 想象一下需要以下工具：
- GitHub（创建 issues、搜索代码、管理 PR）
- 日历（检查可用性、创建事件）
- 你的公司数据库（查询数据、获取 schema）
- 文档系统（获取文档、解析引用）

为每个服务编写自定义集成意味着要处理不同的 API、认证方法和数据格式。这就是**模型上下文协议（MCP）**的作用所在。

### 什么是 MCP？

**模型上下文协议（MCP）**是一个开放标准，允许 AI 应用通过通用接口连接到外部工具和数据源。它就像 AI 应用的 USB-C。

**问题**：构建一个需要访问日历详情、数据库、GitHub 等的 AI 助手，意味着要为每个服务编写自定义集成，处理不同的 API、认证方法和数据格式。

**MCP 解决方案**：服务通过标准协议公开其功能。你的 agent 连接一次，就能访问一切。

### 架构

<img src="images/mcp-architecture.png" alt="模型上下文协议架构" width="800"/>

*MCP 为 AI agent 连接到外部服务提供了一种标准化的方式——就像 AI 应用的 USB-C。*

每个 **MCP 服务器**是一个通过协议公开工具的程序。你的 agent 连接后可以使用所有可用工具。

### 传输类型

MCP 为客户端-服务器通信定义了两种标准传输机制：

| 传输 | 通信方法 | 何时使用 | 示例 |
|-----------|---------------------|-------------|---------|
| **流式 HTTP** | 基于网络（客户端 → 服务器通过网络） | 当 MCP 服务器通过 URL 访问时（本地或远程） | `{"transport": "streamable_http", "url": "https://api.mycompany.com/mcp"}` |
| **stdio** | 基于进程（父 ↔ 子通过流） | 当 MCP 服务器作为应用程序的子进程运行时 | `{"transport": "stdio", "command": "python", "args": ["server.py"]}` |

> **📝 关于传输演进的说明**：当前 MCP 规范使用**流式 HTTP**作为标准网络传输。在 LangChain Python 代码中，你使用 `transport: "streamable_http"`——库会自动处理协议。

**理解 stdin 和 stdout**：
- **stdin**（标准输入）：程序读取输入的地方——就像来自键盘或管道数据
- **stdout**（标准输出）：程序写入输出的地方——就像控制台或屏幕
- 使用 stdio 传输时，客户端和服务器通过这些流进行通信，就像两个通过管道连接的程序

<img src="images/http-stdio-comparison.png" alt="流式 HTTP vs stdio 传输比较" width="800"/>

*流式 HTTP 传输使用基于网络的通信，而 stdio 使用基于进程的通信。*

> **💡 架构选择**：流式 HTTP 用于*网络可访问*的服务器（例如：Web 服务）。stdio 用于*进程集成*的工具（例如：子进程）。

### 为什么 MCP 重要

| 没有 MCP | 有 MCP |
|-------------|----------|
| 每个服务自定义集成 | 一个标准协议 |
| 每个服务单独认证 | 统一的方法 |
| 添加服务耗时 | 更快地添加服务 |

**关键洞察**：在 [Agent 入门](../05-agents/README.md) 中，你构建了工具*实现*。使用 MCP，你连接到通过标准协议公开功能的工具*提供商*。相同的 `create_agent()` 模式，不同的工具来源！

### 在 LangChain 中使用 MCP

LangChain 提供 `langchain-mcp-adapters` 包用于 MCP 集成：

```bash
pip install langchain-mcp-adapters
```

现在让我们看看如何连接到 MCP 服务器并使用其工具与 `create_agent()`。

---

## 🚀 使用 MCP 工具构建 Agent

### 示例 1：带 MCP 服务器集成的 Agent（Context7）

此示例展示了如何使用 `MultiServerMCPClient` 连接到 Context7（一个文档 MCP 服务器）并使用其工具与 `create_agent()`。这是你学过的相同 agent 模式，但工具可以以更标准化的方式访问和使用。

**你将用到的关键代码：**
```python
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient({
    "context7": {
        "transport": "streamable_http",  # 使用流式 HTTP 协议
        "url": "https://mcp.context7.com/mcp"  # 远程 MCP 服务器
    }
})

# 从 MCP 服务器获取工具 - 就这么简单！
tools = await client.get_tools()

# 相同的 create_agent() 模式，不同的工具来源
agent = create_agent(model, tools)  # 来自 MCP 服务器的工具，而不是手动创建的
```

**代码**：[`code/01_mcp_integration.py`](./code/01_mcp_integration.py)  
**运行**：`python 06-mcp/code/01_mcp_integration.py`

**关于 Context7**：一个文档 MCP 服务器，提供最新的库文档。它提供两个工具：
- `resolve-library-id`：将库名称（例如"React"）转换为 Context7 ID
- `get-library-docs`：检索文档，可选主题过滤

**示例代码：**

```python
import asyncio
import os

from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain_openai import ChatOpenAI

load_dotenv()


async def main():
    # Context7 MCP 服务器 - 为库提供文档
    mcp_server_url = os.getenv("MCP_SERVER_URL", "https://mcp.context7.com/mcp")

    # 创建 MCP 客户端，使用 HTTP 传输连接到 Context7
    client = MultiServerMCPClient({
        "context7": {
            "transport": "streamable_http",
            "url": mcp_server_url,
        }
    })

    try:
        # 1. 从 Context7 获取所有可用工具
        print("🔧 正在从 Context7 MCP 服务器获取工具...")
        tools = await client.get_tools()

        print(f"✅ 从 Context7 获取了 {len(tools)} 个工具：")
        for tool in tools:
            print(f"   • {tool.name}：{tool.description}")

        # 2. 创建模型
        model = ChatOpenAI(
            model=os.getenv("AI_MODEL"),
            base_url=os.getenv("AI_ENDPOINT"),
            api_key=os.getenv("AI_API_KEY"),
        )

        # 3. 使用 MCP 工具创建 agent - 相同的 create_agent() 模式！
        agent = create_agent(model, tools)

        # 4. 使用 agent 获取文档
        query = "如何使用 Python requests 库发起 HTTP GET 请求？获取最新文档。"
        print(f"👤 用户：{query}\n")

        response = await agent.ainvoke({"messages": [("human", query)]})
        last_message = response["messages"][-1]

        print(f"🤖 Agent：{last_message.content}\n")

    finally:
        print("✅ MCP 客户端连接已关闭")


if __name__ == "__main__":
    asyncio.run(main())
```

> **💡 简化说明**：实际代码文件使用 `os.getenv("MCP_SERVER_URL", "https://mcp.context7.com/mcp")` 支持环境变量。上面的片段为了展示核心概念进行了简化。查看完整文件以了解生产模式。

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？在编辑器中打开此文件并询问 Copilot：
> - "MultiServerMCPClient 与手动创建工具有什么不同？"
> - "我可以同时连接到多个 MCP 服务器吗？"

### 预期输出

```
🔌 MCP 集成演示 - Context7 文档服务器

📡 正在连接到 MCP 服务器：https://mcp.context7.com/mcp

🔧 正在从 Context7 MCP 服务器获取工具...
✅ 从 Context7 获取了 2 个工具：
   • resolve-library-id：将库名称转换为 Context7 兼容的 ID
   • get-library-docs：检索文档，可选主题过滤

🤖 正在创建带有 MCP 工具的 agent...

👤 用户：如何使用 Python requests 库发起 HTTP GET 请求？获取最新文档。

🤖 Agent：`requests` 库是 Python 最流行的 HTTP 客户端。
以下是如何发起 GET 请求...

💡 关键概念：
   • MCP 提供对标准化的外部工具访问
   • 相同的 create_agent() 模式，不同的工具来源！

✅ MCP 客户端连接已关闭
```

---

### 示例 2：使用 stdio 传输的 MCP

此示例展示了如何使用 **stdio 传输**将 MCP 服务器作为子进程运行。与 HTTP（通过网络通信）不同，stdio 使用标准输入/输出流进行通信。

**你将用到的关键代码：**
```python
from pathlib import Path

# 将 MCP 服务器作为本地子进程运行
client = MultiServerMCPClient({
    "localCalculator": {
        "transport": "stdio",  # 本地子进程，不是 HTTP！
        "command": "python",
        "args": [str(Path(__file__).parent / "servers" / "stdio_calculator_server.py")]
    }
})

# 相同的 agent 模式，不同的传输类型
tools = await client.get_tools()
agent = create_agent(model, tools)
```

**服务器**：[`code/servers/stdio_calculator_server.py`](./code/servers/stdio_calculator_server.py)  
**代码**：[`code/02_mcp_stdio_local.py`](./code/02_mcp_stdio_local.py)  
**运行**：`python 06-mcp/code/02_mcp_stdio_local.py`

**传输比较**：

| 特性 | 流式 HTTP（示例 1） | stdio（示例 2） |
|---------|-----------------|-------------------|
| **通信** | 基于网络（HTTP 请求） | 基于进程（stdin/stdout 流） |
| **服务器部署** | 独立于客户端运行 | 作为客户端子进程运行 |
| **连接** | 客户端通过 URL 连接 | 客户端启动和管理进程 |
| **生命周期** | 服务器独立运行 | 服务器生命周期与客户端绑定 |
| **最适合** | 网络可访问的服务（本地或远程） | 进程集成的工具（紧密耦🈴） |

**两种传输都可以**：
- ✅ 认证用户（流式 HTTP：token/密钥，stdio：子进程凭据）
- ✅ 访问网络资源（流式 HTTP：直接，stdio：子进程可以进行网络调用）
- ✅ 在生产中使用（选择取决于架构和需求）

> **💡 真正的区别**：
> - **流式 HTTP**：MCP 服务器是客户端连接的独立 Web 服务
> - **stdio**：MCP 服务器是客户端直接访问的子进程
>
> 想想：流式 HTTP = 调用一个 Web API，stdio = 运行一个程序并与它对话。

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？
> 在编辑器中打开此文件并询问 Copilot：
> - "我什么时候应该使用 stdio 传输 vs HTTP 传输？"
> - "计算器服务器如何与 agent 通信？"

### 预期输出

```
🔧 正在通过 stdio 启动本地 MCP 服务器...

📟 正在连接到 stdio MCP 服务器...
✅ 已连接！从本地服务器获取了 2 个工具：
   • calculate：使用 Python 的 math 模块执行数学计算
   • convert_temperature：在摄氏度和华氏度之间转换温度

🧮 正在测试计算器工具...

👤 用户：15 * 23 + 100 等于多少？
🤖 Agent：15 * 23 + 100 = 445

🌡️  正在测试温度转换...

👤 用户：将 100 华氏度转换为摄氏度
🤖 Agent：100°F = 37.78°C

💡 关键概念：
   • stdio 传输将 MCP 服务器作为子进程运行
   • 通过标准输入/输出流进行通信

✅ MCP 客户端连接已关闭
```

---

### 示例 3：多服务器 Agent 集成

此示例展示了 MCP 的真正威力：**同时连接到多个 MCP 服务器**。agent 从所有服务器获取工具，并智能地根据查询选择使用哪个！

**你将用到的关键代码：**
```python
# 同时连接到多个服务器！
client = MultiServerMCPClient({
    "context7": {
        "transport": "streamable_http",
        "url": "https://mcp.context7.com/mcp"  # 远程文档服务器
    },
    "calculator": {
        "transport": "stdio",
        "command": "python",
        "args": [str(server_path)]  # 本地数学服务器
    }
})

# Agent 从两个服务器获取工具
tools = await client.get_tools()  # 合并所有服务器的工具
agent = create_agent(model, tools)

# Agent 自动为每个任务选择正确的工具！
```

<img src="images/multi-server-pattern.png" alt="多服务器 MCP 模式" width="800"/>

*一个 AI Agent 同时连接到多个 MCP 服务器——Context7 用于文档，Calculator 用于数学，GitHub 用于代码，Filesystem 用于文件操作。*

**代码**：[`code/03_mcp_multi_server.py`](./code/03_mcp_multi_server.py)  
**运行**：`python 06-mcp/code/03_mcp_multi_server.py`

**为什么这很强大：**
- ✅ 混合不同的传输类型（流式 HTTP + stdio）
- ✅ 组合来自不同服务的工具
- ✅ Agent 自动将查询路由到适当的工具
- ✅ 扩展到数十个服务器而无需更改 agent 代码
- ✅ 真实世界示例：一个 agent 中 GitHub + 日历 + 数据库 + 文档

**真实世界用例：**
- 文档（Context7）+ 数学（Calculator）+ 天气（API）
- GitHub（代码）+ 日历（调度）+ 数据库（数据查询）
- 统一界面中的公司内部工具 + 外部服务

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？
> 在编辑器中打开此文件并询问 Copilot：
> - "agent 如何决定使用哪个服务器的工具？"
> - "如果两个服务器有相同名称的工具会发生什么？"

### 预期输出

```
🌐 正在连接到多个 MCP 服务器...

🔧 正在从所有服务器获取工具...
✅ 从 2 个服务器获取了总共 4 个工具：

📚 来自 Context7（文档）：
   • resolve-library-id：将库名称转换为 Context7 ID
   • get-library-docs：检索库文档

🧮 来自本地计算器：
   • calculate：执行数学计算
   • convert_temperature：在不同单位之间转换温度

测试 1：数学问题（应使用计算器）

👤 用户：25 * 4 + 100 等于多少？
🤖 Agent：25 * 4 + 100 = 200

测试 2：文档问题（应使用 Context7）

👤 用户：如何使用 FastAPI 创建 REST API？获取文档。
🤖 Agent：FastAPI 是一个现代、快速的 Web 框架，用于 Python 构建 API...

💡 关键概念：
   • Agent 从所有连接的服务器接收工具
   • Agent 自动为每个任务选择正确的工具

✅ 所有 MCP 连接已关闭
```

---

### 示例 4：错误处理与生产模式

此示例展示了处理 MCP 失败的**最佳实践**，使用 LangChain 的内置重试功能。

**你将用到的关键代码：**
```python
import asyncio

# 创建模型
model = ChatOpenAI(
    model=os.getenv("AI_MODEL"),
    base_url=os.getenv("AI_ENDPOINT"),
    api_key=os.getenv("AI_API_KEY"),
)

agent = create_agent(model, tools)

# 带超时执行 - 防止无限期挂起
timeout_seconds = 30
response = await asyncio.wait_for(
    agent.ainvoke({"messages": [("human", query)]}),
    timeout=timeout_seconds
)
```

**代码**：[`code/04_mcp_error_handling.py`](./code/04_mcp_error_handling.py)  
**运行**：`python 06-mcp/code/04_mcp_error_handling.py`

**涵盖的模式：**
1. **LangChain 的 with_retry()** - 内置指数退避（无需自定义代码！）
2. **连接健康检查** - 监控 MCP 服务器可用性
3. **超时处理** - 防止无限期挂起
4. **优雅降级** - 当 MCP 不可用时继续运行
5. **回退策略** - 使用备用服务器或缓存数据
6. **正确清理** - 始终在 finally 块中关闭连接

**为什么使用 with_retry()？**
- ✅ 无需自定义重试循环
- ✅ 经生产测试的指数退避
- ✅ 适用于所有 LangChain 组件
- ✅ 更简单的代码，更少的 bug

**生产清单：**
- ✅ 使用 model.with_retry() 进行自动重试
- ✅ 请求超时
- ✅ 回退策略
- ✅ 健康监控
- ✅ 错误日志记录/指标
- ✅ 优雅降级

> **🤖 尝试使用 [GitHub Copilot](../docs/copilot.md) Chat：** 想进一步探索这段代码？
> 在编辑器中打开此文件并询问 Copilot：
> - "with_retry() 如何实现指数退避？"
> - "对于 MCP，我还应该考虑哪些其他生产模式？"

### 预期输出

```
🛡️  MCP 错误处理与重试模式

模式 1：主要 + 回退策略

📡 正在尝试主要服务器（Context7）...
🔄 正在尝试连接到 MCP 服务器...
✅ 已连接！获取了 2 个工具

🔧 正在从 MCP 服务器获取工具...
✅ 成功获取了 2 个工具

模式 2：使用 LangChain 内置的 with_retry()

✅ 模型已配置自动重试（最多 3 次尝试）
   - LangChain 自动处理指数退避
   - 无需自定义重试循环！

模式 3：带超时的查询执行

👤 用户：如何使用 Python 的 asyncio 库？获取最新文档。
🤖 Agent：Python 的 asyncio 库提供了使用协程编写单线程并发代码的基础设施...

模式 4：MCP 服务器健康检查

✅ MCP 服务器健康

🏥 健康状态：HEALTHY

💡 错误处理最佳实践：
   ✅ 使用 LangChain 的 with_retry() 进行自动指数退避
   ✅ 实现回退服务器以提高可用性

✅ MCP 连接已优雅关闭
```

---

## 🔧 额外 Agent 模式

### 示例 5：创建自定义 MCP 服务器

想要构建自己的 MCP 服务器来公开自定义工具？此示例展示了如何创建一个生产就绪的 MCP 服务器，任何 MCP 客户端都可以连接到它！

**为什么创建自定义服务器？**
- 将公司内部工具公开给 AI agent
- 将现有 API 包装在 MCP 标准中
- 为团队创建可重用的工具
- 与 MCP 生态系统共享你的工具

**你将用到的关键代码：**
```python
from mcp.server.fastmcp import FastMCP

# 创建 MCP 服务器
mcp = FastMCP("my-calculator")

@mcp.tool()
def calculate(expression: str) -> str:
    """
    执行数学计算。
    
    Args:
        expression: 要计算的数学表达式，如 '2 + 2'、'sqrt(16)'
    
    Returns:
        计算结果。
    """
    result = eval(expression, {"__builtins__": {}}, safe_namespace)
    return str(result)

# 使用 HTTP 传输运行
mcp.run(transport="streamable-http", port=3000)
```

**完整实现**：[`samples/basic_mcp_server.py`](./samples/basic_mcp_server.py) - 一个生产就绪的计算器 MCP 服务器，包含：
- 用于网络访问的流式 HTTP 传输
- 带有数学函数的安全表达式求值
- 正确的错误处理

**运行服务器**：
```bash
python 06-mcp/samples/basic_mcp_server.py
# 服务器在 http://localhost:3000/mcp 启动
```

**连接到你的自定义服务器**：
```python
client = MultiServerMCPClient({
    "myCalculator": {
        "transport": "streamable_http",
        "url": "http://localhost:3000/mcp"
    }
})
```

**最佳实践**：
- ✅ 使用描述性的工具名称和描述
- ✅ 验证输入参数
- ✅ 优雅地处理错误并返回有用的消息
- ✅ 添加日志记录以进行调试和监控
- ✅ 支持优雅关闭（信号处理）

**了解更多**：
- [MCP SDK 文档](https://modelcontextprotocol.io/docs) - 官方 SDK 参考
- [MCP 注册表](https://github.com/mcp) - MCP 服务器实现

---

### 工作原理

**与 Agent 入门的不同之处**：
1. **工具来源**：你从 MCP 服务器而不是手动创建工具
2. **工具发现**：`client.get_tools()` 从服务器获取所有可用工具
3. **工具执行**：MCP 客户端处理与远程服务器的通信
4. **相同的 create_agent() 模式**：agent 工作方式完全相同——只是工具来源变了！

**MCP 集成的优势**：
- ✅ **无需自定义集成代码** - MCP 处理连接
- ✅ **动态工具发现** - 服务器可以在不更改代码的情况下添加/移除工具
- ✅ **标准协议** - 适用于任何符合 MCP 的服务器
- ✅ **生产就绪** - 流式 HTTP 传输适用于远程部署的扩展

**设置 Context7**：

该示例可以直接使用公共 Context7 服务器——无需配置！代码自动连接到 `https://mcp.context7.com/mcp`。

**可选自定义**：
- 要改为使用本地 Context7 服务器，在 `.env` 文件中设置 `MCP_SERVER_URL=http://localhost:3000/mcp`，然后运行：
  ```bash
  npx -y @upstash/context7-mcp --transport http --port 3000
  ```
- 对于公共服务器的更高速率限制，在 [context7.com](https://context7.com) 获取 API 密钥并在代码中取消注释 `headers` 部分

---

## 🎓 关键要点

- **MCP 是一个通用标准** - 就像 AI 应用的 USB-C，一个协议适用于所有服务
- **两种传输类型满足不同需求**：
  - **流式 HTTP**：基于网络的通信，适用于本地或远程服务器
  - **stdio**：通过标准输入/输出流进行基于进程的通信
- **与 agent 无缝配合** - 相同你已学过的 `create_agent()` 模式，只是工具来源不同
- **多服务器能力** - 连接到数十个服务器，agent 智能选择正确的工具
- **生产模式很重要** - 始终实现错误处理、重试、超时和回退
- **动态工具发现** - 服务器可以在客户端代码不变的情况下添加/移除工具
- **创建你自己的服务器** - 公开公司工具、包装 API、与 MCP 生态系统共享
- **故障排除是关键** - 知道如何调试连接问题、传输问题和工具失败

---

## 🗺️ 概念地图

本章教你 MCP 如何标准化 AI 工具集成：

```mermaid
graph LR
    A[你的 Agent] --> B[MCP 客户端]
    B --> C[Context7 服务器]
    B --> D[GitHub 服务器]
    B --> E[自定义服务器]
    C --> F[文档工具]
    D --> G[GitHub 工具]
    E --> H[你的工具]
```

*一个客户端，多个服务器，标准化的协议——这就是 MCP 的力量。*

---

## 🏆 作业

准备好练习了吗？完成 [assignment.md](./assignment.md) 中的挑战！

作业包括：
1. **连接到 MCP 服务器** - 设置 Context7 集成
2. **构建多服务器 Agent** - 连接到多个 MCP 服务器
3. **自定义工具集成**（附加题）- 将 MCP 工具与手动工具结合

---

## 📚 额外资源

- [MCP 入门](https://github.com/microsoft/mcp-for-beginners) - MCP 完整课程
- [模型上下文协议](https://modelcontextprotocol.io/) - 官方 MCP 规范和文档
- [LangChain MCP 适配器](https://pypi.org/project/langchain-mcp-adapters/) - LangChain Python MCP 集成包
- [MCP 注册表](https://github.com/mcp) - 探索可用的 MCP 服务器
- [Context7 MCP 服务器](https://github.com/upstash/context7) - 本章使用的文档服务器

---

## 🚀 下一步

做得好！你已经学会了如何使用**模型上下文协议（MCP）**将 AI agent 连接到外部服务——一种标准化的方式，无需为每个服务编写自定义实现即可集成工具。

### 在 MCP 基础上构建

**你的 agent 现在可以使用来自外部服务的工具，但如何搜索你自己的文档和知识库呢？** 在接下来的章节中，你将学习：

1. **文档、嵌入与语义搜索** - 处理文档、创建嵌入并构建语义搜索能力
2. **构建 Agentic RAG 系统** - 将 agent 与文档检索相结合，构建智能问答系统

---

## 🐛 故障排除

使用 MCP 时可能遇到的常见问题：

### "无法连接到 MCP 服务器"或连接超时

**原因**：MCP 服务器未运行、无法访问或位于防火墙后面

**修复方法**：

1. **对于流式 HTTP 传输**：验证 URL 正确且服务器正在运行：
```python
# 首先手动测试端点
url = "https://mcp.context7.com/mcp"
print(f"正在测试到 {url} 的连接...")
```

2. **对于 stdio 传输**：检查服务器文件路径是否正确：
```python
# 使用绝对路径或验证相对路径
from pathlib import Path
server_path = Path(__file__).parent / "servers" / "stdio_calculator_server.py"
print(f"服务器路径：{server_path}")
# 在连接之前确保文件存在
```

3. **添加连接超时和重试逻辑**（参见示例 4）：
```python
# 使用 asyncio 实现超时
import asyncio
tools = await asyncio.wait_for(client.get_tools(), timeout=10.0)
```

---

### "MCP 服务器未返回工具"

**原因**：服务器正在运行但未公开任何工具，或授权失败

**修复方法**：

1. **检查服务器日志**中是否有工具注册错误
2. **验证认证**，如果服务器需要 API 密钥：
```python
client = MultiServerMCPClient({
    "context7": {
        "transport": "streamable_http",
        "url": "https://mcp.context7.com/mcp",
        "headers": {
            "Authorization": f"Bearer {os.getenv('CONTEXT7_API_KEY')}"  # 添加认证头
        }
    }
})
```

3. **直接测试服务器**，使用简单的 MCP 客户端来隔离问题

---

### stdio 服务器"模块未找到"

**原因**：服务器文件路径不正确或服务器依赖未安装

**修复方法**：

1. **验证路径解析**：
```python
from pathlib import Path

server_path = Path(__file__).parent / "servers" / "stdio_calculator_server.py"
print(f"服务器存在：{server_path.exists()}")
```

2. **检查服务器文件是否存在**：
```bash
# 验证服务器文件存在
ls 06-mcp/code/servers/stdio_calculator_server.py

# 注意：stdio 服务器通过传输运行，不是手动运行。
# 它们通过 stdin/stdout 管道进行通信。
```

3. **确保所有服务器依赖**已在项目中安装

---

### Agent 不使用 MCP 工具

**原因**：工具未正确传递给 agent，或工具描述不清晰

**修复方法**：

1. **验证工具被检索并传递给 agent**：
```python
tools = await client.get_tools()
print(f"获取了 {len(tools)} 个工具：", [t.name for t in tools])

agent = create_agent(model, tools)  # 确保工具数组在此传递
```

2. **检查工具描述是否清晰** - 模糊的描述会让 agent 感到困惑：
```python
# 工具应具有清晰、具体的描述
# MCP 服务器应公开描述良好的工具
```

3. **在查询中使用明确的工具请求测试**：
```python
query = "使用 calculate 工具计算 5 * 10"
# 明确的请求有助于验证工具是否可访问
```

---

### "会话终止"或"传输关闭"错误

**原因**：MCP 连接意外关闭或发生超时

**修复方法**：

1. **使用 try/finally 实现正确清理**：
```python
client = MultiServerMCPClient(config)
try:
    # 使用 MCP 客户端
    tools = await client.get_tools()
    # ... 使用 agent ...
finally:
    # Python MCP 客户端自动处理清理
    pass
```

2. **优雅地处理连接失败**（参见示例 4 了解重试模式）

3. **对于 stdio 传输**：确保子进程不会崩溃：
```bash
# 检查服务器日志是否有错误
# 使用 stdio 传输时，服务器会记录到 stderr
```

---

### 多个 MCP 服务器冲突或工具同名

**原因**：不同的服务器公开了具有相同名称的工具

**修复方法**：

1. **MCP 自动按服务器命名空间工具**，但如果冲突发生：
```python
# 检查哪个服务器提供哪个工具
for tool in tools:
    print(f"工具：{tool.name}，描述：{tool.description}")
```

2. **依赖工具描述** - agent 使用描述来选择正确的工具

3. **考虑在你的 MCP 服务器实现中重命名工具**，如果冲突有问题

---

### stdio 传输的性能问题

**原因**：子进程启动开销或通信延迟

**修复方法**：

1. **根据架构需求选择传输方式**：
```python
# 如果 MCP 服务器需要网络可访问（跨进程/机器共享）：
http_config = {"transport": "streamable_http", "url": "https://api.myserver.com/mcp"}

# 如果 MCP 服务器与客户端进程紧密集成：
stdio_config = {"transport": "stdio", "command": "python", "args": ["server.py"]}
```

2. **考虑保持服务器进程存活**以进行重复调用（高级）

3. **缓存工具列表**如果它们在调用之间不改变

---

## 📦 依赖

```bash
pip install langchain langchain-openai langchain-mcp-adapters mcp python-dotenv
```

---

## 🗺️ 导航

[← 上一章：Agent 入门](../05-agents/README.md) | [返回主页](../README.md) | [下一章：文档、嵌入与语义搜索 →](../07-documents-embeddings-semantic-search/README.md)

---

## 💬 有问题或卡住了？

如果你遇到问题或对构建 AI 应用有任何疑问，请加入：

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Microsoft_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

如果你有产品反馈或在构建过程中遇到错误，请访问：

[![Microsoft Foundry 开发者论坛](https://img.shields.io/badge/GitHub-Microsoft_Foundry_开发者论坛-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)
