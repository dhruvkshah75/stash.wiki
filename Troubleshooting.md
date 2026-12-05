# Troubleshooting

### I installed Stash but nothing happens

On Wayland, GNOME Shell loads newly installed extensions only at login. Log out and back in, then make sure it is enabled:

```bash
gnome-extensions enable stash@dks75
gnome-extensions info stash@dks75
```

`State` should read `ACTIVE`. If it says `ERROR` or `OUT OF DATE`, check your GNOME version with `gnome-shell --version`: Stash supports GNOME Shell 46.

### <kbd>Super</kbd> <kbd>C</kbd> does nothing

- Another app or extension may use the same shortcut. Pick a different one in [[Settings]].
- The picker won't open over another system dialog (for example a password prompt) or on the lock screen. That is intentional.
- Clicking the top-bar icon should still work. If it does, the problem is the shortcut, not Stash.

### <kbd>Ctrl</kbd> <kbd>V</kbd> pastes nothing in the terminal

Terminals paste with <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>V</kbd>.

### A copied file pastes as a path

That is the fallback for apps that don't accept files, such as text editors and terminals. In a file manager it pastes the file itself, and in browsers and chat apps it attaches it. If an app that accepts files gets a path, please [open an issue](https://github.com/dhruvkshah75/stash/issues) with the app's name.

### An entry says "Missing"

That file was moved, renamed or deleted after you copied it. Stash stores files by reference, so it can't bring it back. Press <kbd>Delete</kbd> to remove the entry.

### Something I copied isn't in the list

It was probably one of these:

- larger than 32 MB,
- marked as secret by a password manager,
- only selected with the mouse, not copied.

### An image won't paste into an app

Some apps accept only text. Paste into an app that takes images (an image editor, a chat app, a document) instead.

### My history disappeared

History is kept in memory only, by design, so it is cleared when you log out, restart, or disable and re-enable Stash. It is *not* cleared when the screen locks.

### Reading the logs

Stash logs only errors, all starting with `Stash:`:

```bash
journalctl --user -b -o cat /usr/bin/gnome-shell | grep Stash
```

Include these lines when you [report a bug](https://github.com/dhruvkshah75/stash/issues/new), along with your Ubuntu and GNOME Shell versions.
