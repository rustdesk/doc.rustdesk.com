---
title: Log Audit
weight: 24
description: "Pantau Audit Logs di web console RustDesk Server Pro untuk meninjau riwayat koneksi remote, transfer file, aktivitas konsol admin, dan peringatan keamanan."
keywords: ["audit logs rustdesk", "log rustdesk server pro", "log koneksi rustdesk", "log transfer file rustdesk", "log alarm rustdesk", "audit web console rustdesk"]
---

Fitur **Audit Logs** di web console RustDesk Server Pro membantu administrator meninjau aktivitas akses remote, aktivitas transfer file, perubahan administratif, dan alarm keamanan.

Masuk ke web console, lalu buka **Logs** di menu kiri. Bagian Logs mencakup:

- **Connection**
- **File**
- **Console**
- **Alarm**

## Log koneksi

Buka **Logs > Connection** untuk meninjau sesi remote dan tipe koneksi terkait.

Log koneksi menampilkan:

- **Type**: Remote Desktop, File Transfer, Port Transfer, View Camera, Terminal, atau Not Logged In. **Not Logged In** berarti otentikasi tidak berhasil.
- **Controlled Device**: ID dan nama perangkat target.
- **Controlling Side**: Pengguna pengendali saat sisi pengendali login, plus perangkat pengendali, nama perangkat, dan alamat IP.
- **Start Time**, **End Time**, dan **Duration**.
- **Authentication**: Metode otentikasi utama, opsional diikuti info 2FA.
- **Note**.

![Halaman log koneksi](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/connection-log-page.png)

Nilai otentikasi utama yang didukung meliputi:

- Click Confirmation
- One-time Password
- Permanent Password
- Switch Sides

Nilai 2FA yang didukung meliputi:

- 2FA Code
- Trusted Device

### Catatan koneksi

Sisi pengendali dapat menambahkan catatan ke koneksi dengan dua cara:

- Selama sesi remote, pakai tindakan **Note** di menu remote untuk menambah atau memperbarui catatan koneksi.

![Kotak input catatan saat sesi berlangsung](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/note-box.png)

- Di akhir sesi remote, aktifkan **Settings > General > Other > Ask Note at end of connection** di sisi pengendali jika ingin RustDesk meminta catatan saat sesi berakhir.

![Kotak catatan saat menutup sesi](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/close-conn-note-box.png)

Catatan ditampilkan di kolom **Note** pada **Logs > Connection**. Pengguna yang dapat melihat log koneksi juga dapat memakai tombol edit di kolom **Note** untuk memperbarui catatan dari web console.

### Memutus koneksi yang sedang berjalan

Jika koneksi masih berjalan dan akun Anda punya izin mengedit item audit tersebut, kolom **Action** menampilkan **Disconnect**. Klik lalu konfirmasi operasi untuk menghentikan koneksi yang berjalan.

![Konfirmasi pemutusan sesi](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/disconnect-confirm.png)

Setelah koneksi diputus dari web console, sisi pengendali melihat pesan bahwa koneksi diputus dari web console.

![Pesan pemutusan sesi oleh konsol](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/disconnected-by-console.png)

