# Popup and Options UI — Spec

**Date:** 2026-05-10
**Status:** Implemented

---

## Scope

This spec covers:

- `src/popup/popup.html`
- `src/popup/popup.js`
- `src/options/options.html`
- `src/options/options.js`

---

## Popup

### Responsibilities

- Check whether a vault folder has been selected.
- Load user settings.
- Fetch clip data from the active tab.
- Let the user choose Article or Selection mode.
- Let the user edit filename and tags.
- Convert clipped HTML to Markdown.
- Assemble frontmatter.
- Send completed Markdown content to the background worker for writing.
- Trigger and store selection highlights.
- Open the options page.

### First-Run State

Shown when `getVaultHandle()` returns `null`.

Behavior:

- Hide main clipping UI.
- Show `Choose Vault Folder`.
- On folder selection, save the handle and load clip data.

### Main State

Shown when a vault folder exists.

Fields:

- Article/Selection mode toggle.
- Clip title.
- Clip excerpt.
- Filename input.
- Tags input.
- Save button.
- Vault folder footer.

### Clip Data Loading

Behavior:

1. Query active tab.
2. Send `GET_CLIP_DATA`.
3. If messaging fails, inject `lib/Readability.js` and `src/content.js` with `chrome.scripting.executeScript()`.
4. Retry `GET_CLIP_DATA`.
5. Populate preview and filename.
6. Enable Save.

Error state:

- If messaging still fails, disable Save and show `Can't clip this page`.

### Save Flow

Behavior:

1. Disable Save and show spinner.
2. Parse comma-separated tags.
3. In selection mode, send `HIGHLIGHT_SELECTION`.
4. Convert clipped HTML to Markdown.
5. Assemble frontmatter.
6. Send `SAVE_CLIP` with title, filename, and final content.
7. On success, store selection highlight records when in selection mode.
8. Show success text and auto-close after 1.5 seconds.
9. On error, restore Save button and show error banner.

### Selection Highlight Storage

Rules:

- Store page/highlight records only after `SAVE_CLIP` succeeds.
- If visual highlighting returns no records, use captured `selectionText` and `html` as fallback metadata.
- Store the returned saved path as `sourcePath`.

---

## Options Page

### Responsibilities

- Select and persist the vault folder.
- Edit default tags.
- Edit subfolder pattern.
- Display stored highlights grouped by page.

### Settings Form

Fields:

- Vault folder display.
- Default tags input.
- Subfolder pattern input.

Save behavior:

- Convert comma-separated default tags to an array.
- Use `clips/YYYY-MM` when the pattern input is blank.
- Save through `saveSettings()`.
- Show transient `Settings saved.` status.

### Stored Highlights View

Behavior:

- Load `getStoredPagesWithHighlights()`.
- Show an empty state when there are no highlights.
- For each page, show title and URL.
- Show up to five highlights per page.
- For each highlight, show text and metadata.
- Metadata includes timestamp and saved Markdown path when present.

---

## Accessibility and UX Constraints

- Keep popup compact for Chrome's extension popup surface.
- Disable Save while clip data is loading or while saving.
- Keep errors visible in the popup instead of throwing uncaught exceptions.
- Do not require a build step or framework.

---

## Manual QA

1. Open popup before selecting a vault and confirm first-run CTA.
2. Select a vault from popup.
3. Confirm article mode loads a title and filename.
4. Switch to selection mode with selected text and confirm preview loads.
5. Save article clip.
6. Save selection clip.
7. Confirm success state and auto-close.
8. Trigger a restricted page error and confirm Save is disabled.
9. Open options, save default tags and subfolder pattern.
10. Reopen options and confirm settings persist.
11. Confirm stored highlights render after saving a selection clip.

