---
title: "Gelişmiş ayarlar"
weight: 49
description: "RustDesk özel istemcilerde kullanılabilir gelişmiş ayarları; ayrıcalık düzeylerini ve geçersiz kılma, varsayılan, kullanıcı ve sabit kodlanmış ayarlar arasındaki seçenek davranışlarını inceleyin."
keywords: ["RustDesk", "gelişmiş ayarlar", "özel istemci", "ayar öncelikleri"]
---

RustDesk'teki gelişmiş özel istemci ayarlarını ve her bir ayarın farklı ayrıcalık düzeylerinde nasıl davrandığını anlamak için bu referansı kullanın.

Özel istemcilerdeki tüm gelişmiş ayarlar burada ele alınmıştır.

## Özel RustDesk istemcilerinde gelişmiş ayarlar ne işe yarar?

Gelişmiş ayarlar, RustDesk özel istemcileri, kullanıcı ayarları ve sunucu tarafı politikası aracılığıyla kontrol edebileceğiniz düşük düzeyli istemci seçenekleridir. Birçok istemci arasında tekrarlanabilir bir davranışa ihtiyaç duyduğunuzda veya güvenlik, izinler ve UX varsayılanları üzerinde daha sıkı bir kontrol istediğinizde kullanışlıdır.

## Ayar öncelikleri nasıl çalışır?

| Kaynak | Öncelik |
| --- | --- |
| Geçersiz Kılma | En Yüksek |
| Strateji | Yüksek |
| Kullanıcı | Orta |
| Varsayılan | En Düşük |

## Gelişmiş ayarlar hakkında kısa bilgiler

- Geçersiz kılma ayarları diğer tüm kaynaklara önceliklidir
- Strateji ayarları kullanıcı ve varsayılan ayarları geçersiz kılabilir
- Kullanıcı ayarları yalnızca daha yüksek öncelikli bir kaynak bunları geçersiz kılmadığında uygulanır
- Varsayılan ayarlar geri dönüş katmanıdır
- Bu sayfa, tam ayar anahtarları, değerler, varsayılanlar ve örnekler için bir referanstır

## Ayarlar İçin Ayrıcalık Düzeyleri

Dört tür ayar vardır:

1. Geçersiz kılma ayarları, `Web Console` → `Custom Clients` içinde
2. Varsayılan ayarlar, `Web Console` → `Custom Clients` içinde
3. Kullanıcı ayarları, RustDesk istemcisinde
4. Strateji ayarları, `Web Console` → `Strategies` içinde

Bu ayarların ayrıcalık hiyerarşisi şöyledir: `Override > Strategy > User > Default`.

## Güvenlik Ayarları

### access-mode

Gelen bağlantılar için erişim modunu (izinleri) ayarlayın.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | custom, full, view | custom | `access-mode=custom` |

### enable-keyboard

Gelen bağlantılar için klavye/fare girişini etkinleştirin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Klavyeyi etkinleştir
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-keyboard=Y` |

### enable-clipboard

Gelen bağlantılar için kopyalama ve yapıştırmayı etkinleştirin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Panoyu etkinleştir
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-clipboard=Y` |

### enable-file-transfer

Gelen bağlantılar için dosya kopyalama ve yapıştırma veya dosya aktarımını (oturum) etkinleştirin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Dosya aktarımını etkinleştir
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-file-transfer=Y` |


### enable-camera

Gelen bağlantılar için kamerayı etkinleştirin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Kamerayı etkinleştir
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-camera=Y` |

### enable-terminal

Gelen bağlantılar için terminali etkinleştirin.

**Konum**

**Masaüstü** Ayarlar → Güvenlik → İzinler → Terminali etkinleştir

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-terminal=Y` |

### enable-remote-printer

Gelen bağlantılar için uzak yazıcıyı etkinleştirin.

**Konum**

1. **Windows** Ayarlar → Güvenlik → İzinler → Uzak yazıcıyı etkinleştir

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-remote-printer=Y` |

### enable-audio

Ses kaydını etkinleştirin ve eşe aktarın.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Sesi etkinleştir
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-audio=Y` |

### enable-tunnel

TCP tünelleme etkinleştirin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → TCP tünelleme etkinleştir
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-tunnel=Y` |

### enable-remote-restart

Kontrol tarafınca yeniden başlatmayı etkinleştirin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Uzak yeniden başlatmayı etkinleştir
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-remote-restart=Y` |

### enable-record-session

Oturumların kaydedilmesini etkinleştirin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Oturum kaydını etkinleştir
2. **Mobil** Ayarlar → Ekranı paylaş → Oturum kaydını etkinleştir

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-record-session=Y` |

### enable-block-input

Kontrol tarafının diğer kullanıcıların girişini engellemesini etkinleştirin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Kullanıcı girişini engellemeyi etkinleştir (yalnızca Windows)
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-block-input=Y` |

### enable-privacy-mode

Kontrol edilen tarafın, kontrol tarafının gizlilik modunu kullanmasına izin verip vermediğini denetler.

Bu, [`privacy-mode`](#privacy-mode): farklıdır; o ayar ilk bağlantıdan sonra her eş için varsayılan gizlilik modu davranışını denetler, `enable-privacy-mode` ise gizlilik moduna izin verilip verilmediğini denetler.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Gizlilik modunu etkinleştir

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-privacy-mode=Y` |

### allow-remote-config-modification

