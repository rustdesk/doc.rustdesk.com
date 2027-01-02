---
title: "Strateji"
weight: 200
description: "RustDesk Server Pro'daki Stratejileri kullanarak cihazlar, kullanıcılar ve cihaz grupları boyunca istemci güvenliği ve ayar politikalarını toplu olarak uygulayın."
keywords: ["RustDesk Server Pro", "strateji", "istemci ayarları", "merkezi yönetim"]
---

Stratejileri kullanarak istemci politikası ve güvenlik ayarı değişikliklerini birden fazla RustDesk cihazına aynı anda uygulayın.

Strateji, RustDesk yöneticilerinin istemci ayarları sayfalarındaki güvenlik seçeneklerini toplu olarak güncellemesine yarayan bir araçtır. Yöneticiler farklı stratejiler oluşturabilir ve bunları farklı cihazlara uygulayabilir.

## RustDesk Server Pro'da Strateji Nedir?

Strateji, RustDesk Server Pro'da istemci ayarları için toplu politika katmanıdır. Birçok cihazda veya kullanıcıda güvenlik veya davranış ayarlarını her bir istemciyi tek tek değiştirmeden standart hale getirmek istediğinizde kullanın.

## Strateji hakkında kısa bilgiler

- Stratejiler, toplu istemci yapılandırma yönetimi içindir
- Bir cihaz aynı anda yalnızca bir geçerli strateji tarafından yönetilebilir
- Cihaz stratejisi en yüksek önceliğe sahiptir
- Kullanıcı stratejisi, cihaz grubu stratejisini geçersiz kılar
- Bir strateji devre dışı bırakılırsa, ona atanmış cihazlar artık bu strateji tarafından yönetilmez

## Hangi strateji ataması önceliklidir?

| Strateji türü | Öncelik |
| --- | --- |
| Cihaz Stratejisi | En Yüksek |
| Kullanıcı Stratejisi | Orta |
| Cihaz Grubu Stratejisi | En Düşük |

## Strateji Oluşturma

`+` düğmesine tıklayarak yeni bir strateji oluşturabilir ve üzerine gelip menüyü tıklayarak strateji üzerinde çeşitli işlemler gerçekleştirebilirsiniz.

Açılır menüde stratejiyi `Enable` veya `Disable`, `Rename`, `Duplicate` veya `Delete` seçenekleriniz vardır. Ayrıca, bu stratejiye uygulanan cihazları değiştirmek için `Edit Devices` düğmesini tıklayabilir veya bu stratejiye uygulanan kullanıcıları değiştirmek için `Edit Users` düğmesini tıklayabilirsiniz.

Strateji menüsünün sağ tarafında, strateji önceliği dikkate alınarak stratejiye fiilen uygulanan cihaz sayısını görebilirsiniz.

![](/docs/en/self-host/rustdesk-server-pro/strategy/images/strategy_menu.png)

## Cihaz Stratejisi, Kullanıcı Stratejisi ve Cihaz Grubu Stratejisi

Stratejiler aşağıdaki öncelik sırasına göre uygulanır:
1. Cihaz Stratejisi (En yüksek öncelik)
2. Kullanıcı Stratejisi
3. Cihaz Grubu Stratejisi (En düşük öncelik)

Her cihaz aynı anda yalnızca bir strateji tarafından yönetilebilir. Öncelik sistemi şu şekilde çalışır:
- Cihaz stratejileri, hem kullanıcı stratejilerine hem de cihaz grubu stratejilerine öncelik verir
- Kullanıcı stratejileri, cihaz grubu stratejilerine öncelik verir
- Cihaz grubu stratejileri, cihaz grubunda cihaz stratejisi veya kullanıcı stratejisi atanmamış olan tüm cihazlara uygulanır


## Cihazları Düzenleme

`Edit Devices` menüsünü tıkladığınızda, tüm cihazları gösteren bir düzenleme iletişim penceresi açılır. Onay kutularının seçim durumunu değiştirebilir ve ardından `Save` düğmesini tıklayarak geçerli sayfada yapılan cihaz değişikliklerini uygulayabilirsiniz. Diğer sayfalardaki cihazları değiştirmeniz gerekiyorsa lütfen bu sayfalara gidin. Ayrıca sağ üst köşedeki açılır menüyu kullanarak cihazları filtreleyebilirsiniz.

