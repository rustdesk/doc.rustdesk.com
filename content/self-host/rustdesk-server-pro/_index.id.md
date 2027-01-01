---
title: RustDesk Server Pro
description: "Panduan lengkap RustDesk Server Pro - solusi remote desktop self-hosted komersial. Menyertakan otentikasi enterprise (OIDC, LDAP, 2FA), web console, akses API, dan kontrol keamanan tingkat lanjut."
keywords: ["rustdesk server pro", "server rustdesk pro", "server remote desktop", "remote access enterprise", "rustdesk profesional", "rdp self-hosted", "rustdesk enterprise", "solusi remote desktop", "lisensi rustdesk", "web console rustdesk"]
aliases:
  - /id/self-host/pro/
  - /self-host/pro/
weight: 200
pre: "<b>2.2. </b>"
---

RustDesk Server Pro adalah opsi deployment *self-hosted* komersial yang dirancang untuk organisasi dan perusahaan yang membutuhkan administrasi terpusat, integrasi identitas SSO, serta kontrol kebijakan menyeluruh di atas core RustDesk Server.

## Ringkasan cepat RustDesk Server Pro

- Pilih versi Pro saat Anda membutuhkan kontrol admin terpusat, integrasi SSO/LDAP, audit log, atau pembagian hak akses bertingkat.
- Gunakan [Docker](/docs/id/self-host/rustdesk-server-pro/installscript/docker/) untuk proses deployment yang paling cepat, rapi, dan mudah dipelihara.
- Gunakan [skrip install.sh](/docs/id/self-host/rustdesk-server-pro/installscript/script/) jika Anda lebih memilih service native Linux via `systemd`.
- Opsi instalasi di Windows sebaiknya dianggap sebagai metode lama (*legacy*).
- Siapkan domain, sertifikat HTTPS (SSL), aktivasi lisensi, serta konfigurasi client segera setelah server pertama kali menyala.

