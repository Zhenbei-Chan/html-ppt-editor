# HTML-PPT Editor

[![CI](https://github.com/Zhenbei-Chan/html-ppt-editor/actions/workflows/ci.yml/badge.svg)](https://github.com/Zhenbei-Chan/html-ppt-editor/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-1677ff.svg)](LICENSE)
[![Status: Alpha](https://img.shields.io/badge/status-alpha-f59e0b.svg)](docs/10_ROADMAP.md)

[English](README.md)

无需重新和 AI 对话，直接可视化修改 AI 生成的 HTML 幻灯片。打开已有单文件 HTML，点击实际渲染内容，完成小范围修改，再导出新的 HTML 或整份 PDF。

> **Alpha 版本：** 核心流程已经可用，但任意 HTML 的兼容性仍在验证。请勿把它作为重要材料的唯一副本。

## 为什么做这个项目

AI 可以很快生成一份效果不错的 HTML 演示稿，但最后改一句话、换个颜色或调整一个文本框，往往又要重新写提示词、精确描述位置，或者直接修改代码。

HTML-PPT Editor 专注解决“最后一公里修订”：让已经基本正确的内容可以安全、直观、可撤销地继续修改。

项目坚持本地优先，不需要账号、云同步，也不会自动上传文件。

## 5 分钟体验

1. 下载或克隆本仓库。
2. 打开 Chrome，进入 chrome://extensions/。
3. 开启“开发者模式”。
4. 点击“加载已解压的扩展程序”，选择本仓库目录。
5. 固定 HTML-PPT Editor 图标并打开插件弹窗。
6. 点击“体验多页示例”，修改一段文字，预览后导出 HTML。

内置示例不需要提供自己的文件，可以先验证完整主流程。

## 当前功能

- 从插件弹窗直接打开本地 .html 和 .htm。
- 在权限允许时编辑当前 Chrome 页面。
- 点选并编辑文字、卡片、导航文案、列表和定位元素。
- 修改文字内容、字号、字体、颜色、加粗和对齐。
- 移动和缩放符合条件的定位元素。
- 新增、复制和可撤销删除文本框。
- 使用可收起的缩略图区浏览多页演示稿。
- 对识别出的页面排序、删除并撤销。
- 通过临时画中画缩略图定位长页面。
- 调整有序列表后保持标准序号。
- 使用 IndexedDB 保存本地草稿，并在当前会话撤销/重做。
- 导出 HTML 前进入预览。
- 在本地逐页生成整份图片型 PDF。

## 能力状态

| 能力 | 当前状态 |
| --- | --- |
| 文字与基础格式 | Alpha 可用 |
| 定位元素移动/缩放 | 可用，存在兼容性边界 |
| 多页导航和页面排序 | Alpha 可用 |
| 长页画中画导航 | Alpha 可用 |
| 修改后 HTML 导出 | Alpha 可用 |
| 整份 PDF 导出 | 实验性，复杂视觉可能有差异 |
| 本地图片替换 | 计划进入 1.1 |
| 模块隐藏与恢复 | 计划进入 1.1 |
| 安全楼层/区块排序 | 计划进入 1.1 |
| PPTX、AI 编辑、云协作 | 不在当前范围 |

## 开发者模式安装

1. 下载或克隆本仓库。
2. 打开 chrome://extensions/。
3. 开启“开发者模式”。
4. 点击“加载已解压的扩展程序”。
5. 选择本仓库目录。

如果需要编辑已经通过 file:// 打开的本地页面，请在插件详情中开启“允许访问文件网址”。通过插件弹窗打开文件通常不需要该设置。

完整说明见 [INSTALL_DEV.md](INSTALL_DEV.md)。

## 隐私与安全

- 文件、草稿、编辑、诊断信息和 PDF 生成默认只在浏览器本地处理。
- 不需要账号。
- 不会自动上传诊断信息。
- 请勿在公开 Issue 中上传未脱敏的业务 HTML；优先提交匿名化或最小复现文件。

安全问题请按 [SECURITY.md](SECURITY.md) 反馈。

## 帮助提升兼容性

1.1 验收前需要 15 个有代表性的匿名 HTML 幻灯片样本，以及 5 名目标用户参与可用性测试。

- [参与 1.1 样本和可用性测试招募](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/1)
- [提交 HTML 兼容性结果](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/new?template=compatibility-report.yml)
- [报告缺陷](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/new?template=bug-report.yml)
- [提出真实使用问题](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/new?template=feature-request.yml)
- 查看[真实样本验证方法](docs/SAMPLE_VALIDATION.md)

有价值的信息包括：使用的生成工具、页面结构、浏览器版本、预期结果，以及经过脱敏的最小样本。

## PDF 导出说明

PDF 导出不使用 Chrome 系统打印预览。插件逐页捕获识别到的页面，并在本地写入一份 PDF。

已知限制：

- PDF 是图片型，文字不可选中。
- 高级 CSS、滤镜、混合模式、图标字体、远程图片或跨域资源可能与浏览器预览不同。
- 导出失败时，请记录失败页码并提供脱敏样本。

## 项目状态

本仓库以早期原型形式公开，目前不是稳定版。

- [项目状态](docs/00_PROJECT_STATUS.md)
- [1.1 路线图](docs/10_ROADMAP.md)
- [开源采用计划](docs/OPEN_SOURCE_GROWTH.md)
- [验收门槛](docs/09_ACCEPTANCE.md)

## 项目结构

    manifest.json          Chrome 插件清单
    popup.html/js/css      插件弹窗入口
    editor.html/js/css     编辑器外壳
    editor-core.js         当前编辑与导出核心
    vendor/                本地 PDF 依赖
    assets/icons/          插件图标
    tests/                 静态与浏览器行为测试
    docs/                  产品、验证和发布文档
    design/                UI 规格和参考

## 测试

运行静态契约测试：

    powershell -ExecutionPolicy Bypass -File tests\run-static-tests.ps1

运行浏览器行为测试：

    powershell -ExecutionPolicy Bypass -File tests\run-browser-tests.ps1

## 参与贡献

提交 PR 前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。Alpha 阶段最需要兼容性改进、自动化测试、无障碍、文档和可公开复现的匿名样本。

## 许可证

MIT。详见 [LICENSE](LICENSE)。
