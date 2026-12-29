---
title: "Kontrol rolü"
weight: 18
description: "RustDesk Server Pro'da Kontrol Rollersini yapılandırarak uzak operatörlerin bir bağlantı kurulduktan sonra neler yapabileceğini tanımlayın. Kontrol Rollersini Erişim Denetimi ve Strateji ile karşılaştırın."
keywords: ["RustDesk Server Pro", "kontrol rolü", "izinler", "uzaktan erişim"]
---

RustDesk Server Pro'da bir kullanıcının uzak oturum sırasında yapmasına izin verilenleri tanımlamak için Kontrol Rollersini kullanın.

Kontrol Rolü, farklı kullanıcılar için uzak kontrol izinlerini yapılandırmanıza olanak tanır. Bir kullanıcı başka bir cihazı uzaktan kontrol ettiğinde, Kontrol Rolü, bağlantı kurulduktan sonra kontrol eden kullanıcının hangi işlemleri yapmasına izin verileceğini tanımlar.

## Bir Kontrol Rolü ne zaman kullanılmalıdır?

Bir operatörün uzak bir cihaza bağlandıktan sonra neler yapabileceğini kısıtlamak istiyorsanız bir Kontrol Rolü kullanın. Operatörün dosya aktarımı yapması, panoyu kullanması, bir terminal açması, uzak cihazı yeniden başlatması veya uzak yapılandırmayı değiştirmesi gibi kararlar için doğru özelliktir.

## Kontrol Rolü hakkında kısa bilgiler

- Kontrol Rolleri, bir bağlantı kurulduktan sonraki oturum içi eylemleri etkiler
- Bağlantının ilk aşamada olup olacağına karar vermezler
- Her kullanıcının yalnızca bir Kontrol Rolü olabilir
- Kontrol Rolü izinleri, kontrol edilen cihazdaki yerel izin ayarlarını geçersiz kılabilir
- Yerleşik `Not Logged` ve `Default` rolleri, atanmış özel bir rolü olmayan kullanıcıları kapsar

{{% notice note %}}
**Kontrol Rolü ile Erişim Denetimi ile Strateji karşılaştırması**

- **Kontrol Rolü**: Kontrol eden kullanıcının bir bağlantı kurulduktan sonra hangi işlemleri yapmasına izin verildiğini belirler.
- **Erişim Denetimi**: Kontrol eden ve kontrol edilen cihazlar arasında bir bağlantı kurulup kurulamayacağını belirler.
- **Strateji**: Kontrol edilen cihazdaki ayarları değiştirir.
{{% /notice %}}

## Gereksinimler

- Kontrol edilen cihaz: RustDesk **1.4.5** veya üzeri (Android kontrol edilen cihazlar henüz desteklenmiyor)
- Kontrol eden cihaz: Sürüm gereksinimi yoktur

### Gizlilik Kipi

**Gizlilik Kipi** izni, RustDesk Server Pro **1.8.7** veya üzeri ve kontrol edilen cihazda RustDesk **1.4.7** veya üzeri sürüm gerektirir. Daha eski kontrol edilen istemciler bu izni yok sayar.

## İzin Hesaplaması

### İzinler Nasıl Çalışır

Kısacası: Kontrol izinleri yerel ayarlar önceliklidir.

İzin ayarlarının iki kaynağı vardır:

- **Kontrol edilen taraftaki Yerel Ayarlar**: Kontrol edilen cihazın ayarları (Ayarlar → Güvenlik → İzinler)
- **Kontrol İzni**: Kontrol eden kullanıcının Kontrol Rolü izinleri (web konsolunda yapılandırılır)

Her izin üç durumdan birine sahiptir:

- **İstemci Ayarlarını Kullan**: Geçersiz kılmaz, kontrol edilen cihazın yerel ayarını kullanır
- **Etkinleştir**: Bu izni açıkça etkinleştirir (yerel ayarı geçersiz kılar)
- **Devre Dışı Bırak**: Bu izni açıkça devre dışı bırakır (yerel ayarı geçersiz kılar)

İzinler oturum düzeyinde hesaplanır:

