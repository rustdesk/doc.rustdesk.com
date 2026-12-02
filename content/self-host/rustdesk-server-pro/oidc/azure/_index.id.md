---
title: Azure
weight: 16
description: "Konfigurasikan Microsoft Entra ID (Azure) sebagai penyedia OpenID Connect untuk RustDesk Server Pro. Ikuti langkah registrasi aplikasi dan konfigurasi SSO di Azure Portal."
keywords: ["rustdesk azure oidc", "rustdesk entra id", "rustdesk azure sso", "rustdesk oidc azure", "rustdesk server pro azure"]
---

Gunakan panduan ini untuk menghubungkan RustDesk Server Pro ke **Microsoft Entra ID (dahulu Azure Active Directory)** menggunakan protokol OpenID Connect (OIDC).

## Apa fungsi integrasi Azure OIDC?

Integrasi ini memungkinkan seluruh pengguna di organisasi Anda login ke RustDesk Server Pro menggunakan akun Microsoft 365 / Entra ID kantor mereka. Anda cukup mendaftarkan aplikasi di Azure Portal, menyalin Client ID dan Secret ke web console RustDesk Pro, dan pengguna dapat langsung menikmati kemudahan Single Sign-On (SSO).

## Daftar periksa Azure OIDC

- Buka web console RustDesk Pro melalui alamat HTTPS domain resmi Anda (Azure mewajibkan penggunaan protokol HTTPS untuk redirect URI).
- Buat *App registration* baru di Microsoft Entra ID.
- Salin `Application (client) ID` dari Azure ke RustDesk Pro.
- Buat `Client secret` baru di Azure dan segera salin nilainya (*Value*).
- Susun URL Issuer menggunakan `Directory (tenant) ID` milik organisasi Anda.

## Pemetaan Nilai Azure ke RustDesk Pro

| Kolom di RustDesk Pro | Sumber Data dari Azure Portal |
| --- | --- |
| Callback URL | Salin dari menu Settings → OIDC di web console RustDesk Pro |
| Client ID | `Application (client) ID` pada halaman Overview aplikasi Azure |
| Client secret | Nilai `Value` yang dibuat pada menu `Certificates & secrets` |
| Issuer | `https://login.microsoftonline.com/<Directory (tenant) ID>/v2.0` |

## Tutorial Video
Tonton panduan langkah demi langkah di YouTube: [https://www.youtube.com/watch?v=izGxSmifURI](https://www.youtube.com/watch?v=izGxSmifURI)

## Langkah Konfigurasi

1. Masuk ke [Azure Portal](https://portal.azure.com).
2. Cari dan pilih layanan **Microsoft Entra ID**.
3. Di bilah menu kiri, pilih **App registrations**, lalu klik **New registration**.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/1-Azure-NewRegistration.png)

4. Buka web console RustDesk Pro di tab browser lain, buka menu **Settings → OIDC**, lalu salin nilai **Callback URL**. **Catatan**: **Callback URL** ini tidak dapat diedit manual; bagian `Path` sudah paten ke `api/oidc/callback`, dan bagian `Protocol://Host:Port` adalah origin alamat web console Anda saat ini. Karena Azure mewajibkan URL Redirect menggunakan awalan `https://` atau `http://localhost`, pastikan Anda membuka web console menggunakan alamat domain HTTPS resmi Anda.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/12-RustDesk-Callback.png)
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/2-Azure-Register-RecirectURIs-Restrictions.png)

5. Kembali ke Azure: Masukkan nama aplikasi (misal `RustDesk Remote Desktop`), pilih tipe akun (*Single tenant* atau *Multitenant*), pilih platform **Web**, lalu tempel Redirect URI dari RustDesk Pro. Klik **Register**.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/2-Azure-Register.png)

6. Di web console RustDesk Pro, klik **New auth provider**.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/3-RustDesk-NewAuthProvider.png)

7. Di Azure Portal pada halaman **Overview**, salin **Application (client) ID**.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/4-Azure-ClientID.png)

8. Tempel nilai tersebut ke kolom **Client ID** di RustDesk Pro.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/5-RustDesk-ClientID.png)

9. Di Azure, buka menu **Certificates & secrets**, klik **New client secret**, beri deskripsi dan masa berlaku, lalu klik **Add**.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/6-Azure-NewOrSelectClientSecret.png)

10. Salin nilai pada kolom **Value** client secret tersebut segera (*Catatan: Nilai ini hanya ditampilkan sekali saat dibuat*).
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/7-Azure-CopySecretValue.png)

11. Tempel nilai secret tersebut ke kolom **Client secret** di RustDesk Pro.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/8-RustDesk-FillClientSecret.png)

12. Pada kolom **Issuer** di RustDesk Pro, masukkan URL dengan format:
   `https://login.microsoftonline.com/<Directory (tenant) ID>/v2.0`
   *(Ganti `<Directory (tenant) ID>` dengan ID Tenant Azure Anda yang tertera di halaman Overview aplikasi Azure).*
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/9-RustDesk-Issuer.png)
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/10-Azure-TenantID.png)

13. Simpan konfigurasi. Tombol login dengan Microsoft Entra ID kini aktif di halaman login web console dan aplikasi client RustDesk Anda.

## Referensi

- [Set up an OpenID Connect provider with Azure AD](https://learn.microsoft.com/en-us/power-pages/security/authentication/openid-settings)
- [OpenID Connect on the Microsoft identity platform](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-protocols-oidc)
