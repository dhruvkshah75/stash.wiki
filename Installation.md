# Installation

Stash needs **GNOME Shell 46** (the version in Ubuntu 24.04 LTS). Check yours with:

```bash
gnome-shell --version
```

> [!NOTE]
> Stash is being reviewed for [extensions.gnome.org](https://extensions.gnome.org/). Until it is approved, options 1 and 2 won't find it; use option 3 or 4.

## Option 1: Extension Manager (recommended)

1. Install Extension Manager if you don't have it:
   ```bash
   sudo apt install gnome-shell-extension-manager
   ```
2. Open **Extension Manager**, go to **Browse**, and search for **Stash**.
3. Click **Install**.

Stash starts right away. Press <kbd>Super</kbd> <kbd>C</kbd> to try it.

## Option 2: extensions.gnome.org

Open [extensions.gnome.org](https://extensions.gnome.org/), search for **Stash** (by *dks75*) and switch it **ON**. This needs the browser connector:

```bash
sudo apt install gnome-browser-connector
```

plus the GNOME Shell integration add-on for your browser.

## Option 3: from a zip

Get `stash@dks75.shell-extension.zip` from the [Releases](https://github.com/dhruvkshah75/stash/releases) page, or build it from source with `make pack`. Then:

```bash
gnome-extensions install --force stash@dks75.shell-extension.zip
```

Log out and back in, then enable it:

```bash
gnome-extensions enable stash@dks75
```

## Option 4: from source

```bash
git clone https://github.com/dhruvkshah75/stash.git
cd stash
make install
```

`make install` links the source folder into `~/.local/share/gnome-shell/extensions/`, so a later `git pull` takes effect at your next login. Log out and back in, then:

```bash
gnome-extensions enable stash@dks75
```

> [!NOTE]
> On Wayland, GNOME Shell can only load a newly installed extension at login. This is a GNOME limitation; options 1 and 2 avoid it.

## Updating

- **Extension Manager / extensions.gnome.org:** updates arrive automatically. Extension Manager shows an **Update** button when one is ready.
- **From source:** `git pull`, then log out and back in.

## Uninstalling

From Extension Manager, click the trash icon next to Stash. Or:

```bash
gnome-extensions uninstall stash@dks75
```

From a source checkout:

```bash
make uninstall
```

Uninstalling removes nothing else from your system: Stash keeps no files on disk, and its history disappears with it.
