# Background Save Pipeline — Spec

**Date:** 2026-05-10
**Status:** Implemented

---

## Scope

This spec covers `src/background.js`, the MV3 service worker responsible for file writes and stored-highlight lookup.

---

## Runtime Constraints

- Runs as a Manifest V3 ES module service worker.
- Has no DOM and must not import DOM-dependent libraries such as Turndown.
- Receives messages through `chrome.runtime.onMessage`.
- Uses IndexedDB helpers from `src/storage.js`.
- Uses pure helpers from `src/utils.js`.

---

## Messages

### `SAVE_CLIP`

Popup → background worker

Request:

```js
{
  type: 'SAVE_CLIP',
  title: 'Article title',
  filename: 'article-title',
  content: '---\ntitle: "Article title"\n---\n\nMarkdown body'
}
```

Response on success:

```js
{
  ok: true,
  path: 'clips/2026-05/article-title.md'
}
```

Response on failure:

```js
{
  ok: false,
  error: 'No vault folder set'
}
```

Behavior:

1. Validate that `content` is a string.
2. Load the stored vault folder handle.
3. Return an error if no vault folder is set.
4. Query `readwrite` permission.
5. Request `readwrite` permission if needed.
6. Return `NotAllowedError` if permission is denied.
7. Load settings.
8. Resolve the subfolder path with `getSubfolderPath()`.
9. Create missing subfolders.
10. Read existing `.md` filenames in the destination folder.
11. Sanitize the user-provided filename or title.
12. Deduplicate the basename with `generateFilename()`.
13. Write the content to `${finalName}.md`.
14. Return the relative saved path.

### `GET_PAGE_HIGHLIGHTS`

Content script → background worker

Request:

```js
{
  type: 'GET_PAGE_HIGHLIGHTS',
  url: 'https://example.com/article'
}
```

Response:

```js
{
  ok: true,
  highlights: []
}
```

Behavior:

- Queries `src/storage.js#getHighlightsForPage(url)`.
- Returns an empty array on lookup failure with `ok: false`.

---

## File System Behavior

Subfolder creation:

- Split `subfolderPath` on `/`.
- Ignore empty path segments.
- Create each directory with `{ create: true }`.

Duplicate detection:

- Iterate destination directory entries.
- Include only file entries ending in `.md`.
- Strip `.md` before passing names to `generateFilename()`.

Filename safety:

- Always run the final base candidate through `sanitizeFilename()`.
- If sanitization yields an empty string, use `untitled`.

---

## Error Handling

| Scenario | Response |
|---|---|
| Missing content | `{ ok: false, error: 'No clip content provided' }` |
| No vault folder | `{ ok: false, error: 'No vault folder set' }` |
| Permission denied | `{ ok: false, error: 'NotAllowedError' }` |
| File write exception | `{ ok: false, error: err.message }` |
| Unknown message | `false` from listener |

---

## Manual QA

1. Save a clip with no vault selected and confirm popup shows the first-run flow.
2. Select a vault folder and save a clip.
3. Confirm the file exists at the returned path.
4. Save with the same filename twice and confirm `-2` is appended.
5. Revoke folder permission if possible and confirm the popup asks the user to re-grant permission.
6. Save with an unsafe filename and confirm the written file is sanitized.

