---
title: "Docker"
weight: 7
description: "RustDesk Server OSS'yi Docker, Docker Compose veya Podman ile kendi sunucunuzda çalıştırın. Gerekli bağlantı noktalarını, ana makine ağ yapılandırma notlarını ve hbbs ile hbbr için örnek konteyner tanımlarını inceleyin."
keywords: ["RustDesk Server OSS", "Docker", "Docker Compose", "Podman"]
---

Bu rehberi kullanarak RustDesk Server OSS'i Docker, Docker Compose veya Podman ile kendi sunucunuzda çalıştırın ve `hbbs` ile `hbbr` için gerekli bağlantı noktalarını açın.

## RustDesk Server OSS Docker'da en iyi şekilde nasıl çalıştırılır?

Çoğu Linux dağıtımı için `network_mode: "host"` ile Docker Compose en basit ve en güvenilir seçenektir. Kurulumu tekrarlanabilir tutar, yükseltmeleri kolaylaştırır ve ana makine ağının kullanılabilir olduğu durumlarda ek bağlantı noktası eşleme karmaşıklığından kaçınır.

## Docker dağıtım kontrol listesi

1. Docker veya Podman kurun.
2. `hbbs` ve `hbbr` için kalıcı bir veri dizini veya volume oluşturun.
3. Güvenlik duvarınızda gerekli RustDesk bağlantı noktalarını açın.
4. `hbbs` ve `hbbr`'yi Docker Compose, `docker run` veya Podman Quadlet ile başlatın.
5. İstemcileri yeni kendi sunucunuzya yönlendirin ve kayıt ile aktarma trafiğini doğrulayın.

## Hangi konteyner kurulumunu seçmelisiniz?

| Yöntem | En uygun olduğu durum | Neden kullanırdınız |
| --- | --- | --- |
| Docker Compose | Çoğu Linux sunucusu | Tekrarlanabilir kurulum ve daha kolay sürekli bakım |
| `docker run` | Hızlı manuel test | Basit bir konteyner çiftini başlatmanın en hızlı yolu |
| Podman Quadlet | Podman ve systemd ortamları | Yerel systemd tarzı servis yönetimi |

