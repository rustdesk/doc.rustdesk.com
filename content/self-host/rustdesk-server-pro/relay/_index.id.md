---
title: Konfigurasi Server Relay
weight: 21
description: "Tambahkan server relay (hbbr) ekstra ke RustDesk Server Pro dan manfaatkan geolokasi MaxMind untuk merutekan koneksi remote melalui server relay terdekat."
keywords: ["rustdesk relay server", "rustdesk hbbr", "rustdesk geolokasi relay", "relay tambahan rustdesk", "rustdesk server pro relay"]
---

Gunakan panduan ini untuk menambahkan server relay tambahan ke RustDesk Server Pro dan meningkatkan performa regional dengan perutean berbasis geolokasi.

## Kapan Anda membutuhkan server relay tambahan?

Anda membutuhkan server relay tambahan ketika pengguna terhubung lintas wilayah dan hole punching langsung tidak selalu berhasil. Node `hbbr` tambahan memungkinkan RustDesk merutekan trafik relay melalui wilayah yang lebih dekat, sehingga latensi berkurang dan kualitas sesi meningkat saat relay memang dibutuhkan.

## Daftar periksa setup relay

1. Deploy server relay `hbbr` tambahan di wilayah target.
2. Atur variabel environment `KEY` pada `hbbr` dengan public key dari `id_ed25519.pub`, atau salin file `id_ed25519` dan `id_ed25519.pub` ke server relay.
3. Buka port TCP `21117`. Buka `21119` hanya untuk client WebSocket yang terhubung tanpa reverse proxy.
4. Tambahkan hostname atau alamat IP relay baru di web console RustDesk Pro.
5. Pasang database MaxMind GeoLite2 City di `hbbs`.
6. Muat ulang pengaturan geo dan pastikan relay baru muncul di log.

## Cara memasang server relay tambahan dengan Docker

{{% notice note %}}
[Instalasi sederhana](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/installscript/) sudah membuat server relay (proses `hbbr`) secara implisit di mesin yang sama, Anda tidak perlu menentukan relay server secara eksplisit.

