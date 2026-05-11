# Storage and Data Model — Spec

**Date:** 2026-05-10
**Status:** Implemented

---

## Scope

This spec covers `src/storage.js`, the extension's IndexedDB database, and the local data contracts used by popup, options, background, and content scripts.

---

## Database

Database name: `webclipper`

Current version: `2`

Stores:

- `settings`
- `pages`
- `highlights`

Version `1` contained only `settings`. Version `2` adds highlight persistence.

---

## Store: `settings`

Type: key/value object store.

Keys:

- `vaultHandle`
- `settings`

### Vault Handle

Stored by:

- `saveVaultHandle(handle)`

Read by:

- `getVaultHandle()`

Value:

- A `FileSystemDirectoryHandle` selected through `window.showDirectoryPicker()`.

Rules:

- Returns `null` when no vault folder has been selected.
- Permission can expire or be revoked; callers must query/request permission before writing.

### User Settings

Stored by:

- `saveSettings(settings)`

Read by:

- `getSettings()`

Default:

```js
{
  defaultTags: [],
  subfolderPattern: 'clips/YYYY-MM'
}
```

---

## Store: `pages`

Key path: `url`

Purpose: track pages that have one or more stored highlights.

Record:

```js
{
  url: 'https://example.com/article',
  title: 'Article title',
  byline: 'Author',
  lastHighlightedAt: '2026-05-10T22:30:00.000Z'
}
```

Rules:

- The URL key is normalized by removing the hash fragment.
- Saving a new highlight for an existing URL updates page metadata and `lastHighlightedAt`.

---

## Store: `highlights`

Key path: `id`

Indexes:

- `pageUrl`
- `createdAt`

Purpose: persist individual selection highlights.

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

Rules:

- `id` comes from the content script when available.
- If no ID is supplied, storage creates one.
- `pageUrl` is normalized by removing the hash fragment.
- `color` defaults to `#fff3a3`.
- `sourcePath` is the saved Markdown path returned by `SAVE_CLIP`.

---

## Public API

### `getVaultHandle()`

Returns the stored vault handle or `null`.

### `saveVaultHandle(handle)`

Persists the selected vault folder handle.

### `getSettings()`

Returns saved settings or defaults.

### `saveSettings(settings)`

Persists default tags and subfolder pattern.

### `savePageHighlight({ page, highlight })`

Creates or updates a page record, then stores a highlight record in the same transaction.

Returns the saved highlight record.

### `getStoredPagesWithHighlights()`

Returns pages sorted by most recent highlight, each with highlights sorted newest first.

Used by the options page.

### `getHighlightsForPage(pageUrl)`

Returns highlights for a normalized page URL sorted oldest first.

Used by the background worker to answer content-script restore requests.

---

## Error Handling

| Scenario | Handling |
|---|---|
| IndexedDB open fails | Promise rejects; caller displays or suppresses according to workflow |
| No vault handle | `getVaultHandle()` resolves `null` |
| No settings | `getSettings()` returns defaults |
| Highlight storage transaction fails | Promise rejects; popup save flow shows an error if it happens before success UI |
| Invalid URL for normalization | Original URL string is used |

---

## Test Strategy

Storage is not unit tested in Node because it depends on browser IndexedDB and structured cloning of `FileSystemDirectoryHandle`.

Manual QA:

1. Pick a vault folder.
2. Reopen popup and confirm folder name is shown.
3. Save settings and reopen options to confirm persistence.
4. Save a selection highlight.
5. Reopen options and confirm page/highlight records appear.
6. Refresh the source page and confirm highlights restore.

