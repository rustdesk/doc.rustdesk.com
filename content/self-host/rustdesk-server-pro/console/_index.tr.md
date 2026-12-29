---
title: "Web konsolu"
weight: 10
description: "RustDesk Server Pro web konsolunu kullanarak 21114 bağlantı noktasından cihazları, kullanıcıları, izinleri, günlükleri ve diğer yönetimsel ayarları yönetin."
keywords: ["RustDesk Server Pro", "web konsolu", "cihaz yönetimi", "kullanıcı yönetimi"]
---

RustDesk Server Pro web konsolu; cihazların, kullanıcıların, izinlerin ve günlüklerin yönetildiği temel yönetim arayüzüdür.

Web konsolu, RustDesk Server Pro içine entegre edilmiştir ve `21114` bağlantı noktası üzerinden hizmet verir.

## RustDesk Server Pro web konsolu nedir?

Web konsolu, kendi sunucunuzda çalıştırılan bir RustDesk Server Pro kurulumu için temel kontrol panelidir. Yöneticilerin kullanıcıları, cihazları, grupları, izinleri, stratejileri, aktarma ayarlarını, SMTP'yi, jetonları ve özel istemcileri yönettiği yerdir.

## İlk yönetici kontrol listesi

1. `21114` bağlantı noktasından web konsolunda oturum açın.
2. Varsayılan `admin` parolasını hemen değiştirin.
3. Lisans henüz etkinleştirilmediyse lisansı girin.
4. Davet ve e-posta doğrulaması istiyorsanız SMTP'yi yapılandırın.
5. Varsayılan hesaba güvenmek yerine ek yönetici veya yetki devredilmiş hesaplar oluşturun.
6. Daha geniş çapta dağıtımdan önce aktarma, strateji ve istemci ayarlarını yapılandırın.

## Web konsolunda neler yapabilirsiniz?

- Kullanıcıları, kullanıcı gruplarını ve yönetici erişimini yönetin
- Cihazları, cihaz gruplarını ve atamaları yönetin
- Erişim kurallarını, stratejileri, kontrol rollerini ve yönetici rollerini yapılandırın
- Günlükleri ve etkin oturumları görüntüleyin
- SMTP, aktarma, jetonları ve diğer sunucu ayarlarını yönetin
- Özel istemci derlemeleri ve yapılandırma yükleri oluşturun

Özellikler:

- Cihazlara göz atın
- Kullanıcılar ve kullanıcı grupları ekleyin/değiştirin
- Cihaz erişim izinlerini değiştirin
- Cihaz bağlantı günlüklerini ve diğer günlükleri görüntüleyin
- Ayarları güncelleyin
- İstemci ayarları senkronizasyon stratejilerini yönetin
- Paylaşılan adres defterlerini yönetin
- Özel istemci derlemesi oluşturun

## Oturum açma

Web konsolunun varsayılan bağlantı noktası 21114'tür. Konsol sayfasına girmek için tarayıcıda `http://<server ip>:21114` adresini girin; aşağıdaki şekilde gösterildiği gibidir. Varsayılan yönetici kullanıcı adı/parolası `admin`/`test1234`'tür:

![](/docs/en/self-host/rustdesk-server-pro/console/images/console-login.png)

HTTPS desteğine ihtiyacınız varsa lütfen `Nginx` gibi bir web sunucusu kurun veya Windows için `IIS` kullanın.

Oturum açtıktan sonra lütfen parolayı değiştirdiğinizden emin olun; sağ üst köşedeki hesap menüsünde `Settings` seçerek parola değiştirme sayfasına girin, aşağıdaki şekilde gösterildiği gibidir. Ayrıca başka bir yönetici hesabı oluşturup bu hesabı silebilirsiniz. E-posta ile oturum açma doğrulamasını etkinleştirmeniz önerilir.

<a name=console-home></a>
![](/docs/en/self-host/rustdesk-server-pro/console/images/console-home.png?v2)

Yönetici olmayan kullanıcılar da oturum açabilir; kendi cihazlarını ve günlüklerini görüntüleyebilir, kullanıcı ayarlarını değiştirebilir.

## Otomatik Yapılandırmalar
`Windows EXE` öğesine tıklayarak kendi RustDesk Server Pro kurulumunuz için yapılandırmaları alabilir, böylece istemcilerinizi yapılandırabilirsiniz.

Windows istemcileri için özel sunucu yapılandırmasını atlayabilir ve yapılandırma bilgisini `rustdesk.exe` dosya adı içine koyabilirsiniz. Yukarıda gösterildiği gibi konsol karşılama sayfasına gidin ve `Windows EXE` öğesine tıklayın. **İstemci ≥ 1.1.9 gerekli.**

