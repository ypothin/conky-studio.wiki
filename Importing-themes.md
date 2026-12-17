conky studio imports themes found on the Internet, and repairs what usually breaks in them.

## Import

Any of these works:

- drop the file or the folder onto the main window;
- use the menu next to **New theme**;
- run `conky-studio import ~/Downloads/Theme.zip`.

Accepted: `.zip`, `.tar`, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.7z`, a folder, or a single config.

Themes already in `~/.config/conky`, `~/.conky`, `~/.conkyrc` or `/etc/conky` are listed without importing them.

## Before you start an imported theme

**Importing runs nothing. Starting a theme runs its commands**, with your own rights, as conky always does.

After the import, conky studio lists the commands the theme will run. Read that list, and only start a theme whose commands you understand or whose author you trust.

The archive itself is treated with care: files that try to escape the folder are refused, links are skipped, and sizes are limited.

## Repairs

They are offered in the settings of the theme when needed:

| Problem | Button |
|---|---|
| Fonts shipped with the theme but not installed | **Install** |
| Paths written for the author's computer | **Repair** (the original is kept as `.bak`) |
| Syntax of conky 1.9 | **Convert** |

## Themes for conky 1.9

Old themes start, but ignore your settings (position, opacity…) until they are converted. Use **Convert** in the interface, or:

```bash
conky-studio convert Gotham                 # in place, the original is kept as .conky19.bak
conky-studio convert Gotham -o gotham.conf  # or into another file
```

The result is checked before it is written.

## Where the files go

| What | Where |
|---|---|
| Imported themes | `~/.local/share/conky-studio/themes/` |
| Their fonts | `~/.local/share/fonts/conky-studio/` |
| Saved versions | `~/.local/share/conky-studio/history/` |
| Your settings | `~/.config/conky-studio/settings.toml` |

## Remove a theme

Use the bin in the settings of the theme, or `conky-studio remove Gotham`. Only imported themes and those created with conky studio can be removed this way.
