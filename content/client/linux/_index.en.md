---
title: Linux
description: "Install RustDesk on Linux distributions including Ubuntu, Fedora, CentOS, Arch, openSUSE, and NixOS. Review Wayland notes, AppImage and Flatpak options, and SELinux troubleshooting."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
weight: 4
---

Use this Linux guide to install RustDesk on major distributions, review Wayland and login-screen limitations, and troubleshoot common permission issues such as SELinux policy blocks.

{{% notice note %}}
See also the overview guide: [RustDesk for Linux](https://rustdesk.com/blog/rustdesk-for-linux).
{{% /notice %}}

## Which Linux package should you use?

| Situation | Best package |
| --- | --- |
| Ubuntu or Debian-based systems | `.deb` |
| Fedora or CentOS-based systems | `.rpm` |
| Arch Linux or Manjaro | `.pkg.tar.zst` |
| openSUSE | SUSE-specific `.rpm` |
| Portable single-file usage | `AppImage` |
| Sandboxed desktop install | `Flatpak` |

## Linux quick answers

- Use the native package for your distribution when possible.
- Wayland support is experimental since RustDesk `1.2.0`. KDE Plasma 6.8 and GNOME 50 and later no longer offer an X11 session, so Wayland is the only option there.
- For unattended access and the login screen on Wayland, RustDesk `1.5.4` or later, installed from the native package with its service running, can capture the screen through DRM (Settings → General → **Use DRM screen capture**); otherwise use X11 where your desktop still offers it.
- If SELinux is enforced and you see `avc: denied`, apply the RustDesk SELinux policy guidance.

## Installation

### Ubuntu (≥ 18)

```sh
# please ignore the wrong disk usage report
sudo apt install -fy ./rustdesk-<version>.deb
```

For Ubuntu 18.04, please do below first for [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883).
```sh
sudo apt install software-properties-common
sudo add-apt-repository ppa:pipewire-debian/pipewire-upstream
sudo apt update
```

### CentOS/Fedora (≥ 28)

```sh
sudo yum localinstall ./rustdesk-<version>.rpm
```

### Arch Linux/Manjaro

```sh
sudo pacman -U ./rustdesk-<version>.pkg.tar.zst
```

### openSUSE (≥ Leap 15.0)

```sh
sudo zypper install --allow-unsigned-rpm ./rustdesk-<version>-suse.rpm
```

### AppImage

```sh
# For Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# For Ubuntu
sudo yum install libfuse2
./rustdesk-<version>.AppImage
```

### Flatpak

```sh
flatpak --user remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak --user install ./rustdesk-<version>.flatpak
flatpak run com.rustdesk.RustDesk
```

<!-- The app links here as #x11-required (doc_fix_wayland). -->
<a id="x11-required"></a>

## Wayland

On Wayland, RustDesk captures the screen through the XDG Desktop Portal and PipeWire. Support is experimental since version 1.2.0.

- **The first connection** shows a dialog on the remote desktop to choose the screen to share, so someone has to be there to accept it. With the RustDesk service installed, the choice is remembered if the dialog is allowed to keep it (KDE checks this option by default; on other desktops, turn it on if the dialog offers it). The dialog appears again if the saved screen is no longer there or the permission was withdrawn. You can clear the choice under Settings → General → **Clear Wayland screen selection**.
- **Unattended access and the login screen:** from version 1.5.4, RustDesk installed from the native package, with its service running, can capture the screen directly from the graphics card under Settings → General → **Use DRM screen capture**, without the dialog, including at the login screen. Flatpak and AppImage do not ship this. It may not work on every device (for example some proprietary NVIDIA setups and virtual machines without kernel mode setting); if it does not, use X11 where your desktop still offers it (see below).
- **Desktops without X11:** KDE Plasma 6.8 and GNOME 50 and later have no X11 session any more (on Arch Linux the `plasma-x11-session` package is gone and `gnome-session` ships only a Wayland session). Switching to X11 is not an option there; use the points above.

### The screen sharing dialog does not appear

If the remote side reports "The screen sharing request timed out on the remote device" and no dialog shows up on the remote desktop, check these on the remote device:

- **The portal backend is stuck after an update.** A system update can replace the desktop's libraries (Qt for KDE, GTK for GNOME) while you stay logged in; the running portal backend still uses the old ones and may fail when it draws its dialog. Sign out and back in, or restart the backend:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **No portal backend for the desktop.** On window managers and minimal setups, install the portal backend for your compositor and make sure `WAYLAND_DISPLAY` and `XDG_CURRENT_DESKTOP` reach the user's systemd and D-Bus environment (for example with `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### Display Server

To switch the desktop session to X11, where your desktop still offers one (older releases; see above):
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Login Screen

Without DRM screen capture (see [Wayland](#x11-required)), the login screen is only reachable when it runs on X11. On releases whose GDM still supports Xorg (for example Ubuntu 24.04 LTS), uncomment this line in `/etc/gdm/custom.conf` or `/etc/gdm3/custom.conf` so that it reads:

```ini
WaylandEnable=false
```

Newer GDM releases run only on Wayland; there, use DRM screen capture.

{{% notice note %}}
Please **reboot** to make above changes taking effect.
{{% /notice %}}
