---
title: "Denetim günlükleri"
weight: 19
description: "Bağlantı, dosya aktarımı, konsol işlemi ve alarm olaylarını gözden geçirmek için RustDesk Server Pro web konsolunda Denetim Kayıtları'nı kullanın."
keywords: ["RustDesk Server Pro", "denetim günlükleri", "oturum kayıtları", "günlük saklama"]
---

RustDesk Server Pro web konsolundaki Denetim Kayıtları, yöneticilerin uzaktan erişim etkinliklerini, dosya aktarımı etkinliklerini, idari değişiklikleri ve güvenlik alarmlarını gözden geçirmelerine yardımcı olur.

Web konsolunu açın ve ardından sol menüden **Kayıtlar**'a gidin. Kayıtlar bölümü şunları içerir:

- **Bağlantı**
- **Dosya**
- **Konsol**
- **Alarm**

## Bağlantı kayıtları

Uzaktan oturumları ve ilgili bağlantı türlerini gözden geçirmek için **Kayıtlar > Bağlantı**'ya gidin.

Bağlantı kayıtları şunları gösterir:

- **Tür**: Uzak Masaüstü, Dosya Aktarımı, Port Aktarımı, Kamera Görüntüleme, Terminal veya Oturum Açılmadı. **Oturum Açılmadı**, kimlik doğrulamanın başarılı olmadığını gösterir.
- **Kontrol Edilen Cihaz**: Hedef cihaz kimliği ve adı.
- **Kontrol Eden Taraf**: Kontrol eden taraf oturum açmışsa kontrol eden kullanıcı; ayrıca kontrol eden cihaz, cihaz adı ve IP adresi.
- **Başlangıç Zamanı**, **Bitiş Zamanı** ve **Süre**.
- **Kimlik Doğrulama**: Birincil kimlik doğrulama yöntemi, isteğe bağlı olarak 2FA bilgisiyle birlikte.
- **Not**.

![Bağlantı günlükleri](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/connection-log-page.png)

Desteklenen birincil kimlik doğrulama değerleri şunları içerir:

- Tıklama Onayı
- Tek Kullanımlık Parola
- Kalıcı Parola
- Tarafları Değiştir

Desteklenen 2FA değerleri şunlardır:

- 2FA Kodu
- Güvenilen Cihaz

### Bağlantı notları

Kontrol eden taraf, bir bağlantıya iki şekilde not ekleyebilir:

- Bir uzak oturum sırasında, uzak menüdeki **Not** eylemini kullanarak bağlantı notunu ekleyin veya güncelleyin.

![Bağlantı notu alanı](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/note-box.png)

- Bir uzak oturumun sonunda, RustDesk'in oturum sonlandığında bir not sormasını istiyorsanız kontrol eden tarafta **Ayarlar > Genel > Diğer > Bağlantı sonunda not sor** seçeneğini etkinleştirin.

![Bağlantıyı kapatırken not ekleme alanı](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/close-conn-note-box.png)

Not, **Günlükler > Bağlantı** konumundaki **Not** sütununda gösterilir. Bağlantı günlüğünü görüntüleyebilen kullanıcılar, web konsolundaki **Not** sütunundaki düzenleme düğmesini kullanarak notu güncelleyebilir.

### Çalışan bir bağlantıyı sonlandırma

Bir bağlantı hâlâ çalışıyorsa ve hesabınız bu denetim kaydını düzenleme iznine sahipse, **Eylem** sütununda **Bağlantıyı Kes** seçeneği görünür. Buna tıklayın ve işlemi onaylayarak çalışan bağlantıyı sonlandırın.

![Bağlantıyı kesme onayı](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/disconnect-confirm.png)

Bağlantı web konsolundan kesildiğinde, kontrol eden tarafta bağlantının web konsolundan kesildiğine dair bir mesaj görüntülenir.

![Bağlantının konsoldan kesildiğini bildiren ileti](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/disconnected-by-console.png)

## Dosya aktarımı günlükleri

Dosya aktarımı etkinliklerini gözden geçirmek için **Günlükler > Dosya** konumuna gidin.

![Dosya aktarım günlükleri](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/file-transfer-logs.png)

Dosya aktarımı günlükleri, hem ayrılmış **Dosya Aktarımı** oturumlarındaki hem de **Uzak Masaüstü** oturumları sırasında dosya kopyalama/yapıştırma işlemlerini içerir.

Dosya aktarımı günlükleri şunları gösterir:

- **Kontrol Edilen Cihaz**.
- **Kontrol Eden Taraf**: Mümkün olduğunda kontrol eden cihaz ve kontrol eden kullanıcı.
- **Zaman**.
- **Yön**:
  - Kontrol Edilen Cihaz -> Kontrol Eden Taraf
  - Kontrol Eden Taraf -> Kontrol Edilen Cihaz
- **Dosya**: Kontrol edilen cihazdaki yol.
- **Ayrıntı**: Tek bir dosya için dosya boyutu veya çoklu dosya aktarımları için dosya sayısı.

Çoklu dosya aktarımlarında, ayrıntı çekmecesini açmak için **Ayrıntı** sütunundaki dosya sayısını tıklayın. Aktarım, çekmecede listelenenden daha fazla dosya içeriyorsa, çekmece boyuta göre en büyük 10 dosyayı gösterir.

![Dosya aktarımı ayrıntıları](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/file-transfer-details.png)

## Alarm günlükleri

Güvenlikle ilgili olayları gözden geçirmek için **Günlükler > Alarm** konumuna gidin.

![Alarm günlükleri](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/alarm-logs.png)

Alarm günlükleri şunları gösterir:

