---
title: Cursor 完全手册
tags: [cursor, ide, coding, productivity]
created: 2026-02-27
---

# Cursor 完全手册

> [!abstract] 概述
> Cursor 是基于 VS Code 的 AI 原生 IDE，提供最佳的 AI 编程体验。本手册涵盖从入门到精通的所有内容。

## 快速开始

### 安装与配置

1. **下载安装**
   - 访问 cursor.sh
   - 下载对应平台版本
   - 支持导入 VS Code 配置

2. **API 配置**
   ```json
   // settings.json
   {
     "cursor.aiProvider": "anthropic",
     "cursor.model": "claude-3-5-sonnet",
     "cursor.apiKey": "your-key-here"
   }
   ```

3. **快捷键**
   - `Cmd+K`: 内联编辑
   - `Cmd+L`: 打开 Chat
   - `Cmd+I`: Composer 模式

---

## 核心功能

### 1. 内联编辑 (Inline Edit)

> [!tip] 快速修改代码

**基本用法**
```python
# 选中代码，按 Cmd+K
def process_data(data):
    # 输入: "添加错误处理和日志"
    pass

# Cursor 自动生成:
import logging

def process_data(data):
    """处理数据，包含错误处理和日志"""
    try:
        logger.info(f"开始处理数据，共 {len(data)} 条")
        result = []
        for item in data:
            # 处理逻辑
            result.append(processed_item)
        logger.info("数据处理完成")
        return result
    except Exception as e:
        logger.error(f"数据处理失败: {e}")
        raise
```

**高级技巧**
- 提供上下文：`"参考 @auth.py 的错误处理方式"`
- 指定风格：`"使用函数式编程风格"`
- 添加约束：`"不使用第三方库"`

### 2. Chat 模式

> [!example] 代码对话

```
用户: 解释这段代码的工作原理
Cursor: 这段代码实现了...

用户: 有什么性能问题？
Cursor: 主要问题是...

用户: 如何优化？
Cursor: 建议...
```

**Chat 最佳实践**
```markdown
# 提问模板

**背景**: [项目背景]
**问题**: [具体问题]
**期望**: [期望的解决方案]
**约束**: [技术栈/限制条件]

示例：
**背景**: 这是一个电商平台的订单处理系统
**问题**: 订单处理速度慢，平均需要5秒
**期望**: 优化到1秒以内
**约束**: 使用 Python + PostgreSQL，不能更换技术栈
```

### 3. Composer 模式

> [!info] 多文件协同编辑

**基本操作**
1. `Cmd+I` 打开 Composer
2. 描述需求
3. Cursor 自动修改多个文件
4. 预览改动
5. 接受或拒绝

**示例场景**

```
用户输入:
"添加用户权限系统：
- 创建 roles 表
- 在 User 模型中添加 role 字段
- 实现 permission decorator
- 更新相关测试"

Cursor 会：
1. 创建 migrations/add_roles_table.py
2. 修改 models/user.py
3. 创建 utils/permissions.py
4. 更新 tests/test_user.py
```

---

## 高级功能

### 1. 代码库索引

> [!important] 让 AI 理解整个项目

```bash
# 手动索引
Cmd+Shift+P -> "Cursor: Index Codebase"

# 配置索引
{
  "cursor.indexing.enabled": true,
  "cursor.indexing.exclude": [
    "**/node_modules/**",
    "**/dist/**"
  ]
}
```

**使用索引**
- `@` 引用文件：`@auth.py 参考这个实现`
- `#` 搜索符号：`#UserService 找到这个类`
- 全局搜索：`Cmd+Shift+F`

### 2. Rules for AI

> [!tip] 自定义 AI 行为

```yaml
# .cursorrules
project:
  name: "My E-commerce Platform"
  tech_stack: "Python, FastAPI, PostgreSQL"
  
coding_style:
  formatter: "black"
  linter: "ruff"
  max_line_length: 88
  
preferences:
  - "优先使用类型注解"
  - "所有函数都需要 docstring"
  - "使用 Pydantic 做数据验证"
  - "遵循 Google Python Style Guide"
  
prohibited:
  - "不要使用 global 变量"
  - "不要硬编码配置"
```

### 3. Tab 补全增强

> [!example] 智能补全

```python
# 输入函数签名
def calculate_discount(price: float, customer_level: str) -> float:
    # Tab 自动补全实现
    """
    根据客户等级计算折扣价格
    
    Args:
        price: 原价
        customer_level: 客户等级 (bronze/silver/gold)
    
    Returns:
        折扣后的价格
    """
    discounts = {
        'bronze': 0.95,
        'silver': 0.90,
        'gold': 0.85
    }
    return price * discounts.get(customer_level, 1.0)
```

---

## 工作流优化

### 1. 快速开发流程

```
1. 使用 Chat 规划架构
   ↓
2. 用 Composer 生成初始代码
   ↓
3. 内联编辑完善细节
   ↓
4. Tab 补全加速编码
   ↓
5. Chat 审查代码质量
```

### 2. 重构工作流

```
1. Chat: "分析这个模块的问题"
   ↓
2. Chat: "提出重构方案"
   ↓
3. Composer: 执行重构
   ↓
4. Chat: "生成测试用例"
   ↓
5. 内联编辑: 优化细节
```

### 3. Debug 工作流

```
1. Chat: "这个 bug 可能的原因"
   ↓
2. 内联编辑: 添加调试日志
   ↓
3. 运行测试
   ↓
4. Chat: "根据日志分析问题"
   ↓
5. 内联编辑: 修复问题
```

---

## 性能优化

### 配置优化

```json
{
  // 性能相关配置
  "cursor.performance.maxTokens": 4000,
  "cursor.performance.streamingEnabled": true,
  
  // 索引优化
  "cursor.indexing.maxFileSize": 1000000,
  "cursor.indexing.batchSize": 100,
  
  // 缓存设置
  "cursor.cache.enabled": true,
  "cursor.cache.ttl": 3600
}
```

### 减少延迟

- 使用本地模型（Ollama）
- 调整 `maxTokens`
- 启用流式响应
- 优化网络连接

---

## 团队协作

### 共享配置

```json
// .vscode/settings.json
{
  "cursor.sharedRules": true,
  "cursor.teamDefaults": {
    "model": "claude-3-5-sonnet",
    "style": "google",
    "testing": "pytest"
  }
}
```

### 代码审查

```
1. 使用 Chat 生成 PR 描述
2. 让 AI 审查改动
3. 根据建议优化代码
4. 生成测试覆盖报告
```

---

## 常见问题

### Q: Cursor vs VS Code + Copilot？

> [!answer]
> | 方面 | Cursor | VS Code + Copilot |
> |------|--------|------------------|
> | AI 集成深度 | 原生 | 插件 |
> | 多文件编辑 | Composer | 有限 |
> | 上下文理解 | 更强 | 标准 |
> | 学习曲线 | 中等 | 低 |
> | 定制性 | 高 | 中 |

### Q: 如何选择模型？

> [!answer]
> - **日常编码**: Claude 3.5 Sonnet
> - **快速补全**: GPT-4o-mini
> - **复杂任务**: Claude 3.5 Sonnet
> - **本地部署**: Ollama + CodeLlama

---

## 相关链接

- [[AI-Coding-完全指南]]
- [[articles/Cursor-Composer-技巧]]
- [[articles/Claude-vs-Cursor]]

---

#cursor #ide #productivity
