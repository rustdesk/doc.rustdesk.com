---
title: "Linux"
description: "Ubuntu, Fedora, CentOS, Arch, openSUSE ve NixOS dahil olmak üzere Linux dağıtımlarına RustDesk'i kurun. Wayland notlarını, AppImage ve Flatpak seçeneklerini ve SELinux sorun giderme adımlarını inceleyin."
keywords: ["RustDesk", "Linux", "Wayland", "X11"]
weight: 4
---

Bu Linux kılavuzunu kullanarak RustDesk'i başlıca dağıtımlara kurun, Wayland ve oturum açma ekranı kısıtlamalarını inceleyin ve SELinux ilkesi engellemeleri gibi yaygın izin sorunlarını giderin.

{{% notice note %}}
Ayrıca genel bakış kılavuzuna da göz atın: [RustDesk for Linux](https://rustdesk.com/blog/rustdesk-for-linux).
{{% /notice %}}

## Hangi Linux paketini kullanmalısınız?

| Durum | En uygun paket |
| --- | --- |
| Ubuntu veya Debian tabanlı sistemler | `.deb` |
| Fedora veya CentOS tabanlı sistemler | `.rpm` |
| Arch Linux veya Manjaro | `.pkg.tar.zst` |
| openSUSE | SUSE'ye özel `.rpm` |
| Taşınabilir tek dosya kullanımı | `AppImage` |
| Yalıtılmış masaüstü ortamı (sandbox) | `Flatpak` |

## Linux hakkında kısa bilgiler

- Mümkünse dağıtımınıza özgü paketi kullanın.
- Wayland desteği RustDesk `1.2.0` sürümünden beri deneyseldir. KDE Plasma 6.8 ve GNOME 50 ve sonraki sürümlerde artık X11 oturumu sunulmadığından Wayland tek seçenektir.
- Gözetimsiz erişim ve Wayland'de oturum açma ekranı için RustDesk `1.5.4` veya sonraki sürümde, yerel paketten kurulu ve hizmeti çalışan durumda iken ekran, DRM ile yakalanabilir (Ayarlar → Genel → **DRM ekran yakalamayı kullan**); aksi halde masaüstünüzde hâlâ sunulan X11'i kullanın.
- SELinux etkinse ve `avc: denied` hatası alıyorsanız sorunu yeniden oluşturun. `sudo ausearch -m AVC,USER_AVC -ts recent -i` ile son kayıtları inceleyin. RustDesk işlemiyle ilgili kayıtlarda engellenen dosyayı ve izni belirleyin. SELinux'u kapatmadan önce [Red Hat'in sorun giderme kılavuzuna](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/troubleshooting-problems-related-to-selinux_using-selinux) göre dosya etiketlerini ve ilke ayarlarını kontrol edin.

## Kurulum

### Ubuntu (≥ 18)

```sh
# please ignore the wrong disk usage report
sudo apt install -fy ./rustdesk-<version>.deb
```

Ubuntu 18.04 için lütfen önce aşağıdaki adımları [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883) gerçekleştirin.
```sh
sudo apt install software-properties-common
sudo add-apt-repository ppa:pipewire-debian/pipewire-upstream
sudo apt update
```

### CentOS/Fedora (≥ 28)

```sh
sudo yum localinstall ./rustdesk-<version>.rpm
```

### Arch Linux/Manjaro

```sh
sudo pacman -U ./rustdesk-<version>.pkg.tar.zst
```

### openSUSE (≥ Leap 15.0)

```sh
sudo zypper install --allow-unsigned-rpm ./rustdesk-<version>-suse.rpm
```

### AppImage

İndirdiğiniz dosyanın bulunduğu dizinde çalışın. Aşağıdaki örneklerde dosya adını indirdiğiniz sürüme göre değiştirin.

Fedora:

```sh
sudo yum install libnsl
chmod +x rustdesk.AppImage
./rustdesk.AppImage
```

Ubuntu 22.04 (Ubuntu 24.04 ve sonrasında `libfuse2` yerine `libfuse2t64` kullanın):

```sh
sudo apt install libfuse2
chmod +x rustdesk.AppImage
./rustdesk.AppImage
```

### Flatpak

