# Simple List Keeper

A single-page, zero-dependency app for keeping a list of short text items. Every add or remove is saved straight to a JSON file on your computer, with no server, build step, or manual save.

## Features

- **Saves to a real file.** Uses the browser's File System Access API to write directly to a `.json` file you choose.
- **Duplicate detection.** Exact matches are rejected, ignoring case and extra whitespace.
- **Similarity detection.** Close matches, such as typos, are flagged and not added. The check uses Levenshtein distance with a threshold of about 25% of the length (1 edit for items of 4 characters or fewer).
- **Highlights the conflict.** The existing item that matched flashes in the list.
- **Remembers your file.** The file handle is stored in IndexedDB, so the app reconnects on your next visit. The browser may ask you to re-approve access.
- **Export tools.** Show the list as plain text (one item per line) or copy it to the clipboard.
- **Clear all** with a two-click confirmation.
- **Save status indicator** showing Saving, Saved, or an error.

## Requirements

A desktop Chromium-based browser (Chrome, Edge, or Brave). Firefox and Safari don't support the File System Access API, so the app disables its file buttons there.

## Usage

1. Open `simple-list-fsapi.html` in Chrome, Edge, or Brave. You can double-click it. No server is needed.
2. Click **Create new data file** to start a new list, or **Open existing data file** to load a previous one (for example `simple-list-keeper-data.json`).
3. Type an item and press **Enter** (or click **Add**).
4. Remove an item with the **×** on its badge.
5. Use **Switch file** to disconnect and pick a different file.

## Data format

Items are saved as JSON:

```json
{
  "items": ["First item", "Second item"],
  "savedAt": "2026-01-01T12:00:00.000Z"
}
```

When opening a file, the app also accepts a bare JSON array of strings. If the file isn't valid JSON, it reads it as plain text with one item per line.

## Files

| File | Purpose |
| --- | --- |
| `simple-list-fsapi.html` | The entire app (HTML, CSS, and JavaScript) |
| `simple-list-keeper-data.json` | Example data file to connect to |

## Notes

- Your data stays on your machine. Nothing is sent over the network.
- Re-approving file access after reopening the page or restarting the browser is the browser's own security check, not an error.
