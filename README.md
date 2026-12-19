<div align="center">

# 🍎 Mac Topbar

**A macOS-style top bar for GNOME Shell: Fedora logo menu and active app name.**

![GNOME Shell](https://img.shields.io/badge/GNOME_Shell-51-4A86CF?logo=gnome&logoColor=white)
![Fedora](https://img.shields.io/badge/Fedora-45-51A2DA?logo=fedora&logoColor=white)
![Wayland](https://img.shields.io/badge/Wayland-ready-FFBC00?logo=wayland&logoColor=black)

```
[ Fedora logo ▾ ]  [ Active App ]                Nov 12 11:05      [ Activities ]  (status)
```

<img src="screenshots/topbar.png" alt="Mac Topbar">

</div>

---

## ✨ Features

- **Fedora logo menu**: the official Fedora mark in monochrome, styled like the Apple menu:
  About This Computer, System Settings, Software, Force Quit, Sleep, Restart, Shut Down,
  Lock Screen, and Log Out.
  - Restart, Shut Down, and Log Out show GNOME's normal confirmation dialog first.
  - Force Quit opens a dialog that lists the running apps and kills the selected one.
- **Active app name** in bold, with Hide and Quit options. Works with every app.
- **Frosted glass menus**: every top bar menu (calendar and notifications, Quick Settings, the
  and the logo menu) gets a live blurred background with a translucent dark tint, the same
  look as [Glass Dock](https://github.com/santidev21/glass-dock). In the Overview they stay opaque.
- **Activities button** moves to the right side of the panel, before the status icons.
- Spanish and English labels, following the system language.

## 🛠️ How it works

| File | What it does |
|---|---|
| `extension.js` | Builds the bar and moves the Activities button |
| `logoMenu.js` | The Fedora logo menu |
| `forceQuit.js` | The Force Quit dialog |
| `appTitle.js` | Name of the focused app, with Hide and Quit |
| `menuGlass.js` | Frosted glass behind top bar menus: a blurred clone of the windows, masked to the menu's rounded corners. It only exists while a menu is open |
| `icons/fedora-symbolic.svg` | Monochrome Fedora logo, taken from the `fedora-logos` package |

## 📦 Install

```sh
git clone https://github.com/santidev21/mac-topbar.git ~/Dev/mac-topbar
ln -s ~/Dev/mac-topbar ~/.local/share/gnome-shell/extensions/mac-topbar@santidev21
# On Wayland, log out and back in, then:
gnome-extensions enable mac-topbar@santidev21
```

On Wayland, code changes also need a log out and back in to take effect.

To see errors: `journalctl -f -o cat /usr/bin/gnome-shell | grep -i mac-topbar`

## 🤝 Pairs well with

[**Glass Dock**](https://github.com/santidev21/glass-dock), a macOS-style frosted glass dock with
magnification, intellihide and notification badges.
