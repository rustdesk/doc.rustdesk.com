---
title: Instalasi
weight: 2
description: "Instal RustDesk Server Pro menggunakan Docker, skrip instalasi Linux (install.sh), atau metode konversi dari versi open-source OSS."
keywords: ["instal rustdesk server pro", "self-host rustdesk pro", "rustdesk pro docker", "instal linux rustdesk pro", "instal windows rustdesk pro"]
---

Pilih metode instalasi RustDesk Server Pro yang paling sesuai dengan kebutuhan infrastruktur Anda. Docker merupakan metode yang paling direkomendasikan.

## Metode instalasi mana yang terbaik?

Bagi sebagian besar organisasi, menggunakan **Docker** adalah pilihan terbaik karena proses instalasi dan pembaruan (*upgrade*) sangat bersih, terisolasi, dan mudah dipelihara. Skrip instalasi `install.sh` cocok jika Anda lebih menyukai background service native Linux (`systemd`). Jika server Anda saat ini sudah menjalankan versi open-source (OSS), gunakan prosedur konversi.

## Persiapan sebelum memulai

- Lisensi RustDesk Server Pro yang valid (dari [rustdesk.com/pricing](https://rustdesk.com/pricing.html)).
- Server VPS atau VM berbasis Linux (disarankan Ubuntu 22.04 / 24.04 LTS atau Debian).
- Port RustDesk yang diperlukan sudah dibuka di firewall, ditambah `21114` atau `443` jika Anda memerlukan web console dan API.
- Nama domain / subdomain (misal: `rustdesk.perusahaan.com`) jika ingin menggunakan sertifikat SSL/HTTPS.

## Perbandingan metode instalasi

| Metode | Paling cocok untuk | Alasan memilihnya |
| --- | --- | --- |
| Docker | Sebagian besar instalasi baru | Manajemen container mudah, upgrade cukup pull image baru, tidak mengotori OS host |
| Skrip `install.sh` | Administrator Linux yang butuh service native | Mengonfigurasi service systemd dan otomatis menyetel Nginx serta Certbot |
| Konversi dari OSS | Server yang sudah menjalankan versi OSS | Meng-upgrade server yang sudah ada tanpa harus mengubah konfigurasi di komputer client |

## Metode 1: Docker (Sangat Direkomendasikan)

Jalankan perintah berikut di terminal server Linux Anda:

```sh
bash <(wget -qO- https://get.docker.com)
wget rustdesk.com/pro.yml -O compose.yml
sudo docker compose up -d
```

Pelajari panduan detailnya di halaman [Docker](/docs/id/self-host/rustdesk-server-pro/installscript/docker/).

## Metode 2: Skrip Otomatis (`install.sh`)

Gunakan skrip ini jika Anda menghendaki instalasi service Linux native:

```sh
bash <(wget -qO- https://raw.githubusercontent.com/rustdesk/rustdesk-server-pro/main/install.sh)
```

Pelajari panduan detailnya di halaman [Skrip install.sh](/docs/id/self-host/rustdesk-server-pro/installscript/script/).

## Konversi dari Versi Open Source (OSS) ke Pro

### Jika sebelumnya menggunakan Docker
Ganti image container dari `rustdesk/rustdesk-server:latest` menjadi `rustdesk/rustdesk-server-pro:latest`.
*Penting: Pastikan Anda mencadangkan file private key (`id_ed25519`) dan memindahkannya ke folder data container Pro agar seluruh client lama tetap terhubung tanpa perlu memperbarui Key.*

### Jika sebelumnya menggunakan Skrip Instalasi
Ikuti langkah migrasi pada panduan [Konversi dari Versi Open Source (OSS) ke Versi Pro](/docs/id/self-host/rustdesk-server-pro/installscript/script/#konversi-dari-versi-open-source-oss-ke-versi-pro).
