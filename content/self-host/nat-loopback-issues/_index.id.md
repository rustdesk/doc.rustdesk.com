---
title: Masalah NAT Loopback
weight: 500
pre: "<b>2.5. </b>"
description: "Atasi kendala NAT loopback atau hairpin NAT saat menjalankan server RustDesk di balik router. Pelajari penyebab client di jaringan lokal gagal mengakses domain publik serta solusinya lewat router, DNS lokal, atau file hosts."
keywords: ["rustdesk nat loopback", "rustdesk hairpin nat", "rustdesk local dns", "rustdesk hosts file", "masalah domain rustdesk self-host", "kendala ip publik rustdesk lan"]
---

{{% notice note %}}
Penjelasan ini membutuhkan pemahaman jaringan yang cukup mendalam. Kami sangat mengharapkan kontribusi Anda untuk membantu menyempurnakan panduan ini.
{{% /notice %}}

NAT loopback, atau sering disebut **hairpin NAT**, menjadi kendala ketika komputer yang berada dalam satu jaringan lokal (LAN) mencoba menghubungi server RustDesk lokal Anda menggunakan alamat IP publik atau domain internet. Panduan ini menjelaskan mengapa masalah ini terjadi dan 3 solusi praktis untuk mengatasinya.

## Jawaban ringkas

Jika server RustDesk Anda **bisa diakses dengan lancar dari luar (internet / paket data HP)**, tetapi **gagal terhubung ketika perangkat berada di jaringan Wi-Fi/LAN yang sama dengan server** saat menggunakan domain publik, penyebab utamanya hampir pasti adalah ketiadaan fitur **NAT loopback** pada router. Solusi terbaik adalah mengaktifkan Hairpin NAT di router. Jika router tidak mendukungnya, gunakan DNS lokal (Split-Horizon). Opsi file `hosts` adalah solusi tercepat untuk 1–2 perangkat saja.

## Solusi mana yang sebaiknya Anda pilih?

| Solusi | Paling cocok jika | Pertimbangan |
| --- | --- | --- |
| Aktifkan NAT Loopback di router | Router Anda mendukung fitur Hairpin NAT (misal MikroTik, OpenWrt, AsusWRT) | Solusi permanen dan otomatis untuk seluruh perangkat, namun router standar ISP sering tidak menyediakannya |
| Pasang DNS lokal di LAN | Mengelola banyak komputer dalam satu jaringan kantor/rumah | Sangat terukur; domain otomatis diarahkan ke IP lokal tanpa perlu menyetel komputer satu per satu |
| Tambahkan entri di file `hosts` | Hanya ingin memperbaiki 1 atau 2 komputer | Manual dan repot; laptop akan gagal terhubung saat dibawa keluar dari jaringan kantor/rumah |