{{% notice note %}}
Ingin membandingkan fitur lengkap untuk perusahaan? Baca [RustDesk untuk enterprise](https://rustdesk.com/blog/rustdesk-for-enterprise).
{{% /notice %}}

## Kapan harus memilih RustDesk Server Pro?

Pilih RustDesk Server Pro jika versi OSS gratis dirasa belum mencukupi dan tim Anda membutuhkan:

- Manajemen akun pengguna terpusat.
- [Web console](https://rustdesk.com/docs/id/self-host/rustdesk-server-pro/console/) (panel administrasi berbasis web).
- [REST API](https://github.com/rustdesk/rustdesk/wiki/FAQ#api-of-rustdesk-server-pro) untuk integrasi sistem internal.
- Otentikasi modern: [OIDC](https://rustdesk.com/docs/id/self-host/rustdesk-server-pro/oidc/), [LDAP / Active Directory](https://rustdesk.com/docs/id/self-host/rustdesk-server-pro/ldap/), dan [2FA (Two-Factor Authentication)](https://rustdesk.com/docs/id/self-host/rustdesk-server-pro/2fa/).
- [Buku Alamat Terpusat (Address Book)](/docs/id/self-host/rustdesk-server-pro/address-book/) dengan pembagian tag dan grup.
- [Manajemen Audit Log](/docs/id/self-host/rustdesk-server-pro/audit-logs/) (riwayat koneksi, transfer file, alarm peringatan, dll).
- Manajemen perangkat (*Device Management*).
- Sinkronisasi kebijakan keamanan ([Strategy](/docs/id/self-host/rustdesk-server-pro/strategy/)).
- Kontrol hak akses bertingkat ([Permissions](/docs/id/self-host/rustdesk-server-pro/permissions/)).
- [Penggunaan Multi-Relay Server](/docs/id/self-host/rustdesk-server-pro/relay/) (otomatis memilih relay terdekat berdasarkan latensi pengguna).
- [Custom Client Generator](/docs/id/self-host/client-configuration/#1-custom-client-generator-pro-only) (installer bermerek sendiri lengkap dengan logo dan tanda tangan digital).
- Dukungan WebSocket Secure (WSS).
- Host mandiri client berbasis web browser.

{{% notice note %}}
Jika server dipasang di jaringan rumah/kantor dan tidak bisa diakses lewat IP publik/domain, baca [panduan masalah NAT Loopback](/docs/id/self-host/nat-loopback-issues/).
{{% /notice %}}

{{% notice note %}}
Disarankan membaca prinsip dasar kerja server RustDesk terlebih dahulu: [Bagaimana cara kerja server self-host?](/docs/id/self-host/#bagaimana-cara-kerja-server-self-host).
{{% /notice %}}

## Kebutuhan Perangkat Keras (Hardware)

Spesifikasi VPS tingkat dasar sudah sangat memadai. Perangkat lunak server RustDesk sangat hemat CPU dan memori:
- Server ID publik resmi kami yang melayani lebih dari 1.000.000 perangkat hanya menggunakan server VPS Vultr dengan spesifikasi 2 vCPU dan 4 GB RAM.
- Tiap koneksi relay rata-rata hanya mengonsumsi bandwidth sekitar 180 KB/detik.
- 1 core CPU dan 1 GB RAM sanggup melayani hingga 1.000 koneksi relay bersamaan (*concurrent*).
- Untuk panduan kapasitas skala besar, baca artikel [skalabilitas hingga 50.000–200.000 perangkat](https://rustdesk.com/blog/rustdesk-scale-50000-200000-devices).

## Tutorial Artikel & Video

- Artikel: [Step-by-Step Guide: Self-Host RustDesk Server Pro on Cloud via Docker (Montinaro)](https://www.linkedin.com/pulse/step-by-step-guide-self-host-rustdesk-server-pro-cloud-montinaro-fwnmf/)
- Video Pemula: [Panduan Pemula Self-Host RustDesk Server Pro di Linux](https://www.youtube.com/watch?v=MclmfYR3frk)
- Video Lanjutan: [Panduan Cepat Self-Host RustDesk Server Pro untuk Pengguna Berpengalaman](https://youtu.be/gMKFEziajmo)

## Lisensi Server Pro

Anda dapat memperoleh lisensi Pro di halaman https://rustdesk.com/pricing.html. Pelajari detail selengkapnya di [panduan lisensi](/docs/id/self-host/rustdesk-server-pro/license/).

## Langkah Memulai

### 1. Instalasi (Rekomendasi via Docker)

```sh
bash <(wget -qO- https://get.docker.com)
wget rustdesk.com/pro.yml -O compose.yml
sudo docker compose up -d
```

Pelajari opsi instalasi lainnya di halaman [Docker](/docs/id/self-host/rustdesk-server-pro/installscript/docker/).

### 2. Port Firewall yang Dibutuhkan

Saat mengatur firewall server, router, dan pemetaan port Docker, buka hanya port yang Anda perlukan:

- TCP `21115`-`21117` dan UDP `21116`: diperlukan, kecuali jika semua client memakai WebSocket.
- TCP `21114` (web console dan API), serta TCP `21118` dan `21119` (WebSocket, jika digunakan): hanya diperlukan tanpa reverse proxy. Jika server Anda dapat diakses dari internet, siapkan HTTPS (langkah 4) dan jangan biarkan port ini terbuka.

{{% notice warning %}}
Setelah reverse proxy dikonfigurasi, tutup port TCP `21114`, `21118`, dan `21119` dari internet. Hanya reverse proxy yang memerlukannya. Ikuti [langkah-langkah ini](/docs/id/self-host/rustdesk-server-pro/faq/#close-ports), karena client harus diubah terlebih dahulu.
{{% /notice %}}

Penjelasan mendalam mengenai fungsi masing-masing port dapat dilihat di [Daftar Port Server](/docs/id/self-host/#port-yang-dibutuhkan).

### 3. Masukkan Lisensi

Buka web console server Anda melalui browser di `http://<ip-server>:21114`. Login menggunakan kredensial bawaan: username `admin` dan password `test1234`. Ikuti [panduan aktivasi lisensi](/docs/id/self-host/rustdesk-server-pro/license/#set-license) untuk memasukkan kode lisensi Anda.

### 4. Konfigurasi HTTPS (SSL) untuk Web Console

> Langkah ini dapat dilewati saat masa uji coba, namun sangat disarankan untuk produksi demi keamanan password dan sesi web.

Ikuti panduan ringkas [konfigurasi HTTPS manual dengan Nginx](/docs/id/self-host/rustdesk-server-pro/faq/#set-up-https-for-web-console-manually).

### 5. Hubungkan Aplikasi Client ke Server

Atur parameter ID Server, API Server, dan Key pada client Anda sesuai panduan [Konfigurasi Client](/docs/id/self-host/client-configuration/).

### 6. Konfigurasi WebSocket (Opsional)

Jika ingin mengaktifkan web client di browser atau client desktop/mobile via WSS, tambahkan aturan WebSocket pada reverse proxy Nginx Anda:
[Panduan Konfigurasi WSS Reverse Proxy](/docs/id/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms).

## Pembaruan (Upgrade) Server

Ikuti [panduan upgrade](/docs/id/self-host/rustdesk-server-pro/faq/#there-is-a-new-version-of-rustdesk-server-pro-out-how-can-i-upgrade) untuk memperbarui RustDesk Server Pro ke versi terbaru sesuai metode instalasi yang Anda gunakan.

## Migrasi ke Server Baru dan Backup / Restore

Panduan lengkap backup database dan migrasi server dapat dilihat di [diskusi GitHub komunitas](https://github.com/rustdesk/rustdesk-server-pro/discussions/184).

## Migrasi Lisensi

Ikuti [panduan migrasi lisensi](/docs/id/self-host/rustdesk-server-pro/license/#invoices-license-retrieval-and-migration) jika Anda memindahkan server ke mesin baru.

## Upgrade Paket Lisensi

Ikuti [panduan upgrade lisensi](/docs/id/self-host/rustdesk-server-pro/license/#renewupgrade-license) jika organisasi Anda membutuhkan penambahan kuota pengguna atau perangkat.
