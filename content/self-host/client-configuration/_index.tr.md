---
title: "İstemci yapılandırması"
description: "Kendi sunucunuzlar için RustDesk istemcilerini yapılandırın. Logonuzla markalı uygulamalar oluşturmak için özel istemci üreticiyi (Pro), manuel yapılandırmayı, ayarların içe/dışa aktarılmasını ve kurumsal dağıtım stratejilerini içerir."
keywords: ["RustDesk", "istemci yapılandırması", "kimlik sunucusu", "ortak anahtar"]
weight: 300
pre: "<b>2.3. </b>"
---

## Kendi sunucunuzda çalıştırdığınız bir sunucu için RustDesk istemcilerini yapılandırmanın en iyi yolu nedir?

En iyi yapılandırma yöntemi, yönettiğiniz cihaz sayısına ve RustDesk Server Pro kullanıp kullanmadığınıza bağlıdır. Pro dağıtımlarında Özel İstemci Üretici genellikle en iyi seçenektir, çünkü sunucu ayarlarını ve marka kimliğini önceden yükler. Daha küçük veya OSS dağıtımlarında ise manuel yapılandırma, içe/dışa aktarma veya betik ile dağıtım genellikle daha hızlıdır.

## Hangi istemci yapılandırma yöntemini seçmelisiniz?

| Yöntem | En uygun olduğu durum | Neden kullanırdınız |
| --- | --- | --- |
| Özel istemci üretici | RustDesk Server Pro ekipleri | Sunucu ayarlarınızı, marka kimliğinizi ve imzalama iş akışınızı içeren önceden yapılandırılmış istemciler oluşturur |
| Manuel yapılandırma | Test ve küçük dağıtımlar | Birkaç istemciyi kendi sunucunuzda çalıştırdığınız bir sunucuya bağlamanın en hızlı yolu |
| İçe veya dışa aktarma | Bilinen sorunsuz bir kurulumu yeniden kullanma | Aynı sunucu ayarlarını bir istemciden diğerine kopyalar |
| Dağıtım betikleri | RMM, Intune veya büyük çaplı dağıtımlar | RustDesk'i kurar ve yapılandırmayı büyük ölçekte otomatik olarak uygular |
| `--config` komut satırı | Yönetilen kurulumlar ve otomasyon | Betik tabanlı kurulum sırasında bir yapılandırma dizesini etkileşimsiz olarak uygular |

## Çoğu istemci hangi değerlere ihtiyaç duyar?

Çoğu kendi sunucunuzda çalıştırdığınız RustDesk istemcisi yalnızca birkaç değere ihtiyaç duyar:

- `ID Server`: gerekli, genellikle `hbbs` sunucunuzun ana adı veya IP adresi
- `Key`: kendi sunucunuzya şifreli bağlantılar için gerekli
- `API Server`: Pro hesabı oturum açma ve web konsolu özellikleri için gerekli
- `Relay Server`: genellikle isteğe bağlıdır, çünkü açıkça belirtmek istemedikçe RustDesk bunu kendisi çıkarabilir

## 1. Özel istemci üretici (yalnızca Pro, temel plan veya özel plan)

Kendi adınızı, logonuzu, simgenizi, yapılandırmanızı ve imzalı sürümünüzü oluşturabilirsiniz.

