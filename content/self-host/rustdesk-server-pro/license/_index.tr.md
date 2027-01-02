---
title: "Lisans"
weight: 15
description: "RustDesk Server Pro lisansınızı satın alın ve web konsolunda etkinleştirin. Lisansı nereden alacağınızı ve satın alma sonrası nasıl etkinleştireceğinizi veya değiştireceğinizi öğrenin."
keywords: ["RustDesk Server Pro", "lisans", "etkinleştirme", "yenileme"]
---

Bir RustDesk Server Pro lisansını nasıl satın alacağınızı, etkinleştireceğinizi ve güncelleyeceğinizi anlamak için bu sayfayı kullanın.

## RustDesk Server Pro lisanslaması nasıl çalışır?

RustDesk Server Pro lisansı, her bir aktarma düğümüne değil `hbbs` sunucusuna bağlıdır. Lisansı fiyatlandırma sayfasından satın alır, Web Konsolu'nda girer ve ardından yenilemeleri, yükseltmeleri, faturaları ve taşımaları lisans portalı üzerinden yönetirsiniz.

## Lisans hakkında kısa bilgiler

- Bir lisans, bir seferde bir `hbbs` makinesine atanır
- `hbbr` aktarma sunucuları ayrı bir lisans gerektirmez
- Yenilemeler ve yükseltmeler lisans portalında yapılır, ardından lisans Web Konsolu'nda yenilenerek etkinleştirilir
- Taşıma, eski makinenin bağlantısını kesip lisansı yeni sunucuda ayarlayarak yapılır
- Sunucu doğrudan internete erişemiyorsa, lisans doğrulaması için bir vekil sunucu yapılandırabilirsiniz

{{% notice note %}}
İlgili kaynaklar: [hangi cihazlar yönetilen cihaz sayılır?](https://rustdesk.com/blog/what-counts-as-a-managed-device) ve [abonelik süresi içinde lisans yükseltme](https://rustdesk.com/blog/upgrade-rustdesk-license-mid-subscription).
{{% /notice %}}

## Lisans satın alma

Lisansınızı [https://rustdesk.com/pricing.html](https://rustdesk.com/pricing.html) adresinden satın alın. Stripe ödeme sayfasında geçerli bir e-posta adresi girin. Ödeme başarıyla tamamlandığında lisans (ve ayrı bir e-postayla fatura) e-posta adresinize gönderilecektir.

![](/docs/en/self-host/rustdesk-server-pro/license/images/stripe.jpg)

## Lisans ayarlama

Web Konsolu'nda (`http://<rustdesk-server-pro-ip>:21114`) yönetici olarak oturum açın.

- İlk kurulumda **Enter License** penceresindeki **License** alanına e-postayla aldığınız kodu girin ve **OK** düğmesine tıklayın.
- Lisansı değiştirmek için **Settings → License → Edit** yolunu izleyin. Yeni kodu girin ve **OK** düğmesine tıklayın.

| Lisans ayarlama | Lisans değiştirme |
| --- | --- |
| ![İlk kurulumda lisans kodunu girme](/docs/en/self-host/rustdesk-server-pro/license/images/set.png) | ![Ayarlar üzerinden lisans kodunu değiştirme](/docs/en/self-host/rustdesk-server-pro/license/images/change.png) |

## Lisans yenileme/yükseltme

Lisans yenileme/yükseltme, aşağıda belirtildiği gibi [lisans portalı](https://rustdesk.com/self-host/account/) üzerinden bulunabilir; yukarıdaki resimde belirtildiği gibi lisansı satın almak için kullandığınız e-posta ile oturum açın.

| Yenileme/yükseltme işlemlerine sahip lisans sayfası | Yükseltme penceresi |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-pro/license/images/renew.jpg?v2) | ![](/docs/en/self-host/rustdesk-server-pro/license/images/upgrade.png) |

Ödemeyi yaptıktan sonra lütfen etkinleştirmek için lisansı [aşağıdaki gibi](/docs/tr/self-host/rustdesk-server-pro/license/#lisansı-yenileme) yenileyin.

### Lisansı yenileme
Ödemeden sonra, aşağıda belirtildiği gibi manuel olarak etkinleştirmek için Web Konsolu'na geçmeniz gerekir. Sadece `Edit` öğesine, ardından `OK` öğesine tıklayın; hiçbir şeyi düzenlemenize gerek yok, çünkü lisans anahtarınız aynı kalır.

![](/docs/en/self-host/rustdesk-server-pro/license/images/updatelic.jpg)

## Faturalar, Lisans Getirme ve Taşıma

Lisans yalnızca bir makinede kullanılabilir (yalnızca hbbs içindir, hbbr için lisans gerekmez); başka bir makineye taşımak, lisansınızı getirmek veya faturaları indirmek istiyorsanız lütfen [https://rustdesk.com/self-host/account/](https://rustdesk.com/self-host/account/) adresine gidin. Stripe ödemesinde kullanılan e-posta adresiyle oturum açın, taşımak istediğiniz eski makinenin bağlantısını aşağıdaki gibi kesin; yeni sunucunun Web Konsolu'nda lisansı ayarladığınızda lisans otomatik olarak atanır ve konsolda kaydedilir.

![](/docs/en/self-host/rustdesk-server-pro/license/images/unbind.jpg)

## Vekil sunucu
Sunucunuz lisansı doğrudan doğrulamak için internete erişemiyorsa, örneğin `proxy=http://username:password@example.com:8080 ./hbbs` gibi bir vekil sunucu ekleyebilirsiniz.

Alternatif olarak, çalışma dizinindeki (`id_ed25519` / `db.sqlite3` dosyalarının bulunduğu yer) `.env` dosyasına `proxy=http://username:password@example.com:8080` ekleyebilirsiniz.

`http`, `https` veya `socks5` ile değiştirilebilir. `username` / `password` / `port` yoksa, `proxy=http://example.com` olabilir.
