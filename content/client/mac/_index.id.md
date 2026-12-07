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
- Berikan izin `Accessibility` dan `Screen Recording` untuk remote control.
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
| Accessibility | Mengizinkan RustDesk mengontrol input keyboard dan mouse |
| Screen Recording | Mengizinkan RustDesk menangkap tampilan layar lokal |
| Input Monitoring | Diperlukan pada versi macOS terbaru jika penangkapan input lokal masih gagal |

## Aktifkan izin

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
