# Dotfiles

My dotfiles and other configurations on Arch Linux.

![](./rice.png)

The files contained here configure the following software:
- [Alacritty](https://alacritty.org/)
- [Awesome window manager](https://awesomewm.org/)
- Bash
- Git
- [Ly](https://github.com/fairyglade/ly)
- [Neovim](https://neovim.io/)
- [Qutebrowser](https://qutebrowser.org/)
- SSH
- [Taskwarrior](https://taskwarrior.org/)
- XDG user dirs

## Dependencies

The following packages _must be installed_ (awesomewm's `rc.lua` will not load without them):
- `vicious` for the battery widget

The following packages are _recommended_:
- `picom` for rounded corners on windows
- `xorg-setxkbmap` for loading languages and switching them with a keybind
- `alsa-utils` for volume keybinds
- `brightnessctl` for screen brightness keybinds

## Setup

Some _root_ files were intentionally moved under the home directory,
to be tracked here as dotfiles.
Create symbolic links at their original paths so the system can find them:

```bash
sudo ln -s /home/$USER/.config/ly/config.ini /etc/ly/
```

## Cron jobs

Add the following to root's crontab:

```bash
* 22-23 * * * /usr/bin/shutdown now
```

And to user's crontab:

```bash
0 21 * * * /usr/bin/env DISPLAY=:0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus /usr/bin/notify-send --urgency=critical "Shutting down in 60m" "Embrace it, finish up."
30 21 * * * /usr/bin/env DISPLAY=:0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus /usr/bin/notify-send --urgency=critical "Shutting down in 30m" "Embrace it, offload remaining tasks."
55 21 * * * /usr/bin/env DISPLAY=:0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus /usr/bin/notify-send --urgency=critical "Shutting down in 5m" "You should not be here."
```
