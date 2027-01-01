---
title: Docker
weight: 3
description: "Instal RustDesk Server Pro dengan Docker Compose menggunakan konfigurasi host networking untuk aktivasi lisensi. Panduan instalasi hbbs, hbbr, dan web console."
keywords: ["rustdesk server pro docker", "docker compose rustdesk pro", "rustdesk pro host network", "rustdesk hbbs hbbr docker", "self-host pro docker"]
---

Gunakan panduan ini untuk menginstal RustDesk Server Pro menggunakan Docker Compose dengan mode jaringan host (*host networking*) yang diperlukan untuk validasi lisensi Pro.

## Mengapa Docker Compose dengan Mode Host Direkomendasikan?

Untuk sebagian besar server Linux, Docker Compose dengan konfigurasi `network_mode: "host"` adalah setup resmi yang disarankan. Konfigurasi ini menyatukan container `hbbs` dan `hbbr` dalam satu file deklaratif yang rapi, serta memastikan sistem lisensi Pro dapat membaca alamat MAC perangkat keras host secara valid tanpa terhalang isolasi virtual Docker.

## Daftar periksa deployment Docker Pro

1. Pasang Docker di server Linux Anda.
2. Buat folder penyimpanan data lokal (misal `./data`) untuk menyimpan database SQLite, kunci enkripsi, dan log.
3. Jalankan container `hbbs` dan `hbbr` menggunakan Docker Compose.
4. Buka port firewall yang diperlukan. Port `21114` (web console dan API) hanya diperlukan tanpa reverse proxy.
5. Pasang reverse proxy SSL (Nginx) untuk HTTPS jika server dapat diakses dari internet, lalu tutup `21114`, `21118`, dan `21119` dengan [langkah-langkah ini](/docs/id/self-host/rustdesk-server-pro/faq/#close-ports).

## Metode Docker Compose (Sangat Direkomendasikan)

Pastikan Docker telah terpasang. Buat file bernama `compose.yml` (atau `docker-compose.yml`) dengan isi berikut:

```yaml
services:
  hbbs:
    container_name: hbbs
    image: docker.io/rustdesk/rustdesk-server-pro:latest
    command: hbbs
    volumes:
      - ./data:/root
    network_mode: "host"

    depends_on:
      - hbbr
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    image: docker.io/rustdesk/rustdesk-server-pro:latest
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

Jalankan container dengan perintah:
```sh
sudo docker compose up -d
```
*(atau `podman-compose up -d` jika Anda menggunakan Podman).*

Setelah container berjalan:
1. Buka browser dan akses `http://<ip-server>:21114`.
2. Login dengan akun bawaan: username `admin` dan password `test1234`.
3. Masukkan lisensi Pro Anda.

{{% notice note %}}
Panduan konfigurasi domain dan SSL: [Mengatur HTTPS untuk web console secara manual](/docs/id/self-host/rustdesk-server-pro/faq/#set-up-https-for-web-console-manually).
{{% /notice %}}

## Menjalankan dengan Perintah `docker run` Manual

Jika Anda lebih memilih perintah `docker run` langsung di terminal Linux:

```sh
sudo docker image pull rustdesk/rustdesk-server-pro
sudo docker run --name hbbs -v ./data:/root -td --net=host --restart unless-stopped docker.io/rustdesk/rustdesk-server-pro hbbs
sudo docker run --name hbbr -v ./data:/root -td --net=host --restart unless-stopped docker.io/rustdesk/rustdesk-server-pro hbbr
```

{{% notice note %}}
Contoh di atas menggunakan `sudo` dan `--net=host`. Opsi `--net=host` tidak akan berfungsi di Windows, harap hilangkan perintah tersebut. Jika Anda tidak menggunakan mode `--net=host`, silakan gunakan contoh pemetaan port di bawah ini.
{{% /notice %}}

```sh
macaddrhbbs=$(echo -n A0-62-2F; dd bs=1 count=3 if=/dev/random 2>/dev/null |hexdump -v -e '/1 "-%02X"')
sudo docker run --name hbbs -p 21114:21114 -p 21115:21115 -p 21116:21116 -p 21116:21116/udp -p 21118:21118 -v ./data:/root -td --mac-address="$macaddrhbbs" --restart unless-stopped docker.io/rustdesk/rustdesk-server-pro hbbs
sudo docker run --name hbbr -p 21117:21117 -p 21119:21119 -v ./data:/root -td --restart unless-stopped docker.io/rustdesk/rustdesk-server-pro hbbr
```

{{% notice warning %}}
Setelah reverse proxy dikonfigurasi, tutup port TCP `21114`, `21118`, dan `21119` dari internet. Hanya reverse proxy yang memerlukannya. Ikuti [langkah-langkah ini](/docs/id/self-host/rustdesk-server-pro/faq/#close-ports), karena client harus diubah terlebih dahulu.

`ufw` dan `firewalld` tidak memblokir port yang dipublikasikan Docker dengan `-p`. Jika reverse proxy berjalan di mesin yang sama dan bukan di dalam container, publikasikan hanya di localhost, misalnya `-p 127.0.0.1:21114:21114`.
{{% /notice %}}

{{% notice note %}}
Panduan [Mengatur HTTPS untuk web console secara manual](/docs/id/self-host/rustdesk-server-pro/faq/#set-up-https-for-web-console-manually).
{{% /notice %}}

> Jika Anda mengalami masalah dengan SELinux pada Fedora, silakan periksa [isu GitHub ini](https://github.com/rustdesk/rustdesk-server/issues/230).
