# Specs Index

This directory contains the behavioral specs for the Web Clipper Clone codebase.

## Coverage Matrix

| Area | Files | Spec |
|---|---|---|
| Product architecture | `manifest.json`, `src/*`, `lib/*`, `tests/*` | [Web Clipper Clone Design](2026-05-10-webclipper-clone-design.md) |
| Persistent highlights | `src/content.js`, `src/popup/popup.js`, `src/background.js`, `src/storage.js`, `src/options/*` | [Persistent Selection Highlights](2026-05-10-persistent-selection-highlights.md) |
| Pure utilities and Markdown conversion | `src/utils.js`, `src/converter.js`, `tests/utils.test.js`, `tests/converter.test.js` | [Core Utilities and Markdown Conversion](2026-05-10-core-utilities-and-markdown.md) |
| IndexedDB and data model | `src/storage.js` | [Storage and Data Model](2026-05-10-storage-and-data-model.md) |
| File-writing service worker | `src/background.js` | [Background Save Pipeline](2026-05-10-background-save-pipeline.md) |
| Popup and options UI | `src/popup/*`, `src/options/*` | [Popup and Options UI](2026-05-10-popup-and-options-ui.md) |
| Extension packaging and test strategy | `manifest.json`, `package.json`, `vitest.config.js`, `lib/*`, `icons/*`, `tests/*` | [Extension Packaging and Testing](2026-05-10-extension-packaging-and-testing.md) |
| Full repo regeneration | Complete repository | [Web Clipper Clone Regeneration Spec](2026-05-10-regeneration-spec.md) |

## Spec Expectations

Every runtime module should have:

- Ownership and responsibilities.
- Public messages, exports, or user-facing contracts.
- Error handling behavior.
- Test or manual QA expectations.
- Known runtime constraints.

When changing behavior, update the closest focused spec and the high-level design spec if architecture changes.
