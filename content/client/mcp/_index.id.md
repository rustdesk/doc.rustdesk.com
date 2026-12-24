---
title: Server MCP
description: "Izinkan agen AI seperti Claude atau Codex mengendalikan komputer jarak jauh melalui RustDesk: aktifkan server MCP bawaan, tambahkan ke klien MCP Anda, dan pahami persetujuan serta pengambilalihan."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk memiliki server [MCP](https://modelcontextprotocol.io) bawaan. Dengannya, agen AI seperti Claude atau Codex dapat melihat dan mengoperasikan komputer jarak jauh melalui klien RustDesk Anda, setelah Anda menyetujui setiap koneksi.

{{% notice note %}}
Server MCP adalah bagian dari klien desktop untuk Windows, macOS, dan Linux mulai versi `1.5.6`. Server ini nonaktif secara bawaan. Komputer jarak jauh cukup memakai klien RustDesk biasa tanpa pengaturan tambahan.
{{% /notice %}}

## Penyiapan

### 1. Aktifkan server

Buka Pengaturan → Umum lalu centang **Enable MCP server**. Kartu menampilkan entri untuk klien MCP Anda beserta tombol salin.

![](/docs/en/client/mcp/images/settings.png)

### 2. Tambahkan RustDesk ke klien MCP Anda

Gunakan perintah yang ditampilkan pada kartu, karena lokasinya bergantung pada tempat RustDesk dipasang.

**Claude Desktop dan sebagian besar klien lain** memakai entri JSON dari kartu:

```json
{
  "mcpServers": {
    "rustdesk": {
      "command": "/Applications/RustDesk.app/Contents/MacOS/RustDesk",
      "args": ["--mcp"]
    }
  }
}
```

**Claude Code:**

```sh
claude mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

**Codex:**

```sh
codex mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

### 3. Jalankan RustDesk terlebih dahulu

Pastikan RustDesk berjalan dengan server aktif sebelum Anda menjalankan klien MCP. Lalu minta agen, misalnya: *Sambungkan ke 123456789 dan periksa apakah pencadangan sudah selesai.*

## Menyetujui koneksi

RustDesk meminta izin Anda sebelum agen membuka koneksi. Dialog menyebutkan ID yang ingin dihubungi dan kedaluwarsa setelah 60 detik.

![](/docs/en/client/mcp/images/request.png)

Jika komputer jarak jauh meminta kata sandi atau kode dua faktor, ketikkan di jendela RustDesk. Agen tidak pernah melihatnya.

Agen juga dapat meminta kendali atas sesi yang Anda buka sendiri. Itu pun memerlukan persetujuan Anda.

## Mengambil kembali kendali

Selama agen memegang kendali, masukan papan ketik dan tetikus Anda ke sesi itu ditahan dan sebuah spanduk ditampilkan. Klik **Take over** untuk menghentikan agen dan memakai sesi itu sendiri.

![](/docs/en/client/mcp/images/banner.png)

Menutup klien MCP tidak mengembalikan kendali. Klik Take over atau nonaktifkan server.

## Yang dapat dilakukan agen

| Alat | Kegunaan |
| --- | --- |
| `connect`, `disconnect` | Membuka atau menutup sesi berdasarkan ID RustDesk |
| `list_sessions`, `get_session` | Melihat sesi yang dibuka agen atau diserahkan kepadanya |
| `request_control`, `release_control` | Meminta kendali atau mengembalikannya |
| `screenshot` | Melihat layar jarak jauh (RustDesk jarak jauh `1.4.0` atau lebih baru) |
| `mouse`, `scroll` | Menggerakkan, mengeklik, menyeret, dan menggulir |
| `type_text`, `paste_text`, `press_key` | Memasukkan teks dan menekan tombol |
| `remote_action` | Mengirim Ctrl+Alt+Del atau mengunci layar |

Tangkapan layar dan masukan hanya berfungsi selama agen memegang kendali. Agen tidak melihat sesi Anda yang lain maupun perangkat terbaru dan tersimpan.

## Keamanan

- Tidak ada porta jaringan yang dibuka. Klien MCP menjalankan `rustdesk --mcp`, yang berkomunikasi dengan RustDesk yang sedang berjalan melalui saluran lokal akun pengguna Anda.
- Program apa pun yang Anda jalankan dapat memulai `rustdesk --mcp`, jadi baca setiap permintaan sebelum menyetujuinya.
- Agen hanya terhubung dengan ID RustDesk, melalui server yang memiliki kunci, sehingga komputer jarak jauh terverifikasi dan koneksi terenkripsi ujung ke ujung. Koneksi IP langsung dan server mandiri tanpa kunci ditolak.
- Isi layar jarak jauh sampai ke layanan AI yang dipakai klien Anda. Tutup hal yang tidak boleh dilihatnya.
- Sinkronisasi papan klip antara kedua komputer tetap berjalan selama agen memegang kendali.
- Semua klien MCP yang Anda jalankan berkomunikasi dengan RustDesk yang sama, sehingga berbagi sesi dan kendali yang Anda berikan.

## Pemecahan masalah

| Masalah | Yang perlu dilakukan |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | Jalankan RustDesk, aktifkan server, lalu mulai ulang server di klien MCP Anda |
| Sesi dilaporkan sebagai `unverified` | Gunakan ID RustDesk, bukan alamat IP, dan atur kunci server mandiri Anda |
| Agen menolak komputer yang diatur masuk otomatis ke sistem operasi | Sambungkan sendiri, lalu biarkan agen meminta kendali |
| Agen tidak dapat mengetik atau mengeklik | Nonaktifkan **Mode Tampilan** dan izinkan papan ketik serta tetikus di komputer jarak jauh |
| Teks tidak muncul di aplikasi jarak jauh | Minta agen memakai `type_text` sebagai ganti `paste_text`, atau sebaliknya |
| Di Windows, klien MCP yang dijalankan sebagai administrator tidak dapat menjangkau RustDesk | Jalankan klien MCP tanpa hak administrator |
| Agen tidak dapat menangkap layar monitor lain | Pilih monitor itu di jendela sesi |

Berkas portabel Windows, AppImage, dan Flatpak tidak dapat dipakai sebagai perintah. Pasang RustDesk dengan pemasang `.exe` atau `.msi`, atau dari paket asli Linux.
