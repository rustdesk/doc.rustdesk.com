---
title: "Adres defteri"
weight: 201
description: "RustDesk Server Pro'da adres defterini kullanarak uzak cihazları kaydedin, cihaz listelerini paylaşın, cihazları etiketlerle düzenleyin ve paylaşılan parolalarla RustDesk istemcisinden bağlanın."
keywords: ["RustDesk Server Pro", "adres defteri", "kişiler", "paylaşım"]
---

Adres defteri, kullanıcıların RustDesk cihaz kimliklerini kaydetmesine, etiketlerle düzenlemesine, cihaz listelerini paylaşmasına ve kaydedilmiş parolalarla RustDesk istemcisinden bağlanmasına olanak tanır.

## Kısa bilgiler

- **Adres defterim** oturum açan kullanıcıya özeldir. Manuel olarak girilen hatırlanan parolalar **Adres defterim** içinde kaydedilir ve kullanıcının cihazları arasında senkronize edilebilir.
- **Paylaşılan** adres defterleri belirli kullanıcılarla, kullanıcı gruplarıyla veya tüm kullanıcılarla paylaşılabilir.
- Paylaşılan bir adres defteri, adres defteri düzeyinde bir parola saklayabilir ve her cihaz girdisi cihaz düzeyinde bir parola saklayabilir. Cihaz düzeyinde parola ayarlanmadığında adres defteri düzeyindeki parola kullanılır.
- Etiketler, web konsolunda ve RustDesk istemcisinde cihazları filtrelemek için kullanılabilir.

## Paylaşılan adres defteriyle tek tıklamayla bağlantı

Kullanıcıların her seferinde uzak parolayı manuel olarak girmeden bağlanmaları gerektiğinde paylaşılan bir adres defteri kullanın.

1. Bir paylaşılan adres defteri oluşturun veya açın. İsteğe bağlı olarak adres defterine bir **adres defteri düzeyinde parola** ayarlayın.

2. Cihazlar sayfasını açmak için adres defteri adını tıklayın. **İçe aktar**'a tıklayın, adres defterine içe aktarılacak cihazları seçin ve seçilen cihazları kaydetmek için alt kısımda **Kaydet**'e tıklayın. Ya da doğrudan IP erişimi için kimlik olarak bir IP adresi kullanarak kimlikle cihaz eklemek için **Ekle**'ye tıklayın. İsteğe bağlı olarak tek tek cihaz girdilerine bir **cihaz düzeyinde parola** ayarlayın.

3. Adres defterini belirli kullanıcılarla, kullanıcı gruplarıyla veya tüm kullanıcılarla paylaşın.

4. Kullanıcı RustDesk istemcisinde oturum açar ve **Adres defteri** sekmesini açar.

5. Kullanıcı paylaşılan adres defterini seçer ve cihaz kartına tıklar.

![İstemcide paylaşılan adres defterindeki cihaz kartını seçme](/docs/en/self-host/rustdesk-server-pro/address-book/images/click-peer-card.png)

{{% notice warning %}}
Paylaşılan parola yalnızca ilgili paylaşılan adres defterinden bağlanırken kullanılır; cihaz kartına tıklama veya açılır menüyü kullanma yoluyla. Başka bir cihaz sekmesinde, kimlik giriş kutusunun yanındaki **Bağlan** düğmesinde veya başka bir paylaşılan adres defterinde kullanılmaz.
{{% /notice %}}

## Paylaşılan adres defteri izinleri

| İzin | Kullanıcıların yapabilecekleri |
| --- | --- |
| **Salt okunur** | Cihazları ve etiketleri görüntüleyebilir ve parolayı kullanabilir. |
| **Okuma/Yazma** | Cihazları ve etiketleri düzenleyebilir. |
| **Tam Denetim** | Adres defterini yeniden paylaşabilir, silebilir veya yeniden adlandırabilir. |

Birden fazla kural aynı kullanıcıyla eşleştiğinde öncelik sırası şöyledir:

1. Kullanıcı
2. Grup
3. Herkes

Örneğin, **Herkes** Salt okunur ise ancak belirli bir kullanıcı Tam Denetim ise, o kullanıcı Tam Denetim iznini alır.

![Adres defteri paylaşım izinleri](/docs/en/self-host/rustdesk-server-pro/address-book/images/share-list.png)

![Web konsolunda paylaşılan adres defteri izni](/docs/en/self-host/rustdesk-server-pro/address-book/images/user1-permission.png)

## Web Konsolu

### Paylaşılan bir adres defteri oluşturma veya düzenleme

**Adres Defteri > Paylaşılan** bölümünde bir ad, isteğe bağlı bir not ve isteğe bağlı bir **Varsayılan Paylaşılan Parola** ile paylaşılan bir adres defteri oluşturun. Bu, adres defteri düzeyindeki paroladır.

![Varsayılan ortak parolayla paylaşılan adres defteri oluşturma](/docs/en/self-host/rustdesk-server-pro/address-book/images/create-shared-address-book.png)

