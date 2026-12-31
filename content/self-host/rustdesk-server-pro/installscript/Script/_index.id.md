---
title: install.sh
weight: 4
description: "Instal RustDesk Server Pro pada Linux menggunakan skrip install.sh. Metode otomatis untuk memasang binary Pro, membuat background service systemd, dan mengonfigurasi SSL Nginx."
keywords: ["rustdesk server pro install.sh", "instal linux rustdesk pro", "skrip install rustdesk pro", "self-host pro linux", "setup server rustdesk pro"]
---

Gunakan metode `install.sh` ini jika Anda menginginkan cara instalasi otomatis pada server Linux tanpa perlu membuat file konfigurasi service systemd secara manual.

{{% notice note %}}
Pastikan Anda telah memiliki kode lisensi dari [https://rustdesk.com/pricing/](https://rustdesk.com/pricing/) sebelum memulai. Kunjungi halaman [Lisensi](/docs/id/self-host/rustdesk-server-pro/license/) untuk detail selengkapnya.

Silakan baca [panduan instalasi OSS](/docs/id/self-host/rustdesk-server-oss/install/) terlebih dahulu sebelum menjalankan instalasi cepat ini untuk memahami detail dan konsep teknis dasarnya.
{{% /notice %}}

## Kapan sebaiknya menggunakan install.sh?

Gunakan skrip `install.sh` saat Anda menginginkan proses instalasi instan pada server fisik atau VPS Linux (seperti Ubuntu atau Debian). Skrip ini otomatis memasang dependensi sistem, mengunduh binary resmi, mendaftarkan service `systemd`, serta secara opsional memasang reverse proxy Nginx dan sertifikat SSL Let's Encrypt jika Anda memiliki nama domain.

## Ringkasan skrip instalasi

- Memasang service native Linux yang dikelola oleh `systemd`.
- Jika Anda lebih menyukai isolasi container, gunakan [metode Docker](/docs/id/self-host/rustdesk-server-pro/installscript/docker/).
- Jika menggunakan opsi domain, skrip akan otomatis memasang `nginx` dan `certbot` sehingga web console langsung berjalan di port `443` (HTTPS).
- Untuk upgrade versi di masa mendatang, tersedia skrip pendamping `update.sh`.

## Langkah Instalasi

Jalankan perintah berikut di terminal server Linux Anda:

```sh
wget -qO- https://raw.githubusercontent.com/rustdesk/rustdesk-server-pro/main/install.sh | bash
```

{{% notice note %}}
Disarankan menggunakan [image Docker](/docs/id/self-host/rustdesk-server-pro/installscript/docker/#docker-compose); cara ini sangat mempermudah proses deployment sekaligus pembaruan (upgrade). Penggunaan sumber dayanya juga sangat hemat.

Harap jalankan perintah di atas di dalam home directory Anda, bukan di folder yang tidak memiliki izin tulis.
{{% /notice %}}

Apa saja yang dilakukan oleh skrip ini secara otomatis:
1. Memasang paket dependensi Linux yang dibutuhkan.
2. Mengonfigurasi firewall UFW jika terpasang di sistem.
3. Membuat folder kerja `/var/lib/rustdesk-server` dan folder log `/var/log/rustdesk-server`.
4. Memasang file executable ke `/usr/bin/hbbs` dan `/usr/bin/hbbr`.
5. Mendaftarkan background service systemd: `rustdesk-hbbs.service` dan `rustdesk-hbbr.service`.
6. Jika Anda memilih opsi domain, skrip akan memasang Nginx dan Certbot, mengonfigurasi HTTPS port `443`, dan menyetel perpanjangan sertifikat otomatis.

{{% notice warning %}}
Setelah reverse proxy dikonfigurasi, tutup port TCP `21114`, `21118`, dan `21119` dari internet. Hanya reverse proxy yang memerlukannya. Ikuti [langkah-langkah ini](/docs/id/self-host/rustdesk-server-pro/faq/#close-ports), karena client harus diubah terlebih dahulu.
{{% /notice %}}

Setelah selesai, buka browser:
- Jika menggunakan domain: `https://domainanda.com`
- Jika menggunakan IP langsung: `http://<ip-server>:21114`
- Login dengan username `admin` dan password `test1234`, lalu masukkan lisensi Anda.

{{% notice note %}}
Panduan [Mengatur HTTPS untuk web console secara manual](/docs/id/self-host/rustdesk-server-pro/faq/#set-up-https-for-web-console-manually).
{{% /notice %}}

{{% notice note %}}
Jika service systemd gagal berjalan, kemungkinan hal tersebut berkaitan dengan SELinux. Silakan periksa [panduan SELinux ini](/docs/id/self-host/rustdesk-server-pro/faq/#selinux).
{{% /notice %}}

{{% notice note %}}
Jika client Anda tidak dapat terhubung ke server atau Anda tidak dapat mengakses web console, silakan periksa [panduan firewall ini](/docs/id/self-host/rustdesk-server-pro/faq/#firewall).
{{% /notice %}}

## Langkah Upgrade Versi

Untuk memperbarui server RustDesk Pro yang dipasang via skrip ke versi terbaru, jalankan skrip berikut:

```sh
wget -qO- https://raw.githubusercontent.com/rustdesk/rustdesk-server-pro/main/update.sh | bash
```

{{% notice note %}}
Jika Anda mengalami kendala saat menjalankan skrip ini, disarankan untuk membuka file skrip dan menjalankan langkah-langkah di dalamnya secara manual satu per satu.

Dan pastikan dijalankan di dalam home directory Anda, bukan di folder yang tidak memiliki hak akses tulis.
{{% /notice %}}

Skrip ini akan memeriksa rilis terbaru, mengunduh file binary baru, dan me-restart background service secara otomatis.

## Konversi dari Versi Open Source (OSS) ke Versi Pro

Jika server Linux Anda saat ini sudah menjalankan RustDesk Server OSS hasil instalasi skrip lama, Anda dapat mengonversinya ke versi Pro tanpa kehilangan kunci enkripsi lama dengan perintah:

```sh
wget -qO- https://raw.githubusercontent.com/rustdesk/rustdesk-server-pro/main/convertfromos.sh | bash
```

{{% notice note %}}
Harap buka port TCP `21114` di firewall Anda, port tambahan ini diperlukan untuk web console dan login akun pengguna di aplikasi client. Jangan buka port ini ke internet jika Anda memakai HTTPS melalui reverse proxy.
{{% /notice %}}

{{% notice note %}}
Disarankan untuk beralih ke instalasi Docker jika Anda mengalami kendala dengan skrip konversi ini. Alternatifnya, Anda dapat meninjau isi skrip dan menjalankannya secara manual satu per satu.
{{% /notice %}}

Apa saja yang dilakukan oleh skrip konversi ini:
- Menonaktifkan dan menghapus background service versi lama.
- Memasang paket dependensi yang diperlukan.
- Mengonfigurasi firewall UFW jika tersedia.
- Membuat folder kerja `/var/lib/rustdesk-server` dan menyalin file kunci enkripsi (sertifikat) lama ke sini.
- Menghapus folder log lama `/var/log/rustdesk` dan membuat `/var/log/rustdesk-server`.
- Mengunduh dan mengekstrak program RustDesk Pro ke folder di atas.
- Mendaftarkan service systemd untuk `hbbs` dan `hbbr` (nama service: `rustdesk-hbbs.service` dan `rustdesk-hbbr.service`).
- Jika Anda memilih opsi Domain, skrip akan memasang Nginx dan Certbot, mengaktifkan API pada port `443` (HTTPS), serta mendapatkan sertifikat SSL gratis via port `80` yang diperpanjang secara otomatis.
