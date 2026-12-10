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
- Dukungan Wayland bersifat eksperimental sejak RustDesk `1.2.0`. KDE Plasma 6.8 serta GNOME 50 dan yang lebih baru tidak lagi menyediakan sesi X11, jadi di sana Wayland adalah satu-satunya pilihan.
- Untuk akses tanpa pengawasan dan layar login di Wayland, RustDesk `1.5.4` atau lebih baru, yang dipasang dari paket native dengan layanannya berjalan, dapat menangkap layar melalui DRM (Pengaturan → Umum → **Gunakan tangkapan layar DRM**); jika tidak, gunakan X11 bila desktop Anda masih menyediakannya.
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

<!-- The app links here as #x11-required (doc_fix_wayland). -->
<a id="x11-required"></a>

## Wayland

Di Wayland, RustDesk menangkap layar melalui XDG Desktop Portal dan PipeWire. Dukungan ini bersifat eksperimental sejak versi 1.2.0.

- **Koneksi pertama** menampilkan dialog di desktop jarak jauh untuk memilih layar yang akan dibagikan, jadi harus ada orang di sana untuk menyetujuinya. Dengan layanan RustDesk terpasang, pilihan tersebut diingat jika dialog diizinkan menyimpannya (KDE mencentang opsi ini secara default; di desktop lain, aktifkan jika dialog menawarkannya). Dialog muncul lagi jika layar yang disimpan sudah tidak ada atau izinnya dicabut. Anda dapat menghapus pilihan di Pengaturan → Umum → **Kosongkan pilihan layar Wayland**.
- **Akses tanpa pengawasan dan layar login:** sejak versi 1.5.4, RustDesk yang dipasang dari paket native, dengan layanannya berjalan, dapat menangkap layar langsung dari kartu grafis melalui Pengaturan → Umum → **Gunakan tangkapan layar DRM**, tanpa dialog, termasuk di layar login. Flatpak dan AppImage tidak menyertakan fitur ini. Fitur ini mungkin tidak berfungsi di semua perangkat (misalnya beberapa konfigurasi NVIDIA proprietary dan mesin virtual tanpa kernel mode setting); jika tidak berfungsi, gunakan X11 bila desktop Anda masih menyediakannya (lihat di bawah).
- **Desktop tanpa X11:** KDE Plasma 6.8 serta GNOME 50 dan yang lebih baru tidak lagi memiliki sesi X11 (di Arch Linux paket `plasma-x11-session` sudah tidak ada dan `gnome-session` hanya menyertakan sesi Wayland). Beralih ke X11 tidak mungkin di sana; gunakan poin-poin di atas.

### Dialog berbagi layar tidak muncul

Jika sisi jarak jauh melaporkan "Permintaan berbagi layar kehabisan waktu di perangkat jarak jauh" dan tidak ada dialog yang muncul di desktop jarak jauh, periksa hal berikut di perangkat jarak jauh:

- **Backend portal macet setelah pembaruan.** Pembaruan sistem dapat mengganti pustaka desktop (Qt untuk KDE, GTK untuk GNOME) saat Anda tetap login; backend portal yang berjalan masih memakai pustaka lama dan bisa gagal saat menampilkan dialognya. Keluar lalu login kembali, atau mulai ulang backend:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **Tidak ada backend portal untuk desktop.** Pada window manager dan instalasi minimal, pasang backend portal untuk compositor Anda dan pastikan `WAYLAND_DISPLAY` serta `XDG_CURRENT_DESKTOP` sampai ke lingkungan systemd dan D-Bus pengguna (misalnya dengan `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### Display Server

Untuk mengganti sesi desktop ke X11, bila desktop Anda masih menyediakannya (rilis lama; lihat di atas):
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Layar Login

Tanpa tangkapan layar DRM (lihat [Wayland](#x11-required)), layar login hanya dapat dijangkau jika berjalan di X11. Pada rilis yang GDM-nya masih mendukung Xorg (misalnya Ubuntu 24.04 LTS), hapus tanda komentar pada baris ini di `/etc/gdm/custom.conf` atau `/etc/gdm3/custom.conf` sehingga menjadi:

```ini
WaylandEnable=false
```

Rilis GDM yang lebih baru hanya berjalan di Wayland; di sana, gunakan tangkapan layar DRM.

{{% notice note %}}
Silakan **reboot** agar perubahan di atas berlaku.
{{% /notice %}}
