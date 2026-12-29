---
title: "Synology DSM 6"
weight: 22
description: "Synology DSM 6 üzerinde Docker ile RustDesk Server OSS'yi kurun. Eski Synology sistemlerinde konteyner kurulumu, bağlantı noktası eşleme ve kalıcı veri için DSM 6 iş akışını izleyin."
keywords: ["RustDesk Server OSS", "Synology DSM 6", "Docker", "sunucu kurulumu"]
---

Eski NAS sistemlerinde Docker ile RustDesk Server OSS'yi Synology DSM 6 üzerinde kurmak için bu kılavuzu kullanın.

> Üçüncü taraflardan güncel bir alternatif eğitim [burada](https://mariushosting.com/how-to-install-rustdesk-on-your-synology-nas/).

Bu eğitim en son DSM v6 ve v7 sürümlerine dayanmaktadır.

{{% notice note %}}
DSM 7.2 güncellemesinden sonra Docker, yeni "Container Manager" olarak yükseltildi, lütfen bunun yerine [bu makaleyi](/docs/tr/self-host/rustdesk-server-oss/synology/dsm-7) kontrol edin.
{{% /notice %}}

## DSM 6 kılavuzunu ne zaman kullanmalısınız?

Bu kılavuzu yalnızca Synology NAS'ınız hâlâ DSM 6 üzerindeyse ve RustDesk Server OSS'yi eski Docker paketi aracılığıyla dağıtıyorsanız kullanın. NAS'ınız zaten DSM 7.2 üzerindeyse bunun yerine Container Manager kılavuzunu kullanın.

## DSM 6 dağıtım kontrol listesi

- NAS'ınızın hâlâ DSM 6 çalıştırdığını doğrulayın.
- Package Center'dan Synology `Docker` paketini kurun.
- RustDesk verileri ve anahtarları için kalıcı bir ana bilgisayar klasörü oluşturun.
- Her iki `hbbs` ve `hbbr` hizmetini ana bilgisayar ağuyla ve otomatik yeniden başlatma etkinleştirilmiş şekilde çalıştırın.
- Konteynerler başladıktan sonra `id_ed25519.pub` değerini alın.

## Docker'ı kurun

| Package Center'ı açın | Docker'ı kurun |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/package-manager.png) | ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/docker.png) |

## RustDesk Server'ı kurun

| Docker kayıt defterinde rustdesk-server arayın ve çift tıklayarak kurun | rustdesk-server görüntüsü kurulur, rustdesk-server konteynerini oluşturmak için çift tıklayın |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/pull-rustdesk-server.png) | ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/rustdesk-server-installed.png) |

## hbbs konteynerini oluşturun

Yukarıda belirtildiği gibi, yeni bir konteyner oluşturmak için rustdesk-server görüntüsüne çift tıklayın ve adını `hbbs` olarak ayarlayın.
![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/hbbs.png)

Yukarıdaki `Advanced Settings` seçeneğine tıklayın.

- `Enable auto-restart` seçeneğini etkinleştirin.
![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/auto-restart.png)

- `Use the same network as Docker Host` seçeneğini etkinleştirin. Ana bilgisayar ağı hakkında daha fazla bilgi için lütfen [buraya](/docs/tr/self-host/rustdesk-server-oss/docker/#net-host) bakın.
![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/host-net.png)

- Bir ana bilgisayar dizinini (ör. `/home/rustdesk/`) `/root` konumuna bağlayın; hbbs bu dizinde yeniden başlatmalarda kalıcı olması gereken bazı dosyaları (veritabanı ve `key` dosyaları) oluşturacaktır.

| Bağlama noktası | Ana bilgisayar dizininde oluşturulan dosyalar |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/mount.png) | ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/mounted-dir.png) |

- Komutu ayarlayın
{{% notice note %}}
Synology işletim sistemi Debian tabanlıdır, bu nedenle ana bilgisayar ağı (--net=host) sorunsuz çalışır ve `-p` seçeneğiyle bağlantı noktalarını eşleştirmenize gerek yoktur.

{{% /notice %}}

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/hbbs-cmd.png?v3)

- Tamamlandı

## hbbr konteynerini oluşturun

Lütfen yukarıdaki `hbbs` adımlarını tekrarlayın, ancak konteynerin adını `hbbr` ve komutu (Set Command Step için) `hbbr` olarak ayarlayın.

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/hbbr-config.png)

## hbbr/hbbs konteynerleri

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/containers.png)

| Konteynere çift tıklayın ve günlüğü kontrol edin | hbbs/hbbr hizmetlerinin ana bilgisayar ağını kullandığını iki kez doğrulayın |
| --- | --- |
| ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/log.png) | ![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-6/images/network-types.png) |

## Anahtarınızı alın

File Station'ı kullanarak önceden kurduğunuz klasöre gidin, `id_ed25519.pub` dosyasını indirin ve anahtarınızı görüntülemek için bir metin düzenleyiciyle açın.
