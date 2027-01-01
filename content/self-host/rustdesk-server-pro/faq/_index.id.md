---
title: FAQ
description: "Pertanyaan yang sering diajukan mengenai instalasi, konfigurasi, lisensi, troubleshooting, dan migrasi RustDesk Server Pro. Temukan solusi kendala setup, konfigurasi SSL, dan prosedur upgrade."
keywords: ["faq rustdesk server pro", "bantuan rustdesk pro", "panduan instalasi rustdesk", "troubleshooting rustdesk", "setup server rustdesk", "masalah lisensi rustdesk", "konfigurasi ssl rustdesk", "migrasi rustdesk", "dukungan rustdesk pro"]
weight: 600
---

## Ringkasan Cepat RustDesk Server Pro

Halaman FAQ ini mencakup solusi untuk kendala paling umum pada RustDesk Server Pro: instalasi baru, migrasi dari versi OSS, proses upgrade, pemindahan lisensi, masalah pengiriman email SMTP, hingga konfigurasi SSL/HTTPS dan port firewall. Jika Anda baru memulai dari awal, mulailah dari [panduan instalasi](/docs/id/self-host/rustdesk-server-pro/installscript/). Jika server Anda sudah berjalan, halaman lanjutan yang sering dibutuhkan adalah [Lisensi](/docs/id/self-host/rustdesk-server-pro/license/), [SMTP](/docs/id/self-host/rustdesk-server-pro/smtp/), dan [Deployment Client](/docs/id/self-host/client-deployment/).

