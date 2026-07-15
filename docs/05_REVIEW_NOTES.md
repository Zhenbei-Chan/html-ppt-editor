# HTML-PPT Editor 评审记录

## 2026-07-16 第一性原理产品评审

### 1. 评审结论

项目方向具有明确价值，但当前实现的主要问题不是缺少更多按钮，而是缺少对未知 HTML 的稳定编辑模型。继续在单体编辑脚本中逐项叠加功能，会放大误操作、样式污染、布局破坏和导出失真的风险。

1.1 应优先建立四项基础能力：

1. 对象类型与能力识别。
2. 安全隔离的宿主工作区。
3. 事务化撤销、草稿和变更统计。
4. 大文件与真实缩略图的可靠数据通路。

### 2. 已确认产品决策

- 产品定位为“已有 HTML 的安全可视化修订”，不是网页搭建器。
- 支持任意 AI 生成的单文件 HTML，但按能力渐进增强，不承诺每个 DOM 都可自由拖动。
- 属性面板默认收起，快捷工具栏按对象类型动态显示。
- 普通文档流元素默认不自由定位。
- 移动必须通过明确把手启动。
- 导航和按钮在编辑模式下只选择，在预览模式下才激活。
- 图片替换、隐藏恢复、页面/安全区块排序纳入 1.1。
- PDF 默认整份导出，不调用系统打印窗口。
- 真实样本收集与基础改造并行；发布仍要求 15/15 样本通过。
- 发布前必须完成 5 名目标用户的可用性测试。

### 3. 现状问题

| 问题 | 影响 | 级别 |
| --- | --- | --- |
| 编辑器 UI 与被编辑页面同文档注入 | CSS 冲突、层级和事件难以控制 | P0 |
| editor-core.js 承担界面、状态、编辑和导出 | 修改风险高、难以隔离测试 | P1 |
| 文件全文通过扩展键值存储中转 | 大文件容量和性能不稳定 | P1 |
| 对象能力依赖临时 DOM 判断 | 工具显示与实际可执行性不一致 | P1 |
| 移动通过内联绝对定位写回 | 响应式布局易被破坏 | P1 |
| 缩略图不完全代表真实页面 | 页面识别和排序信心不足 | P1 |
| 变更统计与事务粒度不统一 | 用户无法理解修改数量 | P2 |

### 4. 不采用的方案

- 不整体引入 GrapesJS：其组件模型适合搭建器，但本项目需要尽量保留未知原始 DOM。
- 不整体引入富文本编辑器框架：会改变文档模型和导出结构。
- 不让所有对象默认可拖动：这会把流式布局转换为脆弱绝对定位。
- 不以功能数量作为 1.1 完成标准。

### 5. 可评估的局部方案

- Moveable 可用于移动和缩放交互的技术验证，但必须验证其写回策略和缩放坐标。
- 事务与选择状态可参考 tldraw 的编辑器状态模型。
- 对象类型和命令分离可参考 GrapesJS 的 Component/Style Manager 思路。

### 6. 外部参考

- GrapesJS Components: https://grapesjs.com/docs/modules/Components.html
- GrapesJS Style Manager: https://grapesjs.com/docs/modules/Style-manager.html
- GrapesJS Undo Manager: https://grapesjs.com/docs/api/undo_manager.html
- tldraw Editor: https://tldraw.dev/docs/editor
- tldraw Selection: https://tldraw.dev/sdk-features/selection
- Chrome Content Scripts: https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts
- Chrome Extension Sandbox: https://developer.chrome.com/docs/extensions/how-to/security/sandboxing-eval
- MDN iframe sandbox: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe

### 7. 评审状态

- 产品方向：通过
- 1.1 范围：通过
- 安全隔离实现：待专项评审
- 可用性测试方案：通过，待执行
- 发布状态：未通过
