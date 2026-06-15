# 课程设置

欢迎！在深入学习使用 LangChain 构建 AI 应用之前，让我们先准备好你的开发环境。本章将引导你设置开发环境，并获取 GitHub token 以便免费访问 AI 模型（你也可以使用 Microsoft Foundry）。在本章结束时，你将拥有开始使用 LangChain 构建所需的一切。

## 前置条件

- GitHub 账号（免费）
- 基本的命令行知识
- 文本编辑器或 IDE

---

## 📖 工作坊类比

**就像在制作家具之前先设置好工作坊一样，你需要在构建 AI 应用之前准备好开发环境。**

你将设置开发环境，获取 AI 模型访问权限，并配置你的工具。这确保你拥有坚实的基础和顺畅的开发体验。让我们准备好你的工作坊——只需 15 分钟！

## 访问模型：Github Models vs Microsoft Foundry

对于本课程，你可以使用 GitHub Models 或 Microsoft Foundry 来访问 LLM。要开始使用，我们推荐使用 Github Models。

### 为什么选择 GitHub Models？

- ✅ **免费**：不需要信用卡
- ✅ **强大**：访问 GPT-5、GPT-5-mini 等模型
- ✅ **简单**：使用你现有的 GitHub 账号
- ✅ **学习**：非常适合本课程！

