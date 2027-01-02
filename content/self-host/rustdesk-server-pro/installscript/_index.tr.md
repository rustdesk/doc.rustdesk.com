---
title: "Kurulum"
weight: 2
description: "RustDesk Server Pro'yu Docker ile, Linux kurulum betikleri ile veya eski Windows yöntemiyle yükleyin. Ortamınız için doğru dağıtım yolunu seçmek üzere buradan başlayın."
keywords: ["RustDesk Server Pro", "sunucu kurulumu", "Docker", "systemd"]
---

Ortamınız için en uygun RustDesk Server Pro kurulum yöntemini seçmek üzere buradan başlayın; önerilen seçenek Docker'dır.

## RustDesk Server Pro'yu kurmanın en iyi yolu nedir?

Çoğu ekip için RustDesk Server Pro'yu kurmanın en iyi yolu Docker'dır; çünkü güncellemeler daha basittir ve dağıtımı yeniden oluşturma daha kolaydır. Linux'ta yerel systemd servisleri istiyorsanız `install.sh` yolu kullanışlıdır. OSS'ten dönüştürme, hâlihazırda RustDesk Server çalıştırıyor ve Pro'ya geçmeye devam etmek istiyorsanız doğru yoldur.

## Başlamadan önce nelere ihtiyacınız var?

- Bir RustDesk Server Pro lisansı
- Bir Linux sunucusu veya VM ya da Docker'ın hâlihazırda kullanılabilir olduğu bir makine
- Güvenlik duvarınızda gerekli RustDesk bağlantı noktalarının açık olması; ayrıca web konsolu ve API'ye ihtiyaç duyuyorsanız `21114` veya `443`
- Bir etki alanı üzerinde HTTPS istiyorsanız isteğe bağlı bir DNS adı

## Hangi kurulum yöntemini seçmelisiniz?

| Yöntem | En uygun olduğu durum | Neden kullanırdınız |
| --- | --- | --- |
| Docker | Çoğu yeni Pro dağıtımı | En kolay yükseltmeler, daha basit geri alma ve tutarlı kurulum |
| `install.sh` | Yerel servis isteyen Linux yöneticileri | systemd servisleri oluşturur ve isteğe bağlı olarak Nginx ile Certbot kurulumu yapabilir |
| Açık kaynaktan dönüştürme | Mevcut OSS dağıtımları | Mevcut bir RustDesk Server kurulumunu sıfırdan başlamadan Pro'ya taşır |

## Yöntem 1: Docker (Önerilen)

```
bash <(wget -qO- https://get.docker.com)
wget rustdesk.com/pro.yml -O compose.yml
sudo docker compose up -d
```

Ayrıntılar için lütfen [Docker](/docs/tr/self-host/rustdesk-server-pro/installscript/docker/).

## Yöntem 2: install.sh

Linux'ta yetkiniseniz lütfen aşağıdaki betiği kullanın. Aksi hâlde betik başarısız olursa önemli sorunlarla karşılaşabilir ve neden çalışmadığını belirlemek zor olabilir.

`bash <(wget -qO- https://raw.githubusercontent.com/rustdesk/rustdesk-server-pro/main/install.sh)`

Ayrıntılar için lütfen [install.sh](/docs/tr/self-host/rustdesk-server-pro/installscript/script/).

## Açık kaynaktan dönüştürme

### Docker
Açık kaynak sürümü Docker ile yüklediyseniz bunu doğrudan dönüştürmenin bir yolu yoktur. Bunun yerine Pro imajıyla yeni bir konteyner çalıştırmanız gerekir. Bunu yapmadan önce lütfen özel anahtarınızı yedekleyin (`id_ed25519` dosyası, `id_ed25519.pub` değil). Yeni konteyner kurulduktan sonra eski `id_ed25519` özel anahtar dosyasını yeni konteynernın çalışma dizinine kopyalayın ve ardından konteyneryı yeniden başlatın.

### install.sh
Açık kaynak sürümü install.sh ile yüklediyseniz lütfen [bu](/docs/tr/self-host/rustdesk-server-pro/installscript/script/#açık-kaynaktan-dönüştürme).
