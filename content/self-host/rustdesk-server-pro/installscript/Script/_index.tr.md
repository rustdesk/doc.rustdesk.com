---
title: "install.sh"
weight: 4
description: "Lisansı aldıktan sonra install.sh betiğiyle RustDesk Server Pro'yu Linux'a kurun. Bu yöntemi, Pro sunucusu bileşenlerinin basit ve betikle kurulumu için kullanın."
keywords: ["RustDesk Server Pro", "install.sh", "Linux", "kurulum betiği"]
---

Kendi hizmet kurulumunuzu sıfırdan yazmadan, basit bir Linux tabanlı RustDesk Server Pro kurulumı yapmak istiyorsanız `install.sh` yöntemini kullanın.

{{% notice note %}}
[https://rustdesk.com/pricing/](https://rustdesk.com/pricing/) adresinden lisansınızı almayı unutmayın; ayrıntılar için [license](/docs/tr/self-host/rustdesk-server-pro/license/) sayfasını inceleyin.

Lütfen bu basit kurulumu yapmadan önce önce [OSS installation](/docs/tr/self-host/rustdesk-server-oss/install/) bölümünü okuyun. Altta yatan ayrıntılar orada.
{{% /notice %}}

## install.sh ne zaman kullanılmalı?

`systemd` ile bir Linux ana makinesine RustDesk Server Pro'yu en hızlı şekilde kurmak istiyorsanız `install.sh` kullanın. Betiğin bağımlılıkları kurması, ikili dosyaları yerleştirmesi, hizmetler oluşturması ve isteğe bağlı olarak web konsolu için HTTPS hazırlamasını istediğiniz sade tek sunucu kurulumları için en uygunudur.

## install.sh hakkında kısa bilgiler

- `systemd` ile basit bir Linux dağıtımı yapmak için bu yöntemi kullanın.
- Daha kolay yükseltme, geri alma ve konteyner tabanlı işlemler istiyorsanız [Docker](/docs/tr/self-host/rustdesk-server-pro/installscript/docker/#docker-compose-önerilen) kullanın.
- Başlamadan önce Pro lisansınızı hazır bulundurun.
- Bir alan adı kullanırsanız, betik ayrıca HTTPS için `nginx` ve `certbot` kurulumunu da yapabilir.
- İlk kurulumdan sonraki yükseltmeler için `update.sh` kullanın.

## Kurulum

RustDesk Server Pro'yu kurmak için yukarıdaki komutu Linux terminalinize kopyalayıp yapıştırın.

`wget -qO- https://raw.githubusercontent.com/rustdesk/rustdesk-server-pro/main/install.sh | bash`

{{% notice note %}}
[Docker imajını](/docs/tr/self-host/rustdesk-server-pro/installscript/docker/#docker-compose-önerilen) kullanmanızı öneririm; çözümü dağıtma ve güncelleme sürecini büyük ölçüde kolaylaştırır. Kaynak tüketimi de çok düşüktür.

Ayrıca lütfen yukarıdaki komutu yazma izninizin olmadığı bir dizin yerine ev dizininiz altında çalıştırın.
{{% /notice %}}

Ne yapar:

- Birkaç bağımlılığı kurar
- Kullanılabiliyorsa UFW güvenlik duvarını yapılandırır
- `/var/lib/rustdesk-server` çalışma dizini ve `/var/log/rustdesk-server` günlük dizini oluşturur
- Yürütülebilir dosyaları `/usr/bin` dizinine kurar
- RustDesk Pro Services'i indirir ve yukarıdaki klasöre çıkarır
- hbbs ve hbbr için systemd servisleri oluşturur (servis adları `rustdesk-hbbs.service` ve `rustdesk-hbbr.service`)
- Etki alanı (Domain) seçeneğini seçerseniz Nginx ve Certbot kurar; API'nin `443` bağlantı noktasında (HTTPS) kullanılabilmesini sağlar ve `80` bağlantı noktası üzerinden bir SSL sertifikası alır, sertifika otomatik olarak yenilenir. HTTPS hazır olduğunda lütfen `https://yourdomain.com:21114` yerine `https://yourdomain.com` ile erişin.

{{% notice note %}}
Web konsolu için HTTPS'i nasıl [elle kurarsınız](/docs/tr/self-host/rustdesk-server-pro/faq/#web-konsolu-için-httpsi-manuel-olarak-kurma).
{{% /notice %}}

{{% notice note %}}
systemd servisi başlatılamıyorsa bu büyük olasılıkla SELinux ile ilgilidir, lütfen [bunu](/docs/tr/self-host/rustdesk-server-pro/faq/#selinux) kontrol edin.
{{% /notice %}}

{{% notice note %}}
İstemcileriniz sunucunuza bağlanamıyorsa veya web konsoluna erişemiyorsanız lütfen [bunu](/docs/tr/self-host/rustdesk-server-pro/faq/#güvenlik-duvarı) kontrol edin.
{{% /notice %}}

## Yükseltme

Mevcut RustDesk Server Pro kurulumunuzu yükseltmek için yukarıdaki komutu Linux terminalinize kopyalayıp yapıştırın; bu komut yerel olarak da saklanabilir ve cron ile zamanlanabilir.

`wget -qO- https://raw.githubusercontent.com/rustdesk/rustdesk-server-pro/main/update.sh | bash`

{{% notice note %}}
Bu betikle ilgili sorunlarla karşılaşırsanız, betiği adım adım gözden geçirip işlemleri tek tek manuel olarak uygulamanızı öneririm.

Ayrıca lütfen yukarıdaki komutu yazma izninizin olmadığı bir dizin yerine ev dizininiz altında çalıştırın.
{{% /notice %}}

Ne yapar:

- RustDesk Server Pro'nun yeni sürümlerini denetler
- Yeni bir sürüm bulursa API dosyalarını kaldırır ve yeni yürütülebilir dosyaları ile API dosyalarını indirir

## Açık kaynaktan dönüştürme

RustDesk Server'dan RustDesk Server Pro'ya geçiş yapmak için yukarıdaki komutu Linux terminalinize kopyalayıp yapıştırın.

`wget -qO- https://raw.githubusercontent.com/rustdesk/rustdesk-server-pro/main/convertfromos.sh | bash`

{{% notice note %}}
Lütfen güvenlik duvarınıza `21114` TCP bağlantı noktasını ekleyin; bu, web konsolu ve RustDesk istemcisinde kullanıcı oturum açma için ek bir bağlantı noktasıdır.
{{% /notice %}}

{{% notice note %}}
Bu betikle ilgili sorunlarla karşılaşırsanız bir Docker kurulumuna geçmenizi öneririm. Alternatif olarak betiği gözden geçirip işlemleri tek tek manuel olarak uygulayabilirsiniz.
{{% /notice %}}

Ne yapar:

- Eski servisleri devre dışı bırakır ve kaldırır
- Birkaç bağımlılığı kurar
- Kullanılabiliyorsa UFW güvenlik duvarını yapılandırır
- `/var/lib/rustdesk-server` klasörünü oluşturur ve sertifikaları buraya kopyalar
- `/var/log/rustdesk` öğesini siler ve `/var/log/rustdesk-server` oluşturur
- RustDesk Pro Services'i indirir ve yukarıdaki klasöre çıkarır
- hbbs ve hbbr için systemd servisleri oluşturur (servis adları rustdesk-hbbs.service ve rustdesk-hbbr.service)
- Etki alanı (Domain) seçeneğini seçerseniz Nginx ve Certbot kurar; API'nin 443 bağlantı noktasında (HTTPS) kullanılabilmesini sağlar ve 80 bağlantı noktası üzerinden bir SSL sertifikası alır, sertifika otomatik olarak yenilenir
