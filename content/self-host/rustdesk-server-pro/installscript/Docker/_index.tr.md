---
title: "Docker"
weight: 3
description: "Lisanslama için ana bilgisayar ağını kullanarak Docker Compose ile RustDesk Server Pro'yu kurun. Sağlanan compose dosyasıyla hbbs, hbbr ve Pro web konsolunu dağıtmak için bu kılavuzu kullanın."
keywords: ["RustDesk Server Pro", "Docker Compose", "konteyner", "sunucu kurulumu"]
---

Docker Compose ve gerekli ana bilgisayar ağ yapılandırmasıyla RustDesk Server Pro'yu kurmak için bu kılavuzu kullanın.

## RustDesk Server Pro için önerilen Docker kurulumu nedir?

Docker Compose ile `network_mode: "host"`, çoğu Linux tabanlı RustDesk Server Pro dağıtımı için önerilen kurulumdur. `hbbs` ve `hbbr` öğelerini tek bir yeniden üretilebilir yapılandırma içinde tutar ve ana makine ağının kullanılmadığı durumlarda ortaya çıkabilecek lisanslama sorunlarını önler.

## RustDesk Server Pro Docker kontrol listesi

1. Docker'ı yükleyin.
2. Anahtarlar ve veritabanı gibi RustDesk dosyaları için kalıcı bir `data` dizini oluşturun.
3. `hbbs` ve `hbbr` öğelerini Docker Compose ile başlatın.
4. Gerekli RustDesk bağlantı noktalarını açın, özellikle web konsolunu doğrudan kullanıyorsanız `21114` bağlantı noktasını açın.
5. Web konsolunu bir alan adının arkasında kullanmak istiyorsanız HTTPS'yi ayrıca yapılandırın.

## Ne zaman ham `docker run` yerine Compose kullanmalısınız?

Uzun ömürlü üretim dağıtımları ve yükseltmeler için Docker Compose kullanın. Ham `docker run` komutlarını genellikle test, hata ayıklama veya her bir konteyner üzerinde tamamen manuel kontrol istediğiniz ortamlar için kullanın.

## Docker Compose (Önerilen)

Docker Compose ile lisanslamanın çalışmasını sağlamak için `network_mode: "host"` kullanmak ZORUNDASINIZ. Docker'ı en güncel sürümünü kurmak için bu [kılavuza](https://docs.docker.com/engine/install) göre yükleyin!

Aşağıdakileri `compose.yml` içine kopyalayın.

```yaml
services:
  hbbs:
    container_name: hbbs
    image: docker.io/rustdesk/rustdesk-server-pro:latest
    command: hbbs
    volumes:
      - ./data:/root
    network_mode: "host"

    depends_on:
      - hbbr
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    image: docker.io/rustdesk/rustdesk-server-pro:latest
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

Ardından `sudo docker compose up -d` veya `podman-compose up -d` komutunu çalıştırın.

> `podman-compose` kurulumu için `sudo apt install podman-compose`

{{% notice note %}}
Web konsolu için HTTPS'i nasıl [elle kurarsınız](/docs/tr/self-host/rustdesk-server-pro/faq/#web-konsolu-için-httpsi-manuel-olarak-kurma).
{{% /notice %}}

## Docker Komutları

En güncel sürümde olduğunuzdan emin olmak için Docker'ı bu [kılavuzu](https://docs.docker.com/engine/install) kullanarak kurun!

Ya da Docker'ı tek bir komutla kurabilirsiniz.

```
bash <(wget -qO- https://get.docker.com)
```

Aşağıdaki komutları çalıştırın (s6 imajı `./data:/root` yerine `./data:/data` gerektirebilir):

```sh
sudo docker image pull rustdesk/rustdesk-server-pro
sudo docker run --name hbbs -v ./data:/root -td --net=host --restart unless-stopped docker.io/rustdesk/rustdesk-server-pro hbbs
sudo docker run --name hbbr -v ./data:/root -td --net=host --restart unless-stopped docker.io/rustdesk/rustdesk-server-pro hbbr
```

{{% notice note %}}
Yukarıdaki örnek `sudo` ve `--net=host` kullanır, bu Windows'ta çalışmaz, lütfen bu komutları kaldırın; `--net=host` öğesini kaldırırsanız lütfen aşağıyı kontrol edin.
{{% /notice %}}

```sh
macaddrhbbs=$(echo -n A0-62-2F; dd bs=1 count=3 if=/dev/random 2>/dev/null |hexdump -v -e '/1 "-%02X"')
sudo docker run --name hbbs -p 21114:21114 -p 21115:21115 -p 21116:21116 -p 21116:21116/udp -p 21118:21118 -v ./data:/root -td --mac-address="$macaddrhbbs" --restart unless-stopped docker.io/rustdesk/rustdesk-server-pro hbbs
sudo docker run --name hbbr -p 21117:21117 -p 21119:21119 -v ./data:/root -td --restart unless-stopped docker.io/rustdesk/rustdesk-server-pro hbbr
```

{{% notice note %}}
Web konsolu için HTTPS'i nasıl [elle kurarsınız](/docs/tr/self-host/rustdesk-server-pro/faq/#web-konsolu-için-httpsi-manuel-olarak-kurma).
{{% /notice %}}


> Fedora'da SELinux ile ilgili bir sorun yaşıyorsanız lütfen bu [konuyu](https://github.com/rustdesk/rustdesk-server/issues/230) inceleyin.
