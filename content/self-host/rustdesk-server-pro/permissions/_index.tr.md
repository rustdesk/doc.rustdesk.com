---
title: "Erişim denetimi"
weight: 16
description: "RustDesk Server Pro'da uzak bağlantılar için oturum açmayı zorunlu kılın ve kullanıcı ile cihaz grubu kuralları aracılığıyla atanmış ve atanmamış cihazlara erişimi kontrol edin."
keywords: ["RustDesk Server Pro", "erişim denetimi", "cihaz izinleri", "kullanıcı grupları"]
---

Erişim Denetimi, RustDesk Server Pro üzerinden bir cihaza kimlerin bağlanabileceğini belirler. Sunucu, **kontrol eden istemcide** oturum açan hesabı **uzak cihazın atamaları** ile karşılaştırır. Kontrol eden cihazı web konsolunda bir kullanıcıya atamak, operatörü oturum açtırmaz. Oturum sırasında dosya aktarımı gibi eylemleri yapılandırmak için [Kontrol Rolü](/docs/tr/self-host/rustdesk-server-pro/control-role/) bölümüne bakın.

## Cihaz atamasıyla erişim

Etkinleştirilmiş bir cihaz **atanmış** veya **atanmamış** olabilir. Atanmış bir cihazda operatör kontrol eden istemcide oturum açar. Cihazın hem bir kullanıcısı hem de bir cihaz grubu varsa, her iki atama da erişim sağlayabilir.

![Atanmış bir cihaza erişim, atanan kullanıcıdan, kullanıcı grupları içindeki veya arasındaki bir kuraldan ya da operatöre veya grubuna verilen cihaz grubu izninden gelebilir. Atanmamış cihazlar için sunucu oturumsuz erişime izin verebilir, oturum açılmasını veya yönetici olarak oturum açılmasını isteyebilir.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches.svg)

## Erişimden önce oturum açma zorunluluğu

1. Web konsolunda yönetici olarak oturum açın ve **Ayarlar → Diğer** bölümünü açın.
2. **Erişimden önce kontrol ucunda oturum açma gereklidir** seçeneğini etkinleştirin ve **Gönder** düğmesine tıklayın.
3. **Bağlandığınız** cihazda istemcide RustDesk hesabınızda oturum açın. Oturumunuzun süresi dolarsa, yeni bir bağlantı başlatmadan önce yeniden oturum açın.

