---
title: Linux
weight: 4
description: "RustDesk-Dokumentation zu Linux. Hier finden Sie Anleitungen zur Installation, Konfiguration, Bereitstellung und Fehlerbehebung."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## Welches Linux-Paket sollten Sie verwenden?

| Situation | Bestes Paket |
| --- | --- |
| Ubuntu- oder Debian-basierte Distributionen | `.deb` |
| Fedora- oder CentOS-basierte Distributionen | `.rpm` |
| Arch Linux oder Manjaro | `.pkg.tar.zst` |
| openSUSE | SUSE-spezifisches `.rpm` |
| Portabler Ein-Datei-Einsatz | `AppImage` |
| Sandboxed Desktop-Installation | `Flatpak` |

## Linux-Kurzantworten

- Verwenden Sie nach Moglichkeit das native Paket Ihrer Distribution.
- Wayland-Unterstützung ist seit RustDesk `1.2.0` experimentell. KDE Plasma 6.8 sowie GNOME 50 und neuer bieten keine X11-Sitzung mehr an, dort ist Wayland die einzige Option.
- Für unbeaufsichtigten Zugriff und den Anmeldebildschirm unter Wayland kann RustDesk ab `1.5.4`, installiert aus dem nativen Paket mit laufendem Dienst, den Bildschirm per DRM aufnehmen (Einstellungen → Allgemein → **DRM-Bildschirmaufnahme verwenden**); andernfalls verwenden Sie X11, wo Ihr Desktop es noch anbietet.
- Wenn SELinux erzwingend aktiv ist und `avc: denied` erscheint, folgen Sie der RustDesk-SELinux-Anleitung.

## Installation

### Ubuntu (≥ 18)

```sh
# Bitte ignorieren Sie den falschen Bericht zur Festplattennutzung
sudo apt install -fy ./rustdesk-<version>.deb
```

Für Ubuntu 18.04 führen Sie bitte zuerst die folgenden Schritte für [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883) aus.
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
# Für Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# Für Ubuntu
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

Unter Wayland nimmt RustDesk den Bildschirm über das XDG Desktop Portal und PipeWire auf. Die Unterstützung ist seit Version 1.2.0 experimentell.

- **Die erste Verbindung** zeigt auf dem entfernten Desktop einen Dialog zur Auswahl des freizugebenden Bildschirms, daher muss dort jemand zustimmen. Mit installiertem RustDesk-Dienst wird die Auswahl gespeichert, wenn der Dialog sie behalten darf (KDE aktiviert diese Option standardmäßig; auf anderen Desktops aktivieren Sie sie, falls der Dialog sie anbietet). Der Dialog erscheint erneut, wenn der gespeicherte Bildschirm nicht mehr vorhanden ist oder die Berechtigung entzogen wurde. Sie können die Auswahl unter Einstellungen → Allgemein → **Wayland-Bildschirmauswahl löschen** löschen.
- **Unbeaufsichtigter Zugriff und Anmeldebildschirm:** Ab Version 1.5.4 kann RustDesk, installiert aus dem nativen Paket mit laufendem Dienst, den Bildschirm unter Einstellungen → Allgemein → **DRM-Bildschirmaufnahme verwenden** direkt von der Grafikkarte aufnehmen, ohne Dialog und auch am Anmeldebildschirm. Flatpak und AppImage enthalten das nicht. Es funktioniert eventuell nicht auf jedem Gerät (zum Beispiel bei manchen proprietären NVIDIA-Konfigurationen und virtuellen Maschinen ohne Kernel Mode Setting); dann verwenden Sie X11, wo Ihr Desktop es noch anbietet (siehe unten).
- **Desktops ohne X11:** KDE Plasma 6.8 sowie GNOME 50 und neuer haben keine X11-Sitzung mehr (unter Arch Linux gibt es das Paket `plasma-x11-session` nicht mehr und `gnome-session` liefert nur eine Wayland-Sitzung). Ein Wechsel zu X11 ist dort nicht möglich; nutzen Sie die Punkte oben.

### Der Dialog zur Bildschirmfreigabe erscheint nicht

Wenn die Gegenseite „Bei der Anfrage zur Bildschirmfreigabe auf dem entfernten Gerät ist eine Zeitüberschreitung aufgetreten“ meldet und auf dem entfernten Desktop kein Dialog erscheint, prüfen Sie auf dem entfernten Gerät:

- **Das Portal-Backend hängt nach einem Update.** Ein Systemupdate kann die Bibliotheken des Desktops (Qt bei KDE, GTK bei GNOME) ersetzen, während Sie angemeldet bleiben; das laufende Portal-Backend nutzt noch die alten und kann beim Anzeigen seines Dialogs scheitern. Melden Sie sich ab und wieder an, oder starten Sie das Backend neu:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **Kein Portal-Backend für den Desktop.** Unter Fenstermanagern und minimalen Installationen installieren Sie das Portal-Backend für Ihren Compositor und stellen sicher, dass `WAYLAND_DISPLAY` und `XDG_CURRENT_DESKTOP` in der systemd- und D-Bus-Umgebung des Benutzers ankommen (zum Beispiel mit `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### Server anzeigen

So stellen Sie die Desktop-Sitzung auf X11 um, wo Ihr Desktop noch eine anbietet (ältere Versionen; siehe oben):
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Anmeldebildschirm

Ohne DRM-Bildschirmaufnahme (siehe [Wayland](#x11-required)) ist der Anmeldebildschirm nur erreichbar, wenn er unter X11 läuft. Bei Versionen, deren GDM noch Xorg unterstützt (zum Beispiel Ubuntu 24.04 LTS), entfernen Sie in `/etc/gdm/custom.conf` oder `/etc/gdm3/custom.conf` das Kommentarzeichen vor dieser Zeile, sodass sie lautet:

```ini
WaylandEnable=false
```

Neuere GDM-Versionen laufen nur unter Wayland; verwenden Sie dort die DRM-Bildschirmaufnahme.

{{% notice note %}}
Bitte **neu starten**, damit die oben genannten Änderungen wirksam werden.
{{% /notice %}}

