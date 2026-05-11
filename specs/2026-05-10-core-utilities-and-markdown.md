# Core Utilities and Markdown Conversion — Spec

**Date:** 2026-05-10
**Status:** Implemented

---

## Scope

This spec covers the pure logic modules that are safe to exercise with Vitest:

- `src/utils.js`
- `src/converter.js`
- `tests/utils.test.js`
- `tests/converter.test.js`

These modules must not depend on Chrome extension APIs, DOM globals, IndexedDB, or the File System Access API.

---

## `src/utils.js`

### `sanitizeFilename(title)`

Purpose: convert a page title or user-entered filename into a filesystem-safe Markdown basename.

Behavior:

- Lowercases input.
- Replaces non-word, non-space, non-dash characters with spaces.
- Trims leading/trailing whitespace.
- Converts spaces and underscores to dashes.
- Collapses repeated dashes.
- Removes leading/trailing dashes.
- Truncates to 80 characters.
- Allows an empty string.

Examples:

| Input | Output |
|---|---|
| `Hello World` | `hello-world` |
| `Hello: World & More!` | `hello-world-more` |
| `foo---bar` | `foo-bar` |
| `  hello  ` | `hello` |

### `generateFilename(baseName, existingNames)`

Purpose: avoid overwriting existing Markdown files.

Behavior:

- Returns `baseName` if it is not in `existingNames`.
- If `baseName` exists, appends `-2`.
- If `baseName-2` exists, increments until the first available number.
- Expects `existingNames` to be a `Set` of basenames without `.md`.

### `assembleFrontmatter({ title, url, date, tags })`

Purpose: build YAML frontmatter for saved Markdown files.

Behavior:

- Emits `title`, `url`, `date`, and `tags`.
- Wraps title in double quotes.
- Escapes double quotes in title.
- Formats tags as a YAML inline array.
- Allows empty tags as `tags: []`.

Output format:

```markdown
---
title: "Article Title"
url: "https://example.com/article"
date: "2026-05-10"
tags: [research, web]
---
```

### `getSubfolderPath(pattern, now)`

Purpose: resolve user-configurable vault subfolders.

Behavior:

- Replaces `YYYY` with the four-digit year.
- Replaces `MM` with the zero-padded month.
- Leaves patterns without recognized tokens unchanged.
- Defaults `now` to the current date.

Example:

```js
getSubfolderPath('clips/YYYY-MM', new Date('2026-05-10')) === 'clips/2026-05'
```

---

## `src/converter.js`

### `createConverter(TurndownService, gfm)`

Purpose: create a configured Turndown instance.

Behavior:

- Uses ATX headings.
- Uses fenced code blocks.
- Applies the GFM plugin.
- Overrides strikethrough output to use double tildes: `~~text~~`.

Design constraint:

- Dependencies are injected so tests can use npm packages while extension runtime can use vendored browser files.

### `convertToMarkdown(html, td)`

Purpose: convert clipped HTML to Markdown.

Behavior:

- Delegates to the supplied Turndown instance.
- Returns Markdown as a string.
- Does not mutate or sanitize HTML itself.

Runtime constraint:

- Conversion must happen in a document context such as `src/popup/popup.js`.
- Conversion must not happen in the MV3 service worker because Turndown touches DOM globals such as `document`.

---

## Test Coverage

`tests/utils.test.js` covers:

- Filename sanitization.
- Duplicate filename generation.
- Frontmatter assembly.
- Subfolder pattern resolution.

`tests/converter.test.js` covers:

- Headings.
- Paragraphs.
- Bold text.
- GFM tables.
- GFM strikethrough.
- Fenced code blocks.

---

## Manual QA

These units are primarily covered by Vitest:

```bash
npm test
```

Manual browser QA should verify that generated files use sanitized filenames, expected subfolders, and valid frontmatter.

