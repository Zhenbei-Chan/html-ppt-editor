# HTML-PPT Editor 设计交接

本目录用于 1.1 工作区的视觉和交互交接。

## 规范优先级

发生冲突时按以下顺序执行：

1. docs/02_PRD.md
2. docs/03_UX_FLOW.md
3. docs/04_UI_SPEC.md
4. design/interaction-spec.md
5. design/components.md
6. design/design-tokens.json
7. design/screenshots

screenshots 记录历史设计方向，只用于理解演示文稿编辑器的密度和视觉语言，不要求像素复刻，也不得覆盖当前功能范围。

## 设计目标

- 原网页显示窗口是视觉主体。
- 左右工作区与画布并列，不悬浮覆盖。
- 当前对象真正可用的操作才出现。
- 选中、文字编辑、预览三种状态明确。
- 默认操作保守，结构性修改可撤销。
- 1366×768 下核心命令无需滚动。

## 当前边界

1.1 包含图片替换、隐藏恢复、页面和安全区块排序、HTML/PDF 导出。仍不包含 AI、账号、云协作、PPTX、多选组合和复杂动画编辑。
