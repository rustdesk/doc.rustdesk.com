---
title: Microsoft 365
weight: 16
description: "Konfigurasikan pengiriman email SMTP modern berbasis OAuth2 (Microsoft 365) di RustDesk Server Pro melalui Exchange Online tanpa basic authentication."
keywords: ["rustdesk smtp oauth2", "rustdesk smtp microsoft 365", "rustdesk smtp m365", "smtp oauth2 m365 rustdesk", "server pro microsoft 365"]
---

Gunakan panduan ini untuk mengonfigurasi pengiriman email keluar pada RustDesk Server Pro menggunakan **Microsoft 365 Exchange Online** dengan standar otentikasi modern **OAuth2** (XOAUTH2), menggantikan metode *basic authentication* lama yang sudah dinonaktifkan oleh Microsoft.

Integrasi ini digunakan untuk mengirimkan email undangan user, kode verifikasi login 2FA, dan notifikasi alarm.

Untuk konfigurasi SMTP umum, silakan baca [panduan SMTP](../).

## Nilai yang Dimasukkan ke RustDesk Pro

| Kolom di RustDesk Pro | Nilai yang Dimasukkan |
| --- | --- |
| From | Alamat email pengirim yang terlihat di kotak masuk penerima |
| Mail Account | Alamat kotak surat (mailbox) yang digunakan RustDesk sebagai username SMTP OAuth2 |
| OAuth2 Tenant ID | `Directory (tenant) ID` dari Overview aplikasi di Azure Portal |
| OAuth2 Client ID | `Application (client) ID` dari Overview aplikasi di Azure Portal |
| OAuth2 Client secret | Nilai `Value` client secret yang dibuat di menu Certificates & secrets |

Tangkapan layar berikut menunjukkan kolom tempat nilai-nilai tersebut dimasukkan di RustDesk:
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/21-RustDesk-SMTP-OAuth2-2.png)

## Langkah Konfigurasi

Persiapan:
- RustDesk Server Pro versi `1.8.1` atau lebih baru.
- Kotak surat Microsoft 365 (bisa berupa akun user biasa atau *Shared Mailbox* gratis tanpa lisensi, misal `no-reply@contoso.com`).
- Akun Global Administrator Microsoft 365 yang dapat memberikan persetujuan admin (*admin consent*) di Microsoft Entra dan mengelola service principal di Exchange Online.

Proses terdiri dari 3 bagian:
1. Pendaftaran aplikasi, client secret, izin API, dan persetujuan admin di Azure Portal (Microsoft Entra ID).
2. Pembuatan Exchange Online service principal, mailbox, dan pemberian izin via PowerShell.
3. Konfigurasi SMTP OAuth2 di web console RustDesk Pro dan uji coba pengiriman email.

---

### Bagian 1: Konfigurasi di Azure Portal

1. Masuk ke [Azure Portal](https://portal.azure.com).
2. Cari dan pilih menu **App registrations**.
3. Di bilah menu kiri, pilih **App registrations**, lalu klik **New registration**.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/1-Azure-AppRegistrations.png)
4. Buat pendaftaran aplikasi baru.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/2-Azure-NewRegistration.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/3-Azure-RegisterAnApp.png)
5. Catat nilai `Directory (tenant) ID` dan `Application (client) ID`. Anda akan memasukkannya nanti di RustDesk Pro.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/4-Azure-NewApp-Overview.png)
6. Buka menu **Certificates & secrets**, lalu buat client secret baru.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/5-Azure-NewClientSecret.png)
7. Segera salin nilai pada kolom `Value` client secret tersebut (nilai ini hanya ditampilkan sekali).
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/6-Azure-Secret.png)
8. Buka menu **API permissions** dan tambahkan izin aplikasi Microsoft 365 Exchange Online SMTP.
9. Pilih **Add a permission**.
10. Pilih **APIs my organization uses** dan cari **Office 365 Exchange Online**.
11. Pilih **Application permissions**.
12. Pilih **SMTP.SendAsApp** dan simpan perubahan.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/7-Azure-AddPerms.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/8-Azure-Office365ExchangeOnline.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/9-Azure-SMTP-Send.png)
13. Berikan persetujuan admin (*Grant admin consent*) untuk izin yang baru ditambahkan.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/10-Azure-Grant-Admin-Constant.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/11-Azure-ApiPermissions.png)

