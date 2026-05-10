# Novel Workspace — Frontend Design System

前端设计规范文档，基于以下技术栈：

- **CSS**: 原生 CSS（无需构建工具）
- **JS 交互**: Alpine.js v3（Vue-like 语法，CDN 引入）
- **图标**: Lucide Icons（CDN 引入）
- **字体**: 系统字体栈（中英文混排）

## 使用方法

直接用浏览器打开 `novel-workspace-design-system.html` 即可预览所有组件。

## 组件列表

1. 颜色系统 Color Tokens
2. 按钮 Buttons（4 变体 × 3 尺寸）
3. 表单 Forms（input / select / textarea / 错误状态）
4. 状态 & 进度（Badge / ProgressBar / KPI 卡片）
5. 表格 Table
6. 日志 & 代码块 Logs
7. 骨架屏 & 空状态
8. Alpine.js 交互示例（Tabs / Accordion）
9. 给 AI 工具的 Prompt 规范

## 给 Claude / Copilot 的约束模板

```
参考 novel-workspace-design-system.html 的样式规范：
- 使用已定义的 CSS class（.btn .btn-primary .card .form-input .badge 等）
- 颜色只使用已定义的值，不写 hardcode 颜色
- 布局：sidebar(220px 固定) + main-content(margin-left:220px)
- 状态标签用 .badge-success / warning / error / info
- 加载状态用 Alpine.js x-data loading 模式
- 图标库：Lucide，用 <i data-lucide="icon-name"></i>
- 不使用动画，只保留 transition 150ms ease
```
