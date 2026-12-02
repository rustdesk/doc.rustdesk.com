---
title: Buku Alamat
weight: 201
description: "Gunakan Buku Alamat di RustDesk Server Pro untuk menyimpan perangkat remote, berbagi daftar perangkat antartim, mengelompokkan dengan tag, dan terhubung dengan password bersama."
keywords: ["rustdesk address book", "buku alamat rustdesk server pro", "buku alamat bersama rustdesk", "tag perangkat rustdesk", "shared password rustdesk"]
---

Fitur **Buku Alamat (*Address Book*)** memungkinkan pengguna menyimpan daftar ID perangkat RustDesk, mengorganisasikannya dengan tag, membagikan daftar komputer ke rekan kerja atau tim, serta terhubung langsung tanpa perlu mengetik kata sandi berulang kali.

## Ringkasan penting

- **Buku Alamat Saya (*My address book*)**: Bersifat privat untuk akun pengguna yang sedang login. Kata sandi yang diingat (*remember password*) tersimpan di sini dan tersinkronisasi otomatis di seluruh perangkat milik pengguna tersebut.
- **Buku Alamat Bersama (*Shared address books*)**: Dapat dibagikan ke pengguna tertentu, grup departemen, atau seluruh anggota organisasi (*Everyone*).
- Buku alamat bersama dapat menyimpan **Password Tingkat Buku Alamat** (berlaku untuk semua perangkat di dalamnya) atau **Password Tingkat Perangkat** (spesifik untuk komputer tertentu).
- Tag dapat digunakan untuk memfilter dan mengelompokkan perangkat baik di web console maupun di aplikasi client.

## Koneksi Satu Klik dengan Buku Alamat Bersama

Gunakan buku alamat bersama saat tim dukungan IT atau teknisi perlu mengakses komputer target tanpa perlu menanyakan password remote setiap kali akan terhubung.

1. Buka atau buat buku alamat bersama baru di web console. Anda dapat menentukan **Password Tingkat Buku Alamat** (*address book level password*).
2. Klik nama buku alamat untuk membuka daftar perangkat. Klik **Import** untuk memilih perangkat dari database server, atau klik **Add** untuk memasukkan ID manual (atau IP lokal untuk direct IP). Anda juga dapat menentukan password khusus untuk masing-masing perangkat.
3. Bagikan (*Share*) buku alamat tersebut ke pengguna atau grup yang dituju.
4. Pengguna login ke aplikasi client RustDesk dan membuka tab **Buku Alamat** (*Address Book*).
5. Pilih buku alamat bersama yang dibagikan, lalu klik kartu perangkat yang ingin diremote untuk langsung terhubung.

![Klik kartu perangkat pada buku alamat bersama di client](/docs/en/self-host/rustdesk-server-pro/address-book/images/click-peer-card.png)

{{% notice warning %}}
Password bersama hanya digunakan jika Anda mengklik langsung kartu perangkat di dalam tab buku alamat tersebut. Jika Anda mengetik ID secara manual di kolom input utama dan mengklik tombol "Hubungkan", password bersama tidak akan dipanggil secara otomatis.
{{% /notice %}}

## Tingkat Izin Akses Buku Alamat Bersama

| Izin Akses | Hak Pengguna |
| --- | --- |
| **Read-only** (Hanya Lihat) | Dapat melihat daftar komputer, tag, dan menggunakan password tersimpan untuk meremote. |
| **Read/Write** (Baca & Tulis) | Dapat menambah, mengedit, dan menghapus perangkat serta tag di dalam buku alamat. |
| **Full Control** (Kontrol Penuh) | Dapat mengubah izin berbagi, menghapus, atau mengganti nama buku alamat. |

Jika pengguna terdaftar di beberapa aturan pembagian sekaligus, urutan prioritas hak akses adalah:
1. Aturan Pengguna Khusus (*User*)
2. Aturan Grup (*Group*)
3. Aturan Publik (*Everyone*)

Sebagai contoh: jika grup *Everyone* diberi izin `Read-only`, tetapi akun Anda secara spesifik diberi `Full Control`, maka Anda akan memiliki hak akses `Full Control`.

![Daftar izin pembagian buku alamat](/docs/en/self-host/rustdesk-server-pro/address-book/images/share-list.png)
![Tampilan izin buku alamat di web console](/docs/en/self-host/rustdesk-server-pro/address-book/images/user1-permission.png)

