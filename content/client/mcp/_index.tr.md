---
title: "MCP sunucusu"
description: "Claude veya Codex gibi bir yapay zekâ ajanının RustDesk üzerinden uzak bilgisayarları kontrol etmesini sağlayın. Yerleşik MCP sunucusunu açın, MCP istemcinize ekleyin ve onay ile devralmanın nasıl çalıştığını öğrenin."
keywords: ["RustDesk", "MCP sunucusu", "yapay zekâ ajanı", "uzaktan kontrol"]
weight: 5
---

RustDesk'in yerleşik bir [MCP](https://modelcontextprotocol.io) sunucusu vardır. Böylece Claude veya Codex gibi bir yapay zekâ ajanı, her bağlantıyı onayladıktan sonra RustDesk istemciniz üzerinden uzak bir bilgisayarı görebilir ve yönetebilir.

{{% notice note %}}
MCP sunucusu, `1.5.6` sürümünden itibaren Windows, macOS ve Linux için masaüstü istemcisinin bir parçasıdır. Varsayılan olarak kapalıdır. Uzak bilgisayara standart RustDesk istemcisini kurmanız yeterlidir.
{{% /notice %}}

## Kurulum

### 1. Sunucuyu açın

Ayarlar → Genel bölümünü açın ve **Enable MCP server** seçeneğini işaretleyin. Kart, MCP istemciniz için girdiyi bir kopyalama düğmesiyle birlikte gösterir.

![](/docs/en/client/mcp/images/settings.png)

### 2. RustDesk'i MCP istemcinize ekleyin

Kartta gösterilen komutu kullanın, çünkü yol RustDesk'in nereye kurulduğuna bağlıdır.

**Claude Desktop ve diğer çoğu istemci** karttaki JSON girdisini alır:

```json
{
  "mcpServers": {
    "rustdesk": {
      "command": "/Applications/RustDesk.app/Contents/MacOS/RustDesk",
      "args": ["--mcp"]
    }
  }
}
```

**Claude Code:**

```sh
claude mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

**Codex:**

```sh
codex mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

### 3. Önce RustDesk'i başlatın

MCP istemcisini başlatmadan önce RustDesk'i, sunucu açıkken çalışır durumda tutun. Ardından ajana örneğin şunu sorun: *123456789 adresine bağlan ve yedeğin tamamlanıp tamamlanmadığını kontrol et.*

## Bir bağlantıyı onaylama

RustDesk, ajan bağlantı kurmadan önce onayınızı ister. İletişim kutusu bağlanmak istediği ID'yi belirtir ve 60 saniye sonra süresi dolar.

![](/docs/en/client/mcp/images/request.png)

Uzak bilgisayar bir parola veya iki faktörlü kod istiyorsa bunu RustDesk penceresine girin. Ajan bunu hiç görmez.

Bir araç ayrıca siz kendiniz açtığınız bir oturumun kontrolünü de isteyebilir. Bu da sizin onayınızı gerektirir.

## Kontrolü geri alma

Oturumu ajan kontrol ederken o oturuma yönelik kendi klavye ve fare girişleriniz durdurulur ve bir bildirim çubuğu gösterilir. Ajanı durdurmak ve oturumu kendiniz kullanmak için **Take over** düğmesine tıklayın.

![](/docs/en/client/mcp/images/banner.png)

MCP istemcisini kapatmak kontrolü geri vermez. Devralın veya sunucuyu kapatın.

## Ajanın yapabilecekleri

| Araç | Amaç |
| --- | --- |
| `connect`, `disconnect` | RustDesk ID'si ile bir oturumu açar veya kapatır |
| `list_sessions`, `get_session` | Ajanın açtığı veya kendisine verilen oturumları görüntüler |
| `request_control`, `release_control` | Kontrol ister veya kontrolü geri verir |
| `screenshot` | Uzak ekranı görüntüler (uzak tarafta RustDesk `1.4.0` veya üzeri gerekir) |
| `mouse`, `scroll` | Hareket ettirir, tıklar, sürükler ve kaydırır |
| `type_text`, `paste_text`, `press_key` | Metin girer ve tuşlara basar |
| `remote_action` | Ctrl+Alt+Del gönderir veya ekranı kilitler |

Ekran görüntüleri ve giriş işlemleri yalnızca oturumu ajan kontrol ederken çalışır. Ajan diğer oturumlarınızı veya son ve kayıtlı eş cihazlarınızı görmez.

## Güvenlik

- Herhangi bir ağ bağlantı noktası açılmaz. MCP istemcisi `rustdesk --mcp` başlatır ve bu, çalışan RustDesk'inizle kullanıcı hesabınızın yerel bir kanalı üzerinden iletişim kurar.
- Çalıştırdığınız her program `rustdesk --mcp` başlatabilir; bu nedenle her isteği onaylamadan önce mutlaka okuyun.
- Ajan yalnızca RustDesk ID'si üzerinden, anahtara sahip bir sunucu aracılığıyla bağlanır; böylece uzak bilgisayar doğrulanır ve bağlantı uçtan uca şifrelenir. Doğrudan IP bağlantıları ve anahtarsız kendi sunucunuzda çalıştırılan sunucular reddedilir.
- Uzak ekranda ne görünüyorsa, istemcinizin kullandığı yapay zekâ hizmetine ulaşır. Görmemesi gerekenleri kapatın.
- Oturumu ajan kontrol ederken iki bilgisayar arasındaki pano eşitlemesi sürer.
- Çalıştırdığınız tüm MCP istemcileri aynı RustDesk'e bağlanır, böylece oturumlarını ve verdiğiniz denetimi paylaşırlar.

## Sorun Giderme

| Sorun | Yapılması gereken |
| --- | --- |
| "RustDesk çalışmıyor veya MCP sunucusu kapalı" | RustDesk'i başlatın, sunucuyu açın, ardından MCP istemcinizde sunucuyu yeniden başlatın |
| Oturum `unverified` olarak bildiriliyor | IP adresi yerine RustDesk kimliğini kullanın ve kendi sunucunuznun anahtarını ayarlayın |
| Araç, otomatik işletim sistemi oturum açması ayarlanmış bir bilgisayarı reddediyor | Önce kendiniz bağlanın, ardından araçtan denetim isteyin |
| Araç yazamıyor veya tıklayamıyor | **Görüntüleme kipi**ni kapatın ve uzaktaki bilgisayarda klavye ile fareyi izinli hâle getirin |
| Metin uzaktaki uygulamada görünmüyor | Araçtan `type_text` yerine `paste_text` kullanmasını ya da tersini yapmasını isteyin |
| Windows'ta yönetici olarak çalışan bir MCP istemcisi RustDesk'e ulaşamıyor | MCP istemcisini yönetici ayrıcalıkları olmadan çalıştırın |
| Araç başka bir monitörün ekran görüntüsünü alamıyor | Oturum penceresinde o monitörü seçin |

Taşınabilir Windows çalıştırılabilir dosyası, AppImage ve Flatpak komut olarak kullanılamaz. RustDesk'i `.exe` veya `.msi` yükleyicisiyle ya da yerel Linux paketinden kurun.