---

### Bagian 2: Konfigurasi di PowerShell (Exchange Online)

Pada bagian ini, sambungkan ke Exchange Online, buat service principal, siapkan mailbox, dan berikan izin.

1. Buka PowerShell sebagai Administrator lokal.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/12-Powershell-RunAsAdmin.png)

2. Pasang modul Exchange Online dan hubungkan menggunakan akun administrator tenant Anda:
```powershell
Install-Module -Name ExchangeOnlineManagement
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline
```

Jika ingin menentukan akun admin secara eksplisit:
```powershell
Connect-ExchangeOnline -UserPrincipalName admin@contoso.com
```

3. Pada menu Microsoft Entra **Enterprise applications**, cari aplikasi Anda dan catat nilai `Object ID`-nya.

{{% notice note %}}
Nilai `OBJECT_ID` di sini harus diambil dari **Enterprise applications**, bukan Object ID yang ada di halaman ringkasan **App registrations**.
{{% /notice %}}

![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/15-Powershell-Get-ObjectId.png)

4. Jalankan perintah ini untuk membuat Exchange Online service principal bagi registrasi aplikasi tersebut:
```powershell
New-ServicePrincipal -AppId <APPLICATION_ID> -ObjectId <OBJECT_ID>
```

Jika perintah ini gagal padahal koneksi Exchange berhasil, pastikan akun administrator yang dipakai punya izin mengelola service principal Exchange Online.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/16-Powershell-New-ServicePrincipal.png)

5. Pastikan service principal telah dibuat dan catat nilai `Identity`-nya:
```powershell
Get-ServicePrincipal | Format-Table DisplayName,AppId,ObjectId,Identity
```

Gunakan nilai `Identity` yang dihasilkan sebagai `<SERVICE_PRINCIPAL_ID>` pada perintah izin berikutnya.

6. Jika belum memiliki mailbox pengirim, Anda bisa membuat shared mailbox:
```powershell
New-Mailbox -Shared -Name "No Reply" -Alias no-reply -DisplayName "No Reply" -PrimarySmtpAddress no-reply@contoso.com
```

Jika mailbox pengirim sudah ada, lewati langkah ini.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/17-Powershell-New-Mailbox.png)

7. Periksa apakah fitur `Authenticated SMTP` aktif untuk tenant dan mailbox pengirim:
```powershell
Get-TransportConfig | Format-List SmtpClientAuthenticationDisabled
Get-CASMailbox -Identity "no-reply@contoso.com" | Format-List SmtpClientAuthenticationDisabled
```

Jika belum aktif, email uji coba bisa gagal dengan error seperti ini:

```text
permanent error (535): 5.7.139 Authentication unsuccessful, SmtpClientAuthentication is disabled for the Tenant. Visit https://aka.ms/smtp_auth_disabled for more information.
```

Untuk pengaturan di tingkat mailbox, jalankan perintah ini bila diperlukan:
```powershell
Set-CASMailbox -Identity "no-reply@contoso.com" -SmtpClientAuthenticationDisabled $false
```

Jika pengaturan di tingkat tenant bernilai `True`, sesuaikan dengan kebijakan organisasi Anda apakah perlu menjalankan:
```powershell
Set-TransportConfig -SmtpClientAuthenticationDisabled $false
```

Jika kedua pengaturan di atas sudah benar tetapi error `535 5.7.139` yang sama masih muncul, periksa juga apakah tenant memakai `Security defaults` Microsoft Entra. Menurut dokumentasi Microsoft Learn, SMTP AUTH dinonaktifkan di Exchange Online saat `Security defaults` aktif.

