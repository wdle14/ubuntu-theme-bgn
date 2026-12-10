# BGN Theme for Ubuntu (XFCE)

Badan Gizi Nasional desktop theme, packaged as a single `.deb`.

## What it includes

| Part | Details |
|---|---|
| GTK theme `BGN` | Greybird recolored to the BGN palette: blue accent `#3a8fcb` and a navy panel |
| Wallpaper | BGN background, applied to every monitor and workspace |
| Login screen | BGN background and theme on LightDM (unity-greeter) |
| Boot splash | Plymouth theme `bgn`: BGN logo on navy, with a disk-encryption password prompt |

## Requirements

- Ubuntu 22.04 with XFCE (Xubuntu)
- LightDM with unity-greeter, for the login screen part

`apt` pulls in the remaining dependencies: `plymouth`, `plymouth-label`, `xfconf`, `x11-xserver-utils` and `gtk2-engines-murrine`.

## Install

```sh
sudo apt install ./bgn-theme_1.0_all.deb
sudo reboot
```

On install, the package sets `bgn` as the default Plymouth theme and rebuilds the initramfs.

The theme and wallpaper are applied once per user, at their next XFCE login. This replaces any wallpaper the user had chosen. To apply them again for a user, delete `~/.config/bgn-theme-1.0.done` and log in again.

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

Removing the package restores the previous Plymouth theme. Per-user settings are not reverted, so users should choose a new theme and wallpaper in XFCE Settings.
