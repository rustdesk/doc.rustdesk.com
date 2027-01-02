---
title: "Aktarma sunucularını yapılandırma"
weight: 17
description: "RustDesk Server Pro'ya aktarma sunucuları ekleyin ve bağlantıları coğrafi konuma göre en yakın hbbr sunucusuna yönlendirin."
keywords: ["RustDesk Server Pro", "aktarma sunucusu", "hbbr", "sunucu yapılandırması"]
---

Bu rehberde farklı bölgelere aktarma sunucuları kurmayı ve trafiği kullanıcılara en yakın sunucuya yönlendirmeyi öğreneceksiniz.

## Ne zaman ek aktarma sunucusu gerekir?

Farklı bölgelerdeki kullanıcılar NAT üzerinden doğrudan bağlantı (hole punching) kuramadığında ek aktarma sunucuları yararlı olabilir. Ek `hbbr` düğümleri, RustDesk'in aktarma trafiğini daha yakın bir bölge üzerinden yönlendirmesini sağlar; bu da aktarma gerektiğinde gecikmeyi azaltabilir ve oturum kalitesini iyileştirebilir.

## Aktarma sunucusu kurulum kontrol listesi

1. Hedef bölgede ek bir `hbbr` aktarma sunucusu kurun.
2. `hbbr` üzerinde `KEY` ortam değişkenini `id_ed25519.pub` içindeki genel anahtara ayarlayın veya `id_ed25519` ile `id_ed25519.pub` dosyalarını aktarma sunucusuna kopyalayın.
3. TCP `21117` bağlantı noktasını açın. TCP `21119` erişimini yalnızca web istemcisi kullanıyorsanız ters vekil sunucuyla sınırlayın.
4. Yeni aktarma ana bilgisayar adlarını veya IP adreslerini RustDesk Pro web konsolunda ekleyin.
5. MaxMind GeoLite2 City veritabanını `hbbs` üzerine kurun.
6. Coğrafi konum ayarlarını yeniden yükleyin ve yeni aktarma sunucusunun günlüklerde göründüğünü doğrulayın.

## Docker ile ek aktarma sunucuları kurma

{{% notice note %}}
[Basit kurulum](/docs/tr/self-host/rustdesk-server-pro/installscript/) aynı makinede bir aktarma sunucusu (`hbbr` işlemi) da oluşturur. Bu sunucuyu ayrıca belirtmeniz gerekmez.

Başka bir makinede ayrıca bir aktarma sunucusu oluşturmak istiyorsanız, lütfen [OSS kurulum](/docs/tr/self-host/rustdesk-server-oss/install/) adımlarını izleyerek `hbbr` komutunu çalıştırın. `hbbr` seçeneğini `rustdesk-server-linux-amd64.tar.gz`, `rustdesk-server-hbbr_<version>-<arch>.deb`, `rustdesk-server-windows-x86_64.tar.gz` veya `docker` (`sudo docker run ... rustdesk/rustdesk-server-pro hbbr`) içinde bulabilirsiniz.

`hbbr` bir lisans gerektirmez ve açık kaynak sürümü ile aynıdır.
{{% /notice %}}

Dünyanın farklı yerlerinde birden fazla aktarma sunucusu çalıştırabilir ve en yakın aktarma sunucusunu kullanmak için Coğrafi Konumlandırmayı otomatik olarak kullanabilirsiniz; bu da uzak bilgisayarlara bağlanırken daha hızlı bir deneyim sunar. `hbbs`, bu aktarma sunucularının çevrimiçi olup olmadığını her birkaç saniyede bir otomatik olarak kontrol eder ve yalnızca çevrimiçi aktarma sunucularını seçer.

{{% notice note %}}
Bilinen sorun: https://github.com/rustdesk/rustdesk/discussions/7934
{{% /notice %}}

