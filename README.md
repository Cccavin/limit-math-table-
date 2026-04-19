# 极限四则运算表

一个交互式的数学教学工具，用于展示和学习极限运算中涉及的无穷小量、有界量等概念及其运算规则。

## 功能特性

- 📊 **极限运算规则查询** - 直观展示无穷小量和有界量之间的运算结果
- 🎯 **交互式界面** - 支持上下箭头切换不同的运算结果
- 📚 **详细说明** - 每个运算结果都配有数学定理的详细解释
- 🎨 **响应式设计** - 完全响应式布局，支持各种设备
- 🔍 **视觉分类** - 使用彩色标签清晰区分不同类型的数学量

## 使用方法

1. 直接在浏览器中打开 `index.html` 文件
2. 使用下拉菜单选择要查询的运算类型
3. 点击上下箭头按钮切换不同的运算规则
4. 点击信息图标查看详细的数学定理说明
5. 使用交换按钮进行行列切换

## 数学概念

- **无穷小量** - 当自变量趋于某个值时，函数值趋于0的变量
- **有界量** - 存在正数M，使得函数值的绝对值不超过M的变量
- **四则运算** - 加减乘除运算规则及其在极限理论中的应用

## 技术栈

- React 18 - UI框架
- Babel - JSX编译器
- Tailwind CSS - 样式框架
- Vanilla JavaScript - 核心逻辑

## 文件结构

```
limit-math-table/
├── index.html          # 主应用文件（包含全部代码）
├── README.md           # 项目说明文档
├── LICENSE             # 许可证
├── CONTRIBUTING.md     # 贡献指南
└── .gitignore          # Git忽略配置
```

## 开发

本项目使用CDN方式引入所有依赖，无需额外的构建步骤。直接修改 `index.html` 即可进行开发。

### 本地开发

可以使用任何简单的HTTP服务器来运行项目：

```bash
# 使用Python
python -m http.server 8000

# 或使用Node.js (http-server)
npx http-server
```

然后在浏览器中访问 `http://localhost:8000`

## 贡献

欢迎提交问题报告、功能建议或代码贡献！请参考 [CONTRIBUTING.md](CONTRIBUTING.md) 了解详细信息。

## 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

## 作者

Limit Math Table Contributors

## 相关资源

- [极限理论 - 维基百科](https://zh.wikipedia.org/wiki/极限)
- [React 官方文档](https://react.dev)
- [Tailwind CSS 文档](https://tailwindcss.com)

---

如有问题或建议，欢迎提交 Issue 或 Pull Request！