- **Tür**.
- **Kaynak**: Oturum açma hesabı alarmları için bu, oturum açma cihazıdır. Uzak bağlantı alarmları için bu, kontrol eden taraftır.
- **Hedef**: Oturum açma hesabı alarmları için bu, oturum açma hesabıdır. Uzak bağlantı alarmları için bu, kontrol edilen cihazdır.
- **Olay Zamanı**.

Uzak bağlantı alarm türleri şunlardır:

- IP beyaz listesi dışından erişim girişimi
- 30'dan fazla ardışık erişim girişimi
- Bir dakika içinde birden fazla erişim girişimi
- Tek bir IPv6 ön ekinden çok fazla sayıda ardışık erişim girişimi
- Birden fazla başarısız Terminal (Yönetici olarak çalıştır) oturum açma girişimi (yanlış kullanıcı adı/parola)
- Birden fazla eş zamanlı Terminal (Yönetici olarak çalıştır) oturum açma girişimi
- Oturum kapsamı ihlali

Oturum açma hesabı alarm türleri şunlardır:

- 30'dan fazla ardışık oturum açma girişimi
- Bir dakika içinde birden fazla oturum açma girişimi
- Bir saat içinde birden fazla oturum açma girişimi

## Konsol işlem günlükleri

Web konsolunda gerçekleştirilen işlemleri gözden geçirmek için **Günlükler > Konsol** konumuna gidin.

![Konsol işlem günlükleri](/docs/en/self-host/rustdesk-server-pro/audit-logs/images/console-logs.png)

Konsol günlükleri şunları gösterir:

- **Tür**.
- **Kullanıcı**: İşlemi gerçekleştiren web konsolu kullanıcısı.
- **İşlem**: Belirli eylem.
- **Zaman**.
- **Ayrıntı**: İşlem için kaydedilen ek alanlar.

Türler şunları içerir:

- Grup Yönetimi
- Kullanıcı Yönetimi
- Cihaz Yönetimi
- Adres Defteri Yönetimi
- Yönetici Rolü Yönetimi
- Kontrol Rolü Yönetimi

İzlenen işlemler arasında kullanıcı oturum açma, kullanıcı ve cihaz değişiklikleri, bir cihazın bağlantısını kesme, adres defteri değişiklikleri, 2FA değişiklikleri, parola sıfırlama, yönetici/kontrol rolü değişiklikleri ve benzerleri yer alır.

## Günlük görünürlüğü ve saklama süresi

Günlük görünürlüğü, kullanıcının bir yönetici olup olmadığına, kullanıcının Denetim Günlüğü izinlerine sahip bir [Yönetici Rolü](/docs/tr/self-host/rustdesk-server-pro/admin-role/) ve **Ayarlar > Diğer** konumundaki ayara bağlıdır.

| Kullanıcı türü veya ayar | Günlük görünürlüğü |
| --- | --- |
| Yönetici | Tüm denetim günlüklerini görüntüleyebilir. |
| **Global > Denetim Günlükleri-Görüntüleme** iznine sahip Yönetici Rolü | **Yalnızca yöneticiler günlere erişebilir** etkinleştirildiğinde bile tüm denetim günlüklerini görüntüleyebilir. |
| **Individual > Denetim Günlükleri-Görüntüleme** iznine sahip Yönetici Rolü | **Yalnızca yöneticiler günlere erişebilir** etkinleştirildiğinde bile kişisel denetim günlüklerini görüntüleyebilir. Bu, normal bir yönetici olmayan kullanıcı ile aynı kişisel günlük kapsamını sağlar, ancak bu ayar tarafından engellenmez. |
| Denetim Günlüğü izni olmayan yönetici olmayan kullanıcı | **Yalnızca yöneticiler günlere erişebilir** devre dışı bırakıldığında yalnızca kişisel denetim günlüklerini görüntüleyebilir. |
| **Ayarlar > Diğer > Yalnızca yöneticiler günlere erişebilir** etkinleştirildiğinde | Denetim Günlüğü izni olmayan yönetici olmayan kullanıcılar denetim günlüklerine erişemez. |

Kişisel günlükler, kullanıcıya şu anda atanmış bir cihazın kontrol edilen veya kontrol eden cihaz olduğu bağlantı ve dosya aktarımı kayıtlarını ve kullanıcının kontrol eden olduğu kayıtları içerir. Alarm günlükleri için kişisel günlükler, kullanıcıya veya kullanıcının oturum açma hesabına atanmış cihazlara ait kayıtları içerir. Konsol işlem günlükleri için kişisel günlükler, kullanıcının operatör olduğu kayıtları içerir.

Denetim günlüklerinin ne kadar süre saklanacağını kontrol etmek için **Ayarlar > Diğer > Günlük Saklama Süresi (Gün)** seçeneğini kullanın. Tüm günlükleri süresiz olarak saklamak için `0` girin. Belirtilen günden daha eski günlükleri otomatik olarak silmek için `0` değerinden büyük bir sayı girin. Temizleme işlemi saatte bir kez çalışır.

## Denetim günlüklerini dışa aktarma

Her günlük sayfasının araç çubuğunda **CSV olarak dışa aktar** bulunur. Dışa aktarılan dosya sayfadaki mevcut filtreleri izler ve web konsolunda gösterilen aynı zaman değerlerini kullanır. Her dışa aktarma en fazla 1000 kayıt içerir; ancak tüm günlükleri partiler halinde dışa aktarmak için **Başlangıç Zamanı** filtresini kullanabilirsiniz.

Denetim günlüklerini sorgulamak için `audits.py` ile birlikte bir [API belirteci](/docs/tr/self-host/rustdesk-server-pro/console/#denetim-kayıtları-auditspy) de kullanabilirsiniz.