### Cihaz ekleme ve parolalar

Cihazlar kimlikle manuel olarak eklenebilir veya Server Pro cihaz listesinden içe aktarılabilir. Her giriş için bir takma ad, etiketler, not ve paylaşılan adres defterlerinde cihaz düzeyinde bir parola belirleyebilirsiniz.

![Paylaşılan adres defterine cihaz ekleme](/docs/en/self-host/rustdesk-server-pro/address-book/images/import-device.png)

![Cihazlar](/docs/en/self-host/rustdesk-server-pro/address-book/images/web-console-addressbook-devices.png)

![Paylaşılan adres defterindeki cihazı düzenleme](/docs/en/self-host/rustdesk-server-pro/address-book/images/web-console-edit-device.png)

### Etiketler ve filtreleme

Etiketler cihazları düzenler ve filtreler. `Untagged` etiketi olmayan cihazları filtreler. **Kesişime göre filtrele** açıkken, yalnızca seçilen tüm etiketlerle eşleşen cihazlar gösterilir.

### Geri dönüşüm kutusu

Bir cihazı adres defterinden silmek, girişi o adres defterinin geri dönüşüm kutusuna taşır. Cihazı RustDesk Server Pro'dan silmez.

## Paylaşılan parola davranışı

| Parola düzeyi | Öncelik |
| --- | --- |
| Cihaz düzeyinde parola | Cihaz girişinde bir parola varsa önce bu kullanılır. |
| Adres defteri düzeyinde parola | Cihaz girişinde parola yoksa bu kullanılır. |

Her iki parola da ayarlanmadıysa kullanıcı normal şekilde bağlanır ve parolayı manuel olarak girmesi gerekebilir. Web Konsolu'nda parola sütunları yalnızca bir parola ayarlanmış mı olduğunu gösterir.

## RustDesk istemcisi

Oturum açtıktan sonra adres defteri seçicisini kullanarak **Adres defterim** ile paylaşılan adres defterleri arasında geçiş yapın. Paylaşılan adres defterlerinde istemci, mevcut kullanıcının iznini gösterir.

![RustDesk istemcisinde adres defteri seçimi](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-address-book-selector.png)

![Salt okunur adres defteri](/docs/en/self-host/rustdesk-server-pro/address-book/images/read-only-address-book.png)

### İstemciden düzenleme

Yazma izni olan kullanıcılar kimlik ekleyebilir, etiket ekleyebilir, takma adları düzenleyebilir, etiketleri düzenleyebilir, notları düzenleyebilir, paylaşılan parolaları ayarlayabilir veya girişleri kaldırabilir.

![RustDesk istemcisindeki ilk adres defteri cihaz menüsü](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-address-book-device-menu1.png)

![RustDesk istemcisinde kimlik ekleme](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-add-id.png)

![RustDesk istemcisindeki ikinci adres defteri cihaz menüsü](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-address-book-device-menu2.png)

![RustDesk istemcisinde parola değiştirme](/docs/en/self-host/rustdesk-server-pro/address-book/images/client-change-password.png)

## Dağıtım ön ayarları

RustDesk istemci yapılandırmasıyla adres defteri ataması önceden belirlenebilir:

- `preset-address-book-name`
- `preset-address-book-tag`
- `preset-address-book-alias`
- `preset-address-book-note`

`preset-address-book-alias` ve `preset-address-book-note`, RustDesk istemci 1.4.3 veya üzeri ile RustDesk Server Pro 1.6.6 veya üzeri gerektirir.

Daha fazla ayrıntı için [gelişmiş istemci yapılandırmasına](/docs/tr/self-host/client-configuration/advanced-settings/#preset-address-book-name--preset-address-book-tag--preset-address-book-alias--preset-address-book-note) bakın.

## İlgili ayarlar

| Ayar | Konum | Etki |
| --- | --- | --- |
| **Yönetici olmayanların adres defterlerini diğer gruplarla paylaşmasına izin ver** | **Ayarlar > Diğer** | Yönetici olmayan kullanıcıların adres defterlerini diğer kullanıcı gruplarıyla paylaşmasına izin verir. |
| **Adres defterini devre dışı bırak** | **Özel İstemci** | Oluşturulan özel istemcide Adres Defteri'ni gizler veya devre dışı bırakır. |

## Sorun Giderme

### Yanlış Parola

Paylaşılan bir adres defterinde kayıtlı parola, kontrol eden RustDesk istemcisi tarafından kullanılır. Kontrol edilen cihazda ayarlanmaz. Kontrol edilen cihazın parolasını o cihazda **Ayarlar > Güvenlik > Parola** bölümünden ayarlayın.

Paylaşılan parolayı kullanmak için cihaz kartına tıklayarak ilgili paylaşılan adres defterinden bağlanın. Başka bir adres defterinden, başka bir cihaz sekmesinden veya kimlik giriş kutusunun yanındaki **Bağlan** düğmesinden bağlanmak bu adres defterinin paylaşılan parolasını kullanmaz.
