---
title: Self-host
description: "Pelajari cara melakukan self-host server RustDesk Anda sendiri. Panduan lengkap instalasi, konfigurasi, dan deployment infrastruktur server RustDesk untuk akses remote desktop yang aman."
keywords: ["rustdesk self-host", "server rustdesk", "server remote desktop", "panduan self-host", "instalasi rustdesk", "hbbs hbbr", "server rustdesk pro"]
weight: 5
pre: "<b>2. </b>"
---

Melakukan *self-host* RustDesk memberi Anda kendali penuh atas infrastruktur ID dan *relay* sendiri, menjaga data tetap berada di server yang Anda kelola, serta mengoptimalkan akses jarak jauh (*remote access*) sesuai kebutuhan jaringan dan standar kepatuhan Anda.

Dukungan teknis tersedia melalui [Discord](https://discord.com/invite/nDceKgxnkV) untuk versi OSS dan [email](mailto:support@rustdesk.com) untuk versi Pro.

{{% notice note %}}
Bacaan pendukung: [mengapa melakukan self-host software remote desktop](https://rustdesk.com/blog/why-self-host-remote-desktop-software).
{{% /notice %}}

## Server RustDesk mana yang sebaiknya dipilih?

| Pilihan | Paling cocok untuk | Yang didapatkan |
| --- | --- | --- |
| [RustDesk Server OSS](/docs/id/self-host/rustdesk-server-oss/) | Individu atau tim yang menginginkan backend *self-hosted* gratis dan open-source | `hbbs` dan `hbbr`, dukungan komunitas, serta instalasi dan konfigurasi manual |
| [RustDesk Server Pro](/docs/id/self-host/rustdesk-server-pro/) | Bisnis atau perusahaan yang memerlukan administrasi terpusat dan fitur enterprise | Web console, API, OIDC, LDAP, 2FA, manajemen perangkat, kontrol akses, dan pengelolaan multi-relay |

## Bagaimana cara kerja server self-host?

Secara teknis, terdapat dua program utama (layanan server):

- `hbbs` - Server ID (sinyal / *rendezvous*) RustDesk, memantau port TCP (`21114` khusus HTTP untuk versi Pro, `21115`, `21116`, `21118` untuk WebSocket) dan UDP (`21116`).
- `hbbr` - Server *relay* RustDesk, memantau port TCP (`21117`, `21119` untuk WebSocket).

Saat Anda melakukan instalasi menggunakan skrip otomatis, Docker Compose, atau paket `.deb`, kedua layanan ini akan langsung terpasang bersamaan.

Lihat [ilustrasi alur kerja](https://github.com/rustdesk/rustdesk/wiki/How-does-RustDesk-work%3F) mengenai cara client RustDesk berkomunikasi dengan `hbbr` dan `hbbs`.

Selama aplikasi RustDesk berjalan di suatu komputer, komputer tersebut akan berkala mengirim sinyal (*ping*) ke server ID (`hbbs`) untuk mendaftarkan alamat IP dan port aktifnya.

Ketika Anda memulai koneksi dari komputer A ke komputer B:
1. Komputer A menghubungi server ID (`hbbs`) dan meminta izin untuk berkomunikasi dengan komputer B.
2. Server ID akan berupaya menghubungkan komputer A dan B secara langsung (*direct peer-to-peer*) menggunakan teknik *hole punching*.
3. Jika *hole punching* gagal (misalnya karena firewall ketat atau pembatasan NAT), koneksi antara komputer A dan B dialihkan melalui server *relay* (`hbbr`).

Pada sebagian besar kondisi jaringan normal, *hole punching* berhasil dilakukan sehingga server *relay* tidak perlu menanggung beban transfer data.

Diskusi komunitas terkait: [Apakah Anda sebaiknya melakukan self-host server RustDesk?](https://www.reddit.com/r/rustdesk/comments/1cr8kfv/should_you_selfhost_a_rustdesk_server/)

## Port yang Dibutuhkan

Port yang perlu dibuka pada server RustDesk bergantung pada kebutuhan fitur dan lingkungan jaringan Anda. Buka hanya port yang Anda perlukan:

**Port Utama:** \
TCP `21115-21117` \
UDP `21116`

- **TCP `21114`**: Digunakan untuk layanan HTTP API pada RustDesk Server Pro.
- **TCP `21115`**: Digunakan untuk uji tipe NAT (*NAT type test*).
- **UDP `21116`**: Digunakan untuk registrasi perangkat dan deteksi status *heartbeat*.
- **TCP `21116`**: Digunakan untuk registrasi perangkat dan *NAT hole punching*.
- **TCP `21117`**: Digunakan untuk transfer data melalui *relay*.
- **TCP `21118`**: Digunakan untuk komunikasi WebSocket ID server.
- **TCP `21119`**: Digunakan untuk komunikasi WebSocket *relay* server.

Port `21115`–`21117` adalah port minimal yang wajib dibuka agar RustDesk dapat berfungsi normal (menangani sinyal, *relay*, dan *NAT traversal*).

Untuk konfigurasi WSS (WebSocket Secure), port TCP `21118` dan TCP `21119` umumnya tidak perlu diekspos langsung ke internet publik karena diakses secara internal oleh reverse proxy seperti Nginx. Jika Anda tidak menggunakan WebSocket, kedua port ini tidak perlu dibuka. Silakan pelajari [contoh konfigurasi Nginx](/docs/id/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms).

Bagi pengguna RustDesk Server Pro tanpa reverse proxy SSL, port TCP `21114` wajib dibuka agar API web console dapat diakses. Namun, jika reverse proxy HTTPS (`443`) sudah dikonfigurasi, port TCP `21114` tidak perlu dibuka ke internet publik.

{{% notice warning %}}
Setelah reverse proxy dikonfigurasi, tutup port TCP `21114`, `21118`, dan `21119` dari internet. Hanya reverse proxy yang memerlukannya. Ikuti [langkah-langkah ini](/docs/id/self-host/rustdesk-server-pro/faq/#close-ports), karena client harus diubah terlebih dahulu.
{{% /notice %}}

RustDesk juga mendukung skema deployment ketat di mana hanya port TCP `443` yang dibuka dan seluruh port lainnya ditutup. Pada konfigurasi ini, seluruh komunikasi hanya dapat melewati *relay* berbasis WSS, dan koneksi langsung (*peer-to-peer*) tidak akan berfungsi.

{{% children depth="4" showhidden="true" %}}
