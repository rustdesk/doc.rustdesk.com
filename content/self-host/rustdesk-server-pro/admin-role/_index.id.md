---
title: Peran Admin
weight: 20
description: "Gunakan Peran Admin di RustDesk Server Pro untuk mendelegasikan izin pengelolaan pengguna, perangkat, strategi, peran kontrol, dan menu web console secara terarah."
keywords: ["rustdesk admin role", "admin delegasi rustdesk", "izin rustdesk server pro", "manajemen peran rustdesk", "peran web console rustdesk"]
---

Gunakan **Peran Admin (*Admin Role*)** saat Anda perlu mendelegasikan sebagian wewenang manajemen di RustDesk Server Pro kepada staf IT, pimpinan cabang, atau tim helpdesk tanpa harus memberikan hak akses Super Administrator penuh.

Admin Role memungkinkan administrator utama membatasi menu apa saja yang bisa dilihat dan diubah oleh pengguna tertentu di web console—baik untuk skala global seluruh perusahaan, perangkat pribadi saja, maupun terbatas pada grup departemen tertentu.

## Kapan sebaiknya menggunakan Peran Admin?

Gunakan fitur ini ketika operasional harian memerlukan delegasi tugas:
- Tim helpdesk tingkat 1 (L1 Support) yang hanya boleh mereset 2FA atau melihat status online perangkat.
- IT Administrator Cabang yang hanya boleh mengelola pengguna dan komputer di kantor cabangnya sendiri.
- Tim Audit Keamanan yang hanya diberi hak membaca log koneksi tanpa wewenang mengubah setelan server.

## Ringkasan penting

- Admin Role mendelegasikan izin akses web console secara spesifik.
- Tidak menggantikan peran akun Super Administrator.
- Seorang pengguna dapat memiliki beberapa Admin Role sekaligus.
- Hak akses akhir yang berlaku adalah gabungan (*union*) dari seluruh Admin Role yang diberikan ke pengguna tersebut.
- Pengguna non-admin tidak akan pernah bisa mengubah atau menghapus akun administrator.

## Tiga Tipe Peran Admin

| Tipe Peran | Cakupan (*Scope*) | Keterangan |
| --- | --- | --- |
| **Global** | Seluruh Perusahaan | Mengelola seluruh sumber daya dan perangkat di seluruh sistem tanpa batasan grup |
| **Individual** | Perangkat Pribadi | Hanya dapat mengelola perangkat milik dirinya sendiri dan melihat log koneksi pribadinya |
| **Group Scoped** | Berbasis Grup | Dibatasi secara ketat hanya untuk pengguna dan komputer di dalam grup yang dipilih |

### Detail Peran Berbasis Grup (Group Scoped)

| Izin yang Dipilih | Berlaku Untuk |
| --- | --- |
| **Izin Pengguna (Users)** | Berlaku untuk user yang terdaftar di dalam grup pengguna yang ditentukan |
| **Izin Perangkat (Devices)** | Berlaku untuk perangkat dari: <ul><li>Grup perangkat yang dipilih</li><li>Perangkat milik user di dalam grup pengguna terpilih</li><li>Perangkat tanpa grup (*Unassigned*, jika dicentang)</li></ul> |

## Aturan Izin Akses

1. **Izin Edit Otomatis Menyertakan Izin Lihat**: Setiap izin modifikasi (seperti Edit/Enable/Delete) otomatis memberikan hak untuk melihat (*View*) data tersebut.
2. **Izin Edit Resource Tidak Otomatis Mencakup Penugasan**: Izin mengedit Grup atau Strategi hanya mengizinkan pengubahan data strategi itu sendiri, bukan menugaskannya ke komputer. Untuk menugaskan strategi ke komputer, dibutuhkan izin *Update Strategy*.
3. **Izin Lihat Resource Tidak Otomatis Melihat Anggota di Dalamnya**: Izin melihat daftar grup perangkat hanya menampilkan nama-nama grup, bukan daftar komputer di dalamnya (kecuali user juga memiliki izin *Devices View*).

{{% notice note %}}
Membaca perangkat untuk buku alamat tidak dibatasi oleh Admin Role. Tab perangkat yang dapat diakses di client hanya dikontrol oleh pengaturan **Settings → Others → Disable retrieving accessible devices** di console, dan juga tidak dibatasi oleh Admin Role.
{{% /notice %}}

## Langkah Pembuatan & Penugasan Peran

### 1. Membuat Peran Baru
1. Masuk ke menu **Admin Roles** di web console, lalu klik **Create**.
2. Masukkan **Nama Peran** (misalnya `Helpdesk Cabang Surabaya`).
3. Pilih **Tipe Peran** (Global, Individual, atau Group Scoped). Jika memilih Group Scoped, pilih grup mana saja yang masuk ke dalam wewenang peran ini.
4. Centang daftar izin akses yang ingin diberikan, lalu klik Simpan.

![Form nama dan tipe peran](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-name.png)
![Pilihan izin akses peran](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-permission.png)

