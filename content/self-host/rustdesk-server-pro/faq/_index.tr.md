---
title: "Sık sorulan sorular"
description: "RustDesk Server Pro kurulumu, yapılandırması, lisanslaması, sorun giderilmesi ve geçişi hakkında sık sorulan sorular. Yaygın kurulum sorunları, SSL yapılandırması, veritabanı yönetimi ve yükseltme işlemleri için yanıtlar edinin."
keywords: ["RustDesk Server Pro", "sık sorulan sorular", "sorun giderme", "güncelleme"]
weight: 600
---

## RustDesk Server Pro hakkında kısa bilgiler

Bu SSS bölümü en yaygın RustDesk Server Pro görevlerini kapsar: kurulum, OSS'den dönüşüm, yükseltmeler, lisans geçişi, günlük kaydı, SMTP sorunları ve cihaz yönetimi problemleri. Sıfırdan başlıyorsanız [kurulum rehberi](/docs/tr/self-host/rustdesk-server-pro/installscript/) ile başlayın. Zaten çalışan bir sunucunuz varsa en yaygın izleme sayfaları [Lisans](/docs/tr/self-host/rustdesk-server-pro/license/), [SMTP](/docs/tr/self-host/rustdesk-server-pro/smtp/) ve [İstemci Dağıtımı](/docs/tr/self-host/client-deployment/)'dır.

