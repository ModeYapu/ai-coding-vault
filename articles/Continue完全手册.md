---
title: Continue 完全手册
tags: [continue, opensource, local, customization]
created: 2026-02-27
---

# Continue 完全手册

> [!abstract] 概述
> Continue 是开源的AI编程助手，支持多种模型，可本地部署，高度可定制

---

## 为什么选择 Continue

### 核心优势

✅ **完全开源**
- MIT许可证
- 社区驱动
- 透明可控

✅ **模型自由**
- 支持多种LLM
- 本地模型
- 云端模型
- 自定义模型

✅ **隐私保护**
- 本地部署
- 数据不出本地
- 完全控制

✅ **高度定制**
- 自定义命令
- 自定义规则
- 灵活配置

---

## 安装配置

### VS Code 安装

```
1. 打开扩展市场
2. 搜索 "Continue"
3. 点击安装
4. 重启VS Code
```

### 初始配置

**config.json**
```json
{
  "models": [
    {
      "title": "Claude 3.5 Sonnet",
      "provider": "anthropic",
      "model": "claude-3-5-sonnet-20241022",
      "apiKey": "${ANTHROPIC_API_KEY}"
    },
    {
      "title": "GPT-4o",
      "provider": "openai",
      "model": "gpt-4o",
      "apiKey": "${OPENAI_API_KEY}"
    },
    {
      "title": "Ollama - DeepSeek",
      "provider": "ollama",
      "model": "deepseek-coder:33b"
    }
  ],
  
  "tabAutocompleteModel": {
    "title": "StarCoder2",
    "provider": "ollama",
    "model": "starcoder2:3b"
  },
  
  "embeddingsProvider": {
    "provider": "ollama",
    "model": "nomic-embed-text"
  }
}
```

---

## 支持的模型

### 云端模型

**OpenAI**
```json
{
  "title": "GPT-4o",
  "provider": "openai",
  "model": "gpt-4o",
  "apiKey": "your-key"
}
```

**Anthropic**
```json
{
  "title": "Claude 3.5 Sonnet",
  "provider": "anthropic",
  "model": "claude-3-5-sonnet-20241022",
  "apiKey": "your-key"
}
```

**Google**
```json
{
  "title": "Gemini Pro",
  "provider": "google",
  "model": "gemini-pro",
  "apiKey": "your-key"
}
```

### 本地模型

**Ollama**
```json
{
  "title": "DeepSeek Coder",
  "provider": "ollama",
  "model": "deepseek-coder:33b"
}
```

**LM Studio**
```json
{
  "title": "Local Model",
  "provider": "lmstudio",
  "model": "local-model"
}
```

### 推荐组合

```
快速补全:  StarCoder2 3B (本地)
日常编码:  DeepSeek Coder 33B (本地)
复杂任务:  Claude 3.5 Sonnet (云端)
学习研究:  Qwen2.5 Coder 7B (本地)
```

---

## 核心功能

### 1. 代码补全

**Tab补全**
```python
def calculate_average(numbers):
    # Tab 自动补全
    pass
```

**配置**
```json
{
  "tabAutocompleteModel": {
    "title": "StarCoder2 3B",
    "provider": "ollama",
    "model": "starcoder2:3b"
  },
  "tabAutocompleteOptions": {
    "debounceDelay": 300,
    "maxTokens": 500
  }
}
```

### 2. Chat 对话

**快捷键**
```
Cmd+L    打开Chat
Cmd+I    内联编辑
```

**使用**
```
用户: 解释这段代码
用户: 优化这个函数
用户: 添加错误处理
```

### 3. 命令系统

**内置命令**
```
/comment    生成注释
/test       生成测试
/debug      调试帮助
/refactor   重构建议
```

**自定义命令**
```json
{
  "customCommands": [
    {
      "name": "review",
      "prompt": "审查选中的代码，指出问题并给出改进建议"
    },
    {
      "name": "docstring",
      "prompt": "为函数生成Google风格的docstring"
    },
    {
      "name": "typehints",
      "prompt": "为代码添加类型注解"
    }
  ]
}
```

### 4. 代码库索引

**配置**
```json
{
  "contextProvider": {
    "provider": "codebase",
    "options": {
      "embeddingsProvider": {
        "provider": "ollama",
        "model": "nomic-embed-text"
      }
    }
  }
}
```

**使用**
```
@codebase 搜索相关代码
```

---

## 高级配置

### 自定义规则

