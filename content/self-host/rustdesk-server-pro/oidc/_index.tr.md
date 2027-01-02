---
title: "OIDC"
weight: 16
description: "Kullanıcıların Google, Okta, Azure, GitHub, GitLab ve diğerleri gibi kimlik sağlayıcılarıyla oturum açabilmesi için RustDesk Server Pro'da OpenID Connect'i yapılandırın."
keywords: ["RustDesk Server Pro", "OIDC", "tek oturum açma", "kimlik sağlayıcısı"]
---

Kullanıcıların ayrı yerel kimlik bilgileri yerine mevcut bir kimlik sağlayıcısıyla oturum açabilmesi için RustDesk Server Pro'da OpenID Connect kullanın.

- Mevcut `Google`, `Okta`, `Facebook`, `Azure`, `GitHub`, `GitLab` vb. hesaplarınızı kullanarak `RustDesk Pro` hesabınızı kolayca oluşturun ve oturum açın.
- Spesifikasyon için [OpenID Connect Core 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-core-1_0.html) sayfasına bakın.

## RustDesk Server Pro'da OIDC nedir?

OIDC, RustDesk Server Pro'nun oturum açma işlemini harici bir kimlik sağlayıcısına devretmesini sağlar. Ayrı RustDesk parolalarını yönetmek yerine kullanıcılar, kimlik, erişim denetimi ve hesap yaşam döngüsü için zaten kullandığınız sağlayıcıyla kimlik doğrular.

## Yerel hesaplar yerine OIDC'yi ne zaman kullanmalısınız?

- Zaten Azure, Okta, GitHub, GitLab, Google veya başka bir OIDC destekleyen sağlayıcı kullanıyorsanız
- Merkezi parola politikaları ve tek oturum açma istiyorsanız
- Tek bir kimlik sisteminden kullanıcı erişimini devre dışı bırakmak veya sonlandırmak istiyorsanız
- RustDesk hesap oluşturmayı ve oturum açmayı mevcut kuruluş kimliğinize bağlamak istiyorsanız

## OIDC kurulum kontrol listesi

1. Kimlik sağlayıcınızda bir uygulama oluşturun.
2. İstemci kimliğini, istemci sırrını, sağlayıcının (issuer) URL’sini ve sağlayıcıya özel tüm uç noktaları toplayın.
3. Sağlayıcı ayarlarını RustDesk Server Pro'ya ekleyin.
4. Genel olarak kullanıma sunmadan önce yönetici yetkisi olmayan bir hesapla oturum açmayı test edin.

## Sağlayıcı örnekleri
{{% children depth="4" showhidden="true" %}}
