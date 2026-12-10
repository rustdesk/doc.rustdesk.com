---
title: Linux 
weight: 4
description: "Documentation RustDesk sur Linux. Consultez les guides d'installation, de configuration, de déploiement et de dépannage."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## Quel paquet Linux utiliser ?

| Situation | Meilleur paquet |
| --- | --- |
| Distributions basees sur Ubuntu ou Debian | `.deb` |
| Distributions basees sur Fedora ou CentOS | `.rpm` |
| Arch Linux ou Manjaro | `.pkg.tar.zst` |
| openSUSE | `.rpm` specifique a SUSE |
| Usage portable en fichier unique | `AppImage` |
| Installation desktop en sandbox | `Flatpak` |

## Reponses rapides pour Linux

- Utilisez de preference le paquet natif de votre distribution.
- La prise en charge de Wayland est expérimentale depuis RustDesk `1.2.0`. KDE Plasma 6.8 et GNOME 50 et versions ultérieures ne proposent plus de session X11 ; Wayland y est donc la seule option.
- Pour l'accès sans surveillance et l'écran de connexion sous Wayland, RustDesk `1.5.4` ou ultérieur, installé depuis le paquet natif avec son service en cours d'exécution, peut capturer l'écran via DRM (Paramètres → Général → **Utiliser la capture d’écran DRM**) ; sinon, utilisez X11 là où votre bureau le propose encore.
- Si SELinux est en mode enforcing et que vous voyez `avc: denied`, suivez le guide SELinux de RustDesk.

## Installation

### Ubuntu (≥ 18)

```sh
# veuillez ignorer le rapport d'utilisation du disque erroné
sudo apt install -fy ./rustdesk-<version>.deb
```

Pour Ubuntu 18.04, veuillez d'abord faire ce qui suit pour [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883).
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
# Pour Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# Pour Ubuntu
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

Sous Wayland, RustDesk capture l'écran via XDG Desktop Portal et PipeWire. La prise en charge est expérimentale depuis la version 1.2.0.

- **La première connexion** affiche sur le bureau distant une boîte de dialogue pour choisir l'écran à partager ; quelqu'un doit donc être présent pour l'accepter. Avec le service RustDesk installé, le choix est mémorisé si la boîte de dialogue est autorisée à le conserver (KDE coche cette option par défaut ; sur les autres bureaux, activez-la si la boîte de dialogue la propose). La boîte de dialogue réapparaît si l'écran enregistré n'existe plus ou si l'autorisation a été retirée. Vous pouvez effacer le choix dans Paramètres → Général → **Effacer la sélection d’écran Wayland**.
- **Accès sans surveillance et écran de connexion :** depuis la version 1.5.4, RustDesk installé depuis le paquet natif, avec son service en cours d'exécution, peut capturer l'écran directement depuis la carte graphique via Paramètres → Général → **Utiliser la capture d’écran DRM**, sans boîte de dialogue, y compris sur l'écran de connexion. Flatpak et AppImage ne l'incluent pas. Cela peut ne pas fonctionner sur tous les appareils (par exemple certaines configurations NVIDIA propriétaires et machines virtuelles sans kernel mode setting) ; dans ce cas, utilisez X11 là où votre bureau le propose encore (voir ci-dessous).
- **Bureaux sans X11 :** KDE Plasma 6.8 et GNOME 50 et versions ultérieures n'ont plus de session X11 (sous Arch Linux, le paquet `plasma-x11-session` a disparu et `gnome-session` ne fournit qu'une session Wayland). Passer à X11 n'y est pas possible ; utilisez les points ci-dessus.

### La boîte de dialogue de partage d'écran n'apparaît pas

Si le côté distant signale « La demande de partage d'écran a expiré sur l'appareil distant » et qu'aucune boîte de dialogue n'apparaît sur le bureau distant, vérifiez ceci sur l'appareil distant :

- **Le backend du portail est bloqué après une mise à jour.** Une mise à jour du système peut remplacer les bibliothèques du bureau (Qt pour KDE, GTK pour GNOME) pendant que vous restez connecté ; le backend du portail en cours d'exécution utilise encore les anciennes et peut échouer en affichant sa boîte de dialogue. Déconnectez-vous puis reconnectez-vous, ou redémarrez le backend :

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **Aucun backend de portail pour le bureau.** Sur les gestionnaires de fenêtres et les installations minimales, installez le backend de portail de votre compositeur et assurez-vous que `WAYLAND_DISPLAY` et `XDG_CURRENT_DESKTOP` parviennent à l'environnement systemd et D-Bus de l'utilisateur (par exemple avec `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### Serveur d'affichage

Pour passer la session de bureau à X11, là où votre bureau en propose encore une (versions plus anciennes ; voir ci-dessus) :
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Écran de connexion

Sans la capture d'écran DRM (voir [Wayland](#x11-required)), l'écran de connexion n'est accessible que s'il fonctionne sous X11. Sur les versions dont GDM prend encore en charge Xorg (par exemple Ubuntu 24.04 LTS), décommentez cette ligne dans `/etc/gdm/custom.conf` ou `/etc/gdm3/custom.conf` pour qu'elle se lise :

```ini
WaylandEnable=false
```

Les versions plus récentes de GDM ne fonctionnent que sous Wayland ; utilisez-y la capture d'écran DRM.

{{% notice note %}}
Veuillez **redémarrer** pour que les modifications ci-dessus prennent effet.
{{% /notice %}}

