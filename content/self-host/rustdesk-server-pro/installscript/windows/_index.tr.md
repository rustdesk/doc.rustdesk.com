---
title: "Windows kurulumu (kullanımdan kaldırıldı)"
weight: 5
description: "RustDesk Server Pro'yu Windows'a kurmak için eski kılavuz. Ön koşulları, lisans kurulumunu ve indirme adımlarını içerir, ancak bunun yerine Linux veya Docker önerilir."
keywords: ["RustDesk Server Pro", "Windows", "eski sürüm", "sunucu kurulumu"]
---

Bu, RustDesk Server Pro için eski Windows kurulum yoludur. Mümkün olduğunda bunun yerine Linux veya Docker kullanın.

{{% notice note %}}
Windows güvenlik politikası karmaşıktır; bu öğreticinin sizin için çalışmadığı veya kararsız bağlantıyla karşılaştığınız durumlarda lütfen bir Linux sunucusuna geçin.
{{% /notice %}}

{{% notice note %}}
GUI sürümü olan `RustDeskServer.setup.exe` artık bakımla sürdürülmemektedir, önerilmez.
{{% /notice %}}

## Windows kurulum yolunu kullanmalı mısınız?

Bu kılavuzu yalnızca RustDesk Server Pro ana makineniz Windows'ta kalmak zorundaysa kullanın. Yeni kendi sunucunuzda çalıştırma dağıtımları için Linux veya Docker daha iyi bir varsayılandır, çünkü otomatikleştirilmesi, güncellenmesi ve güvenilir şekilde işletilmesi daha kolaydır.

## Windows kurulum hakkında kısa bilgiler

- Bunu tercih edilen dağıtım yöntemi değil, eski bir yol olarak değerlendirin.
- Başlamadan önce Microsoft Visual C++ Redistributable paketini kurun.
- Eski GUI yükleyicisi artık bakımla sürdürülmemektedir.
- Uzun vadeli kararlı bir dağıtım gerektiriyorsanız Linux veya Docker'a geçin.
- Windows'ta kalırsanız, servisleri nasıl çalıştıracağınızı ve Web Konsolu'nu nasıl vekil sunucu üzerinden sunacağınızı planlayın.

## Kurulum

RustDesk'i Windows'ta çalıştırmak için Microsoft Visual C++ Redistributable gereklidir. [Buradan](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) indirebilirsiniz.

1. Lisansınızı [https://rustdesk.com/pricing.html](https://rustdesk.com/pricing.html) adresinden alın, daha fazla ayrıntı için [lisans](/docs/tr/self-host/rustdesk-server-pro/license/) sayfasını kontrol edin.

   Elle kurulum için [Server Pro sürüm sayfasından](https://github.com/rustdesk/rustdesk-server-pro/releases/latest) `rustdesk-server-windows-x86_64.zip` arşivini indirip açın. [PM2 veya NSSM kılavuzundaki](/docs/tr/self-host/rustdesk-server-oss/windows/) OSS indirme adımını atlayın. Hizmetleri Pro arşivindeki `hbbs.exe` ve `hbbr.exe` dosyalarıyla yapılandırıp başlatın. Ardından 8. adıma geçin.

2. Windows yükleyicisini [GitHub](https://github.com/rustdesk/rustdesk-server-pro/releases/latest) adresinden indirin.
3. Windows yükleyicisini açın.
4. Yükleyiciyi çalıştırın ve ekrandaki adımları izleyin.
5. Tamamlandığında RustDesk Server'ı açın.
6. Kurulum sırasında sizi yönlendiren istemleri izleyin.
7. `Services` öğesine, ardından `Start` öğesine tıklayın.
8. Kurulum tamamlandığında `http://youripaddress:21114` adresine gidin.
9. `admin` kullanıcı adı ve `test1234` parolasıyla oturum açın.
10. 1. adımda satın aldığınız lisans kodunu girin.

## IIS'i Vekil Olarak Kullanın

Lütfen `Dynamic Content Compression` öğesinin yüklü olduğundan emin olun (bu, Sunucu Rolleri ile yüklenabilen bir IIS özelliğidir).
1. IIS'i açın (veya yükleyin).
2. Bağlantı noktaları (ideali 443) ve ilgili sertifika ile RustDesk için yeni bir web sitesi oluşturun. Temel ayarlar bunu boş bir klasöre yönlendirmelidir. (Varsayılan siteyi kullanıyorsanız klasörde başka dosya olmadığından emin olun).
3. IIS üzerinde [Application Request Routing](https://www.iis.net/downloads/microsoft/application-request-routing) ve [URL Rewrite](https://learn.microsoft.com/en-us/iis/extensions/url-rewrite-module/using-the-url-rewrite-module) eklentilerini yükleyin.

## Application Request Routing

1. IIS Sunucu Ana Makinesi altında Application Request Routing'i açın.
2. Server Proxy Settings bölümüne gidin.
3. Vekil modu etkinleştirin ve tüm ayarlar görünecektir, bunları varsayılan olarak bırakabilirsiniz.
4. Ayarları kaydedin ve bir sonraki adıma geçebiliriz: URL Rewrite.

## URL Rewrite

1. Sol bölmede IIS üzerindeki siteyi açın ve URL Rewrite'a çift tıklayın.
2. `Add rules` düğmesine tıklayın.
3. Yeni bir ters vekil kuralı oluşturun.
4. Yerel adresi (21114 adresi) yapılandırın \
Gelen Kural – RustDesk dahili 21114 adresi \
Giden Kurallar – `From` RustDesk dahili 21114 adresidir ve `To` harici adrestir. \
Not: Adreslerin önünde http / https bulunmasın – bunlar otomatik olarak işlenir. Ayrıca tüm adreslerin hem dahili hem de harici olarak erişilebilir olduğundan emin olun.

## Sıkıştırma

1. `Dynamic Content Compression` özelliğini devre dışı bırakın.

## Sorun Giderme

500.52 hatası alıyorsanız belirtilen değişkenleri ekleyin: [IIS ters vekil olarak çalışırken: Sorunların başladığı yer](https://techcommunity.microsoft.com/t5/iis-support-blog/iis-acting-as-reverse-proxy-where-the-problems-start/ba-p/846259).

SSL ayarlarınızı "Require SSL → Ignore" olarak değiştirmeniz gerekebilir.
