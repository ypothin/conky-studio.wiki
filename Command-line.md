`conky-studio` does from a terminal what the interface does. Both share the same settings.

`<theme>` can be a name, part of a name, or the path of a config. If several themes match, conky studio lists them and does nothing. Add `--help` to any command for its options.

## Run widgets

```bash
conky-studio list             # installed themes, ● running, ↻ started by restore
conky-studio start gotham     # start, with its saved settings
conky-studio stop gotham      # stop
conky-studio restore          # start every enabled widget
conky-studio status           # running conky instances
conky-studio detect           # your desktop, and the method used for it
```

`conky-studio stop --all` stops **every** conky, including those started without conky studio.

## Place a widget

```bash
conky-studio set gotham                                  # show its settings
conky-studio set gotham --align top-right --gap-x 40     # position
conky-studio set gotham --opacity 60                     # background, from 0 to 100
conky-studio set gotham --screen 1                       # second screen
conky-studio set gotham --layer above                    # above the windows
conky-studio set gotham --save-in-theme                  # write position and opacity in the theme
conky-studio set gotham --reset-placement                # back to the theme's own position
```

| Option | Values |
|---|---|
| `--align` | `top-left`, `top-middle`, `top-right`, `middle-left`, `center`, `middle-right`, `bottom-left`, `bottom-middle`, `bottom-right` |
| `--gap-x`, `--gap-y` | Distance from the edge, in pixels |
| `--opacity` | 0 (transparent) to 100 (opaque); the text stays opaque |
| `--layer` | `desktop` (below the windows) or `above` (always visible, clicks go through) |
| `--screen` | From 0, in the order of `xrandr --listmonitors`; `--any-screen` forgets it |
| `--raw` | Start the config as it is, without layer or screen; `--no-raw` cancels it |

The same options work with `start`. Settings are saved, and changes apply to a running widget.

## Manage themes

```bash
conky-studio new "My theme" --template cards       # empty, sidebar, cards or gauges
conky-studio import ~/Downloads/Gotham.zip --fonts # import, with its fonts
conky-studio convert gotham                        # from the 1.9 syntax
conky-studio history gotham                        # saved versions
conky-studio history gotham --restore <version>    # go back to one
conky-studio export gotham ~/gotham.zip            # archive to share
conky-studio preview gotham --regenerate           # new image for the gallery
conky-studio remove gotham                         # delete an imported theme
```

If the config is in a folder shared with other files, such as `~/.config/conky`, `export` only includes the config and its layout. Give the theme its own folder to export its scripts and images too.

## Start at login

```bash
conky-studio autostart enable
conky-studio autostart status
conky-studio autostart delay 10
conky-studio autostart disable
```

See [Autostart](Autostart).
