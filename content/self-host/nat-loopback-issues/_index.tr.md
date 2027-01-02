---
title: "NAT geri döngüsü sorunları"
weight: 500
pre: "<b>2.5. </b>"
description: "RustDesk'i bir yönlendiricinin arkasında kendi sunucunuzda çalıştırırken yaşanan NAT loopback veya hairpin NAT sorunlarını giderin. Yerel ağ istemcilerinin neden genel bir IP veya alan adı kullanırken başarısız olabileceğini ve bunu yönlendirici ayarları, yerel DNS veya hosts dosyası geçersiz kılmalarıyla nasıl çözebileceğinizi öğrenin."
keywords: ["RustDesk", "NAT geri döngüsü", "DNS", "yerel ağ"]
---

{{% notice note %}}
Bu açıklama karmaşık ağ bilgisi içeriyor; okunabilirliğini iyileştirmemiz için desteğinize ihtiyaç duyuyoruz.
{{% /notice %}}


NAT loopback, hairpin NAT olarak da adlandırılır ve aynı yerel ağdaki cihazlar kendi sunucunuzda çalıştırdığınız RustDesk sunucusuna genel IP adresi veya alan adı yoluyla erişmeye çalıştığında sorun haline gelir. Bu kılavuz, bunun neden gerçekleştiğini ve yönlendirici desteği, yerel DNS veya hosts dosyası geçersiz kılmalarıyla nasıl düzeltilebileceğini açıklar.

## Hızlı yanıt

Kendi sunucunuzda çalıştırdığınız RustDesk sunucusu yerel ağın dışından çalışıyor ancak aynı yerel ağdaki istemciler genel IP adresini veya alan adını kullandığında başarısız oluyorsa, bunun nedeni genellikle NAT loopback'tir. En iyi çözüm, mümkünse yönlendiricide hairpin NAT'ı etkinleştirmektir. Bu mümkün değilse yerel DNS kullanın._hosts dosyası geçersiz kılması ise az sayıda cihaz için son çaredir.

## Hangi çözümü seçmelisiniz?

| Çözüm | Ne zaman en iyisi | Ödünleşim |
| --- | --- | --- |
| Yönlendiricide NAT loopback'i etkinleştirin | Yönlendiriciniz hairpin NAT'ı destekliyorsa | En iyi uzun vadeli çözüm, ancak tüm yönlendiriciler bu ayarı sunmaz |
| Yerel ağda yerel DNS kullanın | Aynı ağda birden çok cihazı yönetiyorsanız | Her cihazı manuel olarak düzenlemeye göre daha ölçeklenebilir |
| Hosts dosyası kayıtları ekleyin | Yalnızca birkaç cihazı düzeltmeniz gerekiyorsa | Manuel ve dizüstü bilgisayarlarda veya dolaşan cihazlarda unutulmaya müsait |

