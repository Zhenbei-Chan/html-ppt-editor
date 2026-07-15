# HTML-PPT Editor Components

## AppShell

组合 AppHeader、SlideRail、CanvasViewport、ContextToolbar、InspectorPanel 和 StatusBar。预览时只保留原网页内容。

## AppHeader

- Logo、文件名。
- 撤销、重做、保存与保存状态。
- 预览和导出。

## SlideRail

- 多页时显示。
- 真实缩略图、当前页描边、排序插入线。
- 36 px 收起态。

## CanvasViewport

- 独立滚动和 10% 至 100% 缩放。
- 页面内容、fixed 元素和编辑辅助层共用坐标系统。
- 不被左右工具覆盖。

## SelectionOverlay

- 一个蓝色实线主框。
- 仅适用对象显示缩放把手。
- 上边中部提供移动把手。

## EditingOverlay

- 一个橙色虚线框。
- 保持文字焦点和选区。

## ContextToolbar

- 56 px 窄栏。
- 根据 CapabilitySet 显示不超过约 8 个高频命令。
- 双色图标、短文字和 tooltip。

## InspectorPanel

- 默认收起，展开约 280 px。
- 仅显示当前对象适用的属性分组。
- 不显示无功能的当前页或已选择文本标签。

## StatusBar

- 草稿状态、修改对象数、页码选择器、缩放、适应窗口和全屏。

## LongPageMinimap

- 真实低分辨率页面缩略图。
- 只在滚动、悬停或拖动时显示。

## ChangeSummary

- 按对象列出修改。
- 支持定位和恢复隐藏对象。
- 导出前展示风险。

## PdfProgressDialog

- 单一进度条。
- 文案为“正在处理第 X / N 页”。
- 失败时列出页码并提供重试或诊断。

## ContextMenu

- 页面和对象的删除、隐藏、复制等低频命令。
- 删除不常驻在侧栏。
