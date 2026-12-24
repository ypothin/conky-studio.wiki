Click the image of a theme to edit it. The editor has three tabs:

| Tab | What it is for |
|---|---|
| **Layout** | Design with the mouse |
| **Settings** | The usual conky settings, as a form |
| **Code** | The text of the config |

Nothing is written to the theme until you save (Ctrl+S). Each save keeps the [previous version](#versions).

A theme in the old syntax is [converted](Importing-themes#themes-for-conky-19) first. A read-only theme, such as one in `/etc/conky`, can be copied to edit it.

The editor opens in the same window, above the gallery or the settings of the theme; its arrow goes back there. In the Layout tab, the buttons at both ends of the bar fold the left panel (elements and layers, F9) and the right panel (properties, Shift+F9), to give the frame the whole width.

## Frame, blocks and elements

- The **frame** is the widget itself.
- **Blocks** are the panels inside it, with a background, a border and rounded corners.
- **Elements** go in the blocks: a clock, a gauge, a text…

### Elements

| Element | Shows |
|---|---|
| Clock | The time in a large font, with the date |
| Analog clock | A watch face: classic, Roman, modern, minimal or rings |
| Calendar dial | Months and weekdays around the time, with small gauges |
| Weather | Current weather and up to 7 days of forecast |
| System | Computer name, kernel, uptime |
| Processor | Usage, frequency, temperature |
| Processor cores | Usage of each core |
| Memory | RAM and swap |
| Disk | Space used, and activity |
| Disks and drives | Every disk, with the external drives as soon as they are plugged in; or the external drives only |
| Network | Download and upload speeds |
| Battery | Charge and state |
| Processes | The busiest processes |
| Ring gauge | One value as a ring, with an optional inner ring |
| Section title, Separator | To organize the rest |
| Free text | Any text, with [variables](Variables) |
| Custom bar or graph | Any conky variable, as a bar or a graph |
| Image | A PNG picture |

The weather comes from [Open-Meteo](https://open-meteo.com), without an account. It needs `curl` and an Internet connection, and is updated every 30 minutes. The name of the city is sent to their service to find its position, unless you type coordinates.

## Layers

The **Layers** tab on the left shows the blocks and their elements as a tree, the top one first.

- **Click** a row to select it, even if it is hidden under another.
- The **eye** hides it. The **padlock** makes the mouse ignore it.
- **Double-click** (or F2) to rename.
- **Drag** a row to change the order, or to move an element to another block.

## Place and resize

- Drag to move. Arrow keys move by one pixel.
- **Zoom** to place to the pixel: Ctrl + wheel or a pinch zooms around the pointer, up to 3200 %. From 800 %, each pixel of the widget is outlined. **Ctrl + drag**, the wheel or the middle button moves the view, to reach every part of the frame. The buttons at the bottom right, which you can move by their handle, zoom, show the actual size, or fit the frame back to the window, and show the position of the pointer in widget pixels.
- The **corner handle** resizes an element with its text, bars and gauges. Its block grows if needed.
- The handle on the **right edge** changes only its width.
- **Center** buttons place the selection in the middle of its block or of the frame.
- The **center guides** (G) show these middle lines, and what you drag sticks to them.
- Sizes can also be a fraction: a quarter of the screen, half of the frame…

## Colors and styles

- **Bars:** flat, rounded, gradient or LED segments.
- **Graphs:** filled area, smooth curve, line or columns.
- **Gauges:** solid, gradient or segments.
- **Glow**, **glossy highlight**, and **color by level**: the color changes above two thresholds that you choose.
- **Blocks:** gradient background, shadow, and an effect: glossy, glass, neon edge or [frosted glass](Frosted-glass).

**Looks** set all of this in one click, on an element, a block or the whole layout: GNOME blue, Ocean, Sunset, Mint, Neon, Monochrome, Dark glass, Light glass, Aqua, Arctic, Midnight purple, Mocha, Cyber, Paper, and two with frosted glass.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+S | Save |
| Ctrl+P | Preview on the desktop, on or off |
| Ctrl+Z | Undo |
| Ctrl+Shift+Z or Ctrl+Y | Redo |
| Ctrl+C, Ctrl+X, Ctrl+V | Copy, cut, paste (also from one theme to another) |
| Ctrl+D | Duplicate |
| Delete | Remove |
| Arrows | Move by one pixel |
| + and − | Larger, smaller, keeping proportions |
| G | Center guides |
| Ctrl++ and Ctrl+− | Zoom in, zoom out |
| Ctrl+0 | Fit the frame to the window |
| Ctrl+1 | Actual size |
| Ctrl + drag, wheel, middle button | Move the view |
| F9, Shift+F9 | Show or fold the left panel (elements, layers), the right panel (properties) |
| Ctrl+? | All the shortcuts, in a window |
| F2 | Rename, in the Layers tab |

A pasted element goes right below the selected one. Press Ctrl+V five times and you get five, one under the other.

## Preview on the desktop

The **Preview** switch runs the theme with conky, at its real place. It follows each change, saved or not. If conky or the code has an error, a banner shows it. If the theme was already running, its own widget is paused meanwhile. The button next to the switch minimizes the window, to see the widget on the desktop; click conky studio in the dock to come back.

## Turn an existing theme into elements

For a theme written as conky text, the Layout tab offers **Convert into elements**. Texts, bars, graphs and PNG images become elements placed where conky drew them, and variables and scripts keep working.

Positions are estimated, so check them before you save. The original config is kept as a `.text.bak` file. Drawings made by the theme's own Lua scripts stay as they are.

## Versions

Each save keeps the previous version, up to 30. Open **Versions** in the settings of the theme to go back to one. The current state is kept first, so you can change your mind.

To share a theme, use the export button there: it makes a zip archive.

## Files written by the editor

| File | Content |
|---|---|
| `<config>.layout.toml` | The layout: blocks, elements, styles |
| `<config>.layout.lua` | The script that draws it in conky, generated on each save |

Do not edit the `.lua` file: the next save replaces it.