Untuk detail perintah, lihat Microsoft Learn: [Enable or disable authenticated client SMTP submission (SMTP AUTH) in Exchange Online](https://learn.microsoft.com/en-us/Exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission).

8. Berikan izin `FullAccess` kepada service principal Exchange untuk mailbox yang akan dipakai RustDesk mengirim email:
```powershell
Add-MailboxPermission -Identity "no-reply@contoso.com" -User <SERVICE_PRINCIPAL_ID> -AccessRights FullAccess
```

Gunakan mailbox yang sama dengan yang akan Anda isi di kolom `Mail Account` RustDesk.

Jika perintah ini gagal dengan error seperti ini:

```text
Write-ErrorMessage : ||The operation couldn't be performed because object 'no-reply@xxx.com' couldn't be found on 'xxx.xxx.PROD.OUTLOOK.COM'.
```

artinya nilai yang dimasukkan ke `-Identity` tidak dikenali sebagai objek mailbox di Exchange Online.

Pastikan dulu mailbox tersebut benar-benar ada di Exchange Online:

```powershell
Get-EXOMailbox -Identity "no-reply@xxx.com" | Format-List DisplayName,PrimarySmtpAddress,RecipientTypeDetails
```

Jika tidak ada mailbox yang muncul, buat atau pastikan mailbox-nya dulu. Untuk alamat pengirim `no-reply`, Anda bisa membuat shared mailbox, contohnya:

```powershell
New-Mailbox -Shared -Name "No Reply" -Alias no-reply -DisplayName "No Reply" -PrimarySmtpAddress no-reply@xxx.com
```

Jika mailbox sudah ada, pastikan nilai yang dipakai di `Add-MailboxPermission -Identity ...` adalah alamat asli, alias, atau identitas mailbox lain yang valid.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/18-Powershell-Add-MailboxPermission.png)

9. Berikan izin `SendAs` kepada service principal yang sama:
```powershell
Add-RecipientPermission -Identity "no-reply@contoso.com" -Trustee <SERVICE_PRINCIPAL_ID> -AccessRights SendAs -Confirm:$false
```

Langkah ini juga bagian dari konfigurasi SMTP app-only resmi Microsoft.

---

### Bagian 3: Konfigurasi di RustDesk

Sampai titik ini, pastikan Anda sudah memegang:

- alamat pengirim untuk kolom `From`
- alamat mailbox untuk kolom `Mail Account`
- `Directory (tenant) ID`
- `Application (client) ID`
- nilai `Value` client secret
- service principal Exchange Online yang sudah terkonfirmasi dan sudah punya izin `FullAccess` dan `SendAs` ke mailbox `Mail Account`

RustDesk tidak meminta `Identity` service principal Exchange, tapi langkah izin di atas wajib sudah beres sebelum uji email.

1. Buka [web console](../../console/) RustDesk, masuk ke menu **Settings** -> **SMTP**.
2. Aktifkan opsi **OAuth2** dan pilih **Microsoft 365** sebagai penyedia.
3. Masukkan kolom berikut:
   - `From`
   - `Mail Account`
   - `OAuth2 Tenant ID`
   - `OAuth2 Client ID`
   - `OAuth2 Client secret`
4. Klik **Check** untuk menyimpan konfigurasi dan mengirim email uji coba.

![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/20-RustDesk-SMTP-OAuth2-1.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/21-RustDesk-SMTP-OAuth2-2.png)

Jika email uji coba gagal, periksa kembali service principal Exchange Online, status `Authenticated SMTP`, serta izin mailbox di bagian PowerShell.

## Referensi Resmi Microsoft
- [Mengautentikasi koneksi IMAP, POP, atau SMTP menggunakan OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth)
- [Mengaktifkan atau menonaktifkan pengiriman client SMTP terotentikasi (SMTP AUTH) di Exchange Online](https://learn.microsoft.com/en-us/Exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission)
- [Membuat shared mailbox di Exchange admin center](https://learn.microsoft.com/en-us/exchange/collaboration/shared-mailboxes/create-shared-mailboxes)