Kontrol tarafının, kontrol edilen RustDesk arayüzündeki ayarları değiştirmesine izin verin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → İzinler → Uzak yapılandırma değişikliğini etkinleştir
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-remote-config-modification=Y` |

### enable-lan-discovery

Yer ağ eşlerinin beni keşfetmesine izin verir.

Yerel ağ keşfinden sonra, yerel olarak destekleniyorsa [WOL](https://en.wikipedia.org/wiki/Wake-on-LAN) çalışabilir.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → Güvenlik → Yerel ağ keşfini engelle
2. **Mobil** Ayarlar → Ekranı paylaş → Yerel ağ keşfini engelle

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| Y | Y, N | Y | `enable-lan-discovery=Y` |

### direct-server

Doğrudan IP erişimini etkinleştirin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → Güvenlik → Doğrudan IP erişimini etkinleştir
2. **Mobil** Ayarlar → Ekranı paylaş → Doğrudan IP erişimi

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `direct-server=Y` |

### direct-access-port

Doğrudan IP erişimi bağlantı noktası.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → Güvenlik → Doğrudan IP erişimi bağlantı noktası ("Doğrudan IP erişimini etkinleştir" işaretliyse görünür)
2. **Mobil** Ayarlar → Ekranı paylaş → Doğrudan IP erişimi

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N |  | 21118 | `direct-access-port=21118` |

### whitelist

IP beyaz listesini kullanın.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → Güvenlik → IP beyaz listesini kullan
2. **Mobil** Ayarlar → Ekranı paylaş → IP beyaz listesini kullan

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | `,` or `<ip1>,<ip2>,<ip3>` | `,` means no filter | `whitelist=,` |

CIDR gösterimi desteklenir, örn. `whitelist=192.168.1.0/24,10.0.0.5`.

### id-whitelist

Kimlik beyaz listesini kullanın. Yalnızca listelenen kimlikler bu cihaza bağlanabilir.

Joker karakterler desteklenir: `*` herhangi sayıda karakterle eşleşir, `?` tam olarak bir karakterle eşleşir. Eşleşme büyük/küçük harfe duyarlı değildir.

**Not**: Kimlik, bağlanan istemci tarafından bildirilir, bu nedenle bir kimlik doğrulama mekanizması değildir. Bu beyaz liste maruziyeti azaltır; parolanın veya 2FA'nın yerine geçmez.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → Güvenlik → Kimlik beyaz listesini kullan
2. **Mobil** Ayarlar → Ekranı paylaş → Kimlik beyaz listesini kullan

| Kurulum gerekli mi | Değerler | Varsayılan | Örnek | Sürüm |
| :------: | :------: | :------: | :------: | :------: |
| N | `,` or `<id1>,<id2>,<id3>` | `,` means no filter | `id-whitelist=123456789,98765432?,abc*` | >= 1.5.0 |

### allow-auto-disconnect & auto-disconnect-timeout

Kullanıcı hareketsiz kaldıktan belirli bir süre sonra gelen oturumları otomatik olarak kapatın.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → Güvenlik → Kullanıcı hareketsizliğinde gelen oturumları otomatik olarak kapat
2. **Mobil** Ayarlar → Ekranı paylaş → Kullanıcı hareketsizliğinde gelen oturumları otomatik olarak kapat

| Seçenek | Kurulum gerekli mi | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: | :------: |
| allow-auto-disconnect | N | Y, N | N | `allow-auto-disconnect=Y` |
| auto-disconnect-timeout | N | Dakika cinsinden zaman aşımı | 10 | `auto-disconnect-timeout=10` |

### allow-only-conn-window-open

Yalnızca RustDesk penceresi açıkken bağlantıya izin verin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → Güvenlik → Yalnızca RustDesk penceresi açıkken bağlantıya izin ver
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| Y | Y, N | N | `allow-only-conn-window-open=N` |

### approve-mode

Gelen bağlantıları parola ile veya manuel olarak tıklayarak kabul edin.

**Konum**

1. **Masaüstü** Ayarlar → Güvenlik → Parola → Açılır kutu
2. **Mobil** Ekranı paylaş → Sağ üst köşedeki açılır menü

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | password, click, password-click | password-click | `approve-mode=password-click` |

### verification-method

Kullanılabilecek parola türü, `temporary password` tek seferlik rastgele parolayı ifade eder.

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | use-temporary-password, use-permanent-password, use-both-passwords | use-both-passwords | `verification-method=use-permanent-password` |

### temporary-password-length

1. **Masaüstü** Ayarlar → Güvenlik → Parola → Tek seferlik parola uzunluğu
2. **Mobil** Ekranı paylaş → Sağ üst köşedeki açılır menü → Tek seferlik parola uzunluğu

Geçici parolanın uzunluğu.

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | 6, 8, 10 | `temporary-password-length=6` |

### proxy-url

Proxy URL'si.

Şu anda `http` ve `socks5` desteklenmektedir.

**Konum**

1. **Masaüstü** Ayarlar → Ağ → Proxy → Socks5/Http(s) proxy
2. **Mobil**

Örnekler:

1. **http** `proxy-url=http://192.168.0.2:12345`
2. **https** `proxy-url=https://192.168.0.2:12345`
3. **socks5** `proxy-url=socks5://192.168.0.2:1080`

### proxy-username & proxy-password

Proxy kullanıcı adı ve parolası.

**Konum**

1. **Masaüstü** Ayarlar → Ağ → Proxy → Socks5/Http(s) proxy
2. **Mobil**

| Seçenek | Kurulum gerekli mi | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: | :------: |
| proxy-username | N | | | `proxy-username=user` |
| proxy-password | N | | | `proxy-password=pass` |

## Genel Ayarlar

### theme

RustDesk istemcisinin arayüz temasını kontrol eder.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Tema
2. **Mobil** Ayarlar → Ayarlar → Tema

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | dark, light, system | system | `theme=system` |

### lang

RustDesk istemcisinin dilini kontrol eder.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Dil
2. **Mobil** Ayarlar → Ayarlar → Dil

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | default, ar, bg, ... | default | `lang=default` |

Şu anda kullanılabilir diller:

ar, bg, ca, cs, da, de, el, en, eo, es, et, fa, fr, he, hr, hu, id, it, ja, ko, kz, lt, lv, nb, nl, pl, pt, ro, ru, sk, sl, sq, sr, sv, th, tr, uk, vn, zh-cn, zh-tw