## Konfigurasi di Web Console

### Membuat Buku Alamat Bersama
Buka menu **Address Book > Shared**, klik **Add**, beri nama buku alamat, catatan opsional, serta password default bersama jika diinginkan:

![Membuat shared address book](/docs/en/self-host/rustdesk-server-pro/address-book/images/create-shared-address-book.png)

### Menambahkan Perangkat dan Kata Sandi
Perangkat dapat diimpor langsung dari daftar perangkat server Pro atau ditambahkan secara manual berdasarkan ID. Anda dapat mengatur nama alias, tag, catatan teknis, serta password perangkat:

![Import perangkat ke buku alamat](/docs/en/self-host/rustdesk-server-pro/address-book/images/import-device.png)
![Daftar perangkat di web console](/docs/en/self-host/rustdesk-server-pro/address-book/images/web-console-addressbook-devices.png)
![Edit perangkat di buku alamat](/docs/en/self-host/rustdesk-server-pro/address-book/images/web-console-edit-device.png)

### Tag dan Keranjang Sampah (Recycle Bin)
- Tag memudahkan pencarian ratusan perangkat (misal: `Server`, `POS-Kasir`, `Cabang-Surabaya`).
- Menghapus perangkat dari buku alamat hanya akan memindahkannya ke **Recycle Bin** buku alamat tersebut, dan tidak menghapus perangkat dari server RustDesk Pro.

## Hirarki Password Bersama

| Tingkatan Password | Prioritas |
| --- | --- |
| Password Tingkat Perangkat | Diprioritaskan utama jika perangkat memiliki password khusus tersendiri. |
| Password Tingkat Buku Alamat | Digunakan otomatis jika perangkat tidak memiliki password khusus. |

Di web console, demi alasan privasi, kolom password tidak menampilkan isi kata sandi melainkan hanya indikator apakah password telah disetel atau belum.

## Penggunaan di Aplikasi Client RustDesk

Setelah login akun di aplikasi desktop atau mobile, gunakan menu pemilih buku alamat di bagian atas tab Address Book untuk berpindah antar buku alamat pribadi dan buku alamat bersama.

![Pemilih buku alamat di client](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-address-book-selector.png)
![Tampilan buku alamat read-only](/docs/en/self-host/rustdesk-server-pro/address-book/images/read-only-address-book.png)

Pengguna yang memiliki hak akses tulis (*write permission*) dapat menambah ID, mengedit tag, atau memperbarui kata sandi langsung dari aplikasi:

![Menu perangkat 1 di client](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-address-book-device-menu1.png)
![Tambah ID di client](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-add-id.png)
![Menu perangkat 2 di client](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-address-book-device-menu2.png)
![Ubah password di client](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-change-password.png)

## Parameter Deployment Otomatis (Presets)

Anda dapat mengonfigurasi perangkat agar langsung terdaftar ke buku alamat tertentu saat aplikasi dipasang:
- `preset-address-book-name`
- `preset-address-book-tag`
- `preset-address-book-alias`
- `preset-address-book-password`
- `preset-address-book-note`

`preset-address-book-alias`, `preset-address-book-password`, dan `preset-address-book-note` memerlukan RustDesk client 1.4.3 atau lebih baru dan RustDesk Server Pro 1.6.6 atau lebih baru.

Pelajari detail selengkapnya di panduan [Pengaturan Lanjutan Client](/docs/id/self-host/client-configuration/advanced-settings/#preset-address-book-name--preset-address-book-tag--preset-address-book-alias--preset-address-book-password--preset-address-book-note).

## Pengaturan Terkait

| Pengaturan | Lokasi | Efek |
| --- | --- | --- |
| **Izinkan non-admin membagikan buku alamat ke grup lain** | **Settings > Others** | Mengizinkan pengguna non-admin membagikan buku alamat ke grup pengguna lain. |
| **Nonaktifkan buku alamat** | **Custom Client** | Menyembunyikan atau menonaktifkan fitur Buku Alamat pada installer custom client yang dibuat. |

## Pemecahan Masalah: Password Salah (*Wrong Password*)

Password yang disimpan di buku alamat bersama adalah password yang dikirimkan oleh komputer pengendali. Password ini harus cocok dengan password permanen yang disetel pada komputer target di menu **Pengaturan → Keamanan → Kata Sandi**. Jika komputer target mengganti password permanennya, Anda wajib memperbarui entri password di buku alamat bersama.
