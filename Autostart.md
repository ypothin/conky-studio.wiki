Turn on **Start the widgets at login** in the main window, or run:

```bash
conky-studio autostart enable
```

At login, every widget whose switch was on starts again, with its settings.

## Delay

Widgets start 5 seconds after login, to leave the desktop time to get ready. If one is missing or misplaced at login, try a longer delay, up to 120 seconds, in the main window or with:

```bash
conky-studio autostart delay 10
```

## Which widgets start?

Those marked ↻ in `conky-studio list`. Starting a widget adds it, stopping it removes it.

## Methods

The method is chosen for your desktop. `--method systemd` or `--method xdg` forces one.

| Method | Desktops | File |
|---|---|---|
| `systemd` | GNOME, KDE, and others with a systemd session | `~/.config/systemd/user/conky-studio.service` |
| `xdg` | Xfce, MATE, Cinnamon, LXQt, i3 or Openbox with `dex`… | `~/.config/autostart/conky-studio.desktop` |

## It does not start

```bash
conky-studio autostart status                # enabled?
conky-studio list                            # is the theme marked ↻?
conky-studio restore                         # does it start by hand?
journalctl --user -u conky-studio -b         # messages, with the systemd method
```

If `restore` works by hand but not at login, use a longer delay. See also [Troubleshooting](Troubleshooting).
