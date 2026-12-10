---
title: Linux 
weight: 4
description: "RustDesk のLinuxに関するドキュメントです。インストール、設定、展開、トラブルシューティングのガイドを参照できます。"
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## どの Linux パッケージを使うべきですか？

| 状況 | 最適なパッケージ |
| --- | --- |
| Ubuntu / Debian 系ディストリビューション | `.deb` |
| Fedora / CentOS 系ディストリビューション | `.rpm` |
| Arch Linux または Manjaro | `.pkg.tar.zst` |
| openSUSE | SUSE 向け `.rpm` |
| 単一ファイルのポータブル利用 | `AppImage` |
| サンドボックス型デスクトップ導入 | `Flatpak` |

## Linux のクイック回答

- 可能ならディストリビューションに合ったネイティブパッケージを使ってください。
- Wayland 対応は RustDesk `1.2.0` 以降、実験的機能です。KDE Plasma 6.8 と GNOME 50 以降は X11 セッションを提供しなくなったため、これらでは Wayland が唯一の選択肢です。
- Wayland で無人アクセスやログイン画面を使うには、ネイティブパッケージからインストールしサービスを実行している RustDesk `1.5.4` 以降で、DRM による画面キャプチャを使えます（設定 → 一般 → **DRM による画面キャプチャを使用する**）。それ以外の場合は、デスクトップがまだ X11 を提供していれば X11 を使ってください。
- SELinux が enforcing で `avc: denied` が出る場合は、RustDesk の SELinux ガイドに従ってください。

## インストール

### Ubuntu (≥ 18)

```sh
# 誤ったディスク使用量レポートは無視してください
sudo apt install -fy ./rustdesk-<version>.deb
```

Ubuntu 18.04の場合、[pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883)のために最初に以下を実行してください。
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
# Fedoraの場合
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# Ubuntuの場合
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

Wayland では、RustDesk は XDG Desktop Portal と PipeWire を通じて画面をキャプチャします。バージョン 1.2.0 以降、実験的機能として対応しています。

- **最初の接続**では、共有する画面を選ぶダイアログがリモートのデスクトップに表示されるため、そこで誰かが承認する必要があります。RustDesk のサービスがインストールされていれば、ダイアログで保持を許可した場合に選択が記憶されます（KDE ではこのオプションが既定で有効です。他のデスクトップでは、ダイアログに項目があれば有効にしてください）。保存された画面がなくなった場合や許可が取り消された場合は、ダイアログが再び表示されます。選択は 設定 → 一般 → **Wayland の画面選択を消去** で消去できます。
- **無人アクセスとログイン画面:** バージョン 1.5.4 以降、ネイティブパッケージからインストールしサービスを実行している RustDesk は、設定 → 一般 → **DRM による画面キャプチャを使用する** でグラフィックカードから直接画面をキャプチャでき、ダイアログなしで、ログイン画面でも動作します。Flatpak と AppImage にはこの機能は含まれません。すべての環境で動作するとは限りません（一部のプロプライエタリな NVIDIA 構成や、カーネルモード設定のない仮想マシンなど）。動作しない場合は、デスクトップがまだ X11 を提供していれば X11 を使ってください（下記参照）。
- **X11 のないデスクトップ:** KDE Plasma 6.8 と GNOME 50 以降には X11 セッションがありません（Arch Linux では `plasma-x11-session` パッケージが廃止され、`gnome-session` は Wayland セッションのみを提供します）。これらでは X11 に切り替えることはできないため、上記の方法を使ってください。

### 画面共有のダイアログが表示されない

リモート側で「リモート端末で画面共有の要求がタイムアウトしました」と表示され、リモートのデスクトップにダイアログが出ない場合は、リモート端末で次の点を確認してください:

- **更新後にポータルのバックエンドが止まっている。** ログインしたままシステムを更新すると、デスクトップのライブラリ（KDE では Qt、GNOME では GTK）が置き換えられることがあります。実行中のポータルのバックエンドは古いライブラリを使い続けるため、ダイアログの表示に失敗することがあります。ログアウトして再度ログインするか、バックエンドを再起動してください:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **デスクトップ用のポータルのバックエンドがない。** ウィンドウマネージャーや最小構成の環境では、使用しているコンポジター用のポータルのバックエンドをインストールし、`WAYLAND_DISPLAY` と `XDG_CURRENT_DESKTOP` がユーザーの systemd と D-Bus の環境に渡されていることを確認してください（例: `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`）。

## X11

### ディスプレイサーバー

デスクトップがまだ X11 セッションを提供している場合（古いリリース。上記参照）、X11 に切り替えるには:
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### ログイン画面

DRM による画面キャプチャを使わない場合（[Wayland](#x11-required) を参照）、ログイン画面に接続できるのは X11 で動作しているときだけです。GDM がまだ Xorg に対応しているリリース（例: Ubuntu 24.04 LTS）では、`/etc/gdm/custom.conf` または `/etc/gdm3/custom.conf` の次の行のコメントを外して、以下のようにしてください:

```ini
WaylandEnable=false
```

新しい GDM は Wayland でのみ動作します。その場合は DRM による画面キャプチャを使ってください。

{{% notice note %}}
上記の変更を有効にするには**再起動**してください。
{{% /notice %}}