### 2. Menugaskan Peran ke Pengguna
Ada dua cara:
1. Melalui menu **Users** → Klik **Edit** pada akun target → Pilih peran di kolom **Admin Roles**.
2. Melalui menu **Admin Roles** → Klik jumlah pengguna atau tombol **Assign Users** → Tambahkan pengguna yang diinginkan.

![Penugasan peran di halaman user](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-user-page.png)
![Penugasan user di halaman admin roles](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-role-page.png)

{{% notice note %}}
Seorang pengguna dapat memiliki beberapa Admin Role sekaligus. Hak akses dari seluruh peran yang ditugaskan akan digabungkan (*union*).
{{% /notice %}}

## Mengelola beberapa departemen pada satu server

Dalam lingkungan multitenan, beberapa departemen berbagi satu instalasi RustDesk Server Pro dan mengelola pengguna serta perangkat masing-masing secara mandiri. Dalam contoh universitas ini, tim TI pusat tetap memiliki hak administrator penuh dan menggunakan peran dengan cakupan grup untuk membatasi wewenang administrator Kimia dan Fisika pada grup pengguna dan perangkat departemen masing-masing.

### Mengatur akses tiap departemen

1. Di **Groups → User Groups**, buat satu grup pengguna untuk setiap departemen dan tambahkan staf departemen tersebut.

   ![Grup pengguna untuk Departemen Kimia, Departemen Fisika, mitra layanan, dan tim TI pusat. Tanda silang merah menunjukkan bahwa koneksi dalam grup dinonaktifkan.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-user-groups.png)

2. Di **Groups → Device Groups**, kelompokkan perangkat yang memerlukan aturan akses yang sama. Departemen Kimia memiliki dua grup, *Chemistry Teaching Lab* dan *Chemistry NMR*. Departemen Fisika memiliki satu grup, *Physics Optics Lab*.
3. Di **Devices**, masukkan setiap perangkat laboratorium ke grup perangkat yang sesuai. Kosongkan kolom **User** untuk perangkat bersama ini agar grup perangkat menentukan siapa yang boleh terhubung.
4. Edit setiap grup perangkat dan pilih grup departemen yang berwenang di **Allow connections from user groups**. Untuk penyedia layanan eksternal, tambahkan akun teknisi di **Allow connections from users** hanya pada grup yang menjadi tanggung jawabnya. Dalam contoh ini, `nmr.service` memiliki akses ke *Chemistry NMR*, yang hanya berisi konsol spektrometer NMR.

![Aturan akses mengizinkan staf kimia terhubung ke kedua laboratorium kimia, staf fisika ke laboratorium optik, dan nmr.service hanya ke Chemistry NMR.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-device-access.png)

