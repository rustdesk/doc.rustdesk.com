---
title: Linux
weight: 4
description: "RustDesk 的Linux文檔，提供安裝、設定、部署與疑難排解指南。"
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## 應該使用哪個 Linux 套件？

| 情境 | 最佳套件格式 |
| --- | --- |
| Ubuntu 或 Debian 系發行版 | `.deb` |
| Fedora 或 CentOS 系發行版 | `.rpm` |
| Arch Linux 或 Manjaro | `.pkg.tar.zst` |
| openSUSE | SUSE 專用 `.rpm` |
| 單檔可攜使用 | `AppImage` |
| 沙箱化桌面安裝 | `Flatpak` |

## Linux 快速答案

- 盡量優先使用與發行版相符的原生套件。
- 自 RustDesk `1.2.0` 起，Wayland 支援為實驗性。KDE Plasma 6.8 與 GNOME 50 及更新版本已不再提供 X11 工作階段，因此在這些桌面上 Wayland 是唯一的選擇。
- 在 Wayland 上進行無人值守存取及存取登入畫面時，透過原生套件安裝且服務正在執行的 RustDesk `1.5.4` 或更新版本可以透過 DRM 擷取螢幕（設定 → 一般 → **使用 DRM 擷取螢幕**）；否則，請在桌面仍提供 X11 的情況下使用 X11。
- 如果 SELinux 為 enforcing 且出現 `avc: denied`，請依 RustDesk 的 SELinux 指南處理。

## 安裝

### Ubuntu (≥ 18)

```sh
# 請忽略錯誤的磁碟使用報告
sudo apt install -fy ./rustdesk-<version>.deb
```

對於Ubuntu 18.04，請首先為[pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883)執行以下操作。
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
# 對於Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# 對於Ubuntu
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

在 Wayland 上，RustDesk 透過 XDG Desktop Portal 與 PipeWire 擷取螢幕。自 1.2.0 版起為實驗性支援。

- **第一次連線**時，遠端桌面上會顯示選擇分享螢幕的對話框，因此需要有人在現場確認。安裝了 RustDesk 服務時，如果對話框允許保留該選擇，選擇就會被記住（KDE 預設勾選此選項；在其他桌面上，如果對話框提供該選項，請將其開啟）。如果儲存的螢幕已不存在或權限被撤銷，對話框會再次出現。可以在 設定 → 一般 → **清除 Wayland 的螢幕選擇** 中清除該選擇。
- **無人值守存取與登入畫面：**自 1.5.4 版起，透過原生套件安裝且服務正在執行的 RustDesk 可以在 設定 → 一般 → **使用 DRM 擷取螢幕** 中直接從顯示卡擷取螢幕，不需要對話框，登入畫面也可使用。Flatpak 與 AppImage 不包含此功能。它可能無法在所有裝置上運作（例如某些專有 NVIDIA 設定以及沒有核心模式設定的虛擬機器）；如果無法運作，請在桌面仍提供 X11 的情況下使用 X11（見下文）。
- **沒有 X11 的桌面：**KDE Plasma 6.8 與 GNOME 50 及更新版本已不再有 X11 工作階段（在 Arch Linux 上，`plasma-x11-session` 套件已被移除，`gnome-session` 只提供 Wayland 工作階段）。在這些桌面上無法切換到 X11，請使用上述方法。

### 螢幕分享對話框沒有出現

如果遠端提示「遠端裝置上的螢幕分享要求逾時了」，且遠端桌面上沒有出現對話框，請在遠端裝置上檢查以下幾點：

- **更新後入口網站後端卡住。**在保持登入的情況下進行系統更新，可能會替換桌面的程式庫（KDE 為 Qt，GNOME 為 GTK）；正在執行的入口網站後端仍使用舊程式庫，在顯示對話框時可能失敗。請登出後重新登入，或重新啟動後端：

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **桌面沒有入口網站後端。**在視窗管理員與精簡安裝中，請為您的合成器安裝入口網站後端，並確保 `WAYLAND_DISPLAY` 與 `XDG_CURRENT_DESKTOP` 傳遞到使用者的 systemd 與 D-Bus 環境中（例如使用 `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`）。

## X11

### 顯示伺服器

如需將桌面工作階段切換到 X11（僅限仍提供 X11 的桌面，即較舊的版本；見上文）：
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### 登入畫面

不使用 DRM 螢幕擷取時（見 [Wayland](#x11-required)），只有登入畫面執行在 X11 上才能存取。在 GDM 仍支援 Xorg 的版本上（例如 Ubuntu 24.04 LTS），請在 `/etc/gdm/custom.conf` 或 `/etc/gdm3/custom.conf` 中取消註解以下這一行，使其變為：

```ini
WaylandEnable=false
```

較新的 GDM 版本只執行在 Wayland 上；在這些版本上請使用 DRM 螢幕擷取。

{{% notice note %}}
請**重啟**以使上述更改生效。
{{% /notice %}}