İstemcilerinizi kurmak için bunu [istemci yapılandırması](/docs/tr/self-host/client-configuration/) ve [dağıtım betikleri](/docs/tr/self-host/client-deployment/) ile birlikte kullanabilirsiniz.

## Varsayılan `admin` kullanıcısı dışında yeni bir kullanıcı oluşturma

{{% notice note %}}
`Individual` planında bu özellik bulunmaz.
{{% /notice %}}

1. Sol menüde `Users` öğesine tıklayın.
2. `administrator` etkinleştirilmiş başka bir hesap oluşturun.
3. Yeni yönetici hesabıyla oturum açın.
4. `Users` sayfasında `admin` öğesini silin.

## Yeni kullanıcı oluşturma
1. Sol menüde `Users` öğesine tıklayın.
2. Yeni bir kullanıcı oluşturun.
3. Kullanıcının hangi grupta olacağını seçin (yeni grup eklemeniz gerekiyorsa lütfen okumaya devam edin).

## Yeni grup ekleme
1. Sol menüde `Groups` öğesine tıklayın.
2. Yeni bir grup oluşturun.
3. Grup oluşturulduktan sonra grupların birbirine erişimine izin verebilirsiniz; `Edit` öğesine tıklayın.
4. Erişim vermek istediğiniz ilgili grupları seçin (grupları otomatik olarak karşılık gelen gruba ekler).

## Birden fazla aktarma sunucusu kurma
1. Sol menüde `Settings` bölümüne gidin.
2. Alt menüde `Relay` öğesine tıklayın.
3. `Relay Servers` yanındaki `+` öğesine tıklayın.
4. Açılan kutuya aktarma sunucusu DNS adresini veya IP adresini girin ve <kbd>Enter</kbd> tuşlarına basın.
5. Birden fazla aktarma sunucunuz varsa `+` öğesine tıklamaya devam edebilir ve gerekirse Coğrafik ayarları uyarlayabilirsiniz (anahtarınızı unutmayın ve diğer sunuculara kopyalayın).

## Lisansı ayarlama veya değiştirme
1. Sol menüde `Settings` bölümüne gidin.
2. Alt menüde `License` öğesine tıklayın.
3. `Edit` öğesine tıklayın ve lisans kodunuzu yapıştırın.
4. `OK` düğmesine tıklayın.

## Günlükleri Görüntüleme
Sol tarafta `Logs` öğesine tıklayın. Konsol; bağlantı, dosya aktarımı, alarm ve konsol işlem (denetim) günlüklerini listeler; ayrıca bunları `audits.py` API'si üzerinden sorgulayıp dışa aktarabilirsiniz.