> `hbbr` üzerinde `KEY` ortam değişkenini `id_ed25519.pub` içindeki genel anahtar olarak ayarlayın veya `id_ed25519` ile `id_ed25519.pub` dosyalarını aktarma sunucusuna kopyalayın.

### Docker Compose

Ek bir aktarma sunucusu yalnızca `hbbr` gerektirir; `hbbs` ve `depends_on` gerekli değildir. Aşağıdaki anahtar yapılandırma yöntemlerinden birini seçin:

- `environment` bölümünü koruyun ve `KEY` değerini `id_ed25519.pub` içeriği olarak ayarlayın, aşağıda gösterildiği gibi.
- `environment` bölümünün tamamını kaldırın ve `id_ed25519` ile `id_ed25519.pub` dosyalarını `./data` içine yerleştirin.

Aşağıdaki içeriğe sahip bir `compose.yml` dosyası oluşturun.

```yaml
services:
  hbbr:
    container_name: hbbr
    image: docker.io/rustdesk/rustdesk-server-pro:latest
    environment:
      KEY: "<PUBLIC_KEY>"
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

### Docker

#### Anahtarı bir ortam değişkeniyle ayarlama

`KEY` değerini `id_ed25519.pub` içeriği olarak ayarlayın.

```bash
sudo docker run --name hbbr -e KEY="<PUBLIC_KEY>" -td --net=host rustdesk/rustdesk-server-pro hbbr
```

#### Anahtar dosyalarını kullanma

Aşağıdaki Docker örneği anahtar dosyası yöntemini kullanır.

1 - Docker zaten kuruluysa, SSH ile sunucunuza bağlanın ve hbbr için bir volume oluşturun.

```
docker volume create hbbr
```

hbbr volume'ü `/var/lib/docker/volumes/hbbr/_data` konumunda olmalıdır.

2 - Özel anahtar çiftini volume konumuna kopyalayın; bu örnekte dosyaları kopyalamak için SCP kullanacağız.

Komut sözdizimi `scp <path/filename> username@server:</destination/path>` şeklindedir.

```
scp id_ed25519 root@100.100.100.100:/var/lib/docker/volumes/hbbr/_data
scp id_ed25519.pub root@100.100.100.100:/var/lib/docker/volumes/hbbr/_data
```

3 - hbbr konteynerini önceden oluşturduğunuz volume'ü kullanarak dağıtın. Bu volume, özel aktarma sunucunuzu çalıştırmak için gereken özel anahtar çiftini içerir.

```
sudo docker run --name hbbr -v hbbr:/root -td --net=host rustdesk/rustdesk-server-pro hbbr
```

`rustdesk/rustdesk-server` görüntüsü hâlâ `-k <KEY>` değerini kabul eder. Bağlanan anahtar dosyasını kullanmak için `-k _` ile çalıştırın:

```bash
sudo docker run --name hbbr -v hbbr:/root -td --net=host rustdesk/rustdesk-server hbbr -k _
```

Burada `_`, anahtarın kendisi yerine özel bir değerdir. `hbbr`'ye `id_ed25519` dosyasını yüklemesini veya oluşturmasını, genel anahtarını türetmesini ve bu anahtarı aktarma isteklerini doğrulamak için kullanmasını söyler. 1.8.6'dan önceki RustDesk Server Pro sürümleri ayrıca `id_ed25519` yüklemek için `-k _` değerini de kabul ederdi.

RustDesk Server Pro 1.8.6 ile birlikte `hbbr` için `-k` seçeneği kullanımdan kaldırılmış ve yok sayılmaktadır. `KEY` ayarlanmadıysa, `hbbr` genel anahtarı `id_ed25519` dosyasından türetir veya özel anahtar dosyası yoksa `id_ed25519.pub` dosyasından okur. Her iki dosya da yoksa `hbbr` genel aktarma modunda çalışır.

4 - hbbr'nin anahtar çiftinizi kullanarak çalıştığını doğrulamak için çalışan günlükleri kontrol edin.

```
docker logs hbbr
```

```text
INFO [src/common.rs:121] **Private key comes from id_ed25519**
NFO [src/relay_server.rs:581] Key: XXXXXXXXXXXXXXXXXXXXX
INFO [src/relay_server.rs:60] #blacklist(blacklist.txt): 0
INFO [src/relay_server.rs:75] #blocklist(blocklist.txt): 0
INFO [src/relay_server.rs:81] Listening on tcp :21117
```

Ubuntu'da UFW ile aktarma trafiğine izin verin.

```sh
sudo ufw allow 21117/tcp
```

Web istemcisi kullanmıyorsanız TCP `21119` kapalı kalmalıdır. Kullanıyorsanız yalnızca gerçek istemci IP adresini ayarlayan ters vekil sunucudan erişime izin verin. Aşağıdaki örnekte `192.0.2.10` yerine ters vekil sunucunuzun IP adresini yazın. Daha önce herkese erişim veren bir kural eklediyseniz kaldırın.

```sh
sudo ufw allow proto tcp from 192.0.2.10 to any port 21119
```

UFW'yi etkinleştirmeden önce SSH ve diğer gerekli hizmetler için erişim kurallarını ekleyin ve `sudo ufw show added` ile kontrol edin.

```sh
sudo ufw enable
sudo ufw status
```

## Web konsolunda coğrafi konumlandırma nasıl yapılandırılır

### GeoLite2 City veritabanı dosyasını kaydetme ve indirme

Coğrafi konumlandırmayı kullanmak için hbbs'nin MaxMind GeoLite2 City veritabanına erişmesi gerekir. Veritabanı ücretsizdir; dosyayı indirmek ve bir API anahtarı almak için kaydolabilirsiniz.

[Web sitesi](https://www.maxmind.com/en/account/login) giderek (bir hesabınız yoksa) bir hesap oluşturarak başlayın.
`Download Databases` sayfasına gidin ve GeoLite2 City'yi indirin, gzip dosyasını seçin ve sıkıştırması çözüldüğünde `mmdb` dosyası elde etmelisiniz.

<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/e14318fb-ec52-463c-af77-d08c9479c1b5">

RustDesk Pro'yu bir Linux makinesinde kurulum betiğini kullanarak kurduysanız, `mmdb` dosyası `/var/lib/rustdesk-server/` konumuna taşınmalıdır.

Docker kurulumlarında dosya, konteyner dağıtımında `/root` olarak eşlediğiniz volume'de bulunmalıdır.

### Linux sunucularında işlemi otomatikleştirmek için API anahtarı alma

Bu dosyayı düzenli olarak güncellemeniz gerekir ve bunu bir cron job ile yapabilirsiniz. İndirme bağlantısına erişmek için ücretsiz bir API anahtarına ihtiyacınız olacaktır.

`Manage License Keys` sayfasına gidin ve yeni bir lisans anahtarı oluşturun. <br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/632aeb33-4f5d-4a31-9010-38e01c22d3c9">
<br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/3e178174-5fbf-46b7-a335-01f77125dfad">

[MaxMind güncelleme kılavuzuna](https://dev.maxmind.com/geoip/updating-databases/) göre `geoipupdate` aracını kurun. Yapılandırma dosyasında hesap kimliğinizi, lisans anahtarınızı ve `EditionIDs GeoLite2-City` ayarını belirtin. Önce `command -v geoipupdate` ile programın tam yolunu bulun. Çıktı yoksa kurulumu kontrol edin. Yol farklıysa aşağıdaki tüm örneklerde `/usr/bin/geoipupdate` yerine bulduğunuz tam yolu kullanın.

Kurulumunuza uygun komutu elle çalıştırın ve hedef dizinde `GeoLite2-City.mmdb` dosyasının oluştuğunu doğrulayın.

**Kurulum betiğiyle kurulan sunucu**

```sh
sudo /usr/bin/geoipupdate -d /var/lib/rustdesk-server
```

**Docker**

Komutu ana makinede çalıştırın. Örneğin `hbbs` için `./data:/root` bağladıysanız Compose dosyasının bulunduğu dizine geçin ve aşağıdaki komutu çalıştırın. Farklı bir dizin bağladıysanız onun ana makinedeki tam yolunu kullanın.

```sh
sudo /usr/bin/geoipupdate -d "$PWD/data"
```

Her gün saat 03.17'de güncellemeleri denetlemek için `sudo crontab -e` ile açtığınız dosyaya aşağıdaki satırı ekleyin. Docker kullanıyorsanız `/var/lib/rustdesk-server` yerine elle doğruladığınız dizinin ana makinedeki tam yolunu yazın. Örneğin Compose dosyası `/opt/rustdesk` altındaysa ve `./data:/root` kullanıyorsanız bu yol `/opt/rustdesk/data` olur.

```cron
17 3 * * * /usr/bin/geoipupdate -d /var/lib/rustdesk-server
```

### RustDesk Pro web konsolunda ayarları değiştirme

Aktarma sunucusu IP adreslerinizi veya DNS adlarınızı (`Relay Servers`) ekleyin (DNS, 1.1.11 sürümünden itibaren desteklenir). **Bağlantı noktası gerekli değildir, `21117` bağlantı noktası açıkça kullanılır.** <br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/c4452ba4-5e1d-437a-ae1d-fc0070bfa26c">

Sunucu IP adresini ve sunucunun bulunduğu koordinatları ekleyerek bir Coğrafi Geçersiz Kılma ekleyin. <br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/41c558e3-423b-4296-90d3-cb0769f4a369">

`Reload Geo` düğmesine tıklayın ve listeniz buna benzer görünmelidir. <br>
<img width="500" alt="image" src="https://github.com/rustdesk/doc.rustdesk.com/assets/642149/5a0d39a9-4fec-46b4-a7a2-7ed38b6baeb7">

Sonuçları doğrulamak için `Reload Geo` tıkladığınızda hbbs günlüklerinizi kontrol edin, aktarma sunucusu IP adreslerini ve koordinatlarını gösteren bir mesaj görmeniz gerekir.

> RustDesk Pro'yu bir Linux makinesinde çalıştırıyorsanız günlükleri görüntülemek için `RUST_LOG=debug ./hbbs` komutunu kullanın. Docker konteynerinde çalıştırıyorsanız `docker logs hbbs` komutunu kullanın.

```
RUST_LOG=debug ./hbbs

