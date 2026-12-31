---
title: Synology DSM 7.2
weight: 20
description: "Instal RustDesk Server OSS pada Synology DSM 7.2 dengan Container Manager. Ikuti alur pembuatan Docker Compose, catatan model NAS yang didukung, dan konfigurasi port router."
keywords: ["rustdesk synology dsm 7.2", "rustdesk container manager", "rustdesk synology nas", "rustdesk synology docker", "self-host rustdesk synology"]
---

Gunakan panduan ini untuk memasang RustDesk Server OSS pada Synology DSM 7.2 menggunakan aplikasi **Container Manager**.

Mulai DSM 7.2, Synology memperbarui paket aplikasi "Docker" menjadi "Container Manager". Antarmuka baru ini menyertakan dukungan native untuk Docker Compose langsung dari GUI, sehingga proses pembuatan server menjadi jauh lebih mudah dan rapi.

## Kapan sebaiknya menggunakan panduan DSM 7.2?

Gunakan panduan ini jika Synology NAS Anda sudah menggunakan DSM versi 7.2 atau yang lebih baru. Ini adalah metode standar terbaru dari Synology dan sangat mudah dipelihara.

## Daftar periksa deployment DSM 7.2

- Pastikan model NAS Anda mendukung Container Manager.
- Pasang paket `Container Manager` dari Synology Package Center.
- Buat shared folder persisten untuk menyimpan data server RustDesk.
- Deploy container `hbbs` dan `hbbr` sekaligus dalam satu proyek Docker Compose.
- Ambil kunci publik `id_ed25519.pub` dan masukkan ke client RustDesk Anda.
- Buat aturan port forwarding pada router Anda agar server bisa diakses dari luar.

## Model yang didukung dan kebutuhan RAM

Container Manager menghadirkan dukungan untuk arsitektur ARM64 pada beberapa model NAS tingkat pemula (seperti seri J). Untuk daftar lengkap model yang kompatibel, periksa [situs resmi Synology](https://www.synology.com/en-us/dsm/packages/ContainerManager).
Sebagian besar instalasi tidak memerlukan penambahan RAM ekstra karena konsumsi memori server RustDesk sangat kecil.

## Langkah 1: Pasang Container Manager

Buka **Package Center**, cari dan instal paket **Container Manager**.

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-7/images/dsm7_install_container_manager_though_package_center.png)

## Langkah 2: Buat Folder Penyimpanan Data

Setelah Container Manager terpasang, Synology akan otomatis membuat Shared Folder bernama `docker`.

Buka aplikasi **File Station**, masuk ke folder `docker`, lalu buat folder baru bernama `rustdesk-server`. Di dalam folder tersebut, buat satu sub-folder bernama `data`.

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-7/images/dsm7_create_required_folders.png)

## Langkah 3: Buat Proyek Container (Docker Compose)

Buka aplikasi **Container Manager**, pilih menu **Project** (*Proyek*), lalu klik **Create** (*Buat*).

Isi nama project dengan `rustdesk-server`. Ubah opsi Source dari "Upload compose.yml" menjadi **Create compose.yml**, lalu tempel konfigurasi berikut:

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-7/images/dsm7_creating_project_init.png?v2)

```yaml
services:
  hbbs:
    container_name: hbbs
    image: rustdesk/rustdesk-server:latest # Ganti menjadi rustdesk/rustdesk-server-pro:latest jika ingin versi Pro
    command: hbbs
    volumes:
      - ./data:/root
    network_mode: host
    depends_on:
      - hbbr
    restart: always

  hbbr:
    container_name: hbbr
    image: rustdesk/rustdesk-server:latest # Ganti menjadi rustdesk/rustdesk-server-pro:latest jika ingin versi Pro
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: host
    restart: always

# Mode jaringan yang digunakan adalah host mode.
# Daftar port yang digunakan:
# 21114 TCP untuk web console (khusus versi Pro)
# 21115 TCP untuk pengujian NAT type
# 21116 TCP untuk TCP hole punching
# 21116 UDP untuk registrasi ID dan heartbeat
# 21117 TCP untuk relay data
```

Lewati langkah *Web portal settings* dan selesaikan wizard pembuatan project. Container akan otomatis diunduh dan dijalankan.

## Langkah 4: Pastikan Server Berjalan dan Ambil Kunci Enkripsi

Buka aplikasi **File Station**, periksa folder `docker/rustdesk-server/data/`. Anda akan melihat file `id_ed25519` dan `id_ed25519.pub`.

Unduh file `id_ed25519.pub` ke komputer Anda dan buka menggunakan Notepad atau gunakan paket **Synology Text Editor**. Teks di dalamnya adalah kunci enkripsi publik (*Key*) server Anda.

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-7/images/dsm7_viewing_public_key_though_syno_text_editor.png)

Buka aplikasi client RustDesk di komputer/HP Anda, lalu masuk ke **Pengaturan → Jaringan**. Isi kolom **ID Server** dengan alamat IP lokal NAS (atau domain publik jika sudah di-forward) dan kolom **Key** dengan kunci di atas. Kolom Relay Server tidak perlu diisi manual karena `hbbs` otomatis menginformasikannya ke client.

## Langkah 5: Atur Port Forwarding di Router

Jika Anda ingin server di NAS dapat diakses dari luar rumah/kantor melalui internet, buka halaman admin web router Anda dan buat aturan **Port Forwarding**:

Port yang perlu diteruskan ke IP lokal Synology NAS Anda:
- `21114` (TCP): Web console (khusus versi Pro), hanya tanpa reverse proxy
- `21115` (TCP): NAT type test
- `21116` (TCP & UDP): TCP hole punching, ID server, dan heartbeat
- `21117` (TCP): Relay data
