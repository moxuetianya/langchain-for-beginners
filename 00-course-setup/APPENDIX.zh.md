# 附录

## Microsoft Foundry 设置

对于本课程，你可以使用 GitHub Models 或 Microsoft Foundry 来访问 LLM。虽然 GitHub Models 对许多用户来说是一个很好的选择，但如果你有 Azure 订阅，你可以使用 Microsoft Foundry 获得具有企业功能的生产级 AI 应用。如果你是 Azure 新用户，你可以通过[在此注册](https://azure.microsoft.com/pricing/purchase-options/azure-account/?cid=msft_devrel-yt)获得带有 200 美元的免费 Azure 账号。本附录将指导你设置 Microsoft Foundry 项目并为本课程部署模型。

## 逐步设置

你可以按照以下步骤在 Microsoft Foundry 中部署模型，或访问 [部署 Azure OpenAI 模型快速入门](https://learn.microsoft.com/azure/ai-foundry/quickstarts/get-started-code?tabs=azure-ai-foundry)，它也会指导你完成整个过程。

### 1. 创建 Microsoft Foundry 项目

1. 访问 [Microsoft Foundry 门户](https://ai.azure.com/)
2. 使用你的 Azure 账号登录
3. 点击 **+ 新建项目**
4. 填写项目详情：
   - **项目名称**：`langchain-course`（或你喜欢的名称）
   - **订阅**：选择你的 Azure 订阅
   - **资源组**：新建或选择现有
   - **区域**：选择离你较近的区域（例如，East US、West Europe）
5. 点击 **创建**（门户将自动设置必要的资源）

### 2. 部署所需模型

你需要在 Foundry 中部署两个模型进行本课程学习：

**部署 gpt-5-mini 和 gpt-5（聊天模型）：**

1. 在你的项目中，转到左侧导航栏中的 **模型 + 终结点**
2. 点击 **+ 部署模型** → **部署基础模型**
3. 搜索并选择 **gpt-5-mini**
4. 点击 **确认**
5. 配置部署：
   - **部署名称**：`gpt-5-mini`（保持此名称以保持一致）
   - **模型版本**：选择最新的可用版本
   - **部署类型**：Global Standard
   - 点击 **部署**
6. 等待部署完成
7. 按照相同的流程也部署 `gpt-5`

> **为什么部署两个模型？** `gpt-5-mini` 在课程中用于大多数示例（它更快且更具成本效益）。`gpt-5` 在第 1 章中用于模型比较练习，以展示模型之间的性能和能力差异。

**部署文本嵌入模型：**

1. 再次点击 **+ 部署模型** → **部署基础模型**
2. 搜索并选择 **text-embedding-3-small**
3. 点击 **确认**
4. 配置部署：
   - **部署名称**：`text-embedding-3-small`（保持此名称）
   - **模型版本**：选择最新的可用版本
   - **部署类型**：Global Standard
   - 点击 **部署**
5. 等待部署完成

### 3. 获取你的配置值

部署模型后，你需要两条信息：

1. **API 密钥**：
   - 在你的项目中，转到左侧导航栏中的 **概述**
   - 找到 **终结点和密钥**
   - 找到你的 **API 密钥**

2. **终结点 URL**：
   - 找到 **Azure OpenAI** → **Azure OpenAI 终结点**值（类似于：`https://your-resource.openai.azure.com`）

### 4. 将 API 密钥和终结点添加到你的 `.env` 文件

确保在终结点 URL 末尾添加 `/openai/v1`。

```bash
# Microsoft Foundry 配置
AI_API_KEY=your_azure_api_key_here
AI_ENDPOINT=https://your-resource.openai.azure.com/openai/v1
AI_MODEL=gpt-5-mini
```

**将 `your_azure_api_key_here` 替换为你的实际 Azure API 密钥并更新终结点 URL！**

### 为什么选择 Microsoft Foundry？

- ✅ **生产就绪**：企业级基础设施和 SLA
- ✅ **更高限制**：比免费层每分钟更多的请求
- ✅ **额外功能**：私有终结点、内容过滤、监控
- ✅ **Azure 集成**：与其他 Azure 服务无缝配合

---

## 返回课程设置

完成 Azure 设置后，返回 [主设置指南](./README.md) 并继续测试你的设置。

## 🐛 故障排除

**解决方案**：

1. 确保 `.env` 文件存在于项目根目录中
2. 检查 `.env` 是否包含所有必需变量：
   - `AI_API_KEY=your_key`
   - `AI_ENDPOINT=your_endpoint_url`
   - `AI_MODEL=gpt-5-mini`
3. 值周围不需要引号
4. `=` 前后没有空格

### 问题："401 Unauthorized"或"Invalid token"

**解决方案**：

1. 创建一个新的 GitHub Personal Access Token
2. 确保你复制了完整的 token
3. Token 应以 `ghp_` 或 `github_pat_` 开头
4. 检查 `.env` 文件中是否有多余的空格

### 问题：速率限制错误

**解决方案**：GitHub Models 有速率限制。如果你遇到了：

- 等待几分钟
- 限制会快速重置
- 如果你完成了上面的可选设置，可以改用 Microsoft Foundry
