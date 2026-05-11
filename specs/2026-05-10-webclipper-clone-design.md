# Web Clipper Clone — Design Spec

**Date:** 2026-05-10
**Status:** Approved

---

## Overview

A Chrome browser extension (Manifest V3) that clips web content — article text or selected text — and saves it as a Markdown file directly to a local folder (e.g. an Obsidian vault). Modeled after the official Obsidian Web Clipper.

---

## Architecture

Four components communicate via `chrome.runtime.sendMessage`:

### Content Script (`src/content.js`)
Injected into every page. Responds to `GET_CLIP_DATA` messages from the popup.

- **Article mode:** Clones the document, runs `Readability.parse()`, returns `{ title, content (HTML), excerpt, byline }`
- **Selection mode:** Reads `window.getSelection()`, wraps in a `<div>`, returns as HTML
- **Highlight mode:** Wraps saved selections in `<mark class="webclipper-highlight">` elements and returns highlight records
- **Restore mode:** Requests stored highlights for `location.href` and reapplies them by matching saved text after page load
- Also captures: `document.title`, `location.href`, `document.querySelector('meta[name=author]')`

### Service Worker (`src/background.js`)
Handles the file-writing portion of the save pipeline. Receives `SAVE_CLIP` messages from the popup.

1. Retrieves `FileSystemDirectoryHandle` from IndexedDB
2. Creates subfolder path if needed (e.g. `clips/2026-05`)
3. Writes the Markdown content via File System Access API
4. Responds `{ ok: true, path }` or `{ ok: false, error }`

### Popup (`src/popup/`)
Opens when user clicks the toolbar icon.

- Sends `GET_CLIP_DATA` to content script on open
- Converts HTML → Markdown via Turndown.js (with GFM plugin for tables/strikethrough/code blocks)
- Assembles YAML frontmatter (title, url, date, tags)
- For selection clips, sends `HIGHLIGHT_SELECTION` and stores page/highlight records in IndexedDB
- Displays: mode toggle (Article / Selection), clip preview (title + excerpt), editable filename field, optional tags field, Save button, vault path in footer
- States: normal → saving (spinner, disabled) → success (green, shows path, auto-closes 1.5s) / error (red banner)
- First-run state: if no vault folder is set, replaces preview with a CTA to pick a folder

### Options Page (`src/options/`)
Opened via the ⚙ Settings link in the popup or via `chrome://extensions`.

- Vault folder picker (File System Access API directory picker, stored in IndexedDB)
- Default tags field
- Subfolder pattern field (default: `clips/YYYY-MM`)
- Stored highlights view grouped by page

---

## Data Flow

```
User clicks icon
  → popup.js sends GET_CLIP_DATA → content.js
  ← content.js returns { html, title, url, byline }
  → User edits filename/tags, clicks Save
  → selection mode: popup.js sends HIGHLIGHT_SELECTION → content.js
  ← content.js returns highlight records
  → popup.js converts HTML to Markdown and assembles frontmatter
  → popup.js sends SAVE_CLIP → background.js
    → Retrieves FileSystemDirectoryHandle from IndexedDB
    → Creates subfolder, writes filename.md
  ← background.js responds { ok, path/error }
  → selection mode: popup.js stores page/highlight records in IndexedDB
  → Popup shows success or error state
```

### Output file format

```markdown
---
title: "Article Title"
url: "https://example.com/article"
date: "2026-05-10"
tags: [research, web]
---

Article content in Markdown...
```

---

## Error Handling

| Scenario | Handling |
|---|---|
| No vault folder set | Popup shows first-run CTA instead of clip preview |
| FSAPI permission revoked | Service worker catches `NotAllowedError`; popup prompts re-grant via Settings |
| Readability fails (non-article page) | Falls back to `document.body.innerHTML`; popup shows warning banner |
| Duplicate filename | Appends `-2`, `-3`, etc. before writing |
| Content script unreachable (e.g. `chrome://` page) | Popup catches messaging error, shows "Can't clip this page" |
| Highlight wrapping fails | Clip still saves; popup stores the captured selection HTML/text as highlight metadata |
| Stored highlight text no longer appears on page | Restore skips that highlight; stored record remains visible in Settings |

---

## Tech Stack

- **Platform:** Chrome / Chromium, Manifest V3
- **HTML/CSS conversion:** Turndown.js + turndown-plugin-gfm (vendored)
- **Article extraction:** Mozilla Readability.js (vendored)
- **Persistence:** File System Access API + IndexedDB (for `FileSystemDirectoryHandle`, settings, pages, and highlights)
- **No build step** — plain JS, vendored libs, load as unpacked extension

---

## Project Structure

```
webclipper-clone/
├── manifest.json
├── src/
│   ├── background.js
│   ├── content.js
│   ├── popup/
│   │   ├── popup.html
│   │   └── popup.js
│   └── options/
│       ├── options.html
│       └── options.js
├── lib/
│   ├── Readability.js
│   ├── turndown.js
│   └── turndown-gfm.js
├── icons/
└── tests/
```

---

## Testing

- **Unit tests (Vitest):** Turndown conversion, frontmatter assembly, filename sanitization, duplicate filename logic
- **Manual E2E:** Load as unpacked extension, clip an article page, a text selection, and a non-article page; verify `.md` output in vault folder
- No automated browser E2E (overhead not justified for a clone project)

## Related Specs

- [Specs Index](README.md)
- [Persistent Selection Highlights](2026-05-10-persistent-selection-highlights.md)
- [Core Utilities and Markdown Conversion](2026-05-10-core-utilities-and-markdown.md)
- [Storage and Data Model](2026-05-10-storage-and-data-model.md)
- [Background Save Pipeline](2026-05-10-background-save-pipeline.md)
- [Popup and Options UI](2026-05-10-popup-and-options-ui.md)
- [Extension Packaging and Testing](2026-05-10-extension-packaging-and-testing.md)
- [Web Clipper Clone Regeneration Spec](2026-05-10-regeneration-spec.md)
