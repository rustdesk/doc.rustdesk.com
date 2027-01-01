---
title: Konsol Web
weight: 10
description: "Gunakan web console RustDesk Server Pro untuk mengelola perangkat, pengguna, izin akses, log audit, dan pengaturan server terpusat melalui port 21114."
keywords: ["rustdesk web console", "web console rustdesk server pro", "rustdesk port 21114", "manajemen perangkat rustdesk", "konsol admin rustdesk"]
---

Web Console RustDesk Server Pro adalah antarmuka administrasi berbasis web terpusat untuk mengelola perangkat, pengguna, izin hak akses, kebijakan keamanan, dan log audit di port `21114`.

## Apa itu Web Console RustDesk Server Pro?

Web console adalah panel kontrol utama untuk instalasi RustDesk Server Pro Anda. Di sinilah administrator mengelola akun pengguna, armada komputer remote, pembagian grup, hak akses, relay tambahan, server email (SMTP), token API, dan pembuatan installer custom client.

## Daftar periksa administrator pertama kali

1. Buka web console di browser pada port `21114` (misal: `http://<ip-server>:21114`).
2. Segera ganti password bawaan akun `admin` demi keamanan.
3. Masukkan kode lisensi Pro Anda jika belum diaktifkan.
4. Konfigurasikan server SMTP jika ingin menggunakan fitur undangan pengguna via email atau verifikasi 2FA via email.
5. Buat akun administrator baru khusus untuk Anda, lalu nonaktifkan atau hapus akun admin default.
6. Atur konfigurasi relay, kebijakan (*Strategy*), dan parameter client sebelum melakukan deployment massal ke pengguna.

## Apa saja yang bisa dilakukan di Web Console?

- Melihat status online dan detail seluruh perangkat yang terhubung.
- Menambah dan mengelompokkan pengguna ke dalam grup departemen (*User Groups*).
- Menentukan aturan kontrol akses (*Permissions*) dan peran kontrol (*Control Roles*).
- Memantau log koneksi aktif, riwayat transfer file, dan alarm keamanan.
- Mengatur konfigurasi SMTP, relay tambahan, dan token API otomatisasi.
- Mengunduh installer kustom (*Custom Client Generator*) dengan konfigurasi server yang sudah tertanam.

## Login Pertama Kali

Secara default, web console berjalan di port 21114. Akses alamat `http://<ip-server>:21114` melalui browser. Masukkan kredensial administrator bawaan:
- **Username**: `admin`
- **Password**: `test1234`

![](/docs/en/self-host/rustdesk-server-pro/console/images/console-login.png)

*Catatan: Sangat disarankan untuk mengonfigurasi reverse proxy SSL (Nginx / IIS) agar web console dapat diakses melalui koneksi aman HTTPS di port 443.*

