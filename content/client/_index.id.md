---
title: RustDesk Client
description: "Install dan konfigurasi RustDesk Client di Windows, macOS, Linux, Android, iOS, dan web. Pelajari cara menghubungkan perangkat, memakai server publik atau hosting mandiri, dan mengatur opsi client."
keywords: ["rustdesk client", "download rustdesk", "instalasi rustdesk", "rustdesk windows", "rustdesk mac", "rustdesk linux", "rustdesk android", "rustdesk ios", "rustdesk web client", "konfigurasi rustdesk client"]
weight: 2
pre: "<b>1. </b>"
---

## Apa itu RustDesk Client?
RustDesk Client adalah aplikasi untuk memulai atau menerima sesi remote desktop melalui server publik RustDesk atau server RustDesk yang Anda hosting sendiri. Halaman ini berisi panduan instalasi dari berbagai platform, cara terhubung ke perangkat lain, dan mengarahkan client ke RustDesk Server OSS atau RustDesk Server Pro.

{{% notice note %}}
Panduan platform: [RustDesk untuk Linux](https://rustdesk.com/blog/rustdesk-for-linux) dan [remote control dari Android dan iOS](https://rustdesk.com/blog/rustdesk-remote-control-android-ios). Lihat juga [aplikasi remote desktop gratis terbaik](https://rustdesk.com/blog/best-free-remote-desktop-software).
{{% /notice %}}

## Platform yang Didukung
- Microsoft Windows
- macOS
- Turunan Debian (Ubuntu ≥ 16, Linux Mint, dll.)
- Turunan Red Hat (CentOS, Fedora ≥ 18, Rocky Linux, dll.)
- Arch Linux/Manjaro
- openSUSE
- NixOS
- AppImage / Flatpak
- Android
- iOS (tidak bisa dikendalikan dari jarak jauh)
- Web

## Instalasi

### Windows

Unduh file `.exe` dari GitHub lalu install.

Untuk instalasi senyap (silent install), jalankan installer `.exe` dengan parameter `--silent-install`.

### macOS

Unduh file `.dmg` dari GitHub. Info lebih lanjut bisa dilihat di [halaman macOS](https://rustdesk.com/docs/id/client/mac/).

Buka file `.dmg` lalu seret `RustDesk` ke folder `Applications`.

Izinkan RustDesk untuk berjalan.

Aktifkan izin yang diminta dan ikuti petunjuk di sisi kiri aplikasi RustDesk untuk menyelesaikan setup.

### Linux

Berikut cara instalasi untuk berbagai distro Linux (installer tersedia di GitHub atau repositori distro masing-masing).

#### Turunan Debian

```sh
# abaikan laporan penggunaan disk yang keliru
sudo apt install -fy ./rustdesk-<version>.deb
```

#### Turunan Red Hat

```sh
sudo yum localinstall ./rustdesk-<version>.rpm
```

#### Arch Linux/Manjaro

```sh
sudo pacman -U ./rustdesk-<version>.pkg.tar.zst
```

#### openSUSE (≥ Leap 15.0)

```sh
sudo zypper install --allow-unsigned-rpm ./rustdesk-<version>-suse.rpm
```

#### Nix / NixOS (≥ 22.05)

Masuk sementara ke shell dengan `rustdesk` siap pakai:

```sh
nix shell nixpkgs#rustdesk
```

Install di profil pengguna saat ini:

```sh
nix profile install nixpkgs#rustdesk
```

Untuk install secara system-wide di NixOS, jalankan `nixos-rebuild switch --flake /etc/nixos` setelah mengedit `configuration.nix`:

```
  environment.systemPackages = with pkgs; [
    ...
    rustdesk
  ];
```

### Android
Install file `.apk` dari GitHub kami. Info lebih lanjut bisa dilihat di [halaman Android](https://rustdesk.com/docs/id/client/android/).

### iOS (iPhone, iPad)
Unduh aplikasi dari [App Store](https://apps.apple.com/us/app/rustdesk-remote-desktop/id1581225015).

## Cara Penggunaan
Setelah terinstall (atau dijalankan langsung sebagai aplikasi portabel), RustDesk akan terhubung ke server publik. Di bagian bawah akan muncul pesan (1) "Ready, For faster connection, please set up your own server". Di kiri atas terdapat (2) ID Anda, (3) One Time Password, dan di sebelah kanan ada (4) kolom untuk memasukkan ID komputer tujuan.

![](/docs/en/client/images/client.png)

Untuk membuka pengaturan, klik tombol (5) Menu [ &#8942; ] di sebelah kanan ID.

Di dalam Settings terdapat menu:
- General - Kontrol service, tema, codec hardware, audio, perekaman, dan bahasa
- Security - Izin akses saat dikendalikan, opsi password, ubah ID, dan pengaturan keamanan lanjutan
- Network - Atur server sendiri dan proxy di sini
- Display - Atur tampilan sesi remote dan opsi default lainnya, sinkronisasi clipboard, dll.
- Account - Untuk login ke API saat menggunakan Pro Server
- About - Menampilkan informasi tentang aplikasi.

## Konfigurasi RustDesk
Ada beberapa cara untuk mengonfigurasi RustDesk.

Cara termudah adalah menggunakan RustDesk Server Pro untuk mendapatkan string konfigurasi terenkripsi, lalu mengimpornya dengan parameter `--config`. Caranya:
1. Buka command line di OS yang Anda gunakan, lalu masuk ke folder instalasi RustDesk, misalnya `C:\Program Files\RustDesk` di Windows atau `/usr/bin` di Linux.
2. Jalankan perintah `rustdesk.exe --config string-terenkripsi-anda`, contoh: `rustdesk.exe --config 9JSPSvJzNrBDasJjNSdXOVVBlERDlleoNWZzIHcOJiOikXZr8mcw5yazVGZ0NXdy5CdyciojI0N3boJye`.

Anda juga bisa mengatur client secara manual:
1. Klik Settings.
2. Klik Network.
3. Klik Unlock Network Settings.
4. Masukkan ID, Relay, API (jika memakai Pro Server), dan key Anda.

![](/docs/en/client/images/network-settings.png)

Jika mengatur client secara manual, Anda bisa mengambil file `RustDesk2.toml` (di folder user) dan menggunakan `--import-config` dengan cara yang sama seperti contoh di atas.

## Parameter Command Line
- `--password` untuk mengatur password permanen.
- `--get-id` untuk mengambil ID perangkat.
- `--set-id` untuk mengatur ID (catatan: ID harus diawali huruf).
- `--silent-install` untuk menginstall RustDesk secara senyap di Windows.

Parameter lanjutan lainnya bisa dilihat [di sini](https://github.com/rustdesk/rustdesk/blob/bdc5cded221af9697eb29aa30babce75e987fcc9/src/core_main.rs#L242).

{{% children depth="3" showhidden="true" %}}
