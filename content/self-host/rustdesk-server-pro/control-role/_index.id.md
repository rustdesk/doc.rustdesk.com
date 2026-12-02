---
title: Peran Kontrol
weight: 23
description: "Konfigurasikan Peran Kontrol di RustDesk Server Pro untuk menentukan batasan tindakan teknisi/pengendali setelah koneksi remote terhubung."
keywords: ["rustdesk control role", "izin remote rustdesk", "peran kontrol rustdesk server pro", "akses kontrol vs strategi rustdesk", "kebijakan remote control"]
---

Gunakan Peran Kontrol untuk menentukan apa yang boleh dilakukan pengguna selama sesi remote di RustDesk Server Pro.

Peran Kontrol memungkinkan Anda mengonfigurasi izin remote control untuk pengguna yang berbeda. Ketika pengguna meremote perangkat lain, Peran Kontrol menentukan operasi apa saja yang boleh dilakukan pengguna pengendali setelah koneksi terhubung.

## Kapan sebaiknya menggunakan Peran Kontrol?

Gunakan Peran Kontrol ketika Anda ingin membatasi apa yang boleh dilakukan operator setelah terhubung ke perangkat remote. Ini fitur yang tepat untuk keputusan seperti apakah operator boleh mentransfer file, memakai clipboard, membuka terminal, me-restart perangkat remote, atau mengubah konfigurasi remote.

## Ringkasan penting

- Peran Kontrol mengatur tindakan di dalam sesi **setelah** koneksi terhubung
- Fitur ini **tidak** menentukan apakah koneksi diizinkan sejak awal
- Setiap pengguna hanya dapat memiliki satu Peran Kontrol
- Izin Peran Kontrol dapat menimpa setelan izin lokal di perangkat yang dikontrol
- Peran bawaan `Not Logged` dan `Default` mencakup pengguna tanpa peran kustom yang ditugaskan

{{% notice note %}}
**Peran Kontrol vs Kontrol Akses vs Strategi**

- **Peran Kontrol**: Menentukan operasi apa yang boleh dilakukan pengguna pengendali setelah koneksi terhubung.
- **Kontrol Akses**: Menentukan apakah koneksi dapat terhubung antara perangkat pengendali dan perangkat yang dikontrol.
- **Strategi**: Mengubah pengaturan pada perangkat yang dikontrol.
{{% /notice %}}

## Persyaratan

- Perangkat yang dikontrol: RustDesk **1.4.5** atau di atasnya (perangkat Android yang dikontrol belum didukung)
- Perangkat pengendali: Tidak ada persyaratan versi

### Mode Privasi

Izin **Mode Privasi** membutuhkan RustDesk Server Pro **1.8.7** atau lebih baru dan RustDesk **1.4.7** atau lebih baru di perangkat yang dikontrol. Client yang dikontrol versi lama mengabaikan izin ini.

## Perhitungan Izin

### Cara Kerja Izin

Singkatnya: izin kontrol lebih diprioritaskan daripada pengaturan lokal.

Ada dua sumber pengaturan izin:

- **Pengaturan Lokal di sisi yang dikontrol**: Pengaturan perangkat yang dikontrol (Settings → Security → Permissions)
- **Izin Kontrol**: Izin Peran Kontrol pengguna pengendali (dikonfigurasi di web console)

Setiap izin punya tiga status:

- **Use Client Settings**: Tanpa override, pakai pengaturan lokal perangkat yang dikontrol
- **Enable**: Aktifkan izin ini secara eksplisit (menimpa pengaturan lokal)
- **Disable**: Nonaktifkan izin ini secara eksplisit (menimpa pengaturan lokal)

Izin dihitung pada level sesi:

| Izin Kontrol | Pengaturan Lokal | Hasil |
|---|---|---|
| Enable | Enable | Enable |
| Enable | Disable | **Enable** |
| Disable | Enable | **Disable** |
| Disable | Disable | Disable |
| Use Client Settings | Enable | Enable |
| Use Client Settings | Disable | Disable |

**Kasus khusus: Modifikasi Konfigurasi Remote**

Ketika beberapa pengguna pengendali terhubung ke perangkat yang sama, izin "Remote Configuration Modification" dihitung lintas semua koneksi:

| Izin Kontrol Semua Koneksi | Hasil |
|---|---|
| Ada Disable | **Disable** |
| Tidak ada Disable, ada Enable | **Enable** |
| Semua Use Client Settings | Pakai pengaturan lokal |

### Peran Mana yang Berlaku

Setiap pengguna hanya dapat memiliki satu Peran Kontrol yang ditugaskan. Ada dua peran bawaan:

| Peran | Deskripsi |
|------|-------------|
| **Not Logged** | Untuk pengguna pengendali yang tidak login. Tidak dapat ditugaskan ke pengguna. |
| **Default** | Untuk pengguna pengendali yang login namun tidak punya Peran Kontrol yang ditugaskan, atau secara eksplisit ditugaskan ke peran Default. |

Peran Kontrol yang diterapkan tergantung status login pengguna pengendali dan penugasan peran:

| Status Pengguna Pengendali | Peran Ditugaskan | Peran Mana / Status Peran | Peran Kontrol Diterapkan |
|---|---|---|---|
| Tidak login | - | Not Logged / Enabled | Not Logged |
| Tidak login | - | Not Logged / Disabled | - |
| Login | Punya peran ditugaskan | Peran ditugaskan / Enabled | Peran ditugaskan |
| Login | Punya peran ditugaskan | Peran ditugaskan / Disabled | - |
| Login | Tanpa peran ditugaskan | Default / Enabled | Default |
| Login | Tanpa peran ditugaskan | Default / Disabled | - |

## Izin yang Tersedia

13 izin yang dapat dikontrol sesuai dengan Settings → Security → Permissions di perangkat yang dikontrol:

- Keyboard/Mouse
- Remote Printer
- Clipboard
- File Transfer
- Audio
- Camera
- Terminal
- TCP Tunnel
- Remote Restart
- Recording Session
- Block User Input
- Remote Configuration Modification
- Privacy Mode

## Operasi Console

### Membuat Peran

1. Buka halaman **Control Roles** lalu klik **Create**
2. Masukkan **Name** untuk peran
3. Pilih **Permissions** yang diberikan

![](/docs/en/self-host/rustdesk-server-pro/control-role/images/control-role-create-name.png)
![](/docs/en/self-host/rustdesk-server-pro/control-role/images/control-role-create-permission.png)

### Penugasan Peran

Ada dua cara menugaskan Peran Kontrol ke pengguna:

1. **Halaman Users** → Klik **Edit** pada pengguna → Pilih peran di kolom **Control Role**
2. **Halaman Control Roles** → Klik **jumlah pengguna** atau **Assign Users** → Tambah atau hapus pengguna dari peran

![](/docs/en/self-host/rustdesk-server-pro/control-role/images/control-role-assign-user-page.png)
![](/docs/en/self-host/rustdesk-server-pro/control-role/images/control-role-assign-role-page.png)

{{% notice note %}}
Peran "Not Logged" tidak dapat ditugaskan ke pengguna (hanya berlaku untuk koneksi tanpa login).
{{% /notice %}}
