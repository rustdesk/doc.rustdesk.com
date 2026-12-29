---
title: "2FA"
weight: 16
description: "RustDesk Server Pro'da e-posta doğrulama veya Authy, Microsoft Authenticator veya Google Authenticator gibi TOTP uygulamalarıyla iki faktörlü kimlik doğrulamayı etkinleştirin."
keywords: ["RustDesk Server Pro", "iki faktörlü kimlik doğrulama", "2FA", "oturum açma"]
---

Daha güçlü hesap güvenliği için RustDesk Server Pro'da iki faktörlü kimlik doğrulamayı etkinleştirmek üzere bu kılavuzu kullanın.

Hesabınıza oturum açarken İki Faktörlü Kimlik Doğrulama (2FA) doğrulamasını açmak hesap güvenliğini artırabilir.

## Hangi 2FA yöntemini seçmelisiniz?

| Yöntem | En uygun olduğu durum | Neden kullanırdınız |
| --- | --- | --- |
| E-posta doğrulama | Zaten SMTP'ye dayanan daha basit dağıtımlar | Kullanıcılar zaten bir kimlik doğrulama uygulaması kullanmadığında uygulanması en kolay olan |
| TOTP | Daha güçlü günlük hesap güvenliği | Uzun vadeli yönetici ve işletici hesapları için daha güvenli ve daha standart |

## 2FA hakkında kısa bilgiler

- RustDesk Server Pro e-posta doğrulama ve TOTP'yi destekler
- TOTP etkinleştirildiğinde e-posta oturum açma doğrulaması artık kullanılmaz
- TOTP kurulumu 6 yedek kod oluşturur
- Yedek kodlar yalnızca bir kez kullanılabilir
- Süresi dolmuş 2FA yine de çalışabilir, ancak yeniden etkinleştirmek daha iyi güvenlik için sırrı yeniler

Web konsolumuz şu anda iki tür 2FA'yı desteklemektedir:

1. E-posta doğrulama
2. TOTP. Doğrulama kodunu oluşturmak için üçüncü taraf bir kimlik doğrulama uygulaması gereklidir, örneğin [Authy](https://authy.com), [Microsoft Authenticator](https://www.microsoft.com/en-us/security/mobile-authenticator-app/) ve [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) kimlik doğrulama uygulaması.

İlk olarak hesap ayarları sayfasına gitmeniz gerekir.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/1-settings-account.png)

## E-posta doğrulaması

Giriş için e-posta doğrulamasını etkinleştirmek adına şunları yapmanız gerekir:

1. E-posta adresi belirleyin.
2. `Enable email login verification` seçeneğini etkinleştirin.
3. `Submit` düğmesine tıklayın.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/2-2fa-email-1.png)

Bir sonraki girişimizde RustDesk bize bir doğrulama kodu içeren e-posta gönderecek ve web sayfası da doğrulama sayfasına yönlendirilecek.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/2-2fa-email-2.png)

## TOTP

TOTP yaygın olarak kullanılan bir 2FA yöntemidir; bu nedenle RustDesk Server Pro'nun web konsolunda 2FA, TOTP doğrulaması anlamına gelir.

### Kimlik doğrulama uygulaması hazırlayın

İlk olarak bir kimlik doğrulama uygulaması hazarlamanız gerekir.
Bu türlerden birini seçebilirsiniz: [Authy](https://authy.com), [Microsoft Authenticator](https://www.microsoft.com/en-us/security/mobile-authenticator-app/) ve [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) kimlik doğrulama uygulamaları.

### 2FA'yı etkinleştirin

Ayarlar sayfasında `Enable 2FA` düğmesi görüntelleniyorsa 2FA şu anda etkin değildir.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-1.png)

Düğmeye tıklayın ve 2FA'yı etkinleştirmek için bir form açılacaktır.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-2.png)

Kimlik doğrulama uygulamasını açın ve QR kodu tarayarak bir hesap ekleyin.

QR kodu taramanız uygun değilse buradan kodu doğrudan da girebilirsiniz.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-3.png)

Hesabı kimlik doğrulama uygulamasında ekledikten sonra, 2FA'yı açmak için kimlik doğrulama uygulamasındaki doğrulama kodunu girin.

2FA başarıyla açıldıktan sonra RustDesk Server Pro ayrıca 6 adet **yedek koda** bağlanacaktır. Böylece kimlik doğrulama uygulamasını kullanamazsanız bile bu **yedek kodları** kullanarak doğrulamayı geçebilirsiniz.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-4.png)

{{% notice note %}}
1. Bu yedek kodlar yalnızca bir kez kullanılabilir.

2. Lütfen yedek kodları güvenli bir yerde saklayın.
{{% /notice %}}

### Giriş doğrulaması

2FA etkinleştirildiğinde e-posta ile giriş doğrulaması artık kullanılmaz. Bunun yerine 2FA giriş doğrulaması kullanılacaktır.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-login-5.png)

Giriş yaparken doğrulama sayfasına yönlendirileceksiniz.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-enable-login-6.png)

### Ayarları değiştirme

2FA etkinleştirildiğinde hesap ayarlarını değiştirmek için ek 2FA doğrulaması gerekir.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-settings-1.png)

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-settings-2.png)

### 2FA durumu

2FA'nın toplam 3 durumu vardır: etkin değil, etkin ve süresi dolmuş.

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-state-not-enabled.png)

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-state-enabled.png)

![](/docs/en/self-host/rustdesk-server-pro/2fa/images/3-2fa-state-expired.png)

{{% notice note %}}
2FA süresi dolduktan sonra da normal şekilde kullanılabilir. Bu yalnızca 2FA ayarlarının uzun süredir değiştirilmediği (varsayılan olarak 180 gün) anlamına gelir. Güvenlik açısından 2FA'yı yeniden etkinleştirmenizi, böylece gizli verilerin güncellenebilmesini öneririz.
{{% /notice %}}
