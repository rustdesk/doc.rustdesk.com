---
title: "Microsoft 365"
weight: 16
description: "Exchange Online üzerinden e-posta göndermek için RustDesk Server Pro'da SMTP OAuth2 (Microsoft 365) yapılandırın."
keywords: ["RustDesk Server Pro", "Microsoft 365", "SMTP", "e-posta"]
---

RustDesk Server Pro'yu OAuth2 ile Microsoft 365 Exchange Online üzerinden e-posta göndermek için yapılandırmak üzere bu kılavuzu kullanın.

Bu kurulum; davet e-postaları, oturum açma doğrulama e-postaları ve bağlantı alarm bildirimleri için uygundur.

Genel SMTP kurulumu için [SMTP](../) bakın.

## Hangi Değerler RustDesk Pro'ya Girilecek?

| RustDesk Pro alanı | Ne girilmeli |
| --- | --- |
| From | Giden e-postalarda görünen gönderen adresi. |
| Mail Account | RustDesk'in XOAUTH2 SMTP kullanıcı adı olarak kullandığı posta kutusu adresi. |
| OAuth2 Tenant ID | Uygulama genel görünümündeki `Directory (tenant) ID` |
| OAuth2 Client ID | Uygulama genel görünümündeki `Application (client) ID` |
| OAuth2 Client secret | `Certificates & secrets` altında oluşturduğunuz gizli `Value` |

Bu ekran görüntüsü, bu değerlerin RustDesk'te nereye girileceğini gösteriyor:
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/21-RustDesk-SMTP-OAuth2-2.png)

## Yapılandırma

Bu yapılandırmaya başlamadan önce şunlara sahip olduğunuzdan emin olun:

- RustDesk Server Pro `1.8.1` veya üzeri
- Mevcut bir Microsoft 365 posta kutusu veya e-posta göndermek için oluşturmayı planladığınız bir posta kutusu, örneğin `no-reply@contoso.com`
- Microsoft Entra'da yönetici onayı verebilecek ve Exchange Online hizmet hesaplarını yönetebilecek bir Microsoft 365 yönetici hesabı

Bu yapılandırmanın üç bölümü vardır:

- Azure'da uygulama kaydını, istemci gizli anahtarını, API iznini ve yönetici onayını yapılandırma
- PowerShell'de Exchange Online hizmet hesabını, posta kutusunu ve izinleri yapılandırma
- RustDesk'te SMTP OAuth2'yi yapılandırma ve bir test e-postası gönderme

### 1. Azure'da Yapılandırma

1. [Azure portal](https://portal.azure.com) oturum açın.
1. **App registrations** konumunu aratın ve seçin.
1. Sol menüde [**App registrations**](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps) seçin, ardından **New registration** düğmesini tıklayın.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/1-Azure-AppRegistrations.png)
1. Uygulama kaydını oluşturun.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/2-Azure-NewRegistration.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/3-Azure-RegisterAnApp.png)
1. `Directory (tenant) ID` ve `Application (client) ID` değerlerini not edin. Bunları daha sonra RustDesk'e gireceksiniz.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/4-Azure-NewApp-Overview.png)
1. **Certificates & secrets** bölümünü açın ve ardından yeni bir istemci gizli anahtarı oluşturun.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/5-Azure-NewClientSecret.png)
1. İstemci gizli anahtarının `Value` alanını hemen kopyalayın. Microsoft bu değeri yalnızca bir kez gösterir.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/6-Azure-Secret.png)
1. **API permissions** bölümünü açın ve Microsoft 365 Exchange Online SMTP uygulama iznini ekleyin.
1. **Add a permission** seçeneğini seçin.
1. **APIs my organization uses** seçeneğini seçin ve **Office 365 Exchange Online** konumunu aratın.
1. **Application permissions** seçeneğini seçin.
1. **SMTP.SendAsApp** seçeneğini seçin ve değişikliği kaydedin.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/7-Azure-AddPerms.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/8-Azure-Office365ExchangeOnline.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/9-Azure-SMTP-Send.png)
1. Az önce eklediğiniz izin için yönetici onayı verin.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/10-Azure-Grant-Admin-Constant.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/11-Azure-ApiPermissions.png)
### 2. PowerShell'de Yapılandırma

Bu bölümde Exchange Online'a bağlanın, hizmet hesabını oluşturun, posta kutusunu hazırlayın ve izinleri verin.

