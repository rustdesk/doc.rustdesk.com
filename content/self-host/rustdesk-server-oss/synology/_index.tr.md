---
title: "Synology"
weight: 22
description: "RustDesk Server OSS'yi Synology NAS cihazınıza kurmak için DSM 6 veya DSM 7.2 Container Manager rehberini seçin."
keywords: ["RustDesk Server OSS", "Synology NAS", "Docker", "Container Manager"]
---

RustDesk Server OSS'yi Synology NAS cihazınızda çalıştırmak için DSM sürümünüze uygun rehberi seçin.

Synology, Docker'ı iki farklı paketle sunar. DSM 7.2 ve üzeri için Container Manager rehberini, önceki sürümler için DSM 6 rehberini izleyin.

## Hangi Synology rehberini kullanmalıyım?

| Platform sürümü | En uygun kılavuz |
| --- | --- |
| DSM 7.2 ve üzeri | [Synology DSM 7.2](/docs/tr/self-host/rustdesk-server-oss/synology/dsm-7/) |
| Eski Docker paketini kullanan Synology sistemleri | [Synology DSM 6](/docs/tr/self-host/rustdesk-server-oss/synology/dsm-6/) |

## Synology dağıtım kontrol listesi

1. NAS cihazınızın DSM sürümünü kontrol edin.
2. Bu DSM sürümü için doğru Docker veya Container Manager paketini kurun.
3. Bu pakete uygun RustDesk dağıtım kılavuzunu izleyin.
4. RustDesk için gerekli bağlantı noktalarını açın ve konteyner verilerinin kalıcı bir birimde saklandığını doğrulayın.

Synology'yi Portainer ile kullanıyorsanız lütfen [bu eğitime](https://mariushosting.com/how-to-install-rustdesk-on-your-synology-nas/) bakın.

{{% children depth="3" showhidden="true" %}}
