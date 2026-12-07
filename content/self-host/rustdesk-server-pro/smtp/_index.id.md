---
title: SMTP
weight: 19
description: "Konfigurasikan server SMTP di RustDesk Server Pro untuk mengirim undangan pengguna, kode verifikasi login 2FA via email, dan notifikasi alarm keamanan."
keywords: ["rustdesk smtp", "notifikasi email rustdesk", "verifikasi email rustdesk", "email undangan rustdesk", "rustdesk server pro smtp"]
---

Gunakan panduan ini untuk mengonfigurasi layanan pengiriman email keluar (*outbound email*) pada RustDesk Server Pro menggunakan protokol SMTP.

Konfigurasi SMTP memungkinkan server Anda mengirimkan notifikasi email, seperti undangan pengguna, verifikasi login, dan alarm koneksi.

## Untuk apa SMTP digunakan di RustDesk Server Pro?

SMTP digunakan untuk pengiriman email keluar dari server RustDesk Server Pro Anda. Dalam praktiknya, ini mencakup email undangan akun, kode verifikasi login 2FA, dan notifikasi alarm koneksi mencurigakan.

## Daftar periksa setup SMTP

1. Siapkan data akun SMTP dari penyedia email Anda (Google Workspace, Microsoft 365, Amazon SES, Brevo, Mailgun, dll).
2. Dapatkan data: Alamat Host SMTP, Port, Username, Password, dan Alamat Pengirim (*From*).
3. Masukkan parameter tersebut pada menu **Settings → SMTP** di web console.
4. Klik tombol **Check** untuk menguji pengiriman email percobaan sebelum menggunakannya secara luas.

## Jika email gagal terkirim, apa yang harus diperiksa?

- **Pemblokiran Port oleh VPS**: Banyak penyedia cloud VPS (DigitalOcean, AWS, Linode) secara default memblokir port keluar 25, 465, atau 587 untuk mencegah spam. Hubungi penyedia VPS Anda untuk membuka blokir port SMTP.
- **App Password**: Layanan seperti Gmail/Google Workspace mewajibkan pembuatan *App Password* 16 digit (bukan password akun biasa) jika akun mengaktifkan 2FA.
- **Kesesuaian Alamat Pengirim**: Pastikan alamat pada kolom *From* cocok dengan akun email yang digunakan untuk otentikasi SMTP.
- **Port dan Enkripsi**: Port `587` biasanya menggunakan STARTTLS, sedangkan port `465` menggunakan SSL/TLS murni.

Untuk konfigurasi khusus Microsoft 365 menggunakan otentikasi modern OAuth2, silakan baca panduan [Microsoft 365](/docs/id/self-host/rustdesk-server-pro/smtp/microsoft-365/).

Tutorial Video resmi dapat dilihat di: [https://youtu.be/0LyQY1JS4Uc](https://youtu.be/0LyQY1JS4Uc).
