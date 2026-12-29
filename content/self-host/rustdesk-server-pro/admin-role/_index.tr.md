---
title: "Yönetici rolü"
weight: 17
description: "RustDesk Server Pro'da kullanıcılar, cihazlar, stratejiler, kontrol rolleri ve diğer konsol kaynakları arasında kapsamlı yönetim izinlerini devretmek için Yönetici Rolleri'ni kullanın."
keywords: ["RustDesk Server Pro", "yönetici rolü", "yetkilendirme", "kullanıcı yönetimi"]
---

RustDesk Server Pro'da tam yönetici ayrıcalıkları vermeden kısmi yönetim erişimi devretmeniz gerekiyorsa Yönetici Rolleri'ni kullanın.

Yönetici Rolü, yöneticilerin kısmi yönetim izinlerini yönetici olmayan kullanıcılara devretmesini sağlar. Farklı kapsamlar içindeki küresel kaynaklar (stratejiler, kontrol rolleri ve özel istemciler gibi) ile kullanıcılar ve cihazlar için izinler tanımlayabilirsiniz.

Bir Yönetici Rolü bir kullanıcıya atandığında, kullanıcı web konsolunda kendisine verilen izinlere göre ilgili sayfaları ve menüleri görür.

## Bir Yönetici Rolü ne zaman kullanılmalıdır?

Tam yönetici olmadan RustDesk ortamınızın bir bölümünü yönetmesi gereken biri varsa bir Yönetici Rolü kullanın. Bu model; yardım masası liderleri, bölgesel BT ekipleri, cihaz sahipleri veya yalnızca filoenvanterinin bir bölümünü yönetmesi gereken grup kapsamlı operatörler için doğru modeldir.

## Yönetici Rolü hakkında kısa bilgiler

- Yönetici Rolleri, konsol yönetim izinlerini devreder
- Tam yönetici hesaplarının yerini almazlar
- Bir kullanıcı aynı anda birden fazla Yönetici Rolüne sahip olabilir
- Etkin izin kümesi, atanan tüm Yönetici Rolleri'nin birleşimidir
- Yönetimin seçili gruplarla sınırlı kalması gerekiyorsa Grup Kapsamlı roller doğru seçenektir

## Yöneticiler ve Yönetici Rolleri

- Yalnızca yöneticiler Yönetici Rolleri'nü düzenleyebilir ve kullanıcıya Yönetici Rolü atayabilir.
- Yöneticiler Yönetici Rolleri ile kısıtlanmaz; ancak yöneticilere de Yönetici Rolü atanabilir.
- Yönetici olmayan kullanıcılar, küresel Kullanıcı İzinleri verilse bile yönetici hesaplarını düzenleyemez.

## Rol Türleri

Yönetici Rolleri üç türde gelir; her birinin kapsamı ve kullanılabilir izinleri farklıdır.

| Tür | Açıklama |
|------|-------------|
| **Küresel** | Tüm ekipteki tüm kaynakları yönetebilir |
| **Bireysel** | Yalnızca kullanıcının kendi cihazlarını ve denetim günlüklerini yönetebilir |
| **Grup Kapsamlı** | Belirtilen gruplardaki kullanıcıları ve cihazları yönetebilir |

### Grup Kapsamlı Hakkında

| Seçilen izinler | Uygulandığı yer |
|-------|-------------|
| **Kullanıcı İzinleri** | Seçili kullanıcı grupları içindeki kullanıcılara uygulanır |
| **Cihaz İzinleri** | Şu cihazlara uygulanır: <ul><li>Seçili cihaz grupları</li><li>Seçili kullanıcı grupları içindeki kullanıcılara atanmış cihazlar</li><li>Atanmamış cihazlar (etkinleştirildiyse)</li></ul> |

İzinleri ve kapsamı daha net hale getirmek için bir Grup Kapsamlı rolda yalnızca Kullanıcı İzinleri'ni veya yalnızca Cihaz İzinleri'ni seçebilirsiniz. Örneğin yalnızca Kullanıcı İzinleri'ni seçmek, herhangi bir cihaz erişimi olmadan kullanıcıları yönetmenize olanak tanır; yalnızca Cihaz İzinleri'ni seçmek ise kapsam olarak kullanıcı gruplarını, cihaz gruplarını veya atanmamış cihazları seçerek cihazları yönetmenizi sağlar.

## İzin Kuralları

### Her Düzenleme İzni, İlgili Görüntüleme İzni de İçerir

