---
title: RustDesk Server OSS
description: "Ücretsiz ve açık kaynaklı RustDesk Server OSS ile kendi kimlik ve aktarma hizmetlerinizi çalıştırın. Ortamınıza uygun kurulum yöntemini seçin."
keywords: ["RustDesk Server OSS", "açık kaynak", "kimlik sunucusu", "aktarma sunucusu"]
weight: 100
pre: "<b>2.1. </b>"
---

RustDesk Server OSS, RustDesk'in ücretsiz ve açık kaynaklı sunucu sürümüdür. Kimlik ve aktarma hizmetlerini kendi bulut ortamınızda veya yerel altyapınızda çalıştırabilirsiniz.

Kurulumu, ağ yapılandırmasını ve güncellemeleri kendiniz yönetmek istiyorsanız OSS uygundur. Web konsolu, API erişimi, OIDC, LDAP, iki faktörlü kimlik doğrulama veya merkezi cihaz yönetimi gerekiyorsa [RustDesk Server Pro (İngilizce)](/docs/en/self-host/rustdesk-server-pro/) ile karşılaştırın.

{{% notice note %}}
[Kendi uzak masaüstü sunucunuzu neden kurmalısınız? (İngilizce)](https://rustdesk.com/blog/why-self-host-remote-desktop-software)
{{% /notice %}}

## OSS sürümünde neler var?

- `hbbs` cihaz kimliklerini yönetir ve doğrudan bağlantı kurulmasına yardımcı olur.
- `hbbr` doğrudan bağlantı kurulamadığında trafiği aktarır.
- Belgelerden ve [Discord topluluğundan](https://discord.com/invite/nDceKgxnkV) kurulum desteği alabilirsiniz.

## Kuruluma başlama

- Kurulum yöntemlerini karşılaştırmak için [kurulum rehberine](/docs/tr/self-host/rustdesk-server-oss/install/) bakın.
- Konteyner kullanacaksanız [Docker rehberini (İngilizce)](/docs/en/self-host/rustdesk-server-oss/docker/) inceleyin.
- Windows sunucuları için [Windows ve PM2 veya NSSM (İngilizce)](/docs/en/self-host/rustdesk-server-oss/windows/) rehberini kullanın.
- NAS cihazları için [Synology rehberini (İngilizce)](/docs/en/self-host/rustdesk-server-oss/synology/) izleyin.

{{% notice note %}}
Ev veya ofis ağınızda kurduğunuz sunucuya genel IP adresi ya da alan adıyla bağlanamıyorsanız [NAT geri döngüsü sorunlarına (İngilizce)](/docs/en/self-host/nat-loopback-issues/) bakın.
{{% /notice %}}

{{% children depth="3" showhidden="true" %}}