{{% notice note %}}
Bantuan troubleshooting: ["connected, waiting for image"](https://rustdesk.com/blog/rustdesk-connected-waiting-for-image).
{{% /notice %}}

## Panduan Cepat untuk Tugas Umum

| Kebutuhan | Panduan Terbaik |
| --- | --- |
| Instalasi Server Pro Baru | [Panduan Instalasi](/docs/id/self-host/rustdesk-server-pro/installscript/) |
| Instalasi Pro dengan Docker | [Instalasi Docker](/docs/id/self-host/rustdesk-server-pro/installscript/docker/) |
| Migrasi dari Versi OSS ke Pro | [Migrasi dari Open Source](/docs/id/self-host/rustdesk-server-pro/installscript/#convert-from-open-source) |
| Membeli atau Memindahkan Lisensi | [Lisensi](/docs/id/self-host/rustdesk-server-pro/license/) |
| Mengatur Pengiriman Email Notifikasi | [SMTP](/docs/id/self-host/rustdesk-server-pro/smtp/) |
| Konfigurasi Login SSO / Active Directory | [OIDC](/docs/id/self-host/rustdesk-server-pro/oidc/) atau [LDAP](/docs/id/self-host/rustdesk-server-pro/ldap/) |
| Deployment Massal ke Banyak Komputer | [Deployment Client](/docs/id/self-host/client-deployment/) |

## Bagaimana cara instalasi menggunakan Skrip Otomatis?
1. Dapatkan lisensi Anda di [https://rustdesk.com/pricing.html](https://rustdesk.com/pricing.html). Kunjungi halaman [Lisensi](/docs/id/self-host/rustdesk-server-pro/license/) untuk detail selengkapnya.
2. Siapkan VPS atau VM Linux (disarankan Ubuntu / Debian).
3. Jika ingin menggunakan domain dan SSL, buat subdomain misalnya `rustdesk.domainanda.com`.
4. Buka [halaman panduan ini](/docs/id/self-host/rustdesk-server-pro/installscript/script/).
5. Salin dan tempel perintah instalasi ke terminal Linux Anda.
6. Ikuti petunjuk di layar selama proses instalasi berlangsung.
7. Setelah instalasi selesai, buka `https://rustdesk.domainanda.com` atau `http://<ip-server>:21114`.
8. Login dengan username `admin` dan password `test1234`.
9. Masukkan kode lisensi yang telah Anda beli pada langkah 1.

## Bagaimana cara migrasi dari RustDesk Server Open Source ke Pro?
1. Dapatkan lisensi Anda di [https://rustdesk.com/pricing.html](https://rustdesk.com/pricing.html).
2. Buka port TCP `80` dan `443` pada firewall server Anda jika memakai HTTPS (disarankan), atau port TCP `21114` jika tidak. Dengan HTTPS, client juga memerlukan pengaturan pada [langkah 10](#close-ports).
3. Login ke server RustDesk Anda via SSH.
4. Jika belum menggunakan domain dan ingin memakai SSL, buat subdomain misalnya `rustdesk.domainanda.com`.
5. Buka [halaman panduan konversi ini](/docs/id/self-host/rustdesk-server-pro/installscript/script/#konversi-dari-versi-open-source-oss-ke-versi-pro).
6. Salin dan tempel perintah konversi ke terminal Linux Anda.
7. Ikuti petunjuk yang memandu Anda selama proses konversi.
8. Setelah selesai, buka `https://rustdesk.domainanda.com` atau `http://<ip-server>:21114`.
9. Login dengan username `admin` dan password `test1234`.
10. Masukkan kode lisensi yang telah Anda beli pada langkah 1.

## Ada versi baru RustDesk Server Pro, bagaimana cara upgrade?
*Sangat disarankan mencadangkan file database terlebih dahulu (file sqlite3 dll):* https://github.com/rustdesk/rustdesk-server-pro/discussions/184#discussioncomment-8013375.

- ### Jika Anda menginstal menggunakan skrip (`install.sh`)
Silakan jalankan skrip [update.sh](/docs/id/self-host/rustdesk-server-pro/installscript/script/#langkah-upgrade-versi).

- ### Docker Compose
```sh
sudo docker compose down
sudo docker compose pull 
sudo docker compose up -d
```
Tindakan ini tergantung pada versi Docker Anda; pelajari diskusi lebih lanjut [di sini](https://stackoverflow.com/questions/37685581/how-to-get-docker-compose-to-use-the-latest-image-from-repository).

- ### Docker
```sh
sudo docker ps
## Anda juga bisa menggunakan <CONTAINER NAME>, misalnya `hbbs` dan `hbbr` jika mengikuti panduan kami.
sudo docker stop <CONTAINER ID>
sudo docker rm <CONTAINER ID>
sudo docker rmi <IMAGE ID>
sudo docker run ..... # jalankan perintah yang sama persis seperti saat pertama kali menginstal
```

Contoh eksekusi perintah di terminal:

```text
root@hz:~# sudo docker ps
CONTAINER ID   IMAGE                          COMMAND   CREATED          STATUS                         PORTS     NAMES
30822972c220   rustdesk/rustdesk-server-pro   "hbbr"    10 seconds ago   Restarting (1) 2 seconds ago             hbbr
0f3a6f185be3   rustdesk/rustdesk-server-pro   "hbbs"    15 seconds ago   Up 14 seconds                            hbbs
root@hz:~# sudo docker kill hbbr hbbs
hbbr
hbbs
root@hz:~# sudo docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
root@hz:~# sudo docker rm hbbr hbbs
hbbr
hbbs
root@hz:~# sudo docker rmi rustdesk/rustdesk-server-pro
Untagged: rustdesk/rustdesk-server-pro:latest
Untagged: rustdesk/rustdesk-server-pro@sha256:401b8344323addf777622d0463bd7b964dd18a01599e42e20d8b3818dae71ad2
Deleted: sha256:a3d9d43a3d1dd84b10c39fe0abf7767b18a87819ff0981443ce9e9a52604c889
Deleted: sha256:65ae79ecc0f8b1c8a21085d04af7c8d8f368dd5ad844982d4c7b3ac1f38ba33a
Deleted: sha256:9274a824aef10f2ef106d8f85fbd1905037169cf610951f63dc5109dae4b0825
Deleted: sha256:aa89ac8b57a49f49f041c01b9c0f016060e611cf282e3fda281bc6bebbabaf3f
Deleted: sha256:4af9839016f72586a46f915cae8a5ccf3380ba88a2f79532692d3b1d7020387e
Deleted: sha256:e900a7ffc2fc14fa432cc04823740dcbb78c0aa3508abbbe287ce8b274541ada
Deleted: sha256:503eeab76c11e8316a2a450ef0790d31c5af203309e9c5b44d1bf8a601e6e587
Deleted: sha256:825683356e7dbfcbaabcbf469c9aeb34d36ebeab0308170432b9553e28203116
Deleted: sha256:24a48d4af45bab05d8712fe22abec5761a7781283500e32e34bdff5798c09399
root@hz:~# sudo docker images
REPOSITORY         TAG       IMAGE ID       CREATED        SIZE
rustdesk/makepkg   latest    86a981e2e18f   2 months ago   2.23GB
root@hz:~# sudo docker run --name hbbs -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server-pro hbbs
Unable to find image 'rustdesk/rustdesk-server-pro:latest' locally
latest: Pulling from rustdesk/rustdesk-server-pro
4ce000a43472: Pull complete
1543f88421d3: Pull complete
9b209c1f5a8d: Pull complete
d717f548a400: Pull complete
1e60b98f5660: Pull complete
a86960d9bced: Pull complete
acb361c4bbf6: Pull complete
4f4fb700ef54: Pull complete
Digest: sha256:401b8344323addf777622d0463bd7b964dd18a01599e42e20d8b3818dae71ad2
Status: Downloaded newer image for rustdesk/rustdesk-server-pro:latest
0cc5387efa8d2099c0d8bc657b10ed153a6b642cd7bbcc56a6c82790a6e49b04
root@hz:~# sudo docker run --name hbbr -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server-pro hbbr
4eb9da2dc460810547f6371a1c40a9294750960ef2dbd84168079e267e8f371a
root@hz:~# sudo docker ps
CONTAINER ID   IMAGE                          COMMAND   CREATED         STATUS                                  PORTS     NAMES
4eb9da2dc460   rustdesk/rustdesk-server-pro   "hbbr"    5 seconds ago   Restarting (1) Less than a second ago             hbbr
0cc5387efa8d   rustdesk/rustdesk-server-pro   "hbbs"    8 seconds ago   Up 7 seconds                                      hbbs
root@hz:~# sudo docker images
REPOSITORY                     TAG       IMAGE ID       CREATED        SIZE
rustdesk/rustdesk-server-pro   latest    a3d9d43a3d1d   5 days ago     193MB
rustdesk/makepkg               latest    86a981e2e18f   2 months ago   2.23GB
```

Untuk detail selengkapnya, baca [panduan pembaruan image Docker](https://www.cherryservers.com/blog/how-to-update-docker-image).

## Layanan dipasang via skrip: bagaimana cara menyalakan dan mematikan service?
Layanan dikelola oleh systemd, sehingga dapat dikontrol menggunakan perintah:
`sudo systemctl stop|start|restart rustdesk-hbbs|rustdesk-hbbr`, contoh: `sudo systemctl restart rustdesk-hbbs`.

## Layanan dipasang via skrip: bagaimana cara melihat log sistem Linux?
File log tersimpan di direktori `/var/log/rustdesk-server`. Anda dapat melihatnya dengan perintah `tail /var/log/rustdesk-server/hbbs.log` atau `tail /var/log/rustdesk-server/hbbs.error`.

## Layanan dipasang via skrip: bagaimana cara memeriksa status service?
Untuk memeriksa status layanan, jalankan perintah `sudo systemctl status rustdesk-hbbs|rustdesk-hbbr`, contoh: `sudo systemctl status rustdesk-hbbs`.

## Bagaimana cara mengganti password admin?
1. Buka `https://rustdesk.domainanda.com` atau `http://<ip-server>:21114`.
2. Login dengan username `admin` dan password `test1234`.
3. Klik nama akun `admin` di pojok kanan atas.
4. Klik menu **Settings**.
5. Masukkan kata sandi baru Anda pada kolom yang disediakan dan simpan.

## Bagaimana cara memindahkan lisensi ke server baru?
Silakan ikuti panduan di [halaman Lisensi](/docs/id/self-host/rustdesk-server-pro/license/#4-faktur-pengambilan-kode-dan-migrasi-mesin-baru).

## Email tidak terkirim dari server VPS
Banyak penyedia VPS memblokir port SMTP 25 dan 465 untuk mencegah spam.

Cara mudah untuk menguji adalah menggunakan telnet. Di terminal Linux ketik `telnet mail.serveranda.com 25`. Di Windows gunakan PowerShell dengan perintah `Test-NetConnection -ComputerName mail.serveranda.com -Port 25`.

Server email Anda mungkin tidak menggunakan port 25 melainkan port 587 (STARTTLS). Pastikan Anda menggunakan port yang tepat.

## Apakah saya bisa mendistribusikan RustDesk menggunakan PowerShell atau sejenisnya?
Tentu saja, Anda dapat menemukan berbagai skrip otomatisasi deployment di [Panduan Deployment Client](/docs/id/self-host/client-deployment/).

## Bagaimana cara mengirim laporan bug (bug report)?
Silakan kirimkan melalui [GitHub Issues](https://github.com/rustdesk/rustdesk-server-pro/issues).

## Mengapa versi self-host Pro ini berbayar dan bukan open source gratis?
1. Mengembangkan RustDesk telah menjadi pekerjaan purnawaktu (*full-time job*) bagi sejumlah pengembang yang memiliki keluarga, kebutuhan hidup, dan anak yang membutuhkan nafkah.
2. Kami ingin terus hadir dan menghadirkan perkembangan besar untuk jangka panjang di tahun-tahun mendatang.
3. Versi open source (OSS) akan tetap gratis dan open source selamanya, dan kami terus mendorong kontributor untuk mengembangkan ekosistem sesuai lisensi AGPL.

## Saya tidak bisa terhubung ke perangkat di grup lain, mengapa demikian?
Hal ini sangat mudah diatur; Anda hanya perlu mengaktifkan izin akses antar-grup (*cross-group access*):
1. Buka menu Groups.
2. Klik tombol `Edit` pada grup yang bersangkutan.
3. Tentukan grup mana saja yang diizinkan untuk saling mengakses.

## Bagaimana cara mendapatkan konfigurasi client secara otomatis?
String konfigurasi dan nama file installer dibuat secara otomatis oleh web console:
1. Unduh file rilis client terbaru dari [GitHub](https://github.com/rustdesk/rustdesk/releases/latest).
2. Di halaman beranda web console, klik tombol **Windows EXE**.
3. Isi alamat host dan API (jika berbeda dari konfigurasi bawaan).
4. Klik **Submit**.
5. Scan QR Code untuk Android atau ubah nama file exe Windows sesuai nama yang dihasilkan.

## Apakah RustDesk menyediakan layanan hosting cloud untuk Server Pro?
Silakan hubungi tim penjualan resmi kami melalui email [sales@rustdesk.com](mailto:sales@rustdesk.com).

## Apakah ada video panduan setup resmi?
Ya! Kami memiliki [Kanal YouTube Resmi RustDesk](https://youtube.com/@RustDesk).

## Mengapa log koneksi atau nama perangkat tampak kosong?
Pastikan parameter **API Server** sudah diisi dengan benar di aplikasi client pada perangkat yang dikontrol: https://github.com/rustdesk/rustdesk-server-pro/issues/21#issuecomment-1637935750.

## Bagaimana cara menghapus (uninstall) RustDesk Server Pro?
Jalankan perintah berikut di terminal Linux:
```sh
sudo systemctl stop rustdesk-hbbs.service
sudo systemctl disable rustdesk-hbbs.service
sudo systemctl stop rustdesk-hbbr.service
sudo systemctl disable rustdesk-hbbr.service
sudo systemctl daemon-reload
sudo rm /etc/systemd/system/rustdesk-hbbs.service
sudo rm /etc/systemd/system/rustdesk-hbbr.service
sudo rm /usr/bin/hbbs
sudo rm /usr/bin/hbbr
sudo rm -rf /var/lib/rustdesk-server/
sudo rm -rf /var/log/rustdesk-server/
```
Jika skrip sebelumnya menginstal Nginx dan Anda ingin menghapusnya:
```sh
sudo apt remove nginx
```

## Bagaimana cara menghapus perangkat dari daftar di web console?
Nonaktifkan (*Disable*) perangkat terlebih dahulu pada menu aksi, setelah itu tombol hapus (*Delete*) akan muncul dan bisa diklik.

## Bagaimana cara memperbarui client RustDesk menggunakan PowerShell?
```powershell
$ErrorActionPreference= 'silentlycontinue'

$rdver = ((Get-ItemProperty  "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\RustDesk\").Version)

if ($rdver -eq "1.2.6")
{
    Write-Output "RustDesk $rdver sudah merupakan versi terbaru."
    Exit
}

if (!(Test-Path C:\Temp))
{
    New-Item -ItemType Directory -Force -Path C:\Temp > null
}

cd C:\Temp

Invoke-WebRequest "https://github.com/rustdesk/rustdesk/releases/download/1.2.6/rustdesk-1.2.6-x86_64.exe" -Outfile "rustdesk.exe"
Start-Process .\rustdesk.exe --silent-install -wait
```

## Pesan error `Key mismatch`
Harap konfigurasikan client Anda dengan [kunci publik (Key) yang benar](/docs/id/self-host/rustdesk-server-pro/relay/).

## Pesan error `Failed to connect to relay server`
Pastikan layanan `hbbr` sedang berjalan normal. Pelajari selengkapnya mengenai `hbbr` di [panduan instalasi OSS](/docs/id/self-host/rustdesk-server-oss/install/).

Jika server `hbbr` Anda tidak berada di mesin yang sama dengan `hbbs`, atau Anda memiliki beberapa server relay, atau tidak berjalan pada port default `21117`, Anda harus mendaftarkannya secara eksplisit ke `hbbs`. Silakan periksa [panduan relay ini](/docs/id/self-host/rustdesk-server-pro/relay/).

## Reset MFA / 2FA untuk Akun Admin
Jika Anda terkunci dan tidak bisa melakukan verifikasi 2FA untuk akun admin, pelajari solusinya di [diskusi GitHub](https://github.com/rustdesk/rustdesk/discussions/6576).

## Mengatur HTTPS untuk Web Console Secara Manual

### 1. Beli nama domain dan arahkan ke alamat IP server Anda
* Beli nama domain dari registrar seperti GoDaddy, Namecheap, Namesilo, Niagahoster, dll.
* Arahkan domain ke alamat IP server Anda melalui panel DNS registrar.

Sebagai contoh: jika Anda memiliki domain `domainanda.com` dan IP server Anda adalah `123.123.123.123`, buat subdomain `rustdesk.domainanda.com` dengan menambahkan record DNS tipe `A` yang mengarah ke `123.123.123.123`.

![](/docs/en/self-host/rustdesk-server-pro/faq/images/namesilo-dns-button.png)
![](/docs/en/self-host/rustdesk-server-pro/faq/images/namesilo-add-a-record.png)
![](/docs/en/self-host/rustdesk-server-pro/faq/images/namesilo-dns-table.png)

* Perlu waktu beberapa saat agar propagasi DNS menyebar ke seluruh dunia (bisa diperiksa via https://www.whatsmydns.net). Pada langkah-langkah berikut, ganti `YOUR_DOMAIN` dengan domain Anda, misalnya `rustdesk.domainanda.com`.

### 2. Pasang Nginx
* Debian/Ubuntu: `sudo apt-get install nginx`
* Fedora/CentOS: `sudo dnf install nginx` atau `sudo yum install nginx`
* Arch Linux: `sudo pacman -S nginx`
* openSUSE: `sudo zypper install nginx`
* Alpine: `sudo apk add --no-cache nginx`

Jalankan `nginx -h` untuk memastikan instalasi berhasil.

### 3. Pasang Certbot
* Metode 1: Jika menggunakan `snap`, jalankan `sudo snap install certbot --classic`.
* Metode 2: Menggunakan apt di Ubuntu/Debian: `sudo apt-get install python3-certbot-nginx`.
* Metode 3: Di CentOS/RHEL: `sudo yum install certbot-nginx`.

Jalankan `certbot -h` untuk memastikan Certbot terpasang dengan baik.

### 4. Konfigurasi Nginx
Terdapat dua cara penempatan file konfigurasi:
* Jika direktori `/etc/nginx/sites-available` ada, ganti `YOUR_DOMAIN` pada perintah berikut dengan domain Anda lalu jalankan:

```sh
cat > /etc/nginx/sites-available/rustdesk.conf << EOF
server {
    server_name YOUR_DOMAIN;
    location / {
        proxy_set_header        X-Real-IP       \$remote_addr;
        proxy_set_header        X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }
}
EOF
```
Lalu buat tautan symlink: `sudo ln -s /etc/nginx/sites-available/rustdesk.conf /etc/nginx/sites-enabled/rustdesk.conf`.

* Jika direktori tersebut tidak ada dan yang ada adalah `/etc/nginx/conf.d`, jalankan perintah berikut:

```sh
cat > /etc/nginx/conf.d/rustdesk.conf << EOF
server {
    server_name YOUR_DOMAIN;
    location / {
        proxy_set_header        X-Real-IP       \$remote_addr;
        proxy_set_header        X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }
}
EOF
```

### 5. Buka Port Firewall untuk Domain
Jalankan perintah berikut:
```sh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw --force enable
sudo ufw --force reload
```

### 6. Terbitkan Sertifikat SSL dengan Certbot
Ganti `$YOUR_DOMAIN` dengan domain Anda, lalu jalankan:
`sudo certbot --nginx --cert-name $YOUR_DOMAIN --key-type ecdsa --renew-by-default --no-eff-email --agree-tos --server https://acme-v02.api.letsencrypt.org/directory -d $YOUR_DOMAIN`

Jika muncul prompt `Enter email address (used for urgent renewal and security notices)`, masukkan alamat email Anda.

Terakhir, isi `rustdesk.conf` akan seperti ini:
```
server {
    server_name YOUR_DOMAIN;
    location / {
        proxy_set_header        X-Real-IP       $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/YOUR_DOMAIN/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/YOUR_DOMAIN/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = YOUR_DOMAIN) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    server_name YOUR_DOMAIN;
    listen 80;
    return 404; # managed by Certbot
}
```

Berikut beberapa error umum:

* Konsol menampilkan `Successfully deployed certificate for YOUR_DOMAIN to /etc/nginx/.../default` bukan `Successfully deployed certificate for YOUR_DOMAIN to /etc/nginx/.../rustdesk.conf`.

Penyebabnya mungkin Certbot tidak menemukan file `rustdesk.conf`, Anda dapat mencoba salah satu solusi berikut:
- Periksa hasil langkah 5, jalankan `sudo service nginx restart`.
- Salin konfigurasi server `server{...}` yang berisi `YOUR_DOMAIN` ke `rustdesk.conf`, dan ubah `location{...}` menjadi isi di bawah.

```sh
location / {
    proxy_set_header        X-Real-IP       $remote_addr;
    proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass http://127.0.0.1:21114/;
}
```

* `too many certificates (5) already issued for this exact set of domains in the last 168 hours`

Solusi: Tambahkan nama domain lain ke DNS dan ubah `YOUR_DOMAIN` menjadi domain itu, misal `rustdesk2.example.com`. Lalu ulangi langkah 1, 4, 6.

* `Error getting validation data`

Solusi: kemungkinan disebabkan firewall, silakan lihat https://rustdesk.com/docs/id/self-host/rustdesk-server-pro/faq/#firewall

Catatan: Jalankan `sudo service nginx restart` jika Anda mengubah `rustdesk.conf` secara manual.

### 7. Login ke Web Console via HTTPS
Buka `https://YOUR_DOMAIN` di browser Anda, login dengan user `admin` dan password `test1234`, lalu segera ubah password Anda.

### 8. Tambahkan Dukungan WebSocket Secure (WSS) untuk ID Server dan Relay Server agar komunikasi aman untuk semua platform.

Tambahkan blok konfigurasi berikut ke bagian `server` pertama pada file `/etc/nginx/.../rustdesk.conf`, lalu muat ulang service Nginx.
Client web dapat diakses via `https://YOUR_DOMAIN/web`. Client kustom juga dapat menggunakan WebSocket dengan menyetel `allow-websocket=Y` pada opsi lanjutan. Jika client kustom dengan WebSocket aktif dipakai, client tidak akan memakai TCP/UDP dan hanya dapat terhubung melalui relay (kecuali koneksi IP langsung). Setelah berfungsi, tutup port `21114`, `21118`, dan `21119`, lihat [langkah 10](#close-ports). Jika hanya client dengan WebSocket aktif yang dipakai, TCP `21115`-`21117` dan UDP `21116` juga dapat ditutup sehingga hanya port `443` yang terbuka, ditambah `80` untuk Certbot.

```nginx
    location /ws/id {
        proxy_pass http://127.0.0.1:21118;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }

    location /ws/relay {
        proxy_pass http://127.0.0.1:21119;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }
```

Konfigurasi lengkapnya adalah

```
server {
    server_name YOUR_DOMAIN;
    location / {
        proxy_set_header        X-Real-IP       $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }

    location /ws/id {
        proxy_pass http://127.0.0.1:21118;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }

    location /ws/relay {
        proxy_pass http://127.0.0.1:21119;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/YOUR_DOMAIN/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/YOUR_DOMAIN/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = YOUR_DOMAIN) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    server_name YOUR_DOMAIN;
    listen 80;
    return 404; # managed by Certbot
}
```

{{% notice note %}}
Jika sebelumnya Anda sudah mengatur web client dan ingin menggunakannya di semua platform, Anda wajib menyertakan parameter `proxy_read_timeout 120s;`.
{{% /notice %}}

### 9. Lewati CORS jika memakai web client publik RustDesk `https://rustdesk.com/web`

Anda perlu menambahkan baris di bawah pada bagian `location /` di file `/etc/nginx/.../rustdesk.conf` untuk melewati batasan CORS browser. Lewati langkah ini jika memakai web client milik sendiri.

```nginx
        if ($http_origin ~* (https?://(www\.)?rustdesk\.com)) {
            add_header 'Access-Control-Allow-Origin' "$http_origin" always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, PATCH, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'Origin, Content-Type, Accept, Authorization' always;
            add_header 'Access-Control-Allow-Credentials' 'true' always;
        }
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' "$http_origin" always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, PATCH, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'Origin, Content-Type, Accept, Authorization' always;
            add_header 'Access-Control-Allow-Credentials' 'true' always;
            add_header 'Content-Length' 0;
            add_header 'Content-Type' 'text/plain charset=UTF-8';
            return 204;
        }
```

### 10. Tutup port di belakang reverse proxy
<a name="close-ports"></a>

Setelah `https://YOUR_DOMAIN` berfungsi, atur dulu `Server API` ke `https://YOUR_DOMAIN` di semua client. Client tanpa pengaturan ini memakai `http://<server>:21114`. Setelah port ditutup, client tersebut tidak bisa lagi login atau mengirim informasi perangkat dan log.

Jika Anda memakai WebSocket, selesaikan juga langkah 8 dan isi ID server serta relay server dengan nama domain. Dengan alamat IP, client WebSocket terhubung langsung ke `21118` dan `21119`.

Kemudian tutup port TCP `21114`, `21118`, dan `21119` dari internet, baik di firewall server maupun di firewall vendor cloud Anda. Biarkan TCP `21115`-`21117`, `80`, `443`, dan UDP `21116` tetap terbuka.

`ufw`:

```sh
sudo ufw allow 21115:21117/tcp
sudo ufw delete allow 21114/tcp
sudo ufw delete allow 21118/tcp
sudo ufw delete allow 21119/tcp
sudo ufw delete allow 21115:21119/tcp
sudo ufw delete allow 21114:21119/tcp
```

`Could not delete non-existent rule` hanya berarti Anda tidak memiliki aturan tersebut. `sudo ufw status` tidak boleh lagi mengizinkan ketiga port ini dari `Anywhere`.

`firewalld`:

```sh
sudo firewall-cmd --permanent --remove-port=21114/tcp
sudo firewall-cmd --permanent --remove-port=21118/tcp
sudo firewall-cmd --permanent --remove-port=21119/tcp
sudo firewall-cmd --reload
```

- Jika reverse proxy berjalan di mesin lain, izinkan dulu ketiga port ini dari alamat IP mesin tersebut.
- `ufw` dan `firewalld` tidak memblokir port yang dipublikasikan Docker dengan `-p`. Jika reverse proxy berjalan di mesin yang sama dan bukan di dalam container, publikasikan hanya di localhost, misalnya `-p 127.0.0.1:21114:21114`.
- Di Windows, hapus atau nonaktifkan aturan masuk (inbound) untuk ketiga port ini di Windows Defender Firewall.

## SELinux
Jika muncul pesan `Waiting for RustDesk Relay service to become active...` saat instalasi di RedHat/CentOS/Fedora, hal tersebut biasanya disebabkan oleh SELinux. Anda dapat menjalankan perintah berikut:

```sh
sudo semanage fcontext -a -t NetworkManager_dispatcher_exec_t 'hbbs'
sudo semanage fcontext -a -t NetworkManager_dispatcher_exec_t 'hbbr'
sudo restorecon -v '/usr/bin/hbbs'
sudo restorecon -v '/usr/bin/hbbr'
```

## Firewall

### Firewall pada Cloud Provider
Jika Anda berjalan di cloud AWS/Azure/Google/DigitalOcean, buka port masuk UDP `21116` dan TCP `21115`-`21117` pada dashboard vendor cloud, ditambah TCP `80` dan `443` jika memakai domain. Buka TCP `21114`, serta `21118`-`21119` untuk WebSocket, hanya jika Anda tidak memakai reverse proxy.

- [AWS] https://docs.aws.amazon.com/network-firewall/latest/developerguide/getting-started.html
- [Azure] https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- [Google] https://cloud.google.com/firewall/docs/firewalls
- [DigitalOcean] https://docs.digitalocean.com/products/networking/firewalls/

### Firewall pada Server On-Premise
Jika menggunakan distro dengan `firewalld` (CentOS/RHEL/AlmaLinux):

```sh
sudo firewall-cmd --permanent --add-port=21115/tcp
sudo firewall-cmd --permanent --add-port=21116/tcp
sudo firewall-cmd --permanent --add-port=21117/tcp
sudo firewall-cmd --permanent --add-port=21116/udp
```

Jika mengakses langsung via IP (tanpa reverse proxy):
```sh
sudo firewall-cmd --permanent --add-port=21114/tcp
```

Hanya untuk WebSocket tanpa reverse proxy:

```sh
sudo firewall-cmd --permanent --add-port=21118/tcp
sudo firewall-cmd --permanent --add-port=21119/tcp
```

Jika menggunakan domain dan SSL:
```sh
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
```
Setelah itu muat ulang firewall dengan: `sudo firewall-cmd --reload`.

## Lupa password admin dan tidak bisa login ke web console, bagaimana cara reset?
1. Masuk ke terminal server Anda via SSH, pastikan tool `rustdesk-utils` terpasang (tersedia di folder instalasi atau repositori GitHub). Masuk ke folder tempat database berada, misalnya `/var/lib/rustdesk-server`.
2. Jalankan perintah:
   ```sh
   rustdesk-utils set_password admin password_baru_anda
   ```
   Jika berhasil, terminal akan menampilkan pesan *Done*.

Perintah pembantu lain yang tersedia pada `rustdesk-utils`: `genkeypair`, `validatekeypair`, `doctor`, `reset_email_verification`, dan `reset_2fa_verification`.

Pelajari selengkapnya di [diskusi GitHub](https://github.com/rustdesk/rustdesk-server-pro/discussions/183).

## Menambahkan Sertifikat Root CA ke Container Docker (Kendala TLS SMTP/OIDC)
Jika container Docker gagal melakukan verifikasi TLS saat terhubung ke server SMTP internal atau penyedia OIDC lokal, pelajari cara menyuntikkan root CA ke container di [isu GitHub ini](https://github.com/rustdesk/rustdesk-server-pro/issues/99#issuecomment-2235014703).
