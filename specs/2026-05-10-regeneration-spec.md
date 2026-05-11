# Web Clipper Clone Regeneration Spec

**Date:** 2026-05-10
**Status:** Implemented

---

## Purpose

This spec is the rebuild contract for Web Clipper Clone. Given an empty directory, a developer or agent should be able to recreate the repository behaviorally from the specs, then verify the result with automated tests and manual extension QA.

This spec is stricter than the feature specs. It names the full file tree, required invariants, implementation order, and acceptance gates.

---

## Rebuild Target

Product: Chrome Manifest V3 web clipper extension.

Runtime model:

- No build step.
- Plain JavaScript and ES modules.
- Vendored browser libraries in `lib/`.
- Chrome loads the repository root as an unpacked extension.
- Pure logic is tested with Vitest.
- Browser/API behavior is verified manually.

Primary user workflows:

- Save article content as Markdown.
- Save selected text as Markdown.
- Highlight saved selections on the source page.
- Store highlighted pages and highlights locally.
- Restore highlights after refresh/revisit.
- Configure vault folder, default tags, and subfolder pattern.

---

## Required File Tree

```text
webclipper-clone/
├── .gitignore
├── CLAUDE.md
├── README.md
├── manifest.json
├── package.json
├── package-lock.json
├── vitest.config.js
├── docs/
│   └── superpowers/
│       └── specs/
│           ├── README.md
│           ├── 2026-05-10-background-save-pipeline.md
│           ├── 2026-05-10-core-utilities-and-markdown.md
│           ├── 2026-05-10-extension-packaging-and-testing.md
│           ├── 2026-05-10-persistent-selection-highlights.md
│           ├── 2026-05-10-popup-and-options-ui.md
│           ├── 2026-05-10-regeneration-spec.md
│           ├── 2026-05-10-storage-and-data-model.md
│           └── 2026-05-10-webclipper-clone-design.md
├── icons/
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
├── lib/
│   ├── Readability.js
│   ├── turndown.esm.js
│   └── turndown-plugin-gfm.esm.js
├── scripts/
│   └── create-icons.js
├── src/
│   ├── background.js
│   ├── content.js
│   ├── converter.js
│   ├── storage.js
│   ├── utils.js
│   ├── options/
│   │   ├── options.html
│   │   └── options.js
│   └── popup/
│       ├── popup.html
│       └── popup.js
└── tests/
    ├── converter.test.js
    └── utils.test.js
```

Note: `package-lock.json` should be committed for byte-for-byte npm dependency reproducibility. If rebuilding from a spec snapshot that does not include the lockfile, regenerate it with `npm install` and accept that transitive dependency resolution may differ.

---

## Implementation Order

1. Create repository scaffolding and directories.
2. Create `package.json`, `vitest.config.js`, and `.gitignore`.
3. Run `npm install`.
4. Vendor browser libraries into `lib/` from npm packages.
5. Create `src/utils.js` and `tests/utils.test.js`.
6. Create `src/converter.js` and `tests/converter.test.js`.
7. Create `src/storage.js` with IndexedDB version `2`.
8. Create `src/content.js` for article extraction, selection extraction, visual highlighting, and highlight restore.
9. Create `src/background.js` for file writes and highlight lookup.
10. Create popup UI and logic in `src/popup/`.
11. Create options UI and logic in `src/options/`.
12. Create icons and wire them into `manifest.json`.
13. Create README and specs.
14. Run automated checks.
15. Load as an unpacked Chrome extension and run manual QA.

---

## Critical Invariants

### Runtime

- The extension has no build step.
- `manifest.json` uses Manifest V3.
- `src/background.js` is an ES module service worker.
- `src/content.js` is a classic content script.
- `lib/Readability.js` loads before `src/content.js`.
- `src/background.js` must not import Turndown or any DOM-dependent library.
- HTML-to-Markdown conversion happens in `src/popup/popup.js`.
- The popup fallback injects `lib/Readability.js` and `src/content.js` if active-tab messaging fails.

### Storage

- IndexedDB database name is `webclipper`.
- IndexedDB version is `2`.
- Stores are `settings`, `pages`, and `highlights`.
- `pages` key path is `url`.
- `highlights` key path is `id`.
- `highlights` indexes are `pageUrl` and `createdAt`.
- Page URL storage and lookup remove URL hash fragments.

### Save Pipeline

- Popup sends already-built Markdown content to background.
- Background validates `content` is a string.
- Background checks/request vault folder `readwrite` permission before writing.
- Destination folder follows `subfolderPattern`, defaulting to `clips/YYYY-MM`.
- Filenames are sanitized before writing.
- Duplicate Markdown filenames append `-2`, `-3`, and so on.

### Highlight Pipeline

