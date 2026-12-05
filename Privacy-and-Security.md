# Privacy and Security

A clipboard manager sees everything you copy, so Stash is built to keep as little as possible, for as short a time as possible.

## What is kept, and where

| Kind | Where it lives | Notes |
| --- | --- | --- |
| Text and links | GNOME Shell's memory | Never written anywhere |
| Images | `$XDG_RUNTIME_DIR/stash` (usually `/run/user/<uid>/stash`) | A RAM-backed folder (tmpfs) readable only by you (mode `0700`). It is not on your disk |
| Files | Only the file's location (`file://…`) | The file itself is never copied |

## When it is deleted

- **When an entry leaves the history** (pushed out by newer copies, removed with <kbd>Delete</kbd>, or by **Clear all**): it is deleted at once. Images are removed from the RAM folder immediately.
- **When you log out, restart, or disable Stash:** the whole history is gone, and the image folder is deleted.

There is no "saved" history and no file that could be recovered later.

## What is never recorded

- **Password managers.** Copies that a password manager marks as secret (`x-kde-passwordManagerHint`, used by KeePassXC and others) are skipped.
- **Mouse selections.** Text you only select with the mouse (the "middle-click paste" selection) is ignored.
- **Very large copies.** Anything over 32 MB is skipped.

> [!TIP]
> If you copy a password from somewhere that doesn't mark it, open the picker, select it, and press <kbd>Delete</kbd>.

## Lock screen

Stash stays enabled while the screen is locked so your history survives a lock. While locked, none of it is reachable:

- the top-bar icon is hidden,
- the picker closes if it was open and cannot be opened,
- the shortcut does nothing.

## Network and permissions

- Stash makes **no network connections** and sends nothing anywhere.
- It runs inside GNOME Shell with no helper process. Its only outside interface is the `Toggle` D-Bus method on your own session bus (see [[Settings]]), which opens or closes the picker and reveals nothing.
- The source is small and readable: [github.com/dhruvkshah75/stash](https://github.com/dhruvkshah75/stash). Every version on extensions.gnome.org is reviewed by GNOME volunteers before it is published.