Untuk penjelasan teknis mengenai NAT Loopback, silakan rujuk halaman [Wikipedia mengenai NAT Hairpinning](https://en.m.wikipedia.org/wiki/Network_address_translation#NAT_hairpinning).

Saat Anda memasang server RustDesk di rumah atau kantor di balik router ber-NAT:
- **Pilihan A**: Gunakan alamat IP lokal server saat berada di jaringan yang sama, ATAU
- **Pilihan B**: Gunakan router/firewall yang mendukung dan mengaktifkan fitur NAT Loopback.

## Mengapa Masalah Ini Terjadi? (Konsep Dasar)

Mari kita ambil contoh sederhana:
- IP Publik Router: `172.16.16.1`
- IP Lokal Server RustDesk: `192.168.11.20`
- IP Komputer Client di LAN: `192.168.11.2`
- Nama Domain Server: `rustdesk.example.com` (yang mengarah ke IP Publik `172.16.16.1`)

1. Pada router, Anda sudah membuat aturan **Port Forwarding**: setiap koneksi masuk ke IP Publik `172.16.16.1` akan diteruskan ke komputer server di IP lokal `192.168.11.20`.
2. Saat komputer client (`192.168.11.2`) mengetik `rustdesk.example.com`, sistem menerjemahkan domain tersebut menjadi IP Publik `172.16.16.1`.
3. Komputer client mengirim paket ke router: *"Tolong kirimkan data ini ke 172.16.16.1"*.
4. **Di sinilah letak masalahnya:** Paket datang dari port LAN lokal, tetapi tujuannya adalah alamat antarmuka WAN router itu sendiri (berputar balik / *loopback*). Kebanyakan router standar ISP akan membuang (*drop*) paket ini karena dianggap tidak wajar atau berisiko *spoofing*.
5. Fitur **NAT Loopback (Hairpin NAT)** bertugas mendeteksi kondisi ini secara cerdas: router segera mengubah alamat asal dan tujuan paket sehingga komputer client di LAN dan server di LAN dapat saling bertukar data secara langsung.

## 3 Solusi Mengatasi NAT Loopback

### 1. Aktifkan NAT Loopback di Router Anda
Jika router Anda mendukung fitur Hairpin NAT (seperti MikroTik, pfSense, OPNsense, OpenWrt, atau router komersial kelas bisnis), aktifkan fitur tersebut.

{{% notice note %}}
Panduan resmi dari [MikroTik mengenai Hairpin NAT](https://help.mikrotik.com/docs/display/ROS/NAT#NAT-HairpinNAT) memberikan penjelasan teknis dan skrip firewall yang sangat gamblang.
{{% /notice %}}

### 2. Gunakan DNS Server Lokal di Jaringan LAN (Sangat Direkomendasikan)
Metode ini menerapkan teknik *Split-DNS*: saat berada di dalam kantor/rumah, domain `rustdesk.example.com` langsung diarahkan ke IP lokal `192.168.11.20`. Saat berada di luar kantor, domain tetap mengarah ke IP publik via internet normal.

Anda dapat menggunakan **AdGuard Home** atau **Pi-hole**, yang dapat dijalankan lewat Docker atau dipasang di mesin yang sama dengan server RustDesk.

Langkah umumnya:
1. Pasang AdGuard Home atau Pi-hole.
2. Arahkan `domain` Anda ke **IP LAN** server RustDesk (misalnya `192.168.11.20`).
3. Pada router Anda, buka menu pengaturan **DHCP LAN** (ingat: di menu DHCP LAN, bukan DHCP WAN).
4. Ubah **Primary DNS** menjadi alamat IP server AdGuard Home / Pi-hole Anda. Untuk **Secondary DNS**, Anda dapat mengisi DNS publik seperti Cloudflare (`1.1.1.1`) atau Google (`8.8.8.8`). Selesai!

#### Contoh pada AdGuard Home:
Jika Anda tidak ingin mengaktifkan fungsi pemblokir iklan bawaan AdGuard, cukup klik tombol "Nonaktifkan perlindungan" (*Disable protection*).

![](/docs/en/self-host/nat-loopback-issues/images/adguard_home_disable_protection.png)
<br>

Buka menu **Filter** → **DNS rewrites**.

![](/docs/en/self-host/nat-loopback-issues/images/adguard_home_click_dns_rewrites.png)
<br>

Klik **Tambah rewrite DNS** (*Add DNS rewrite*), lalu masukkan nama `domain` Anda dan **IP LAN** server RustDesk.

![](/docs/en/self-host/nat-loopback-issues/images/adguard_home_dns_rewrite_dialog.png)

Hasilnya akan terlihat seperti pada gambar berikut:

![](/docs/en/self-host/nat-loopback-issues/images/adguard_home_dns_rewrite_final_result.png)

***Jangan lupa mengatur IP AdGuard Home sebagai DNS server di DHCP router Anda!***
<hr>

#### Pi-hole
Fitur pemblokir iklan terkadang menimbulkan kendala. Jika Anda tidak ingin mencari solusinya dan ingin menonaktifkan pemblokiran iklan ini, klik tombol "Indefinitely" pada submenu "Disable Blocking".

![](/docs/en/self-host/nat-loopback-issues/images/pi_hole_disable_blocking.png)

Buka menu **Local DNS → DNS Records**.
Ketik nama `domain` dan `IP` lokal server Anda ke kolom yang tersedia, lalu klik **Add**.

Untuk memastikan hasilnya sudah benar, perhatikan baris bergaris kuning pada gambar berikut:

![](/docs/en/self-host/nat-loopback-issues/images/pi_hole_local_dns_dns_records.png)

***Jangan lupa mengatur IP Pi-hole sebagai DNS server di DHCP router Anda!***

### 3. Tambahkan Baris Konfigurasi pada File `hosts`
Metode ini adalah cara cepat jika Anda hanya menggunakan 1 atau 2 komputer tetap (desktop PC). Jika mengelola banyak perangkat, cara DNS lokal jauh lebih praktis.

{{% notice warning %}}
Jika cara ini diterapkan pada laptop yang sering dibawa bepergian, laptop tersebut **tidak akan bisa** menghubungi server RustDesk saat berada di luar jaringan rumah/kantor, karena domain dipaksa mengarah ke IP lokal.
{{% /notice %}}

Lokasi file `hosts` di berbagai sistem operasi:

#### Windows
```text
C:\Windows\system32\drivers\etc\hosts
```
Buka Notepad sebagai Administrator (*Run as administrator*), lalu buka file di atas.

#### macOS
Buka terminal dan jalankan:
```sh
sudo vim /etc/hosts
```

#### Linux
Buka terminal dan jalankan:
```sh
sudo nano /etc/hosts
```

<hr>

Format penulisan di ketiga sistem operasi adalah sama: ketik **IP lokal** diikuti tanda spasi/tab lalu nama **domain**. Satu baris untuk satu domain.

Contoh:
```text
192.168.11.20   rustdesk.example.com
```
Simpan file, dan perangkat Anda sekarang langsung mengakses server lewat jalur lokal tanpa terhambat masalah loopback.
