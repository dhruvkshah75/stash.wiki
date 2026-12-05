# How It Works

## Design goals

1. **Cost nothing while idle.** No timers, no polling, no background process.
2. **Open instantly.** The picker is drawn by GNOME Shell itself, not by a separate app window.
3. **Paste exactly what was copied.** Nothing is shortened, re-encoded or guessed.
4. **Keep nothing longer than needed.** Memory only; evicted entries are deleted at once.

## The pieces

```
GNOME Shell
 └─ Stash extension
     ├─ ClipboardWatcher   listens for clipboard changes (no polling)
     ├─ History            the rolling list of entries
     ├─ ClipboardWriter    puts a chosen entry back on the clipboard
     ├─ StashPopup         the picker (built the first time you open it)
     └─ StashButton        the top-bar icon
```

### Watching the clipboard

GNOME's compositor (Mutter) announces every clipboard change with a signal. Stash wakes up only then and reads **one** format from the new content, in this order of preference:

1. **Files**: the `x-special/gnome-copied-files` or `text/uri-list` lists that file managers provide
2. **Text**
3. **Images**: PNG first, then other bitmap formats

The read is asynchronous and capped at 32 MB, so a huge copy can never stall the desktop.

### The history

Each entry gets a fingerprint (SHA-1 of its content). Copying something already in the list moves it to the top instead of adding a duplicate. When the list is longer than the limit, the least recently used entry is dropped and its resources released at once.

### Putting an entry back

When you press <kbd>Enter</kbd>, Stash becomes the clipboard owner and serves the entry from memory. Apps then paste it with their usual <kbd>Ctrl</kbd> <kbd>V</kbd>; no keystrokes are faked. For files, Stash checks which app has focus and offers the format that app understands (see [[Usage]]), updating it if you switch apps before pasting.

### The picker

The picker is a modal overlay in GNOME Shell's own UI toolkit (St), using the shell theme's menu styles so it matches light and dark mode. It is built the first time you open it and reused afterwards. Image previews are decoded off the main thread by GNOME's texture cache, and checks on copied files (does it still exist? is it a folder?) run in the background, so a slow or unplugged drive can't freeze the desktop.

## Performance

Measured on Ubuntu 24.04, GNOME Shell 46:

| Situation | Cost |
| --- | --- |
| Idle | No difference in CPU use with Stash on or off. It does nothing until you copy |
| A normal copy (up to ~100 KB) | Under 0.3 ms |
| A 5 MB text copy | About 20 ms, once |
| A 32 MB copy (the limit) | About 0.1 s, once |
| Opening and closing the picker | About 7 ms of CPU, animation included |
| Listing 50 entries | 0.2 ms |
| Memory | Text you copied, plus nothing measurable. Images live in the RAM folder, not in the shell |

## Crash safety

Every callback into Stash is wrapped so an unexpected error is logged and contained instead of breaking GNOME Shell. Disabling Stash, locking the screen or unplugging a monitor while the picker is open all close it cleanly and release keyboard focus.
