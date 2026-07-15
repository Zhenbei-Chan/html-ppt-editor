# Contributing to HTML-PPT Editor

Thanks for helping make AI-generated HTML presentations easier to revise.

## Before You Start

- Check the [roadmap](docs/10_ROADMAP.md) and existing issues.
- Open a feature request before implementing a new product capability.
- Keep changes scoped to one task or one reproducible problem.
- Do not add AI editing, accounts, cloud sync, PPTX export, multi-select, or other out-of-scope features without an approved product-document change.
- Preserve the original HTML structure and interaction whenever possible.

## Useful Contributions During Alpha

- Anonymized compatibility reports from real HTML slide generators.
- Minimal reproducible HTML files.
- Selection, editing, layout, accessibility, or export fixes.
- Tests for existing behavior.
- Documentation and installation improvements.
- Usability-test participation.

Never submit confidential business content. Remove names, internal URLs, access tokens, personal data, and proprietary assets before attaching a sample.

## Development Setup

Follow [INSTALL_DEV.md](INSTALL_DEV.md), then verify the built-in multi-page and long-page examples.

Run both checks before submitting a pull request:

    powershell -ExecutionPolicy Bypass -File tests\run-static-tests.ps1
    powershell -ExecutionPolicy Bypass -File tests\run-browser-tests.ps1

## Pull Request Rules

- Explain the user problem and the behavior change.
- Include the smallest relevant files.
- Add or update tests.
- Include before/after screenshots for UI changes.
- State which sample types were manually verified.
- Do not weaken or delete an existing test to make a change pass.
- Update product or design documents when behavior or scope changes.

## Reporting Issues

Use the closest template:

- [Bug report](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/new?template=bug-report.yml)
- [Compatibility report](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/new?template=compatibility-report.yml)
- [Feature request](https://github.com/Zhenbei-Chan/html-ppt-editor/issues/new?template=feature-request.yml)

For a bug, include:

- Browser and operating system.
- Local file or remote page.
- Steps to reproduce.
- Expected and actual behavior.
- A redacted minimal HTML sample when possible.
- Editor and export screenshots.

Security vulnerabilities must follow [SECURITY.md](SECURITY.md), not a public issue.
