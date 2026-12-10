---
layout: default
title: Hyprland Dynamic Theme
description: Dynamic Matugen-powered Hyprland dotfiles for Arch Linux
---

# Hyprland Dynamic Theme & Dotfiles

**A modular, Lua-based Hyprland desktop for Arch Linux.**  
The full system palette follows your active wallpaper or a preset theme automatically.

[![Open configuration](https://img.shields.io/badge/Download-config.zip-blue?style=for-the-badge)](https://github.com/Terra88/hyprland-setup/raw/main/config.zip)
[![Open wallpapers](https://img.shields.io/badge/Download-wallpaper.zip-purple?style=for-the-badge)](https://github.com/Terra88/hyprland-setup/raw/main/wallpaper.zip)
[![View on GitHub](https://img.shields.io/badge/View-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/Terra88/hyprland-setup)

---

## What is included

- **Dynamic Matugen palette** for Hyprland, Waybar, Rofi, Kitty, SwayNC, GTK and Qt6
- **Smooth animated wallpapers** with `awww`
- **Floating Waybar and calendar** with quick wallpaper and utility actions
- **Rofi utility menu** for themes, network, audio, display, battery and power controls
- **Lua modular configuration** with separate keybindings, monitors, options and rules
- **GTK and Qt6 integration** for Nautilus, Dolphin and Kate

## Screenshots

![Hyprland desktop](https://github.com/user-attachments/assets/056cf580-939d-492b-88aa-e6e68626d51a)

![Hyprland themed interface](https://github.com/user-attachments/assets/73a7cdba-b56a-4ea5-9a41-0c77ee971eff)

![Hyprland workspace](https://github.com/user-attachments/assets/820e8665-b608-4455-80c8-5e37b8d78321)

---

## Installation

### 1. Install the required packages

```bash
sudo pacman -S --needed \
  hyprland hyprlock hypridle hyprshot slurp uwsm xdg-desktop-portal-hyprland \
  waybar rofi awww matugen swaync libnotify \
  kitty dolphin kate nautilus breeze breeze-icons qt6ct qt5ct nwg-look nwg-displays \
  pipewire wireplumber pipewire-pulse pavucontrol brightnessctl \
  networkmanager network-manager-applet bluez bluez-utils blueman \
  polkit-kde-agent archlinux-xdg-menu ttf-jetbrains-mono-nerd otf-font-awesome fastfetch
```

### 2. Download and extract the dotfiles

Download [config.zip](https://github.com/Terra88/hyprland-setup/raw/main/config.zip) and [wallpaper.zip](https://github.com/Terra88/hyprland-setup/raw/main/wallpaper.zip), then run:

```bash
unzip config.zip -d ~/.config/
unzip wallpaper.zip -d ~/
chmod +x ~/.config/hypr/scripts/*.sh
```

Place the lockscreen image at `~/wallpaper/lock.jpg` and keep the wallpapers in `~/wallpaper/nature-culture/`.

### 3. Link the KDE and Kate themes

```bash
mkdir -p ~/.local/share/color-schemes ~/.local/share/org.kde.syntax-highlighting/themes
ln -sf ~/.config/kdeglobals ~/.local/share/color-schemes/Matugen.colors
```

### 4. Initialize the dynamic palette

```bash
matugen image ~/wallpaper/nature-culture/wp1.jpg --source-color-index 0
```

In Kate, open **Settings → Configure Kate… → Color Themes** and select **Matugen**. Then select **Settings → Window Color Scheme → Matugen**.

Finally, select **Hyprland (uwsm-managed)** in your display manager and log in.

---

## Keybindings

| Keys | Action |
|:--|:--|
| `SUPER + Return` | Open Kitty |
| `SUPER + R` | Open Rofi |
| `SUPER + U` | Open utility, theme and power menu |
| `SUPER + Shift + W` | Switch to a random wallpaper and regenerate colors |
| `SUPER + E` | Open Dolphin |
| `SUPER + B` | Open Firefox |
| `SUPER + Q` | Close active window |
| `SUPER + V` | Toggle floating / tiled state |
| `SUPER + P` | Toggle Dwindle pseudo-tiling |
| `SUPER + 1–0` | Switch workspace |
| `SUPER + Shift + 1–0` | Move window to workspace |
| `SUPER + Arrow Keys` | Move window focus |
| `SUPER + M` | Exit Hyprland |

---

## Configuration structure

```text
~/.config/
├── hypr/
│   ├── hyprland.lua
│   ├── hyprlock.conf
│   ├── lua/
│   │   ├── colors.lua
│   │   ├── keybinds.lua
│   │   ├── monitors.lua
│   │   ├── options.lua
│   │   └── rules.lua
│   └── scripts/
├── matugen/
│   ├── config.toml
│   └── templates/
├── waybar/
├── rofi/
├── kitty/
├── gtk-3.0/
├── gtk-4.0/
├── qt6ct/
└── qt5ct/
```

---

**Project:** [Terra88/hyprland-setup](https://github.com/Terra88/hyprland-setup)  
**License:** [See LICENSE](https://github.com/Terra88/hyprland-setup/blob/main/LICENSE)