Her düzenleme izni, otomatik olarak ilgili görüntüleme iznini de içerir. Örneğin "Cihazları Etkinleştirme/Devre Dışı Bırakma" izni, "Cihazları Görüntüleme" iznini de içerir.

### Düzenleme İzni, Atama İzni İçermez

Kaynaklar (Kullanıcı Grupları, Cihaz Grupları, Stratejiler, Kontrol Rolleri) için düzenleme izinleri yalnızca kaynakların kendilerini düzenlemeye olanak tanır; bunları kullanıcılara veya cihazlara atamaya olanak tanımaz.

Örneğin "Cihaz Gruplarını Düzenleme" izni, cihaz grupları oluşturmanıza ve değiştirmenize olanak tanır; ancak gruplara cihaz eklemek veya çıkarmak için "Cihazların Grubunu Güncelleme" izni gerekir.

### Görüntüleme İzni, Üyeleri İçermez

Kaynaklar (Kullanıcı Grupları, Cihaz Grupları, Stratejiler, Kontrol Rolleri) için görüntüleme izinleri yalnızca kaynakların kendilerini görüntülemeye olanak tanır; içindeki üyeleri görüntülemeye olanak tanımaz.

Örneğin, "Cihaz Gruplarını Görüntüle" izni cihaz gruplarının listesini görüntülemeye olanak tanır; ancak bir gruptaki cihazları görüntülemek için "Cihazları Görüntüle" iznine veya herhangi bir cihaz düzenleme iznine ihtiyacınız vardır. Cihaz izni genel ise gruptaki tüm cihazları görebilirsiniz; grup kapsamına veya bireysel kapsama sahipse yalnızca izin verilen kapsam içindeki cihazları görebilirsiniz.

{{% notice note %}}
Adres defterleri için cihazları okuma, Yönetici Rolleri ile kısıtlanmaz. İstemcide erişilebilir cihazlar eş sekmesi yalnızca konsoldaki **Ayarlar → Diğerleri → Erişilebilir cihazların alınmasını devre dışı bırak** ayarı ile kontrol edilir ve Yönetici Rolleri ile de kısıtlanmaz.
{{% /notice %}}

## Konsol İşlemleri

### Rol Oluşturma

1. **Yönetici Rolleri** sayfasına gidin ve **Oluştur**'a tıklayın
2. Rol için bir **Ad** girin
3. Bir **Tür** seçin (**Grup Kapsamlı** için ayrıca kapsamı yapılandırın)
4. Atanacak **İzinleri** seçin

![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-name.png)
![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-permission.png)

### Rol Atama

Kullanıcılara Yönetici Rolleri atamak için iki yöntem vardır:

1. **Kullanıcılar sayfası** → Bir kullanıcıda **Düzenle**'ye tıklayın → **Yönetici Rolleri** alanında rolleri seçin
2. **Yönetici Rolleri sayfası** → **kullanıcı sayısına** veya **Kullanıcı Ata**'ya tıklayın → Rolde kullanıcı ekleyin veya kaldırın

![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-user-page.png)
![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-role-page.png)

{{% notice note %}}
- Bir kullanıcıya birden fazla Yönetici Rolü atanabilir. Atanan tüm rollerin izinleri birleştirilir (tüm izinlerin birleşimi).
{{% /notice %}}

## Tek bir sunucuda birden fazla bölümü yönetme

Birden fazla bölüm, tek bir RustDesk Server Pro kurulumunu paylaşabilir. Merkezli BT bilgi işlem birimi tam yönetici erişimini korur ve günlük yönetimi her bir bölüme devreder. Aşağıdaki örnekte bir üniversitenin Kimya ve Fizik bölümleri kullanılmıştır.

### Bölümsel erişimi kurma

1. **Gruplar → Kullanıcı Grupları**'nda her bölüm için bir grup oluşturun ve personelinizi ekleyin.

   ![Chemistry, Physics, Service Partners ve Central IT grupları. Grup içi bağlantılar sütunundaki kırmızı çarpılar ayarın kapalı olduğunu gösteriyor.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-user-groups.png)

