---
title: 2FA
weight: 16
description: "Autentikasi dua faktor (2FA) untuk login akun RustDesk Server Pro dan koneksi jarak jauh yang masuk diatur secara terpisah."
keywords: ["rustdesk 2fa", "rustdesk totp", "verifikasi email rustdesk", "rustdesk authenticator", "rustdesk server pro 2fa"]
---

Autentikasi dua faktor (2FA) untuk login akun RustDesk Server Pro dan koneksi jarak jauh yang masuk diatur secara terpisah.

## Mengatur verifikasi akun Anda

Gunakan panduan ini untuk mengaktifkan otentikasi dua faktor (*Two-Factor Authentication* / 2FA) pada RustDesk Server Pro guna meningkatkan keamanan akun admin dan pengguna.

## Metode 2FA mana yang sebaiknya dipilih?

| Metode | Paling cocok untuk | Alasan memilihnya |
| --- | --- | --- |
| Verifikasi Email | Deployment yang sudah terhubung dengan server SMTP | Paling praktis diterapkan jika pengguna belum terbiasa memasang aplikasi authenticator |
| TOTP (Authenticator App) | Akun administrator dan operator harian | Jauh lebih aman, instan, dan merupakan standar keamanan enterprise |

## Ringkasan penting 2FA

- RustDesk Server Pro mendukung 2FA via verifikasi email dan TOTP.
- Jika TOTP aktif, verifikasi login via email otomatis dinonaktifkan.
- Setup TOTP menyertakan 6 kode cadangan (*backup codes*).
- Setiap kode cadangan hanya bisa digunakan satu kali.
- Jika status 2FA kadaluarsa (*expired*), 2FA tetap berfungsi normal, namun disarankan untuk mengaktifkan ulang agar *secret key* diperbarui.

Web console RustDesk Server Pro mendukung dua jenis verifikasi:
1. Verifikasi Email
2. TOTP (Time-based One-Time Password) menggunakan aplikasi seperti [Authy](https://authy.com), [Microsoft Authenticator](https://www.microsoft.com/en-us/security/mobile-authenticator-app/), atau [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2).

Masuk ke menu pengaturan akun di web console:
![](/docs/en/self-host/rustdesk-server-pro/2fa/images/1-settings-account.png)

## 1. Verifikasi Email

Untuk mengaktifkan verifikasi email:
1. Masukkan alamat email Anda.
2. Centang opsi `Enable email login verification`.
3. Klik tombol `Submit`.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/2-2fa-email-1.png)

Saat login berikutnya, RustDesk akan mengirimkan kode verifikasi 6 digit ke email Anda, dan browser akan meminta Anda memasukkan kode tersebut:

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/2-2fa-email-2.png)

## 2. TOTP (Aplikasi Authenticator)

TOTP adalah standar 2FA paling populer dan aman. Di web console RustDesk Pro, tombol 2FA merujuk pada verifikasi TOTP ini.

### Menyiapkan Aplikasi Authenticator
Pasang salah satu aplikasi authenticator di smartphone Anda, misalnya Google Authenticator atau Microsoft Authenticator.

### Mengaktifkan 2FA
Jika tombol menampilkan `Enable 2FA`, berarti 2FA saat ini belum aktif:

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-1.png)

Klik tombol tersebut untuk membuka jendela setup:

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-2.png)

Buka aplikasi authenticator di HP, lalu scan kode QR yang tampil di layar. Jika kamera tidak dapat memindai, masukkan kode teks rahasia secara manual.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-3.png)

Masukkan 6 digit angka yang muncul di aplikasi authenticator ke web console, lalu simpan.

Setelah 2FA berhasil aktif, sistem akan menampilkan 6 buah **Kode Cadangan (Backup Codes)**. Simpan kode-kode ini di tempat yang aman. Kode ini berguna jika smartphone Anda hilang atau rusak.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-4.png)

{{% notice note %}}
1. Setiap kode cadangan hanya dapat digunakan satu kali.
2. Simpan di tempat yang aman dan rahasia.
{{% /notice %}}

### Proses Verifikasi Saat Login

Saat TOTP aktif, proses login akan diarahkan ke halaman verifikasi kode 2FA:

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-login-5.png)
![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-login-6.png)

### Mengubah Pengaturan Akun

Demi keamanan, setiap kali Anda ingin mengubah pengaturan akun saat 2FA aktif, sistem akan meminta verifikasi ulang dengan memasukkan kode 2FA.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-settings-1.png)
![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-settings-2.png)

### Status 2FA

Status 2FA memiliki 3 kondisi:
- **Not enabled** (Belum aktif)
- **Enabled** (Aktif)
- **Expired** (Kadaluarsa)

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-state-not-enabled.png)
![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-state-enabled.png)
![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-state-expired.png)

{{% notice note %}}
Status *Expired* hanya menandakan bahwa kunci 2FA sudah lama tidak diperbarui (default 180 hari). 2FA tetap berfungsi normal, namun disarankan untuk menonaktifkan dan mengaktifkannya kembali agar *secret key* baru dibuat demi standar keamanan terbaik.
{{% /notice %}}

## Mewajibkan 2FA untuk login akun

- Di konsol web, buka **Users**, pilih satu atau beberapa pengguna, lalu pilih **More → Enable 2FA Enforcement** dan konfirmasi.
- Aktifkan **Settings → Others → Enforce 2FA for new users** dan simpan. Pengaturan ini hanya berlaku untuk akun yang dibuat saat opsi aktif. Menonaktifkannya tidak mengubah persyaratan akun yang sudah ada.

Verifikasi email saja tidak cukup jika 2FA diwajibkan. Pengguna yang belum mengatur TOTP harus masuk ke konsol web terlebih dahulu, memindai kode QR, dan mengonfirmasi kode sebelum login di aplikasi klien.

## 2FA untuk koneksi jarak jauh

Di aplikasi desktop pada komputer penerima koneksi, pilih **Pengaturan → Keamanan → 2FA → Aktifkan autentikasi 2FA**. Pindai kode QR dengan aplikasi autentikator dan masukkan kode enam digit. Saat diminta ketika menghubungkan perangkat, gunakan kode untuk komputer tujuan. Akun Server Pro memiliki kode tersendiri.
