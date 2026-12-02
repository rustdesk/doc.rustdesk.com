---
title: Konfigurasi Client
description: "Konfigurasi client RustDesk untuk server self-hosted. Panduan lengkap mencakup custom client generator (Pro), pengaturan manual, impor/ekspor konfigurasi, dan strategi deployment perusahaan."
keywords: ["konfigurasi client rustdesk", "custom client generator", "rustdesk branded client", "rustdesk white label", "deployment rustdesk perusahaan", "setup client rustdesk", "aplikasi rustdesk kustom", "client rustdesk pro", "manajemen konfigurasi rustdesk", "branding perusahaan rustdesk"]
weight: 300
pre: "<b>2.3. </b>"
---

## Cara terbaik mengonfigurasi client RustDesk untuk server self-host

Metode konfigurasi terbaik bergantung pada jumlah perangkat yang Anda kelola dan apakah Anda menggunakan RustDesk Server Pro. Untuk deployment versi Pro, fitur **Custom Client Generator** biasanya merupakan pilihan terbaik karena pengaturan server dan identitas visual (*branding*) sudah langsung tertanam di dalam installer. Untuk instalasi skala kecil atau versi OSS (open-source), konfigurasi manual, ekspor/impor, atau skrip otomatisasi umumnya lebih cepat dan praktis.

## Metode konfigurasi client mana yang sebaiknya dipilih?

| Metode | Paling cocok untuk | Alasan memilihnya |
| --- | --- | --- |
| Custom client generator | Tim/organisasi pengguna RustDesk Server Pro | Menghasilkan installer aplikasi yang sudah terkonfigurasi dengan alamat server Anda, logo/ikon kustom, serta tanda tangan digital (*code signing*) |
| Konfigurasi manual | Uji coba dan instalasi di beberapa komputer | Cara tercepat menghubungkan segelintir perangkat ke server *self-host* |
| Impor atau ekspor | Menyalin pengaturan yang sudah terbukti berfungsi | Memindahkan konfigurasi server yang sama dari satu komputer ke komputer lain secara instan |
| Skrip deployment | RMM, Microsoft Intune, atau instalasi massal | Menginstall RustDesk dan menerapkan konfigurasi secara otomatis pada banyak perangkat sekaligus |
| Baris perintah `--config` | Instalasi terkelola dan otomatisasi | Menerapkan string konfigurasi tanpa antarmuka grafis (non-interaktif) lewat skrip |

## Nilai konfigurasi apa saja yang dibutuhkan client?

Sebagian besar client RustDesk yang terhubung ke server *self-host* hanya membutuhkan beberapa parameter berikut:

- `ID Server`: Wajib diisi, biasanya berupa nama domain atau alamat IP dari host `hbbs` Anda.
- `Key`: Wajib diisi untuk enkripsi koneksi ke server *self-host*.
- `API Server`: Diperlukan untuk login akun dan fitur web console pada versi Pro.
- `Relay Server`: Sering kali bersifat opsional karena RustDesk dapat mendeteksinya secara otomatis dari ID Server, kecuali jika Anda ingin mengarahkannya ke server `hbbr` tertentu secara spesifik.

## 1. Custom client generator (Khusus Pro, paket Basic atau Custom)

Anda dapat membuat installer aplikasi dengan nama, logo, ikon, dan konfigurasi server sendiri, serta sudah dibubuhi tanda tangan digital (*signed*).