{{% notice note %}}
Sorun giderme yardımı: ["connected, waiting for image"](https://rustdesk.com/blog/rustdesk-connected-waiting-for-image).
{{% /notice %}}

## Hangi işlem için hangi rehberi kullanmalıyım?

| Görev | En uygun sayfa |
| --- | --- |
| Yeni bir Pro sunucusu kurma | [Kurulum](/docs/tr/self-host/rustdesk-server-pro/installscript/) |
| Docker ile Pro kurulumu | [Docker kurulumu](/docs/tr/self-host/rustdesk-server-pro/installscript/docker/) |
| OSS'den Pro'ya geçiş | [Kurulum](/docs/tr/self-host/rustdesk-server-pro/installscript/#açık-kaynaktan-dönüştürme) |
| Lisans satın alma veya taşıma | [Lisans](/docs/tr/self-host/rustdesk-server-pro/license/) |
| E-posta bildirimlerini kurma | [SMTP](/docs/tr/self-host/rustdesk-server-pro/smtp/) |
| SSO veya kimlik doğrulamalı oturum açma yapılandırma | [OIDC](/docs/tr/self-host/rustdesk-server-pro/oidc/) veya [LDAP](/docs/tr/self-host/rustdesk-server-pro/ldap/) |
| İstemcileri toplu olarak dağıtın | [İstemci Dağıtımı](/docs/tr/self-host/client-deployment/) |

## Basit Kurulum Betiği ile nasıl kurabilirim?
1. Lisansınızı [https://rustdesk.com/pricing.html](https://rustdesk.com/pricing.html) adresinden alın, daha fazla ayrıntı için [lisans](/docs/tr/self-host/rustdesk-server-pro/license/) sayfasını kontrol edin.
2. Bir sanal özel sunucu (VPS), fiziksel sunucu veya Linux sanal makinesi hazırlayın.
3. DNS ve SSL kullanmak istiyorsanız bir DNS adı oluşturun, örn. `rustdesk.yourdomain.com`.
4. [Kurulum betiği bölümünü](/docs/tr/self-host/rustdesk-server-pro/installscript/#yöntem-2-installsh) açın.
5. Komutu kopyalayın ve Linux terminalinize yapıştırın.
6. Kurulum sırasında sizi yönlendiren istemleri izleyin.
7. Kurulum tamamlandığında `https://rustdesk.yourdomain.com` veya `http://youripaddress:21114` adresini açın.
8. `admin` kullanıcı adı ve `test1234` parolası ile oturum açın.
9. 1. adımda satın aldığınız lisans kodunu girin.

## RustDesk Server Open Source'tan RustDesk Server Pro'ya nasıl geçiş yapabilirim?
1. Lisansınızı [https://rustdesk.com/pricing.html](https://rustdesk.com/pricing.html) adresinden alın, daha fazla ayrıntı için [lisans](/docs/tr/self-host/rustdesk-server-pro/license/) sayfasını kontrol edin.
2. TCP 21114 bağlantı noktasını açın.
3. RustDesk Server'ınızda oturum açın.
4. DNS kullanmadıysanız ve SSL kullanmak istiyorsanız bir DNS adı oluşturun, örn. `rustdesk.yourdomain.com`.
5. [Bu sayfayı](/docs/tr/self-host/rustdesk-server-pro/installscript/#açık-kaynaktan-dönüştürme).
6. Komutu kopyalayın ve Linux terminalinize yapıştırın.
7. Kurulum sırasında sizi yönlendiren istemleri izleyin.
8. Kurulum tamamlandığında `https://rustdesk.yourdomain.com` veya `http://youripaddress:21114` adresine gidin.
9. `admin` kullanıcı adı ve `test1234` parolasıyla oturum açın.
10. 1. adımda satın aldığınız lisans kodunu girin.

## RustDesk Server Pro'nun yeni bir sürümü çıktı, nasıl yükseltebilirim?
Öncelikle veri dosyalarını (sqlite3 dosyaları vb.) yedeklemeniz önerilir, https://github.com/rustdesk/rustdesk-server-pro/discussions/184#discussioncomment-8013375.
- ### Betik ile kurduysanız (`install.sh`)
Lütfen [update.sh](/docs/tr/self-host/rustdesk-server-pro/installscript/script/#yükseltme) betiğini çalıştırın.
- ### Docker Compose
```
sudo docker compose down
sudo docker compose pull
sudo docker compose up -d
```
Ancak bu, docker sürümünüze bağlıdır; daha fazla ayrıntı için [bu](https://stackoverflow.com/questions/37685581/how-to-get-docker-compose-to-use-the-latest-image-from-repository).
- ### Docker

Önce `sudo docker ps` ile konteyner adlarını ve kullandıkları görüntüleri belirleyin. Verilerin kalıcı bir birimde olduğunu ve kurulum komutunuzu kaydettiğinizi doğrulayın. İlgili konteynerleri `sudo docker stop` ile durdurup `sudo docker rm` ile kaldırın. Eski görüntüyü kaldırmak için `sudo docker rmi` komutuna görüntü kimliğini verin. Ardından ilk kurulumdaki `sudo docker run` komutunu aynı veri birimi ve ayarlarla yeniden çalıştırın.

Örnek:

```
root@hz:~# sudo docker ps
CONTAINER ID   IMAGE                          COMMAND   CREATED          STATUS                         PORTS     NAMES
30822972c220   rustdesk/rustdesk-server-pro   "hbbr"    10 seconds ago   Restarting (1) 2 seconds ago             hbbr
0f3a6f185be3   rustdesk/rustdesk-server-pro   "hbbs"    15 seconds ago   Up 14 seconds                            hbbs
root@hz:~# sudo docker kill hbbr hbbs
hbbr
hbbs
root@hz:~# sudo docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
root@hz:~# sudo docker rm hbbr hbbs
hbbr
hbbs
root@hz:~# sudo docker rmi rustdesk/rustdesk-server-pro
Untagged: rustdesk/rustdesk-server-pro:latest
Untagged: rustdesk/rustdesk-server-pro@sha256:401b8344323addf777622d0463bd7b964dd18a01599e42e20d8b3818dae71ad2
Deleted: sha256:a3d9d43a3d1dd84b10c39fe0abf7767b18a87819ff0981443ce9e9a52604c889
Deleted: sha256:65ae79ecc0f8b1c8a21085d04af7c8d8f368dd5ad844982d4c7b3ac1f38ba33a
Deleted: sha256:9274a824aef10f2ef106d8f85fbd1905037169cf610951f63dc5109dae4b0825
Deleted: sha256:aa89ac8b57a49f49f041c01b9c0f016060e611cf282e3fda281bc6bebbabaf3f
Deleted: sha256:4af9839016f72586a46f915cae8a5ccf3380ba88a2f79532692d3b1d7020387e
Deleted: sha256:e900a7ffc2fc14fa432cc04823740dcbb78c0aa3508abbbe287ce8b274541ada
Deleted: sha256:503eeab76c11e8316a2a450ef0790d31c5af203309e9c5b44d1bf8a601e6e587
Deleted: sha256:825683356e7dbfcbaabcbf469c9aeb34d36ebeab0308170432b9553e28203116
Deleted: sha256:24a48d4af45bab05d8712fe22abec5761a7781283500e32e34bdff5798c09399
root@hz:~# sudo docker images
REPOSITORY         TAG       IMAGE ID       CREATED        SIZE
rustdesk/makepkg   latest    86a981e2e18f   2 months ago   2.23GB
root@hz:~# sudo docker run --name hbbs -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server-pro hbbs
Unable to find image 'rustdesk/rustdesk-server-pro:latest' locally
latest: Pulling from rustdesk/rustdesk-server-pro
4ce000a43472: Pull complete
1543f88421d3: Pull complete
9b209c1f5a8d: Pull complete
d717f548a400: Pull complete
1e60b98f5660: Pull complete
a86960d9bced: Pull complete
acb361c4bbf6: Pull complete
4f4fb700ef54: Pull complete
Digest: sha256:401b8344323addf777622d0463bd7b964dd18a01599e42e20d8b3818dae71ad2
Status: Downloaded newer image for rustdesk/rustdesk-server-pro:latest
0cc5387efa8d2099c0d8bc657b10ed153a6b642cd7bbcc56a6c82790a6e49b04
root@hz:~# sudo docker run --name hbbr -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server-pro hbbr
4eb9da2dc460810547f6371a1c40a9294750960ef2dbd84168079e267e8f371a
root@hz:~# sudo docker ps
CONTAINER ID   IMAGE                          COMMAND   CREATED         STATUS                                  PORTS     NAMES
4eb9da2dc460   rustdesk/rustdesk-server-pro   "hbbr"    5 seconds ago   Restarting (1) Less than a second ago             hbbr
0cc5387efa8d   rustdesk/rustdesk-server-pro   "hbbs"    8 seconds ago   Up 7 seconds                                      hbbs
root@hz:~# sudo docker images
REPOSITORY                     TAG       IMAGE ID       CREATED        SIZE
rustdesk/rustdesk-server-pro   latest    a3d9d43a3d1d   5 days ago     193MB
rustdesk/makepkg               latest    86a981e2e18f   2 months ago   2.23GB
```

Daha fazla ayrıntı için [bu](https://www.cherryservers.com/blog/how-to-update-docker-image).

## Betik ile kurdum, servisleri nasıl başlatabilir ve durdurabilirim?
Servisler systemd kullanır, bu nedenle `sudo systemctl stop|start|restart rustdesk-hbbs|rustdesk-hbbr` ile başlatılıp durdurulabilir, örn. `sudo systemctl restart rustdesk-hbbs`.

## Betik ile kurdum, Linux günlüklerini nasıl görüntüleyebilirim?
Günlükler `/var/log/rustdesk-server` konumunda saklanır, `tail /var/log/rustdesk-server/hbbs.log` veya `tail /var/log/rustdesk-server/hbbs.error` kullanarak görüntüleyebilirsiniz.

## Betik ile kurdum, RustDesk servislerinin durumunu nasıl kontrol edebilirim?
Durumu kontrol etmek için `sudo systemctl status rustdesk-hbbs|rustdesk-hbbr`, örn. `sudo systemctl status rustdesk-hbbs`.

## Yönetici parolasını nasıl değiştirebilirim?
1. `https://rustdesk.yourdomain.com` veya `http://youripaddress:21114` adresini açın.
2. `admin` kullanıcı adı ve `test1234` parolası ile oturum açın.
3. Sağ üst köşedeki `admin` düğmesine tıklayın.
4. `Settings` düğmesine tıklayın.
5. Yeni parolanızı ilgili alanlara girin.

## Lisansımı yeni bir sunucuya nasıl taşıyabilirim?
Lütfen [buraya](/docs/tr/self-host/rustdesk-server-pro/license/#faturalar-lisans-getirme-ve-taşıma).

## VPS'umdan e-posta gönderilmiyor
Birçok VPS sağlayıcısı 465 ve 25 bağlantı noktalarını engeller.

Kontrol etmenin basit bir yolu telnet kullanmaktır. Linux terminalinde test etmek için `telnet your.mailserver.com 25` yazın. Windows'ta `Test-NetConnection -ComputerName your.mailserver.com -Port 25` ile PowerShell kullanın.

E-posta sunucunuz 25 bağlantı noktasını kullanmıyor olabilir. Lütfen doğru bağlantı noktalarını kullandığınızdan emin olun.

## RustDesk'i PowerShell veya benzeri bir araçla dağıtabilir miyim?
Elbette, dağıtımı kolaylaştıracak betikleri [burada](/docs/tr/self-host/client-deployment/).

## Bir hata raporu nasıl iletebilirim?
Lütfen [GitHub](https://github.com/rustdesk/rustdesk-server-pro/issues) üzerinden iletin.

## Kendi sunucumda çalıştırdığım hâlde Pro sürümü neden ücretli ve kapalı kaynaklı?
1. RustDesk birçok kişi için tam zamanlı bir iş haline geldi; hayatları, eşleri, işleri ve çocukları var, bunların hepsi ilgi ve para gerektiriyor!
2. Burada kalmak ve önümüzdeki yıllarda harika ilerlemeler kaydetmek istiyoruz.
3. Açık kaynak sürümü açık kaynak olarak var olmaya devam edecek ve başkalarını AGPL lisansına uygun geliştirmeler yapmaya teşvik ediyoruz.

## Farklı gruplardaki cihazlara bağlanamıyorum, neden?
Bu kolayca çözülebilir, gruplar arası erişime izin vermeniz gerekir.
1. Yeni gruplar ekleyin.
2. `Edit` düğmesine tıklayın.
3. Erişim istediğiniz ilgili grupları seçin (otomatik olarak ilgili gruba eklenir).

## Yapılandırmaları otomatik olarak nasıl alabilirim?
Yapılandırmalar otomatik olarak oluşturulur.
1. En yeni istemcileri [GitHub](https://github.com/rustdesk/rustdesk/releases/latest).
2. Web konsolundaki ana sayfada `Windows EXE` düğmesine tıklayın.
3. Sunucu ve API bilgilerini girin (yapılandırmanızdan farklıysa).
4. `Submit` düğmesine tıklayın.
5. Android'de QR kodu tarayın ve exe dosyasını oluşturulan adla yeniden adlandırın.

## RustDesk Server Pro için barındırma sunuyor musunuz?
Lütfen [satış](mailto://sales@rustdesk.com) ekibimizle iletişime geçin.

## Video kurulum rehberlerini görebileceğim bir yer var mı?
Evet! Bir [YouTube Kanalımız](https://youtube.com/@RustDesk) var.

## Neden günlüklerim / cihaz adlarım boş?
Kontrol edilen cihazda API'nin doğru ayarlandığından emin olun, https://github.com/rustdesk/rustdesk-server-pro/issues/21#issuecomment-1637935750.

## RustDesk Server Pro nasıl kaldırılır?
Aşağıdaki komutları çalıştırın:
```sh
sudo systemctl stop rustdesk-hbbs.service
sudo systemctl disable rustdesk-hbbs.service
sudo systemctl stop rustdesk-hbbr.service
sudo systemctl disable rustdesk-hbbr.service
sudo systemctl daemon-reload
sudo rm /etc/systemd/system/rustdesk-hbbs.service
sudo rm /etc/systemd/system/rustdesk-hbbr.service
sudo rm /usr/bin/hbbs
sudo rm /usr/bin/hbbr
sudo rm -rf /var/lib/rustdesk-server/
sudo rm -rf /var/log/rustdesk-server/
```
Betik Nginx'i kurduysa, şu komutla kaldırın:
```sh
sudo apt remove nginx
```

## Cihazları web konsolundaki cihaz listesinden nasıl kaldırabilirim?
Devre dışı bırakma ve ardından silme artık kullanılabilir olacaktır.

## RustDesk'i PowerShell ile nasıl güncelleyebilirim?
Bu örneği 64 bit Windows'ta yönetici olarak çalıştırın. Betik, kurulu sürümü GitHub'daki son kararlı sürümle karşılaştırır ve yalnızca daha yeni bir sürüm varsa yükleyiciyi çalıştırır.

```powershell
$installed = Get-ItemPropertyValue -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\RustDesk' -Name Version -ErrorAction Stop
$release = Invoke-RestMethod 'https://api.github.com/repos/rustdesk/rustdesk/releases/latest' -ErrorAction Stop
$latest = $release.tag_name.TrimStart('v')
if ([version]$installed -lt [version]$latest) {
    $asset = $release.assets | Where-Object { $_.name -eq "rustdesk-$latest-x86_64.exe" }
    if (!$asset) { throw "Windows x64 yükleyicisi bulunamadı." }
    $installer = Join-Path $env:TEMP "rustdesk-$(New-Guid).exe"
    try {
        Invoke-WebRequest -Uri $asset.browser_download_url -OutFile $installer -UseBasicParsing -ErrorAction Stop
        Start-Process -FilePath $installer -ArgumentList '--silent-install' -Wait -ErrorAction Stop
    } finally {
        Remove-Item $installer -ErrorAction SilentlyContinue
    }
}
```

## `Key mismatch` hatası
Lütfen istemcinizi [doğru anahtar](/docs/tr/self-host/rustdesk-server-pro/relay/) ile yapılandırın.

## `Failed to connect to relay server` hatası
Lütfen `hbbr` çalışıyor olduğundan emin olun. `hbbr` hakkında daha fazla bilgi [burada](/docs/tr/self-host/rustdesk-server-oss/install/).
`hbbr` öğeniz `hbbs` ile aynı makinede çalışmıyorsa, birden fazla aktarma sunucunuz varsa veya varsayılan `21117` bağlantı noktasında çalıştırmıyorsanız, bunu `hbbs` açıkça belirtmeniz gerekir. Lütfen [burayı](/docs/tr/self-host/rustdesk-server-pro/relay/).

## Yönetici hesabı için MFA'yı sıfırlama
https://github.com/rustdesk/rustdesk/discussions/6576

## Web konsolu için HTTPS'i manuel olarak kurma

### 1. Bir alan adı satın alın ve sunucunuzun IP adresine yönlendirin.
* GoDaddy, Namecheap veya Namesilo gibi bir alan adı kayıt kuruluşundan bir alan adı satın alın.
* Alan adını sunucunuzun IP adresine aşağıdakilerden biriyle yönlendirin:
    - Alan adı kayıt kuruluşunuzun kontrol paneli (önerilen)
    - [DNS sağlayıcıları](https://en.wikipedia.org/wiki/List_of_managed_DNS_providers)

Örneğin, `example.com` sitesinden `Namesilo` bir alan adı satın aldıysanız ve sunucunuzun IP adresi `123.123.123.123` ise, HTTPS web konsolu adresiniz olarak `rustdesk.example.com` alt alan adını kullanmak istiyorsunuz. [link](https://www.namesilo.com/account_domains.php) adresini açmanız, `Manage dns for the domain` ipucu metnine sahip düğmeye tıklamanız, ana bilgisayar adı `rustdesk` ve sunucunuzun IP adresi ile birlikte bir `A` kaydı eklemeniz gerekir.
![](/docs/en/self-host/rustdesk-server-pro/faq/images/namesilo-dns-button.png)
![](/docs/en/self-host/rustdesk-server-pro/faq/images/namesilo-add-a-record.png)
![](/docs/en/self-host/rustdesk-server-pro/faq/images/namesilo-dns-table.png)
* DNS'in yürürlüğe girmesi biraz zaman alır, https://www.whatsmydns.net ve alan adının sunucunuzun IP adresine çözümlenip çözümlenmediğini kontrol edin. 6. adım, doğru çözümleme sonucuna bağlıdır. Aşağıdaki adımlarda `YOUR_DOMAIN` yerine alt alan adınızı, örneğin `rustdesk.example.com` kullanın.

### 2. Nginx'i yükleyin
* Debian/Ubuntu: `sudo apt-get install nginx`
* Fedora/CentOS: `sudo dnf install nginx` veya `sudo yum install nginx`
* Arch: `sudo pacman -S install nginx`
* openSUSE: `sudo zypper install nginx`
* Gentoo: `sudo emerge -av nginx`
* Alpine: `sudo apk add --no-cache nginx`

Başarıyla yüklenip yüklenmediğini kontrol etmek için `nginx -h` komutunu çalıştırın.

### 3. Certbot'u yükleyin
* Yöntem 1: `snap` yüklüyse, `sudo snap install certbot --classic` komutunu çalıştırın.
* Yöntem 2: Bunun yerine `python3-certbot-nginx` kullanın, örneğin Ubuntu için `sudo apt-get install python3-certbot-nginx`.
* Yöntem 3: Yukarıdaki iki yöntem başarısız olduysa, `certbot-nginx` yüklemeyi deneyin, örneğin CentOS 7 için `sudo yum install certbot-nginx`.

Başarıyla yüklenip yüklenmediğini kontrol etmek için `certbot -h` komutunu çalıştırın.

### 4. Nginx'i yapılandırın
İki yöntem vardır:
* `/etc/nginx/sites-available` ve `/etc/nginx/sites-enabled` dizinleri mevcutysa, aşağıdaki komuttaki `YOUR_DOMAIN` değerini alan adınızla değiştirin ve çalıştırın.
```sh
sudo tee /etc/nginx/sites-available/rustdesk.conf > /dev/null << EOF
server {
    server_name YOUR_DOMAIN;
    location / {
        proxy_set_header        X-Real-IP       \$remote_addr;
        proxy_set_header        X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }
}
EOF
```
Ardından `sudo ln -s /etc/nginx/sites-available/rustdesk.conf /etc/nginx/sites-enabled/rustdesk.conf` komutunu çalıştırın.

İçeriğinin doğru olduğundan emin olmak için `cat /etc/nginx/sites-available/rustdesk.conf` komutunu çalıştırın.

* `/etc/nginx/sites-available` ve `/etc/nginx/sites-enabled` dizinleri mevcut değilse ve `/etc/nginx/conf.d` dizini mevcutysa, aşağıdaki komuttaki `YOUR_DOMAIN` değerini alan adınızla değiştirin ve çalıştırın.
```sh
sudo tee /etc/nginx/conf.d/rustdesk.conf > /dev/null << EOF
server {
    server_name YOUR_DOMAIN;
    location / {
        proxy_set_header        X-Real-IP       \$remote_addr;
        proxy_set_header        X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }
}
EOF
```
İçeriğinin doğru olduğundan emin olmak için `cat /etc/nginx/conf.d/rustdesk.conf` komutunu çalıştırın.

### 5. Alan adı için güvenlik duvarı kurallarını etkinleştirin
UFW kullanıyorsanız önce SSH için kullandığınız bağlantı noktasına ve dağıtımınızın gerektirdiği RustDesk bağlantı noktalarına izin verin. Örneğin SSH varsayılan bağlantı noktasındaysa `sudo ufw allow 22/tcp` komutunu kullanın. Standart kurulumda `21115:21117/tcp` ve `21116/udp` için erişimi kontrol edin. WebSocket bağlantı noktalarına yalnızca ters vekil sunucu erişebilmelidir.

Aşağıdaki kuralları ekleyin. UFW devre dışıysa önce `sudo ufw show added` ile kuralları doğrulayın. Uzaktan erişimin kesilmeyeceğinden emin olduktan sonra `sudo ufw enable` ile etkinleştirin.

```sh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status verbose
```

### 6. SSL sertifikası oluşturun
`$YOUR_DOMAIN` değerini alan adınızla değiştirin ve ardından çalıştırın
`sudo certbot --nginx --cert-name $YOUR_DOMAIN --key-type ecdsa --renew-by-default --no-eff-email --agree-tos --server https://acme-v02.api.letsencrypt.org/directory -d $YOUR_DOMAIN`.

`Enter email address (used for urgent renewal and security notices)` istenirse, e-posta adresinizi girin.

Son olarak, `rustdesk.conf` içeriği şu şekilde olmalıdır:
```
server {
    server_name YOUR_DOMAIN;
    location / {
        proxy_set_header        X-Real-IP       $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/YOUR_DOMAIN/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/YOUR_DOMAIN/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = YOUR_DOMAIN) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    server_name YOUR_DOMAIN;
    listen 80;
    return 404; # managed by Certbot
}
```

İşte bazı yaygın hatalar:

* Konsol `Successfully deployed certificate for YOUR_DOMAIN to /etc/nginx/.../rustdesk.conf` yerine `Successfully deployed certificate for YOUR_DOMAIN to /etc/nginx/.../default` yazdırır.

Bunun nedeni Certbot'un `rustdesk.conf` dosyasını bulamıyor olabilir; aşağıdaki çözümlerden birini deneyebilirsiniz:
- 5. adımın sonucunu kontrol edin, `sudo service nginx restart` komutunu çalıştırın.
- `YOUR_DOMAIN` içeren sunucu yapılandırmalarını `server{...}` konumundan `rustdesk.conf` konumuna kopyalayın ve `location{...}` değerini aşağıdaki içerikle değiştirin.

```sh
location / {
    proxy_set_header        X-Real-IP       $remote_addr;
    proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass http://127.0.0.1:21114/;
}
```

* `too many certificates (5) already issued for this exact set of domains in the last 168 hours`

Çözüm: DNS'e başka bir alan adı ekleyin ve `YOUR_DOMAIN` değerini bununla değiştirin, örneğin `rustdesk2.example.com`. Ardından 1, 4 ve 6. adımları tekrarlayın.

* `Error getting validation data`

Çözüm: Bu, güvenlik duvarından kaynaklanıyor olabilir, lütfen [Güvenlik duvarı](/docs/tr/self-host/rustdesk-server-pro/faq/#güvenlik-duvarı) adresine başvurun

Not: `rustdesk.conf` değerini manuel olarak değiştirirseniz `sudo service nginx restart` komutunu çalıştırın.

### 7. Web sayfasında oturum açın
* Tarayıcıda `https://YOUR_DOMAIN` adresini açın, varsayılan kullanıcı adı "admin" ve parola "test1234" ile oturum açın, ardından parolayı kendinize ait olanla değiştirin.

### 8. Tüm platformlar için güvenli iletişimi etkinleştirmek üzere kimlik sunucusu ve aktarma sunucusuna WebSocket Secure (WSS) desteği ekleyin.

Aşağıdaki yapılandırmayı `/etc/nginx/.../rustdesk.conf` dosyasının ilk `server` bölümüne ekleyin ve ardından `Nginx` servisini yeniden başlatın.
Web istemcisine `https://YOUR_DOMAIN/web` üzerinden erişilebilir. Özel istemciler, gelişmiş seçeneklerde `allow-websocket=Y` ayarlanarak WebSocket kullanabilir. WebSocket etkinleştirilmiş özel bir istemci kullanılırsa, TCP/UDP kullanılmaz ve yalnızca bir aktarma üzerinden bağlanılabilir (doğrudan IP bağlantıları hariç). Yalnızca bu WebSocket destekli istemci kullanılıyorsa, sunucu 21114'ten 21119'a kadar olan bağlantı noktalarını kapatabilir ve yalnızca 443 bağlantı noktasını açık tutabilir.




```
    location /ws/id {
        proxy_pass http://127.0.0.1:21118;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }

    location /ws/relay {
        proxy_pass http://127.0.0.1:21119;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }
```

Tam yapılandırma şöyledir

```
server {
    server_name YOUR_DOMAIN;
    location / {
        proxy_set_header        X-Real-IP       $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass http://127.0.0.1:21114/;
    }

    location /ws/id {
        proxy_pass http://127.0.0.1:21118;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }

    location /ws/relay {
        proxy_pass http://127.0.0.1:21119;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/YOUR_DOMAIN/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/YOUR_DOMAIN/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = YOUR_DOMAIN) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    server_name YOUR_DOMAIN;
    listen 80;
    return 404; # managed by Certbot
}
```

{{% notice note %}}
Daha önce web istemcileri için dağıtım yaptıysanız ve bunu tüm platformlarda kullanmak istiyorsanız, `proxy_read_timeout` eklemeniz gerekir.
{{% /notice %}}

### 9. RustDesk genel web istemcisi için CORS'u yapılandırın

`https://rustdesk.com/web` kullanıyorsanız `/etc/nginx/.../rustdesk.conf` dosyasındaki `location /` bloğuna aşağıdaki satırları ekleyin. Kendi web istemcinizi kullanıyorsanız bu adımı atlayın. Hem ön kontrol (`OPTIONS`) hem de normal yanıtlar için yalnızca `https://rustdesk.com` kaynağına izin verilir.

```nginx
        proxy_hide_header Access-Control-Allow-Origin;
        proxy_hide_header Access-Control-Allow-Credentials;
        add_header Access-Control-Allow-Origin 'https://rustdesk.com' always;
        add_header Access-Control-Allow-Methods 'GET, POST, PUT, DELETE, PATCH, OPTIONS' always;
        add_header Access-Control-Allow-Headers 'Origin, Content-Type, Accept, Authorization' always;
        add_header Access-Control-Allow-Credentials 'true' always;

        if ($request_method = OPTIONS) {
            return 204;
        }
```

## SELinux

Kurulum sırasında `Waiting for RustDesk Relay service to become active...` görünürse, bunun nedeni SELinux olabilir. Aşağıdaki komutları deneyebilirsiniz:

```sh
sudo semanage fcontext -a -t NetworkManager_dispatcher_exec_t 'hbbs'
sudo semanage fcontext -a -t NetworkManager_dispatcher_exec_t 'hbbr'
sudo restorecon -v '/usr/bin/hbbs'
sudo restorecon -v '/usr/bin/hbbr'
```

## Güvenlik duvarı

### Bulut güvenlik duvarı
AWS/Azure/Google/DigitalOcean bulutunda çalışıyorsanız, lütfen bulut sağlayıcısının kontrol panelinden UDP (21116) ve TCP (21114-21119) gelen bağlantı noktalarını açın.

- [AWS] https://docs.aws.amazon.com/network-firewall/latest/developerguide/getting-started.html
- [Azure] https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- [Google] https://cloud.google.com/firewall/docs/firewalls
- [DigitalOcean] https://docs.digitalocean.com/products/networking/firewalls/

### Yerinde sunucu güvenlik duvarı
RustDesk, güvenlik duvarını `ufw` ile ayarlar. CentOS 9 gibi bazı dağıtımlarda çalışmayabilir, `firewall-cmd` ile deneyebilirsiniz:

```sh
sudo firewall-cmd --permanent --add-port=21115/tcp
sudo firewall-cmd --permanent --add-port=21116/tcp
sudo firewall-cmd --permanent --add-port=21117/tcp
sudo firewall-cmd --permanent --add-port=21118/tcp
sudo firewall-cmd --permanent --add-port=21119/tcp
sudo firewall-cmd --permanent --add-port=21116/udp
```

IP kullanıyorsanız:

```sh
sudo firewall-cmd --permanent --add-port=21114/tcp
```

DNS/Alan adı kullanıyorsanız:

```sh
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
```

Yukarıdakilerden sonra, güvenlik duvarını yeniden yüklemek için `sudo firewall-cmd --reload` komutunu çalıştırın.

## Web konsolunda yönetici parolasını değiştirdikten sonra oturum açamıyorum. Parolayı sıfırlamak için basit bir yol var mı?
1. `rustdesk-utils` yüklü olduğundan emin olun. Değilse [buradan](https://github.com/rustdesk/rustdesk-server-pro) edinebilirsiniz. Ayrıca komutu veritabanının bulunduğu dizinden, yani `/var/lib/rustdesk-server` dizininden çalıştırmanız gerekir.
2. Komut `rustdesk-utils set_password username password`. Çalışırsa *Done* mesajını görüntüleyecektir.

Ayrıca `rustdesk-utils` ile birlikte kullanılabilecek `genkeypair`, `validatekeypair [public key] [secret key]`, `doctor [rustdesk-server]`, `reset_email_verification` ve `reset_2fa_verification` diğer komutlara da sahipsiniz.

https://github.com/rustdesk/rustdesk-server-pro/discussions/183

## Docker konteynersına kök CA sertifikası ekleme (SMTP, OIDC vb. ile TLS hatası için)
https://github.com/rustdesk/rustdesk-server-pro/issues/99#issuecomment-2235014703
