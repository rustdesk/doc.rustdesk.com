---
title: LDAP
weight: 22
description: "Konfigurasikan otentikasi LDAP / Active Directory di RustDesk Server Pro dengan mengatur host server, port, Base DN, filter pencarian, dan pemetaan atribut username."
keywords: ["rustdesk ldap", "rustdesk server pro ldap", "otentikasi ldap rustdesk", "rustdesk base dn", "rustdesk active directory"]
---

Gunakan panduan ini untuk menghubungkan RustDesk Server Pro ke direktori **LDAP** atau **Microsoft Active Directory** guna mengintegrasikan otentikasi akun pengguna secara terpusat.

## Apa fungsi integrasi LDAP di RustDesk Server Pro?

Integrasi LDAP memungkinkan pengguna login ke web console dan aplikasi client RustDesk menggunakan kredensial domain kantor / perusahaan mereka, tanpa perlu membuat akun lokal terpisah satu per satu. Saat pengguna pertama kali berhasil login via LDAP, RustDesk akan otomatis membuatkan akun lokal untuk pengguna tersebut.

## Daftar periksa konfigurasi LDAP

1. Siapkan informasi Host LDAP, port, dan tipe enkripsi (`389` untuk plaintext/StartTLS, atau `636` untuk LDAPS SSL).
2. Siapkan akun layanan (*Service Account*) dengan Bind DN dan password yang valid.
3. Tentukan Base DN, scope pencarian, dan filter pengguna yang tepat.
4. Tentukan atribut username (misalnya `sAMAccountName` untuk Active Directory atau `uid` untuk OpenLDAP).
5. Uji koneksi di web console sebelum mengaktifkannya secara luas.

## Ringkasan penting

- Akun pengguna otomatis dibuat di database RustDesk saat pertama kali berhasil login via LDAP.
- Web console langsung memvalidasi koneksi ke server direktori saat Anda menyimpan pengaturan.
- Konversi akun lokal yang sudah ada menjadi akun LDAP belum didukung.
- Sinkronisasi grup LDAP secara otomatis belum didukung.

## Konfigurasi
Silakan buka halaman pengaturan `LDAP` seperti di bawah.

![](/docs/en/self-host/rustdesk-server-pro/ldap/images/ldap.png)

- **LDAP Host:** Nama host atau alamat IP server LDAP. Contohnya, `ldap.example.com` atau `192.0.2.1`.

- **LDAP Port:** Nomor port tempat server LDAP berjalan. Port default LDAP adalah `389`, dan untuk LDAPS (LDAP over SSL) adalah `636`.

- **Base DN:** Titik awal pencarian LDAP. Contohnya, dc=example,dc=com.

- **Scope:** Menentukan lingkup pencarian di direktori LDAP. Bisa berupa one (entri tepat di bawah base DN), atau sub (entri tepat di bawah base DN).

- **Bind DN / Password:** Nama pengguna admin dan kata sandi akun layanan Anda. Akun ini dipakai untuk bind ke LDAP guna mengautentikasi pengguna lain. Umumnya berupa user DN seperti `cn=admin,dc=example,dc=com`.

- **Filter:** Filter pencarian untuk query LDAP. Contohnya, `(objectClass=person)`, atau `(&(age=28)(!(name=Bob)))`.

- **Username Attribute:** Atribut yang berisi username. Contohnya, `uid` atau `sAMAccountName`. Secara default memakai `uid` dan `cn`. Berikut [diskusi](https://github.com/rustdesk/rustdesk-server-pro/issues/140#issuecomment-1916804393) tentang ini.

- **StartTLS:** Menentukan apakah memakai StartTLS untuk meningkatkan koneksi menjadi aman.

- **NoTLSVerify:** Menentukan apakah melewati verifikasi sertifikat TLS. Disarankan tetap false (tetap verifikasi sertifikat) kecuali Anda yakin dengan yang dilakukan.

## Cara kerjanya?
- Bagaimana cara kerja login LDAP, misal apakah saya perlu membuat user baru dulu, apakah RustDesk membuat user saat login pertama, dll?
  > RustDesk membuat user saat login pertama
- Bagaimana cara memeriksa LDAP sudah berfungsi (idealnya perintah yang bisa saya berikan ke RustDesk untuk menampilkan user yang ditemukan.)?
  > Saat Anda menyimpan konfigurasi, sistem akan terhubung ke server LDAP memakai binddn/password yang diberikan dan memverifikasi apakah berfungsi.
- Bagaimana cara mengubah user lokal menjadi user LDAP?
  > Belum didukung
- Apakah mendukung grup LDAP?
  > Belum didukung
