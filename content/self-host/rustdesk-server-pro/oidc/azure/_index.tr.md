---
title: "Azure"
weight: 16
description: "RustDesk Server Pro için Microsoft Entra ID'yi (Azure) bir OpenID Connect sağlayıcısı olarak yapılandırın. Azure Portal'daki uygulama kaydı ve OIDC kurulum adımlarını izleyin."
keywords: ["RustDesk Server Pro", "Azure", "OIDC", "Microsoft Entra"]
---

RustDesk Server Pro'yu OpenID Connect ile Microsoft Entra ID'ye bağlamak için bu kılavuzu kullanın.

## Azure OIDC kurulumu ne yapar?

Bu kurulum, kullanıcıların OpenID Connect kullanarak Microsoft Entra ID hesaplarıyla RustDesk Server Pro'da oturum açmasını sağlar. Uygulamada, RustDesk'i Azure'da bir uygulama olarak kaydedersiniz, istemci kimlik bilgilerini RustDesk Pro'ya kopyalarsınız ve RustDesk Pro'yu Entra kiralayıcı yayınlayıcı URL'sine yönlendirirsiniz.

## Azure OIDC kontrol listesi

- Kullanmak istediğiniz son geri çağırma kaynağı üzerinden RustDesk Pro web konsolunu açın.
- Microsoft Entra ID'de bir uygulama kaydı oluşturun.
- Azure'daki `Client ID` değerini RustDesk Pro'ya kopyalayın.
- Bir istemci sırrı oluşturun ve sır değerini hemen kaydedin.
- `Directory (tenant) ID` değerinizle yayınlayıcı URL'sini oluşturun.

## Hangi Azure değerleri RustDesk Pro'ya girilir?

| RustDesk Pro alanı | Azure kaynağı |
| --- | --- |
| Geri çağırma URL'si | RustDesk Pro OIDC ayarlar sayfasından kopyalayın |
| İstemci Kimliği | Azure uygulama genel bakışındaki `Application (client) ID` |
| İstemci sırrı | `Certificates & secrets` altında oluşturulan `Value` sırrı |
| Yayınlayıcı | `https://login.microsoftonline.com/<Directory (tenant) ID>/v2.0` |

## Video eğitimi

[https://www.youtube.com/watch?v=izGxSmifURI](https://www.youtube.com/watch?v=izGxSmifURI)

## Yapılandırma

1. [Azure portal](https://portal.azure.com) oturum açın.
2. **Microsoft Entra ID** araması yapın ve seçin.
3. Sol menüde [**Uygulama kayıtları**](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps) seçin ve **Yeni kayıt** tıklayın.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/1-Azure-NewRegistration.png)
4. RustDesk Pro konsolunu açın, **Ayarlar** sayfasında **OIDC** modülünü tıklayın. Ardından **Geri çağırma URL'si**'ni kopyalayın. **Not**: **Geri çağırma URL'si** düzenlenebilir değildir, `Path` kısmı `api/oidc/callback` olarak sabittir ve `Protocol://Host:Port` kısmı geçerli web sayfasının kaynağıdır. `http://localhost:8000/<path>` adresi üzerinden açarsanız **Geri çağırma URL'si** `http://localhost:8000/api/oidc/callback` olur. `https://192.168.0.1:8000/<path>` adresi üzerinden açarsanız **Geri çağırma URL'si** `https://192.168.0.1:8000/api/oidc/callback` olur. Azure `https://` veya `http://localhost` kullanmak zorunda olduğundan, lütfen RustDesk Pro konsolunuzu açmak için uygun adresi seçin.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/12-RustDesk-Callback.png)
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/2-Azure-Register-RecirectURIs-Restrictions.png)
5. **Ad**'ı girin, **Desteklenen hesap türleri**'ni seçin ve RustDesk Pro'daki **Yönlendirme URI**'sini yapıştırın.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/2-Azure-Register.png)
6. RustDesk Pro'da **Yeni kimlik doğrulama sağlayıcısı**'nı tıklayın.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/3-RustDesk-NewAuthProvider.png)
7. Azure'da kullanmak istediğiniz uygulamayı seçin, **Genel bakış**'ı tıklayın ve **Uygulama (istemci) Kimliği**'ni kopyalayın.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/4-Azure-ClientID.png)
8. RustDesk Pro'da **İstemci Kimliği**'ni yapıştırın.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/5-RustDesk-ClientID.png)
9. Azure'da **Sertifikalar ve sırlar** bölümünde yeni bir istemci sırrı oluşturun veya seçin, genellikle Yeni.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/6-Azure-NewOrSelectClientSecret.png)
10. Azure'da istemci sırrının değerini kopyalayın. **Not**: Bu değer yalnızca ilk kaydettiğinizde görünür. Sayfadan ayrıldıktan sonra artık görünmez. Lütfen bu değeri düzgün bir şekilde saklayın.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/7-Azure-CopySecretValue.png)
11. RustDesk Pro'da istemci sırrı değerini yapıştırın.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/8-RustDesk-FillClientSecret.png)
12. RustDesk Pro'da **Yayınlayıcı** alanını `https://login.microsoftonline.com/<Directory (tenant) ID>/v2.0` ile doldurun. Lütfen `Directory (tenant) ID` değerini **Dizin (kiralayıcı) Kimliği** ile değiştirin. **Dizin (kiralayıcı) Kimliği** Azure'daki uygulama **Genel bakış** panelinde bulunur.
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/9-RustDesk-Issuer.png)
![](/docs/en/self-host/rustdesk-server-pro/oidc/azure/images/10-Azure-TenantID.png)

## Başvurular

- [Azure AD ile bir OpenID Connect sağlayıcısı kurma](https://learn.microsoft.com/en-us/power-pages/security/authentication/openid-settings)
- [Microsoft kimlik platformunda OpenID Connect](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-protocols-oidc)