> İşte bir başka iyi eğitim: [Kendi Uzak Masaüstü Çözümünüzü Oluşturma: Docker ile Bulutta Kendi Sunucunuzda Çalıştırılan RustDesk (Hetzner)](https://www.linkedin.com/pulse/building-your-own-remote-desktop-solution-rustdesk-cloud-montinaro-bv94f)

## Sunucunuzu Docker ile kurun

### Gereksinimler
rustdesk-server'ı Docker konteyneri olarak çalıştırmak için Docker/Podman'ın kurulu olması gerekir. Şüpheye düşerseniz, en güncel olduğundan emin olmak için bu [rehberi](https://docs.docker.com/engine/install) kullanarak Docker kurun!

Bu bağlantı noktalarını güvenlik duvarında açtığınızdan emin olun:
- `hbbs`:
  - `21114` (TCP): web konsolu için kullanılır, yalnızca `Pro` sürümünde mevcuttur.
  - `21115` (TCP): NAT türü testi için kullanılır.
  - `21116` (TCP/UDP): **`21116` değerinin hem TCP hem de UDP için etkinleştirilmesi gerektiğini lütfen unutmayın.** `21116/UDP` kimlik kaydı ve kalp atışı hizmeti için kullanılır. `21116/TCP` NAT üzerinden doğrudan bağlantı (hole punching) ve bağlantı hizmeti için kullanılır.
  - `21118` (TCP): web istemcilerini desteklemek için kullanılır.
- `hbbr`:
  - `21117` (TCP): Aktarma hizmetleri için kullanılır.
  - `21119` (TCP): web istemcilerini desteklemek için kullanılır.

*Web istemcisi desteğine ihtiyacınız yoksa ilgili bağlantı noktaları `21118`, `21119` devre dışı bırakılabilir.*

{{% notice warning %}}
WebSocket etkinleştirildiğinde ([web istemcisi](https://rustdesk.com/web/) için `21118`/`21119` bağlantı noktaları açık olduğunda), `hbbs`/`hbbr` gerçek istemci IP'sini belirlemek için gelen WebSocket bağlantılarının `X-Real-IP` / `X-Forwarded-For` başlıklarına güvenir; böylece WebSocket trafiği bir ters vekil sunucudan geçtiğinde istemci IP'si korunur ([WSS](/docs/tr/self-host/rustdesk-server-pro/faq/#8-tüm-platformlar-için-güvenli-iletişimi-etkinleştirmek-üzere-kimlik-sunucusu-ve-aktarma-sunucusuna-websocket-secure-wss-desteği-ekleyin)). Bu başlıklar doğrulanmadığından, `21118`/`21119`'a doğrudan ulaşabilen herkes sahte başlıklarla rastgele bir IP adresi taklit edebilir, IP tabanlı oran sınırlamayı ve engellemeyi atlatarak günlüklerde kaydedilen IP adreslerini sahte hale getirebilir.

Web istemcisini kullanıyorsanız, WebSocket bağlantı noktalarını yalnızca `X-Real-IP` değerini kendisi ayarlayan bir ters vekil sunucu üzerinden dışa açın ve yalnızca ters vekil sunucunun bunlara bağlanabilmesi için `21118`/`21119` bağlantı noktalarını güvenlik duvarı kurallarıyla kısıtlayın. Web istemcisini kullanmıyorsanız `21118` ve `21119` bağlantı noktalarını kapalı tutun.
{{% /notice %}}

### Docker örnekleri

```sh
sudo docker image pull rustdesk/rustdesk-server
sudo docker run --name hbbs -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server hbbs
sudo docker run --name hbbr -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server hbbr
```
<a id="net-host"></a>

{{% notice note %}}
`--net=host` yalnızca **Linux** üzerinde çalışır ve bu da `hbbs`/`hbbr`'ün konteyner IP'si (172.17.0.1) yerine gerçek gelen IP adresini görmesini sağlar.
`--net=host` kullanırken `-p` seçeneklerini eklemeyin.
{{% /notice %}}

Ana makine ağını kullanamıyorsanız yukarıdaki iki `docker run` komutu yerine aşağıdakileri çalıştırın. Windows'ta `sudo` önekini kaldırın. Bu örnek web istemcisi için kullanılan bağlantı noktalarını dışarıya açmaz.

```sh
sudo docker run --name hbbs -v ./data:/root -td -p 21115:21115/tcp -p 21116:21116/tcp -p 21116:21116/udp --restart unless-stopped rustdesk/rustdesk-server hbbs
sudo docker run --name hbbr -v ./data:/root -td -p 21117:21117/tcp --restart unless-stopped rustdesk/rustdesk-server hbbr
```

{{% notice note %}}
`-td` ile günlükleri göremiyorsanız, `docker logs hbbs` aracılığıyla günlükleri görüntüleyebilirsiniz. Ya da `-it` ile çalıştırabilirsiniz, bu durumda `hbbs/hbbr` daemon modunda çalışmaz.
{{% /notice %}}

### Docker Compose örnekleri
Docker dosyalarını burada anlatıldığı gibi `compose.yml` ile çalıştırmak için [Docker Compose](https://docs.docker.com/compose/) kurulu olmalıdır.

```yaml
services:
  hbbs:
    container_name: hbbs
    image: rustdesk/rustdesk-server:latest
    command: hbbs
    volumes:
      - ./data:/root
    network_mode: "host"

    depends_on:
      - hbbr
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    image: rustdesk/rustdesk-server:latest
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

ALWAYS_USE_RELAY=Y ayarlamak gibi yapılandırma değişiklikleri yapmanız gerekiyorsa docker-compose.yml içinde ortam değişkenlerini kullanabilirsiniz.

```yaml
services:
  hbbs:
    container_name: hbbs
    image: rustdesk/rustdesk-server:latest
    environment:
      - ALWAYS_USE_RELAY=Y
    command: hbbs
    volumes:
      - ./data:/root
    network_mode: "host"

    depends_on:
      - hbbr
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    image: rustdesk/rustdesk-server:latest
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

### Podman Quadlet örnekleri

Konteynerleri Podman ile bir systemd servisi olarak çalıştırmak isterseniz, bu örnek Podman Quadlet yapılandırmalarını kullanabilirsiniz:

```ini
[Container]
AutoUpdate=registry
Image=rustdesk/rustdesk-server:latest
Exec=hbbs
Volume=/path/to/rustdesk-server/data:/root
Network=host

[Service]
Restart=always

[Install]
WantedBy=default.target
```

veya

```ini
[Container]
AutoUpdate=registry
Image=rustdesk/rustdesk-server:latest
Exec=hbbr
Volume=/path/to/rustdesk-server/data:/root
Network=host

[Service]
Restart=always

[Install]
WantedBy=default.target
```
