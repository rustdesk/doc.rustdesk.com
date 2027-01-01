---
title: Mac
description: "Install RustDesk di macOS dan atur izin yang diperlukan untuk remote control. Pelajari cara mengizinkan aplikasi, mengaktifkan Accessibility, dan memberikan akses Screen Recording."
keywords: ["rustdesk mac", "rustdesk macos", "install rustdesk mac", "izin screen recording rustdesk", "izin accessibility rustdesk", "rustdesk mac remote control"]
weight: 3
---

Gunakan panduan macOS ini untuk menginstall RustDesk, mengizinkan aplikasi agar berjalan, dan memberikan izin yang diperlukan untuk tangkapan layar serta kontrol input.

## Apa yang dibutuhkan RustDesk di macOS?

RustDesk di macOS membutuhkan lebih dari sekadar instalasi aplikasi. Untuk mengendalikan Mac lain dengan benar, Anda biasanya perlu memindahkan aplikasi ke `Applications`, mengizinkannya berjalan, lalu memberikan izin `Accessibility`, `Screen Recording`, dan dalam beberapa kasus `Input Monitoring`.

## Ringkasan cepat macOS

- Install RustDesk dari file `.dmg` ke folder `Applications`.
- Izinkan aplikasi di pengaturan keamanan macOS jika diblokir oleh Gatekeeper.
- Berikan izin `Accessibility` (disebut "Pengabaian Perlindungan Sistem & App" di macOS 27.3 dan yang lebih baru) dan `Screen Recording` ("Rekaman Layar & Audio Sistem" di macOS 15 dan yang lebih baru) untuk remote control.
- Berikan izin `Input Monitoring` jika input keyboard atau mouse masih belum berfungsi.
- Reboot jika reset izin tidak langsung berlaku.

## Instalasi

Buka file `.dmg` dan seret `RustDesk` ke `Applications` seperti di bawah ini.

![](/docs/en/client/mac/images/dmg.png)

Pastikan Anda sudah menutup semua RustDesk yang sedang berjalan. Pastikan juga Anda keluar dari layanan RustDesk yang tampil di tray.

![](/docs/en/client/mac/images/tray.png)

## Izinkan RustDesk berjalan

| Buka kunci untuk mengubah | Klik `App Store and identified developers` |
| --- | --- |
| ![](/docs/en/client/mac/images/allow2.png) | ![](/docs/en/client/mac/images/allow.png) |

## Izin macOS mana yang penting?

| Izin | Fungsinya |
| --- | --- |
| Accessibility | Mengizinkan RustDesk mengontrol input keyboard dan mouse. Berganti nama menjadi "Kontrol Perangkat dan Akses Data" di macOS 27.0-27.2 dan digantikan oleh "Pengabaian Perlindungan Sistem & App" di macOS 27.3 dan yang lebih baru |
| Screen Recording | Mengizinkan RustDesk menangkap tampilan layar lokal. Disebut "Rekaman Layar & Audio Sistem" di macOS 15 dan yang lebih baru |
| Input Monitoring | Diperlukan pada versi macOS terbaru jika penangkapan input lokal masih gagal |

## Aktifkan izin

### macOS 27.3 dan yang lebih baru

Di macOS 27.3, `Accessibility` (Aksesibilitas) dipecah dan aplikasi umum tidak dapat lagi ditambahkan di sana. Sebagai gantinya, berikan izin kontrol ke RustDesk seperti ini:

1. Buka Pengaturan Sistem -> Privasi & Keamanan -> Pengabaian Perlindungan Sistem & App (`System & App Protection Override`).
2. Klik + lalu pilih RustDesk.
3. Saat ditanya aplikasi mana yang boleh dikontrol RustDesk, pilih "Lewati Perlindungan Sistem" (`Override System Protections`) dan konfirmasi semua permintaan (Izinkan).
4. Aktifkan "Rekaman Layar & Audio Sistem" untuk RustDesk.
5. Keluar dari RustDesk, lalu buka kembali.

"Pengawasan Input" (`Input Monitoring`) hanya diperlukan jika kontrol keyboard/mouse masih belum berfungsi.
### macOS 27.2 dan versi sebelumnya


Di macOS 27.0-27.2 pengaturan yang sama disebut "Kontrol Perangkat dan Akses Data"; di macOS 26 dan yang lebih lama namanya `Accessibility` (Aksesibilitas), seperti dijelaskan di bawah.

{{% notice note %}}
Karena perubahan kebijakan keamanan macOS, API kami yang menangkap input di sisi lokal tidak lagi berfungsi. Anda harus mengaktifkan izin "Input Monitoring" di sisi Mac lokal.
Silakan ikuti panduan ini:
[https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923](https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923).

Pada versi 1.2.4, Anda dapat mencoba `Input source 2` yang bisa dilihat dengan mengklik ikon keyboard di toolbar.
{{% /notice %}}

Untuk menangkap layar, Anda perlu memberikan izin **Accessibility** dan **Screen Recording** ke RustDesk. RustDesk akan mengarahkan Anda ke jendela pengaturan.

| Jendela RustDesk | Jendela Pengaturan |
| --- | --- |
| ![](/docs/en/client/mac/images/acc.png) | ![](/docs/en/client/mac/images/acc3.png?v2) |

Jika Anda sudah mengaktifkannya di jendela pengaturan tetapi RustDesk masih menampilkan peringatan, hapus `RustDesk` dari jendela pengaturan menggunakan tombol `-`, lalu klik tombol `+` dan pilih `RustDesk` di `Applications`.

{{% notice note %}}
[https://github.com/rustdesk/rustdesk/issues/3261](https://github.com/rustdesk/rustdesk/issues/3261) <br>
Upaya lain yang tidak membantu: <br>
`tccutil reset ScreenCapture com.carriez.RustDesk` <br>
`tccutil reset Accessibility com.carriez.RustDesk` <br>
Reboot tetap diperlukan.
{{% /notice %}}

| Tombol `-` dan `+` | Pilih `RustDesk` |
| --- | --- |
| ![](/docs/en/client/mac/images/acc2.png) | ![](/docs/en/client/mac/images/add.png?v2) |

Ulangi langkah di atas untuk izin **Screen Recording**.

![](/docs/en/client/mac/images/screen.png?v2)
