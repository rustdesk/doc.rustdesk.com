---
title: Instalasi
weight: 1
description: "Instal RustDesk Server OSS menggunakan Docker, skrip systemd otomatis, atau paket Debian (.deb). Pelajari spesifikasi server, aturan port firewall, dan langkah konfigurasi client."
keywords: ["instal server rustdesk", "instal rustdesk server oss", "rustdesk docker install", "port firewall server rustdesk", "instal hbbs hbbr rustdesk", "self-host rustdesk"]
---

Gunakan panduan ini untuk memasang RustDesk Server OSS di server Anda, membuka port firewall yang diperlukan, dan menghubungkan aplikasi client ke server mandiri tersebut.

## Metode instalasi RustDesk Server OSS mana yang direkomendasikan?

Bagi sebagian besar instalasi, menggunakan **Docker** adalah metode yang paling direkomendasikan karena mudah dibuat ulang, sangat praktis saat pembaruan (*upgrade*), dan mudah dipindahkan antar server. Jika Anda lebih menyukai instalasi langsung (*native*) pada Linux, skrip instalasi systemd otomatis atau paket Debian (`.deb`) juga bekerja dengan sangat baik.

## Perbandingan metode instalasi

| Metode | Paling cocok untuk | Alasan memilihnya |
| --- | --- | --- |
| Docker | Sebagian besar server VPS / Cloud | Proses upgrade sangat mudah, konfigurasi terisolasi, dan mudah di-rollback |
| Skrip instalasi | Administrator Linux yang butuh service systemd cepat | Memasang `hbbs` dan `hbbr` secara otomatis tanpa perlu konfigurasi manual |
| Paket Debian (`.deb`) | Distro turunan Debian/Ubuntu | Terpasang langsung lewat manajer paket sistem operasi |

## Tutorial Video
Banyak tutorial video yang dibuat oleh komunitas di YouTube: https://github.com/rustdesk/rustdesk/wiki/FAQ#video-tutorials.

## Kebutuhan Spesifikasi Server
Kebutuhan perangkat keras (*hardware*) server RustDesk sangat ringan:
- **CPU & RAM**: Spesifikasi terendah cloud VPS (misal 1 vCPU dan 1 GB RAM) sudah lebih dari cukup. Anda bahkan bisa menjalankannya di Raspberry Pi.
- **Kebutuhan Bandwidth Jaringan**: Jika koneksi langsung (*peer-to-peer TCP hole punching*) berhasil, server tidak menghabiskan bandwidth untuk transfer layar. Namun, jika koneksi langsung terhalang firewall dan harus melewati server relay (`hbbr`), konsumsi bandwidth berkisar antara 30 KB/s hingga 3 MB/s per sesi (pada resolusi layar 1920x1080), tergantung aktivitas layar. Untuk kebutuhan pekerjaan kantor biasa, konsumsi rata-rata hanya sekitar 100 KB/s.

## Konfigurasi Firewall
Jika Anda menggunakan UFW pada Linux Ubuntu/Debian, jalankan perintah berikut untuk membuka port yang dibutuhkan:
```sh
sudo ufw allow 21115:21117/tcp
sudo ufw allow 21116/udp
sudo ufw enable
```

{{% notice warning %}}
Saat fitur WebSocket aktif (port `21118`/`21119` terbuka untuk [client web](https://rustdesk.com/web/)), `hbbs`/`hbbr` mempercayai header HTTP `X-Real-IP` / `X-Forwarded-For` untuk mengetahui alamat IP asli pengguna di balik reverse proxy ([WSS](/docs/id/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms)). Pada versi 1.1.16 dan sebelumnya, header ini tidak divalidasi oleh aplikasi, sehingga siapa pun yang bisa menghubungi port `21118`/`21119` secara langsung dapat memalsukan alamat IP.

Sejak versi 1.1.17, header tersebut hanya diterima dari proxy tepercaya, secara default dari alamat loopback, privat, link-local, dan `100.64.0.0/10`. Jika reverse proxy Anda terhubung dari alamat IP publik, tambahkan alamat itu ke `TRUSTED_PROXY_CIDRS` untuk `hbbs` dan `hbbr`, misalnya `TRUSTED_PROXY_CIDRS=local,203.0.113.7`; jika tidak, semua client di belakangnya akan terlihat dengan alamat IP proxy. Jika proxy hanya mengatur `X-Forwarded-For` (bawaan Caddy dan Apache), atur `IP_HEADER=X-Forwarded-For`. Lihat [variabel lingkungan](https://github.com/rustdesk/rustdesk-server/blob/master/docs/environment-variables.md).

Jika Anda menggunakan web client, ekspos port WebSocket **hanya** melalui reverse proxy (seperti Nginx) yang mengatur header `X-Real-IP` secara aman, dan batasi akses ke port `21118`/`21119` dengan firewall agar hanya bisa dihubungi oleh reverse proxy tersebut. Jika tidak memakai web client, biarkan port `21118` dan `21119` tertutup.
{{% /notice %}}

## Pilihan Metode Instalasi

### Metode 1: Docker (Sangat Direkomendasikan)

Jalankan perintah berikut pada terminal server Anda:

```sh
bash <(wget -qO- https://get.docker.com)
wget rustdesk.com/oss.yml -O compose.yml
sudo docker compose up -d
```

Pelajari panduan konfigurasi lebih mendalam di halaman [Docker](/docs/id/self-host/rustdesk-server-oss/docker/).

### Metode 2: Skrip Instalasi Otomatis (systemd)
Skrip instalasi ini dibuat oleh komunitas di [Techahold](https://github.com/techahold/rustdeskinstall) dan didukung di forum [Discord](https://discord.com/invite/nDceKgxnkV) kami.

Skrip ini akan otomatis mengunduh binary `hbbs` dan `hbbr`, membuat background service systemd, menghasilkan kunci enkripsi (*Key*), serta menyajikan halaman web berpengaman password untuk memudahkan pengambilan konfigurasi bagi komputer client.

Jalankan perintah berikut di server Linux:
```sh
wget https://raw.githubusercontent.com/techahold/rustdeskinstall/master/install.sh
chmod +x install.sh
./install.sh
```

Di repositori [Techahold](https://github.com/techahold/rustdeskinstall) juga tersedia skrip untuk melakukan update versi di masa depan.

Setelah proses instalasi selesai, catat alamat IP/DNS serta **Key** yang ditampilkan di layar terminal. Masukkan nilai tersebut pada aplikasi client di menu **Pengaturan → Jaringan → ID Server** dan **Key**.

### Metode 3: Paket Instalasi Debian (`.deb`)
Untuk distribusi Linux Debian, Ubuntu, Linux Mint, dan turunannya:
1. Unduh file `.deb` versi terbaru dari halaman [Rilis GitHub rustdesk-server](https://github.com/rustdesk/rustdesk-server/releases/latest).
2. Pasang paket menggunakan perintah:
   ```sh
   sudo apt-get -f install ./<nama-file>.deb
   ```
   atau
   ```sh
   sudo dpkg -i ./<nama-file>.deb
   ```

## Apa yang perlu diatur pada client setelah server terpasang?

Setelah server aktif, aplikasi client RustDesk hanya memerlukan dua data utama:
1. **ID Server**: Alamat IP publik atau nama domain dari host server Anda.
2. **Key**: Kunci publik enkripsi milik server (tersimpan di file `id_ed25519.pub` pada folder data server).

Untuk panduan lengkap cara memasukkan parameter ini ke client, silakan baca [Konfigurasi Manual Client](/docs/id/self-host/client-configuration/#2-konfigurasi-manual).
