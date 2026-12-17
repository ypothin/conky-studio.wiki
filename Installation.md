Ready-made packages are on the [latest release](https://github.com/ypothin/conky-studio/releases/latest) page. They install conky too.

## Fedora

Download the `.x86_64.rpm` file, then:

```bash
sudo dnf install ./conky-studio-*.x86_64.rpm
```

The package is built on the current Fedora. On an older one, [build it yourself](#from-the-sources).

## Debian, Ubuntu, Linux Mint

Download the `.deb` file, then:

```bash
sudo apt install ./conky-studio_*_amd64.deb
```

It is built on Ubuntu 24.04, so you need at least Ubuntu 24.04, Linux Mint 22 or Debian 13.

## Arch Linux

Download the `.pkg.tar.zst` file, then:

```bash
sudo pacman -U conky-studio-*-x86_64.pkg.tar.zst
```

## From the sources

You need Rust 1.93 or later. If your distribution has an older one, use [rustup](https://rustup.rs).

```bash
# Fedora
sudo dnf install conky rust cargo gettext gtk4-devel libadwaita-devel gtksourceview5-devel wayland-devel

# Debian, Ubuntu
sudo apt install conky-all build-essential pkg-config gettext libgtk-4-dev libadwaita-1-dev \
     libgtksourceview-5-dev libwayland-dev

# Arch Linux
sudo pacman -S --needed conky base-devel cargo gettext gtk4 libadwaita gtksourceview5
```

Then:

```bash
git clone https://github.com/ypothin/conky-studio.git
cd conky-studio
./install.sh
```

This installs for your user only, in `~/.local`. `PREFIX=/other/path ./install.sh` chooses another folder.

## Optional tools

| Tool | Used for |
|---|---|
| `curl` | The weather element |
| `iw` | The name of the Wi-Fi network in the network element |

## Update and uninstall

To update, install the newer package the same way, or run `git pull` and `./install.sh` again.

To uninstall, remove the `conky-studio` package, or run `./install.sh --uninstall`. Your themes and settings are kept.

**Next:** [Getting started](Getting-started)
