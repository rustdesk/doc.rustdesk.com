---
title: "Synology DSM 7.2"
weight: 20
description: "RustDesk Server OSS'yi Synology DSM 7.2 üzerinde Container Manager ile yükleyin. Güncellenmiş Synology Docker iş akışını, desteklenen model notlarını ve konteyner kurulum adımlarını izleyin."
keywords: ["RustDesk Server OSS", "Synology DSM 7.2", "Container Manager", "sunucu kurulumu"]
---
<!-- For translators: When translating elements like "buttons", don't just translate, please refer actual naming in their interface. -->
RustDesk Server OSS'yi Synology DSM 7.2 üzerinde Container Manager ile yüklemek için bu kılavuzu kullanın.

DSM 7.2 güncellemesinden sonra Synology, "Docker" paketini "Container Manager" olarak yeniden adlandırdı. Bu, yeni bir grafik arayüz getirir ve Docker'ı daha kolay oluşturmanıza olanak tanıyan arayüzünde "docker-compose" ile birlikte gelir.

## DSM 7.2 kılavuzunu ne zaman kullanmalısınız?

Synology NAS'ınız DSM 7.2 çalıştırıyorsa ve RustDesk Server'ı Synology Container Manager ile dağıtmak istiyorsanız bu kılavuzu kullanın. Bu, güncel Synology yoludur ve eski DSM 6 Docker iş akışına göre bakımının yapılması daha kolaydır.

## DSM 7.2 dağıtım kontrol listesi

- NAS modelinizin Container Manager desteklediğini doğrulayın.
- Package Center'dan `Container Manager` öğesini yükleyin.
- RustDesk verileri için kalıcı bir paylaşılan klasör oluşturun.
- Her iki hizmeti de tek bir compose projesinde dağıtın: `hbbs` ve `hbbr`.
- `id_ed25519.pub` değerini alın ve istemcilerinizi yapılandırın.
- Yönlendiricinizde gerekli RustDesk bağlantı noktalarını yönlendirin.

## Desteklenen modeller ve gereksinimler

Container Manager, J serisi gibi bazı düşük uçlu modeller için ARM64 desteği sunar; desteklenen modellerin ayrıntılı listesi için lütfen [Synology web sitesini](https://www.synology.com/en-us/dsm/packages/ContainerManager) kontrol edin.
Çoğu durumda Docker ve RustDesk Server'ı yüklemek için ek RAM yüklemenize gerek olmaz.

## 1. Container Manager'ı (Docker) yükleyin

"Package Center"ı açın, "Container Manager"ı aratın ve yükleyin.

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-7/images/dsm7_install_container_manager_though_package_center.png)

## 2. Klasör oluşturun

"Container Manager"ı yükledikten sonra, `docker` adında bir Paylaşılan Klasör oluşturur; sunucumuzun verilerini buraya koyalım.

File Station'ınızı açın ve `rustdesk-server` adında bir klasör oluşturun (veya istediğiniz bir ad verin). Ardından görseldeki gibi içine `data` adında bir klasör oluşturun.

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-7/images/dsm7_create_required_folders.png)

## 3. Konteyner oluşturun

Container Manager'ınızı açın, Project bölümüne gidin ve Create düğmesine tıklayın.

Proje adını `rustdesk-server` olarak girin ve Kaynağı "Upload compose.yml" yerine "Create compose.yml" olarak değiştirin ve aşağıdaki içeriği kutuya kopyalayın.

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-7/images/dsm7_creating_project_init.png?v2)

```yaml
services:
  hbbs:
    container_name: hbbs
    image: rustdesk/rustdesk-server:latest # Please change this to rustdesk/rustdesk-server-pro:latest if you want to install Pro.
    command: hbbs
    volumes:
      - ./data:/root
    network_mode: host
    depends_on:
      - hbbr
    restart: always

  hbbr:
    container_name: hbbr
    image: rustdesk/rustdesk-server:latest # Please change this to rustdesk/rustdesk-server-pro:latest if you want to install Pro.
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: host
    restart: always

# Because using docker host mode
# Just in case you forgot the ports:
# 21114 TCP for web console, only available in Pro version
# 21115 TCP for NAT type test
# 21116 TCP TCP hole punching
# 21116 UDP heartbeat/ID server
# 21117 TCP relay
```

Lütfen `Web portal settings` adımını atlayın ve işlemi tamamlayın.

## 4. Çalıştığını kontrol edin

File Station'ınızı açın, `docker/rustdesk-server/data` klasörünüzde `id_ed25519` ve `id_ed25519.pub` dosyalarını görmelisiniz. Bunları indirip herhangi bir metin düzenleyici ile açabilir veya [Synology Text Editor](https://www.synology.com/en-us/dsm/packages/TextEditor) kullanabilirsiniz. Bu, RustDesk istemcunuz için gereken genel anahtardır.

Genel anahtar şu şekilde görünecektir:

![](/docs/en/self-host/rustdesk-server-oss/synology/dsm-7/images/dsm7_viewing_public_key_though_syno_text_editor.png)

İstemcinizi kurmak için [buraya](/docs/tr/client) bakın. Yalnızca `ID server` ve `Key` gereklidir. `Relay server` gerekmez çünkü `hbbs` içinde ayarladık, `hbbs` bu bilgiyi otomatik olarak sağlar.

## 5. Yönlendiricinizde port yönlendirmesini ayarlayın

Yönlendiricinizin yönetici web sayfasına gidin, `Port forwarding` ile ilgili her şeyi bulun, `WAN` veya `Firewall` ayarlarında görünmelidir.

Ayarı yine de bulamıyorsanız, Google'da `{Router brand} + port forwarding` veya `{Router model} + port forwarding` araması yapın. Cihazı internet servis sağlayıcınız verdiyse kendisinden yardım isteyin.

Bu gerekli portları açın:
  * Web konsolu için `21114` TCP, yalnızca Pro sürümünde kullanılabilir
  * NAT türü testi için `21115` TCP
  * NAT üzerinden doğrudan bağlantı (hole punching) için `21116` TCP
  * Heartbeat/kimlik sunucusu için `21116` UDP
  * Aktarma için `21117` TCP