Şu anda Windows X64, Mac Arm64 / X64, [Linux](https://twitter.com/rustdesk/status/1788905463678951787), Android Arm 64 desteklenmektedir.

[Video](https://twitter.com/rustdesk/status/1769171628426944539)

![](/docs/en/self-host/client-configuration/images/custom-client-qs.png)
![](/docs/en/self-host/client-configuration/images/web_console_custom_client_config.jpeg)

## 2. Manuel Yapılandırma

RustDesk İstemci ana ekranında kimliğinizin yanındaki Menü düğmesine [ &#8942; ] tıklayın ve ardından Ağ'ı seçin; artık yükseltilmiş ayrıcalıkları kullanarak ayarların kilidini açabilir ve `ID`, `Relay`, `API` ve `Key` değerlerini belirleyebilirsiniz. Bu `Key` değerinin, Pro sürüm satın alımınızla birlikte verilen lisans anahtarından farklı olarak bağlantı şifrelemede kullanılan genel anahtar olduğunu belirtmek önemlidir.

![](/docs/en/self-host/client-configuration/images/network-config.png)

`hbbs` sunucu ana adını veya IP adresini **Kimlik Sunucusu** giriş kutusuna girin (yerel taraf + uzak taraf). Diğer iki adresi boş bırakabilirsiniz, RustDesk bunları otomatik olarak çıkarır (özel olarak ayarlanmadığı sürece) ve Aktarma Sunucusu `hbbr` (21117 bağlantı noktası) anlamına gelir.

e.g.

```nolang
hbbs.example.com
```

veya

```nolang
hbbs.example.com:21116
```

### `Key` Ayarlama

Kendi sunucunuzya şifreli bir bağlantı kurmak için onun genel anahtarını girmeniz gerekir. Bu anahtar genellikle `hbbs` ilk çalıştırıldığında oluşturulur ve çalışma dizininizdeki / data klasörünüzdeki `id_ed25519.pub` dosyasında bulunabilir.

`Pro` kullanıcısı olarak ayrıca `Key` değerini [web konsolundan](/docs/tr/self-host/rustdesk-server-pro/console/) alabilirsiniz.

![](/docs/en/self-host/rustdesk-server-pro/console/images/console-home.png?v2)

### `API Server` Ayarlama

Bu yalnızca `Pro` kullanıcısı içindir. Web konsolunda oturum açabiliyor, ancak RustDesk istemcisinde oturum açamıyorsanız büyük olasılıkla `API Server` değerini doğru ayarlamamışsınızdır.

API Sunucunuz varsayılan `21114` bağlantı noktasında çalışmıyorsa (açık kaynak sürümünden geldiyseniz bu bağlantı noktasını güvenlik duvarına eklemediğiniz olabilir), lütfen `API Server` değerini açıkça belirtin.
Örneğin API Sunucunuz varsayılan HTTPS bağlantı noktasında çalışıyorsa, lütfen `API Server` değerini `https://hbbs.example.com` ile birlikte belirtin.

`API Server` değerini hâlâ doğrulayamıyorsanız, lütfen web konsolunun karşılama sayfasına gidin; `API Server` yukarıdaki resimde gösterilmiştir (`API:` etiketli giriş kutusu).

## 3. İçe Aktarma veya Dışa Aktarma ile Kurulum

1. Bir aygıtta RustDesk istemcisini yapılandırmak için [yukarıdaki](/docs/tr/self-host/client-configuration/#2-manuel-yapılandırma) adımlarını kullanın.
2. Yukarıdaki makinede Ayarlar'a, ardından Ağ'a gidin ve kilidi açın.
3. `Export Server Config` düğmesine tıklayın.
4. Kopyaladığınız dizgiyi Not Defteri'ne veya benzerine yapıştırın.
5. Yeni istemciye gidin, yukarıdakini panoya kopyalayın.
6. RustDesk istemcisinde Ayarlar'a, ardından Ağ'a gidin, kilidi açın ve `Import Server Config` düğmesine tıklayın.
7. Ayarlar otomatik olarak yapıştırılacaktır.
8. `Apply` düğmesine tıklayın.

## 4. Otomatik Yapılandırma

Otomatik kurulum yapmanın en kolay yolu [burada](/docs/tr/self-host/client-deployment/) bulunan dağıtım betiklerini kullanmaktır.

## 5. `Pro` yapılandırmasını panodan içe aktarma

![](/docs/en/self-host/rustdesk-server-pro/console/images/console-home.png?v2)

https://github.com/rustdesk/rustdesk-server-pro/discussions/372#discussioncomment-10473298

## 6. Komut satırı `--config` kullanma
`rustdesk.exe --config <config-string>`

Yapılandırma dizgisini web konsolundan (yukarıdaki resimde görebilirsiniz) veya RustDesk istemcisinde "Ayarlar → Ağ" bölümünden alabilirsiniz ([burada](https://github.com/rustdesk/rustdesk/discussions/7118) bu konuda bir tartışma var).
