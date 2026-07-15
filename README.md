# HTML-PPT Editor

[![CI](https://github.com/Zhenbei-Chan/html-ppt-editor/actions/workflows/ci.yml/badge.svg)](https://github.com/Zhenbei-Chan/html-ppt-editor/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-1677ff.svg)](LICENSE)
[![Status: Alpha](https://img.shields.io/badge/status-alpha-f59e0b.svg)](docs/10_ROADMAP.md)

Language: [简体中文](README.zh-CN.md)

Visually edit AI-generated HTML slide decks without going back to the prompt. Open an existing single-file HTML presentation, click the rendered content, make focused changes, and export a new HTML file or a full-deck PDF.

> **Alpha software:** the core workflow is usable, but compatibility across arbitrary HTML is still being validated. Do not use it as the only copy of important material.

## Why This Exists

AI can generate a polished HTML presentation quickly, but a small final change often means another prompt, an imprecise code edit, or rebuilding the file. HTML-PPT Editor focuses on that last mile: safe, visible, reversible corrections to content that already looks mostly right.

The product is local-first. It has no account system, cloud sync, or automatic file upload.

## Try It in 5 Minutes

1. Download or clone this repository.
2. Open Chrome and go to chrome://extensions/.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select this repository folder.
5. Pin HTML-PPT Editor and open its popup.
6. Choose **Try multi-page example**, edit a text block, preview it, and export HTML.

The built-in example lets you test the workflow without providing your own file.

## Features

- Open local .html and .htm files directly from the extension popup.
- Edit the current Chrome page when browser permissions allow it.
- Select and edit rendered text blocks, cards, navigation labels, lists, and positioned elements.
- Apply text content, font size, font family, color, bold, and alignment changes.
- Move and resize eligible positioned elements.
- Add, copy, and reversibly delete text boxes.
- Navigate multi-page presentations through a collapsible thumbnail rail.
- Reorder or delete detected pages with undo support.
- Navigate long HTML pages through a temporary minimap.
- Preserve ordered-list numbering after item reordering.
- Save local drafts in IndexedDB and undo/redo during the current session.
- Preview before exporting HTML.
- Export a full-deck image-based PDF locally with page progress.

## Capability Status

| Capability | Status |
| --- | --- |
| Text and basic formatting | Available in Alpha |
| Positioned element move/resize | Available with compatibility limits |
| Multi-page navigation and ordering | Available in Alpha |
| Long-page minimap | Available in Alpha |
| Modified HTML export | Available in Alpha |
| Full-deck PDF export | Experimental; visual differences may occur |
| Local image replacement | Planned for 1.1 |
| Reversible module hide/restore | Planned for 1.1 |
| Safe section/floor ordering | Planned for 1.1 |
| PPTX export, AI editing, cloud collaboration | Out of scope |

## Installation For Development

1. Download or clone this repository.
2. Open chrome://extensions/.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the repository folder.

To edit a local page already opened through file://, enable **Allow access to file URLs** in the extension details. Opening a file through the extension popup normally does not require this setting.

See [INSTALL_DEV.md](INSTALL_DEV.md) for the full checklist.

## Privacy and Security

- Files, drafts, edits, diagnostics, and PDF generation stay in the browser by default.
- The extension does not require an account.
- Diagnostics are not uploaded automatically.
- Never attach confidential HTML to a public GitHub issue. Use an anonymized or minimal reproduction.

Security reports should follow [SECURITY.md](SECURITY.md).

## Help Improve Compatibility

The project needs 15 representative, anonymized HTML slide samples and five usability-test participants before 1.1 can be accepted.

- [Join the 1.1 sample and usability-test call](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/1)
- [Report an HTML compatibility result](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/new?template=compatibility-report.yml)
- [Report a bug](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/new?template=bug-report.yml)
- [Suggest a user problem to solve](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/new?template=feature-request.yml)
- Review the [sample validation protocol](docs/SAMPLE_VALIDATION.md)

Useful reports include the generator used, page structure, browser version, expected result, and a redacted minimal sample when possible.

## PDF Export Notes

PDF export does not use Chrome's system print preview. The extension captures each detected slide/page and writes it into one local PDF.

Known limitations:

- PDF pages are image-based, so text is not selectable.
- Advanced CSS, filters, blend modes, icon fonts, remote images, or cross-origin assets may render differently.
- A failed export should be reported with the affected page number and a redacted sample.

## Project Status

This repository is public as an early prototype. It is not a stable release.

- [Project status](docs/00_PROJECT_STATUS.md)
- [1.1 roadmap](docs/10_ROADMAP.md)
- [Open-source adoption plan](docs/OPEN_SOURCE_GROWTH.md)
- [Acceptance gates](docs/09_ACCEPTANCE.md)

## Project Structure

    manifest.json          Chrome extension manifest
    popup.html/js/css      Extension popup entry
    editor.html/js/css     Editor shell
    editor-core.js         Current editing and export core
    vendor/                Local PDF dependencies
    assets/icons/          Extension icons
    tests/                 Static and browser behavior tests
    docs/                  Product, validation, and release documents
    design/                UI specifications and references

## Tests

Run static contract tests:

    powershell -ExecutionPolicy Bypass -File tests\run-static-tests.ps1

Run browser behavior tests:

    powershell -ExecutionPolicy Bypass -File tests\run-browser-tests.ps1

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Contributions that improve compatibility, testing, accessibility, documentation, and reproducible samples are particularly useful during Alpha.

## License

MIT. See [LICENSE](LICENSE).
