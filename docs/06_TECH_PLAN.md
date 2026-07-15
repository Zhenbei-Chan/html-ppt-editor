# HTML-PPT Editor 技术方案

## 1. 技术目标

在不一次性重写现有扩展的前提下，把当前“向页面注入单体编辑器”逐步迁移为：

- 扩展宿主负责工作区 UI、文件、草稿、历史和导出。
- 原 HTML 在独立内容运行区中展示。
- 编辑核心通过明确协议读取能力、执行操作和返回结果。
- 每个操作可记录、撤销、测试和诊断。

## 2. 当前架构问题

- editor-core.js 同时承担 UI、DOM 识别、编辑、历史、导出和样式，文件体积与耦合过高。
- editor.html 通过 Blob URL iframe 加载页面，再向内容文档注入完整编辑器。
- content-script.js 在远程页面使用同一注入方式，页面 CSS 和脚本容易干扰编辑器。
- Popup 通过 chrome.storage.local 临时传递完整 HTML，大文件通路不可靠。
- 几何调整容易直接写入 position:absolute、left、top、width、height，破坏响应式布局。

## 3. 目标分层

### 3.1 Host Shell

运行在扩展页面，负责：

- 顶部、左右和底部工作区。
- 文件打开、IndexedDB、草稿和诊断。
- 命令分发、历史栈和变更摘要。
- HTML/PDF 导出进度和下载。

### 3.2 Content Runtime

运行在原 HTML 内容区，负责：

- 页面识别和当前页状态。
- DOM 命中测试、对象分类和能力计算。
- 选择、文字编辑、几何预览和最小样式写回。
- 原页面预览与交互恢复。

### 3.3 Shared Editor Core

纯逻辑模块，负责：

- ElementDescriptor 和 CapabilitySet。
- CommandRegistry。
- Operation/Transaction 数据结构。
- 元素定位与导出清理规则。

## 4. 关键数据结构

### ElementDescriptor

- id：会话内稳定标识。
- kind：text、table-cell、image、container、interactive、slide、section、unknown。
- locator：优先稳定属性，其次 DOM 路径和内容特征组合。
- layoutMode：flow、positioned、fixed、grid-item、flex-item。
- capabilities：editText、formatRange、move、resize、replaceImage、hide、reorder、align 等。
- risks：externalAsset、dynamicComponent、pseudoContent、canvas、crossOrigin。

### Operation

- operationId
- targetLocator
- commandId
- before
- after
- timestamp
- mergeKey
- pageId

### Transaction

- transactionId
- operations
- label
- affectedObjectIds
- reversible

修改处数按 affectedObjectIds 去重，不按字符或 CSS 属性计数。

## 5. 命令系统

每个命令声明：

- 适用对象类型。
- 所需能力。
- 是否会改变结构。
- 是否需要确认。
- execute、undo、serialize。
- UI 图标、名称、快捷键和排序。

快捷工具栏和属性面板只消费 CommandRegistry，不直接写 DOM。

## 6. 文件与草稿

- Popup 仅负责选择文件和创建编辑任务。
- 文件内容与草稿写入 IndexedDB，chrome.storage.local 只保存轻量元数据。
- 使用文件哈希、文件名、大小和更新时间区分草稿。
- 大文件读取与缩略图生成分阶段进行，主画布优先可操作。
- 导出 HTML 从原始文档副本加已提交事务生成，不序列化编辑器 UI。

## 7. 安全隔离

这是 P0 技术验证项，实施前必须形成威胁模型。

- 原 HTML 可能包含任意脚本、网络请求和存储访问。
- 扩展 UI 不应与原页面共享 CSS 或全局 JavaScript。
- 不得在未评估的情况下对同源 iframe 同时开放 allow-scripts 和 allow-same-origin。
- 需要分别验证本地文件编辑、远程页面编辑、脚本演示稿和无脚本静态稿。
- 远程页面编辑继续使用最小权限 content script；本地工作区优先使用隔离 iframe 或受控渲染上下文。
- Host 与 Content 之间只传递结构化消息，并校验消息来源和命令类型。

## 8. 几何写回策略

1. 先识别 layoutMode。
2. positioned/fixed 对象允许在其现有坐标系统内移动。
3. grid/flex 子项优先调整布局属性或顺序，不转换绝对定位。
4. flow 对象默认只调宽度、排版和换行。
5. 用户显式启用自由定位时，记录原父容器、占位尺寸、computed style 和原内联样式，确保完整撤销。
6. 移动期间只应用临时 transform；松开后一次性提交。
7. 导出清除临时 transform 和辅助属性。

可对 Moveable 做独立技术验证，但不得在验证前替换现有实现。

## 9. 缩略图

- 多页缩略图按需生成，仅渲染当前页附近。
- 使用真实页面截图或确定性缩放副本，不使用抽象骨架。
- 缩略图缓存按页面事务版本失效。
- 长页 minimap 使用低分辨率快照并叠加视口框，滚动时限频更新。

## 10. PDF 导出

- 保持当前客户端整份导出方向，不依赖浏览器系统打印预览。
- 每页建立固定尺寸离屏渲染上下文。
- 导出前等待 document.fonts.ready、可解码图片和必要资源。
- 页面快照按原画布宽高比生成，再写入对应 PDF 页面。
- 图标和伪元素需要在快照前内联可计算样式或转换为可靠图像表示。
- 单页渲染失败自动有限重试，并记录页码。
- 所有页面成功且 Blob 大小大于最小阈值后才下载。
- 对滤镜、混合模式、视频、Canvas 和跨域资源保留显式风险提示。

## 11. 模块迁移建议

逐步从 editor-core.js 拆分：

- core/element-classifier.js
- core/capability-engine.js
- core/command-registry.js
- core/transaction-store.js
- core/element-locator.js
- storage/document-store.js
- runtime/content-runtime.js
- shell/workspace.js
- export/html-exporter.js
- export/pdf-exporter.js

迁移期间保留兼容入口，每完成一个模块就增加回归测试，不一次性重写。

## 12. 测试策略

- 纯逻辑：能力分类、命令可用性、事务合并、定位器恢复。
- DOM 集成：选择/编辑状态、事件隔离、布局写回、导出清理。
- 浏览器端到端：本地打开、多页、长页、草稿、全屏、HTML/PDF。
- 视觉回归：1280×720、1366×768、1920×1080。
- 性能：5 MB 文件、18 页、长页面、含外部字体/图标的样本。
- 安全：恶意脚本、顶层导航、存储访问、消息伪造和 CSP。

## 13. 实施顺序

1. IndexedDB 大文件通路。
2. 对象分类与命令注册表。
3. 事务历史与对象级统计。
4. 安全隔离技术验证。
5. 宿主工作区与内容运行区迁移。
6. 统一选择、编辑和几何交互。
7. 真实缩略图。
8. 图片替换、隐藏恢复、区块排序和表格强化。
9. 变更比较、导出预检与 PDF 稳定性。
10. 自动化、15 个样本和可用性验收。
