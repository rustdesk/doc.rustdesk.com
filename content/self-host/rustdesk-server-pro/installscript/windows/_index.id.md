---
title: Instalasi Windows (Tidak Digunakan)
weight: 5
description: "Panduan lama instalasi RustDesk Server Pro pada Windows. Mencakup prasyarat sistem, aktivasi lisensi, dan konfigurasi reverse proxy IIS. Sangat disarankan beralih ke Linux atau Docker."
keywords: ["rustdesk server pro windows", "instal windows rustdesk pro", "self-host pro windows", "rustdesk windows tidak disarankan", "lisensi rustdesk pro windows"]
---

Ini adalah metode instalasi lama (*legacy*) untuk RustDesk Server Pro pada Windows. Sangat disarankan untuk menggunakan **Linux** atau **Docker** demi stabilitas jangka panjang.

{{% notice note %}}
Kebijakan keamanan sistem operasi Windows terkadang membatasi koneksi jaringan. Jika panduan ini tidak berjalan lancar atau koneksi client sering terputus, kami menyarankan migrasi ke server Linux.
{{% /notice %}}

{{% notice note %}}
Versi aplikasi GUI (`RustDeskServer.setup.exe`) sudah tidak diperbarui lagi dan tidak disarankan untuk digunakan.
{{% /notice %}}

## Kapan sebaiknya menggunakan panduan ini?

Gunakan panduan ini hanya jika komputer server Anda memang harus menggunakan sistem operasi Windows. Untuk instalasi baru, Linux atau Docker jauh lebih mudah diotomatisasi dan dipelihara.

## Ringkasan cepat instalasi Windows

- Anggap metode ini sebagai jalur lama (*legacy*), bukan metode deployment utama.
- Pasang Microsoft Visual C++ Redistributable sebelum memulai.
- Installer GUI lama sudah tidak dirawat lagi.
- Jika Anda membutuhkan deployment yang stabil untuk jangka panjang, beralihlah ke Linux atau Docker.
- Jika tetap menggunakan Windows, rencanakan bagaimana Anda akan menjalankan service dan mengatur reverse proxy untuk web console.

## Instalasi

Paket Microsoft Visual C++ Redistributable diperlukan untuk menjalankan RustDesk di Windows. Anda dapat mengunduhnya [di sini](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

1. Dapatkan lisensi Anda di [https://rustdesk.com/pricing.html](https://rustdesk.com/pricing.html), kunjungi halaman [Lisensi](/docs/id/self-host/rustdesk-server-pro/license/) untuk detail selengkapnya.
2. Unduh file installer Windows dari [GitHub](https://github.com/rustdesk/rustdesk-server-pro/releases/latest).
3. Ekstrak arsip file installer Windows tersebut.
4. Jalankan installer dan ikuti langkah di layar, atau pasang secara manual sebagai service menggunakan [PM2 atau NSSM](/docs/id/self-host/rustdesk-server-oss/windows/).
5. Setelah selesai, buka aplikasi RustDesk Server.
6. Ikuti petunjuk yang memandu Anda selama proses instalasi.
7. Klik **Services** lalu klik **Start**.
8. Setelah instalasi selesai, buka browser ke `http://<ip-server>:21114`.
9. Login dengan username `admin` dan password `test1234`.
10. Masukkan kode lisensi yang telah Anda beli pada langkah 1.

## Menggunakan IIS sebagai Reverse Proxy

Pastikan fitur `Dynamic Content Compression` sudah terpasang (fitur IIS ini dapat dipasang melalui Server Roles).
1. Buka IIS Manager (atau instal terlebih dahulu jika belum ada).
2. Buat website baru untuk RustDesk dengan binding port (disarankan port 443) beserta sertifikat SSL yang sesuai. Pengaturan direktori dasar (*Basic settings*) sebaiknya diarahkan ke folder kosong. (Jika menggunakan situs default, pastikan tidak ada file lain di dalam folder tersebut).
3. Pada IIS, pasang modul [Application Request Routing (ARR)](https://www.iis.net/downloads/microsoft/application-request-routing) dan [URL Rewrite](https://learn.microsoft.com/en-us/iis/extensions/url-rewrite-module/using-the-url-rewrite-module).

## Application Request Routing (ARR)

1. Di bawah nama host server IIS, buka menu **Application Request Routing Cache**.
2. Masuk ke **Server Proxy Settings**.
3. Centang **Enable proxy** dan semua opsi akan muncul; Anda dapat membiarkannya menggunakan nilai default.
4. Simpan pengaturan untuk lanjut ke langkah berikutnya: URL Rewrite.

## Aturan URL Rewrite

1. Buka situs RustDesk di panel kiri IIS, lalu klik dua kali pada menu **URL Rewrite**.
2. Klik **Add rules** di panel sebelah kanan.
3. Pilih aturan **Reverse Proxy**.
4. Atur alamat lokal internal (alamat port 21114):
   - Inbound Rule: alamat internal RustDesk `127.0.0.1:21114`
   - Outbound Rules: `From` adalah alamat internal RustDesk `127.0.0.1:21114` dan `To` adalah alamat domain eksternal Anda.
   *(Catatan: Jangan menyertakan http / https di depan alamat karena akan ditangani secara otomatis).*

{{% notice warning %}}
Setelah reverse proxy dikonfigurasi, tutup port TCP `21114`, `21118`, dan `21119` dari internet. Hanya reverse proxy yang memerlukannya. Ikuti [langkah-langkah ini](/docs/id/self-host/rustdesk-server-pro/faq/#close-ports), karena client harus diubah terlebih dahulu.
{{% /notice %}}

## Kompresi (Compression)

1. Nonaktifkan fitur `Dynamic Content Compression` pada level situs.

## Pemecahan Masalah (Troubleshooting)

Jika Anda menjumpai pesan kesalahan HTTP 500.52, tambahkan variabel server yang disebutkan pada artikel: [IIS acting as reverse proxy: Where the problems start](https://techcommunity.microsoft.com/t5/iis-support-blog/iis-acting-as-reverse-proxy-where-the-problems-start/ba-p/846259).

Anda mungkin juga perlu mengubah pengaturan SSL di IIS menjadi "Require SSL → Ignore".