Strateji sütunu biçimi: cihaz stratejisi/kullanıcı stratejisi/cihaz grubu stratejisi veya varsayılan strateji için "-" şeklindedir.

İşte "demo1" menüsünde `Edit Devices` tıklandığında ortaya çıkan iletişim penceresinden bir örnek. Bu örnekte, "1981241962" cihazı "demo3" stratejisine uygulanmıştır; "1279471875" cihazı "demo2" stratejisine uygulanmıştır; "a123456" cihazı "demo1" stratejisine uygulanmıştır; "1227624460" cihazı varsayılan stratejiye uygulanmıştır.
.

![](/docs/en/self-host/rustdesk-server-pro/strategy/images/edit_devices.png)

## Kullanıcıları Düzenleme

`Edit Users` menüsünü tıkladığınızda, tüm kullanıcıları gösteren bir düzenleme iletişim penceresi açılır. Onay kutularının seçim durumunu değiştirebilir ve ardından `Save` düğmesini tıklayarak geçerli sayfada yapılan kullanıcı değişikliklerini uygulayabilirsiniz. Diğer sayfalardaki kullanıcıları değiştirmeniz gerekiyorsa lütfen bu sayfalara gidin. Ayrıca sağ üst köşedeki açılır menüyu kullanarak kullanıcıları filtreleyebilirsiniz.

İşte "demo2" menüsünde `Edit Users` tıklandığında ortaya çıkan iletişim penceresinden bir örnek. Bu örnekte, "admin" kullanıcısı "default" stratejisine uygulanmıştır; "user1" kullanıcısı "demo2" stratejisine uygulanmıştır; "user2" kullanıcısı "demo3" stratejisine uygulanmıştır.

![](/docs/en/self-host/rustdesk-server-pro/strategy/images/edit_users.png)

## Cihaz Gruplarını Düzenleme

`Edit Device Group` menüsünü tıkladığınızda, tüm cihaz gruplarını gösteren bir düzenleme iletişim penceresi açılır. Onay kutularının seçim durumunu değiştirebilir ve ardından `Save` düğmesini tıklayarak geçerli sayfada yapılan cihaz grubu değişikliklerini uygulayabilirsiniz. Diğer sayfalardaki cihaz gruplarını değiştirmeniz gerekiyorsa lütfen bu sayfalara gidin. Ayrıca sağ üst köşedeki açılır menüyu kullanarak cihaz gruplarını filtreleyebilirsiniz.

İşte "demo1" menüsünde `Edit Device Group` tıklandığında ortaya çıkan iletişim penceresinden bir örnek. Bu örnekte, "device_group1" cihaz grubu "demo1" stratejisine uygulanmıştır; "group2" cihaz grubu "demo2" stratejisine uygulanmıştır; "group3" cihaz grubu "default" stratejisine uygulanmıştır.

![](/docs/en/self-host/rustdesk-server-pro/strategy/images/edit_device_groups.png)

## Strateji Senkronizasyonu

Her cihaz yalnızca bir strateji tarafından yönetilebilir ve bu strateji devre dışı bırakılırsa cihaz hiçbir strateji tarafından yönetilmez. Stratejiler senkronize edilirken RustDesk, senkronizasyonun gerekli olup olmadığını belirlemek için yerel ve sunucu stratejisi zaman damgalarını kaydeder. Yani strateji senkronizasyonu tamamlandıktan sonra:

* Kullanıcı bazı seçenekleri değiştirirse, istemci kullanıcının seçeneklerini kullanır.
* Yönetici strateji içeriğini değiştirirse, istemci seçenekleri senkronize edilir.
* Yönetici cihazın ait olduğu stratejiyi değiştirirse, istemci seçenekleri senkronize edilir.

## Stratejileri Düzenleme

Stratejinin altında `Edit` düğmesine tıklayın, değişiklikleri yapın ve `Submit` düğmesine tıklayın. Strateji 30 saniye içinde cihazlara eşitlenecektir.