Daftar kontrol akses (ACL) ini mengatur koneksi jarak jauh. Untuk mengetahui cara lain menetapkan perangkat dan pengaruhnya terhadap akses, lihat [Kontrol Akses](/docs/id/self-host/rustdesk-server-pro/permissions/#izin-akses-perangkat).

### Mendelegasikan pengelolaan konsol

Di **Roles → Admin Roles**, buat dua peran bertipe **Group Scoped** untuk setiap departemen. Pilih grup dan izin yang diperlukan masing-masing administrator.

| Contoh peran | Cakupan | Izin |
| --- | --- | --- |
| Chemistry Device Admin | Di **Device Groups**, pilih hanya *Chemistry Teaching Lab* dan *Chemistry NMR*. | Di **Devices**, pilih **View**, **Enable/Disable**, dan **Edit Info**. |
| Chemistry User Admin | Di **User Groups**, pilih hanya *Chemistry*. | Di **Users**, pilih **View**, **Enable/Disable**, dan **Edit Email**. |

Untuk Departemen Fisika, batasi peran pengelola perangkat pada *Physics Optics Lab* dan peran pengelola pengguna pada *Physics*.

![Empat Admin Role bertipe Group Scoped menampilkan grup perangkat atau pengguna serta izin yang dipilih untuk tiap departemen.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-admin-scopes.png)

Gunakan **Assign Users** pada setiap peran untuk memberikannya kepada staf yang bertanggung jawab. Dalam contoh ini, Alex Chen mengelola perangkat Departemen Kimia dan Robin Lee mengelola akun pengguna departemen tersebut. Akun **University Central IT** tetap berstatus **Administrator** dan dapat mengelola seluruh instalasi.

![Halaman Users menampilkan administrator TI pusat, penerima keempat peran departemen, serta akun teknisi NMR yang tidak memiliki Admin Role.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-role-assignments.png)

## Referensi Izin Akses Lengkap

### Izin Global (Global Permissions)

| Izin | Deskripsi |
| --- | --- |
| Users-View | Melihat informasi daftar seluruh pengguna. |
| Users-Create | Membuat akun pengguna non-administrator secara langsung. |
| Users-Invite | Mengundang pengguna baru melalui email. |
| Users-Delete | Menghapus pengguna non-admin. Pengguna harus dinonaktifkan terlebih dahulu sebelum dapat dihapus. |
| Users-Enable/Disable | Mengaktifkan atau menonaktifkan pengguna non-admin. |
| Users-Edit Email | Mengubah alamat email pengguna non-admin. |
| Users-Edit Password | Mengubah kata sandi pengguna non-admin. |
| Users-Edit Note | Mengubah catatan pada akun pengguna non-admin. |
| Users-Manage 2FA | Mengelola verifikasi login pengguna non-admin (wajibkan 2FA, reset 2FA, atau matikan verifikasi email). |
| Users-Force Logout | Mengeluarkan (*force logout*) pengguna non-admin dari semua perangkat. |
| Users-Update Group | Mengubah grup pengguna non-admin. |
| Users-Update Strategy | Mengubah strategi kebijakan pengguna non-admin. |
| Users-Update Control Role | Mengubah peran kontrol (*Control Role*) pengguna non-admin. |
| Devices-View | Melihat daftar seluruh perangkat. |
| Devices-Enable/Disable | Mengaktifkan atau menonaktifkan perangkat apa pun. |
| Devices-Delete | Menghapus perangkat. Perangkat harus dinonaktifkan terlebih dahulu sebelum dapat dihapus. |
| Devices-Edit Info | Mengubah nama perangkat, username OS perangkat, dan catatan perangkat. |
| Devices-Assign to User | Menugaskan perangkat apa pun ke pengguna mana pun. |
| Devices-Update Group | Mengubah grup dari perangkat apa pun. |
| Devices-Update Strategy | Mengubah strategi dari perangkat apa pun. |
| User Groups-View | Melihat daftar seluruh grup pengguna. Jika memiliki izin Users View, dapat melihat anggotanya. |
| User Groups-Edit | Membuat, mengedit, dan menghapus grup pengguna (tidak termasuk mengubah anggotanya). |
| Device Groups-View | Melihat daftar seluruh grup perangkat. |
| Device Groups-Edit | Membuat, mengedit, dan menghapus grup perangkat (termasuk izin Update Strategy untuk grup). |
| Device Groups-Update Strategy | Mengubah strategi pada grup perangkat apa pun. |
| Audit Logs-View | Membaca seluruh log audit dan mengedit catatan, bahkan saat opsi "Only admin can access logs" aktif. |
| Audit Logs-Edit | Dapat memutuskan koneksi aktif yang sedang berjalan. |
| Strategies-View | Membaca strategi kebijakan apa pun. |
| Strategies-Edit | Membuat, mengedit, dan menghapus strategi. |
| Control Roles-View | Membaca peran kontrol (*Control Role*) apa pun. |
| Control Roles-Edit | Membuat, mengedit, dan menghapus peran kontrol. |
| Custom Clients-View | Melihat daftar installer kustom dan mengunduh filenya. |
| Custom Clients-Edit | Membuat, mengedit, dan menghapus installer custom client. |

### Izin Individual (Individual Permissions)

| Izin | Deskripsi |
| --- | --- |
| Devices-View | Melihat daftar perangkat milik pengguna itu sendiri. |
| Devices-Enable/Disable | Mengaktifkan atau menonaktifkan perangkat miliknya sendiri. |
| Devices-Delete | Menghapus perangkat miliknya sendiri. |
| Devices-Edit Info | Mengubah nama, username OS, dan catatan perangkat miliknya. |
| Devices-Update Strategy | Mengubah strategi pada perangkat miliknya. |
| Audit Logs-View | Membaca log audit pribadi miliknya. |
| Audit Logs-Edit | Dapat memutuskan koneksi aktif pada perangkat miliknya. |

### Izin Berbasis Grup (Group Scoped Permissions)

| Izin | Deskripsi |
| --- | --- |
| Users-View | Melihat daftar pengguna di dalam grup yang ditugaskan. |
| Users-Create | Membuat pengguna non-admin di dalam grup terpilih. |
| Users-Invite | Mengundang pengguna via email di dalam grup terpilih. |
| Users-Delete | Menghapus pengguna di dalam grup terpilih (harus dinonaktifkan dahulu). |
| Users-Enable/Disable | Mengaktifkan atau menonaktifkan pengguna di dalam grup terpilih. |
| Users-Edit Email / Password / Note | Mengubah email, kata sandi, atau catatan pengguna di dalam grup terpilih. |
| Users-Manage 2FA | Mengelola pengaturan 2FA pengguna di dalam grup terpilih. |
| Users-Force Logout | Mengeluarkan pengguna di dalam grup terpilih dari seluruh perangkat. |
| Users-Update Strategy | Mengubah strategi pengguna di dalam grup terpilih. |
| Users-Update Control Role | Mengubah peran kontrol pengguna di dalam grup terpilih. |
| Devices-View | Melihat perangkat yang dikelola oleh peran grup ini. |
| Devices-Enable/Disable / Delete | Mengaktifkan, menonaktifkan, atau menghapus perangkat yang dikelola peran ini. |
| Devices-Edit Info | Mengubah informasi perangkat yang dikelola peran ini. |
| Devices-Update Strategy | Mengubah strategi pada perangkat yang dikelola peran ini. |