Mulai RustDesk Server Pro 1.8.9, administrator juga dapat memutus koneksi aktif dengan [`audits.py disconnect`](/docs/id/self-host/rustdesk-server-pro/console/#memutus-koneksi-aktif) jika token API memiliki izin baca dan tulis untuk log audit.

## Log transfer file

Buka **Logs > File** untuk meninjau aktivitas transfer file.

![Halaman log transfer file](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/file-transfer-logs.png)

Log transfer file mencakup operasi file dari sesi **File Transfer** khusus maupun salin-tempel file selama sesi **Remote Desktop**.

Log transfer file menampilkan:

- **Controlled Device**.
- **Controlling Side**: Perangkat pengendali dan pengguna pengendali bila tersedia.
- **Time**.
- **Direction**:
  - Controlled Device -> Controlling Side
  - Controlling Side -> Controlled Device
- **File**: Path di perangkat yang dikontrol.
- **Detail**: Ukuran file untuk file tunggal, atau jumlah file untuk transfer multi-file.

Untuk transfer multi-file, klik jumlah file di kolom **Detail** untuk membuka laci rincian. Bila transfer berisi lebih banyak file daripada yang ditampilkan laci, laci menampilkan 10 file terbesar menurut ukuran.

![Detail transfer file](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/file-transfer-details.png)

## Log alarm

Buka **Logs > Alarm** untuk meninjau kejadian terkait keamanan.

![Halaman alarm](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/alarm-logs.png)

Log alarm menampilkan:

- **Type**.
- **From**: Untuk alarm akun login, ini perangkat login. Untuk alarm koneksi remote, ini sisi pengendali.
- **Target**: Untuk alarm akun login, ini akun login. Untuk alarm koneksi remote, ini perangkat yang dikontrol.
- **Event Time**.

Tipe alarm koneksi remote meliputi:

- Upaya akses di luar IP whitelist
- Lebih dari 30 upaya akses berturut-turut
- Beberapa upaya akses dalam satu menit
- Terlalu banyak upaya akses berturut-turut dari satu prefix IPv6
- Beberapa upaya login Terminal (Run as administrator) gagal (username/password salah)
- Beberapa upaya login Terminal (Run as administrator) simultan
- Pelanggaran lingkup sesi

Tipe alarm akun login meliputi:

- Lebih dari 30 upaya login berturut-turut
- Beberapa upaya login dalam satu menit
- Beberapa upaya login dalam satu jam

## Log operasi console

Buka **Logs > Console** untuk meninjau tindakan yang dilakukan di web console.

![Halaman log konsol](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/console-logs.png)

Log console menampilkan:

- **Type**.
- **User**: Pengguna web console yang melakukan operasi.
- **Operation**: Tindakan spesifik.
- **Time**.
- **Detail**: Kolom tambahan yang dicatat untuk operasi.

Tipe meliputi:

- Group Management
- User Management
- Device Management
- Address Book Management
- Admin Roles Management
- Control Roles Management

Operasi yang dilacak meliputi login user, perubahan user dan perangkat, disconnect perangkat, perubahan address book, perubahan 2FA, reset password, perubahan admin/control role, dan sebagainya.

## Visibilitas dan retensi log

Visibilitas log bergantung pada apakah pengguna adalah administrator, apakah pengguna punya [Admin Role](/docs/id/self-host/rustdesk-server-pro/admin-role/) dengan izin Audit Logs, dan pengaturan di **Settings > Other**.

| Tipe pengguna atau pengaturan | Visibilitas log |
| --- | --- |
| Administrator | Dapat melihat semua audit log. |
| Admin Role dengan **Global > Audit Logs-View** | Dapat melihat semua audit log, bahkan saat **Only admin can access logs** aktif. |
| Admin Role dengan **Individual > Audit Logs-View** | Dapat melihat audit log pribadi, bahkan saat **Only admin can access logs** aktif. Ini memberikan lingkup log pribadi yang sama seperti user non-admin biasa, tapi tidak diblokir oleh pengaturan tersebut. |
| User non-admin tanpa izin Audit Logs | Dapat melihat audit log pribadi hanya saat **Only admin can access logs** nonaktif. |
| **Settings > Other > Only admin can access logs** aktif | User non-admin tanpa izin Audit Logs tidak dapat mengakses audit log. |

Log pribadi meliputi catatan koneksi dan transfer file di mana perangkat yang saat ini ditugaskan ke pengguna adalah perangkat yang dikontrol atau pengendali, dan catatan di mana pengguna adalah pengendali. Untuk log alarm, log pribadi meliputi catatan untuk perangkat yang ditugaskan ke pengguna atau akun login pengguna. Untuk log operasi console, log pribadi meliputi catatan di mana pengguna adalah operator.

Pakai **Settings > Other > Log Retention (Days)** untuk mengatur berapa lama audit log disimpan. Masukkan `0` untuk menyimpan semua log selamanya. Masukkan angka lebih dari `0` untuk otomatis menghapus log yang lebih lama dari jumlah hari tersebut. Pembersihan berjalan sekali per jam.

## Ekspor audit log

Setiap halaman log punya **Export as csv** di toolbar. File ekspor mengikuti filter aktif di halaman dan memakai nilai waktu yang sama seperti di web console. Setiap ekspor mencakup hingga 1000 catatan, tapi Anda dapat memakai filter **Start Time** untuk mengekspor semua log bertahap.

Anda juga dapat memakai [API token](/docs/id/self-host/rustdesk-server-pro/console/#log-audit-auditspy) dengan `audits.py` untuk query audit log.
