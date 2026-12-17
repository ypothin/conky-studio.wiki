**Frosted glass** shows your wallpaper, blurred, behind a block.

> Available since version 0.5.0, on GNOME only for now. On other desktops, the block is simply transparent.

## Use it

Select a block in the [editor](Theme-editor), then choose **Effect → Frosted glass**. Or apply the look **Frosted glass, dark** or **Frosted glass, light**.

| Setting | Effect |
|---|---|
| Blur | How much the wallpaper is softened |
| Saturation | How vivid its colors are |
| Tint and tint opacity | A color over the glass, to keep the text readable |
| Light on the edge | The bright line around the block |

If the text is hard to read, raise the tint opacity first.

## What to expect

- The glass follows your wallpaper, the light and dark modes, the screens and the place of the widget.
- It shows **the wallpaper, not the windows**. For a widget above the windows, you will not see them through it.
- It costs almost nothing while the widget runs: the image is blurred once, then reused.

## How it works

conky cannot see the desktop. conky studio reads the GNOME wallpaper, blurs it once for each screen, and keeps the images in `~/.cache/conky-studio/glass`. conky only draws the part under the block.

A small process, `conky-studio glass-watch`, follows the changes. It starts by itself, sleeps between two changes, and ends with the last widget that needs it.

## Sharing a theme

Your wallpaper is never part of the theme, and neither is its path. You can export a theme with frosted glass safely.