```sh
flatpak --user remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak --user install ./rustdesk-<version>.flatpak
flatpak run com.rustdesk.RustDesk
```

<!-- The app links here as #x11-required (doc_fix_wayland). -->
<a id="x11-required"></a>

## Wayland

Wayland üzerinde RustDesk ekranı XDG Desktop Portal ve PipeWire aracılığıyla yakalar. Destek 1.2.0 sürümünden beri deneyseldir.

- **İlk bağlantı** uzak masaüstünde paylaşılacak ekranı seçmenizi isteyen bir iletişim penceresi gösterir; bu nedenle birinin orada onaylaması gerekir. RustDesk hizmeti kuruluysa, iletişim penceresi bunu saklamaya izin verilirse seçim hatırlanır (KDE bu seçeneği varsayılan olarak işaretler; diğer masaüstlerinde iletişim penceresi sunuyorsa açın). Kaydedilen ekran artık yoksa veya izin geri çekildiyse iletişim penceresi yeniden görünür. Seçimi Ayarlar → Genel → **Wayland ekran seçimini temizle** altında temizleyebilirsiniz.
- **Gözetimsiz erişim ve oturum açma ekranı:** 1.5.4 sürümünden itibaren, yerel paketten kurulan ve hizmeti çalışan RustDesk, Ayarlar → Genel → **DRM ekran yakalamayı kullan** ile ekranı doğrudan ekran kartından, iletişim penceresi olmadan ve oturum açma ekranında dahil olmak üzere yakalayabilir. Flatpak ve AppImage bu özelliği içermez. Her cihazda çalışmayabilir (örneğin bazı özel NVIDIA kurulumlarında ve çekirdek mod ayarı olmayan sanal makinelerde); çalışmazsa masaüstünüzde hâlâ sunulan X11'i kullanın (aşağıya bakın).
- **X11'i olmayan masaüstleri:** KDE Plasma 6.8 ve GNOME 50 ve sonraki sürümlerde artık X11 oturumu yoktur (Arch Linux'ta `plasma-x11-session` paketi kaldırılmıştır ve `gnome-session` yalnızca Wayland oturumu sunar). Orada X11'e geçmek bir seçenek değildir; yukarıdaki maddeleri kullanın.

### Ekran paylaşımı iletişim penceresi görünmüyor

Uzak tarafta "The screen sharing request timed out on the remote device" hatası bildiriliyorsa ve uzak masaüstünde hiçbir iletişim penceresi görünmüyorsa, uzak cihazda şunları denetleyin:

- **Güncelleme sonrası portal arka ucu takılı kaldı.** Sistem güncellemesi, siz oturum açıkken masaüstünün kütüphanelerini (KDE için Qt, GNOME için GTK) değiştirebilir; çalışan portal arka ucu hâlâ eskilerini kullanır ve iletişim penceresini çizerken başarısız olabilir. Oturumu kapatıp yeniden açın veya arka ucu yeniden başlatın:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **Masaüstü için portal arka ucu yok.** Pencere yöneticilerinde ve minimal kurulumlarda, kompozitörünüz için portal arka ucunu kurun ve `WAYLAND_DISPLAY` ile `XDG_CURRENT_DESKTOP` değerlerinin kullanıcının systemd ve D-Bus ortamına ulaştığından emin olun (örneğin `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP` ile).

## X11

### Görüntü Sunucusu

Masaüstü oturumunu, masaüstünüzde hâlâ sunulan X11'e geçirin (daha eski sürümler; yukarıya bakın):
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) |
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) |
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Oturum Açma Ekranı

DRM ekran yakalama olmadan ([Wayland](#x11-required)) oturum açma ekranına yalnızca X11 üzerinde çalışıyorsa erişilebilir. GDM'si hâlâ Xorg destekleyen sürümlerde (örneğin Ubuntu 24.04 LTS) `/etc/gdm/custom.conf` veya `/etc/gdm3/custom.conf` içindeki bu satırın yorumunu kaldırın ve şöyle olsun:

```ini
WaylandEnable=false
```

Daha yeni GDM sürümleri yalnızca Wayland üzerinde çalışır; orada DRM ekran yakalamayı kullanın.

{{% notice note %}}
Yukarıdaki değişikliklerin etkili olması için lütfen **yeniden başlatın**.
{{% /notice %}}
