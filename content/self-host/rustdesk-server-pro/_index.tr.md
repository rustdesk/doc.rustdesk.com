---
title: "RustDesk Server Pro"
description: "RustDesk Server Pro için eksiksiz rehber: profesyonel dağıtımlara yönelik kurumsal kimlik doğrulama (OIDC, LDAP, 2FA), web konsolu, API erişimi ve gelişmiş güvenlik kontrolleri sunan premium kendi sunucunuzda çalıştırma uzak masaüstü çözümü."
keywords: ["RustDesk Server Pro", "web konsolu", "merkezi yönetim", "sunucu kurulumu"]
weight: 200
pre: "<b>2.2. </b>"
---

RustDesk Server Pro, RustDesk Server çekirdeğinin üzerinde merkezi yönetim, kimlik entegrasyonları ve gelişmiş kontroller gerektiren ekipler için ticari kendi sunucunuzda çalıştırma dağıtım seçeneğidir.

## RustDesk Server Pro hakkında kısa bilgiler

- Merkezi yönetim özellikleri, kimlik entegrasyonları veya politika denetimi gerektiğinde Pro'yu seçin.
- En hızlı ve en kolay kurulum için [Docker](/docs/tr/self-host/rustdesk-server-pro/installscript/docker/) ile başlayın.
- `systemd` ile betik tabanlı bir Linux kurulumu istiyorsanız [install.sh](/docs/tr/self-host/rustdesk-server-pro/installscript/script/) kullanın.
- [Windows kurulum yolunu](/docs/tr/self-host/rustdesk-server-pro/installscript/windows/) eski bir yöntem olarak değerlendirin.
- Sunucu başlatıldıktan hemen sonra HTTPS, lisanslama ve istemci yapılandırması için plan yapın.

{{% notice note %}}
- Pro'nun size uygun olup olmadığına mı karar veriyorsunuz? [RustDesk for enterprise](https://rustdesk.com/blog/rustdesk-for-enterprise) sayfasına bakın.
{{% /notice %}}

## RustDesk Server Pro'yu ne zaman seçmelisiniz

RustDesk Server OSS yeterli gelmediğinde ve aşağıdakilere ihtiyaç duyduğunuzda RustDesk Server Pro'yu seçin:

