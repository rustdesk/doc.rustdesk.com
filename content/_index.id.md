---
title: "Dokumentasi RustDesk - Remote Desktop Open Source"
description: "Dokumentasi lengkap RustDesk - aplikasi remote desktop open source. Pelajari cara self-host, konfigurasi klien, dan deploy RustDesk di infrastruktur Anda."
keywords: ["rustdesk", "remote desktop", "open source", "self-host", "dokumentasi", "akses jarak jauh", "alternatif VNC", "alternatif teamviewer"]
type: docs
breadcrumbs: false
weight: 1
---

RustDesk adalah aplikasi open source alternatif untuk remote desktop dengan fitur lengkap, mendukung self-host, dan mengutamakan keamanan dengan konfigurasi minimal. Anda memegang kendali penuh atas data Anda tanpa perlu khawatir soal keamanan. Aplikasi Client-nya bersifat open source, dan untuk server tersedia pilihan **Professional Server** berfitur lengkap yang bisa dibeli di [website kami](https://rustdesk.com) atau **OSS Server** gratis yang berbasis pada **Professional Server**.

## Jalur RustDesk mana yang sebaiknya dipilih?

| Kebutuhan | Mulai dari sini |
| --- | --- |
| Menggunakan RustDesk sebagai pengguna atau administrator | [Client](/docs/id/client/) |
| Self-host server open source gratis | [RustDesk Server OSS](/docs/id/self-host/rustdesk-server-oss/) |
| Self-host dengan web console, SSO, dan kontrol enterprise | [RustDesk Server Pro](/docs/id/self-host/rustdesk-server-pro/) |
| Build atau package RustDesk dari source code | [Development](/docs/id/dev/) |

## Fitur
- Berjalan di Windows, macOS, Linux, iOS, Android, dan Web.
- Mendukung codec software VP8 / VP9 / AV1, serta codec hardware H264 / H265.
- Data sepenuhnya milik Anda, mudah di-self-host di infrastruktur sendiri.
- Koneksi P2P dengan enkripsi end-to-end berbasis NaCl.
- Tidak perlu hak administrator atau instalasi di Windows; hak akses bisa dinaikkan secara lokal maupun remote saat dibutuhkan.
- Kami menjaga semuanya tetap simpel dan terus menyederhanakannya sebisa mungkin.

## Repositori GitHub
- **Repositori Client Utama**: https://github.com/rustdesk/rustdesk
- **Repositori Server Open Source**: https://github.com/rustdesk/rustdesk-server
- **Repositori Server Pro**: https://github.com/rustdesk/rustdesk-server-pro
- **Repositori Dokumentasi**: https://github.com/rustdesk/doc.rustdesk.com

{{% children depth="4" showhidden="true" %}}
