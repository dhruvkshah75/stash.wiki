# Development

## Layout

```
stash/
├── stash@dks75/              the extension
│   ├── metadata.json
│   ├── extension.js          enable/disable, capture, select, top-bar icon
│   ├── prefs.js              settings window (libadwaita)
│   ├── stylesheet.css
│   ├── icons/                top-bar icon
│   ├── schemas/              GSettings schema
│   └── lib/
│       ├── capture.js        clipboard watcher
│       ├── clipboardWriter.js
│       ├── history.js        rolling history (no Shell imports, unit tested)
│       ├── formats.js        file-paste formats, PNG size (unit tested)
│       ├── popup.js          the picker
│       ├── service.js        public D-Bus Toggle
│       ├── iface.js
│       ├── safe.js           error containment
│       ├── debug.js          test hooks (dev only, not packaged)
│       └── debugKeyboard.js  virtual keyboard (dev only, not packaged)
├── tests/
├── assets/                   logo and icon
└── Makefile
```

## Make targets

| Command | What it does |
| --- | --- |
| `make install` | Compile the schema and link the source into your extensions folder |
| `make uninstall` | Disable and unlink |
| `make test` | Run the unit tests (`gjs`, no GNOME Shell needed) |
| `make nested` | Start a nested GNOME Shell window with Stash, without logging out |
| `make pack` | Build `stash@dks75.shell-extension.zip` for release |
| `make logs` | Follow GNOME Shell's log |

## Trying changes without logging out

```bash
make nested
```

This opens GNOME Shell in a window. It is fully isolated in `.nested/` (its own settings, data, state and cache), so nothing you do there touches your real session, files or apps. Close the window to stop it.

Run `STASH_DEBUG=1 make nested` to load the dev-only test hooks. They add a debug D-Bus interface (`org.gnome.Shell.Extensions.Stash.Debug`) for scripted tests: list the history, read picker state, send keys, seed entries and take screenshots. These hooks are never shipped: `make pack` leaves `lib/debug*.js` out of the zip.

## Tests

```bash
make test
```

`tests/history.test.js` covers eviction order, the 25-entry rolling window, duplicates, removal and previews. `tests/formats.test.js` covers file-paste formats and PNG size parsing. `tests/clipclient.js` is a small GTK client that sets or reads the clipboard, for manual end-to-end checks in the nested shell.

## Releasing

1. Update `version-name` in `stash@dks75/metadata.json` (e.g. `1.1`).
2. Run `make test`, then try the change in `make nested`.
3. Build the zip:
   ```bash
   make pack
   ```
4. Commit, tag and push:
   ```bash
   git tag v1.1 && git push origin main --tags
   ```
5. Attach the zip to a [GitHub release](https://github.com/dhruvkshah75/stash/releases/new).
6. Upload the same zip at [extensions.gnome.org/upload](https://extensions.gnome.org/upload/). Each version is reviewed before it reaches users.

Keep the UUID `stash@dks75` unchanged. A different UUID becomes a separate extension.

## Rules the code follows

These match the [extensions.gnome.org review guidelines](https://gjs.guide/extensions/review-guidelines/review-guidelines.html):

- Nothing is created before `enable()`, and everything is destroyed or disconnected in `disable()`.
- No synchronous file or network I/O on the shell's main thread in normal use.
- No timers while idle.
- Errors are logged once with a `Stash:` prefix; nothing else is logged.

## Contributing

Issues and pull requests are welcome at [github.com/dhruvkshah75/stash](https://github.com/dhruvkshah75/stash). Please run `make test` and try your change in `make nested` before opening a pull request.