Jika ingin membuat server relay tambahan secara eksplisit di mesin lain, jalankan `hbbr` dengan mengikuti [instalasi OSS](https://rustdesk.com/docs/en/self-host/rustdesk-server-oss/install/). Anda dapat menemukan `hbbr` di `rustdesk-server-linux-amd64.tar.gz`, `rustdesk-server-hbbr_<version>-<arch>.deb`, `rustdesk-server-windows-x86_64.tar.gz`, atau di `docker` (`sudo docker run ... rustdesk/rustdesk-server-pro hbbr`).

`hbbr` tidak memerlukan lisensi dan sama dengan versi open source.
{{% /notice %}}

Anda dapat menjalankan beberapa server relay di berbagai belahan dunia dan memanfaatkan Geolokasi otomatis agar koneksi memakai server relay terdekat, sehingga pengalaman remote lebih cepat. `hbbs` otomatis memeriksa status server relay tersebut setiap beberapa detik dan hanya memilih relay yang sedang online.

{{% notice note %}}
Masalah yang diketahui: https://github.com/rustdesk/rustdesk/discussions/7934
{{% /notice %}}

> Atur variabel environment `KEY` pada `hbbr` dengan public key di `id_ed25519.pub`, atau salin `id_ed25519` dan `id_ed25519.pub` ke server relay.

### Docker Compose

Server relay tambahan hanya membutuhkan `hbbr`; `hbbs` dan `depends_on` tidak diperlukan. Pilih salah satu cara konfigurasi kunci berikut:

- Pertahankan bagian `environment` dan isi `KEY` dengan isi file `id_ed25519.pub`, seperti contoh di bawah.
- Hapus seluruh bagian `environment` lalu taruh file `id_ed25519` dan `id_ed25519.pub` di folder `./data`.

Buat file `compose.yml` dengan isi berikut.

```yaml
services:
  hbbr:
    container_name: hbbr
    image: docker.io/rustdesk/rustdesk-server-pro:latest
    environment:
      KEY: "<PUBLIC_KEY>"
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

### Docker

#### Atur kunci dengan environment variable

Isi `KEY` dengan isi file `id_ed25519.pub`.

```bash
# sudo docker run --name hbbr -e KEY="<PUBLIC_KEY>" -td --net=host rustdesk/rustdesk-server-pro hbbr
```

#### Gunakan file kunci

Contoh Docker di bawah memakai metode file kunci.

1 - Jika docker sudah terpasang, sambungkan ke server via SSH dan buat volume untuk hbbr.

```
# docker volume create hbbr
```

Volume hbbr berada di `/var/lib/docker/volumes/hbbr/_data`.

2 - Salin pasangan private key ke lokasi volume, dalam contoh ini memakai SCP untuk menyalin file.

Sintaks perintah adalah `scp <path/filename> username@server:</destination/path>`.

```
# scp id_ed25519 root@100.100.100.100:/var/lib/docker/volumes/hbbr/_data
# scp id_ed25519.pub root@100.100.100.100:/var/lib/docker/volumes/hbbr/_data
```

3 - Deploy container hbbr memakai volume yang baru dibuat. Volume ini berisi pasangan private key yang dibutuhkan untuk menjalankan relay server privat Anda.

```
# sudo docker run --name hbbr -v hbbr:/root -td --net=host rustdesk/rustdesk-server-pro hbbr
```

Image `rustdesk/rustdesk-server` masih menerima `-k <KEY>`. Untuk memakai file kunci yang di-mount, jalankan dengan `-k _`:

```bash
# sudo docker run --name hbbr -v hbbr:/root -td --net=host rustdesk/rustdesk-server hbbr -k _
```

Di sini, `_` adalah nilai khusus, bukan kunci itu sendiri. Nilai ini memerintahkan `hbbr` untuk memuat atau membuat `id_ed25519`, menurunkan public key-nya, dan memakai kunci tersebut untuk memvalidasi permintaan relay. RustDesk Server Pro versi sebelum 1.8.6 juga menerima `-k _` untuk memuat `id_ed25519`.

Mulai RustDesk Server Pro 1.8.6, opsi `-k` untuk `hbbr` sudah deprecated dan diabaikan. Jika `KEY` tidak diisi, `hbbr` menurunkan public key dari `id_ed25519`, atau membacanya dari `id_ed25519.pub` jika file private key tidak ada. Jika kedua file tidak ada, `hbbr` berjalan dalam mode relay publik.

4 - Periksa log berjalan untuk memastikan hbbr berjalan memakai pasangan kunci Anda.

```
# docker logs hbbr

INFO [src/common.rs:121] **Private key comes from id_ed25519**
NFO [src/relay_server.rs:581] Key: XXXXXXXXXXXXXXXXXXXXX
INFO [src/relay_server.rs:60] #blacklist(blacklist.txt): 0
INFO [src/relay_server.rs:75] #blocklist(blocklist.txt): 0
INFO [src/relay_server.rs:81] Listening on tcp :21117
```

Tergantung OS, Anda mungkin ingin memblokir/mengizinkan IP memakai firewall.

Dalam contoh ini, memakai Ubuntu, kita ingin mengizinkan semua koneksi TCP ke port 21117. Port 21119 hanya diperlukan untuk client WebSocket yang terhubung tanpa reverse proxy.

```
# sudo ufw allow proto tcp from any to any port 21117
```

**Aktifkan firewall**
```
# sudo ufw enable
```

**Periksa status**
```
# ufw status

Status: active

To                         Action      From
--                         ------      ----
21117/tcp                  ALLOW       Anywhere
21117/tcp (v6)             ALLOW       Anywhere (v6)
```

## Cara mengonfigurasi geolokasi di web console

### Mendaftar dan mengunduh file database GeoLite2 City

Untuk memakai geolokasi, hbbs membutuhkan akses ke database MaxMind GeoLite2 City. Database ini gratis, Anda bisa mendaftar untuk mengunduh file dan mendapatkan API key.

Mulailah dengan membuat akun (jika belum punya) di [website](https://www.maxmind.com/en/account/login).
Buka `Download Databases` dan unduh GeoLite2 City, pilih file gzip, lalu ekstrak untuk mendapatkan file `mmdb`.

<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/e14318fb-ec52-463c-af77-d08c9479c1b5">

Jika RustDesk Pro dipasang memakai skrip instalasi di mesin Linux, file `mmdb` perlu dipindahkan ke `/var/lib/rustdesk-server/`.

Untuk instalasi Docker, file tersebut harus berada di volume yang Anda mapping saat deploy container yang terhubung ke `/root`.

### Mendapatkan API key untuk mengotomatiskan proses - server Linux

Anda perlu memperbarui file ini secara berkala dan bisa memakai cronjob untuk itu. Anda membutuhkan API key untuk mengakses tautan unduhan yang gratis.

Buka `Manage License Keys` dan buat license key baru. <br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/632aeb33-4f5d-4a31-9010-38e01c22d3c9">
<br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/3e178174-5fbf-46b7-a335-01f77125dfad">

Anda dapat mengotomatiskan [proses unduhan](https://dev.maxmind.com/geoip/updating-databases) dengan beberapa cara, salah satunya menambahkan perintah berikut ke crontab dengan mengganti {Your Access Key} memakai API key dari langkah sebelumnya.

```
/usr/bin/curl -L --silent 'https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-City&license_key={Your Access Key}&suffix=tar.gz' | /bin/tar -C '/var/lib/rustdesk-server/' -xvz --keep-newer-files --strip-components=1 --wildcards '*GeoLite2-City.mmdb'
```

### Mengubah pengaturan di Web Console RustDesk Pro

Tambahkan alamat IP atau nama DNS server relay Anda (DNS didukung sejak versi 1.1.11) ke `Relay Servers`. **Port tidak diperlukan, port `21117` dipakai secara eksplisit.** <br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/c4452ba4-5e1d-437a-ae1d-fc0070bfa26c">

Tambahkan Geo Override dengan memasukkan alamat IP server dan koordinat lokasi server tersebut. <br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/41c558e3-423b-4296-90d3-cb0769f4a369">

Klik `Reload Geo`, daftar Anda akan tampak seperti ini. <br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/5a0d39a9-4fec-46b4-a7a2-7ed38b6baeb7">

Untuk memastikan hasilnya, periksa log hbbs saat mengklik `Reload Geo`, Anda akan melihat pesan yang menampilkan alamat IP server relay beserta koordinatnya.

> Jika menjalankan RustDesk Pro di mesin Linux, gunakan perintah `RUST_LOG=debug ./hbbs` untuk melihat log. Jika berjalan di container Docker, gunakan `docker logs hbbs`.

```text
RUST_LOG=debug ./hbbs

INFO [src/common.rs:130] GEOIP_FILE: ./GeoLite2-City.mmdb
INFO [src/common.rs:159] override 1xx.xxx.xxx.x7: -1.xx 5x.xxx
[src/common.rs:159] override 1xx.xxx.xxx.xx8: -3.xxx 5x.xxxx
[src/common.rs:159] override 7xx.xxx.xxxx.xx1: 6.xxx 5x.xxxx
GEOIP_FILE loaded, #overrides 3
INFO [src/common.rs:119] relay-servers=["1xx.xxx.xxx.x7", "1xx.xxx.xxx.xx8", "7xx.xxx.xxx.xx1"]
NFO [src/rendezvous_server.rs:1467] parsed relay servers: [("1xx.xxxx.xxx.xx7", Some((-1x, xxx))), ("1xx.xxx.xxx.xx8", Some((-3x, xxx))), ("7xx.xxx.xxx.xx1", Some((6x, xxx)))]
```

Anda juga dapat memastikan permintaan relay langsung di instance hbbr Anda, cukup dengan memeriksa log container.

```text
# docker logs hbbr

INFO [src/relay_server.rs:436] Relayrequest 0593e64e-4fe8-4a59-a94f-b3420ab043eb from [::ffff:100.100.123.233]:52038 got paired
INFO [src/relay_server.rs:442] Both are raw
```
