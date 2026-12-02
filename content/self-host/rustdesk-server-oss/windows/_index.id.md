---
title: Windows & PM2 atau NSSM
weight: 20
description: "Jalankan RustDesk Server OSS di Windows menggunakan PM2 atau NSSM. Panduan ini menjelaskan perbandingan, langkah pembuatan service, dan perintah log untuk hbbs dan hbbr di Windows."
keywords: ["server rustdesk windows", "rustdesk pm2", "rustdesk nssm", "rustdesk hbbs windows", "rustdesk hbbr windows", "self-host rustdesk windows"]
---

Gunakan panduan ini untuk menjalankan RustDesk Server OSS di sistem operasi Windows menggunakan **PM2** atau **NSSM**, tergantung apakah Anda menginginkan setup berbasis proses pengguna biasa atau background service resmi Windows.

## Apakah sebaiknya menjalankan RustDesk Server di Windows?

Anda bisa menjalankan RustDesk Server OSS di Windows, namun sistem operasi **Linux tetap menjadi pilihan standar yang jauh lebih stabil dan aman** untuk lingkungan produksi. Menjalankan server di Windows cocok untuk tim yang sudah memiliki infrastruktur Windows Server, namun membutuhkan penanganan khusus agar service tetap stabil jangka panjang.

## Perbandingan PM2 vs NSSM

| Metode | Paling cocok untuk | Alasan memilihnya |
| --- | --- | --- |
| NSSM | Server Windows khusus (*Windows Server*) | Berjalan sebagai background service Windows resmi dan otomatis menyala saat booting tanpa perlu login user |
| PM2 | Komputer kerja harian atau penggunaan pengujian | Lebih mudah dikelola bagi yang sudah terbiasa dengan Node.js dan rutin login ke akun Windows |

## Daftar periksa self-hosting di Windows

1. Unduh file executable RustDesk Server untuk Windows dari GitHub.
2. Tentukan apakah NSSM atau PM2 yang lebih sesuai dengan kebutuhan Anda.
3. Pasang manajer proses pilihan (NSSM atau PM2).
4. Daftarkan dan jalankan kedua program: `hbbs.exe` dan `hbbr.exe`.
5. Buka port firewall Windows dan pastikan kedua proses berjalan stabil.

{{% notice note %}}
Kebijakan keamanan dan firewall Windows terkadang rumit. Jika panduan ini tidak berjalan lancar atau koneksi sering terputus, kami sangat menyarankan untuk beralih ke server Linux (Ubuntu/Debian) atau Docker.
{{% /notice %}}

{{% notice note %}}
Versi aplikasi GUI (`RustDeskServer.setup.exe`) sudah tidak diperbarui lagi dan tidak disarankan untuk digunakan.
{{% /notice %}}

## Pilihan Metode

Anda memiliki dua pilihan:
- **NSSM** (Lebih direkomendasikan untuk Server):
  - Berjalan sebagai service sistem Windows resmi.
  - Otomatis berjalan saat komputer menyala (*booting*), tanpa perlu ada pengguna yang login.
  - Berdiri sendiri (*standalone*), tanpa perlu menginstal runtime Node.js.
- **PM2** (Lebih mudah untuk komputer personal):
  - Cocok jika server dijalankan di komputer yang sama dengan komputer kerja harian Anda.
  - Memerlukan instalasi Node.js.

---

## Metode 1: Menggunakan NSSM (Sangat Direkomendasikan)

### 1. Memasang NSSM
1. Unduh paket [NSSM (Non-Sucking Service Manager)](https://github.com/dkxce/NSSM/releases/download/v2.25/NSSM_v2.25.zip) dan ekstrak arsipnya.
2. Pilih folder arsitektur yang sesuai (biasanya `win64`).
3. Buat folder baru di `C:\Program Files\NSSM` dan salin file `nssm.exe` ke dalam folder tersebut.
4. Buka Command Prompt (CMD) sebagai Administrator dan ketik `nssm`. Jika halaman bantuan NSSM muncul, berarti instalasi berhasil.

### 2. Memasang dan Menjalankan hbbs & hbbr
1. Unduh file rilis Windows [RustDesk Server](https://github.com/rustdesk/rustdesk-server/releases) (pilih paket `rustdesk-server-windows-x86_64.zip`).
2. Ekstrak file tersebut ke folder tetap, misalnya `C:\Program Files\RustDesk Server\`.
3. Buka **Command Prompt sebagai Administrator**, lalu jalankan perintah berikut untuk mendaftarkan service:

```cmd
nssm install "RustDesk hbbs service" "C:\Program Files\RustDesk Server\hbbs.exe"
nssm install "RustDesk hbbr service" "C:\Program Files\RustDesk Server\hbbr.exe"
```

**Catatan:**
- Anda dapat mengubah nama service `RustDesk hbbs service` sesuai keinginan Anda.
- Anda dapat mengubah nama service `RustDesk hbbr service` sesuai keinginan Anda.
- Ubah `C:\Program Files\RustDesk Server\hbbs.exe` sesuai path folder tempat Anda mengekstrak file RustDesk.
- Ubah `C:\Program Files\RustDesk Server\hbbr.exe` sesuai path folder tempat Anda mengekstrak file RustDesk.

**Template perintah:**
```cmd
nssm install <Nama_Service_hbbs> <Path_Binary_hbbs> <Argumen_hbbs>
nssm install <Nama_Service_hbbr> <Path_Binary_hbbr> <Argumen_hbbr>
```

4. Jalankan kedua service tersebut:

```cmd
nssm start "RustDesk hbbs service"
nssm start "RustDesk hbbr service"
```

**Selesai!**
(Metode di atas telah diuji dan berjalan stabil di Windows Server Core 2022 Standard).

---

## atau

## Metode 2: Menggunakan PM2

### 1. Pasang Node.js
Unduh dan pasang [Node.js](https://nodejs.org/) di komputer Windows Anda.

### 2. Pasang PM2
Buka Command Prompt (CMD) dan jalankan perintah berikut satu per satu:

```cmd
npm install -g pm2
npm install pm2-windows-startup -g
pm2-startup install
```

### 3. Jalankan hbbs dan hbbr
Ekstrak folder RustDesk Server ke drive `C:\`, misalnya di `C:\rustdesk-server-windows-x64\`. Jalankan perintah berikut:

```cmd
cd C:\rustdesk-server-windows-x64
pm2 start hbbs.exe
pm2 start hbbr.exe
pm2 save
```

### 4. Melihat Log Aktivitas
Untuk memantau aktivitas server, gunakan perintah:

```cmd
pm2 log hbbr
pm2 log hbbs
```

## Tutorial Alternatif
Panduan mendalam lainnya dari komunitas: [Setting up self-hosted RustDesk server on Windows (Pedja Supurovic)](https://pedja.supurovic.net/setting-up-self-hosted-rustdesk-server-on-windows/?lang=lat).