Server Pro, **Ayarlar > Diğer > Günlük Saklama (Gün)** altında **yapılandırılabilir denetim günlüğü saklamayı** destekler. `0` değeri günlükleri süresiz olarak saklar; pozitif bir değer, belirtilen günden daha eski kayıtları saatte bir kez yapılacak temizlikle siler. Saklama politikanıza uygun dönemi yapılandırın ve dışa aktarılan kopyaları ile yedeklemeleri ayrı ayrı yönetin. [Günlük görünürlüğü ve saklama](/docs/tr/self-host/rustdesk-server-pro/audit-logs/#günlük-görünürlüğü-ve-saklama-süresi) bakın.

## E-postaları Kurma
Bu örnekte Gmail

1. Sol menüde `Settings` bölümüne gidin.
2. Alt menüde `SMTP` öğesine tıklayın.
3. SMTP adresini `smtp.gmail.com` girin.
4. `SMTP Port` içinde 587 bağlantı noktasını girin.
5. `Mail Account` içinde örneğin `myrustdeskserver@gmail.com` olan Gmail hesabınızı girin.
6. Parolanızı girin (uygulama parolası gerekebilir).
7. `From` içinde örneğin `myrustdeskserver@gmail.com` olan Gmail hesabınızı girin.
8. Kaydetmek için `Check` öğesine tıklayın.

## Web Konsolu Aracılığıyla Cihazlara Kullanıcı/Strateji/Cihaz Grubu Atama

Kullanıcı, cihazda oturum açan RustDesk kullanıcısıdır veya cihazın yanındaki **Düzenle** öğesine tıklayarak cihazla ilişkili hale getirilir; **Kullanıcı** kutusuna tıklayın ve açılır listeden kullanıcınızı seçin.\
**Kullanıcı listesi** bölümünde **Diğer → Cihaz ata** seçeneğiyle bir kullanıcıya aynı anda birden çok cihaz atayabilirsiniz.

Bir cihazı gruba eklemek için **Cihaz listesi** bölümünde cihazın yanındaki **Düzenle** seçeneğine tıklayın ve **Grup** alanını değiştirin. Alternatif olarak **Cihaz grupları** listesinde grup adına tıklayıp grubun cihazlarını düzenleyebilirsiniz.

Bir cihaza strateji atamak için imleci **Strateji** listesinin sağ tarafına getirin. Menüden **Cihazları düzenle**, **Kullanıcıları düzenle** veya **Cihaz gruplarını düzenle** seçeneğini kullanarak ilgili cihazları, kullanıcıların cihazlarını veya gruptaki cihazları seçili stratejiye ekleyin.

---

## API belirteci

Önce **Ayarlar → Belirteçler → Oluştur** yolunu izleyin. Yapacağınız işlemler için gereken izinleri seçerek bir belirteç oluşturun. Kullanılabilen izinler **Cihaz, Denetim günlüğü, Kullanıcı, Grup, Strateji, Adres defteri, Yönetici rolü ve Kontrol rolü** izinleridir.

Belirteçleri **komut satırında** veya **Python CLI** ile kullanarak verilen izinler kapsamında işlem yapabilirsiniz.

### Komut satırından belirteçle atama

RustDesk'i `--assign` parametresiyle çalıştırarak da atama yapabilirsiniz.\
Böylece komut satırından bir cihaza kullanıcı, strateji, adres defteri veya cihaz grubu atayabilirsiniz.

**Örnek**

```bash
"C:\Program Files\RustDesk\rustdesk.exe" --assign --token <generatedtoken> --user_name <username>
```

Desteklenen parametreler

| Parametre | Açıklama | RustDesk Server Pro | RustDesk istemcisi |
| --------------------------------------- | --------------------------------------- | ------------------- | --------------- |
| `--user_name <username>` | Cihaza kullanıcı atar | | |
| `--strategy_name <strategyname>` | Cihaza strateji atar | | |
| `--address_book_name <addressbookname>` | Cihazı adres defterine ekler | | |
| `--address_book_tag <addressbooktag>` | Atama sırasında adres defteri etiketi belirler | | |
| `--address_book_alias <alias>` | Adres defterindeki takma adı belirler | 1.5.8 | 1.4.1 |
| `--address_book_password <password>` | Adres defteri kaydının parolasını belirler | 1.6.6 | 1.4.3 |
| `--address_book_note <note>` | Adres defteri kaydına not ekler | 1.6.6 | 1.4.3 |
| `--device_group_name <devicegroupname>` | Cihazı bir cihaz grubuna atar | | |
| `--note <note>` | Cihaza not ekler | 1.6.6 | 1.4.3 |
| `--device_username <device_username>` | Cihazın kullanıcı adını belirler | 1.6.6 | 1.4.3 |
| `--device_name <device_name>` | Cihaz adını belirler | 1.6.6 | 1.4.3 |
| [`--deploy`](/docs/tr/self-host/client-deployment/#yeni-cihazlar-için-açık-dağıtım) | **Yeni cihazlar için dağıtımı zorunlu tut** seçeneği etkinken yeni bir cihaz kaydeder. API belirtecinde **Cihazlar** izninin **Okuma ve yazma** olması gerekir. | 1.8.3 | 1.4.7 |

Windows'ta komut satırı varsayılan olarak çıktı göstermez. Çıktıyı görmek için `"C:\Program Files\RustDesk\rustdesk.exe" <arg1> <arg2> ... | more` veya `"C:\Program Files\RustDesk\rustdesk.exe" <arg1> <arg2> ... | Out-String` kullanın. [Ayrıntılara bakın](https://github.com/rustdesk/rustdesk/discussions/6377#discussioncomment-8094952).

### Python CLI yönetim araçları

#### Kullanıcı yönetimi (`users.py`)

**Yardımı gösterme**\
`./users.py -h`

**Kullanıcıları görüntüleme**\
`./users.py --url <url> --token <token> view [--name <username>] [--group_name <group_name>]`

**Filtreler**\
- `--name` kullanıcı adı (yaklaşık eşleşme)
- `--group_name` kullanıcı grubu (tam eşleşme)

**Örnek**\
`./users.py --url https://example.com --token <token> view --group_name Default`

**Temel işlemler**

- **Kullanıcıyı devre dışı bırakma**\
  `./users.py --url <url> --token <token> disable --name testuser`

- **Kullanıcıyı etkinleştirme**\
  `./users.py --url <url> --token <token> enable --name testuser`

- **Kullanıcıyı silme**\
  `./users.py --url <url> --token <token> delete --name testuser`

**Kullanıcı oluşturma ve davet etme**

- **Yeni kullanıcı oluşturma**\
  `./users.py --url <url> --token <token> new --name username --password 'password123' --group_name Default [--email user@example.com] [--note "note"]`

  Gerekli parametreler: `--name`, `--password`, `--group_name`\
  İsteğe bağlı parametreler: `--email`, `--note`

- **Kullanıcıyı e-postayla davet etme**\
  `./users.py --url <url> --token <token> invite --email user@example.com --name username --group_name Default [--note "note"]`

  Gerekli parametreler: `--email`, `--name`, `--group_name`\
  İsteğe bağlı parametre: `--note`

**İki faktörlü kimlik doğrulama (2FA) ve güvenlik işlemleri**

- **2FA zorunluluğunu etkinleştirme**\
  `./users.py --url <url> --token <token> enable-2fa-enforce --name username --web-console-url <console_url>`

  Gerekli parametre: `--web-console-url`

- **2FA zorunluluğunu kaldırma**\
  `./users.py --url <url> --token <token> disable-2fa-enforce --name username [--web-console-url <console_url>]`

  İsteğe bağlı parametre: `--web-console-url`

- **2FA ayarlarını sıfırlama**\
  `./users.py --url <url> --token <token> reset-2fa --name username`

- **E-posta doğrulamasını devre dışı bırakma**\
  `./users.py --url <url> --token <token> disable-email-verification --name username`

- **Oturumu zorla kapatma**\
  `./users.py --url <url> --token <token> force-logout --name username`

**Notlar**
- Filtreyle eşleşen birden çok kullanıcı üzerinde işlem yaparken onay istenir.
- Filtreyle eşleşen kullanıcı yoksa "Found 0 users" iletisi görünür.

---

#### Kullanıcı gruplarını yönetme (`user-groups.py`)

**Yardımı gösterme**\
`./user-groups.py -h`

**Kullanıcı gruplarını görüntüleme**\
`./user-groups.py --url <url> --token <token> view [--name <group_name>]`

**Örnek**\
`./user-groups.py --url https://example.com --token <token> view --name "Sales Team"`

**Grup işlemleri**

- **Kullanıcı grubu oluşturma**\
  `./user-groups.py --url <url> --token <token> add --name "GroupName" [--note "description"] [--accessed-from '<json>'] [--access-to '<json>']`

  Erişim denetimi örneği\
  `./user-groups.py --url <url> --token <token> add --name "Engineering" --accessed-from '[{"type":0,"name":"Managers"}]' --access-to '[{"type":1,"name":"DevServers"}]'`

- **Kullanıcı grubunu güncelleme**\
  `./user-groups.py --url <url> --token <token> update --name "GroupName" [--new-name "NewName"] [--note "new note"] [--accessed-from '<json>'] [--access-to '<json>']`

- **Kullanıcı grubunu silme**\
  `./user-groups.py --url <url> --token <token> delete --name "GroupName"`

  Adları virgülle ayırabilirsiniz: `--name "Group1,Group2,Group3"`

**Gruplardaki kullanıcıları yönetme**

- **Gruptaki kullanıcıları görüntüleme**\
  `./user-groups.py --url <url> --token <token> view-users [--name <group_name>] [--user-name <username>]`

  Filtreler
  - `--name` grup adı (tam eşleşme, isteğe bağlı)
  - `--user-name` kullanıcı adı (yaklaşık eşleşme, isteğe bağlı)

  Örnek\
  `./user-groups.py --url <url> --token <token> view-users --name Default --user-name john`

- **Gruba kullanıcı ekleme**\
  `./user-groups.py --url <url> --token <token> add-users --name "GroupName" --users "user1,user2,user3"`

**Erişim denetimi parametreleri**

- `--accessed-from` bu kullanıcı grubuna kimlerin erişebileceğini belirleyen JSON dizisidir.
  - Tür 0 = Kullanıcı grubu (ör. `[{"type":0,"name":"Admins"}]`)
  - Tür 2 = Kullanıcı (ör. `[{"type":2,"name":"john"}]`)

- `--access-to` bu kullanıcı grubunun nelere erişebileceğini belirleyen JSON dizisidir.
  - Tür 0 = Kullanıcı grubu (ör. `[{"type":0,"name":"Support"}]`)
  - Tür 1 = Cihaz grubu (ör. `[{"type":1,"name":"Servers"}]`)

**Gerekli izinler**
- `view/add/update/delete/add-users` komutları **Kullanıcı grubu izni** gerektirir.
- `view-users` komutu **Kullanıcı izni** gerektirir.

---

#### Yönetici rollerini yönetme (`admin-roles.py`)

Belirteç tam yetkili bir yöneticiye ait olmalı ve **Yönetici rolü** için okuma veya okuma ve yazma iznine sahip olmalıdır. Kullanıcı adlarını çözümleyen veya role sahip kullanıcıları listeleyen komutlar ayrıca **Kullanıcı** için okuma izni gerektirir.

**Rolleri görüntüleyin:**

```bash
# List roles, optionally filtered by exact name or type
./admin-roles.py --url <url> --token <token> view [--name <role_name>] [--type global|individual|group]

# View one role by GUID
./admin-roles.py --url <url> --token <token> view --guid <role_guid>
```

**Rol oluşturun:**

```bash
# Global role
./admin-roles.py --url <url> --token <token> add \
  --name "Support Admin" --type global \
  --permissions "users.view,devices.view,audits.view" --note "Read-only support"

# Group-scoped role
./admin-roles.py --url <url> --token <token> add \
  --name "Support Scope" --type group \
  --permissions "users.view,devices.view,devices.enable_disable" \
  --user-groups "Support" --device-groups "Servers" --unassigned
```

Rol türü oluşturulduktan sonra değiştirilemez. `--permissions` virgülle ayrılmış izin adlarını, ondalık kimlikleri veya `0x` önekli kimlikleri kabul eder ve bu biçimler birbirine karıştırılabilir. Örneğin `users.view,513,0x0203`, `257,513,515` ile aynıdır. Sunucu, seçilen rol türü için geçerli olmayan izinleri reddeder.

`view` komutu, bilinen izin kimliklerini aşağıdaki adlara dönüştürür. Betik tarafından bilinmeyen bir kimlik, sayı olarak korunur; böylece daha yeni bir sunucu tarafından eklenen izinler gizlenmez.

| Alan | İzinler | Geçerli rol türleri |
| --- | --- | --- |
| Kullanıcılar | `users.view` (`257`); `users.create` (`259`); `users.invite` (`260`); `users.delete` (`261`); `users.enable_disable` (`262`); `users.edit_email` (`263`); `users.edit_password` (`264`); `users.edit_note` (`265`); `users.manage_2fa` (`266`); `users.force_logout` (`267`); `users.change_strategy` (`269`); `users.change_control_role` (`270`); `users.edit_display_name` (`271`) | global, group |
| Kullanıcılar | `users.change_group` (`268`) | global |
| Cihazlar | `devices.view` (`513`) | global, group |
| Cihazlar | `devices.enable_disable` (`515`); `devices.delete` (`516`); `devices.edit_info` (`517`); `devices.change_strategy` (`520`) | global, individual, group |
| Cihazlar | `devices.assign_to_user` (`518`); `devices.change_group` (`519`) | global |
| Kullanıcı grupları | `user_groups.view` (`769`); `user_groups.edit` (`770`) | global |
| Cihaz grupları | `device_groups.view` (`1025`); `device_groups.edit` (`1026`); `device_groups.change_strategy` (`1027`) | global |
| Denetimler | `audits.view` (`1281`); `audits.edit` (`1282`) | global, individual |
| Stratejiler | `strategies.view` (`1537`); `strategies.edit` (`1538`) | global |
| Özel istemciler | `custom_clients.view` (`1793`); `custom_clients.edit` (`1794`) | global |
| Kontrol rolleri | `control_roles.view` (`2049`); `control_roles.edit` (`2050`) | global |

**Bir rolü güncelleyin veya silin:**

```bash
./admin-roles.py --url <url> --token <token> update --name "Support Admin" \
  [--new-name "Helpdesk Admin"] [--note "new note"] [--permissions "users.view,devices.view"] \
  [--user-groups "Support"] [--device-groups "Servers"] [--unassigned|--no-unassigned]

./admin-roles.py --url <url> --token <token> delete --name "Support Admin"
```

`--note`, `--permissions`, `--user-groups` veya `--device-groups` değerini temizlemek için boş bir değer iletin, örneğin `--permissions ""`.

**Rol üyelerini yönetin:**

```bash
./admin-roles.py --url <url> --token <token> view-users --name "Support Admin"
./admin-roles.py --url <url> --token <token> add-users --name "Support Admin" --users "user1,user2"
./admin-roles.py --url <url> --token <token> remove-users --name "Support Admin" --users "user1,user2"
```

Rol hedefleri ve kullanıcılar ayrıca GUID ile de belirtilebilir. Kullanıcı adları ve GUID'ler `--users` içinde birbirine karıştırılabilir.

---

#### Kontrol Rolü Yönetimi (`control-roles.py`)

Token'ın **Control Role** okuma veya okuma/yazma izni olması gerekir. Kullanıcı adlarını çözümleyen veya rol üyelerini listeleyen komutlar ayrıca **User** okuma izni gerektirir.

**Rolleri görüntüleyin:**

```bash
./control-roles.py --url <url> --token <token> view [--name <role_name>] [--status enabled|disabled]
./control-roles.py --url <url> --token <token> view --guid <role_guid>
```

**Bir rol oluşturun, güncelleyin, silin, etkinleştirin veya devre dışı bırakın:**

```bash
./control-roles.py --url <url> --token <token> add --name "Contractors" [--note "Restricted access"]
./control-roles.py --url <url> --token <token> update --name "Contractors" [--new-name "Vendors"] [--note "new note"]
./control-roles.py --url <url> --token <token> delete --name "Contractors"
./control-roles.py --url <url> --token <token> enable --name "Contractors"
./control-roles.py --url <url> --token <token> disable --name "Contractors"
```

Bu betik tarafından oluşturulan yeni roller kontrol izinleri içermez. Bunları kullanıcı atamadan önce web konsolunda yapılandırın. Kontrol izni tanımları bu betik tarafından yönetilmez veya görüntülenmez.

**Rol üyelerini yönetin:**

```bash
./control-roles.py --url <url> --token <token> view-users --name "Contractors"
./control-roles.py --url <url> --token <token> assign-users --name "Contractors" --users "user1,user2"
./control-roles.py --url <url> --token <token> remove-users --users "user1,user2"
```

Rol hedefleri ve kullanıcılar ayrıca GUID ile de belirtilebilir. `remove-users`, her kullanıcının mevcut kontrol rolünü temizler; bu nedenle `--name` veya `--guid` almaz. Ayrılmış `Default` rolü için `view-users` yalnızca açık atamaları listeler; kontrol rolü ataması olmayan kullanıcılar ayrıca `Default` rolünü de devralır. Ayrılmış `Not Logged` rolü kullanıcılara atanamaz ve ayrılmış roller yeniden adlandırılamaz, not eklenemez veya silinemez.

---

#### Cihaz Grubu Yönetimi (`device-groups.py`)

**Yardımı gösterme**\
`./device-groups.py -h`

**Cihaz gruplarını görüntüleyin:**\
`./device-groups.py --url <url> --token <token> view [--name <group_name>]`

**Örnek**\
`./device-groups.py --url https://example.com --token <token> view`

**Grup işlemleri**

- **Cihaz grubu oluşturun:**\
  `./device-groups.py --url <url> --token <token> add --name "GroupName" [--note "description"] [--accessed-from '<json>']`

  Örnek\
  `./device-groups.py --url <url> --token <token> add --name "Production" --accessed-from '[{"type":0,"name":"Admins"}]'`

- **Cihaz grubunu güncelleyin:**\
  `./device-groups.py --url <url> --token <token> update --name "GroupName" [--new-name "NewName"] [--note "new note"] [--accessed-from '<json>']`

- **Cihaz grubunu silin:**\
  `./device-groups.py --url <url> --token <token> delete --name "GroupName"`

  Adları virgülle ayırabilirsiniz: `--name "Group1,Group2,Group3"`

**Gruplarda cihaz yönetimi:**

- **Gruptaki cihazları görüntüleyin:**\
  `./device-groups.py --url <url> --token <token> view-devices [filters]`

  Kullanılabilir filtreler:
  - `--name`: cihaz grubu adı (tam eşleşme)
  - `--id`: cihaz kimliği (bulanık arama)
  - `--device-name`: cihaz adı (bulanık arama)
  - `--user-name`: kullanıcı adı/sahibi (bulanık arama)
  - `--device-username`: cihazda oturum açmış kullanıcı adı (bulanık arama)

  Örnekler:\
  ```bash
  # View all devices in a group
  ./device-groups.py --url <url> --token <token> view-devices --name Production

  # Search by device name
  ./device-groups.py --url <url> --token <token> view-devices --device-name server

  # Combine filters
  ./device-groups.py --url <url> --token <token> view-devices --name Production --user-name john
  ```

- **Cihazları gruba ekleyin:**\
  `./device-groups.py --url <url> --token <token> add-devices --name "GroupName" --ids "deviceid1,deviceid2"`

- **Cihazları gruptan çıkarın:**\
  `./device-groups.py --url <url> --token <token> remove-devices --name "GroupName" --ids "deviceid1,deviceid2"`

**Erişim kontrolü parametresi:**

- `--accessed-from`: Bu cihaz grubuna kimlerin erişebileceğini tanımlayan JSON dizisi
  - Tür 0 = Kullanıcı grubu (ör. `[{"type":0,"name":"Engineers"}]`)
  - Tür 2 = Kullanıcı (ör. `[{"type":2,"name":"admin"}]`)

**Gerekli izinler**
- `view/add/update/delete/add-devices/remove-devices` komutları **Device Group Permission** gerektirir
- `view-devices` komutu **Device Permission** gerektirir

---

#### Cihaz Yönetimi (`devices.py`)

**Yardımı gösterme**\
`./devices.py -h`

**Cihazları görüntüleyin:**\
`./devices.py --url <url> --token <token> view [--id <device_id>] [--device_name <device_name>] [--user_name <user_name>] [--group_name <group_name>] [--device_group_name <device_group_name>] [--offline_days <days>]`

**Filtreler**\
`--id`: cihaz kimliği\
`--device_name`: cihaz adı\
`--user_name`: atanan kullanıcı\
`--group_name`: kullanıcı grubu\
`--device_group_name`: cihaz grubu\
`--offline_days`: çevrimdışı gün sayısı

**Örnek**\
`./devices.py --url https://example.com --token <token> view --user_name mike`

**İşlemler:**\
view yerine `enable`, `disable`, `delete` veya `assign` kullanılabilir.

**Örnek (cihaz atama):**\
`./devices.py --url https://example.com --token <token> assign --device_name PC01 --assign_to user_name=mike`

---

#### Adres Defteri Yönetimi (`ab.py`)

**Yardımı gösterme**\
`./ab.py -h`

**Paylaşılan adres defterlerini görüntüleyin:**\
`./ab.py --url <url> --token <token> view-ab [--ab-name <address_book_name>]`

**Kişisel adres defteri GUID'ini alın:**\
`./ab.py --url <url> --token <token> get-personal-ab`

**Paylaşılan adres defteri ekleyin:**\
`./ab.py --url <url> --token <token> add-ab --ab-name <name> [--note <note>] [--password <password>]`

**Paylaşılan adres defterini güncelleyin veya silin:**\
`./ab.py --url <url> --token <token> update-ab --ab-guid <guid> [--ab-update-name <new_name>] [--note <note>]`\
`./ab.py --url <url> --token <token> delete-ab --ab-guid <guid>`

**Adres defterindeki eşleri görüntüleyin:**\
`./ab.py --url <url> --token <token> view-peer --ab-guid <guid> [--peer-id <peer_id>] [--alias <alias>]`

**Bir eş ekleyin, güncelleyin veya silin:**\
`./ab.py --url <url> --token <token> add-peer --ab-guid <guid> --peer-id <peer_id> [--alias <alias>] [--note <note>] [--tags tag1,tag2]`\
`./ab.py --url <url> --token <token> update-peer --ab-guid <guid> --peer-id <peer_id> [--alias <alias>] [--note <note>] [--tags tag1,tag2]`\
`./ab.py --url <url> --token <token> delete-peer --ab-guid <guid> --peer-id <peer_id>`

**Etiket yönetimi:**\
`./ab.py --url <url> --token <token> view-tag --ab-guid <guid>`\
`./ab.py --url <url> --token <token> add-tag --ab-guid <guid> --tag-name <name> [--tag-color 0xFF00FF00]`\
`./ab.py --url <url> --token <token> update-tag --ab-guid <guid> --tag-name <name> --tag-color 0xFFFF0000`\
`./ab.py --url <url> --token <token> delete-tag --ab-guid <guid> --tag-name <name>`

**Erişim kuralı yönetimi:**\
`./ab.py --url <url> --token <token> view-rule --ab-guid <guid>`\
`./ab.py --url <url> --token <token> add-rule --ab-guid <guid> [--rule-type user|group|everyone] [--rule-user <user>] [--rule-group <group>] --rule-permission ro|rw|full`\
`./ab.py --url <url> --token <token> update-rule --rule-guid <rule_guid> --rule-permission rw`\
`./ab.py --url <url> --token <token> delete-rule --rule-guid <rule_guid>`

**Örnek ("mike" kullanıcısı için salt okunur kural ekleyin):**\
`./ab.py --url https://example.com --token <token> add-rule --ab-guid <guid> --rule-user mike --rule-permission ro`

---

#### Strateji Yönetimi (`strategies.py`)

**Yardımı gösterme**\
`./strategies.py -h`

**Tüm stratejileri listeleyin:**\
`./strategies.py --url <url> --token <token> list`

**Belirli bir stratejiyi görüntüleyin:**\
```bash
# By name
./strategies.py --url <url> --token <token> view --name "Default"

# By GUID
./strategies.py --url <url> --token <token> view --guid "01983006-fcca-7c12-9a91-b1df483c6073"
```

**Bir stratejiyi etkinleştirin veya devre dışı bırakın:**\
```bash
./strategies.py --url <url> --token <token> enable --name "StrategyName"
./strategies.py --url <url> --token <token> disable --name "StrategyName"
```

**Stratejiyi cihazlara, kullanıcılara veya cihaz gruplarına atayın:**\
```bash
# Assign to devices (by device ID)
./strategies.py --url <url> --token <token> assign --name "Default" --peers "1849118658,1337348840"

# Assign to users (by username)
./strategies.py --url <url> --token <token> assign --name "Default" --users "admin,user1"

# Assign to device groups (by group name)
./strategies.py --url <url> --token <token> assign --name "Default" --device-groups "device_group1,Production"

# Mixed assignment
./strategies.py --url <url> --token <token> assign \
  --name "Default" \
  --peers "1849118658" \
  --users "admin" \
  --device-groups "device_group1"
```

**Strateji atamasını kaldırın:**\
```bash
# Unassign from devices
./strategies.py --url <url> --token <token> unassign --peers "1849118658,1337348840"

# Unassign from users
./strategies.py --url <url> --token <token> unassign --users "admin"

# Unassign from device groups
./strategies.py --url <url> --token <token> unassign --device-groups "device_group1"
```

**Notlar**
- Betik, kullanıcılar ve cihaz grupları için hem adları hem de GUID'leri destekler
- Cihaz kimlikleri otomatik olarak GUID'ye dönüştürülür
- Tüm atama/atama kaldırma işlemleri aynı anda birden fazla kaynağı hedefleyebilir

**Gerekli izinler**
- `list/view/enable/disable/assign/unassign` komutları **Strategy Permission** gerektirir
- `--peers`, **Device Permission:r** gerektirir (kimlikten GUID sorgusu için)
- `--users`, **User Permission:r** gerektirir (kullanıcı adından GUID sorgusu için)
- `--device-groups`, **Cihaz Grubu İzni:r** gerektirir (adın GUID'ye dönüştürülmesi için)

---

#### Denetim Kayıtları (`audits.py`)

**Yardımı gösterme**\
`./audits.py -h`

**Bağlantı denetim kayıtlarını görüntüleyin:**\
`./audits.py --url <url> --token <token> view-conn [--remote <peer_id>] [--conn-type <type>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Dosya denetim kayıtlarını görüntüleyin:**\
`./audits.py --url <url> --token <token> view-file [--remote <peer_id>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Alarm denetim kayıtlarını görüntüleyin:**\
`./audits.py --url <url> --token <token> view-alarm [--device <device_id>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Konsol denetim kayıtlarını görüntüleyin:**\
`./audits.py --url <url> --token <token> view-console [--operator <username>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Filtreler**\
`--remote`: Eş ID (bağlantı veya dosya denetim kayıtları için)\
`--conn-type`: 0=Uzak Masaüstü, 1=Dosya Aktarımı, 2=Bağlantı Noktası Aktarımı, 3=Kamera Görüntüleme, 4=Terminal\
`--device`: Cihaz Kimliği (alarm denetim kayıtları için)\
`--operator`: Operatör kullanıcı adı (konsol denetim kayıtları için)\
`--created-at`: Yerel saat filtresi, örn. "2025-09-16 14:15:57"\
`--days-ago`: Belirtilen günden daha yeni kayıtları filtreler\
`--page-size` / `--current`: Sayfalama

**Örnek**\
`./audits.py --url https://example.com --token <token> view-conn --remote 123456789 --days-ago 7`


## Bir cihaz arama
1. Cihazlar'a gidin.
2. Cihaz Adı Arama Alanına adı yazın ve `Query` düğmesine tıklayın veya <kbd>Enter</kbd> tuşuna basın.
3. joker karakter kullanmak için arama teriminin başına, sonuna veya her ikisine `%` ekleyin.
