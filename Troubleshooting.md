## The widget is running, but I do not see it

1. **Minimize your windows.** On GNOME, a widget on the desktop layer sits below all of them. To keep it visible, choose **Above windows** in the settings of the theme: clicks go through it.
2. **Check its place.** It may be on another screen, or too far from the edge. In the settings of the theme, use **Reset**, or run `conky-studio set <theme> --reset-placement`.
3. **Check the log**, as below.

## Read the log

Use the log button in the settings of the theme, or:

```bash
cat $XDG_RUNTIME_DIR/conky-studio/*.log
```

A Lua error there usually comes from the theme itself.

## Nothing shows after login

Try a longer [delay](Autostart#delay). With version 0.3.0 or older on GNOME, update: widgets could start too early and stay invisible.

## The settings of a theme do nothing

It is probably written for conky 1.9. [Convert it](Importing-themes#themes-for-conky-19).

## Squares or odd characters instead of icons

A font is missing. The settings of the theme offer **Install** if the theme ships it. Otherwise, look for its name on the page where you found the theme.

## Images or scripts of the theme are missing

Its paths were written for another computer. Use **Repair** in the settings of the theme. If the button is not there, the files are not in the theme: check that you imported the whole folder.

## The weather stays on "Waiting for the weather…"

- Check that `curl` is installed and that you are online.
- Check the spelling of the city, or type its coordinates, such as `48.85, 2.35`.

## The frosted glass is only transparent

It works on GNOME only for now, with a wallpaper. See [Frosted glass](Frosted-glass).

## The preview image cannot be generated

conky studio needs an X server, or XWayland, to capture a widget. Themes made with the layout editor do not need it: their image is drawn directly.

## Two widgets instead of one

Another program may start conky too, such as Conky Manager or your own autostart entry. `conky-studio status` lists every running conky, whoever started it.

## Report a bug

[Open an issue](https://github.com/ypothin/conky-studio/issues) with:

```bash
conky-studio --version
conky-studio detect
conky --version | head -1
```

Add the log if the widget does not start. **Read it before you post it**: it can contain paths, addresses or the name of your network.
