---
title: Linux
description: "Install RustDesk di berbagai distro Linux seperti Ubuntu, Fedora, CentOS, Arch, openSUSE, dan NixOS. Pelajari catatan Wayland, opsi AppImage dan Flatpak, serta troubleshooting SELinux."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
weight: 4
---

Gunakan panduan Linux ini untuk menginstall RustDesk di berbagai distro, memahami batasan Wayland dan layar login, serta mengatasi masalah izin umum seperti pemblokiran kebijakan SELinux.

{{% notice note %}}
Lihat juga panduan ringkas: [RustDesk untuk Linux](https://rustdesk.com/blog/rustdesk-for-linux).
{{% /notice %}}

## Paket Linux mana yang sebaiknya digunakan?

| Kondisi | Paket terbaik |
| --- | --- |
| Sistem berbasis Ubuntu atau Debian | `.deb` |
| Sistem berbasis Fedora atau CentOS | `.rpm` |
| Arch Linux atau Manjaro | `.pkg.tar.zst` |
| openSUSE | `.rpm` khusus SUSE |
| Penggunaan portabel satu file | `AppImage` |
| Instalasi desktop terisolasi (sandbox) | `Flatpak` |

## Ringkasan cepat Linux

- Gunakan paket bawaan distro Anda jika tersedia.
- Dukungan Wayland masih bersifat eksperimental sejak RustDesk `1.2.0`.
- Akses jarak jauh ke layar login masih memerlukan X11.
- Jika SELinux aktif dan muncul error `avc: denied`, ikuti panduan kebijakan SELinux RustDesk.

## Instalasi

### Ubuntu (≥ 18)

```sh
# abaikan laporan penggunaan disk yang keliru
sudo apt install -fy ./rustdesk-<version>.deb
```

Untuk Ubuntu 18.04, jalankan perintah berikut terlebih dahulu untuk [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883).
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
# Untuk Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# Untuk Ubuntu
sudo yum install libfuse2
./rustdesk-<version>.AppImage
```

### Flatpak

```sh
flatpak --user remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak --user install ./rustdesk-<version>.flatpak
flatpak run com.rustdesk.RustDesk
```

## ~~Wajib X11~~
~~RustDesk belum mendukung Wayland; Anda perlu beralih ke X11 secara manual.~~

RustDesk kini memiliki dukungan Wayland eksperimental sejak versi 1.2.0.

### Display Server

[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://bbs.archlinux.org/viewtopic.php?id=218319)

### Layar Login

Layar login yang menggunakan Wayland belum didukung. Jika Anda ingin mengakses layar login setelah reboot atau logout dengan RustDesk, ubah layar login ke X11 dengan mengganti baris berikut menjadi `WaylandEnable=false` di `/etc/gdm/custom.conf` atau `/etc/gdm3/custom.conf`:

```ini
#WaylandEnable=false
```

{{% notice note %}}
Silakan **reboot** agar perubahan di atas berlaku.
{{% /notice %}}
