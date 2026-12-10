---
title: Linux 
weight: 4
description: "Documentazione RustDesk su Linux. Consulta le guide per installazione, configurazione, distribuzione e risoluzione dei problemi."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## Quale pacchetto Linux dovresti usare?

| Situazione | Pacchetto migliore |
| --- | --- |
| Distribuzioni basate su Ubuntu o Debian | `.deb` |
| Distribuzioni basate su Fedora o CentOS | `.rpm` |
| Arch Linux o Manjaro | `.pkg.tar.zst` |
| openSUSE | `.rpm` specifico per SUSE |
| Uso portabile in un singolo file | `AppImage` |
| Installazione desktop sandboxata | `Flatpak` |

## Risposte rapide per Linux

- Usa il pacchetto nativo della tua distribuzione quando possibile.
- Il supporto Wayland è sperimentale da RustDesk `1.2.0`. KDE Plasma 6.8 e GNOME 50 e successivi non offrono più una sessione X11, quindi lì Wayland è l'unica opzione.
- Per l'accesso non presidiato e la schermata di login su Wayland, RustDesk `1.5.4` o successivo, installato dal pacchetto nativo con il servizio in esecuzione, può catturare lo schermo tramite DRM (Impostazioni → Generale → **Usa cattura schermo DRM**); altrimenti usa X11 dove il tuo desktop lo offre ancora.
- Se SELinux è in enforcing e vedi `avc: denied`, segui la guida SELinux di RustDesk.

## Installazione

### Ubuntu (≥ 18)

```sh
# si prega di ignorare il report errato sull'utilizzo del disco
sudo apt install -fy ./rustdesk-<version>.deb
```

Per Ubuntu 18.04, eseguire prima quanto segue per [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883).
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
# Per Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# Per Ubuntu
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

Su Wayland, RustDesk cattura lo schermo tramite XDG Desktop Portal e PipeWire. Il supporto è sperimentale dalla versione 1.2.0.

- **La prima connessione** mostra sul desktop remoto una finestra di dialogo per scegliere lo schermo da condividere, quindi qualcuno deve essere presente per accettarla. Con il servizio RustDesk installato, la scelta viene ricordata se la finestra di dialogo può conservarla (KDE seleziona questa opzione per impostazione predefinita; sugli altri desktop attivala se la finestra la offre). La finestra riappare se lo schermo salvato non esiste più o se il permesso è stato revocato. Puoi cancellare la scelta in Impostazioni → Generale → **Annulla selezione schermata Wayland**.
- **Accesso non presidiato e schermata di login:** dalla versione 1.5.4, RustDesk installato dal pacchetto nativo, con il servizio in esecuzione, può catturare lo schermo direttamente dalla scheda grafica in Impostazioni → Generale → **Usa cattura schermo DRM**, senza finestra di dialogo, anche nella schermata di login. Flatpak e AppImage non lo includono. Potrebbe non funzionare su tutti i dispositivi (ad esempio alcune configurazioni NVIDIA proprietarie e macchine virtuali senza kernel mode setting); in tal caso usa X11 dove il tuo desktop lo offre ancora (vedi sotto).
- **Desktop senza X11:** KDE Plasma 6.8 e GNOME 50 e successivi non hanno più una sessione X11 (su Arch Linux il pacchetto `plasma-x11-session` non esiste più e `gnome-session` fornisce solo una sessione Wayland). Lì passare a X11 non è possibile; usa i punti precedenti.

### La finestra di condivisione dello schermo non appare

Se il lato remoto segnala «La richiesta di condivisione dello schermo nel dispositivo remoto è scaduta» e sul desktop remoto non appare alcuna finestra di dialogo, controlla quanto segue sul dispositivo remoto:

- **Il backend del portale si blocca dopo un aggiornamento.** Un aggiornamento di sistema può sostituire le librerie del desktop (Qt per KDE, GTK per GNOME) mentre resti connesso; il backend del portale in esecuzione usa ancora quelle vecchie e può fallire quando mostra la sua finestra. Esci e rientra, oppure riavvia il backend:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **Nessun backend del portale per il desktop.** Su window manager e installazioni minimali, installa il backend del portale per il tuo compositor e assicurati che `WAYLAND_DISPLAY` e `XDG_CURRENT_DESKTOP` raggiungano l'ambiente systemd e D-Bus dell'utente (ad esempio con `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### Server di Visualizzazione

Per passare la sessione desktop a X11, dove il tuo desktop la offre ancora (versioni precedenti; vedi sopra):
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Schermata di Login

Senza la cattura schermo DRM (vedi [Wayland](#x11-required)), la schermata di login è raggiungibile solo quando funziona su X11. Nelle versioni il cui GDM supporta ancora Xorg (ad esempio Ubuntu 24.04 LTS), togli il commento da questa riga in `/etc/gdm/custom.conf` o `/etc/gdm3/custom.conf` in modo che diventi:

```ini
WaylandEnable=false
```

Le versioni più recenti di GDM funzionano solo su Wayland; lì usa la cattura schermo DRM.

{{% notice note %}}
Si prega di **riavviare** per rendere effettive le modifiche sopra.
{{% /notice %}}
