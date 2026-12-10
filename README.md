# BGN Theme for Ubuntu

Badan Gizi Nasional desktop theme, packaged as a single `.deb`. Works on Ubuntu GNOME (default desktop) and XFCE (Xubuntu).

## What it includes

| Part | GNOME | XFCE |
|---|---|---|
| Wallpaper | BGN background (desktop and lock screen) | BGN background on every monitor and workspace |
| Colors | Blue accent (Yaru-blue) and a navy Ubuntu Dock | GTK theme `BGN`: Greybird with a blue accent and a navy panel |
| Login screen | BGN background on GDM (rebuilt automatically after Yaru updates) | BGN background on LightDM (unity-greeter) |
| Boot splash | Plymouth theme `bgn`: BGN logo on navy, with a disk-encryption password prompt | Same |

## Install

```sh
sudo apt install ./bgn-theme_1.2_all.deb
sudo reboot
```

On install, the package sets `bgn` as the default Plymouth theme and rebuilds the initramfs.

The wallpaper and colors are applied once per user, at their next login. This replaces any wallpaper the user had chosen. To apply them again for a user, delete `~/.config/bgn-theme-1.2.done` and log in again.

## Preview the boot splash without rebooting

Run these from a text console (Ctrl+Alt+F3):

```sh
sudo plymouthd
sudo plymouth --show-splash
sleep 5
sudo plymouth quit
```

## Uninstall

```sh
sudo apt remove bgn-theme
```

Removing the package restores the previous Plymouth theme. Per-user settings are not reverted, so users should choose a new wallpaper and colors in Settings.
