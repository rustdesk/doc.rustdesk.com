---
title: Synology DSM 6
weight: 22
description: "Instal RustDesk Server OSS pada Synology DSM 6 dengan Docker. Ikuti alur pembuatan container, konfigurasi network host, dan penyimpanan data persisten pada sistem Synology lama."
keywords: ["rustdesk synology dsm 6", "rustdesk synology docker", "rustdesk nas dsm 6", "self-host rustdesk synology"]
---

Gunakan panduan ini untuk memasang RustDesk Server OSS pada Synology NAS yang masih menjalankan versi sistem operasi DSM 6 menggunakan paket aplikasi Docker bawaan.

> Tutorial alternatif yang dibuat oleh pihak ketiga dapat dilihat [di sini (Marius Hosting)](https://mariushosting.com/how-to-install-rustdesk-on-your-synology-nas/).

{{% notice note %}}
Mulai dari pembaruan DSM 7.2, aplikasi Docker digantikan oleh **Container Manager**. Jika NAS Anda menggunakan DSM 7.2 ke atas, silakan baca [panduan DSM 7.2](/docs/id/self-host/rustdesk-server-oss/synology/dsm-7/).
{{% /notice %}}

## Kapan sebaiknya menggunakan panduan DSM 6 ini?

Gunakan panduan ini hanya jika Synology NAS Anda masih menjalankan DSM 6 dan mengelola container melalui paket aplikasi "Docker" lama.

## Daftar periksa deployment DSM 6

- Pastikan NAS menjalankan DSM 6.
- Pasang paket aplikasi `Docker` melalui Synology Package Center.
- Buat folder di File Station untuk menyimpan database dan file kunci enkripsi RustDesk secara permanen.
- Jalankan container `hbbs` dan `hbbr` dengan mode jaringan host (*same network as Docker Host*) dan centang *auto-restart*.
- Ambil file `id_ed25519.pub` setelah container pertama kali berjalan untuk mendapatkan kunci publik (*Key*).

## Langkah 1: Pasang Paket Docker

| Buka Package Center | Cari dan Pasang Paket Docker |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/package-manager.png) | ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/docker.png) |

## Langkah 2: Unduh Image RustDesk Server

| Buka menu Registry di Docker, cari `rustdesk-server`, dan klik dua kali untuk mengunduh | Setelah selesai di tab Image, klik dua kali image untuk membuat container |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/pull-rustdesk-server.png) | ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/rustdesk-server-installed.png) |

## Langkah 3: Buat Container `hbbs` (ID Server)

Beri nama container dengan `hbbs`.
![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/hbbs.png)

Klik tombol **Advanced Settings** (*Pengaturan Lanjutan*):

- Centang **Enable auto-restart** agar service otomatis menyala jika NAS restart.
![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/auto-restart.png)

- Centang **Use the same network as Docker Host**. Mode jaringan host ini membuat performa jaringan optimal dan memudahkan deteksi IP client.
![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/host-net.png)

- Pada tab Volume, kaitkan folder lokal NAS (misalnya `/docker/rustdesk/`) ke mount path `/root`. Folder ini akan menampung database ID dan file kunci enkripsi (`id_ed25519.pub`).

| Konfigurasi Mount Volume | File yang otomatis ter-generate di folder NAS |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/mount.png) | ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/mounted-dir.png) |

- Pada tab Environment, masukkan perintah eksekusi `hbbs` pada bagian Command.
{{% notice note %}}
Sistem operasi Synology berbasis Debian, sehingga jaringan host (--net=host) bekerja dengan baik dan kita tidak perlu memetakan port secara manual dengan opsi `-p`.
{{% /notice %}}

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/hbbs-cmd.png?v3)

- Klik Apply dan selesaikan pembuatan container.

## Langkah 4: Buat Container `hbbr` (Relay Server)

Ulangi langkah yang sama seperti saat membuat container `hbbs`, tetapi:
1. Beri nama container: `hbbr`.
2. Pada bagian Command di pengaturan Environment, masukkan: `hbbr`.

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/hbbr-config.png)

## Memeriksa Status Container

Kedua container sekarang aktif di tab Container:
![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/containers.png)

| Klik dua kali container untuk memeriksa log | Pastikan mode jaringan yang digunakan adalah Host |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/log.png) | ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/network-types.png) |

## Mengambil Kunci Enkripsi Publik (Key)

Buka aplikasi **File Station** di DSM, buka folder data yang Anda kaitkan sebelumnya, lalu cari file bernama `id_ed25519.pub`. Unduh file tersebut dan buka dengan text editor (seperti Notepad). Isi teks di dalamnya adalah **Key** yang harus dimasukkan ke pengaturan client RustDesk.
