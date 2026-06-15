# Project Status

## Current Stage

Testing and acceptance. The project is ready for public GitHub source sharing as an early prototype, not as a stable production release.

## Current Scope

- Chrome extension for visually editing existing single-file HTML PPT files.
- Main path: open local `.html` / `.htm` from the popup.
- Secondary path: edit the current Chrome page when permissions allow it.
- Export modified HTML and full-deck image-based PDF.
- Local-only draft storage; no account, cloud sync, AI editing, PPTX export, or team collaboration.

## Latest Completed Task

- `T-927`: Ran the 0.1 validation gate check. Automated tests pass, built-in samples are covered by smoke tests, and real sample validation is blocked at 0/15 samples.

## Confirmed Open Source Files

- `README.md`
- `README.zh-CN.md`
- `LICENSE`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `INSTALL_DEV.md`
- `docs/SAMPLE_VALIDATION.md`
- `docs/10_ROADMAP.md`
- `manifest.json`
- `assets/icons/*`
- `vendor/html2canvas.min.js`
- `vendor/jspdf.umd.min.js`

## Last Verification

- Static contract tests: PASS.
- Browser behavior tests: PASS.
- Built-in sample smoke coverage: PASS through browser behavior tests.
- Real sample validation: BLOCKED, 0/15 samples available.
- Developer-mode package rebuilt at `dist/html-ppt-editor-dev-v0.1.0.zip`.

## Release Caveat

Before marking the product as stable, validate 15/15 real AI-generated HTML PPT samples. Current public release wording should say "early prototype".

Some early internal Chinese workflow notes are legacy artifacts and may require encoding cleanup before they are presented as official external documentation. Public entry points should be `README.md`, `README.zh-CN.md`, `INSTALL_DEV.md`, `CONTRIBUTING.md`, `SECURITY.md`, and `LICENSE`.

## Next Action

Add 15 real AI-generated HTML PPT samples to local `validation-samples/`, then complete the table in `docs/SAMPLE_VALIDATION.md`. Fix any P0/P1 findings before changing the release wording from alpha to stable or starting 1.1 feature development.