1. PowerShell'i yerel yönetici olarak açın.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/12-Powershell-RunAsAdmin.png)
1. Exchange Online modülünü yükleyin ve kira hesabınızın yönetici hesabıyla bağlanın.

```powershell
Install-Module -Name ExchangeOnlineManagement
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline
```

Yönetici hesabını açıkça belirtmek istiyorsanız şunu da kullanabilirsiniz:

```powershell
Connect-ExchangeOnline -UserPrincipalName admin@contoso.com
```

1. Microsoft Entra **Enterprise applications** bölümünde uygulamayı bulun ve `Object ID` değerini not edin. Exchange Online hizmet hesabını oluştururken buna ihtiyacınız olacak.

{{% notice note %}}
Buradaki `OBJECT_ID` değeri, **Enterprise applications** içindeki uygulamanın nesne kimliği olmalıdır; **App registrations** genel görünüm sayfasında gösterilen nesne kimliği değil.
{{% /notice %}}

![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/15-Powershell-Get-ObjectId.png)

1. Uygulama kaydı için Exchange Online hizmet hesabı oluşturmak üzere bu komutu çalıştırın. Microsoft bu adımı, bir Microsoft Entra uygulamasının hizmet hesabının Exchange Online'da kaydedilmesi olarak tanımlar.

```powershell
New-ServicePrincipal -AppId <APPLICATION_ID> -ObjectId <OBJECT_ID>
```

Exchange bağlantısı başarılı olmasına rağmen bu komut başarısız olursa, yönetici hesabının Exchange Online hizmet hesaplarını yönetme iznine sahip olduğunu doğrulayın.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/16-Powershell-New-ServicePrincipal.png)

1. Exchange'in hizmet hesabını oluşturduğunu doğrulayın ve sonraki adımlar için `Identity` değerini not edin.

```powershell
Get-ServicePrincipal | Format-Table DisplayName,AppId,ObjectId,Identity
```

Burada döndürülen `Identity` değerini, sonraki iki izin komutunda `<SERVICE_PRINCIPAL_ID>` olarak kullanın.

1. Gönderen posta kutusu henüz yoksa, önce bir ortak posta kutusu oluşturabilirsiniz, örneğin:

```powershell
New-Mailbox -Shared -Name "No Reply" -Alias no-reply -DisplayName "No Reply" -PrimarySmtpAddress no-reply@contoso.com
```

E-posta göndermek için zaten bir posta kutunuz varsa bu adımı atlayabilirsiniz.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/17-Powershell-New-Mailbox.png)

1. `Authenticated SMTP` özelliğinin kira hesabı ve gönderen posta kutusu için etkinleştirilip etkinleştirilmediğini kontrol edin.

```powershell
Get-TransportConfig | Format-List SmtpClientAuthenticationDisabled
Get-CASMailbox -Identity "no-reply@contoso.com" | Format-List SmtpClientAuthenticationDisabled
```

Etkinleştirilmemişse, test e-postaları şu hatayla başarısız olabilir:

```text
permanent error (535): 5.7.139 Authentication unsuccessful, SmtpClientAuthentication is disabled for the Tenant. Visit https://aka.ms/smtp_auth_disabled for more information.
```

Posta kutusu düzeyindeki ayar için gerekirse bu komutu çalıştırın:

```powershell
Set-CASMailbox -Identity "no-reply@contoso.com" -SmtpClientAuthenticationDisabled $false
```

Kira düzeyindeki ayar `True` döndürüyorsa, kuruluş politikana göre şunu çalıştırıp çalıştırmamanıza karar verin:

```powershell
Set-TransportConfig -SmtpClientAuthenticationDisabled $false
```

Yukarıdaki iki ayar da doğru görünüyor ancak aynı `535 5.7.139` hatası devam ediyorsa, ayrıca kiranın Microsoft Entra `Security defaults` kullanıp kullanmadığını kontrol edin. Microsoft Learn, `Security defaults` etkinleştirildiğinde Exchange Online'da SMTP AUTH'un devre dışı bırakıldığını belirtir.

Komut ayrıntıları için Microsoft Learn'e bakın: [Enable or disable authenticated client SMTP submission (SMTP AUTH) in Exchange Online](https://learn.microsoft.com/en-us/Exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission).

1. RustDesk'in e-posta göndermek için kullanacağı posta kutusuna Exchange hizmet hesabına `FullAccess` iznini verin.

```powershell
Add-MailboxPermission -Identity "no-reply@contoso.com" -User <SERVICE_PRINCIPAL_ID> -AccessRights FullAccess
```