虽然 GitHub Models 是本课程的一个很好的选择，但如果你有 Azure 订阅，你可以使用 Microsoft Foundry 具有企业功能的生产级 AI 应用。如果你是 Azure 新用户，你还可以通过[在此注册](https://azure.microsoft.com/pricing/purchase-options/azure-account/?cid=msft_devrel-yt)获得带有 200 美元的免费 Azure 账号。

---

## 安装选项

从以下选项中选择一个来设置你的开发环境。最简单的入门方式是 GitHub Codespaces，因为它会为你设置好所有工具，但你也可以在本地设置：

1. [**GitHub Codespaces**](#github-codespaces)：使用基于云的开发环境（**推荐**）
2. [**本地开发**](#本地开发)：在你的机器上设置环境。

---

## GitHub Codespaces

### 步骤 1：为本课程打开 Codespace

你可以在 GitHub Codespaces 中打开此课程。下面的按钮将带你到一个页面，页面上有一个绿色按钮写着 `CREATE A CODESPACE`。点击该按钮并等待 codespace 加载。加载完成后，浏览器中将打开一个基于 Web 的 VS Code 实例。

[![在 GitHub Codespaces 中打开](https://github.com/codespaces/badge.svg)](https://codespaces.new/microsoft/langchain-for-beginners)

终端应自动打开，你应该在用户名前面看到 `(.venv)`。这表明 Python 虚拟环境已激活。该环境已安装了本课程所需的所有 Python 包。

---

### 步骤 2：检查你的 `.env` 文件

在 Codespaces 中，所有环境变量会自动为你设置。
默认使用 GitHub Models，提供免费的 AI 模型访问。要使用 Github Models，你需要一个个人访问 token。在 Codespaces 中，此 token、正确的端点和模型将自动添加到你的 `.env` 文件中。

确保你的 `.env` 文件存在并检查它是否包含这些必需变量。

**对于 GitHub Models（免费）：**

```bash
AI_API_KEY=your_personal_token_will_show_up_here
AI_ENDPOINT=https://models.inference.ai.azure.com
AI_MODEL=gpt-5-mini
```

**替代方案：Microsoft Foundry：**

如果你有 Azure 订阅，你可以使用 Microsoft Foundry 获得生产级 AI 应用和更多 token。有关部署模型和配置环境的详细说明，请参阅 [Azure 设置附录](./APPENDIX.md#azure-ai-foundry-设置)。

就是这些 🎉 你现在可以继续 [测试你的设置](#测试你的设置)。

---

## 本地开发

### 步骤 1：安装 Python

你需要 **Python 3.10 或更高版本**来运行 LangChain v1 应用。

#### 检查是否已安装 Python

```bash
python --version
# 或
python3 --version
```

如果你看到 Python 3.10 或更高版本，就准备好了！跳到 [步骤 2](#步骤-2克隆仓库)。如果不是：

#### 安装 Python

1. 访问 [python.org](https://www.python.org/downloads/)
2. 下载适用于你操作系统的 Python 3.10+
3. 按照安装说明操作（确保在 Windows 上勾选"Add Python to PATH"）
4. 验证安装：

```bash
python --version  # 应显示 3.10 或更高版本
pip --version     # 应显示 pip 版本
```

---

### 步骤 2：克隆仓库

```bash
# 克隆课程仓库
git clone https://github.com/microsoft/langchain-for-beginners

# 导航到项目目录
cd langchain-for-beginners

# 创建虚拟环境
python -m venv venv

# 激活虚拟环境
# Mac/Linux：
source venv/bin/activate
# Windows：
venv\Scripts\activate

# 安装依赖
pip install -r requirements.txt
```

这将安装所有必需的包，包括：

- `langchain-openai` - OpenAI 兼容的模型集成
- `langchain-core` - 核心 LangChain 功能
- `langchain` - 主要 LangChain 包，包含额外工具
- `langchain-azure-ai` - Azure 特定的 LangChain 集成
- `python-dotenv` - API 密钥的环境变量管理

---

### 步骤 3：创建 GitHub 个人访问 Token

GitHub Models 提供对强大 AI 模型的免费访问——你只需要一个个人访问 token。

#### 创建你的 Token

1. **访问**：https://github.com/settings/tokens/new
2. **Token 名称**：`langchain-course`（或你喜欢的任何名称）
3. **过期时间**：选择你的偏好（学习推荐 90 天）
4. **范围/权限**：
   - ✅ GitHub Models 不需要任何权限！
   - 你可以不勾选任何复选框
5. **点击**："Generate token"
6. **⚠️ 重要**：立即复制你的 token 并暂时保存到文本文件！你将在下一步需要它。

### 步骤 4：配置环境变量

#### 创建 `.env` 文件

**Mac、Linux、Windows 上的 WSL：**

```bash
cp .env.example .env
```

**Windows 命令提示符：**

```bash
# Windows 命令提示符
copy .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
```

#### 编辑 `.env` 文件

在文本编辑器中打开 `.env` 并配置你的 AI 提供商。

**对于 GitHub Models（免费）：**

```bash
AI_API_KEY=ghp_your_github_token_here
AI_ENDPOINT=https://models.inference.ai.azure.com
AI_MODEL=gpt-5-mini
```

**将 `ghp_your_github_token_here` 替换为你的实际 GitHub token！**

**替代方案：Microsoft Foundry：**

如果你有 Azure 订阅，你可以使用 Microsoft Foundry 获得生产级 AI 应用。有关部署模型和配置环境的详细说明，请参阅 [Azure 设置附录](./APPENDIX.md#azure-ai-foundry-设置)。

## 测试你的设置

让我们验证一切是否正常！

### 运行测试

在项目根目录的终端中运行以下命令：

```bash
python scripts/test_setup.py
```

**预期输出：**

```bash
🚀 正在测试 AI 提供商连接...

✅ 成功！你的 AI 提供商正常工作！
   提供商：https://models.inference.ai.azure.com
   模型：gpt-5-mini

模型响应：安装成功！

🎉 你已准备好开始课程！
```

如果你看到这个，一切就绪！如果没有，请查看下面的故障排除部分。

---

## ✅ 安装清单

在开始课程之前，确保你有：

对于 Codespaces：

- [ ] Codespace 和终端已打开
- [ ] 一个包含预期变量的 `.env`
- [ ] 测试脚本成功运行

对于本地开发：

- [ ] Python 3.10+ 已安装
- [ ] 项目已克隆且虚拟环境已创建
- [ ] 依赖已安装（`pip install -r requirements.txt`）
- [ ] 如果使用 GitHub Models，已创建 GitHub Personal Access Token。如果使用 Microsoft Foundry，确保模型已部署且有 API 密钥和端点。
- [ ] `.env` 文件已配置你的 token（如果使用 Microsoft Foundry 则为密钥）和端点
- [ ] 测试脚本成功运行
- [ ] VS Code 已安装（可选但推荐）

---

## 🎯 下一步？

一切准备就绪！是时候构建你的第一个 AI 应用了。

**👉 继续到 [LangChain 入门](../01-introduction/README.md)**

---

## 📚 额外资源

- [GitHub Models 文档](https://github.com/marketplace/models)
- [Python 文档](https://docs.python.org/3/)
- [LangChain Python 文档](https://python.langchain.com/)

---

## 🗺️ 导航

[返回主页](../README.md) | [下一章：LangChain 入门 →](../01-introduction/README.md)

---

## 💬 有问题？

如果你遇到问题或对构建 AI 应用有任何疑问，请加入：

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_社区_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

如果你有产品反馈或在构建过程中遇到错误，请访问：

[![Microsoft Foundry 开发者论坛](https://img.shields.io/badge/GitHub-Azure_AI_Foundry_开发者论坛-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)

如果你在课程资料中遇到问题，请在 GitHub 仓库中提交 issue：

[![课程 Issues](https://img.shields.io/badge/GitHub-LangChain_for_Beginners_Issues-blue?style=for-the-badge&logo=github&color=green&logoColor=fff)](https://github.com/microsoft/langchain-for-beginners/issues)
