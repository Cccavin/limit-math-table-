# 贡献指南

感谢您对「极限四则运算表」项目的兴趣！本指南将帮助您理解如何为项目做出贡献。

## 行为准则

请遵守我们的 [社区行为准则](CODE_OF_CONDUCT.md)（如果有的话），确保一个友好和包容的环境。

## 如何贡献

### 报告 Bug

在报告 bug 前，请先检查 [Issue](../../issues) 列表以确保问题还未被报告。

当提交 bug 报告时，请包括以下信息：

- **标题** - 清晰的问题描述
- **环境** - 浏览器、操作系统等信息
- **复现步骤** - 详细的步骤来复现问题
- **预期行为** - 应该发生什么
- **实际行为** - 实际发生了什么
- **屏幕截图** - 如果适用的话

### 提交功能建议

功能建议通过 GitHub Issues 提交。请包括：

- **清晰的标题和描述**
- **使用场景** - 为什么需要这个功能
- **可能的实现方案**（可选）

### 提交代码

1. **Fork 项目**

```bash
git clone https://github.com/YOUR-USERNAME/limit-math-table.git
cd limit-math-table
```

2. **创建特性分支**

```bash
git checkout -b feature/your-feature-name
# 或修复 bug
git checkout -b bugfix/your-bug-fix
```

3. **进行修改**

- 修改代码时保持代码风格一致
- 添加或更新文档和注释
- 确保代码在主流浏览器中正常工作

4. **测试**

- 在多个浏览器中测试您的更改
- 确保页面响应式设计正常工作
- 验证交互功能按预期工作

5. **提交更改**

```bash
git add .
git commit -m "feat: add new feature" 
# 或
git commit -m "fix: resolve issue with..."
```

使用清晰的提交信息。遵循以下规则：
- `feat:` 新功能
- `fix:` bug 修复
- `docs:` 文档更新
- `style:` 代码样式（不影响功能）
- `refactor:` 代码重构
- `test:` 测试相关
- `chore:` 构建、依赖等

6. **推送到 Fork**

```bash
git push origin feature/your-feature-name
```

7. **创建 Pull Request**

在 GitHub 上创建 Pull Request，请：
- 提供清晰的标题和描述
- 解释为什么需要这个改动
- 引用相关的 Issue（如果适用）

## 代码风格

- 使用两个空格缩进
- 变量名使用 camelCase
- 常量名使用 UPPER_CASE
- 添加必要的代码注释
- 保持代码的可读性

## 提交前清单

- [ ] 代码遵循项目风格
- [ ] 进行了自测
- [ ] 更新了相关文档
- [ ] 提交信息清晰明确
- [ ] 没有添加不必要的依赖

## 获取帮助

- 查看现有的 Issues 和 Discussions
- 阅读项目文档
- 检查代码注释和提交信息

## 许可证

通过贡献代码，您同意您的贡献将遵循项目的 MIT 许可证。

感谢您的贡献！🎉
