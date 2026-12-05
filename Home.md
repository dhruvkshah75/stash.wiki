<p align="center">
  <img src="images/logo.svg" width="88" alt="Stash logo">
</p>

<h1 align="center">Stash</h1>

<p align="center">
  Keyboard-first clipboard history for GNOME.<br>
  Press <kbd>Super</kbd> <kbd>C</kbd>, pick an entry, paste it anywhere.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="images/picker-light.png">
    <img src="images/picker-dark.png" width="640" alt="The Stash picker showing recent text, links, images and files">
  </picture>
</p>

---

Stash is a GNOME Shell extension that remembers your recent copies, including text, images and files, and brings any of them back with two keys. It is drawn by GNOME Shell itself, so it opens instantly, follows your theme, and needs no separate app or background service.

## At a glance

| | |
| --- | --- |
| **Open** | <kbd>Super</kbd> <kbd>C</kbd> or the clipboard icon in the top bar |
| **Choose** | <kbd>↑</kbd> <kbd>↓</kbd> then <kbd>Enter</kbd>, or type to filter |
| **Paste** | <kbd>Ctrl</kbd> <kbd>V</kbd> in any app |
| **Keeps** | Your last 25 copies (adjustable from 5 to 50) |
| **Stores** | Text, links, images and copied files |
| **Where** | In memory only. Nothing is written to disk |
| **Cost** | No background process, no polling, no measurable idle CPU |

## Features

- **Rolling history.** Every copy goes to the top. When the history is full, the entry you used least recently is dropped to make room.
- **Exact copies.** Text and images come back exactly as you copied them, up to 32 MB each. Nothing is shortened.
- **Image previews.** Screenshots and pictures show a real preview, so you can tell them apart at a glance.
- **Smart file pasting.** Copied files paste as files in a file manager, as attachments in browsers and chat apps, and as paths everywhere else.
- **Search.** Start typing to filter by text or file name.
- **Private by design.** History lives in memory, is cleared at logout, and skips copies marked by password managers.
- **Native.** Uses your GNOME Shell theme, in light and dark mode.

## Pages

- [[Installation]]: from extensions.gnome.org, a zip, or source
- [[Usage]]: keys, mouse, what gets stored and how files paste
- [[Settings]]: history size, shortcut and command-line options
- [[Privacy and Security|Privacy-and-Security]]: what is kept, where, and for how long
- [[How It Works|How-It-Works]]: design and performance
- [[Troubleshooting]]: common questions and fixes
- [[Development]]: building, testing and releasing

## Requirements

GNOME Shell 46 (Ubuntu 24.04 LTS). Tested on Wayland.

## License

Stash is free software under the [GPL-2.0-or-later](https://github.com/dhruvkshah75/stash/blob/main/LICENSE) license.