NAT Loopback hakkında daha fazla ayrıntı için lütfen [Wikipedia](https://en.m.wikipedia.org/wiki/Network_address_translation#NAT_hairpinning) sayfasını kontrol edin.

RustDesk sunucusunu ev ağınızda veya NAT güvenlik duvarının arkasında olan herhangi bir ağ ortamunda kurduğunuzda, RustDesk sunucusu ve istemcileriniz **MUTLAKA** şunlardan birini yapmalıdır:
A: Birbirine erişmek için yerel IP adresini kullanın VEYA:
B: NAT Loopback'i destekleyen ve bunu etkinleştirmiş bir güvenlik duvarı kullanın.

Sunucunuza **Genel IP** veya **Alan Adı** (teorikte genel IP'nizi gösteren) üzerinden bağlanamadığınızı fark edebilirsiniz.

## Sorun
Bu örnekte, yerel ağ cihazlarının `rustdesk.example.com` adresine bağlanmaya çalışırken neler olduğunu inceleyeceğiz. Yönlendiricinizin genel IP adresinin `172.16.16.1`, sunucunuzun yerel ağ IP adresinin `192.168.11.20` ve istediğiniz alan adının `rustdesk.example.com` olduğunu ve '192.168.11.2' adresini kullanan bir istemciniz olduğunu varsayın.

Yönlendiricide bir bağlantı noktası yönlendirme kuralı oluşturarak 172.16.16.1 adresine gelen tüm mesajların 192.168.11.20 adresindeki sunucuya yönlendirilmesini sağlayabilirsiniz.

Bir yerel ağ cihazı internete erişmek istediğinde, örneğin 8.8.8.8 adresindeki bir web sunucusuna, isteği 192.168.11.2 adresinden geliyormuş gibi gönderir ve yönlendiriciye iletir. Yönlendirici bu isteği yakalar ve isteği 8.8.8.8 adresine 172.16.16.1 adresinden geliyormuş gibi yeniden yazar. 8.8.8.8, 172.16.16.1 adresine yanıt verdiğinde yönlendirici önceki bir bağlantı olup olmadığını kontrol eder ve yanıtı yeniden 192.168.11.2 adresine yönlendirir.

8.8.8.8 adresindeki kullanıcı ağımıza 172.16.16.1 adresini kullanarak mesaj gönderirse, bağlantı yönlendirme kuralı 172.16.16.1 hedefini 192.168.11.20 adresindeki sunucuya yeniden yazar ve isteğin kaynağı 8.8.8.8 olarak kalır; böylece sunucu (kabaca) doğrudan 8.8.8.8 adresine yanıt verebilir.

8.8.8.8 adresindeki kullanıcı ağımızı hacklemeye çalışıp mesajlarını 192.168.11.2 adresinden gönderiyormuş gibi söylerse, yönlendirici 192.168.11.2 adresinden gelen trafiğin yalnızca yerel ağ cihazlarından gelebileceğini bilir ve genellikle bu trafiği engeller.

Sorun, yerel ağa (LAN) geri dönmeyi denediğinizde ortaya çıkar. Yerel ağdaki bir cihaz `rustdesk.example.com` adresine bağlanmaya çalışırsa bu `172.16.16.1` olur. Bu noktada yönlendiricinin yapacağı birçok seçim vardır. Yönlendirici, 192.168.11.2'den gelip 172.16.16.1'e giden bir mesajı az önce LAN portundan WAN portuna göndermiştir. Bu mesaj WAN portuna ulaştığında, tek başına internet üzerinden ağımıza sızmaya çalışan birinden gelen yukarıdaki örnekten ayırt edilemez.

NAT Loopback özelliği, işlemin daha erken bir aşamasında adresin "192.168.11.2'den" kaynak kısmını etkili bir şekilde değiştirir; böylece mesajları sunucu ile istemci arasında karşılıklı olarak iletmek için NAT tablosunu kullanması gerektiğini bilir.

Yalnızca yerel ağ içindeyken bağlantı sorunları yaşıyor ancak uzaktan erişimde sorun yoksa, karşılaştığınız sorun bu olabilir.


## Çözümler
Bu sorunu çözmenin üç yolu vardır.

### 1. Yönlendiricinizde NAT Loopback'i ayarlayın
Biliyorsanız yönlendiricinizde NAT Loopback'i ayarlayabilirsiniz, ancak bu ayarı yapmak ağ bilgisi gerektirir. Bazı yönlendiriciler bu ayarı düzenleme yeteneğine sahip değildir, bu nedenle bu seçenek herkes için en iyisi değildir.

{{% notice note %}}
[MikroTik](https://help.mikrotik.com/docs/display/ROS/NAT#NAT-HairpinNAT) makalesi bunu çok iyi açıklıyor. Öğrenmeye buradan başlayabilirsiniz.
{{% /notice %}}

### 2. Yerel ağınızda bir DNS sunucusu kurun
İlk olarak, tercih ettiğinizi seçin: [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome/wiki/Docker) veya [Pi-hole](https://github.com/pi-hole/docker-pi-hole). Bunu docker ile kurabilirsiniz veya RustDesk Sunucunuzla aynı sunucuda kurabilirsiniz. Aşağıdaki örnek, bu konudaki bazı adımları gösterecektir.

Her ikisi de DNS tabanlı reklam engelleyicilerdir, ancak reklamları engellemek istemiyorsanız bu özelliği devre dışı bırakabilirsiniz.

İlk olarak, `domain` ayarınızı RustDesk sunucusunun yerel ağ IP adresine (örneğin `192.168.11.20`) yönlendirin. Ardından yönlendiricinizdeki `DHCP` ayarına gidin (Dikkat: WAN DEĞİL) ve `First` DNS IP'nizi AdGuard Home veya Pi-hole kurduğunuz sunucuya ayarlayın. İkinci DNS sunucusu olarak yalnızca aynı yerel kaydı döndüren bir sunucu kullanın. Böyle bir sunucunuz yoksa `Secondary` alanını boş bırakın. Genel bir DNS sunucusu, istemciye yerel IP adresi yerine genel IP adresini döndürebilir.

İşte bir örnek:
#### AdGuard Home
Reklam engelleme sorunlara yol açabilir; çözümünü bulmak istemiyor ve bu özelliği devre dışı bırakmak istiyorsanız "Disable protection" düğmesine tıklayın.

![](/docs/en/self-host/nat-loopback-issues/images/adguard_home_disable_protection.png)
<br>

"DNS rewrites" ayarına gidin.

![](/docs/en/self-host/nat-loopback-issues/images/adguard_home_click_dns_rewrites.png)
<br>

"Add DNS rewrite" düğmesine tıklayın ve ardından alana `domain` ve sunucunun `LAN IP` değerini yazın.

![](/docs/en/self-host/nat-loopback-issues/images/adguard_home_dns_rewrite_dialog.png)

Sonuç şu şekilde görünür.

![](/docs/en/self-host/nat-loopback-issues/images/adguard_home_dns_rewrite_final_result.png)

***AdGuard Home'u yönlendiricinizin yerel ağ DHCP'sine atamayı unutmayın!***
<hr>

#### Pi-hole
Reklam engelleme sorunlara yol açabilir; çözümünü bulmak istemiyor ve bu özelliği devre dışı bırakmak istiyorsanız "Disable Blocking" alt menüsündeki "Indefinitely" düğmesine tıklayın.

![](/docs/en/self-host/nat-loopback-issues/images/pi_hole_disable_blocking.png)

"Local DNS → DNS Records" bölümüne gidin.
`domain` ve `IP` değerlerini kutuya yazın ve ardından "Add" düğmesine tıklayın.

Son sonuçları kontrol etmek için bu resimdeki sarı çizgilere bakın.

![](/docs/en/self-host/nat-loopback-issues/images/pi_hole_local_dns_dns_records.png)

***Pi-hole'u yönlendiricinizin yerel ağ DHCP'sine atamayı unutmayın!***

### 3. hosts dosyanıza kurallar ekleyin
Bu yöntem yalnızca az sayıda cihazınız varsa önerilir. Cihazlarınız çoksa DNS yöntemi tercih edilir. Aksi halde sunucuya erişmesi gereken her cihazda bunu manuel olarak yapmanız gerekir.

{{% notice warning %}}
Bu yöntem dizüstü bilgisayar gibi taşınabilir bir cihazda kullanılırsa, yerel ağınız dışında olduğunuzda sunucuya bağlanılamaz.
{{% /notice %}}

Farklı işletim sistemleri için yol:

#### Windows
```text
C:\Windows\system32\drivers\etc\hosts
```
Yönetici ayrıcalıklarıyla düzenleyebilir veya bu dosyayı `Desktop` konumuna kopyalayıp düzenleyebilirsiniz. Düzenledikten sonra orijinal konuma geri kopyalayın.

#### macOS
```text
/etc/hosts
```
`vim` kullanabilirsiniz, önceden yüklüdür.
```sh
sudo vim /etc/hosts
```

#### Linux
```text
/etc/hosts
```
`vim` veya `nano` kullanabilirsiniz.
```sh
sudo vim /etc/hosts
```

<hr>

Biçim üç işletim sisteminde de aynıdır. Önce `IP` ardından `domain` gelir. Her satıra bir kayıt yazın.

Örneğin:
```text
192.168.11.20   rustdesk.example.com
```