2. **Gruplar → Cihaz Grupları**'nda aynı erişim kurallarına ihtiyaç duyan her cihaz kümesi için bir grup oluşturun. Kimya'nın iki grubu var: *Kimya Ders Laboratuvarı* ve *Kimya NMR*. Fizik'in bir tane var: *Fizik Optik Laboratuvarı*.
3. **Cihazlar**'da her laboratuvar cihazını kendi cihaz grubuna atayın. Bu paylaşılan cihazlarda **Kullanıcı** alanını boş bırakın; böylece cihaz grupları kimlerin bağlanabileceğini belirler.
4. Her cihaz grubunu düzenleyin ve **Kullanıcı gruplarından bağlantılara izin ver** altında yetkili bölümü seçin. Harici bir servis ortağı için teknisyenin hesabını yalnızca destek verdiği grupta **Kullanıcılardan bağlantılara izin ver** altına ekleyin. Burada `nmr.service`, yalnızca NMR spektrometre konsolunu içeren *Kimya NMR*'ye erişebilir.

![Cihaz grubu kuralları Chemistry personeline iki kimya laboratuvarına, Physics personeline optik laboratuvarına ve nmr.service hesabına yalnızca Chemistry NMR laboratuvarına erişim veriyor.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-device-access.png)

Bu erişim denetim listeleri (ACL'ler) uzak bağlantıları yönetir. Diğer cihaz atamaları ve erişim üzerindeki etkileri için [Erişim Denetim](/docs/tr/self-host/rustdesk-server-pro/permissions/#cihaz-erişim-izinleri)'e bakın.

### Konsol yönetimini devretme

**Roller → Yönetici Rolleri**'nde her bölüm için iki adet **Grup Kapsamlı** rolü oluşturun. Her yöneticinin ihtiyaç duyduğu grupları ve izinleri seçin.

| Örnek rol | Kapsam | İzinler |
| --- | --- | --- |
| Kimya Cihaz Yöneticisi | **Cihaz Grupları** altında yalnızca *Kimya Ders Laboratuvarı* ve *Kimya NMR*'yi seçin. | **Cihazlar** altında **Görüntüle**, **Etkinleştir/Devre Dışı Bırak** ve **Bilgiyi Düzenle**'yi seçin. |
| Kimya Kullanıcı Yöneticisi | **Kullanıcı Grupları** altında yalnızca *Kimya*'yı seçin. | **Kullanıcılar** altında **Görüntüle**, **Etkinleştir/Devre Dışı Bırak** ve **E-postayı Düzenle**'yi seçin. |

Fizik için cihaz rolünün kapsamını *Fizik Optik Laboratuvarı*, kullanıcı rolünün kapsamını ise *Fizik* olarak belirleyin.

![Her bölüm için seçilen cihaz veya kullanıcı gruplarını ve izinleri gösteren dört grup kapsamlı yönetici rolü](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-admin-scopes.png)

Her rolde **Kullanıcı Ata** seçeneğini kullanarak rolü sorumlu personele verin. Bu örnekte Alex Chen, Kimya'nın cihazlarını; Robin Lee ise Kimya'nın kullanıcı hesaplarını yönetir. **Üniversite Merkez BT** hesabı **Yönetici** belirtecini korur ve tüm kurulumu yönetebilir.

![Kullanıcılar sayfasında merkezi BT yöneticisi, dört bölümün rol atamaları ve yönetici rolü olmayan NMR hizmet ortağı görünüyor.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-role-assignments.png)

## İzin Başvurusu

### Genel İzinler

| İzin | Açıklama |
|------------|-------------|
| Users-View | Tüm kullanıcıların liste bilgilerini okur. |
| Users-Create | Yönetici olmayan kullanıcıları doğrudan oluşturur. |
| Users-Invite | Kullanıcıları e-posta ile davet eder. |
| Users-Delete | Yönetici olmayan herhangi bir kullanıcıyı siler. Kullanıcıların silinebilmesi önce devre dışı bırakılması gerekir. |
| Users-Enable/Disable | Yönetici olmayan herhangi bir kullanıcıyı etkinleştirir veya devre dışı bırakır. |
| Users-Edit Email | Yönetici olmayan herhangi bir kullanıcının e-postasını değiştirir. |
| Users-Edit Password | Yönetici olmayan herhangi bir kullanıcının parolasını değiştirir. |
| Users-Edit Note | Yönetici olmayan herhangi bir kullanıcının notunu değiştirir. |
| Users-Manage 2FA | Yönetici olmayan herhangi bir kullanıcının oturum açma doğrulamasını yönetir. 2FA zorunluluğunu etkinleştirmeyi/devre dışı bırakmayı, 2FA yapılandırmasını sıfırlamayı ve e-posta oturum açma doğrulamasını devre dışı bırakmayı içerir. |
| Users-Force Logout | Yönetici olmayan herhangi bir kullanıcıyı tüm cihazlardan zorla oturumdan çıkarır. |
| Users-Update Group | Yönetici olmayan herhangi bir kullanıcının grubunu değiştirir. |
| Users-Update Strategy | Yönetici olmayan herhangi bir kullanıcının stratejisini değiştirir. |
| Users-Update Control Role | Yönetici olmayan herhangi bir kullanıcının kontrol rolünü değiştirir. |
| Devices-View | Tüm cihazların liste bilgilerini okur. |
| Devices-Enable/Disable | Herhangi bir cihazı etkinleştirir veya devre dışı bırakır. |
| Devices-Delete | Herhangi bir cihazı siler. Cihazların silinebilmesi önce devre dışı bırakılması gerekir. |
| Devices-Edit Info | Herhangi bir cihazın cihaz adını, cihaz kullanıcı adını (RustDesk kullanıcısı değil, cihazın sistem kullanıcı adını) ve notunu düzenler. |
| Devices-Assign to User | Herhangi bir cihazı herhangi bir kullanıcıya atar. |
| Cihazlar-Güncelleme Grubu | Herhangi bir cihazın grubunu değiştirin. |
| Cihazlar-Stratejiyi Güncelle | Herhangi bir cihazın stratejisini değiştirin. |
| Kullanıcı Grupları-Görüntüleme | Tüm kullanıcı gruplarının liste bilgilerini görüntüleyin. Kullanıcılar Görüntüleme izniniz varsa, grup üyelerini görüntüleyebilirsiniz. Kullanıcılar Grubu Güncelleme izniniz varsa, burada kullanıcıların gruplarını toplu olarak güncelleyebilirsiniz. |
| Kullanıcı Grupları-Düzenleme | Kullanıcı grupları oluşturun, düzenleyin ve silin; grup üyelerini güncelleme dahil değildir. |
| Cihaz Grupları-Görüntüleme | Tüm cihaz gruplarının liste bilgilerini görüntüleyin. Cihazlar Görüntüleme izniniz varsa, grup üyelerini görüntüleyebilirsiniz. Cihazlar Grubu Güncelleme izniniz varsa, burada cihazların gruplarını toplu olarak güncelleyebilirsiniz. |
| Cihaz Grupları-Düzenleme | Cihaz grupları oluşturun, düzenleyin ve silin; grup üyelerini güncelleme dahil değildir. Stratejiyi Güncelleme iznini içerir. |
| Cihaz Grupları-Stratejiyi Güncelle | Herhangi bir cihaz grubunun stratejisini değiştirin. |
| Denetim Günlükleri-Görüntüleme | Tüm günlükleri görüntüleyin. Notları düzenleyebilirsiniz. "Yalnızca yöneticiler günlere erişebilir" seçeneği etkin olsa bile. |
| Denetim Günlükleri-Düzenleme | Herhangi bir etkin bağlantıyı kesebilirsiniz. |
| Stratejiler-Görüntüleme | Herhangi bir stratejiyi görüntüleyin. Kullanıcılar Görüntüleme, Cihazlar Görüntüleme ve Cihaz Grupları Görüntüleme izinleriniz varsa, kullanıcılar, cihazlar ve cihaz grupları için stratejileri görüntüleyebilirsiniz. Kullanıcılar Stratejiyi Güncelle, Cihazlar Stratejiyi Güncelle ve Cihaz Grupları Stratejiyi Güncelle izinleriniz varsa, burada ilgili stratejileri toplu olarak güncelleyebilirsiniz. |
| Stratejiler-Düzenleme | Stratejiler oluşturun, düzenleyin ve silin; kullanıcılar, cihazlar ve cihaz grupları için stratejileri güncelleme dahil değildir. |
| Kontrol Roller-Görüntüleme | Herhangi bir kontrol rolünü görüntüleyin. Kullanıcılar Görüntüleme izniniz varsa, kullanıcılar için kontrol rollerini görüntüleyebilirsiniz. Kullanıcılar Kontrol Rolünü Güncelleme izniniz varsa, burada ilgili kontrol rollerini toplu olarak güncelleyebilirsiniz. |
| Kontrol Roller-Düzenleme | Kontrol rolleri oluşturun, düzenleyin ve silin; kullanıcılar için kontrol rollerini güncelleme dahil değildir. |
| Özel İstemciler-Görüntüleme | Özel istemcilerin listesini görüntüleyin. Derlenmiş özel istemcileri indirebilirsiniz. Özel istemcilerin ayrıntılı yapılandırmasını görüntüleyemezsiniz. |
| Özel İstemciler-Düzenleme | Özel istemciler oluşturun, düzenleyin ve silin. |

### Bireysel İzinler

| İzin | Açıklama |
|------------|-------------|
| Cihazlar-Görüntüleme | Kullanıcının cihazlarının liste bilgilerini görüntüleyin. |
| Cihazlar-Etkinleştir/Devre Dışı Bırak | Kullanıcının cihazlarını etkinleştirin veya devre dışı bırakın. |
| Cihazlar-Sil | Kullanıcının cihazlarını silin. Cihazların silinebilmesi için önce devre dışı bırakılması gerekir. |
| Cihazlar-Bilgiyi Düzenle | Kullanıcının cihazları için cihaz adını, cihaz kullanıcı adını (cihazın sistem kullanıcı adı, RustDesk kullanıcısı değil) ve notu düzenleyin. |
| Cihazlar-Stratejiyi Güncelle | Kullanıcının cihazlarının stratejisini değiştirin. |
| Denetim Günlükleri-Görüntüleme | Kişisel günlükleri görüntüleyin. Notları düzenleyebilirsiniz. "Yalnızca yöneticiler günlere erişebilir" seçeneği etkin olsa bile. |
| Denetim Günlükleri-Düzenleme | Kişisel etkin bağlantıları kesebilirsiniz. |

### Grup Kapsamlı İzinler

| İzin | Açıklama |
|------------|-------------|
| Kullanıcılar-Görüntüleme | Seçili kullanıcı gruplarındaki kullanıcıların liste bilgilerini görüntüleyin. |
| Kullanıcılar-Oluştur | Seçili kullanıcı gruplarında yönetici olmayan kullanıcılar oluşturun. |
| Kullanıcılar-Davet Et | Seçili kullanıcı gruplarında kullanıcıları e-posta ile davet edin. |
| Kullanıcılar-Sil | Seçili kullanıcı gruplarında yönetici olmayan kullanıcıları silin. Kullanıcıların silinebilmesi için önce devre dışı bırakılması gerekir. |
| Kullanıcılar-Etkinleştir/Devre Dışı Bırak | Seçili kullanıcı gruplarında yönetici olmayan kullanıcıları etkinleştirin veya devre dışı bırakın. |
| Kullanıcılar-E-postayı Düzenle | Seçili kullanıcı gruplarında yönetici olmayan kullanıcıların e-posta adresini değiştirin. |
| Kullanıcılar-Parolayı Düzenle | Seçili kullanıcı gruplarında yönetici olmayan kullanıcıların parolasını değiştirin. |
| Kullanıcılar-Notu Düzenle | Seçili kullanıcı gruplarında yönetici olmayan kullanıcıların notunu değiştirin. |
| Kullanıcılar-2FA Yönet | Seçili kullanıcı gruplarında yönetici olmayan kullanıcılar için oturum açma doğrulamasını yönetin. 2FA zorunluluğunu etkinleştirmeyi/devre dışı bırakmayı, 2FA yapılandırmasını sıfırlamayı ve e-posta oturum açma doğrulamasını devre dışı bırakmayı içerir. |
| Kullanıcılar-Zorunlu Oturum Kapatma | Seçili kullanıcı gruplarında yönetici olmayan kullanıcıları tüm cihazlardan zorla oturum kapatın. |
| Kullanıcılar-Stratejiyi Güncelle | Seçili kullanıcı gruplarında yönetici olmayan kullanıcıların stratejisini değiştirin. |
| Kullanıcılar-Kontrol Rolünü Güncelle | Seçili kullanıcı gruplarında yönetici olmayan kullanıcıların kontrol rolünü değiştirin. |
| Cihazlar-Görüntüleme | Geçerli rolün yönettiği cihazların liste bilgilerini görüntüleyin. |
| Cihazlar-Etkinleştir/Devre Dışı Bırak | Geçerli rolün yönettiği cihazları etkinleştirin veya devre dışı bırakın. |
| Cihazlar-Sil | Geçerli rolün yönettiği cihazları silin. Cihazların silinebilmesi için önce devre dışı bırakılması gerekir. |
| Cihazlar-Bilgiyi Düzenle | Geçerli rolün yönettiği cihazlar için cihaz adını, cihaz kullanıcı adını (cihazın sistem kullanıcı adı, RustDesk kullanıcısı değil) ve notu düzenleyin. |
| Cihazlar-Stratejiyi Güncelle | Geçerli rolün yönettiği cihazların stratejisini değiştirin. |
