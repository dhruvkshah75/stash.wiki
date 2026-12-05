# Settings

Open the settings window from **Extension Manager** (the gear next to Stash), from the **Extensions** app, or with:

```bash
gnome-extensions prefs stash@dks75
```

| Setting | Default | Range | What it does |
| --- | --- | --- | --- |
| **History size** | 25 | 5 to 50 | How many entries are kept. Lowering it drops the oldest entries straight away |
| **Shortcut** | `<Super>c` | Any key combination | Opens and closes the picker |

Changes apply immediately; no logout needed.

## Choosing a shortcut

Shortcuts use GNOME's accelerator format:

| You want | Write |
| --- | --- |
| <kbd>Super</kbd> <kbd>C</kbd> | `<Super>c` |
| <kbd>Super</kbd> <kbd>Shift</kbd> <kbd>V</kbd> | `<Super><Shift>v` |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>H</kbd> | `<Control><Alt>h` |

Avoid combinations GNOME already uses. For example, <kbd>Super</kbd> <kbd>V</kbd> opens the notification list.

## From the command line

Stash's settings schema ships inside the extension, so point `gsettings` at it:

```bash
SCHEMAS=~/.local/share/gnome-shell/extensions/stash@dks75/schemas

# Keep 40 entries
gsettings --schemadir $SCHEMAS set org.gnome.shell.extensions.stash history-size 40

# Use Super+Shift+V
gsettings --schemadir $SCHEMAS set org.gnome.shell.extensions.stash toggle-shortcut "['<Super><Shift>v']"

# Back to defaults
gsettings --schemadir $SCHEMAS reset org.gnome.shell.extensions.stash history-size
gsettings --schemadir $SCHEMAS reset org.gnome.shell.extensions.stash toggle-shortcut
```

## Opening the picker from a script

Stash exposes one D-Bus method that opens or closes the picker. Use it to bind the picker to a mouse button, a custom shortcut in *Settings → Keyboard*, or another tool:

```bash
gdbus call --session \
  --dest org.gnome.Shell \
  --object-path /org/gnome/Shell/Extensions/Stash \
  --method org.gnome.Shell.Extensions.Stash.Toggle
```
