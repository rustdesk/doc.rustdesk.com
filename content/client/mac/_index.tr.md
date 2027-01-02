---
title: macOS
description: "RustDesk'i Mac'inize kurun. Uzaktan kontrol için erişilebilirlik, ekran kaydı ve giriş izleme izinlerini yapılandırın."
keywords: ["RustDesk Mac", "macOS", "ekran kaydı", "erişilebilirlik", "giriş izleme"]
weight: 3
---

## Kurulum

`.dmg` dosyasını açın ve RustDesk'i Uygulamalar klasörüne sürükleyin.

![RustDesk'i Uygulamalar klasörüne taşıma](/docs/en/client/mac/images/dmg.png)

Çalışan tüm RustDesk pencerelerini kapatın. Menü çubuğundaki RustDesk hizmetinden de çıkın.

![Menü çubuğundan RustDesk hizmetini kapatma](/docs/en/client/mac/images/tray.png)

## RustDesk'in çalışmasına izin verme

Gatekeeper uygulamayı engellerse macOS güvenlik ayarlarını açın.

| Değişiklik yapmak için kilidi açın | App Store ve kimliği belirlenmiş geliştiriciler seçeneğini seçin |
| --- | --- |
| ![Kilit simgesi](/docs/en/client/mac/images/allow2.png) | ![Uygulama kaynakları](/docs/en/client/mac/images/allow.png) |

## Gerekli izinler

| İzin | Ne işe yarar? |
| --- | --- |
| Erişilebilirlik | RustDesk'in klavyeyi ve fareyi kontrol etmesini sağlar. |
| Ekran Kaydı | RustDesk'in ekran görüntüsünü uzak cihaza iletmesini sağlar. |
| Giriş İzleme | Yerel klavye veya fare girdileri algılanmıyorsa gerekebilir. |

RustDesk sizi ilgili ayarlar penceresine yönlendirir. **Erişilebilirlik** ve **Ekran Kaydı** izinlerini verin.

| RustDesk penceresi | Sistem ayarları |
| --- | --- |
| ![İzin uyarısı](/docs/en/client/mac/images/acc.png) | ![Erişilebilirlik izni](/docs/en/client/mac/images/acc3.png?v2) |

{{% notice note %}}
Yerel Mac'te klavye veya fare girdileri hâlâ algılanmıyorsa **Giriş İzleme** iznini etkinleştirin. [GitHub'daki açıklamaya (İngilizce)](https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923) bakın. 1.2.4 sürümünde araç çubuğundaki klavye simgesine tıklayıp `Input source 2` seçeneğini de deneyebilirsiniz.
{{% /notice %}}

## İzin uyarısı devam ederse

1. Erişilebilirlik ayarlarında RustDesk'i seçin ve `-` düğmesiyle listeden çıkarın.
2. `+` düğmesine tıklayın ve Uygulamalar klasöründen RustDesk'i yeniden seçin.
3. Aynı işlemi Ekran Kaydı için tekrarlayın. Değişiklikler hemen uygulanmazsa Mac'i yeniden başlatın.

| Uygulamayı kaldırıp yeniden ekleme | RustDesk'i seçme |
| --- | --- |
| ![Eksi ve artı düğmeleri](/docs/en/client/mac/images/acc2.png) | ![Uygulama seçimi](/docs/en/client/mac/images/add.png?v2) |

![Ekran Kaydı izni](/docs/en/client/mac/images/screen.png?v2)

[3261 numaralı kayıtta (İngilizce)](https://github.com/rustdesk/rustdesk/issues/3261) izinleri `tccutil` ile sıfırlamanın tek başına yeterli olmadığı ve yeniden başlatma gerektiği belirtiliyor.
