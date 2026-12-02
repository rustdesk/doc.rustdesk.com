---
title: Android
description: "Gunakan RustDesk di Android untuk remote control, transfer file, pengaturan ID dan relay server, serta berbagi layar. Pelajari izin yang diperlukan dan cara menjalankan layanan Android."
keywords: ["rustdesk android", "rustdesk android remote control", "rustdesk android transfer file", "rustdesk android berbagi layar", "rustdesk android id relay server", "izin rustdesk android"]
weight: 4
---

Gunakan panduan Android ini untuk mengendalikan perangkat jarak jauh, mentransfer file, mengatur ID dan relay server, serta membagikan layar atau sistem file ponsel Android.

{{% notice note %}}
Lihat juga: [remote control dari Android dan iOS](https://rustdesk.com/blog/rustdesk-remote-control-android-ios).
{{% /notice %}}

## Remote Control

Masukkan ID perangkat tujuan di halaman utama atau pilih perangkat dari riwayat untuk verifikasi.
Setelah verifikasi berhasil, Anda dapat mengendalikan perangkat jarak jauh tersebut.

| Halaman Utama | Berhasil Terhubung |
| --- | --- |
| ![](/docs/en/client/android/images/connection_home_en.jpg?width=300px) | ![](/docs/en/client/android/images/connection_en.jpg?width=300px) |

Kontrol input menyediakan dua mode: `Mouse mode` dan `Touch mode`, yang dapat diganti melalui toolbar di bagian bawah.

| Pengaturan Mouse | Pemilihan Mode |
| --- | --- |
| ![](/docs/en/client/android/images/touch_mode_icon_en.png?width=300px) | ![](/docs/en/client/android/images/touch_mode_en.jpg?width=300px) |

{{% notice note %}}
Pada `Mouse mode`, Anda juga dapat memicu `Klik Kanan` pada perangkat tujuan dengan `Ketuk Dua Jari` (`Two-Finger Tap`).
{{% /notice %}}

## Transfer File (Android)

> Memerlukan RustDesk ≥ 1.1.9

Pada daftar perangkat di halaman utama, pilih perangkat yang diinginkan.

Tekan lama atau ketuk menu di sebelah kanan untuk memilih `File Transfer`.

| Halaman Utama | Berhasil Terhubung |
| --- | --- |
| ![](/docs/en/client/android/images/connection_home_file_en.jpg?width=300px) | ![](/docs/en/client/android/images/file_connection_en.jpg?width=300px) |

- Direktori awal adalah direktori Home perangkat; Anda dapat mengetuk <i class="fas fa-home"></i> untuk kembali ke Home dengan cepat.
- Di bawah bilah judul terdapat tingkatan direktori; Anda dapat mengetuk folder yang sesuai untuk berpindah dengan cepat.
- Ketuk <i class="fas fa-arrow-up"></i> untuk naik ke direktori induk.
- Path absolut saat ini dan statistik item akan ditampilkan di bagian bawah daftar.
- Ketuk `Local` / `Remote` di bilah judul untuk berpindah halaman.

### Bagaimana cara mentransfer file?

1. **Tekan lama** file atau folder di dalam daftar untuk masuk ke **mode pilih banyak** (*multiple selection mode*), sehingga Anda bisa memilih beberapa item sekaligus.
2. Setelah memilih file, pindah ke halaman `Local` / `Remote`. Setelah berpindah, Anda akan melihat prompt `Paste here?` di bagian bawah layar.
3. Ketuk ikon tempel file seperti pada gambar untuk mentransfer item yang dipilih ke direktori tujuan.

| Mode Pilih Banyak | Tempel File |
| --- | --- |
| ![](/docs/en/client/android/images/file_multi_select_en.jpg?width=300px) | ![](/docs/en/client/android/images/file_copy_en.jpg?width=300px) |

## Mengatur ID/Relay Server

1. Ketuk `Settings` pada bilah navigasi bawah.
2. Ketuk `ID/Relay Server`.
3. Masukkan hostname/alamat IP ID Server Anda pada kolom `ID Server`. Kosongkan `Relay Server` dan `API Server`, lalu masukkan public key Anda (opsional, diperlukan untuk enkripsi) pada kolom `Key`. Tekan **OK** untuk menyimpan pengaturan. Aplikasi akan otomatis beralih ke server yang ditentukan.

Anda juga dapat mengaturnya dengan memindai QR Code. Untuk membuat QR Code, gunakan format berikut (ganti nilai `host` dan `key` dengan milik Anda):

```nolang
config={"host": "xxx", "key": "xxx"}
```

Lalu buka [Online QR Code Generator](https://www.qr-code-generator.com/) dan tempelkan kode di atas.

Gambar di bawah adalah tangkapan layar di Android. Untuk iOS, silakan cek menu di kanan atas pada halaman utama.

![](/docs/en/client/android/images/id_setting_en.jpg?width=300px)

## Berbagi layar/file ponsel Android Anda

Mulai versi 1.1.9, client Android memiliki fitur untuk membagikan layar dan penyimpanan file ponsel.

- Perlu Android 6 ke atas untuk dapat berbagi layar
- Perlu Android 10 ke atas untuk dapat membagikan audio internal ponsel
- iOS belum mendukung berbagi layar

### Meminta izin dan menjalankan layanan

Ketuk `Share Screen` dari bilah navigasi bawah.

Atur berbagai izin sesuai kebutuhan. Setiap kali menjalankan RustDesk, Anda perlu meminta ulang izin "Screen Capture" dan "Input Control".

![](/docs/en/client/android/images/server_off_en.jpg?width=300px)

| Izin | Deskripsi |
| --- | --- |
| Screen Capture | Mengaktifkan izin berbagi tangkapan layar; layanan pemantauan akan aktif bersamaan saat dijalankan |
| Input Control* | Mengizinkan pengendali mengontrol input ponsel, seperti operasi layar sentuh virtual menggunakan mouse |
| File transfer* | Mengaktifkan izin transfer file; setelah aktif, penyimpanan file ponsel ini dapat diakses dari jarak jauh |
| Audio capture | Membagikan audio sistem di dalam ponsel (bukan input mikrofon) |

{{% notice note %}}
Tanda * di atas menunjukkan izin khusus. Untuk mendapatkannya, Anda perlu membuka halaman pengaturan sistem Android dan mengaktifkannya secara manual. Detailnya sebagai berikut.
{{% /notice %}}

### Permintaan Izin Khusus - File

| Meminta izin file Android akan otomatis membuka halaman pengaturan sistem |
| :---: |
| ![](/docs/en/client/android/images/get_file_en.jpg?width=300px) |

### Permintaan Izin Khusus - Input Mouse
| Langkah 1: Cari "Installed Services" | Langkah 2: Aktifkan RustDesk Input |
| --- | --- |
| ![](/docs/en/client/android/images/get_input1_en.jpg?width=300px) | ![](/docs/en/client/android/images/get_input2_en.jpg?width=300px) |

{{% notice note %}}
Tampilan halaman pengaturan sistem tiap vendor ponsel bisa berbeda, silakan sesuaikan dengan halaman pengaturan di perangkat Anda.
{{% /notice %}}

| Pintasan kontrol mouse | Deskripsi |
| --- | --- |
| Klik tombol kanan mouse | Kembali |
| Klik roda mouse (middle click) | Home |
| Tekan lama roda mouse | Aplikasi yang baru dibuka |
| Gulir roda mouse | Simulasi geser vertikal |

### Menjalankan Layanan

Setelah mendapatkan izin `Screen Capture`, layanan akan otomatis berjalan. Anda juga dapat mengetuk tombol `Start Service` untuk menjalankannya. Setelah layanan berjalan, perangkat dapat menerima permintaan kontrol dari perangkat lain.

Jika izin `File Transfer` diaktifkan, perangkat juga dapat menerima permintaan kontrol file dari perangkat lain.

Setelah layanan berjalan, ID unik dan password acak akan otomatis dibuat untuk perangkat ini. Perangkat lain dapat mengendalikan ponsel melalui ID dan password tersebut, atau Anda dapat mengonfirmasinya secara manual saat ada permintaan masuk.

| Sebelum layanan dijalankan | Setelah layanan dijalankan |
| --- | --- |
| ![](/docs/en/client/android/images/server_off_en.jpg?width=300px) | ![](/docs/en/client/android/images/server_on_en.jpg?width=300px) |

{{% notice note %}}
1. Mengetuk `Start Service` akan mengaktifkan izin `Screen Capture` secara default.
2. Jika izin `Screen Capture` belum diberikan, perangkat lain tidak dapat mengirim permintaan kontrol.
3. Selain izin `Screen Capture`, perubahan izin lainnya hanya berlaku untuk koneksi baru dan tidak memengaruhi koneksi yang sudah berjalan. Jika ingin mengubah izin pada koneksi yang sedang aktif, tutup koneksi saat ini terlebih dahulu, ubah izinnya, lalu terima permintaan kontrol kembali.
{{% /notice %}}

#### PC

![](/docs/en/client/android/images/android_server_pc_side_en.png?width=700px)

#### Perangkat Mobile

| Anda dapat menghentikan layanan atau menutup koneksi tertentu kapan saja | Anda dapat menerima atau memulai chat |
| --- | --- |
| ![](/docs/en/client/android/images/server_on_en.jpg?width=300px) | ![](/docs/en/client/android/images/android_server2_en.jpg?width=300px) |
