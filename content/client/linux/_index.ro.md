---
title: Linux
weight: 4
description: "Documentație RustDesk pentru Linux. Găsiți ghiduri de instalare, configurare, implementare și depanare."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## Ce pachet Linux ar trebui să folosești?

| Situație | Cel mai bun pachet |
| --- | --- |
| Distribuții bazate pe Ubuntu sau Debian | `.deb` |
| Distribuții bazate pe Fedora sau CentOS | `.rpm` |
| Arch Linux sau Manjaro | `.pkg.tar.zst` |
| openSUSE | `.rpm` specific SUSE |
| Utilizare portabilă într-un singur fișier | `AppImage` |
| Instalare desktop izolată | `Flatpak` |

## Răspunsuri rapide pentru Linux

- Folosește pachetul nativ al distribuției tale ori de câte ori este posibil.
- Suportul pentru Wayland este experimental începând cu RustDesk `1.2.0`. KDE Plasma 6.8 și GNOME 50 și versiunile ulterioare nu mai oferă o sesiune X11, așa că acolo Wayland este singura opțiune.
- Pentru acces nesupravegheat și ecranul de autentificare pe Wayland, RustDesk `1.5.4` sau mai nou, instalat din pachetul nativ cu serviciul pornit, poate captura ecranul prin DRM (Setări → General → **Folosește captura de ecran DRM**); altfel folosiți X11 acolo unde desktopul îl mai oferă.
- Dacă SELinux este în enforcing și vezi `avc: denied`, urmează ghidul SELinux RustDesk.

## Instalare

### Ubuntu (≥ 18)

```sh
# vă rugăm să ignorați raportul incorect de utilizare a discului
sudo apt install -fy ./rustdesk-<version>.deb
```

Pentru Ubuntu 18.04, rulați mai întâi pașii de mai jos pentru [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883).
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
# Pentru Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# Pentru Ubuntu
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

Pe Wayland, RustDesk capturează ecranul prin XDG Desktop Portal și PipeWire. Suportul este experimental începând cu versiunea 1.2.0.

- **Prima conexiune** afișează pe desktopul de la distanță un dialog pentru alegerea ecranului partajat, așa că cineva trebuie să fie acolo pentru a-l accepta. Cu serviciul RustDesk instalat, alegerea este reținută dacă dialogul are voie să o păstreze (KDE bifează această opțiune implicit; pe alte desktopuri, activați-o dacă dialogul o oferă). Dialogul apare din nou dacă ecranul salvat nu mai există sau permisiunea a fost retrasă. Puteți șterge alegerea din Setări → General → **Șterge selecția de ecran Wayland**.
- **Acces nesupravegheat și ecranul de autentificare:** începând cu versiunea 1.5.4, RustDesk instalat din pachetul nativ, cu serviciul pornit, poate captura ecranul direct de pe placa grafică din Setări → General → **Folosește captura de ecran DRM**, fără dialog, inclusiv la ecranul de autentificare. Flatpak și AppImage nu includ acest lucru. Este posibil să nu funcționeze pe orice dispozitiv (de exemplu unele configurații NVIDIA proprietare și mașini virtuale fără kernel mode setting); în acest caz, folosiți X11 acolo unde desktopul îl mai oferă (vezi mai jos).
- **Desktopuri fără X11:** KDE Plasma 6.8 și GNOME 50 și versiunile ulterioare nu mai au sesiune X11 (pe Arch Linux pachetul `plasma-x11-session` a dispărut, iar `gnome-session` oferă doar o sesiune Wayland). Acolo trecerea la X11 nu este posibilă; folosiți punctele de mai sus.

### Dialogul de partajare a ecranului nu apare

Dacă partea de la distanță raportează „Cererea de partajare a ecranului a expirat pe dispozitivul de la distanță” și pe desktopul de la distanță nu apare niciun dialog, verificați următoarele pe dispozitivul de la distanță:

- **Backend-ul portalului se blochează după o actualizare.** O actualizare de sistem poate înlocui bibliotecile desktopului (Qt pentru KDE, GTK pentru GNOME) cât timp rămâneți autentificat; backend-ul portalului care rulează folosește încă bibliotecile vechi și poate eșua când își afișează dialogul. Deconectați-vă și autentificați-vă din nou sau reporniți backend-ul:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **Niciun backend de portal pentru desktop.** Pe managere de ferestre și instalări minimale, instalați backend-ul de portal pentru compositorul dvs. și asigurați-vă că `WAYLAND_DISPLAY` și `XDG_CURRENT_DESKTOP` ajung în mediul systemd și D-Bus al utilizatorului (de exemplu cu `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### Server de afișare

Pentru a trece sesiunea desktop la X11, acolo unde desktopul mai oferă una (versiuni mai vechi; vezi mai sus):
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Ecranul de autentificare

Fără captura de ecran DRM (vezi [Wayland](#x11-required)), ecranul de autentificare este accesibil doar când rulează pe X11. Pe versiunile al căror GDM mai suportă Xorg (de exemplu Ubuntu 24.04 LTS), decomentați această linie în `/etc/gdm/custom.conf` sau `/etc/gdm3/custom.conf`, astfel încât să arate:

```ini
WaylandEnable=false
```

Versiunile mai noi de GDM rulează doar pe Wayland; acolo folosiți captura de ecran DRM.

{{% notice note %}}
Vă rugăm **reporniți** sistemul pentru ca modificările de mai sus să aibă efect.
{{% /notice %}}

