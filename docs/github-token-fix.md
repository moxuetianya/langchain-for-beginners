# GitHub Models Token 401 错误修复记录

## 错误现象

执行 `python3 01_hello_world.py` 报错：

```
openai.AuthenticationError: Error code: 401 - {'error': {'code': 'unauthorized', 'message': 'The `models` permission is required to access this endpoint'}}
```

## 诊断过程

1. 通过 playwright-cli CDP 连接已登录的 Chrome 浏览器
2. 导航到 GitHub Settings > Developer Settings > Fine-grained tokens
3. 检查 `langchain` token 的权限配置，发现：
   - Repository access: 无
   - Repository permissions: 无
   - User permissions: 无
   - **Models 权限: 未授予** ← 根因

## 根因分析

GitHub Models API 要求 fine-grained PAT 必须拥有 **Models** 权限。之前的 `langchain` token 创建时未添加该权限，导致 API 返回 401。

**注意：** GitHub fine-grained token 创建后**无法追加权限**，只能删除重建。

## 修复步骤

### 1. 创建新的 fine-grained token

- 导航到 https://github.com/settings/personal-access-tokens/new
- Token name: `langchain-models`
- Resource owner: `moxuetianya`
- Expiration: 30 days
- Repository access: Public repositories (默认)
- **Account permissions > Add permissions > Models → Access: Read-only**

### 2. 获取新 token

```
github_pat_11AD5OXLQ0uUa77pMhYJbc_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 3. 更新 .env 配置

```bash
# .env 关键变更
AI_API_KEY=<新 token>
AI_MODEL=gpt-4o-mini    # gpt-5-mini 在 GitHub Models 上不可用，改用 gpt-4o-mini
```

### 4. 验证

```bash
python3 01_hello_world.py
# 🤖 AI Response: LangChain is a framework designed to...
# ✅ Success!
```

## 注意事项

- `gpt-5-mini` 模型名称在 GitHub Models 上不存在，可用模型包括 `gpt-4o-mini`、`gpt-4o` 等
- Classic token 无需添加 Models 权限，对学习场景可能更方便
- Fine-grained token 的 token 值在创建后只显示一次，务必及时复制保存

## 环境信息

- Python 虚拟环境: `/home/peter/.venv`
- 运行命令: `/home/peter/.venv/bin/python3`
- 日期: 2026-06-15