RustDesk `Mail Account` alanında girmeyi planladığınız posta kutusunu kullanın.

Bu komut şu şekilde bir hata döndürürse:

```text
Write-ErrorMessage : ||The operation couldn't be performed because object 'no-reply@xxx.com' couldn't be found on 'xxx.xxx.PROD.OUTLOOK.COM'.
```

`-Identity` alanına geçirilen değer, Exchange Online'daki gerçek bir posta kutusu nesnesine çözümlenemedi.

İlk olarak posta kutusunun gerçekten Exchange Online'da bulunduğunu doğrulayın:

```powershell
Get-EXOMailbox -Identity "no-reply@xxx.com" | Format-List DisplayName,PrimarySmtpAddress,RecipientTypeDetails
```

Hiçbir posta kutusu döndürülmezse, önce o posta kutusunu oluşturun veya varlığını doğrulayın. `no-reply` gönderen adresi için örneğin bir ortak posta kutusu oluşturabilirsiniz:

```powershell
New-Mailbox -Shared -Name "No Reply" -Alias no-reply -DisplayName "No Reply" -PrimarySmtpAddress no-reply@xxx.com
```

Posta kutusu zaten varsa, `Add-MailboxPermission -Identity ...` alanında kullandığınız değerinin posta kutusunun gerçek adresi, takma adı veya başka bir çözümlenebilir posta kutusu kimliği olduğundan emin olun.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/18-Powershell-Add-MailboxPermission.png)

1. Aynı hizmet hesabına `SendAs` iznini verin.

```powershell
Add-RecipientPermission -Identity "no-reply@contoso.com" -Trustee <SERVICE_PRINCIPAL_ID> -AccessRights SendAs -Confirm:$false
```

Bu adım da Microsoft'un resmi uygulama kimlik bilgisi tabanlı (app-only) SMTP yapılandırmasının bir parçasıdır.

### 3. RustDesk'te yapılandırma

Bu noktada şunlara sahip olmanız gerekir:

- `From` alanında kullanacağınız gönderici adresi
- `Mail Account` alanında kullanacağınız posta kutusu adresi
- `Directory (tenant) ID`
- `Application (client) ID`
- istemci gizli anahtarı `Value`
- `Mail Account` için kullanılan posta kutusunda `FullAccess` ve `SendAs` zaten bulunan, onaylanmış bir Exchange Online uygulama anaizmini (service principal)

RustDesk, Exchange uygulama anaizmi `Identity` bilgisini sormaz; ancak e-postayı test etmeden önce yukarıdaki izin adımlarının tamamlanmış olması gerekir.

1. RustDesk [web konsolunda](../../console/) **Ayarlar** -> **SMTP** bölümüne gidin.
1. OAuth2'yi etkinleştirin ve sağlayıcı olarak **Microsoft 365** seçin.
1. Bu alanları doldurun:

   - `From`
   - `Mail Account`
   - `OAuth2 Tenant ID`
   - `OAuth2 Client ID`
   - `OAuth2 Client secret`

1. Yapılandırmayı kaydetmek ve bir test e-postası göndermek için **Kontrol Et** düğmesine tıklayın.
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/20-RustDesk-SMTP-OAuth2-1.png)
![](/docs/en/self-host/rustdesk-server-pro/smtp/microsoft-365/images/21-RustDesk-SMTP-OAuth2-2.png)

Test e-postası yine de başarısız olursa PowerShell bölümüne geri dönün; Exchange Online uygulama anaizmini, `Authenticated SMTP` değerini ve `Mail Account` içinde kullanılan posta kutusunun posta kutusu izinlerini yeniden kontrol edin.

## Başvurular

- Microsoft Learn: [OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth) kullanarak bir IMAP, POP veya SMTP bağlantısını kimlik doğrulama. Exchange Online uygulama izni ve uygulama anaizmi adımları için kullanılır.
- Microsoft Learn: [Exchange Online'da kimlik doğrulamalı istemci SMTP gönderimini (SMTP AUTH) etkinleştirme veya devre dışı bırakma](https://learn.microsoft.com/en-us/Exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission). `Authenticated SMTP` değerini kontrol edip etkinleştirmek için kullanılır.
- Microsoft Learn: [Exchange yönetim merkezinde ortak posta kutuları oluşturma](https://learn.microsoft.com/en-us/exchange/collaboration/shared-mailboxes/create-shared-mailboxes). Bir ortak posta kutusu oluşturmak için kullanılır.