**.continue/rules.md**
```markdown
# 项目规则

## 代码风格
- 使用类型注解
- 遵循Google Python Style Guide
- 最大行长度: 88

## 最佳实践
- 所有函数需要docstring
- 使用Pydantic做数据验证
- 异步函数优先

## 禁止
- 不使用global变量
- 不硬编码配置
- 不忽略类型检查
```

### 上下文提供者

```json
{
  "contextProviders": [
    {
      "name": "codebase",
      "params": {}
    },
    {
      "name": "openFiles",
      "params": {}
    },
    {
      "name": "file",
      "params": {}
    },
    {
      "name": "git",
      "params": {}
    }
  ]
}
```

### 模型切换

**快捷切换**
```
Cmd+Shift+P → "Continue: Select Model"
```

**自动切换**
```json
{
  "modelSelection": {
    "autocomplete": "starcoder2:3b",
    "chat": "deepseek-coder:33b",
    "complex": "claude-3-5-sonnet"
  }
}
```

---

## 本地部署

### Ollama 集成

**安装 Ollama**
```bash
# macOS/Linux
curl -fsSL https://ollama.com/install.sh | sh

# 启动服务
ollama serve
```

**下载模型**
```bash
# DeepSeek Coder
ollama pull deepseek-coder:33b

# StarCoder2 (补全)
ollama pull starcoder2:3b

# Embedding模型
ollama pull nomic-embed-text
```

**配置 Continue**
```json
{
  "models": [
    {
      "title": "DeepSeek Coder 33B",
      "provider": "ollama",
      "model": "deepseek-coder:33b"
    }
  ]
}
```

### 完全离线配置

```json
{
  "models": [
    {
      "title": "Local DeepSeek",
      "provider": "ollama",
      "model": "deepseek-coder:33b"
    }
  ],
  
  "tabAutocompleteModel": {
    "title": "Local StarCoder",
    "provider": "ollama",
    "model": "starcoder2:3b"
  },
  
  "embeddingsProvider": {
    "provider": "ollama",
    "model": "nomic-embed-text"
  },
  
  "disableTelemetry": true
}
```

---

## 最佳实践

### 1. 模型选择策略

```python
# 简单补全 → StarCoder2 3B
def add(a, b):
    return a + b

# 中等复杂度 → DeepSeek Coder 33B
def process_data(data):
    # 复杂逻辑
    pass

# 高度复杂 → Claude 3.5 Sonnet
def design_architecture():
    # 架构设计
    pass
```

### 2. 配置优化

**性能优先**
```json
{
  "tabAutocompleteOptions": {
    "debounceDelay": 200,
    "maxTokens": 300
  }
}
```

**质量优先**
```json
{
  "tabAutocompleteOptions": {
    "debounceDelay": 500,
    "maxTokens": 800
  }
}
```

### 3. 工作流集成

**Git工作流**
```json
{
  "customCommands": [
    {
      "name": "commit",
      "prompt": "根据当前git diff生成规范的commit message"
    },
    {
      "name": "review-pr",
      "prompt": "审查当前分支的所有改动"
    }
  ]
}
```

---

## 与其他工具对比

### Continue vs Cursor

| 方面 | Continue | Cursor |
|------|----------|--------|
| 开源 | ✅ | ❌ |
| 价格 | 免费 | $20/月 |
| 模型选择 | 极灵活 | 有限 |
| 本地部署 | 完美 | 有限 |
| 用户体验 | 良好 | 优秀 |
| Agent模式 | ❌ | ✅ |

### Continue vs Copilot

| 方面 | Continue | Copilot |
|------|----------|---------|
| 开源 | ✅ | ❌ |
| 价格 | 免费 | $10/月 |
| 本地模型 | ✅ | ❌ |
| 生态 | 新兴 | 成熟 |
| 企业支持 | 有限 | 强 |

---

## 常见问题

### Q: 本地模型性能不够？

> [!answer]
> 1. 升级硬件（GPU/内存）
> 2. 使用量化模型（Q4）
> 3. 选择更小的模型（7B/13B）
> 4. 混合使用（本地+云端）

### Q: 如何保护API密钥？

> [!answer]
> ```json
> {
>   "models": [
>     {
>       "title": "Claude",
>       "provider": "anthropic",
>       "apiKey": "${ANTHROPIC_API_KEY}"  // 环境变量
>     }
>   ]
> }
> ```

### Q: 补全速度慢？

> [!answer]
> 1. 使用更小的补全模型
> 2. 减少 maxTokens
> 3. 增加 debounceDelay
> 4. 使用本地模型

---

## 相关链接

- [[AI-Coding-完全指南]]
- [[本地模型部署指南]]
- [[工具深度对比]]
- [Continue官网](https://continue.dev)

---

#continue #opensource #local
