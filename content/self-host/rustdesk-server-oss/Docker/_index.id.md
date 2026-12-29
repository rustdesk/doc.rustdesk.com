---
title: Docker
weight: 7
description: "Self-host RustDesk Server OSS menggunakan Docker, Docker Compose, atau Podman. Pelajari port yang dibutuhkan, catatan host networking, dan contoh konfigurasi container untuk hbbs dan hbbr."
keywords: ["rustdesk docker", "rustdesk docker compose", "server rustdesk docker", "rustdesk hbbs hbbr docker", "rustdesk podman", "self-host rustdesk docker"]
---

Gunakan panduan ini untuk memasang RustDesk Server OSS menggunakan Docker, Docker Compose, atau Podman serta membuka port yang tepat untuk layanan `hbbs` dan `hbbr`.

## Cara terbaik menjalankan RustDesk Server OSS di Docker

Bagi sebagian besar server berbasis Linux, menggunakan Docker Compose dengan parameter `network_mode: "host"` adalah pilihan termudah dan paling stabil. Konfigurasi ini menghindari kerumitan pemetaan port (*port mapping* NAT container) sehingga server dapat mendeteksi alamat IP asli dari client yang terhubung.

## Daftar periksa deployment Docker

1. Pasang Docker atau Podman di server Anda.
2. Buat folder penyimpanan data lokal yang persisten untuk `hbbs` dan `hbbr`.
3. Buka port firewall yang diperlukan untuk RustDesk.
4. Jalankan `hbbs` dan `hbbr` menggunakan Docker Compose, perintah `docker run`, atau Podman Quadlet.
5. Masukkan alamat IP / domain server pada client RustDesk dan pastikan koneksi berjalan lancar.

## Metode container mana yang sebaiknya dipilih?

| Metode | Paling cocok untuk | Alasan memilihnya |
| --- | --- | --- |
| Docker Compose | Sebagian besar server Linux | Konfigurasi tersimpan rapi dalam file, mudah dikelola dan diperbarui |
| `docker run` | Uji coba cepat | Cara tercepat menyalakan container tanpa membuat file konfigurasi |
| Podman Quadlet | Pengguna Podman + systemd | Integrasi langsung dengan manajemen service systemd di Linux modern |