- Selection mode returns both selected HTML and `selectionText`.
- Visual highlights use `<mark class="webclipper-highlight">`.
- Highlight records are stored only after `SAVE_CLIP` succeeds.
- If visual wrapping fails, fallback metadata is stored from captured selection text/HTML.
- On page load, content script requests stored highlights and reapplies matching text.
- Restore retries once after 1 second for delayed page rendering.
- Restore is exact text-node matching and may skip changed or multi-node text.

---

## Message Contracts

### `GET_CLIP_DATA`

Popup to content script.

Modes:

- `article`
- `selection`

Selection response includes:

```js
{
  title: 'Page title',
  url: 'https://example.com/article',
  byline: '',
  html: '<p>Selected HTML</p>',
  excerpt: '',
  selectionText: 'Selected HTML'
}
```

### `HIGHLIGHT_SELECTION`

Popup to content script.

Request:

```js
{ type: 'HIGHLIGHT_SELECTION', color: '#fff3a3' }
```

Response:

```js
{
  highlights: [
    {
      id: 'uuid-or-generated-id',
      text: 'Selected text',
      html: 'Selected <strong>HTML</strong>',
      color: '#fff3a3',
      createdAt: '2026-05-10T22:30:00.000Z'
    }
  ]
}
```

### `SAVE_CLIP`

Popup to background worker.

Request:

```js
{
  type: 'SAVE_CLIP',
  title: 'Article title',
  filename: 'article-title',
  content: '---\ntitle: "Article title"\n---\n\nMarkdown body'
}
```

Success:

```js
{ ok: true, path: 'clips/2026-05/article-title.md' }
```

### `GET_PAGE_HIGHLIGHTS`

Content script to background worker.

Request:

```js
{ type: 'GET_PAGE_HIGHLIGHTS', url: location.href }
```

Success:

```js
{ ok: true, highlights: [] }
```

---

## Golden Examples

### Markdown Output

```markdown
---
title: "Article Title"
url: "https://example.com/article"
date: "2026-05-10"
tags: [research, web]
---

Article content in Markdown...
```

### Page Record

```js
{
  url: 'https://example.com/article',
  title: 'Article title',
  byline: 'Author',
  lastHighlightedAt: '2026-05-10T22:30:00.000Z'
}
```

### Highlight Record

```js
{
  id: 'uuid-or-generated-id',
  pageUrl: 'https://example.com/article',
  pageTitle: 'Article title',
  text: 'Selected text',
  html: 'Selected <strong>HTML</strong>',
  color: '#fff3a3',
  sourcePath: 'clips/2026-05/article-title.md',
  createdAt: '2026-05-10T22:30:00.000Z'
}
```

---

## Automated Acceptance Gates

Run:

```bash
npm test
git diff --check
node --check src/background.js
node --check src/content.js
node --check src/converter.js
node --check src/options/options.js
node --check src/popup/popup.js
node --check src/storage.js
node --check src/utils.js
```

Expected:

- Vitest exits `0`.
- 23 tests pass.
- No whitespace errors.
- All runtime JavaScript parses.

---

## Manual Acceptance Gates

1. Load the repository root as an unpacked extension.
2. Pick a vault folder.
3. Save an article clip.
4. Confirm a Markdown file is written with expected frontmatter.
5. Select page text and save a selection clip.
6. Confirm selected text is highlighted on the page.
7. Refresh the page and confirm the highlight reappears.
8. Save the same filename twice and confirm the second file appends `-2`.
9. Change default tags and subfolder pattern in options.
10. Confirm later clips use the updated settings.
11. Confirm stored highlights appear in options.
12. Try a restricted page such as `chrome://extensions` and confirm the popup fails gracefully.

---

## Reproducibility Caveats

The specs support behavioral regeneration. They do not guarantee byte-for-byte identical output unless all generated and vendored artifacts are pinned and included.

Sources of non-determinism:

- npm transitive dependency resolution without `package-lock.json`.
- Vendored library content if copied from newer package versions.
- PNG icon generation if regenerated instead of copied.
- Browser permission behavior for File System Access API.
- Highlight restore when source page text or rendering changes.
- Timestamp fields in saved frontmatter and highlight records.

For byte-for-byte regeneration:

- Commit `package-lock.json`.
- Commit vendored files under `lib/`.
- Commit icon PNGs under `icons/`.
- Avoid regenerating artifacts from newer tool versions.
- Use the same Node/npm versions for dependency installation.

---

## Definition of Regenerated Successfully

A regenerated repository is accepted when:

- Required file tree exists.
- Specs coverage matrix has no missing runtime files.
- Automated acceptance gates pass.
- Manual acceptance gates pass in Chrome or Chromium.
- Known limitations match the specs.
- The extension can be reloaded without a build step.

