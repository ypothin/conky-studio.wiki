Variables show live values in a text. You can use them in the texts of the elements, mostly **Free text**, and in the **Code** tab.

## Insert one

Click the **{x}** button next to a text, or at the top of the Code tab. The variables are sorted by category, with a search, and already use the names of your own disks, battery and network.

The editor shows made-up values. The real ones appear in the widget.

## Common variables

### System

| Shows | Variable | Example |
|---|---|---|
| Computer name | `${nodename}` | fedora |
| Kernel | `${kernel}` | 6.12.0 |
| Uptime | `${uptime_short}` | 1d 2h |
| Load average | `${loadavg}` | 0.52 0.48 0.40 |
| Number of processes | `${processes}` | 321 |

### Date and time

| Shows | Variable | Example |
|---|---|---|
| Time | `${time %H:%M}` | 14:05 |
| Time, 12-hour | `${time %I:%M %p}` | 02:05 PM |
| Day | `${time %A}` | Thursday |
| Full date | `${time %A %d %B %Y}` | Thursday 10 December 2026 |
| Week number | `${time %V}` | 50 |

### Processor and memory

| Shows | Variable | Example |
|---|---|---|
| Processor usage | `${cpu cpu0}%` | 12% |
| Usage of the first core | `${cpu cpu1}%` | 8% |
| Frequency | `${freq_g} GHz` | 2.40 GHz |
| Busiest process | `${top name 1}` | firefox |
| Memory used | `${mem}` of `${memmax}` | 4.2GiB of 16.0GiB |
| Memory used, in % | `${memperc}%` | 26% |

### Disks and network

| Shows | Variable | Example |
|---|---|---|
| Space used | `${fs_used /}` | 120GiB |
| Space free | `${fs_free /}` | 380GiB |
| Space used, in % | `${fs_used_perc /}%` | 24% |
| Local address | `${addr ${iface}}` | 192.168.1.10 |
| Download speed | `${downspeed ${iface}}` | 2.9KiB |
| Upload speed | `${upspeed ${iface}}` | 1.1KiB |

`${iface}` is the network in use, cable or Wi-Fi. It is added by conky studio and only works in the elements of a layout. In the Code tab, write the name of the interface, such as `wlan0`.

### Battery

Replace `BAT0` with the name of yours.

| Shows | Variable | Example |
|---|---|---|
| Charge | `${battery_percent BAT0}%` | 79% |
| Time left | `${battery_time BAT0}` | 3h 12m |

### More in the menu

The **{x}** menu also offers:

| Category | What |
|---|---|
| World clock | `${tztime Asia/Tokyo %H:%M}` and 10 other cities: replace the zone with yours, from `timedatectl list-timezones` |
| Keyboard | Caps Lock and Num Lock |
| User and session | Workspace number and name (X11 only) |
| Sound | Volume, muted, microphone volume (with `pactl`) |
| Graphics card | Usage, temperature, memory… (NVIDIA with `nvidia-smi`, or AMD), only shown when the computer has one |

## The result of a command

`${execi SECONDS COMMAND}` runs a command every so many seconds and shows what it prints:

```
${execi 3600 nproc} cores
${execi 3600 id -un}@${nodename}
${execi 1800 uname -r}
```

Prefer a long interval: a command every second slows the computer down.

## Text that depends on something

```
${if_up wlan0}Wi-Fi: ${addr wlan0}${else}Offline${endif}
${if_running firefox}Firefox is running${endif}
```

## Examples to copy

```
${time %A %d %B}, week ${time %V}
CPU ${cpu cpu0}%   RAM ${memperc}%
${top name 1} ${top cpu 1}%
↓ ${downspeed ${iface}}   ↑ ${upspeed ${iface}}
```

## Every variable

The [conky documentation](https://conky.cc/variables) lists them all.