- Hesap
- [Web konsolu](/docs/tr/self-host/rustdesk-server-pro/console/)
- [API](https://github.com/rustdesk/rustdesk/wiki/FAQ#api-of-rustdesk-server-pro)
- [OIDC](/docs/tr/self-host/rustdesk-server-pro/oidc/), [LDAP](/docs/tr/self-host/rustdesk-server-pro/ldap/), [2FA](/docs/tr/self-host/rustdesk-server-pro/2fa/)
- [Adres defteri](/docs/tr/self-host/rustdesk-server-pro/address-book/)
- [Log yönetimi](/docs/tr/self-host/rustdesk-server-pro/audit-logs/) (Bağlantı, dosya aktarımı, alarm vb.)
- Cihaz yönetimi
- [Güvenlik ayarları](/docs/tr/self-host/rustdesk-server-pro/strategy/) senkronizasyonu
- [Erişim denetimi](/docs/tr/self-host/rustdesk-server-pro/permissions/)
- [Birden fazla aktarma sunucusu](/docs/tr/self-host/rustdesk-server-pro/relay/) (size en yakın aktarmayı otomatik olarak seçer)
- [Özel istemci oluşturucu](/docs/tr/self-host/client-configuration/#1-özel-istemci-üretici-yalnızca-pro-temel-plan-veya-özel-plan)
- WebSocket
- Web istemcisinde kendi sunucunuzda çalıştırma

{{% notice note %}}
- Kendi sunucunuzu evinizde/iş yerinizde kurduysanız ve genel IP/alan adıyla bağlantı kuramıyorsanız, lütfen [bu makaleye](/docs/tr/self-host/nat-loopback-issues/) göz atın.
{{% /notice %}}

{{% notice note %}}
- Devam etmeden önce önce şunu okumanızı öneririz: [Kendi sunucunuzda çalıştırılan sunucu nasıl çalışır?](/docs/tr/self-host/#bağlantı-nasıl-kurulur).
{{% /notice %}}

## Donanım gereksinimleri

En düşük seviyedeki VPS kullanım senaryolarınız için yeterlidir. Sunucu yazılımı CPU ve bellek açısından yoğun değildir. 2 CPU/4 GB Vultr sunucuda barındırdığımız genel kimlik sunucumuz 1,0 milyondan fazla ucu desteklemektedir. Her aktarma bağlantısı saniyede ortalama 180 kb tüketir. 1 CPU çekirdeği ve 1 GB RAM, 1000 eş zamanlı aktarma bağlantısını desteklemek için yeterlidir. Büyük ölçekte boyutlandırma için [50.000–200.000 cihaza ölçeklendirme](https://rustdesk.com/blog/rustdesk-scale-50000-200000-devices) sayfasına bakın.

## Makale eğitimleri
[Adım Adım Kılavuz: Güvenli Uzak Erişim İçin Docker ile RustDesk Server Pro'yu Bulutta Kendi Sunucunuzda Çalıştırma](https://www.linkedin.com/pulse/step-by-step-guide-self-host-rustdesk-server-pro-cloud-montinaro-fwnmf/)

## Video eğitimleri

[Başlangıç Kılavuzu: Yeni Başlayan Linux Kullanıcıları İçin RustDesk Server Pro'yu Kendi Sunucunuzda Çalıştırma](https://www.youtube.com/watch?v=MclmfYR3frk)

[Hızlı Kılavuz: İleri Düzey Linux Kullanıcıları İçin RustDesk Server Pro'yu Kendi Sunucunuzda Çalıştırma](https://youtu.be/gMKFEziajmo)


## Lisans

Lisansı https://rustdesk.com/pricing.html, alabilirsiniz; daha fazla ayrıntı için lütfen [lisans](/docs/tr/self-host/rustdesk-server-pro/license/) sayfasını kontrol edin.

## Başlarken
### 1, Kurulum

```
bash <(wget -qO- https://get.docker.com)
wget rustdesk.com/pro.yml -O compose.yml
sudo docker compose up -d
```

Ayrıntılar için lütfen [Docker](/docs/tr/self-host/rustdesk-server-pro/installscript/docker/).

### 2, Gerekli Bağlantı Noktaları

`21114`-`21119` TCP ve `21116` UDP bağlantı noktalarının açık olması gerekir; güvenlik duvarı kurallarını ve Docker bağlantı noktası eşlemesini ayarlarken bu bağlantı noktalarının yapılandırıldığından lütfen emin olun.

Bu bağlantı noktaları hakkında daha fazla bilgi için lütfen [buraya](/docs/tr/self-host/#gerekli-bağlantı-noktaları) göz atın.

### 3, Lisansı ayarlayın

`http://<server ip>:21114` adresine erişerek web konsolunuzu açın ve varsayılan kimlik bilgileri admin/test1234 `admin`/`test1234` ile [oturum açın](/docs/tr/self-host/rustdesk-server-pro/console/#oturum-açma). Lisansı ayarlamak için [bu kılavuza](/docs/tr/self-host/rustdesk-server-pro/license/#lisans-ayarlama) uyun.

### 4, Web konsolu için HTTPS kurulumu

> Deneme süresinde HTTPS kullanmak istemiyorsanız bu adımı atlayabilirsiniz, ancak HTTPS kurulumundan sonra istemcinin API adresini değiştirmeyi unutmayın.

İşte [manuel HTTPS kurulumu](/docs/tr/self-host/rustdesk-server-pro/faq/#web-konsolu-için-httpsi-manuel-olarak-kurma) için basit bir eğitim.

### 5, İstemciyi kendi sunucunuzyu kullanacak şekilde yapılandırın

https://rustdesk.com/docs/tr/self-host/client-configuration/

### 6, WebSocket kurulumu

Web istemcisinin veya [masaüstü / mobil istemcinin](/docs/tr/self-host/client-configuration/advanced-settings/#allow-websocket) WebSocket ile düzgün çalışabilmesi için ters vekil yapılandırmanıza aşağıdaki ayarları eklemeniz gerekir.

[Güvenli WebSocket yapılandırması](/docs/tr/self-host/rustdesk-server-pro/faq/#8-tüm-platformlar-için-güvenli-iletişimi-etkinleştirmek-üzere-kimlik-sunucusu-ve-aktarma-sunucusuna-websocket-secure-wss-desteği-ekleyin)


## Sunucuyu Yükseltme

Bu [kılavuz](/docs/tr/self-host/rustdesk-server-pro/faq/#rustdesk-server-pronun-yeni-bir-sürümü-çıktı-nasıl-yükseltebilirim), RustDesk Server Pro'yu daha düşük bir sürümden nasıl yükselteceğinizi, farklı kurulum yöntemlerini ele almaktadır.

## Yeni sunucuya taşıma ve yedekleme / geri yükleme

İşte ayrıntılı bir [eğitim](https://github.com/rustdesk/rustdesk-server-pro/discussions/184).

## Lisansı taşıma

Lütfen bu [kılavuza](/docs/tr/self-host/rustdesk-server-pro/license/#faturalar-lisans-getirme-ve-taşıma) uyun.

## Lisansı yükseltme

Daha fazla kullanıcı ve cihaz için lisansınızı herhangi bir zamanda yükseltmek üzere [bu kılavuza](/docs/tr/self-host/rustdesk-server-pro/license/#lisans-yenilemeyükseltme) uyun.

## Güvenlik hakkında

https://github.com/rustdesk/rustdesk/discussions/9835
