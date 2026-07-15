# Codex Implementation Prompt

实现前按顺序阅读：

1. docs/02_PRD.md
2. docs/03_UX_FLOW.md
3. docs/04_UI_SPEC.md
4. docs/06_TECH_PLAN.md
5. docs/07_TASKS.md
6. docs/08_TEST_PLAN.md
7. design/design-tokens.json
8. design/acceptance-checklist.md

执行要求：

- 一次只实现 docs/07_TASKS.md 中一个任务。
- 保持已有功能，采用渐进迁移。
- 只显示当前对象真正可执行的命令。
- 原网页显示窗口与工作区并列，不能被工具覆盖。
- 选中态蓝色实线，编辑态橙色虚线。
- 预览和全屏隐藏全部编辑器 UI。
- 所有结构性修改必须进入撤销栈。
- 导出确认、进度和错误文案使用中文。
- 完成后执行对应自动化、视觉和手动测试，并更新任务状态。

禁止擅自增加 AI、账号、云协作、PPTX、多选组合或复杂动画编辑。
