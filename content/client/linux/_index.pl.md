---
title: Linux
weight: 4
description: "Dokumentacja RustDesk dotycząca Linux. Zawiera instrukcje instalacji, konfiguracji, wdrażania i rozwiązywania problemów."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## Którego pakietu Linux użyć?

| Sytuacja | Najlepszy pakiet |
| --- | --- |
| Dystrybucje oparte na Ubuntu lub Debianie | `.deb` |
| Dystrybucje oparte na Fedorze lub CentOS | `.rpm` |
| Arch Linux lub Manjaro | `.pkg.tar.zst` |
| openSUSE | `.rpm` specyficzny dla SUSE |
| Przenośne użycie w jednym pliku | `AppImage` |
| Izolowana instalacja desktopowa | `Flatpak` |

## Szybkie odpowiedzi dla Linuksa

- Gdy to możliwe, używaj natywnego pakietu swojej dystrybucji.
- Obsługa Waylanda jest eksperymentalna od RustDesk `1.2.0`. KDE Plasma 6.8 oraz GNOME 50 i nowsze nie oferują już sesji X11, więc tam Wayland jest jedyną opcją.
- Do dostępu nienadzorowanego i ekranu logowania w Waylandzie RustDesk `1.5.4` lub nowszy, zainstalowany z natywnego pakietu z działającą usługą, może przechwytywać ekran przez DRM (Ustawienia → Ogólne → **Użyj przechwytywania ekranu przez DRM**); w przeciwnym razie użyj X11 tam, gdzie Twoje środowisko nadal go oferuje.
- Jeśli SELinux działa w trybie enforcing i widzisz `avc: denied`, skorzystaj z przewodnika SELinux RustDesk.

## Instalacja

### Ubuntu (≥ 18)

```sh
# zignoruj błędny raport o zużyciu miejsca na dysku
sudo apt install -fy ./rustdesk-<version>.deb
```

Dla Ubuntu 18.04 wykonaj poniższe polecenia w celu konfiguracji [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883).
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

```sh
# Dla Fedory
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# Dla Ubuntu
sudo yum install libfuse2
./rustdesk-<version>.AppImage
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

W Waylandzie RustDesk przechwytuje ekran przez XDG Desktop Portal i PipeWire. Obsługa jest eksperymentalna od wersji 1.2.0.

- **Pierwsze połączenie** wyświetla na zdalnym pulpicie okno wyboru udostępnianego ekranu, więc ktoś musi tam być, aby je zaakceptować. Przy zainstalowanej usłudze RustDesk wybór jest zapamiętywany, jeśli okno pozwala go zachować (KDE domyślnie zaznacza tę opcję; w innych środowiskach włącz ją, jeśli okno ją oferuje). Okno pojawia się ponownie, jeśli zapisany ekran już nie istnieje lub uprawnienie zostało cofnięte. Wybór możesz wyczyścić w Ustawienia → Ogólne → **Wyczyść wybór ekranu Wayland**.
- **Dostęp nienadzorowany i ekran logowania:** od wersji 1.5.4 RustDesk zainstalowany z natywnego pakietu, z działającą usługą, może przechwytywać ekran bezpośrednio z karty graficznej w Ustawienia → Ogólne → **Użyj przechwytywania ekranu przez DRM**, bez okna wyboru, także na ekranie logowania. Flatpak i AppImage tego nie zawierają. Może to nie działać na każdym urządzeniu (na przykład w niektórych konfiguracjach z zamkniętym sterownikiem NVIDIA i w maszynach wirtualnych bez kernel mode setting); w takim przypadku użyj X11 tam, gdzie Twoje środowisko nadal go oferuje (patrz niżej).
- **Środowiska bez X11:** KDE Plasma 6.8 oraz GNOME 50 i nowsze nie mają już sesji X11 (w Arch Linux pakiet `plasma-x11-session` zniknął, a `gnome-session` dostarcza tylko sesję Wayland). Przejście na X11 nie jest tam możliwe; skorzystaj z punktów powyżej.

### Okno udostępniania ekranu się nie pojawia

Jeśli strona zdalna zgłasza „Upłynął limit czasu żądania udostępnienia ekranu na urządzeniu zdalnym”, a na zdalnym pulpicie nie pojawia się żadne okno, sprawdź na urządzeniu zdalnym:

- **Backend portalu zawiesza się po aktualizacji.** Aktualizacja systemu może podmienić biblioteki środowiska (Qt w KDE, GTK w GNOME), gdy pozostajesz zalogowany; działający backend portalu nadal używa starych i może zawieść przy wyświetlaniu okna. Wyloguj się i zaloguj ponownie albo uruchom backend ponownie:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **Brak backendu portalu dla środowiska.** W menedżerach okien i minimalnych instalacjach zainstaluj backend portalu dla swojego kompozytora i upewnij się, że `WAYLAND_DISPLAY` i `XDG_CURRENT_DESKTOP` trafiają do środowiska systemd i D-Bus użytkownika (na przykład poleceniem `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### Serwer wyświetlania

Aby przełączyć sesję pulpitu na X11, tam gdzie Twoje środowisko nadal ją oferuje (starsze wydania; patrz wyżej):
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Ekran logowania

Bez przechwytywania ekranu przez DRM (patrz [Wayland](#x11-required)) ekran logowania jest dostępny tylko wtedy, gdy działa w X11. W wydaniach, w których GDM nadal obsługuje Xorg (na przykład Ubuntu 24.04 LTS), usuń znak komentarza z tej linii w `/etc/gdm/custom.conf` lub `/etc/gdm3/custom.conf`, aby brzmiała:

```ini
WaylandEnable=false
```

Nowsze wydania GDM działają tylko w Waylandzie; tam użyj przechwytywania ekranu przez DRM.

{{% notice note %}}
**Uruchom ponownie** system aby powyższe zmiany weszły w życie.
{{% /notice %}}