| Kontrol İzni | Yerel Ayarlar | Sonuç |
|---|---|---|
| Etkinleştir | Etkinleştir | Etkinleştir |
| Etkinleştir | Devre Dışı Bırak | **Etkinleştir** |
| Devre Dışı Bırak | Etkinleştir | **Devre Dışı Bırak** |
| Devre Dışı Bırak | Devre Dışı Bırak | Devre Dışı Bırak |
| İstemci Ayarlarını Kullan | Etkinleştir | Etkinleştir |
| İstemci Ayarlarını Kullan | Devre Dışı Bırak | Devre Dışı Bırak |

**Özel durum: Uzak Yapılandırma Değiştirme**

Birden fazla kontrol eden kullanıcı aynı cihaza bağlandığında, "Uzak Yapılandırma Değiştirme" izni tüm bağlantılar üzerinden hesaplanır:

| Tüm Bağlantıların Kontrol İzni | Sonuç |
|---|---|
| Herhangi Biri Devre Dışı Bırak | **Devre Dışı Bırak** |
| Devre Dışı Bırakmayan, Herhangi Biri Etkinleştir | **Etkinleştir** |
| Tümü İstemci Ayarlarını Kullan | Yerel ayarı kullan |

### Hangi Rolün Uygulanacağı

Her kullanıcıya yalnızca bir Kontrol Rolü atanabilir. İki yerleşik rol vardır:

| Rol | Açıklama |
|------|-------------|
| **Oturum Açılmamış** | Oturum açmamış kontrol eden kullanıcılar içindir. Kullanıcılara atanamaz. |
| **Varsayılan** | Oturum açmış, atanmış bir Kontrol Rolü olmayan veya açıkça Varsayılan rolüne atanmış kontrol eden kullanıcılar içindir. |

Uygulanan Kontrol Rolü, kontrol eden kullanıcının oturum açma durumuna ve rol atamasına bağlıdır:

| Kontrol Eden Kullanıcı Durumu | Atanmış Rol | Hangi Rol / Rol Durumu | Uygulanan Kontrol Rolü |
|---|---|---|---|
| Oturum açılmamış | - | Oturum Açılmamış / Etkin | Oturum Açılmamış |
| Oturum açılmamış | - | Oturum Açılmamış / Devre Dışı | - |
| Oturum açılmış | Atanmış role sahip | Atanmış rol / Etkin | Atanmış rol |
| Oturum açılmış | Atanmış role sahip | Atanmış rol / Devre Dışı | - |
| Oturum açılmış | Atanmış role sahip değil | Varsayılan / Etkin | Varsayılan |
| Oturum açılmış | Atanmış role sahip değil | Varsayılan / Devre Dışı | - |

## Kullanılabilir İzinler

13 kontrol edilebilir izin, kontrol edilen cihazın Ayarlar → Güvenlik → İzinler bölümündeki izinlere karşılık gelir:

- Klavye/Fare
- Uzak Yazıcı
- Pano
- Dosya Aktarımı
- Ses
- Kamera
- Terminal
- TCP Tüneli
- Uzak Yeniden Başlatma
- Oturum Kaydı
- Kullanıcı Girdisini Engelleme
- Uzak Yapılandırma Değiştirme
- Gizlilik Kipi

## Konsol İşlemleri

### Rol Oluşturma

1. **Kontrol Rolleri** sayfasına gidin ve **Oluştur** düğmesini tıklayın
2. Rol için bir **Ad** girin
3. Verilecek **İzinleri** seçin

![](/docs/en/self-host/rustdesk-server-pro/control-role/images/control-role-create-name.png)
![](/docs/en/self-host/rustdesk-server-pro/control-role/images/control-role-create-permission.png)

### Rol Atama

Kullanıcılara Kontrol Rolü atamak için iki yöntem vardır:

1. **Kullanıcılar sayfası** → Bir kullanıcının **Düzenle** düğmesini tıklayın → **Kontrol Rolü** alanında bir rol seçin
2. **Kontrol Rolleri sayfası** → **kullanıcı sayısını** veya **Kullanıcı Ata** seçeneğini tıklayın → Rollere kullanıcı ekleyin veya kaldırın

![](/docs/en/self-host/rustdesk-server-pro/control-role/images/control-role-assign-user-page.png)
![](/docs/en/self-host/rustdesk-server-pro/control-role/images/control-role-assign-role-page.png)

{{% notice note %}}
"Oturum Açılmadı" rolü kullanıcılara atanamaz (yalnızca oturum açılmamış bağlantılar için geçerlidir).
{{% /notice %}}