> Referensi artikel lain yang sangat baik: [Building Your Own Remote Desktop Solution: RustDesk Self-Hosted on Cloud with Docker (Hetzner)](https://www.linkedin.com/pulse/building-your-own-remote-desktop-solution-rustdesk-cloud-montinaro-bv94f)

## Panduan Instalasi Menggunakan Docker

### Kebutuhan Sistem & Port Firewall
Pastikan Docker atau Podman telah terpasang di sistem operasi Anda. Jika belum, ikuti [panduan resmi instalasi Docker](https://docs.docker.com/engine/install).

Buka port-port berikut pada firewall server Anda:
- `hbbs`:
  - `21114` (TCP): Digunakan untuk web console (khusus versi Pro).
  - `21115` (TCP): Digunakan untuk pengujian tipe NAT (*NAT type test*).
  - `21116` (TCP & UDP): **Wajib dibuka untuk TCP dan UDP sekaligus.** `21116/UDP` dipakai untuk registrasi ID dan deteksi status *heartbeat*. `21116/TCP` dipakai untuk *TCP hole punching* dan sesi koneksi.
  - `21118` (TCP): Digunakan untuk koneksi client berbasis web (WebSocket).
- `hbbr`:
  - `21117` (TCP): Digunakan untuk lalu lintas data *Relay*.
  - `21119` (TCP): Digunakan untuk lalu lintas relay client berbasis web (WebSocket).

*Jika Anda tidak memerlukan akses client versi web (web browser), port `21118` dan `21119` tidak perlu dibuka.*

{{% notice warning %}}
Saat fitur WebSocket aktif (port `21118`/`21119` terbuka untuk [client web](https://rustdesk.com/web/)), `hbbs`/`hbbr` mempercayai header HTTP `X-Real-IP` / `X-Forwarded-For` untuk mengetahui alamat IP asli pengguna di balik reverse proxy ([WSS](/docs/id/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms)). Pada versi 1.1.16 dan sebelumnya, header ini tidak divalidasi oleh aplikasi, sehingga siapa pun yang bisa menghubungi port `21118`/`21119` secara langsung dapat memalsukan alamat IP.

Sejak versi 1.1.17, header tersebut hanya diterima dari proxy tepercaya, secara default dari alamat loopback, privat, link-local, dan `100.64.0.0/10`. Jika reverse proxy Anda terhubung dari alamat IP publik, tambahkan alamat itu ke `TRUSTED_PROXY_CIDRS` untuk `hbbs` dan `hbbr`, misalnya `TRUSTED_PROXY_CIDRS=local,203.0.113.7`; jika tidak, semua client di belakangnya akan terlihat dengan alamat IP proxy. Jika proxy hanya mengatur `X-Forwarded-For` (bawaan Caddy dan Apache), atur `IP_HEADER=X-Forwarded-For`. Lihat [variabel lingkungan](https://github.com/rustdesk/rustdesk-server/blob/master/docs/environment-variables.md).

Jika Anda menggunakan web client, ekspos port WebSocket **hanya** melalui reverse proxy (seperti Nginx) yang mengatur header `X-Real-IP` secara aman, dan batasi akses ke port `21118`/`21119` dengan firewall agar hanya bisa dihubungi oleh reverse proxy tersebut. Jika tidak memakai web client, biarkan port `21118` dan `21119` tertutup.
{{% /notice %}}

### Contoh Baris Perintah Docker (`docker run`)

```sh
sudo docker image pull rustdesk/rustdesk-server
sudo docker run --name hbbs -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server hbbs
sudo docker run --name hbbr -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server hbbr
```
<a name="net-host"></a>

{{% notice note %}}
Parameter `--net=host` hanya berfungsi pada **Linux**, yang membuat container dapat mendeteksi IP asli client yang masuk secara langsung (bukan IP gateway Docker 172.17.0.1).
Jika `--net=host` digunakan, opsi `-p` untuk port forwarding tidak diperlukan. Jika Anda menjalankan Docker di Windows atau macOS, jangan gunakan `sudo` dan hilangkan opsi `--net=host` (gunakan pemetaan port manual `-p 21115-21119:21115-21119 -p 21116:21116/udp`).
{{% /notice %}}

{{% notice note %}}
Untuk melihat log aktivitas kontainer saat berjalan di latar belakang (`-td`), gunakan perintah `docker logs hbbs`. Anda juga bisa menjalankannya di mode interaktif dengan `-it` jika ingin melihat log secara langsung.
{{% /notice %}}

### Contoh Docker Compose

Buat file bernama `compose.yml` (atau `docker-compose.yml`) dengan isi berikut:

```yaml
services:
  hbbs:
    container_name: hbbs
    image: rustdesk/rustdesk-server:latest
    command: hbbs
    volumes:
      - ./data:/root
    network_mode: "host"

    depends_on:
      - hbbr
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    image: rustdesk/rustdesk-server:latest
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

Jalankan container dengan perintah:
```sh
docker compose up -d
```

Jika Anda ingin memaksa semua koneksi selalu melewati server relay (misalnya `ALWAYS_USE_RELAY=Y`), Anda dapat menambahkan variabel environment di `compose.yml`:

```yaml
services:
  hbbs:
    container_name: hbbs
    image: rustdesk/rustdesk-server:latest
    environment:
      - ALWAYS_USE_RELAY=Y
    command: hbbs
    volumes:
      - ./data:/root
    network_mode: "host"

    depends_on:
      - hbbr
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    image: rustdesk/rustdesk-server:latest
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

### Contoh Podman Quadlet (systemd)

Jika Anda ingin menjalankan container Podman sebagai background service bawaan Linux systemd, buat file unit Quadlet berikut:

Untuk `hbbs` (misal `/etc/containers/systemd/hbbs.container`):
```ini
[Container]
AutoUpdate=registry
Image=rustdesk/rustdesk-server:latest
Exec=hbbs
Volume=/path/to/rustdesk-server/data:/root
Network=host

[Service]
Restart=always

[Install]
WantedBy=default.target
```

Untuk `hbbr` (misal `/etc/containers/systemd/hbbr.container`):
```ini
[Container]
AutoUpdate=registry
Image=rustdesk/rustdesk-server:latest
Exec=hbbr
Volume=/path/to/rustdesk-server/data:/root
Network=host

[Service]
Restart=always

[Install]
WantedBy=default.target
```
