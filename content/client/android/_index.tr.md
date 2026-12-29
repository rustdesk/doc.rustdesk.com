---
title: "Android"
description: "Uzaktan kontrol, dosya aktarımı, kimlik ve aktarma sunucusu ayarları ile ekran paylaşımı için Android'de RustDesk kullanın. Hangi izinlerin gerekli olduğunu ve Android servisinin nasıl başlatılacağını öğrenin."
keywords: ["RustDesk", "Android", "uzaktan erişim", "ekran paylaşımı"]
weight: 4
---

Uzaktan cihazları kontrol etmek, dosya aktarmak, kimlik ve aktarma sunucunuzu yapılandırmak ve bir Android telefonun ekranını veya dosya sistemini paylaşmak için bu Android kılavuzunu kullanın.

{{% notice note %}}
Ayrıca bakınız: [Android ve iOS'tan uzaktan kontrol](https://rustdesk.com/blog/rustdesk-remote-control-android-ios).
{{% /notice %}}

## Uzaktan Kontrol

Ana sayfada uzaktan cihazın kimliğini girin veya doğrulamak için geçmişten bir cihaz seçin.
Doğrulama başarılı olduktan sonra uzaktan cihazı kontrol edebilirsiniz.

| Ana Sayfa | Başarıyla bağlanıldı |
| --- | --- |
| ![](/docs/en/client/android/images/connection_home_en.jpg?width=300px) | ![](/docs/en/client/android/images/connection_en.jpg?width=300px) |

Giriş kontrolü iki mod sunar: `Mouse mode` ve `Touch mode`; alt araç çubuğundan bunlar arasında geçiş yapabilirsiniz.

| Fare ayarları | Mod seçimi |
| --- | --- |
| ![](/docs/en/client/android/images/touch_mode_icon_en.png?width=300px) | ![](/docs/en/client/android/images/touch_mode_en.jpg?width=300px) |

{{% notice note %}}
`Mouse mode` modunda, uzaktaki cihazın `Right Mouse` özelliğini bir `Two-Finger Tap` ile de tetikleyebilirsiniz.
{{% /notice %}}

## Dosya Aktarımı (Android)

> RustDesk ≥ 1.1.9 gerektirir

Ana sayfadaki cihaz listesinde cihazı seçin.

Uzun basın veya sağdaki menüye dokunarak `File Transfer` seçeneğini belirleyin.

| Ana Sayfa | Başarıyla bağlanıldı |
| --- | --- |
| ![](/docs/en/client/android/images/connection_home_file_en.jpg?width=300px) | ![](/docs/en/client/android/images/file_connection_en.jpg?width=300px) |

- Başlangıç dizini cihazın Ana dizinidir; hızlıca Ana dizine dönmek için <i class="fas fa-home"></i> öğesine tıklayabilirsiniz.
- Başlık çubuğunun altında dizin seviyeleri bulunur; ilgili klasöre hızlıca atlamak için tıklayabilirsiniz.
- Üst dizine erişmek için <i class="fas fa-arrow-up"></i> öğesine tıklayın.
- Geçerli mutlak yol ve öge istatistikleri listenin altında gösterilir.
- Sayfalar arasında geçiş yapmak için başlık çubuğunda `Local` / `Remote` öğelerine tıklayın.

### Dosyaları nasıl aktarırım?

1. Listede bir dosyaya veya klasöre **uzak basarak** hızlıca **çoklu seçim moduna** girin; böylece birden fazla öge seçebilirsiniz.
2. Dosya(ları) seçtikten sonra `Local` / `Remote` sayfası arasında geçiş yapın. Geçiş yaptıktan sonra ekranın altında `Paste here?` uyarısını göreceksiniz.
3. Görseldeki dosya yapıştır simgesine tıklayarak seçilen öge(leri) hedef dizine aktarın.

| Çoklu Seçim Modu | Dosya Yapıştırma |
| --- | --- |
| ![](/docs/en/client/android/images/file_multi_select_en.jpg?width=300px) | ![](/docs/en/client/android/images/file_copy_en.jpg?width=300px) |

## Kimlik/Aktarma Sunucusu Ayarlama

1. Alt gezinme çubuğunda `Settings` öğesine tıklayın.
2. `ID/Relay Server` düğmesine tıklayın.
3. Kimlik Sunucusu ana bilgisayar adı/IP adresini `ID Server` alanına girin. `Relay Server` ve `API Server` alanlarını boş bırakın ve herkese açık anahtarınızı (isteğe bağlı, şifreleme için gereklidir) `Key` alanına girin. Ayarlarınızı kaydetmek için **Tamam** düğmesine basın. Belirtilen sunucuya otomatik olarak geçiş yapılacaktır.

Bunu bir QR kod tarayarak da yapılandırabilirsiniz. QR kodu oluşturmak için aşağıdaki biçimi kullanın (`host` ve `key` değerlerini kendinize göre değiştirin):

```nolang
config={"host": "xxx", "key": "xxx"}
```

Ardından bir [Çevrimiçi QR Kod Oluşturucu](https://www.qr-code-generator.com/) adresine gidin ve yukarıdaki kodu yapıştırın.

Aşağıdaki görsel bir Android ekran görüntüsüdür. iOS ise lütfen ana sayfadaki sağ üst menüyü kontrol edin.

![](/docs/en/client/android/images/id_setting_en.jpg?width=300px)

## Android telefonunuzun ekranını/dosyalarını paylaşma

1.1.9 sürümünden itibaren Android istemcisine telefon ekranını paylaşma ve telefonun dosya sistemini paylaşma işlevleri eklenmiştir.

- Ekran paylaşımı için Android 6 ve üzeri gereklidir
- Telefon sisteminin dahili sesini paylaşmak için Android 10 veya üzeri gereklidir
- iOS henüz ekran paylaşımını desteklemiyor

### İzinleri isteme ve servisleri başlatma

Alt gezinme çubuğundan `Share Screen` öğesine tıklayın.

İhtiyacınıza göre çeşitli izinleri yapılandırın. RustDesk'i her başlattığınızda "Ekran Yakalama" ve "Giriş Kontrolü" izinlerini yeniden istemeniz gerekir.

![](/docs/en/client/android/images/server_off_en.jpg?width=300px)

| İzinler | Açıklama |
| --- | --- |
| Ekran Yakalama | Ekran yakalama paylaşım izninin etkinleştirilip etkinleştirilmeyeceği; başlatıldığında izleme servisi aynı anda etkinleştirilir |
| Giriş Kontrolü* | Kontrol edenin telefonun girişini kontrol etmesine izin verilip verilmeyeceği; örneğin fare ile sanal dokunmatik ekran işlemi |
| Dosya aktarımı* | Dosya aktarımı izninin etkinleştirilip etkinleştirilmeyeceği; başlatıldıktan sonra bu telefonun dosya sistemini uzaktan kontrol edebilirsiniz |
| Ses yakalama  | Telefon içindeki sistem müziğinin paylaşılıp paylaşılmayacağı (mikrofon girişi değil) |

{{% notice note %}}
Yukarıdaki * işaretleri özel izinleri belirtir. Bu izinleri almak için Android sistem ayarları sayfasına atlayarak bunları manuel olarak almanız gerekir. Ayrıntılar aşağıdadır
{{% /notice %}}

### Özel İzin İsteği - Dosya

| Android dosya izinlerini istemek otomatik olarak sistem ayarları sayfasına atlar |
| :---: |
| ![](/docs/en/client/android/images/get_file_en.jpg?width=300px) |

### Özel İzin İsteği - fare girişi
| Adım 1: "Yüklü Servisler"i bulun | Adım 2: RustDesk Input'u başlatın |
| --- | --- |
| ![](/docs/en/client/android/images/get_input1_en.jpg?width=300px) | ![](/docs/en/client/android/images/get_input2_en.jpg?width=300px) |

{{% notice note %}}
Farklı üreticilerin sistem ayarları sayfası farklılık gösterebilir; lütfen kendi sistem sayfanıza göre ayarlayın.
{{% /notice %}}

| Uzaktan fare kontrolü kısayolları | Açıklama |
| --- | --- |
| Sağ fare tuşuna tıklayın | Geri dön |
| Fare tekerleğine tıklayın | Ana sayfa |
| Fare tekerleğine uzun basma | Son açılan uygulamalar |
| Fare tekerleği kaydırma | Dikey kaydırmayı taklit eder |

### Hizmeti Başlatın

`Screen Capture` izni alındıktan sonra hizmet otomatik olarak başlatılacaktır. Ayrıca `Start Service` düğmesine tıklayarak hizmeti başlatabilirsiniz. Hizmet başlatıldıktan sonra diğer cihazlardan masaüstü kontrol isteklerini kabul edebilir.

`File Transfer` izni etkinleştirilmişse diğer cihazlardan dosya kontrol isteklerini de kabul edebilir.

Hizmet başlatıldıktan sonra bu cihaz için benzersiz bir kimlik ve rastgele bir parola otomatik olarak oluşturulur. Diğer cihazlar telefonu kimlik ve parola yoluyla kontrol edebilir ya da yeni bir istek alındığında manuel olarak onaylayabilirsiniz.

| Hizmeti başlatmadan önce | Hizmeti başlattıktan sonra |
| --- | --- |
| ![](/docs/en/client/android/images/server_off_en.jpg?width=300px) | ![](/docs/en/client/android/images/server_on_en.jpg?width=300px) |

{{% notice note %}}
1. `Start Service` tıklamak varsayılan olarak `Screen Capture` iznini etkinleştirir.
2. `Screen Capture` izni alınmadığında diğer cihazlar kontrol isteği gönderemez.
3. `Screen Capture` izni dışında diğer izinlerin değiştirilmesi yalnızca yeni bağlantıları etkiler ve kurulmuş bağlantıları etkilemez. Kurulmuş bir bağlantı için izinleri değiştirmeniz gerekiyorsa, lütfen önce mevcut bağlantıyı kapatın, izinleri değiştirin ve ardından bir kontrol isteği alın.
{{% /notice %}}

#### PC

![](/docs/en/client/android/images/android_server_pc_side_en.png?width=700px)

#### Mobil uç birim

| Hizmeti istediğiniz zaman durdurabilir veya belirtilen bağlantıyı kapatabilirsiniz | Sohbet alabilir veya başlatabilirsiniz |
| --- | --- |
| ![](/docs/en/client/android/images/server_on_en.jpg?width=300px) | ![](/docs/en/client/android/images/android_server2_en.jpg?width=300px) |
