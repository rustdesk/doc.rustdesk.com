---
title: Kurulum
weight: 1
description: "RustDesk Server OSS'yi Docker, systemd betiği veya Debian paketleriyle kurun. Güvenlik duvarını yapılandırın ve istemcileri sunucuya bağlayın."
keywords: ["RustDesk Server OSS kurulumu", "Docker", "systemd", "Debian", "güvenlik duvarı"]
---

## Hangi kurulum yöntemini seçmeliyim?

Çoğu kurulum için Docker önerilir. Aynı yapılandırmayı yeniden oluşturmak, güncellemek ve başka bir sunucuya taşımak kolaydır. Linux'ta hizmetleri doğrudan işletim sistemi üzerinden yönetmek isterseniz kurulum betiğini veya Debian paketlerini kullanabilirsiniz.

| Yöntem | Ne zaman tercih edilir? |
| --- | --- |
| Docker | Güncellemeleri kolayca uygulamak ve gerekirse önceki sürüme dönmek istediğinizde |
| Kurulum betiği | `hbbs` ve `hbbr` hizmetlerini systemd ile çalıştırmak ve istemci ayarlarını hazırlamak istediğinizde |
| Debian paketi | Debian tabanlı sistemlerde kurulum için paket yöneticisini kullandığınızda |

[İngilizce video rehberlerine](https://github.com/rustdesk/rustdesk/wiki/FAQ#video-tutorials) de göz atabilirsiniz.

## Sunucu gereksinimleri

Temel bir bulut sunucusu veya Raspberry Pi çoğu kurulum için yeterlidir. İşlemci ve bellek gereksinimi düşüktür. Ağ trafiği, cihazların doğrudan bağlanıp bağlanamadığına bağlıdır. TCP üzerinden doğrudan bağlantı kurulamazsa trafik aktarma sunucusundan geçer. 1920 × 1080 çözünürlükte ekranın ne kadar sık değiştiğine bağlı olarak bağlantı başına trafik yaklaşık 30 KB/sn ile 3 MB/sn arasında değişir. Ofis uygulamalarında bu değer genellikle 100 KB/sn civarındadır.

## Güvenlik duvarı

Önce [gerekli bağlantı noktalarını](/docs/tr/self-host/#gerekli-bağlantı-noktaları) kontrol edin. Standart bir OSS kurulumu için UFW kullanıyorsanız aşağıdaki kuralları ekleyin. Uzak bir sunucuda UFW'yi etkinleştirmeden önce yönetim bağlantınıza da izin verildiğinden emin olun.

```sh
sudo ufw allow 21115:21117/tcp
sudo ufw allow 21116/udp
sudo ufw enable
```

{{% notice warning %}}
[Web istemcisi](https://rustdesk.com/web/) için WebSocket kullanıldığında `hbbs` ve `hbbr`, istemcinin IP adresini belirlemek için `X-Real-IP` ve `X-Forwarded-For` başlıklarına güvenir. Sunucu bu başlıkları doğrulamaz. Bu nedenle doğrudan erişime açık WebSocket bağlantı noktaları, IP tabanlı hız sınırlamalarının ve engellemelerin etkisiz kalmasına, ayrıca kayıtlarda yanlış IP adreslerinin görünmesine yol açabilir.

Web istemcisini kullanıyorsanız `X-Real-IP` başlığını kendisi ayarlayan bir ters vekil sunucu kullanın. Güvenlik duvarında TCP `21118` ve `21119` bağlantı noktalarına yalnızca bu sunucunun erişmesine izin verin. [WSS yapılandırması (İngilizce)](/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms) örneğini inceleyin. Web istemcisini kullanmıyorsanız bu iki bağlantı noktasını kapalı tutun.
{{% /notice %}}

## Kurulum

### 1. Docker (önerilen)

```sh
bash <(wget -qO- https://get.docker.com)
wget https://rustdesk.com/oss.yml -O compose.yml
sudo docker compose up -d
```

Ayrıntılar için [Docker rehberine (İngilizce)](/docs/en/self-host/rustdesk-server-oss/docker/) bakın.

### 2. Linux'ta kurulum betiğiyle systemd hizmetlerini kurma

[Techahold deposundaki](https://github.com/techahold/rustdeskinstall) betik, kimlik ve aktarma sunucularını indirip kurar. İstemci yapılandırmalarını oluşturur ve parola korumalı bir web sayfasında yayımlar. Aynı depoda bir güncelleme betiği de bulunur. [Discord](https://discord.com/invite/nDceKgxnkV) üzerinden destek alabilirsiniz.

```sh
wget https://raw.githubusercontent.com/techahold/rustdeskinstall/master/install.sh
chmod +x install.sh
./install.sh
```

Kurulum sonunda gösterilen IP adresini veya DNS adını ve ortak anahtarı kaydedin. İstemcide **Ayarlar → Ağ → Kimlik/Aktarma sunucusu** bölümüne gidin. Adresi **Kimlik sunucusu**, anahtarı **Anahtar** alanına girin. Diğer alanları boş bırakın.

### 3. Debian paketleriyle systemd hizmetlerini kurma

[Son sürümün](https://github.com/rustdesk/rustdesk-server/releases/latest) `.deb` dosyalarını indirin. Her paket için `apt-get -f install ./<filename>.deb` veya `dpkg -i <filename>.deb` komutunda dosya adını değiştirerek kurulumu yapın.

## İstemcileri bağlama

Sunucu çalışmaya başladığında istemciler genellikle yalnızca kimlik sunucusunun adresine ve sunucunun ortak anahtarına ihtiyaç duyar. Pro sürümünde API sunucusunun adresi de gerekebilir. [İstemci ayarlarını](/docs/tr/client/#kendi-sunucunuza-bağlanma) veya [ayrıntılı yapılandırma rehberini (İngilizce)](/docs/en/self-host/client-configuration/#2-manual-config) inceleyin.