INFO [src/common.rs:130] GEOIP_FILE: ./GeoLite2-City.mmdb
INFO [src/common.rs:159] override 1xx.xxx.xxx.x7: -1.xx 5x.xxx
[src/common.rs:159] override 1xx.xxx.xxx.xx8: -3.xxx 5x.xxxx
[src/common.rs:159] override 7xx.xxx.xxxx.xx1: 6.xxx 5x.xxxx
GEOIP_FILE loaded, #overrides 3
INFO [src/common.rs:119] relay-servers=["1xx.xxx.xxx.x7", "1xx.xxx.xxx.xx8", "7xx.xxx.xxx.xx1"]
NFO [src/rendezvous_server.rs:1467] parsed relay servers: [("1xx.xxxx.xxx.xx7", Some((-1x, xxx))), ("1xx.xxx.xxx.xx8", Some((-3x, xxx))), ("7xx.xxx.xxx.xx1", Some((6x, xxx)))]
```

Aktarma isteklerini ayrıca hbbr örneklerinizde de doğrudan, yalnızca konteyner günlüklerini kontrol ederek doğrulayabilirsiniz.

```
docker logs hbbr
```

```text
INFO [src/relay_server.rs:436] Relayrequest 0593e64e-4fe8-4a59-a94f-b3420ab043eb from [::ffff:100.100.123.233]:52038 got paired
INFO [src/relay_server.rs:442] Both are raw
```
