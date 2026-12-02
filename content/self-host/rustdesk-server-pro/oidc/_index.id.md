---
title: OIDC
weight: 18
description: "Konfigurasikan OpenID Connect di RustDesk Server Pro agar pengguna dapat login menggunakan penyedia identitas SSO seperti Google, Microsoft Azure, Okta, GitHub, GitLab, dan lainnya."
keywords: ["rustdesk oidc", "rustdesk openid connect", "rustdesk sso", "login azure rustdesk", "login okta rustdesk", "login github rustdesk"]
---

Gunakan **OpenID Connect (OIDC)** di RustDesk Server Pro untuk memungkinkan pengguna login menggunakan penyedia identitas terpusat (*Single Sign-On* / SSO) yang sudah ada di organisasi Anda, tanpa perlu mengingat password lokal baru.

- Mendukung penyedia SSO populer seperti **Google Workspace**, **Microsoft Entra ID (Azure)**, **Okta**, **GitHub**, **GitLab**, dan penyedia OIDC standar lainnya.
- Spesifikasi teknis mengacu pada standar resmi [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html).

## Apa itu OIDC di RustDesk Server Pro?

OIDC memungkinkan RustDesk Server Pro mendelegasikan proses login ke penyedia identitas eksternal. Alih-alih mengelola kata sandi RustDesk yang terpisah untuk tiap akun, pengguna mengautentikasi diri melalui penyedia identitas yang sudah digunakan oleh organisasi Anda untuk manajemen akses dan siklus akun.

## Kapan sebaiknya menggunakan OIDC dibanding akun lokal?

Gunakan OIDC kalau organisasi sudah punya penyedia identitas terpusat. RustDesk menumpang ke akun resmi yang dipakai sehari-hari, bukan menambah akun lokal baru.

- **Sudah memakai Google, Azure, Okta, GitHub, atau GitLab.** Masuk pakai akun kerja yang sama, tanpa kata sandi lokal tambahan.
- **Ingin keamanan satu pintu.** Aturan kata sandi dan MFA diatur di penyedia identitas, otomatis berlaku di RustDesk, plus kemudahan SSO.
- **Butuh cabut akses cepat.** Nonaktifkan satu akun pusat, akses RustDesk ikut berhenti.
- **Ingin akun tertib.** Akun RustDesk terikat ke identitas resmi, jelas pemiliknya dan mudah diaudit.

## Daftar periksa setup OIDC

1. Daftarkan aplikasi (*App Registration*) di konsol penyedia identitas Anda.
2. Dapatkan nilai **Client ID**, **Client Secret**, **Issuer URL**, dan endpoint khusus penyedia jika ada.
3. Masukkan pengaturan penyedia tersebut ke RustDesk Server Pro.
4. Uji proses masuk menggunakan akun non-admin sebelum diterapkan secara luas.

## Contoh penyedia identitas (Provider examples)

{{% children depth="4" showhidden="true" %}}