![Kontrol eden tarafta oturum açma zorunluluğu etkin. Altta yalnızca yöneticilere izin veren ayrı bir seçenek var.](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

Bir kullanıcıya veya cihaz grubuna atanmış bir cihaz zaten operatörün oturum açmasını gerektirir. Oturum açma anahtarı bu gereksinimi, ne bir kullanıcıya ne de bir cihaz grubuna atanmış olan **atanmamış cihazlara** genişletir. Eşzamanlı bağlantı sınırı olan lisanslar her zaman oturum açmayı gerektirir ve anahtarın kilitli şekilde açık olduğunu gösterir.

Atanmamış cihazlar için kimlerin bağlanabileceğini seçmek üzere aşağıdaki ayarları kullanın.

| Kimler bağlanabilsin? | Ayarlar |
| --- | --- |
| Oturumu kapatmış operatörler dahil herkes | Her iki anahtarı da kapalı bırakın. Bu seçenek, eşzamanlı bağlantı sınırı olmayan lisanslarda kullanılabilir. |
| Oturum açmış herhangi bir kullanıcı | **Erişimden önce kontrol ucunda oturum açma gereklidir** seçeneğini etkinleştirin ve **Yalnızca yöneticiler atanmamış cihazlara erişebilir** seçeneğini kapalı bırakın. |
| Yalnızca oturum açmış yöneticiler | **Yalnızca yöneticiler atanmamış cihazlara erişebilir** seçeneğini etkinleştirin. Bu kısıtlama, oturum açma anahtarından bağımsız olarak geçerlidir. |

## Cihaz erişim izinleri

**Devices** bölümünde, uzak cihazın yanındaki **Edit** öğesine tıklayın. Bir **User**, bir **Group** (cihaz grubu) veya her ikisini seçin, ardından **OK** öğesine tıklayın. Bu örnekte *Office-PC-01* cihazı *morgan* kullanıcısına ve *Office PCs* cihaz grubuna atanmıştır.

![Kullanıcı alanında morgan, grup alanında Office PCs seçili olan cihaz atama formu](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

Bir cihazda bir atanmış kullanıcı ve bir cihaz grubu bulunabilir. Uzak istemcide oturum açmak ayrıca o cihazı kullanıcıya atayabilir. Komut dosyasıyla atama yapmak için istemcinin `--assign` komutunu `--user_name` veya `--device_group_name` ile kullanın. [Komut Satırından Token ile Atama](/docs/tr/self-host/rustdesk-server-pro/console/#komut-satırından-belirteçle-atama) bölümüne bakın.

| Uzak cihaz ataması | Kimler bağlanabilir |
| --- | --- |
| Yalnızca kullanıcı | Atanmış kullanıcı ve o kullanıcının grup kurallarının izin verdiği herkes. |
| Yalnızca cihaz grubu | Cihaz grubunun erişim kurallarında listelenen kullanıcılar ve orada listelenen kullanıcı gruplarının üyeleri. |
| Hem bir kullanıcı hem de bir cihaz grubu | Her iki atama yoluyla da izin verilen herkes. |
| Hiçbiri | Erişim, yukarıda belirtilen atanmamış cihazlara ilişkin iki ayara göre belirlenir. |

Devre dışı bırakılmış bir cihaz bağlantıları reddeder. Devre dışı bırakılmış bir kullanıcı bağlantı başlatamaz ve devre dışı bırakılmış bir kullanıcıya atanmış cihazlar, bir grup kuralı aksi halde erişim verse bile bağlantıları reddeder.

Bu kurallar bir bağlantı başlatılırken geçerlidir. Sürekli bir oturum sırasında **Settings → Others → Allow switch sides to bypass access control** seçeneği, oturum açma veya erişim kuralları ters yöndeki bağlantıyı normalde engellemese bile katılımcıların taraflar değiştirmesine olanak tanır. Bu seçenek varsayılan olarak kapalıdır. Devre dışı bırakılmış bir cihaz yine de bağlantıyı reddeder.

## Kullanıcı Grubu Erişim Ayarları

**Groups → User Groups** bölümünü açın ve grubun yanındaki **Edit** öğesine tıklayın. Üç kontrol, kullanıcılarına atanmış cihazlar için geçerlidir.

- **Allow connections within group**, üyelerin aynı grubun diğer üyelerine atanmış cihazlarına bağlanmasına olanak tanır. Varsayılan olarak açıktır. Kapatsanız bile kullanıcılar kendi cihazlarına erişebilir.
- **Allow connections to other groups**, bu grubun üyelerinin erişebileceği grupların cihazlarını seçmenizi sağlar.
- **Allow connections from other groups**, üyelerinin bu gruptaki kullanıcılara atanmış cihazlara erişebileceği grupları seçmenizi sağlar.

Örneğin, *Support* grubunun *Finance* kullanıcılarına atanmış cihazlara erişmesini istiyorsanız, *Support* grubunu düzenleyin, **Allow connections to other groups** altında *Finance* grubunu ekleyin ve kaydetmek için **OK** öğesine tıklayın. Aynı kuralı *Finance* grubunu düzenleyerek ve **Allow connections from other groups** altında *Support* grubunu ekleyerek de belirtebilirsiniz. Bunu yalnızca bir kez girmeniz yeterlidir. Ters yönde erişim vermek için ikinci bir kural ekleyin.

![Finance grubuna giden bağlantılara izin veren ve gelen bağlantılar için grup seçilmemiş Support grubu](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## Cihaz Grubu Erişim Ayarları

Bir cihaz kümesine erişim vermek için bir cihaz grubu kullanın. Bu örnekte, *Support* kullanıcı grubundaki herkesin ve *alex* ile *sam* adlı iki ayrı kullanıcının *Office PCs* içindeki her cihaza erişmesi gerekiyor.

1. **Groups → Device Groups** bölümünü açın ve *Office PCs* grubunun yanındaki **Edit** öğesine tıklayın.
2. **Allow connections from user groups** altında *Support* grubunu seçin. **Allow connections from users** altında *alex* ile *sam* kullanıcılarının ikisini seçin. **OK** öğesine tıklayın.
3. **Devices** bölümünde, hedef cihazlarda **Group** alanında *Office PCs* değerinin bulunduğunu kontrol edin.

![Support grubuna ve alex ile sam kullanıcılarına erişim veren Office PCs cihaz grubu](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

Bir cihazı *Office PCs* grubuna eklemek, **User** alanı boş olsa bile onu atanmış bir cihaz yapar. Ayrıca atanmış bir kullanıcıya sahipse, *Support* grubunu cihaz grubunun kurallarından kaldırmak yine de o kullanıcının grubu aracılığıyla verilen erişimi korur.

{{% notice note %}}
Cihaz grupları RustDesk istemci 1.3.8 veya üzeri ile RustDesk Server Pro 1.5.0 veya sürümünü gerektirir.
{{% /notice %}}
