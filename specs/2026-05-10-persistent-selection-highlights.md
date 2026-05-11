# Persistent Selection Highlights — Feature Spec

**Date:** 2026-05-10
**Status:** Implemented

---

## Overview

Selection clips should behave as durable highlights, not just one-time Markdown saves. When a user saves a selection, the extension highlights the selected text on the current page, stores the highlight metadata locally, and reapplies stored highlights when the same page is loaded again.

This feature is intentionally local-first. Highlight records live in the extension's IndexedDB database and are grouped by source page. The saved Markdown file remains the durable export artifact in the user's vault.

---

## Goals

- Highlight selected text on the source page after a successful selection clip.
- Store the source page and highlight records in IndexedDB.
- Show stored highlights in the options page grouped by page.
- Reapply stored highlights after page refresh or revisit.
- Keep clipping functional if visual highlighting fails.

## Non-Goals

- Cross-device sync.
- User accounts or remote storage.
- Full text anchoring with DOM position/range selectors.
- Editing or deleting highlights from the UI.
- Highlight color picker.

---

## User Flow

1. User selects text on a normal web page.
2. User opens the popup and switches to `Selection`.
3. Popup requests selection clip data with `GET_CLIP_DATA`.
4. User clicks `Save`.
5. Popup asks the content script to apply a visual highlight with `HIGHLIGHT_SELECTION`.
6. Popup converts the selected HTML to Markdown and asks the service worker to write the `.md` file.
7. After the save succeeds, popup stores the page and highlight records in IndexedDB.
8. On future page loads, the content script requests stored highlights for the current URL and reapplies matching highlights.

---

## Components

### `src/content.js`

Responsibilities:

- Return selected HTML and selected text for `GET_CLIP_DATA`.
- Apply visual highlights for `HIGHLIGHT_SELECTION`.
- Restore stored highlights on page load.
- Avoid duplicate listener registration when injected manually by the popup.

Highlight markup:

```html
<mark class="webclipper-highlight" data-webclipper-highlight-id="...">
  selected text
</mark>
```

Restore behavior:

- On content-script load, send `GET_PAGE_HIGHLIGHTS` to the background worker with `location.href`.
- Try restore immediately.
- Retry once after 1 second for pages that render content after `document_idle`.
- For each stored highlight, find the first text node containing the saved highlight text.
- Skip ignored contexts: existing highlights, `script`, `style`, `textarea`, `input`, `select`, `option`, `code`, and `pre`.

### `src/popup/popup.js`

Responsibilities:

- Keep normal article clipping unchanged.
- In selection mode, call `HIGHLIGHT_SELECTION` before writing the Markdown file.
- Write the Markdown file through `SAVE_CLIP`.
- Store highlight metadata only after the file save succeeds.
- If visual wrapping fails, store fallback highlight metadata from the captured selection text/HTML.

### `src/background.js`

Responsibilities:

- Handle `SAVE_CLIP` for Markdown file writing.
- Handle `GET_PAGE_HIGHLIGHTS` for content-script restore.
- Keep DOM-dependent conversion out of the service worker.

### `src/storage.js`

Responsibilities:

- Store settings and vault handle.
- Store highlighted pages.
- Store individual highlight records.
- Query highlights by normalized page URL.

### `src/options/`

Responsibilities:

- Show stored highlights grouped by page.
- Display page title, URL, highlight text, timestamp, and saved Markdown path when available.

---

## Data Model

IndexedDB database: `webclipper`

Database version: `2`

### `settings` store

Existing key/value store.

Keys:

- `vaultHandle`
- `settings`

### `pages` store

Key path: `url`

Record:

```js
{
  url: 'https://example.com/article',
  title: 'Article title',
  byline: 'Author name',
  lastHighlightedAt: '2026-05-10T22:30:00.000Z'
}
```

### `highlights` store

Key path: `id`

Indexes:

- `pageUrl`
- `createdAt`

Record:

```js
{
  id: 'uuid-or-generated-id',
  pageUrl: 'https://example.com/article',
  pageTitle: 'Article title',
  text: 'Selected text',
  html: 'Selected <strong>HTML</strong>',
  color: '#fff3a3',
  sourcePath: 'clips/2026-05/article.md',
  createdAt: '2026-05-10T22:30:00.000Z'
}
```

Page URLs are normalized by removing the URL hash before storage and lookup.

---

## Runtime Messages

### `GET_CLIP_DATA`

Popup → content script

Request:

```js
{ type: 'GET_CLIP_DATA', mode: 'selection' }
```

Selection response:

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

Popup → content script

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

### `GET_PAGE_HIGHLIGHTS`

Content script → background worker

Request:

```js
{ type: 'GET_PAGE_HIGHLIGHTS', url: location.href }
```

Response:

```js
{
  ok: true,
  highlights: [
    {
      id: 'uuid-or-generated-id',
      pageUrl: 'https://example.com/article',
      text: 'Selected text',
      color: '#fff3a3'
    }
  ]
}
```

---

## Error Handling

| Scenario | Handling |
|---|---|
| No active selection | Selection clip has empty highlight list; nothing is visually highlighted |
| Visual highlight wrapping fails | Markdown save still proceeds; popup stores fallback text/HTML metadata |
| Markdown file save fails | Highlight records are not stored |
| Stored text no longer appears on page | Restore skips that highlight; record remains visible in Settings |
| Page has duplicate matching text | Restore highlights the first matching text node |
| URL hash changes | Hash is ignored for storage and lookup |
| Restricted page | Content script cannot run; popup shows the existing "Can't clip this page" error |

---

## Known Limitations

- Restore is text-match based, not DOM-position based.
- Multi-node selections are stored correctly, but restore currently requires the saved text to exist in a single text node.
- If the page changes its copy, the stored record remains but the visual highlight may not reappear.
- Highlights are local to the browser profile.
- Reloaded highlights are not included in the page's original source; they are reapplied by the extension after load.

---

## Manual QA

1. Reload the unpacked extension in `chrome://extensions`.
2. Refresh a normal article page.
3. Select a sentence.
4. Open the popup and choose `Selection`.
5. Save the clip.
6. Confirm the selected sentence is highlighted on the page.
7. Refresh the page.
8. Confirm the highlight reappears.
9. Open extension settings.
10. Confirm the page appears under `Stored Highlights`.
11. Confirm the highlight text and saved Markdown path are shown.
12. Test a page where the same selected text appears multiple times and confirm the first matching occurrence is highlighted after refresh.
13. Test a restricted page such as `chrome://extensions` and confirm the popup fails gracefully.

