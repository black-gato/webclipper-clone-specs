# Extension Packaging and Testing — Spec

**Date:** 2026-05-10
**Status:** Implemented

---

## Scope

This spec covers the repository-level extension contract:

- `manifest.json`
- `package.json`
- `vitest.config.js`
- vendored libraries in `lib/`
- icons in `icons/`
- manual loading and QA

---

## Manifest

Manifest version: `3`

Extension name: `Web Clipper Clone`

Permissions:

- `activeTab`
- `scripting`

Action:

- Default popup: `src/popup/popup.html`
- Default icons: `icons/icon16.png`, `icons/icon48.png`, `icons/icon128.png`

Background:

- Service worker: `src/background.js`
- Type: `module`

Content scripts:

- Matches: `<all_urls>`
- Scripts:
  - `lib/Readability.js`
  - `src/content.js`
- Run at: `document_idle`

Options:

- `src/options/options.html`

---

## No-Build Runtime

The extension loads directly from the repository as an unpacked extension.

Rules:

- Runtime files must use browser-compatible JavaScript.
- Content scripts are classic scripts.
- Popup, options, and background scripts can use ES modules where declared by HTML or manifest.
- Browser runtime dependencies must be vendored under `lib/`.
- Do not require bundling, transpilation, or generated assets at runtime.

---

## Vendored Libraries

Libraries:

- `lib/Readability.js`
- `lib/turndown.esm.js`
- `lib/turndown-plugin-gfm.esm.js`

Source packages:

- `@mozilla/readability`
- `turndown`
- `turndown-plugin-gfm`

Rules:

- `Readability.js` is loaded before `src/content.js` so `Readability` is available as a global.
- Turndown ESM files are imported by popup code, not the background service worker.
- npm dependencies remain in `package.json` for tests and vendoring refreshes.

---

## Node Tooling

Package type: `module`

Scripts:

```bash
npm test
npm run test:watch
```

Vitest:

- Environment: `node`
- Covers pure modules only.

Current test files:

- `tests/utils.test.js`
- `tests/converter.test.js`

---

## Manual Installation

1. Open `chrome://extensions`.
2. Enable Developer mode.
3. Click `Load unpacked`.
4. Select the repository root.
5. Pin the extension if desired.
6. After code changes, reload the extension card.
7. Refresh target tabs after reloading the extension.

---

## Manual Release Checklist

Before sharing or packaging:

1. Run `npm test`.
2. Run syntax checks for changed browser JS files.
3. Load as unpacked extension.
4. Select a vault folder.
5. Save an article clip.
6. Save a selection clip.
7. Confirm selection highlight persists after refresh.
8. Confirm duplicate filenames append `-2`.
9. Confirm options settings persist.
10. Confirm stored highlights appear in options.
11. Confirm restricted pages fail gracefully.

---

## Known Tooling Note

The project has been observed running under Node `25.8.0`, where Vitest can occasionally print all passing tests and then crash with a V8 `ToLocalChecked Empty MaybeLocal` fatal error after completion. A rerun has exited cleanly. Treat test assertions as authoritative only when the process exits `0`; if the crash recurs, use a stable LTS Node version for CI or release verification.

