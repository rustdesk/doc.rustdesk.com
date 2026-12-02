---
title: Lisensi
weight: 15
description: "Beli, masukkan, dan kelola lisensi RustDesk Server Pro di web console. Pelajari cara aktivasi, perpanjangan, upgrade paket, serta migrasi lisensi ke mesin baru."
keywords: ["lisensi rustdesk pro", "aktivasi rustdesk server pro", "harga lisensi rustdesk", "ganti lisensi rustdesk", "web console lisensi rustdesk"]
---

Gunakan halaman ini untuk memahami cara membeli, mengaktifkan, memperbarui, dan memindahkan lisensi RustDesk Server Pro.

## Bagaimana sistem lisensi RustDesk Server Pro bekerja?

Lisensi RustDesk Server Pro terikat pada server ID (`hbbs`), bukan pada server relay (`hbbr`). Anda membeli lisensi melalui halaman resmi, memasukkannya ke web console di port 21114, dan dapat mengelola perpanjangan, penambahan kuota, serta faktur tagihan (*invoice*) melalui portal mandiri (*self-service*).

## Ringkasan penting lisensi

- Satu kode lisensi terikat pada satu mesin server `hbbs` dalam satu waktu.
- Server relay `hbbr` tambahan **tidak** memerlukan lisensi terpisah.
- Perpanjangan dan penambahan kuota perangkat (*upgrade*) dilakukan melalui portal akun mandiri.
- Migrasi server dilakukan dengan melepaskan (*unbind*) mesin lama terlebih dahulu di portal akun sebelum mengaktifkannya di mesin baru.
- Jika server berada di jaringan privat tanpa akses langsung ke internet, Anda dapat menyetel proxy untuk verifikasi lisensi.

{{% notice note %}}
Bacaan terkait: [apa yang dihitung sebagai perangkat terkelola](https://rustdesk.com/blog/what-counts-as-a-managed-device), dan [cara upgrade paket di tengah masa berlangganan](https://rustdesk.com/blog/upgrade-rustdesk-license-mid-subscription).
{{% /notice %}}

## Membeli Lisensi

Beli lisensi melalui halaman [https://rustdesk.com/pricing.html](https://rustdesk.com/pricing.html). Masukkan alamat email yang valid pada halaman pembayaran Stripe. Kode lisensi dan faktur tagihan akan otomatis dikirimkan ke email Anda segera setelah pembayaran berhasil.

![](/docs/en/self-host/rustdesk-server-pro/license/images/stripe.jpg)

## Memasukkan Lisensi di Web Console

Buka web console server Anda (`http://<ip-server>:21114`), lalu masukkan kode lisensi yang Anda terima dari email:

| Memasukkan Lisensi Baru | Mengubah Lisensi |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-pro/license/images/set.png) | ![](/docs/en/self-host/rustdesk-server-pro/license/images/change.png) |

## Perpanjangan & Upgrade Kuota Lisensi

Untuk memperpanjang masa aktif atau menambah kuota perangkat/koneksi, buka [Portal Lisensi Mandiri](https://rustdesk.com/self-host/account/). Login menggunakan alamat email yang sama dengan yang digunakan saat pembelian Stripe.

| Tombol Renew / Upgrade di Portal | Jendela Konfirmasi Upgrade |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-pro/license/images/renew.jpg?v2) | ![](/docs/en/self-host/rustdesk-server-pro/license/images/upgrade.png) |

Setelah melakukan pembayaran, harap refresh lisensi seperti langkah di bawah ini untuk mengaktifkannya.

### Me-refresh Lisensi
Setelah pembayaran upgrade berhasil, Anda perlu membuka web console untuk mengaktifkannya secara manual:
Buka web console → **Settings** → **License** → klik **Edit** lalu langsung klik **OK** (kode lisensi Anda tidak berubah, tindakan ini memicu server mengambil data kuota baru dari server aktivasi RustDesk).

![](/docs/en/self-host/rustdesk-server-pro/license/images/updatelic.jpg)

## Faktur, Pengambilan Kode, dan Migrasi Mesin Baru

Karena satu lisensi hanya bisa aktif di satu mesin `hbbs`:
1. Buka [Portal Lisensi Mandiri](https://rustdesk.com/self-host/account/) dan login dengan email Anda.
2. Klik tombol **Unbind** pada mesin lama yang ingin Anda ganti.
3. Buka web console di server baru, masukkan kode lisensi Anda, dan server baru akan otomatis terdaftar.

![](/docs/en/self-host/rustdesk-server-pro/license/images/unbind.jpg)

## 5. Konfigurasi Proxy (Untuk Server Offline / Terisolasi)

Jika server RustDesk Anda tidak memiliki akses internet langsung untuk memvalidasi lisensi, Anda dapat menyetel HTTP/SOCKS5 proxy:

Tambahkan baris berikut ke file `.env` di direktori kerja server (tempat file `id_ed25519` dan `db.sqlite3` berada):
```env
proxy=http://username:password@proxyserver.com:8080
```
atau jalankan service dengan prefix variabel:
```sh
proxy=http://username:password@proxyserver.com:8080 ./hbbs
```
