---
title: Windows Portable Elevation
weight: 49
description: "Naikkan hak akses (elevate) aplikasi portabel RustDesk di Windows agar sesi remote dapat menangani prompt UAC, Task Manager, dan jendela level administrator lainnya. Bandingkan elevasi saat startup, di sisi yang dikendalikan, dan permintaan elevasi."
keywords: ["rustdesk portable elevation", "rustdesk uac", "rustdesk hak admin windows", "rustdesk mouse task manager tidak gerak", "rustdesk request elevation"]
---

Gunakan elevasi portabel di Windows saat client portabel RustDesk membutuhkan hak akses administrator untuk menangani prompt UAC, aplikasi dengan hak admin, dan kontrol input penuh.

Program portabel Windows tidak memiliki hak akses administrator, sehingga dapat menimbulkan masalah berikut:

- Layar tidak dapat ditampilkan saat jendela UAC (User Account Control) muncul.
- Saat jendela dengan hak akses tinggi (seperti Task Manager) muncul, mouse menjadi tidak merespons.

Dengan menaikkan hak akses (elevasi), RustDesk dapat membuat proses dengan hak administrator saat startup atau selama sesi berlangsung, sehingga tetap bisa mengambil tangkapan layar dan menggerakkan mouse tanpa kendala di atas.

## Kapan Anda membutuhkan elevasi portabel?

Anda membutuhkan elevasi portabel saat client portabel RustDesk harus berinteraksi dengan antarmuka level administrator di Windows. Tanda paling umum adalah prompt UAC terblokir, layar tidak tampil saat dialog elevasi muncul, atau mouse tidak bisa mengklik jendela seperti Task Manager.

## Ringkasan cepat elevasi portabel

- Elevasi hanya diperlukan jika versi portabel harus berinteraksi dengan UI Windows level admin
- Elevasi saat startup paling cocok jika tidak ada orang di sisi perangkat yang dikendalikan
- Elevasi di sisi yang dikendalikan paling cocok jika pengguna di sana bisa mengklik `Accept and Elevate`
- Permintaan elevasi dari sisi pengendali tetap membutuhkan seseorang di sisi tujuan untuk menyetujui prompt UAC
- Menginstall aplikasi versi penuh tetap menjadi pilihan terbaik jika Anda tidak benar-benar membutuhkan mode portabel

## Elevasi saat startup

Dengan cara ini, pengguna jarak jauh tidak perlu meminta elevasi saat terhubung. Ada dua metode:

* Metode 1: Ubah nama file program portabel agar menyertakan `-qs-`, `-qs.exe`, atau `_qs.exe` (>= 1.4.6), atau berakhiran `qs.exe` (1.2.0 ~ 1.4.5). Klik kiri untuk menjalankan, lalu klik `Accept` pada jendela UAC.

* Metode 2: Klik kanan file, lalu pilih Run as administrator.

## Elevasi di sisi yang dikendalikan

Pengguna di sisi yang dikendalikan dapat langsung mengklik `Accept and Elevate` saat koneksi masuk, atau mengklik `Elevate` saat sudah terhubung.

| Saat Menghubungkan | Sudah Terhubung |
| :---: | :---: |
| ![](/docs/en/client/windows/windows-portable-elevation/images/cm_unauth.jpg) | ![](/docs/en/client/windows/windows-portable-elevation/images/cm_auth.jpg) |

## Meminta elevasi dari sisi pengendali

Setelah memilih `Request Elevation` dari menu aksi, kotak dialog berikut akan muncul. Jika Anda memilih `Ask the remote user for authentication`, Anda tidak perlu memasukkan username dan password, tetapi pengguna di komputer tujuan harus memiliki hak administrator. Jika Anda memilih `Transmit the username and password of administrator`, pengguna di komputer tujuan hanya perlu menyetujui jendela UAC. Setelah mengirim permintaan, tunggu pengguna di sisi tujuan menyetujui jendela UAC. Setelah dikonfirmasi, pesan berhasil akan muncul. Perlu diingat bahwa **kedua metode ini membutuhkan seseorang di sisi yang dikendalikan untuk menyetujui jendela UAC**. Oleh karena itu, jika tidak ada orang di sisi tujuan, jangan meminta elevasi dari sisi pengendali.

| Menu | Dialog |
| :---: | :---: |
| ![](/docs/en/client/windows/windows-portable-elevation/images/menu.png) | ![](/docs/en/client/windows/windows-portable-elevation/images/dialog.png) |
| **Menunggu** | **Berhasil** |
| ![](/docs/en/client/windows/windows-portable-elevation/images/wait.png) | ![](/docs/en/client/windows/windows-portable-elevation/images/success.png) |

## Cara Memilih

| Skenario | Metode |
| :---: | :---: |
| Tidak butuh elevasi | Install program versi penuh |
| Tidak ada pengguna di sisi yang dikendalikan | Ubah nama file<br/>*atau*<br/> Jalankan sebagai administrator |
| Ada pengguna di sisi yang dikendalikan<br/>*dan*<br/> Butuh elevasi langsung saat terhubung<br/>*dan*<br/> Koneksi diterima lewat klik | Klik `Accept and Elevate` saat menerima koneksi di sisi yang dikendalikan |
| Ada pengguna di sisi yang dikendalikan<br/>*dan*<br/> Elevasi hanya saat dibutuhkan | Klik `Elevate` di jendela manajemen koneksi pada sisi yang dikendalikan<br/>*atau*<br/> Minta elevasi dari sisi pengendali |