Saat ini platform yang didukung: Windows X64, Mac Arm64 / X64, [Linux](https://twitter.com/rustdesk/status/1788905463678951787), dan Android Arm64.

[Video demo generator client](https://twitter.com/rustdesk/status/1769171628426944539)

![](/docs/en/self-host/client-configuration/images/custom-client-qs.png)
![](/docs/en/self-host/client-configuration/images/web_console_custom_client_config.jpeg)

## 2. Konfigurasi Manual

Pada jendela utama client RustDesk, klik tombol Menu [ &#8942; ] di samping ID Anda, lalu pilih **Jaringan** (*Network*). Buka kunci pengaturan menggunakan hak akses administrator (*elevated privileges*), lalu masukkan nilai `ID`, `Relay`, `API`, dan `Key`.

Penting dicatat bahwa `Key` di sini adalah *public key* yang digunakan untuk enkripsi sesi koneksi, **bukan** kode lisensi (*license key*) pembelian paket Pro.

![](/docs/en/self-host/client-configuration/images/network-config.png)

Masukkan domain atau alamat IP `hbbs` pada kolom input **ID Server** (lakukan di sisi komputer lokal dan komputer remote yang akan dikontrol). Dua kolom lainnya dapat dikosongkan karena RustDesk akan mendeteksinya secara otomatis; Relay Server merujuk ke host `hbbr` (port 21117).

Contoh:

```nolang
hbbs.example.com
```

atau

```nolang
hbbs.example.com:21116
```

### Mengatur `Key`

Agar koneksi ke server *self-host* terenkripsi dengan aman, Anda wajib memasukkan *public key* milik server. Kunci ini otomatis digenerate saat `hbbs` pertama kali dijalankan, dan tersimpan di dalam file `id_ed25519.pub` pada direktori kerja / folder data server Anda.

Sebagai pengguna **Pro**, Anda juga dapat melihat dan menyalin `Key` ini langsung dari [web console](/docs/id/self-host/rustdesk-server-pro/console/).

![](/docs/en/self-host/rustdesk-server-pro/console/images/console-home.png?v2)

### Mengatur `API Server`

Khusus untuk pengguna **Pro**. Jika Anda berhasil login di web console namun gagal login di aplikasi client RustDesk, kemungkinan besar `API Server` belum terisi dengan benar.

Jika API Server Anda tidak berjalan pada port default `21114` (misalnya port ini belum dibuka di firewall saat migrasi dari versi open-source), tentukan alamat `API Server` secara eksplisit.
Contoh: jika API Server berjalan di balik reverse proxy dengan port HTTPS standar, isi `API Server` dengan `https://hbbs.example.com`.

Jika masih belum yakin dengan nilai `API Server`, buka halaman beranda web console Anda. Alamat `API Server` tertera di sana (pada kotak input dengan label `API:`).

## 3. Konfigurasi Menggunakan Impor atau Ekspor

1. Ikuti langkah [konfigurasi manual](#2-konfigurasi-manual) di atas pada satu perangkat hingga sukses terhubung.
2. Pada perangkat tersebut, buka menu **Pengaturan** (*Settings*) → **Jaringan** (*Network*), lalu buka kunci hak akses.
3. Klik **Ekspor Konfigurasi Server** (*Export Server Config*).
4. Tempel (*paste*) string yang tersalin ke Notepad atau editor teks.
5. Pindah ke komputer baru, lalu salin string tersebut ke *clipboard*.
6. Buka **Pengaturan** → **Jaringan** di client RustDesk komputer baru, buka kunci hak akses, lalu klik **Impor Konfigurasi Server** (*Import Server Config*).
7. Konfigurasi server akan otomatis terisi.
8. Klik **Terapkan** (*Apply*).

## 4. Konfigurasi Otomatis via Skrip

Cara paling praktis untuk mengonfigurasi banyak komputer secara otomatis adalah menggunakan skrip instalasi yang ada di panduan [Deployment Client](/docs/id/self-host/client-deployment/).

## 5. Impor Konfigurasi dari Web Console Pro via Clipboard

![](/docs/en/self-host/rustdesk-server-pro/console/images/console-home.png?v2)

Lihat detailnya di [diskusi GitHub rustdesk-server-pro](https://github.com/rustdesk/rustdesk-server-pro/discussions/372#discussioncomment-10473298).

## 6. Menggunakan Baris Perintah `--config`

```sh
rustdesk.exe --config <config-string>
```

Anda bisa mendapatkan string konfigurasi dari web console Pro (seperti terlihat pada gambar di atas) atau dari menu client RustDesk di **Pengaturan → Jaringan** (pelajari lebih lanjut di [diskusi GitHub](https://github.com/rustdesk/rustdesk/discussions/7118)).
