# Usage

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/picker-dark.png">
    <img src="images/picker-light.png" width="560" alt="The Stash picker">
  </picture>
</p>

## The basic flow

1. Copy things as usual with <kbd>Ctrl</kbd> <kbd>C</kbd>. Stash records each copy in the background.
2. When you want an older one, press <kbd>Super</kbd> <kbd>C</kbd>. The picker opens in the middle of the screen.
3. Move to the entry with <kbd>↑</kbd> <kbd>↓</kbd> and press <kbd>Enter</kbd>. The picker closes and the entry is now on the clipboard.
4. Paste with <kbd>Ctrl</kbd> <kbd>V</kbd> wherever you like, as many times as you like.

The entry that is on the clipboard right now has a check mark (✓).

## Keyboard

| Key | Action |
| --- | --- |
| <kbd>Super</kbd> <kbd>C</kbd> | Open the picker. Press again to close it |
| <kbd>↑</kbd> <kbd>↓</kbd> | Move through entries |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> <kbd>Tab</kbd> | Same as <kbd>↓</kbd> / <kbd>↑</kbd> |
| <kbd>Ctrl</kbd> <kbd>N</kbd> / <kbd>Ctrl</kbd> <kbd>P</kbd> | Same as <kbd>↓</kbd> / <kbd>↑</kbd> |
| <kbd>Page Down</kbd> / <kbd>Page Up</kbd> | Jump 6 entries |
| <kbd>Enter</kbd> | Put the selected entry on the clipboard and close |
| Any text | Filter the list |
| <kbd>Delete</kbd> | Remove the selected entry from history* |
| <kbd>Esc</kbd> | Clear the search; press again to close |

\* While you are typing a search, <kbd>Delete</kbd> edits the search text unless the cursor is at its end.

## Mouse

- Click the **clipboard icon** in the top bar to open or close the picker.
- Click an entry to put it on the clipboard.
- Click outside the picker to close it.
- **Clear all** (bottom right) empties the history. It asks for a second click within 3 seconds, so one stray click can't wipe it.

## What gets stored

| You copy | Shown as | Pasted as |
| --- | --- | --- |
| Text | The first line, with a line or character count for long text | The full original text |
| A link | The link, with a link icon | The link |
| An image (e.g. a screenshot) | A preview and its size in pixels | The original image |
| A file in a file manager | The file name and its folder | See below |
| Several files | The first file name and "and N more" | All of the files |

Copying the same thing again moves it to the top instead of adding a duplicate.

### How copied files paste

GNOME apps disagree about what a "copied file" is, so Stash looks at the app you paste into and offers the form it understands:

| Pasting into | You get |
| --- | --- |
| Files (Nautilus), Nemo, Thunar, Dolphin, Caja, PCManFM, desktop icons | A copy of the file |
| Browsers (Firefox, Chrome, Chromium, Brave, Edge, Vivaldi, Opera, Epiphany, LibreWolf, Zen), Slack, Discord, Teams, Telegram, Signal, WhatsApp, Element, Thunderbird, Evolution, Geary, Mailspring | The file, as an upload or attachment |
| Anything else (editors, terminals, …) | The file's path, e.g. `/home/you/Documents/report.pdf` |

Files are stored **by reference** only: Stash remembers where the file is, never a copy of it. If the file is moved or deleted, its entry shows **Missing**.

## The rolling history

Stash keeps your **25 most recent** entries (you can change this in [[Settings]]).

- Each new copy goes to the top.
- When all 25 are used, the next copy drops the entry you used **least recently**.
- Choosing an older entry, or copying it again, moves it back to the top so it isn't dropped.
- Deleting entries you don't need frees room, so nothing is dropped until the history is full again.

## Search

Typing filters the list as you type. It matches the text of text entries and the names of files. Typing `image` or `screenshot` shows images.

## Limits

- **Size:** one copy can be up to **32 MB**. Anything larger is skipped rather than cut short, so you never paste half of something.
- **Formats:** images are kept as PNG, JPEG, GIF, WebP or BMP, whichever the source app offers (PNG preferred). SVG images are not stored as images.
- **Selection:** only real copies (<kbd>Ctrl</kbd> <kbd>C</kbd>, Copy in a menu) are recorded. Text you merely select with the mouse is not.