{{% notice warning %}}
Setelah reverse proxy dikonfigurasi, tutup port TCP `21114`, `21118`, dan `21119` dari internet. Hanya reverse proxy yang memerlukannya. Ikuti [langkah-langkah ini](/docs/id/self-host/rustdesk-server-pro/faq/#close-ports), karena client harus diubah terlebih dahulu.
{{% /notice %}}

Setelah login, segera ganti kata sandi melalui menu profil di sudut kanan atas:

<a name=console-home></a>
![](/docs/en/self-host/rustdesk-server-pro/console/images/console-home.png?v2)

Pengguna non-admin juga dapat login ke web console untuk melihat perangkat miliknya, memeriksa riwayat koneksinya sendiri, atau mengatur profil pribadinya.

## Konfigurasi Otomatis Client

Pada halaman beranda web console, klik tombol **Windows EXE**. Sistem akan menghasilkan nama file installer khusus yang berisi string konfigurasi server Anda.

Untuk client Windows, Anda cukup mengubah nama file installer `rustdesk.exe` menjadi nama file yang dihasilkan tersebut. Saat file dijalankan oleh pengguna, RustDesk akan otomatis membaca pengaturan server dari nama file tanpa perlu memasukkan IP dan Key secara manual (**memerlukan client versi 1.1.9 atau lebih baru**).

Anda dapat menggabungkan metode ini dengan panduan [Konfigurasi Client](/docs/id/self-host/client-configuration/) dan [Deployment Client](/docs/id/self-host/client-deployment/) untuk menyiapkan aplikasi client Anda.

## Pengguna, perangkat, dan grup

### Daftar pengguna

![Daftar pengguna berisi contoh akun, peran, dan grup pengguna, dengan tombol Create dan Invite di bagian atas](/docs/en/self-host/rustdesk-server-pro/console/images/user-list.png)

### Daftar perangkat

![Daftar perangkat dengan Office-PC-01 yang ditugaskan ke morgan dan grup Office PCs, serta opsi Edit di kolom Action](/docs/en/self-host/rustdesk-server-pro/console/images/device-list.png)

### Daftar grup pengguna

Klik nama grup pengguna untuk melihat anggota grup tersebut.

![Daftar grup pengguna yang menunjukkan bahwa anggota Support dapat mengakses perangkat milik pengguna di grup Design, Finance, dan Operations](/docs/en/self-host/rustdesk-server-pro/console/images/user-groups.png)

### Daftar grup perangkat

Klik nama grup perangkat untuk melihat perangkat dalam grup tersebut.

![Daftar grup perangkat yang menunjukkan bahwa grup Support serta pengguna alex dan sam dapat mengakses Office PCs](/docs/en/self-host/rustdesk-server-pro/console/images/device-groups.png)

## Membuat Akun Administrator Baru Selain Akun Default `admin`

{{% notice note %}}
Paket lisensi `Individual` tidak memiliki fitur penambahan akun administrator ini.
{{% /notice %}}

1. Buka menu **Users** di bilah kiri.
2. Buat akun baru dan aktifkan centang **Administrator**.
3. Logout dan login kembali menggunakan akun baru tersebut.
4. Hapus atau nonaktifkan akun bawaan `admin` di halaman **Users**.

## Menambah Pengguna Baru
1. Buka menu **Users** di bilah navigasi kiri.
2. Klik tombol **Create**.
3. Masukkan username, password, dan tentukan grup pengguna yang sesuai.

## Menambah Grup Pengguna & Akses Antar-Grup
1. Buka menu **Groups** di bilah kiri.
2. Klik **Create** untuk membuat grup baru (misal: `IT Support`, `Keuangan`).
3. Setelah dibuat, Anda dapat mengizinkan grup untuk saling mengakses: klik **Edit**.
4. Pilih grup terkait yang ingin diberikan akses (sistem otomatis menambahkannya ke grup terkait).

## Mengatur Multi-Relay Server
1. Buka menu **Settings** → **Relay**.
2. Klik tanda `+` pada bagian **Relay Servers**.
3. Masukkan alamat domain atau IP dari server relay tambahan Anda, lalu tekan <kbd>Enter</kbd>.
4. Anda dapat menambahkan beberapa relay di lokasi geografis berbeda. RustDesk akan otomatis memilih relay terdekat dengan latensi terendah bagi pengguna.

## Memasukkan atau Mengubah Lisensi
1. Buka menu **Settings** → **License**.
2. Klik **Edit**, lalu tempel (*paste*) kode lisensi yang Anda beli.
3. Klik **OK** untuk menyimpan.

## Melihat Log (Viewing Logs)
Pada bilah navigasi kiri, klik **Logs**. Konsol menyajikan log koneksi, log transfer file, log alarm keamanan, dan log operasi konsol (audit); Anda juga dapat mencari dan mengekspornya melalui API `audits.py`.

Server Pro mendukung **retensi log audit yang dapat dikonfigurasi** pada **Settings > Other > Log Retention (Days)**. Nilai `0` akan menyimpan log selamanya; nilai angka positif akan menghapus data yang lebih lama dari jumlah hari tersebut secara otomatis setiap satu jam sekali. Atur jangka waktu sesuai kebijakan retensi organisasi Anda dan kelola pencadangan atau salinan ekspor secara terpisah. Pelajari selengkapnya di [visibilitas dan retensi log](/docs/id/self-host/rustdesk-server-pro/audit-logs/#visibilitas-dan-retensi-log).

## Konfigurasi Server Email (SMTP)
Contoh menggunakan akun Gmail:
1. Buka menu **Settings** → **SMTP**.
2. Alamat SMTP: `smtp.gmail.com`.
3. Port SMTP: `587`.
4. Akun Email: alamat email Anda (misal: `myrustdeskserver@gmail.com`).
5. Password: kata sandi aplikasi (*App Password*) dari Google.
6. Dari (*From*): alamat email pengirim.
7. Klik **Check** untuk menguji pengiriman email dan menyimpan pengaturan.

## Menugaskan Perangkat ke User, Grup, atau Strategi via Web Console

Kolom User adalah Pengguna RustDesk yang sedang login pada perangkat atau yang ditugaskan ke perangkat dengan mengklik **Edit** di samping perangkat, lalu memilih pengguna pada menu drop-down **User**.  
Anda juga dapat menugaskan banyak perangkat sekaligus ke pengguna dengan mengklik **More → Assign Devices** pada **User List**.

Untuk menambahkan perangkat ke grup perangkat, klik **Edit** di samping perangkat pada **Device List** dan ubah kolom **Group**, atau buka daftar **Device Groups**, klik nama grup perangkat, dan sesuaikan perangkat di dalam grup tersebut.

Untuk menerapkan strategi kebijakan ke perangkat, arahkan kursor ke sisi kanan daftar **Strategy** dan klik **Edit Devices**, **Edit Users**, atau **Edit Device Groups** pada menu untuk menambahkan perangkat, perangkat pengguna, atau perangkat grup perangkat ke strategi yang dipilih.

---

## API Token

Anda harus membuka menu **Settings → Tokens → Create** terlebih dahulu untuk membuat token dengan izin yang diperlukan: **Device, Audit Log, User, Group, Strategy, Address Book, Admin Role, Control Role**.

Setelah dibuat, Anda dapat menggunakan token ini melalui **command line** atau **Python CLI** untuk menjalankan tindakan sesuai izin yang diberikan.

### Konfigurasi Perangkat via Command Line (`--assign`)

Anda juga dapat melakukan konfigurasi menggunakan file executable RustDesk dengan parameter `--assign`.  
Ini memungkinkan Anda menetapkan pengguna, strategi, buku alamat, atau grup perangkat secara langsung melalui baris perintah (*command line*).

**Contoh:**  

```bash
"C:\Program Files\RustDesk\rustdesk.exe" --assign --token <token_yang_dibuat> --user_name <username>
```

#### Parameter yang didukung

| Parameter | Deskripsi | RustDesk Server Pro | RustDesk Client |
| --- | --- | --- | --- |
| `--user_name <username>` | Menugaskan pengguna ke perangkat | | |
| `--strategy_name <strategyname>` | Menugaskan strategi kebijakan ke perangkat | | |
| `--address_book_name <addressbookname>` | Menugaskan perangkat ke buku alamat | | |
| `--address_book_tag <addressbooktag>` | Menugaskan dengan tag buku alamat | | |
| `--address_book_alias <alias>` | Menugaskan dengan nama alias buku alamat | 1.5.8 | 1.4.1 |
| `--address_book_password <password>` | Mengatur kata sandi untuk entri buku alamat | 1.6.6 | 1.4.3 |
| `--address_book_note <note>` | Mengatur catatan untuk entri buku alamat | 1.6.6 | 1.4.3 |
| `--device_group_name <devicegroupname>` | Menugaskan perangkat ke grup perangkat | | |
| `--note <note>` | Menambahkan catatan ke perangkat | 1.6.6 | 1.4.3 |
| `--device_username <device_username>` | Mengatur username sistem pada perangkat | 1.6.6 | 1.4.3 |
| `--device_name <device_name>` | Mengatur nama perangkat | 1.6.6 | 1.4.3 |
| [`--deploy`](/docs/id/self-host/client-deployment/#explicit-deployment-for-new-devices) | Mendaftarkan perangkat baru saat fitur **Require deployment for new devices** aktif. Memerlukan token API dengan izin **Devices** yang disetel ke **Read and write**. | 1.8.3 | 1.4.7 |

Baris perintah di Windows secara default tidak menampilkan teks output. Untuk melihat outputnya, jalankan seperti ini: `"C:\Program Files\RustDesk\rustdesk.exe" <arg1> <arg2> ... | more` atau `"C:\Program Files\RustDesk\rustdesk.exe" <arg1> <arg2> ... | Out-String` (lihat [diskusi GitHub ini](https://github.com/rustdesk/rustdesk/discussions/6377#discussioncomment-8094952)).

### Tool Skrip Manajemen Python (Python CLI)

#### Manajemen Pengguna (`users.py`)

**Bantuan perintah:**  
`./users.py -h`

**Melihat daftar pengguna:**  
`./users.py --url <url> --token <token> view [--name <username>] [--group_name <group_name>]`

**Filter pencarian:**  
- `--name`: username (pencarian mirip / *fuzzy search*)
- `--group_name`: grup pengguna (pencarian persis / *exact match*)

**Contoh:**  
`./users.py --url https://example.com --token <token> view --group_name Default`

**Operasi dasar:**

- **Menonaktifkan pengguna:**  
  `./users.py --url <url> --token <token> disable --name testuser`

- **Mengaktifkan pengguna:**  
  `./users.py --url <url> --token <token> enable --name testuser`

- **Menghapus pengguna:**  
  `./users.py --url <url> --token <token> delete --name testuser`

**Pembuatan dan undangan pengguna:**

- **Membuat pengguna baru:**  
  `./users.py --url <url> --token <token> new --name username --password 'password123' --group_name Default [--email user@example.com] [--note "catatan"]`
  
  Wajib: `--name`, `--password`, `--group_name`  
  Opsional: `--email`, `--note`

- **Mengundang pengguna via email:**  
  `./users.py --url <url> --token <token> invite --email user@example.com --name username --group_name Default [--note "catatan"]`
  
  Wajib: `--email`, `--name`, `--group_name`  
  Opsional: `--note`

**Operasi 2FA dan keamanan:**

- **Mewajibkan 2FA:**  
  `./users.py --url <url> --token <token> enable-2fa-enforce --name username --web-console-url <console_url>`
  
  Wajib: `--web-console-url`

- **Membatalkan kewajiban 2FA:**  
  `./users.py --url <url> --token <token> disable-2fa-enforce --name username [--web-console-url <console_url>]`
  
  Opsional: `--web-console-url`

- **Reset 2FA:**  
  `./users.py --url <url> --token <token> reset-2fa --name username`

- **Menonaktifkan verifikasi email:**  
  `./users.py --url <url> --token <token> disable-email-verification --name username`

- **Keluarkan paksa (Force logout):**  
  `./users.py --url <url> --token <token> force-logout --name username`

**Catatan:**
- Saat menjalankan tindakan pada banyak pengguna (sesuai filter), Anda akan diminta konfirmasi.
- Jika tidak ada pengguna yang cocok dengan filter, terminal akan menampilkan "Found 0 users".

---

#### Manajemen Grup Pengguna (`user-groups.py`)

**Bantuan perintah:**  
`./user-groups.py -h`

**Melihat daftar grup pengguna:**  
`./user-groups.py --url <url> --token <token> view [--name <group_name>]`

**Contoh:**  
`./user-groups.py --url https://example.com --token <token> view --name "Sales Team"`

**Operasi grup:**

- **Membuat grup pengguna:**  
  `./user-groups.py --url <url> --token <token> add --name "NamaGrup" [--note "deskripsi"] [--accessed-from '<json>'] [--access-to '<json>']`
  
  Contoh dengan kontrol akses:  
  `./user-groups.py --url <url> --token <token> add --name "Engineering" --accessed-from '[{"type":0,"name":"Managers"}]' --access-to '[{"type":1,"name":"DevServers"}]'`

- **Memperbarui grup pengguna:**  
  `./user-groups.py --url <url> --token <token> update --name "NamaGrup" [--new-name "NamaBaru"] [--note "catatan baru"] [--accessed-from '<json>'] [--access-to '<json>']`

- **Menghapus grup pengguna:**  
  `./user-groups.py --url <url> --token <token> delete --name "NamaGrup"`
  
  Mendukung beberapa nama yang dipisahkan koma: `--name "Grup1,Grup2,Grup3"`

**Manajemen pengguna di dalam grup:**

- **Melihat pengguna dalam grup:**  
  `./user-groups.py --url <url> --token <token> view-users [--name <group_name>] [--user-name <username>]`
  
  Filter:
  - `--name`: nama grup (pencarian persis, opsional)
  - `--user-name`: username (pencarian mirip, opsional)
  
  Contoh:  
  `./user-groups.py --url <url> --token <token> view-users --name Default --user-name john`

- **Menambahkan pengguna ke grup:**  
  `./user-groups.py --url <url> --token <token> add-users --name "NamaGrup" --users "user1,user2,user3"`

**Parameter kontrol akses:**

- `--accessed-from`: JSON array yang menentukan siapa saja yang dapat mengakses grup pengguna ini
  - Tipe 0 = Grup Pengguna (misal: `[{"type":0,"name":"Admins"}]`)
  - Tipe 2 = Pengguna perorangan (misal: `[{"type":2,"name":"john"}]`)

- `--access-to`: JSON array yang menentukan apa saja yang dapat diakses oleh grup pengguna ini
  - Tipe 0 = Grup Pengguna (misal: `[{"type":0,"name":"Support"}]`)
  - Tipe 1 = Grup Perangkat (misal: `[{"type":1,"name":"Servers"}]`)

**Kebutuhan izin token:**
- Perintah `view/add/update/delete/add-users` memerlukan **User Group Permission**
- Perintah `view-users` memerlukan **User Permission**

---

#### Manajemen Peran Admin (`admin-roles.py`)

Token harus milik administrator penuh dan memiliki izin baca atau baca/tulis **Admin Role**. Perintah yang memeriksa username atau menampilkan anggota peran juga memerlukan izin baca **User**.

**Melihat peran admin:**

```bash
# Menampilkan daftar peran, dapat difilter berdasarkan nama atau tipe
./admin-roles.py --url <url> --token <token> view [--name <role_name>] [--type global|individual|group]

# Melihat satu peran berdasarkan GUID
./admin-roles.py --url <url> --token <token> view --guid <role_guid>
```

**Membuat peran admin:**

```bash
# Peran Global
./admin-roles.py --url <url> --token <token> add \
  --name "Support Admin" --type global \
  --permissions "users.view,devices.view,audits.view" --note "Read-only support"

# Peran Berbasis Grup (Group-scoped)
./admin-roles.py --url <url> --token <token> add \
  --name "Support Scope" --type group \
  --permissions "users.view,devices.view,devices.enable_disable" \
  --user-groups "Support" --device-groups "Servers" --unassigned
```

Tipe peran tidak dapat diubah setelah dibuat. Parameter `--permissions` menerima nama izin yang dipisahkan koma, ID desimal, atau ID berawalan `0x`. Server akan menolak izin yang tidak valid untuk tipe peran yang dipilih.

| Area | Izin | Tipe peran yang valid |
| --- | --- | --- |
| Users | `users.view` (`257`); `users.create` (`259`); `users.invite` (`260`); `users.delete` (`261`); `users.enable_disable` (`262`); `users.edit_email` (`263`); `users.edit_password` (`264`); `users.edit_note` (`265`); `users.manage_2fa` (`266`); `users.force_logout` (`267`); `users.change_strategy` (`269`); `users.change_control_role` (`270`); `users.edit_display_name` (`271`) | global, group |
| Users | `users.change_group` (`268`) | global |
| Devices | `devices.view` (`513`) | global, group |
| Devices | `devices.enable_disable` (`515`); `devices.delete` (`516`); `devices.edit_info` (`517`); `devices.change_strategy` (`520`) | global, individual, group |
| Devices | `devices.assign_to_user` (`518`); `devices.change_group` (`519`) | global |
| User groups | `user_groups.view` (`769`); `user_groups.edit` (`770`) | global |
| Device groups | `device_groups.view` (`1025`); `device_groups.edit` (`1026`); `device_groups.change_strategy` (`1027`) | global |
| Audits | `audits.view` (`1281`); `audits.edit` (`1282`) | global, individual |
| Strategies | `strategies.view` (`1537`); `strategies.edit` (`1538`) | global |
| Custom clients | `custom_clients.view` (`1793`); `custom_clients.edit` (`1794`) | global |
| Control roles | `control_roles.view` (`2049`); `control_roles.edit` (`2050`) | global |

**Memperbarui atau menghapus peran admin:**

```bash
./admin-roles.py --url <url> --token <token> update --name "Support Admin" \
  [--new-name "Helpdesk Admin"] [--note "catatan baru"] [--permissions "users.view,devices.view"] \
  [--user-groups "Support"] [--device-groups "Servers"] [--unassigned|--no-unassigned]

./admin-roles.py --url <url> --token <token> delete --name "Support Admin"
```

**Mengelola anggota peran:**

```bash
./admin-roles.py --url <url> --token <token> view-users --name "Support Admin"
./admin-roles.py --url <url> --token <token> add-users --name "Support Admin" --users "user1,user2"
./admin-roles.py --url <url> --token <token> remove-users --name "Support Admin" --users "user1,user2"
```

---

#### Manajemen Peran Kontrol (`control-roles.py`)

Token memerlukan izin baca atau baca/tulis **Control Role**. Perintah yang memeriksa username atau menampilkan anggota peran juga memerlukan izin baca **User**.

**Melihat peran kontrol:**

```bash
./control-roles.py --url <url> --token <token> view [--name <role_name>] [--status enabled|disabled]
./control-roles.py --url <url> --token <token> view --guid <role_guid>
```

**Membuat, memperbarui, menghapus, mengaktifkan, atau menonaktifkan peran:**

```bash
./control-roles.py --url <url> --token <token> add --name "Contractors" [--note "Akses terbatas"]
./control-roles.py --url <url> --token <token> update --name "Contractors" [--new-name "Vendors"] [--note "catatan baru"]
./control-roles.py --url <url> --token <token> delete --name "Contractors"
./control-roles.py --url <url> --token <token> enable --name "Contractors"
./control-roles.py --url <url> --token <token> disable --name "Contractors"
```

Peran baru yang dibuat dengan skrip ini belum memiliki izin kontrol di dalamnya. Konfigurasikan izinnya di web console sebelum menugaskan pengguna.

**Mengelola anggota peran kontrol:**

```bash
./control-roles.py --url <url> --token <token> view-users --name "Contractors"
./control-roles.py --url <url> --token <token> assign-users --name "Contractors" --users "user1,user2"
./control-roles.py --url <url> --token <token> remove-users --users "user1,user2"
```

---

#### Manajemen Grup Perangkat (`device-groups.py`)

**Bantuan perintah:**  
`./device-groups.py -h`

**Melihat daftar grup perangkat:**  
`./device-groups.py --url <url> --token <token> view [--name <group_name>]`

**Contoh:**  
`./device-groups.py --url https://example.com --token <token> view`

**Operasi grup perangkat:**

- **Membuat grup perangkat:**  
  `./device-groups.py --url <url> --token <token> add --name "NamaGrup" [--note "deskripsi"] [--accessed-from '<json>']`
  
  Contoh:  
  `./device-groups.py --url <url> --token <token> add --name "Production" --accessed-from '[{"type":0,"name":"Admins"}]'`

- **Memperbarui grup perangkat:**  
  `./device-groups.py --url <url> --token <token> update --name "NamaGrup" [--new-name "NamaBaru"] [--note "catatan baru"] [--accessed-from '<json>']`

- **Menghapus grup perangkat:**  
  `./device-groups.py --url <url> --token <token> delete --name "NamaGrup"`

**Manajemen perangkat di dalam grup:**

- **Melihat perangkat dalam grup:**  
  `./device-groups.py --url <url> --token <token> view-devices [filter]`
  
  Filter yang tersedia:
  - `--name`: nama grup perangkat (pencarian persis)
  - `--id`: ID perangkat (pencarian mirip)
  - `--device-name`: nama perangkat (pencarian mirip)
  - `--user-name`: username/pemilik (pencarian mirip)
  - `--device-username`: username yang login di perangkat (pencarian mirip)

- **Menambahkan perangkat ke grup:**  
  `./device-groups.py --url <url> --token <token> add-devices --name "NamaGrup" --ids "deviceid1,deviceid2"`

- **Menghapus perangkat dari grup:**  
  `./device-groups.py --url <url> --token <token> remove-devices --name "NamaGrup" --ids "deviceid1,deviceid2"`

**Kebutuhan izin token:**
- Perintah `view/add/update/delete/add-devices/remove-devices` memerlukan **Device Group Permission**
- Perintah `view-devices` memerlukan **Device Permission**

---

#### Manajemen Perangkat (`devices.py`)

**Bantuan perintah:**  
`./devices.py -h`

**Melihat daftar perangkat:**  
`./devices.py --url <url> --token <token> view [--id <device_id>] [--device_name <device_name>] [--user_name <user_name>] [--group_name <group_name>] [--device_group_name <device_group_name>] [--offline_days <days>]`

**Operasi perangkat:**  
Kata `view` dapat diganti dengan `enable`, `disable`, `delete`, atau `assign`.

**Contoh (menugaskan perangkat ke user):**  
`./devices.py --url https://example.com --token <token> assign --device_name PC01 --assign_to user_name=mike`

---

#### Manajemen Buku Alamat (`ab.py`)

**Bantuan perintah:**  
`./ab.py -h`

**Melihat buku alamat bersama:**  
`./ab.py --url <url> --token <token> view-ab [--ab-name <address_book_name>]`

**Mendapatkan GUID buku alamat pribadi:**  
`./ab.py --url <url> --token <token> get-personal-ab`

**Menambah buku alamat bersama:**  
`./ab.py --url <url> --token <token> add-ab --ab-name <name> [--note <note>] [--password <password>]`

**Memperbarui atau menghapus buku alamat bersama:**  
`./ab.py --url <url> --token <token> update-ab --ab-guid <guid> [--ab-update-name <new_name>] [--note <note>]`  
`./ab.py --url <url> --token <token> delete-ab --ab-guid <guid>`

**Melihat perangkat dalam buku alamat:**  
`./ab.py --url <url> --token <token> view-peer --ab-guid <guid> [--peer-id <peer_id>] [--alias <alias>]`

**Menambah, memperbarui, atau menghapus perangkat:**  
`./ab.py --url <url> --token <token> add-peer --ab-guid <guid> --peer-id <peer_id> [--alias <alias>] [--note <note>] [--tags tag1,tag2]`  
`./ab.py --url <url> --token <token> update-peer --ab-guid <guid> --peer-id <peer_id> [--alias <alias>] [--note <note>] [--tags tag1,tag2]`  
`./ab.py --url <url> --token <token> delete-peer --ab-guid <guid> --peer-id <peer_id>`

**Manajemen tag:**  
`./ab.py --url <url> --token <token> view-tag --ab-guid <guid>`  
`./ab.py --url <url> --token <token> add-tag --ab-guid <guid> --tag-name <name> [--tag-color 0xFF00FF00]`  
`./ab.py --url <url> --token <token> update-tag --ab-guid <guid> --tag-name <name> --tag-color 0xFFFF0000`  
`./ab.py --url <url> --token <token> delete-tag --ab-guid <guid> --tag-name <name>`

**Manajemen aturan akses pembagian:**  
`./ab.py --url <url> --token <token> view-rule --ab-guid <guid>`  
`./ab.py --url <url> --token <token> add-rule --ab-guid <guid> [--rule-type user|group|everyone] [--rule-user <user>] [--rule-group <group>] --rule-permission ro|rw|full`  
`./ab.py --url <url> --token <token> update-rule --rule-guid <rule_guid> --rule-permission rw`  
`./ab.py --url <url> --token <token> delete-rule --rule-guid <rule_guid>`

**Contoh (menambah aturan hanya-lihat untuk user "mike"):**  
`./ab.py --url https://example.com --token <token> add-rule --ab-guid <guid> --rule-user mike --rule-permission ro`

---

#### Manajemen Strategi Kebijakan (`strategies.py`)

**Bantuan perintah:**  
`./strategies.py -h`

**Melihat daftar semua strategi:**  
`./strategies.py --url <url> --token <token> list`

**Melihat strategi tertentu:**  
```bash
# Berdasarkan nama
./strategies.py --url <url> --token <token> view --name "Default"

# Berdasarkan GUID
./strategies.py --url <url> --token <token> view --guid "01983006-fcca-7c12-9a91-b1df483c6073"
```

**Mengaktifkan atau menonaktifkan strategi:**  
```bash
./strategies.py --url <url> --token <token> enable --name "NamaStrategi"
./strategies.py --url <url> --token <token> disable --name "NamaStrategi"
```

**Menerapkan strategi ke perangkat, pengguna, atau grup perangkat:**  
```bash
# Menerapkan ke perangkat (berdasarkan ID perangkat)
./strategies.py --url <url> --token <token> assign --name "Default" --peers "1849118658,1337348840"

# Menerapkan ke pengguna (berdasarkan username)
./strategies.py --url <url> --token <token> assign --name "Default" --users "admin,user1"

# Menerapkan ke grup perangkat (berdasarkan nama grup)
./strategies.py --url <url> --token <token> assign --name "Default" --device-groups "device_group1,Production"
```

**Mencabut penerapan strategi:**  
```bash
./strategies.py --url <url> --token <token> unassign --peers "1849118658,1337348840"
./strategies.py --url <url> --token <token> unassign --users "admin"
./strategies.py --url <url> --token <token> unassign --device-groups "device_group1"
```

---

#### Log Audit (`audits.py`)

**Bantuan perintah:**  
`./audits.py -h`

**Melihat audit koneksi:**  
`./audits.py --url <url> --token <token> view-conn [--remote <peer_id>] [--conn-type <type>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Melihat audit transfer file:**  
`./audits.py --url <url> --token <token> view-file [--remote <peer_id>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Melihat audit alarm keamanan:**  
`./audits.py --url <url> --token <token> view-alarm [--device <device_id>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Melihat audit konsol:**  
`./audits.py --url <url> --token <token> view-console [--operator <username>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Filter pencarian:**  
- `--remote`: ID Perangkat lawan (untuk audit koneksi atau file)  
- `--conn-type`: 0=Remote Desktop, 1=File Transfer, 2=Port Transfer, 3=View Camera, 4=Terminal  
- `--device`: ID Perangkat (untuk audit alarm)  
- `--operator`: Username operator (untuk audit konsol)  
- `--created-at`: Filter waktu lokal, misal "2025-09-16 14:15:57"  
- `--days-ago`: Filter data yang lebih baru dari sekian hari lalu  
- `--page-size` / `--current`: Paginasi halaman  

**Contoh:**  
`./audits.py --url https://example.com --token <token> view-conn --remote 123456789 --days-ago 7`

##### Memutus koneksi aktif

Endpoint `POST /api/audits/disconnect` memerlukan RustDesk Server Pro 1.8.9 atau yang lebih baru. Pastikan `./audits.py -h` menampilkan perintah `disconnect`. Untuk token API administrator, atur **Audit Log Permission** ke **Read and write** (`audits: rw`).

Di keluaran `view-conn`, cari koneksi yang ingin diputus dan pastikan entri tersebut menunjukkan `"running": true`. Gunakan nilai `guid` dari entri itu sebagai argumen `--audit-guid` (alias `--guid`).

`./audits.py --url <url> --token <token> disconnect --audit-guid <guid>`

Skrip mengirim `{"audit_guid": "<guid>"}` dan hanya melaporkan keberhasilan jika server mengembalikan `{"succ": true}`.

## Mencari Perangkat di Web Console
1. Buka menu **Devices**.
2. Masukkan ID atau nama perangkat pada kolom pencarian dan klik **Query** atau tekan <kbd>Enter</kbd>.
3. Gunakan tanda persen (`%`) sebagai wildcard di awal atau akhir kata untuk pencarian parsial (misal: `PC-Kasir%`).
