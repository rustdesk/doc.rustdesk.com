---
title: RustDesk istemcisi
description: "RustDesk'i Windows, macOS, Linux, Android ve iOS cihazlarına kurun. Başka bir cihaza bağlanın ve kendi sunucunuzun ayarlarını girin."
keywords: ["RustDesk istemcisi", "kurulum", "uzak masaüstü", "bağlantı", "ağ ayarları"]
weight: 2
pre: "<b>1. </b>"
---

RustDesk istemcisiyle başka bir cihaza bağlanabilir veya cihazınıza gelen uzak masaüstü bağlantılarını kabul edebilirsiniz. İstemci, RustDesk'in genel sunucularıyla ya da kendi RustDesk Server OSS veya Pro sunucunuzla çalışır.

{{% notice note %}}
İngilizce kaynaklar arasında [Linux rehberi](https://rustdesk.com/blog/rustdesk-for-linux), [Android ve iOS üzerinden uzaktan kontrol](https://rustdesk.com/blog/rustdesk-remote-control-android-ios) ve [ücretsiz uzak masaüstü yazılımları](https://rustdesk.com/blog/best-free-remote-desktop-software) bulunur.
{{% /notice %}}

## Desteklenen platformlar

Windows, macOS, Linux, Android, iOS ve web tarayıcısı üzerinden RustDesk kullanabilirsiniz. iPhone ve iPad ile başka cihazları kontrol edebilirsiniz ancak bu cihazları uzaktan kontrol edemezsiniz. Linux için dağıtıma özgü paketlerin yanı sıra AppImage ve Flatpak seçenekleri vardır.

## Kurulum

İşletim sisteminize uygun dosyayı [GitHub sürümleri](https://github.com/rustdesk/rustdesk/releases/latest) sayfasından indirin.

### Windows

`.exe` dosyasını çalıştırın. Kullanıcı etkileşimi olmadan kurmak için yükleyiciyi `--silent-install` seçeneğiyle başlatın. Kurumsal dağıtım için [Windows rehberine](/docs/tr/client/windows/) bakın.

### macOS

`.dmg` dosyasını açın ve RustDesk'i Uygulamalar klasörüne sürükleyin. Uygulamanın çalışmasına izin verin. Kurulumu tamamlamak için pencerenin solundaki yönergeleri izleyin. [macOS rehberi](/docs/tr/client/mac/) gerekli izinleri açıklar.

### Linux

Paketi GitHub'dan veya dağıtımınızın deposundan edinebilirsiniz. Aşağıdaki komutlarda dosya adını indirdiğiniz paketin adıyla değiştirin.

#### Debian tabanlı dağıtımlar (Ubuntu 16 ve üzeri, Linux Mint)

```sh
sudo apt install -fy ./rustdesk-<version>.deb
```

#### Red Hat tabanlı dağıtımlar (CentOS, Fedora 18 ve üzeri, Rocky Linux)

```sh
sudo yum localinstall ./rustdesk-<version>.rpm
```

#### Arch Linux ve Manjaro

```sh
sudo pacman -U ./rustdesk-<version>.pkg.tar.zst
```

#### openSUSE Leap 15.0 ve üzeri

```sh
sudo zypper install --allow-unsigned-rpm ./rustdesk-<version>-suse.rpm
```

#### Nix ve NixOS 22.05 ve üzeri

Aşağıdaki iki komut için Nix ayarlarında `nix-command` ve `flakes` özelliklerini etkinleştirin.

RustDesk'i geçici bir kabukta kullanmak için şu komutu çalıştırın.

```sh
nix shell nixpkgs#rustdesk
```

Geçerli kullanıcının profiline kurmak için şu komutu çalıştırın.

```sh
nix profile install nixpkgs#rustdesk
```

NixOS'ta tüm kullanıcılar için kurulum yapacaksanız `configuration.nix` dosyasındaki paket listesine `rustdesk` ekleyin ve `sudo nixos-rebuild switch` komutunu çalıştırın. Yapılandırmanız `/etc/nixos/flake.nix` dosyasını kullanıyorsa bunun yerine `sudo nixos-rebuild switch --flake /etc/nixos` komutunu çalıştırın.

```nix
environment.systemPackages = with pkgs; [
  # Diğer paketler
  rustdesk
];
```

### Android

GitHub'dan APK dosyasını indirip kurun. Ayrıntılar için [Android rehberine](/docs/tr/client/android/) bakın.

### iOS ve iPadOS

Uygulamayı [App Store'dan](https://apps.apple.com/us/app/rustdesk-remote-desktop/id1581225015) indirin.

## Bağlantı kurma

RustDesk'i kurduğunuzda veya kurulum yapmadan çalıştırdığınızda uygulama genel sunuculara bağlanır. Pencerenin altındaki durum iletisi (1) bağlantıya hazır olduğunuzu gösterir. Sol üstte cihaz kimliğinizi (2) ve tek kullanımlık parolanızı (3) görebilirsiniz. Başka bir bilgisayara bağlanmak için o bilgisayarın kimliğini sağdaki alana (4) girin.

![RustDesk ana penceresindeki kimlik, parola ve bağlantı alanları](/docs/en/client/images/client.png)

Ayarları açmak için kimliğinizin sağındaki üç noktalı menüye (5) tıklayın.

- **Genel** bölümünde hizmeti, temayı, donanım kodeğini, sesi, kaydı ve dili ayarlayabilirsiniz.
- **Güvenlik** bölümünde uzak kullanıcının izinlerini, parola seçeneklerini, cihaz kimliğini ve gelişmiş güvenlik ayarlarını yönetebilirsiniz.
- **Ağ** bölümünde kendi sunucunuzu ve vekil sunucuyu yapılandırabilirsiniz.
- **Görüntü** bölümünde uzak oturumların görüntü ayarlarını ve pano eşitleme gibi varsayılanları değiştirebilirsiniz.
- **Hesap** bölümünde Pro sunucusunun API'sinde oturum açabilirsiniz.
- **Hakkında** bölümünde yazılım bilgilerini görebilirsiniz.

## Kendi sunucunuza bağlanma

RustDesk Server Pro kullanıyorsanız şifreli yapılandırma dizesini `--config` ile içe aktarabilirsiniz. Terminalde RustDesk'in kurulu olduğu dizine geçin. Windows'ta bu dizin genellikle `C:\Program Files\RustDesk`, Linux'ta ise `/usr/bin` olur. Windows'ta `rustdesk.exe --config your-encrypted-string` komutundaki `your-encrypted-string` bölümünü kendi dizenizle değiştirin.

Ayarları elle girmek için aşağıdaki adımları izleyin.

1. **Ayarlar** menüsünü açın.
2. **Ağ** bölümüne gidin.
3. Ağ ayarlarının kilidini açın.
4. Kimlik sunucusu adresini ve sunucunun ortak anahtarını girin. Gerekiyorsa aktarma sunucusunu ve Pro sürümünde API sunucusunu belirtin.

![Kimlik ve aktarma sunucusu ayarları](/docs/en/client/images/network-settings.png)

Elle yapılandırdığınız bir istemcinin kullanıcı klasöründeki `RustDesk2.toml` dosyasını başka bir istemciye `--import-config` ile aktarabilirsiniz.

## Komut satırı seçenekleri

- `--password` kalıcı parola belirler.
- `--get-id` cihaz kimliğini gösterir.
- `--set-id` cihaz kimliğini değiştirir. Kimlik bir harfle başlamalıdır.
- `--silent-install` Windows'ta kullanıcı etkileşimi olmadan kurulum yapar.

Diğer seçenekleri [kaynak kodunda](https://github.com/rustdesk/rustdesk/blob/bdc5cded221af9697eb29aa30babce75e987fcc9/src/core_main.rs#L242) bulabilirsiniz.

{{% children depth="3" showhidden="true" %}}
