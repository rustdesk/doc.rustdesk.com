---
title: Linux
weight: 4
description: "RustDesk 的Linux文档，提供安装、配置、部署和故障排查指南。"
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## 应该使用哪个 Linux 包？

| 场景 | 最佳包格式 |
| --- | --- |
| Ubuntu 或 Debian 系发行版 | `.deb` |
| Fedora 或 CentOS 系发行版 | `.rpm` |
| Arch Linux 或 Manjaro | `.pkg.tar.zst` |
| openSUSE | SUSE 专用 `.rpm` |
| 便携单文件使用 | `AppImage` |
| 沙箱化桌面安装 | `Flatpak` |

## Linux 快速答案

- 优先使用与你的发行版匹配的原生软件包。
- 自 RustDesk `1.2.0` 起，Wayland 支持为实验性。KDE Plasma 6.8 和 GNOME 50 及更高版本已不再提供 X11 会话，因此在这些桌面上 Wayland 是唯一的选择。
- 在 Wayland 上进行无人值守访问和访问登录屏幕时，通过原生软件包安装且服务正在运行的 RustDesk `1.5.4` 或更高版本可以通过 DRM 捕获屏幕（设置 → 常规 → **使用 DRM 捕获屏幕**）；否则，请在桌面仍提供 X11 的情况下使用 X11。
- 如果 SELinux 为 enforcing 且出现 `avc: denied`，请按 RustDesk 的 SELinux 指南处理。

## 安装

### Ubuntu (≥ 18)

```sh
# 请忽略错误的磁盘使用报告
sudo apt install -fy ./rustdesk-<version>.deb
```

对于Ubuntu 18.04，请首先为[pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883)执行以下操作。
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
# 对于Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# 对于Ubuntu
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

在 Wayland 上，RustDesk 通过 XDG Desktop Portal 和 PipeWire 捕获屏幕。自 1.2.0 版本起为实验性支持。

- **首次连接**时，远程桌面上会显示一个选择共享屏幕的对话框，因此需要有人在那里确认。安装了 RustDesk 服务时，如果对话框允许保留该选择，选择就会被记住（KDE 默认勾选此选项；在其他桌面上，如果对话框提供该选项，请将其打开）。如果保存的屏幕已不存在或权限被撤销，对话框会再次出现。可以在 设置 → 常规 → **清除 Wayland 的屏幕选择** 中清除该选择。
- **无人值守访问和登录屏幕：**从 1.5.4 版本起，通过原生软件包安装且服务正在运行的 RustDesk 可以在 设置 → 常规 → **使用 DRM 捕获屏幕** 中直接从显卡捕获屏幕，无需对话框，登录屏幕也可使用。Flatpak 和 AppImage 不包含此功能。它可能并非在所有设备上都可用（例如某些专有 NVIDIA 配置以及没有内核模式设置的虚拟机）；如果不可用，请在桌面仍提供 X11 的情况下使用 X11（见下文）。
- **没有 X11 的桌面：**KDE Plasma 6.8 和 GNOME 50 及更高版本已不再有 X11 会话（在 Arch Linux 上，`plasma-x11-session` 软件包已被移除，`gnome-session` 只提供 Wayland 会话）。在这些桌面上无法切换到 X11，请使用上述方法。

### 屏幕共享对话框没有出现

如果远程端提示“远程设备上的屏幕共享请求超时了”，且远程桌面上没有出现对话框，请在远程设备上检查以下几点：

- **更新后门户后端卡住。**在保持登录的情况下进行系统更新，可能会替换桌面的库（KDE 为 Qt，GNOME 为 GTK）；正在运行的门户后端仍使用旧库，在显示对话框时可能失败。请注销后重新登录，或重启后端：

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **桌面没有门户后端。**在窗口管理器和精简安装中，请为您的合成器安装门户后端，并确保 `WAYLAND_DISPLAY` 和 `XDG_CURRENT_DESKTOP` 传递到用户的 systemd 和 D-Bus 环境中（例如使用 `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`）。

## X11

### 显示服务器

如需将桌面会话切换到 X11（仅限仍提供 X11 的桌面，即较旧的版本；见上文）：
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### 登录屏幕

不使用 DRM 屏幕捕获时（见 [Wayland](#x11-required)），只有登录屏幕运行在 X11 上才能访问。在 GDM 仍支持 Xorg 的版本上（例如 Ubuntu 24.04 LTS），请在 `/etc/gdm/custom.conf` 或 `/etc/gdm3/custom.conf` 中取消注释以下这一行，使其变为：

```ini
WaylandEnable=false
```

较新的 GDM 版本只运行在 Wayland 上；在这些版本上请使用 DRM 屏幕捕获。

{{% notice note %}}
请**重启**以使上述更改生效。
{{% /notice %}}

