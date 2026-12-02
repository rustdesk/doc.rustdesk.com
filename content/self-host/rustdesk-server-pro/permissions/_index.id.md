---
title: Kontrol Akses
weight: 17
description: "Atur kontrol akses perangkat di RustDesk Server Pro dengan menugaskan perangkat ke user atau grup serta menentukan siapa yang boleh meremote komputer target."
keywords: ["rustdesk access control", "izin perangkat rustdesk", "akses grup rustdesk", "kontrol akses rustdesk pro", "penugasan perangkat rustdesk"]
---

Gunakan **Kontrol Akses (*Access Control*)** di RustDesk Server Pro untuk menentukan pengguna atau grup mana saja yang diizinkan menghubungi dan meremote perangkat komputer tertentu.

## Apa itu Kontrol Akses di RustDesk Server Pro?

Kontrol Akses mengatur hak **kelayakan koneksi**: apakah teknisi A diperbolehkan meremote komputer B atau tidak. Ini berbeda dengan [Peran Kontrol (*Control Role*)](/docs/id/self-host/rustdesk-server-pro/control-role/) yang mengatur apa saja yang boleh dilakukan teknisi *setelah* berhasil terhubung (seperti transfer file atau clipboard).

## Ringkasan penting

- Menentukan siapa yang boleh terhubung ke komputer tertentu.
- Bekerja melalui penugasan perangkat ke pengguna, pengelompokan perangkat (*Device Groups*), dan aturan akses antar-grup (*cross-group*).
- Komputer dapat ditugaskan ke satu pengguna pemilik, satu grup perangkat, atau keduanya.
- Akun pengguna atau komputer yang berstatus `Disable` tidak akan bisa diakses sama sekali.
- Izin grup pengguna dan grup perangkat bersifat kumulatif: akses diizinkan jika salah satu aturan memperbolehkannya.

## Apa yang sebaiknya dikonfigurasikan terlebih dahulu?

1. Tentukan bagaimana perangkat akan ditugaskan: langsung ke pengguna, ke grup perangkat, atau keduanya.
2. Atur aturan akses antar-grup untuk grup pengguna jika pengguna harus dapat mengakses komputer di luar grup mereka sendiri.
3. Tambahkan aturan grup perangkat jika manajemen akses berbasis grup dirasa lebih mudah dibanding penugasan per pengguna.

## Izin Akses Perangkat

Perangkat dapat ditugaskan ke satu pengguna, satu grup perangkat, atau keduanya sekaligus.

Ketika perangkat ditugaskan ke pengguna, perangkat tersebut dapat diakses oleh pengguna itu sendiri, sesama grup pengguna, atau melalui aturan akses antar-grup pengguna yang sesuai.

Ketika perangkat ditugaskan ke grup perangkat, perangkat tersebut dapat diakses melalui aturan akses lintas grup pengguna-ke-perangkat yang sesuai.

Terdapat tiga cara untuk menugaskan perangkat ke pengguna:
- Melalui halaman perangkat (**Devices**) di web console.
- Login ke akun pengguna yang bersangkutan langsung di aplikasi client.
- Menggunakan parameter baris perintah `--assign`.

Terdapat dua cara untuk menugaskan perangkat ke grup perangkat:
- Melalui halaman perangkat (**Devices**) di web console.
- Menggunakan parameter baris perintah `--assign`.

Dua kondisi berikut akan mencegah perangkat agar tidak dapat diakses:
- Menyetel status perangkat menjadi `disable` di halaman Devices web console.
- Menyetel status pengguna pemilik menjadi `disable` di halaman Users web console.

## Pengaturan Akses Antar-Grup Pengguna (Cross-Group)

Buka menu **Groups** di web console, lalu klik **Edit** pada salah satu grup untuk mengatur wewenang akses:

- **Can access to** (Dapat mengakses ke): Grup mana saja yang boleh diremote oleh anggota grup ini.
- **Can be accessed from** (Dapat diakses oleh): Siapa saja yang diizinkan meremote komputer milik anggota grup ini.

Perubahan aturan akses antar-grup berlaku seketika (*real-time*).

{{% notice note %}}
Pengguna dan grup yang ditetapkan pada sisi pengendali ditentukan oleh pengguna yang sedang login di client, bukan pengguna yang ditugaskan melalui web console. Hal ini dirancang demikian karena beberapa platform pengendali tidak memiliki ID perangkat tetap, seperti client iOS dan client web.
{{% /notice %}}

![](/docs/en/self-host/rustdesk-server-pro/permissions/images/crossgrp.png)

## Pengaturan Akses Berbasis Grup Perangkat (Device Groups)

Grup Perangkat mempermudah pengelolaan komputer yang tidak dimiliki oleh orang tertentu (misalnya server ruang server, mesin kasir POS, atau display digital):
1. Satu komputer hanya bisa dimasukkan ke satu grup perangkat.
2. Anda dapat memberikan izin akses kepada pengguna perorangan atau seluruh grup pengguna untuk meremote grup perangkat tersebut.
3. Izin ini bersifat kumulatif dengan izin grup pengguna.

{{% notice note %}}
Fitur Grup Perangkat (*Device Group*) memerlukan RustDesk client versi 1.3.8+ dan Server Pro versi 1.5.0+.
{{% /notice %}}