En güncel dil listesi için koddaki [LANGS](https://github.com/rustdesk/rustdesk/blob/master/src/lang.rs#L45) bölümünü kontrol edebilirsiniz.

### allow-auto-record-incoming

Gelen oturumları otomatik olarak kaydedin.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Kayıt → Gelen oturumları otomatik olarak kaydet
2. **Mobil** Ayarlar → Kayıt → Gelen oturumları otomatik olarak kaydet

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-auto-record-incoming=Y` |

### allow-auto-record-outgoing

Giden oturumları otomatik olarak kaydedin.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Kayıt → Giden oturumları otomatik olarak kaydet
2. **Mobil** Ayarlar → Kayıt → Giden oturumları otomatik olarak kaydet

| Kurulum gerekli mi | Değerler | Varsayılan | Örnek | Sürüm |
| :------: | :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-auto-record-outgoing=Y` | >= 1.3.2 |

### hide-recording-button

Uzaktan oturumlarda kontrol eden taraftaki kayıt düğmesini gizleyin. Bu, kaydı devre dışı bırakmaz. Otomatik giden kayıt etkinleştirilmişse oturumlar yine de kaydedilir, ancak kullanıcılar kayıt araç çubuğundan kaydı durduramaz.

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `hide-recording-button=Y` |

### video-save-directory

Kaydedilen videoların kaydedileceği dizin.

Kurulu Windows hizmeti tarafından yapılan kontrol edilen taraftaki kayıtlar için [`windows-service-video-save-directory`](#windows-service-video-save-directory) kullanın.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Kayıt → Video kaydetme dizini
2. **Mobil** Ayarlar → Kayıt

Varsayılan değerler:

1. **macOS** ~/Movies/**app_name**
2. **Linux** ~/Videos/**app_name**
3. **Windows** %USERPROFILE%\Videos\\**app_name**
4. **Android** /Storage/emulated/0/**app_name**/ScreenRecord

**Not**: **app_name** geçerli uygulama adının yerine geçmelidir.

### windows-service-video-save-directory

Kurulu bir Windows istemcisinin hizmet olarak çalışırken kayıtları kaydettiği dizin. Yol mutlak olmalıdır. Boş veya göreli bir yol yok sayılır ve RustDesk bunun yerine varsayılan dizini kullanır.

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| Y | Absolute Windows path | `<system drive>\ProgramData\<app_name>\recording` | `windows-service-video-save-directory=D:\RustDesk\recordings` |

### allow-auto-update

Otomatik güncellemelere izin verin. Etkinleştirildiğinde, istemci yeni bir sürüm mevcut olduğunda GitHub resmi sürümlerinden en son sürümü otomatik olarak indirir ve kurar.

Bu ayar yalnızca Windows'ta Bağlantı türü Çift yönlü veya Gelen olarak ayarlandığında geçerlidir. Giden için geçerli değildir.

**Konum**

1. **Windows** Ayarlar → Genel → Diğer → Otomatik güncelleme

| Kurulum gerekli mi | Değerler | Varsayılan | Örnek | Sürüm |
| :------: | :------: | :------: | :------: | :------: |
| Y | Y, N | N | `allow-auto-update=Y` | >= 1.4.6 |

### enable-confirm-closing-tabs

Tüm uzak sekmeler kapatılmadan önce bir onay iletişim kutusu gösterilip gösterilmeyeceğini denetler.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Diğer → Birden fazla sekme kapatılmadan önce onay iste
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-confirm-closing-tabs=Y` |

### enable-abr

Uyarlanabilir bit hızını etkinleştirir.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Diğer → Uyarlanabilir bit hızı
2. **Mobil** Ayarlar → Ekranı paylaş → Uyarlanabilir bit hızı (beta)

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-abr=Y` |

### allow-remove-wallpaper

Gelen oturumlar sırasında duvar kağıdını kaldırır.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Diğer → Gelen oturumlar sırasında duvar kağıdını kaldır
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-remove-wallpaper=N` |

### enable-open-new-connections-in-tabs

Yeni bir bağlantının yeni bir sekmede mi yoksa yeni bir pencerede mi açılacağını denetler.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Diğer → Bağlantıyı yeni sekmede aç
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-open-new-connections-in-tabs=Y` |

### allow-always-software-render

Her zaman yazılım işleme kullanılır.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Diğer → Her zaman yazılım işleme kullan
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-always-software-render=N` |

### enable-hwcodec

Görüntüyü daha akıcı hale getirmek için donanım kodlamayı etkinleştirir.

**Konum**

1. **Masaüstü**
2. **Mobil** Ayarlar → Donanım kodeği

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-hwcodec=Y` |

### peer-card-ui-type

Eş kartlarının görünümünü denetler; "Büyük kartlar", "Küçük kartlar" ve "Liste" seçeneklerini içerir.

**Konum**

1. **Masaüstü** Ana sayfa → Eş paneli → Sağ üstteki ızgara simgesi
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | 0, 1, 2 | 0 | `peer-card-ui-type=0` |

**0** Büyük kartlar\
**1** Küçük kartlar\
**2** Liste

### peer-sorting

Eş kartlarının sıralanmasını denetler.

**Konum**

1. **Masaüstü** Ana sayfa → Eş paneli → Sağ üstteki sıralama simgesi
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Remote ID, Remote Host, Username | Remote ID | `peer-sorting=Remote ID` |

### sync-ab-with-recent-sessions

Adres defterinin son oturumlarla senkronize edilip edilmeyeceğini denetler.

**Konum**

1. **Masaüstü** Ana sayfa → Eş paneli → Adres defteri → Etiketler → Açılır menü → Son oturumlarla senkronize et
2. **Mobil** Ana sayfa → Eş paneli → Adres defteri → Etiketler → Açılır menü → Son oturumlarla senkronize et

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `sync-ab-with-recent-sessions=N` |

### sync-ab-tags

Adres defteri etiketlerinin sıralanıp sıralanmayacağını denetler.

**Konum**

1. **Masaüstü** Ana sayfa → Eş paneli → Adres defteri → Etiketler → Açılır menü → Etiketleri sırala
2. **Mobil** Ana sayfa → Eş paneli → Adres defteri → Etiketler → Açılır menü → Etiketleri sırala

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `sync-ab-tags=N` |

### filter-ab-by-intersection

Adres defterini etiket kesişimine göre filtreler.

**Önizleme**: [PR #5985](https://github.com/rustdesk/rustdesk/pull/5985)

**Konum**

1. **Masaüstü** Ana sayfa → Eş paneli → Adres defteri → Etiketler → Açılır menü → Kesişime göre filtrele
2. **Mobil** Ana sayfa → Eş paneli → Adres defteri → Etiketler → Açılır menü → Kesişime göre filtrele

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `filter-ab-by-intersection=N` |

### use-texture-render

**Konum**

**Masaüstü** Ayarlar → Genel → Diğer → Doku işlemeyi kullan

Görüntüleri daha akıcı hale getirmek için doku işleme kullanın. İşleme sorunlarıyla karşılaşırsanız bu seçeneği devre dışı bırakmayı deneyebilirsiniz. Yalnızca masaüstünde kullanılabilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | linux:Y, macOS:N, win7:N, win10+:Y | `use-texture-render=Y` |

### enable-tcp-punch

TCP üzerinden doğrudan bağlantıyı (hole punching) etkinleştirir. Kendi sunucunuzda çalıştırılan ve genel sunucular için varsayılan olarak etkindir.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Diğer → TCP üzerinden doğrudan bağlantıyı etkinleştir
2. **Mobil** Ayarlar → TCP üzerinden doğrudan bağlantıyı etkinleştir

RustDesk 1.5.0 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | Y | `enable-tcp-punch=N` |

### enable-udp-punch

**Konum**

**Masaüstü** Ayarlar → Genel → Diğer → UDP üzerinden doğrudan bağlantıyı etkinleştir
**Mobil** Ayarlar → UDP üzerinden doğrudan bağlantıyı etkinleştir

RustDesk 1.4.1, RustDesk Server Pro 1.6.2 sürümlerinden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | selfhost:N, diğer durumlarda:Y | `enable-udp-punch=N` |

### enable-ipv6-punch

**Konum**

**Masaüstü** Ayarlar → Genel → Diğer → IPv6 P2P bağlantısını etkinleştir
**Mobil** Ayarlar → Genel → Diğer → IPv6 P2P bağlantısını etkinleştir

RustDesk 1.4.1, RustDesk Server Pro 1.6.2 sürümlerinden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | selfhost:N, diğer durumlarda:Y | `enable-ipv6-punch=N` |

### enable-webrtc

WebRTC P2P bağlantılarını etkinleştirir. UDP delik delme ve IPv6 P2P bağlantılarında olduğu gibi, kendi sunucunuzda çalıştırılan sunucularda varsayılan olarak devre dışıdır. Açıkça etkinleştirmek için `enable-webrtc=Y` değerini ayarlayın.

**Konum**

1. **Masaüstü** Ayarlar → Genel → Diğer → WebRTC P2P bağlantısını etkinleştir
2. **Mobil** Ayarlar → WebRTC P2P bağlantısını etkinleştir

RustDesk 1.5.0, RustDesk Server Pro 1.8.7 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | selfhost:N, diğer durumlarda:Y | `enable-webrtc=Y` |

### relay-fallback-delay

Zaten kurulmuş bir aktarma bağlantısının, aktarma kullanılmadan önce doğrudan bir WebRTC bağlantısını kaç saniye bekleyeceğini belirler. Yavaş bir doğrudan bağlantıya daha fazla süre tanımak için bu değeri artırın; doğrudan bağlantı kurulamadığında aktarmayı daha erken kullanmak için azaltın.

Yalnızca WebRTC etkinleştirildiğinde geçerlidir (`enable-webrtc`). WebRTC devre dışı bırakıldığında masaüstü alanı gizlenir. Varsayılan olan 2,5 saniyeyi kullanmak için boş bırakın. Geçersiz, sıfır veya negatif değerler de varsayılanı kullanır.

**Konum**

**Masaüstü** Ayarlar → Genel → Diğer → WebRTC P2P bağlantısını etkinleştir → Aktarma yedek gecikmesi (saniye)

RustDesk 1.5.0 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Pozitif saniye değeri veya boş | 2.5 | `relay-fallback-delay=2.5` |

### api-idle-heartbeat-interval-seconds

Bir istemcinin etkin oturması yokken API sunucusuna ne sıklıkta kalp atışı gönderacağını belirleyin. Daha uzun bir aralık, ölçümlü bağlantılarda trafiği azaltır. Etkin bir oturum sırasında istemci her 3 saniyede bir kalp atışı gönderir. Bu ayar masaüstü ve Android istemcileri için geçerlidir.

RustDesk 1.5.4 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| 15 ile 300 arasında tam saniye değeri | 15 | `api-idle-heartbeat-interval-seconds=60` |

## Görüntüleme Ayarları

### view-only

Bu seçenek, ilk bağlantıdan sonra her eş için "yalnızca görüntüleme" seçeneğini ayarlar.

Ardından, her bir eşin ayarlarındaki "yalnızca görüntüleme" seçeneği bağlantının yalnızca görüntüleme olup olmadığını kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Görüntüleme → Diğer varsayılan seçenekler → Görüntüleme kipi
2. **Mobil** Ayarlar → Görüntüleme ayarları → Diğer varsayılan seçenekler → Görüntüleme kipi

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `view-only=Y` |

### show-monitors-toolbar

Araç çubuğunda monitörlerin gösterilip gösterilmeyeceğini kontrol eder.

![Monitör araç çubuğunu gösterme](/docs/en/self-host/client-configuration/advanced-settings/images/show-monitors-toolbar.png)

**Konum**

1. **Masaüstü** Ayarlar → Görüntüleme → Diğer varsayılan seçenekler → Monitör araç çubuğunu göster
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-monitors-toolbar=Y` |

### collapse-toolbar

Bağlandıktan sonra uzak araç çubuğunun daraltılıp daraltılmayacağını kontrol eder.

**Konum**

1. **Masaüstü** Ayarlar → Görüntüleme → Diğer varsayılan seçenekler → Araç çubuğunu daralt
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `collapse-toolbar=Y` |

### show-remote-cursor

Bu seçenek, ilk bağlantıdan sonra her eş için "uzak imleci göster" seçeneğini ayarlar.

Ardından, her bir eşin ayarlarındaki "uzak imleci göster" seçeneği, uzak imlecin uzak kontrol sayfasında gösterilip gösterilmeyeceğini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Uzak imleci göster
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Uzak imleci göster

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-remote-cursor=N` |

### follow-remote-cursor

Bu seçenek, ilk bağlantıdan sonra her eş için "follow-remote-cursor" seçeneğini ayarlayacaktır.

Ardından, her eşin ayarlarındaki "follow-remote-cursor" seçeneği, uzak imlecinin izlenip izlenmeyeceğini kontrol edecektir.

**Önizleme**: [PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Uzak imleci takip et
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Uzak imleci takip et

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `follow-remote-cursor=Y` |

### follow-remote-window

Bu seçenek, ilk bağlantıdan sonra her eş için "follow-remote-window" seçeneğini ayarlayacaktır.

Ardından, her eşin ayarlarındaki "follow-remote-window" seçeneği, uzak penceresinin izlenip izlenmeyeceğini kontrol edecektir.

**Önizleme**: [PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Uzak pencere odağını takip et
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Uzak pencere odağını takip et

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `follow-remote-window=Y` |

### zoom-cursor

Bu seçenek, ilk bağlantıdan sonra her eş için "zoom-cursor" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "zoom-cursor" seçeneği, ardından imlecin mevcut görüntü ölçeğine göre ölçeklenip ölçeklenmeyeceğini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → İmleci yakınlaştır
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `zoom-cursor=Y` |

### show-quality-monitor

Bu seçenek, ilk bağlantıdan sonra her eş için "show-quality-monitor" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "show-quality-monitor" seçeneği, ardından kalite izleyicisinin gösterilip gösterilmeyeceğini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Kalite izleyicisini göster
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Kalite izleyicisini göster

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-quality-monitor=Y` |

### disable-audio

Bu seçenek, ilk bağlantıdan sonra her eş için "disable-audio" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "disable-audio" seçeneği, ardından sesin çalıp çalmayacağını kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Sessize al
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Sessize al

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `disable-audio=Y` |

### enable-file-copy-paste

Bu seçenek, ilk bağlantıdan sonra her eş için "enable-file-copy-paste" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "enable-file-copy-paste" seçeneği, ardından bağlantıda dosya kopyalama ve yapıştırmanın etkinleştirilip etkinleştirilmeyeceğini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Dosya kopyalama ve yapştırmayı etkinleştir (yalnızca Windows)
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `enable-file-copy-paste=Y` |

### disable-clipboard

Bu seçenek, ilk bağlantıdan sonra her eş için "disable-clipboard" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "disable-clipboard" seçeneği, ardından metin kopyalama ve yapıştırmanın etkinleştirilip etkinleştirilmeyeceğini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Panoyu devre dışı bırak
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Panoyu devre dışı bırak

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `disable-clipboard=Y` |

### lock-after-session-end

Bu seçenek, ilk bağlantıdan sonra her eş için "lock-after-session-end" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "lock-after-session-end" seçeneği, ardından oturum sona erdikten sonra eş makinenin kilitlenip kilitlenmeyeceğini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Oturum sonunda kilitle
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Oturum sonunda kilitle

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `lock-after-session-end=Y` |

### privacy-mode

Bu seçenek, ilk bağlantıdan sonra her eş için "privacy-mode" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "privacy-mode" seçeneği, ardından bağlandıktan sonra gizlilik modunun kullanılıp kullanılmayacağını kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Gizlilik modu
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Gizlilik modu

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `privacy-mode=Y` |

### i444

Bu seçenek, ilk bağlantıdan sonra her eş için "i444" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "i444" seçeneği, ardından gerçek rengin kullanılıp kullanılmayacağını kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Gerçek renk (4:4:4)
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Gerçek renk (4:4:4)

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `i444=Y` |

### reverse-mouse-wheel

Bu seçenek, ilk bağlantıdan sonra her eş için "reverse-mouse-wheel" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "reverse-mouse-wheel" seçeneği, ardından fare tekerleğinin tersine çevrilip çevrilmeyeceğini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Fare tekerleğini ters çevir
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Fare tekerleğini ters çevir

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `reverse-mouse-wheel=Y` |

### swap-left-right-mouse

Bu seçenek, ilk bağlantıdan sonra her eş için "swap-left-right-mouse" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "swap-left-right-mouse" seçeneği, ardından fare sol ve sağ düğmelerinin değiştirilip değiştirilmeyeceğini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Fare sol-sağ düğmelerini değiştir
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Fare sol-sağ düğmelerini değiştir

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `swap-left-right-mouse=Y` |

### displays-as-individual-windows

Bu seçenek, ilk bağlantıdan sonra her eş için "displays-as-individual-windows" seçeneğini ayarlayacaktır.

Her eşin ayarlarındaki "displays-as-individual-windows" seçeneği, ardından ekranların ayrı pencereler olarak gösterilip gösterilmeyeceğini kontrol edecektir.

**Önizleme**: [PR 5945](https://github.com/rustdesk/rustdesk/pull/5945)

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Ekranları ayrı pencereler olarak göster
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `displays-as-individual-windows=Y` |

### use-all-my-displays-for-the-remote-session

Bu seçenek, ilk bağlantıdan sonra her eş için "use-all-my-displays-for-the-remote-session" seçeneğini ayarlayacaktır.

Ardından her bir eşin ayarlarındaki "use-all-my-displays-for-the-remote_session" seçeneği, uzak oturum için tüm ekranlarımın kullanılıp kullanılmayacağını kontrol edecektir.

**Önizleme**: [PR 6064](https://github.com/rustdesk/rustdesk/pull/6064)

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Uzak oturum için tüm ekranlarımı kullan
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `use-all-my-displays-for-the-remote-session=Y` |

### keyboard-mode

Kaydedilmiş bir tercihi olmayan eşler için varsayılan klavye modunu ayarlayın.

**Masaüstü ve Web** Ayarlar → Ekran → Klavye modu

RustDesk 1.5.4 sürümünden itibaren kullanılabilir

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | `map`, `translate`, `legacy` | `map` | `keyboard-mode=translate` |

### view-style

Bu seçenek, ilk bağlantıdan sonra her bir eş için "view-style" seçeneğini ayarlayacaktır.

Ardından her bir eşin ayarlarındaki "view-style" seçeneği görüntüleme stilini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Varsayılan görüntüleme stili
2. **Mobil** Ayarlar → Ekran ayarları → Varsayılan görüntüleme stili

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | original, adaptive | original | `view-style=original` |

### scroll-style

Bu seçenek, ilk bağlantıdan sonra her bir eş için "scroll-style" seçeneğini ayarlayacaktır.

Ardından her bir eşin ayarlarındaki "scroll-style" seçeneği kaydırma stilini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Varsayılan kaydırma stili
2. **Mobil**

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | scrollauto, scrollbar, scrolledge | scrollauto | `scroll-style=scrollauto` |

**Not**: `scrolledge` seçeneği RustDesk 1.4.4 sürümünden itibaren kullanılabilir.

### edge-scroll-edge-thickness

Bu seçenek, `scroll-style` `scrolledge` olarak ayarlandığında kenar kalınlığını kontrol eder. Kenar kalınlığı, ekran kenarlarındaki kaydırılabilir alanın boyutunu belirler.

Bu seçenek yalnızca `scroll-style=scrolledge` olduğunda etkilidir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Kenar kaydırma kenar kalınlığı

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | 20-150 | 100 | `edge-scroll-edge-thickness=100` |

**Not**: Bu seçenek RustDesk 1.4.4 sürümünden itibaren kullanılabilir.

### image-quality

Bu seçenek, ilk bağlantıdan sonra her bir eş için "image-quality" seçeneğini ayarlayacaktır.

Ardından her bir eşin ayarlarındaki "image-quality" seçeneği görüntü kalitesini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Varsayılan görüntü kalitesi
2. **Mobil** Ayarlar → Ekran ayarları → Varsayılan görüntü kalitesi

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | best, balanced, low, custom | balanced | `image-quality=balanced` |

### custom-image-quality

Bu seçenek, ilk bağlantıdan sonra her bir eş için "custom-image-quality" seçeneğini ayarlayacaktır.

Ardından her bir eşin ayarlarındaki "custom-image-quality" seçeneği, "image-quality" özel olarak ayarlanmışsa görüntü kalitesini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Varsayılan görüntü kalitesi → Özel
2. **Mobil** Ayarlar → Ekran ayarları → Varsayılan görüntü kalitesi → Özel

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | [10.0, 2000.0] | 50.0 | `custom-image-quality=50` |

### custom-fps

Bu seçenek, ilk bağlantıdan sonra her bir eş için "custom-fps" seçeneğini ayarlayacaktır.

Ardından her bir eşin ayarlarındaki "custom-fps" seçeneği, "image-quality" özel olarak ayarlanmışsa fps değerini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Varsayılan görüntü kalitesi → Özel
2. **Mobil** Ayarlar → Ekran ayarları → Varsayılan görüntü kalitesi → Özel

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | [5, 120] | 30 | `custom-fps=30` |

### codec-preference

Bu seçenek, ilk bağlantıdan sonra her bir eş için "codec-preference" seçeneğini ayarlayacaktır.

Ardından her bir eşin ayarlarındaki "codec-preference" seçeneği görüntüler için kodek'i kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Varsayılan kodek
2. **Mobil** Ayarlar → Ekran ayarları → Varsayılan kodek

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | auto, vp8, vp9, av1, h264, h265 | auto | `codec-preference=auto` |

**Dikkat**: "vp8" ve "vp9" dışındaki seçenekler çalışmayabilir. Bu, makinenizin desteklediği özelliklere bağlıdır.

### terminal-persistent

Bu seçenek, ilk bağlantıdan sonra her bir eş için "terminal-persistent" seçeneğini ayarlayacaktır.

Ardından her bir eşin ayarlarındaki "terminal-persistent" seçeneği, bağlantı kesildiğinde terminal oturumlarının korunup korunmayacağını kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Diğer varsayılan seçenekler → Bağlantı kesildiğinde terminal oturumlarını koru
2. **Mobil** Ayarlar → Ekran ayarları → Diğer varsayılan seçenekler → Bağlantı kesildiğinde terminal oturumlarını koru

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `terminal-persistent=Y` |

### trackpad-speed

Bu seçenek, ilk bağlantıdan sonra her bir eş için "trackpad-speed" seçeneğini ayarlayacaktır.

Ardından her bir eşin ayarlarındaki "trackpad-speed" seçeneği, "trackpad-speed" özel olarak ayarlanmışsa fps değerini kontrol edecektir.

**Konum**

1. **Masaüstü** Ayarlar → Ekran → Varsayılan dokunmatik yüzey hızı
2. **Mobil** Ayarlar → Ekran ayarları → Varsayılan dokunmatik yüzey hızı

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | [10, 1000] | 100 | `trackpad-speed=100` |

## Diğerleri

### preset-address-book-name & preset-address-book-tag & preset-address-book-alias & preset-address-book-note

Ön ayarlı adres defteri adı, cihaz etiketi, cihaz takma adı, cihaz notu, https://github.com/rustdesk/rustdesk-server-pro/issues/257.
Etiket ayarlamak istemiyorsanız yalnızca preset-address-book-name değerini ayarlayabilirsiniz.
Lütfen web konsolunun adres defteri sayfasında geçerli bir adres defteri adı ve etiket kullanın.

| Seçenek | Kurulum gerekli mi | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: | :------: |
| preset-address-book-name | N | | | `preset-address-book-name=<address book name>` |
| preset-address-book-tag | N | | | `preset-address-book-tag=<address book tag name>` |
| preset-address-book-alias | N | | | `preset-address-book-alias=<device alias>` |
| preset-address-book-note | N | | | `preset-address-book-note=<device note>` |

preset-address-book-alias ve preset-address-book-note, RustDesk istemci >=1.4.3, pro >= 1.6.6 sürümlerinde kullanılabilir.

### disable-group-panel

RustDesk istemcisinde grup panelini devre dışı bırakır (adres defteri panelinin yanında yer alır ve 1.3.8 sürümünden itibaren "Erişilebilir cihazlar" olarak adlandırılır), https://github.com/rustdesk/rustdesk-server-pro/issues/250.

| Seçenek | Kurulum gerekli mi | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: | :------: |
| disable-group-panel | N | Y, N | N | `disable-group-panel=Y` |

### pre-elevate-service

Windows taşınabilir sürüm çalıştırıldığında otomatik yetki yükseltme, https://github.com/rustdesk/rustdesk-server-pro/issues/252.

| Seçenek | Kurulum gerekli mi | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: | :------: |
| pre-elevate-service | N | Y, N | N | `pre-elevate-service=Y` |

### disable-floating-window

Android hizmeti başlatıldığında, sistemin RustDesk hizmetini sonlandırmasını önlemeye yardımcı olan yüzen bir pencere görüntüler.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `disable-floating-window=Y` |

### floating-window-size

Android hizmeti başlatıldığında, sistemin RustDesk hizmetini sonlandırmasını önlemeye yardımcı olan yüzen bir pencere görüntüler. Boyut 120'den küçük olduğunda yüzen pencerenin tıklanması zorlaşır. Çok küçük bir boyut, bazı cihazlarda arka plan hizmetinin açık kalmasını sağlayamayabilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| [32, 320] | 120 | `floating-window-size=120` |

### floating-window-untouchable

Varsayılan olarak, yüzen pencereye tıklamak bir menü açar. 'Dokunulmaz' olarak ayarlandıktan sonra tıklama veya kaydırma hareketleri yüzen pencereden geçer ve alttaki pencereye iletilir. 'Dokunulmaz' olarak ayarlandıktan sonra yüzen pencerenin konumu değiştirilemez ve sistem yüzen pencereyi otomatik olarak yarı saydam yapabilir. Ancak bu özellik, GitHub uygulaması gibi az sayıda uygulamada çalışmayabilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `floating-window-untouchable=Y` |

### floating-window-transparency

Android yüzen pencerelerin saydamlığı ayarlanabilir. Yüzen pencereyi etkinleştirmek ancak gizlemek istiyorsanız, saydamlığı 0 olarak ayarlayabilirsiniz; tıklama olaylarının pencereden geçmesini sağlamak için yüzen pencere otomatik olarak 'dokunulmaz' durumuna getirilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| [0, 10] | 10 | `floating-window-transparency=5` |

### floating-window-svg

Android yüzen pencere için bir simge ayarlanmadıysa, varsayılan olarak RustDesk simgesi görüntülenir.
Ayarlarken, lütfen SVG'nin metin içeriğini tek bir satıra yazın ve [SVG destek sınırlamaları](https://bigbadaboom.github.io/androidsvg/index.html) konusuna dikkat edin.

| Varsayılan | Örnek |
| :------: | :------: |
| RustDesk simgesi | `floating-window-svg=<?xml version="1.0" standalone="no"?><!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg t="1717559129252" class="icon" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg" p-id="4248" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32"><path d="M950.857143 512c0 242.285714-196.571429 438.857143-438.857143 438.857143S73.142857 754.285714 73.142857 512 269.714286 73.142857 512 73.142857s438.857143 196.571429 438.857143 438.857143z" fill="#1296db" p-id="4249"></path></svg>` |

### keep-screen-on

Bu, Android kontrol edilen tarafta içindir. Ekranın açık kalmasının yüzen pencereye bağlı olduğunu unutmayın.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| never, during-controlled, service-on | during-controlled | `keep-screen-on=never` |

### keep-awake-during-incoming-sessions

Gelen uzak masaüstü oturumları sırasında ekranı uyanık tutar. Bu, uygulama uzaktan bağlantılar için etkin olarak kullanılırken cihazın uykuya geçmesini önlemeye yardımcı olur.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-incoming-sessions=N` |

### keep-awake-during-outgoing-sessions

Giden uzak masaüstü oturumları sırasında ekranı uyanık tutar. Bu, uygulama uzaktan bağlantılar için etkin olarak kullanılırken cihazın uykuya geçmesini önlemeye yardımcı olur.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-outgoing-sessions=N` |

### enable-directx-capture

Bu, Windows kontrol edilen tarafta içindir. Herhangi bir sorunla karşılaşmıyorsanız, doğrudan GDI yerine ekran görüntüleri için DirectX kullanmayı önceliklendiren varsayılan ayarları kullanmanız önerilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | Y | `enable-directx-capture=N` |

### enable-android-software-encoding-half-scale

Bu, Android kontrol edilen tarafta içindir. Varsayılan olarak, çözünürlük 1200'den büyük olduğunda donanım kodlama orijinal çözünürlüğü kullanırken, yazılım kodlama daha yavaş olduğu için çözünürlüğün yarısını kullanır. Bu seçenek, yazılım kodlamanın çözünürlüğün yarısına ölçeklenip ölçeklenmeyeceğini ayarlamak için kullanılır.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | Y | `enable-android-software-encoding-half-scale=N` |

### allow-remote-cm-modification

Kontrol eden tarafın bağlantıları kabul etmek, izinleri değiştirmek vb. için kabul penceresine (bağlantı yönetimi penceresi) tıklamasına izin verilip verilmeyeceğini denetler.

https://github.com/rustdesk/rustdesk/issues/7425

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-remote-cm-modification=Y` |

### enable-perm-change-in-accept-window

Kullanıcıların gelen bir oturumu kabul etmeden önce kabul penceresinde (bağlantı yönetimi penceresi) izinleri değiştirip değiştiremeyeceğini denetler.

Masaüstünde bu, kabul penceresindeki (bağlantı yönetimi penceresi) tüm izinleri etkiler. Android'de şu izinleri etkiler: Dosya aktarımı, Ses yakalama ve Panoyu etkinleştirme. Ekran yakalama ve Girdi kontrolünden etkilenmez.

**Önizleme**: https://github.com/rustdesk/rustdesk/pull/14875

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | Y | `enable-perm-change-in-accept-window=Y` |

### remove-preset-password-warning

Özel istemcide önceden tanımlanmış parola varken GUI üzerindeki güvenlik uyarısının kaldırılıp kaldırılmayacağını denetler.

https://github.com/rustdesk/rustdesk-server-pro/discussions/286

https://github.com/rustdesk/rustdesk/discussions/7956

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | Y | `remove-preset-password-warning=Y` |

### hide-general-settings

Ayarlar sayfasının `General` sekmesinin gizlenip gizlenmeyeceğini denetler. Diğer `hide-*-settings` seçeneklerinin aksine, bu seçenek `Disable settings` etkin olduğunda da çalışır, çünkü `Disable settings` `General` sekmesini gizlemez.

https://github.com/rustdesk/rustdesk-server-pro/issues/1001

RustDesk 1.5.0 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `hide-general-settings=Y` |

### hide-security-settings / hide-network-settings / hide-server-settings / hide-proxy-settings / hide-websocket-settings / hide-remote-printer-settings

Bazı ayarların gizlenip gizlenmeyeceğini denetler. Lütfen `Disable settings` seçeneğinin kapalı olduğundan emin olun, aksi halde bunlar çalışmaz.

https://github.com/rustdesk/rustdesk-server-pro/issues/263

https://github.com/rustdesk/rustdesk-server-pro/issues/276

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `hide-security-settings=Y` |

### hide-account-password-login

İstemcinin hesap oturum açma iletişim penceresindeki kullanıcı adı ve parola formunu gizlemek için bu seçeneği `Y` olarak ayarlayın. Kullanıcılar yapılandırılmış herhangi bir OpenID Connect (OIDC) sağlayıcısı üzerinden oturum açabilir. Sağlayıcı mevcut değilse, iletişim penceresi bir mesaj gösterir ve kullanıcılar buradan oturum açamaz.

Bu seçenek yalnızca Flutter kullanan özel istemcilerdeki oturum açma iletişim penceresini denetler. Kullanıcıların parola ile mi oturum açabileceği yoksa OIDC kullanması mı gerektiği sunucu ayarlarıyla belirlenir. [PR #17092](https://github.com/rustdesk/rustdesk/pull/17092)

RustDesk 1.5.4 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `hide-account-password-login=Y` |

### Oturum araç çubuğunun görünürlüğü

Kontrol eden istemcide bu seçeneklerden herhangi birini `Y` olarak ayarlayarak ilgili oturum araç çubuğu girdisini gizleyin. Her seçenek varsayılan olarak `N` değerindedir ve bu, platform ve karşı taraf desteklediğinde girdiyi gösterir. Örneğin, `hide-toolbar-terminal=Y` oturum araç çubuğundaki Terminal'i gizler. Kullanıcılar oturumları ana ekrandan veya bir eş kartından başlatabilmeye devam eder.

RustDesk 1.5.4 sürümünden itibaren kullanılabilir

| Seçenek | `Y` ile gizlenen araç çubuğu girdisi |
| --- | --- |
| `hide-toolbar-os-password` | İşletim sistemi parolası. Yerel istemciler ayrıca kayıtlı bir işletim sistemi parolasının otomatik olarak girilmesini de atlar. |
| `hide-toolbar-send-clipboard-keystrokes` | Pano tuş vuruşlarını gönder (yerel pano metnini uzak cihazda yaz). |
| `hide-toolbar-view-camera` | Kamerayı görüntüle |
| `hide-toolbar-terminal` | Terminal |
| `hide-toolbar-tcp-tunneling` | TCP tünelleme |
| `hide-toolbar-switch-sides` | Taraflar arasında geçiş |
| `hide-toolbar-screenshot` | Ekran görüntüsü al |
| `hide-toolbar-voice-call` | Sesli arama. Metin sohbeti kullanılabilir kalır. |
| `hide-toolbar-display-settings` | Mobildeki bu menü içindeki klavye kontrolleri de dahil olmak üzere ekran ayarları. |
| `hide-toolbar-keyboard-settings` | Klavye ayarları |

Bir eylemi gizlemek ayrıca oturum kısayoluyla başlatılmasını da engeller. Ekran veya Klavye ayarları menüsünü gizlemek, bu gruptaki kısayolları devre dışı bırakır.

### hide-username-on-card

Kullanıcı adının cihaz listesinde gösterilip gösterilmeyeceğini denetler. Bazen kullanıcı adı çok uzun olduğunda diğer bilgileri gizler.

https://github.com/rustdesk/rustdesk-server-pro/issues/284#issuecomment-2216521407

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `hide-username-on-card=Y` |

### hide-help-cards

GUI üzerinde UAC / izin uyarılarının gösterilip gösterilmeyeceğini denetler.

https://github.com/rustdesk/rustdesk/issues/8687

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `hide-help-cards=Y` |

### display-name

Uzak cihaza bağlandığınızda açılır pencerede gösterilecek olan görüntü adınızı değiştirin. Varsayılan olarak önce oturum açan kullanıcının adı görüntülenir, aksi halde işletim sistemi kullanıcı adınız görüntülenir.

https://github.com/rustdesk/rustdesk-server-pro/issues/277

### disable-udp

Yalnızca TCP kullanılıp kullanılmayacağını denetler. Artık UDP 21116 kullanılmaz, bunun yerine TCP 21116 kullanılır.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `disable-udp=Y` |

### preset-user-name / preset-strategy-name / preset-device-group-name / preset-device-username / preset-device-name / preset-note

Cihaza kullanıcı / strateji / cihaz grubu / cihaz kullanıcı adı / cihaz adı (hostname) / not atayın. Bunu [komut satırı](/docs/tr/self-host/rustdesk-server-pro/console/#web-konsolu-aracılığıyla-cihazlara-kullanıcıstratejicihaz-grubu-atama) ile de yapabilirsiniz.

https://github.com/rustdesk/rustdesk-server-pro/discussions/304

Cihaz grubu, RustDesk istemci >=1.3.8 ve pro >= 1.5.0 sürümlerinde kullanılabilir.

preset-device-username, preset-device-name, preset-note, RustDesk istemci >=1.4.3 ve pro >= 1.6.6 sürümlerinde kullanılabilir.

### default-connect-password

`default connection password` değerini uzak cihazlara bağlantı kurmak için kullanırsınız. Bu parola, kontrol eden tarafta yapılandırılır ve kontrol edilen (yalnızca gelen) istemcide bulunan [önceden tanımlanmış parolalar](https://github.com/rustdesk/rustdesk/wiki/FAQ#how-can-we-set-up-a-client-with-a-fixed-password-for-unattended-remote-access) ile karıştırılmamalıdır.

e.g. `default-connect-password=abcd1234`

### enable-trusted-devices

Güvenilen cihazların 2FA doğrulamasını atlamasına izin verin.

https://github.com/rustdesk/rustdesk/discussions/8513#discussioncomment-10234494

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | Y | `enable-trusted-devices=N` |

### hide-tray

Sistem tepsisindeki (systray) simgeyi devre dışı bırakın.

https://github.com/rustdesk/rustdesk-server-pro/issues/332

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `hide-tray=Y` |

### hide-stop-service

Hizmet çalışırken durdurma/hizmeti değiştirme denetimlerini gizleyin. Bu seçenek özellikle özel istemciler için, kullanıcıların arayüzden (masaüstü ayarları, tepsı menüsü, Android sunucu sayfası ve Android yüzen pencere menüsü) hizmeti durdurmasını engellemek içindir.

Hizmet durdurulduğunda, başlatma/etkinleştirme girdisi görünür kalır.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `hide-stop-service=Y` |

### one-way-clipboard-redirection

Kontrol edilen taraftan kontrol eden tarafa pano senkronizasyonunu devre dışı bırakır, RustDesk istemci >=1.3.1 sürümünde kullanılabilir (kontrol edilen taraf).

https://github.com/rustdesk/rustdesk/discussions/7837

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `one-way-clipboard-redirection=Y` |

### one-way-file-transfer

Kontrol edilen taraftan kontrol eden tarafa dosya aktarımını devre dışı bırakır, RustDesk istemci >=1.3.1 sürümünde kullanılabilir (kontrol edilen taraf).

https://github.com/rustdesk/rustdesk/discussions/7837

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `one-way-file-transfer=Y` |


### sync-init-clipboard

Bağlantı kurulurken ilk panonun senkronize edilip edilmeyeceği (yalnızca kontrol eden taraftan kontrol edilen tarafa), RustDesk istemci >=1.3.1 sürümünde kullanılabilir (kontrol eden taraf).

https://github.com/rustdesk/rustdesk/discussions/9010

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `sync-init-clipboard=Y` |

### allow-logon-screen-password

[Yalnızca tıklama onaylama modu](/docs/tr/self-host/client-configuration/advanced-settings/#approve-mode) kullanılırken oturum açma ekranında parola girişine izin verilip verilmeyeceği, RustDesk istemci >=1.3.1 sürümünde kullanılabilir (kontrol edilen taraf).

Etkinleştirildiğinde, mevcut oturum oturum açma veya kilit ekranı durumunda olsa bile kalıcı parolaya da izin verilir. Bu, Tıklama, Parola ve İkisi birlikte onaylama modları için geçerlidir. RustDesk istemci >=1.4.7 (kontrol edilen taraf).

https://github.com/rustdesk/rustdesk/discussions/9269

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-logon-screen-password=Y` |

### allow-https-21114

Genellikle HTTPS 443 bağlantı noktasını kullanır. API sunucusunun bağlantı noktası yanlışlıkla 21114 olarak ayarlandığında, RustDesk istemci varsayılan olarak 21114 bağlantı noktası ayarını kaldırır. Bu seçeneği Y olarak ayarlamak, 21114'ün HTTPS bağlantı noktası olarak kullanılmasına izin verir. RustDesk istemci >=1.3.9 sürümünde kullanılabilir.

https://github.com/rustdesk/rustdesk-server-pro/discussions/570

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-https-21114=Y` |

### allow-d3d-render

D3D işleme, yüksek FPS sağlar ve cpu kullanımını azaltır, ancak bazı cihazlarda uzak kontrol ekranı siyah olabilir. RustDesk istemci >=1.3.9 sürümünde, yalnızca Windows'ta kullanılabilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-d3d-render=Y` |

### allow-hostname-as-id

[Ana bilgisayar adını kimlik olarak kullan](https://github.com/rustdesk/rustdesk-server-pro/discussions/483), ana bilgisayar adındaki boşluklar '-' ile değiştirilir. Bu %100 garanti edilmez ve yalnızca RustDesk istemcisi ilk kez çalıştırıldığında (yani yeni yüklenen bir istemcide) gerçekleşir; bir çakışma oluşursa rastgele bir kimlik atanır.

RustDesk istemci sürümü 1.4.0 ve sonrasında kullanılabilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-hostname-as-id=Y` |

### allow-websocket

Sunucu ile istemci arasında bağlanmak için WebSocket protokolü kullanın. Yalnızca RustDesk istemci >=1.4.0 ve Pro sunucu >= 1.5.7 sürümlerinde kullanılabilir. WebSocket'in yalnızca aktarma bağlantısını desteklediğini unutmayın.

WebSocket'in çalışması için ters vekil sunucunuzu doğru şekilde yapılandırmanız gerekir, [Güvenli WebSocket yapılandırması](/docs/tr/self-host/rustdesk-server-pro/faq/#8-tüm-platformlar-için-güvenli-iletişimi-etkinleştirmek-üzere-kimlik-sunucusu-ve-aktarma-sunucusuna-websocket-secure-wss-desteği-ekleyin)

**Konum**

**Masaüstü** Ayarlar → Ağ → Websocket kullan
**Mobil** Ayarlar → Websocket kullan

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-websocket=Y` |

### allow-numeric-one-time-password

Bu seçenek, yalnızca rakamlardan oluşan tek kullanımlık parolaların kullanımını etkinleştirir veya devre dışı bırakır.
Yalnızca RustDesk istemci >=1.4.1 ve Pro sunucu >= 1.5.9 sürümlerinde kullanılabilir.

**Tartışma**: https://github.com/rustdesk/rustdesk-server-pro/discussions/685

**Önizleme**: https://github.com/rustdesk/rustdesk/pull/11846

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-numeric-one-time-password=Y` |

### register-device

Cihazı kaydetmeyin, Web Konsolu'ndaki cihazlar sayfasında onu göremezsiniz.

**Yalnızca Pro sunucu >= 1.6.0 sürümünde kullanılabilir ve [custom2 lisansı](https://rustdesk.com/pricing#custom2) ile eşzamanlı bağlantı sayısı >= 2 gerektirir.**

`register-device=N` ise, aşağıdakiler bu cihaz için çalışmayacaktır.
- Oturum açma
- `--assign` komutu
- `preset-address-book-name`, `preset-address-book-tag`, `preset-address-book-alias`, `preset-address-book-note` `preset-user-name`, `preset-strategy-name`, `preset-device-group-name`, `preset-device-username`, `preset-device-name`, `preset-note`
- Denetim Kayıtları
- Strateji

**Tartışma**: https://github.com/rustdesk/rustdesk-server-pro/discussions/672 ve https://github.com/rustdesk/rustdesk-server-pro/discussions/182

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | Y | `register-device=N` |

### main-window-always-on-top

Ana pencereyi her zaman en üstte tutar.

**Tartışma**: https://github.com/rustdesk/rustdesk-server-pro/issues/761

Yalnızca RustDesk istemci 1.4.2 sürümünde kullanılabilir.

| Kurulum gerekli mi? | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `main-window-always-on-top=N` |

### relay-server

https://github.com/rustdesk/rustdesk-server-pro/issues/776#issuecomment-3306524913

### disable-discovery-panel

RustDesk istemcideki `Discovered` panelini devre dışı bırakır (`Favorites` panelinin yanında).

| Seçenek | Kurulum gerekli mi | Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: | :------: | :------: |
| disable-discovery-panel | N | Y, N | N | `disable-discovery-panel=Y` |

### touch-mode

Uzak kontrol oturumları sırasında dokunmatik mod mu yoksa fare modu mu kullanılacağını denetler.

#### Sürüm Davranış Farklılıkları

##### RustDesk (Kontrol Eden Taraf) < 1.4.3

İlk bağlantıdan sonra bu seçenek, her eş için "dokunmatik modu" ayarlar. Ardından, her bir eşin bireysel ayarları dokunmatik mod mu yoksa fare modu mu kullanılacağını belirler.

**Konum**

1. **Masaüstü**
2. **Mobil** Ayarlar → Görüntü ayarları → Diğer varsayılan seçenekler → Dokunmatik mod

##### RustDesk (Kontrol Eden Taraf) >= 1.4.3

Bu seçenek, tüm eş cihazların dokunmatik mod mu yoksa fare modu mu kullanacağını tek biçimli olarak denetler ve bireysel cihaz ayarlarını geçersiz kılar.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `touch-mode=Y` |

### show-virtual-mouse

https://github.com/rustdesk/rustdesk/pull/12911

Mobil -> masaüstü durumunda sanal farenin görüntülenmesini denetler.

**Konum**

1. **Masaüstü**
2. **Mobil** Uzak oturum -> alt gezinme çubuğu -> hareket yardımcısı

RustDesk 1.4.3 sürümünden itibaren kullanılabilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-mouse=Y` |

**Not**: Bu seçeneğin **Varsayılan ayarlar** içinde değil de **Geçersiz kılma ayarları** içinde yapılandırılması gerekir.

### show-virtual-joystick

https://github.com/rustdesk/rustdesk/pull/12911

Mobil -> masaüstü durumunda sanal joysticks'in görüntülenmesini denetler.

Bu seçenek, **show-virtual-mouse** seçeneğinin etkin olmasını gerektirir.

**Konum**

1. **Masaüstü**
2. **Mobil** Uzak oturum -> alt gezinme çubuğu -> hareket yardımcısı

RustDesk 1.4.3 sürümünden itibaren kullanılabilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-joystick=Y` |

**Not**: Bu seçeneğin **Varsayılan ayarlar** içinde değil de **Geçersiz kılma ayarları** içinde yapılandırılması gerekir.

### allow-insecure-tls-fallback

Varsayılan olarak RustDesk, TLS kullanan protokoller için sunucu sertifikasını doğrular.

Bu seçenek etkinleştirildiğinde, RustDesk doğrulama adımını atlamaya dönecek ve doğrulama başarısız olması durumunda işlemeye devam edecektir.

**Konum**

**Masaüstü** Ayarlar → Ağ → Güvensiz TLS geri dönüşüne izin ver
**Mobil** Ayarlar → Güvensiz TLS geri dönüşüne izin ver

RustDesk 1.4.4 sürümünden itibaren kullanılabilir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-insecure-tls-fallback=Y` |

### allow-ask-for-note

Bir bağlantı sona erdiğinde kontrol eden taraftan bir not girmesini isteyin.

Bu seçeneği istemci arayüzünden etkinleştirir ve henüz oturum açmadıysanız, RustDesk önce oturum açmanızı ister.

**Konum**

1. **Masaüstü** Ayarlar → Diğer → Bağlantı sonunda not iste
2. **Mobil** Ayarlar → Bağlantı sonunda not isteme

RustDesk 1.4.4 sürümünden itibaren kullanılabilir.

**Tartışma**: https://github.com/rustdesk/rustdesk/discussions/14606

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-ask-for-note=Y` |

### disable-change-permanent-password

Kalıcı parolanın değiştirilebilme özelliğini devre dışı bırakır. Etkinleştirildiğinde, kullanıcılar arayüz veya komut satırı üzerinden kalıcı parolayı ayarlayamaz veya değiştiremez.

RustDesk 1.4.5 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-permanent-password=Y` |

### disable-change-id

Cihaz kimliğinin değiştirilebilme özelliğini devre dışı bırakır. Etkinleştirildiğinde, kullanıcılar kimliği arayüz veya komut satırı üzerinden değiştiremez.

RustDesk 1.4.5 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-id=Y` |

### disable-unlock-pin

Ayarların kilidini açmak için PIN kullanımını devre dışı bırakır. Etkinleştirildiğinde, bir PIN ayarlanmış olsa bile kullanıcılar ayarların kilidini açmak için sistem yöneticisi ayrıcalıklarını kullanmalıdır.

RustDesk 1.4.5 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `disable-unlock-pin=Y` |

### allow-command-line-settings-when-settings-disabled

Özel istemcide `Disable settings` etkinleştirildiğinde komut satırı ayarları üzerinden yapılandırmaya izin verir. Y olarak ayarlandığında, yalnızca arayüz ayarları devre dışı bırakılır; ancak istemciyi yapılandırmak için komut satırı ayarları kullanılmaya devam edilebilir.

RustDesk 1.4.7 sürümünden itibaren kullanılabilir

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Y, N | N | `allow-command-line-settings-when-settings-disabled=Y` |

### quit-button-text

Yalnızca gelen bağlantıları destekleyen masaüstü istemcilerinde ana penceredeki Çıkış düğmesi metnini özelleştirir.

Seçenek ayarlanmamışsa, boşsa veya yalnızca boşluk karakteri içeriyorsa mevcut yerelleştirilmiş Çıkış etiketi kullanılır. Özel metin çeviri olmadan görüntülenir.

| Değerler | Varsayılan | Örnek |
| :------: | :------: | :------: |
| Metin | Boş (yerelleştirilmiş Çıkış etiketi) | `quit-button-text=Close` |
