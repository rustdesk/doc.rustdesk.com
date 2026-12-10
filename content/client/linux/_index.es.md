---
title: Linux 
weight: 4
description: "Documentación de RustDesk sobre Linux. Consulta guías de instalación, configuración, despliegue y solución de problemas."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## ¿Que paquete de Linux deberias usar?

| Situacion | Mejor paquete |
| --- | --- |
| Distribuciones basadas en Ubuntu o Debian | `.deb` |
| Distribuciones basadas en Fedora o CentOS | `.rpm` |
| Arch Linux o Manjaro | `.pkg.tar.zst` |
| openSUSE | `.rpm` especifico de SUSE |
| Uso portable en un solo archivo | `AppImage` |
| Instalacion de escritorio aislada | `Flatpak` |

## Respuestas rapidas para Linux

- Usa el paquete nativo de tu distribucion siempre que sea posible.
- La compatibilidad con Wayland es experimental desde RustDesk `1.2.0`. KDE Plasma 6.8 y GNOME 50 o posterior ya no ofrecen una sesión X11, así que allí Wayland es la única opción.
- Para el acceso desatendido y la pantalla de inicio de sesión en Wayland, RustDesk `1.5.4` o posterior, instalado desde el paquete nativo con su servicio en ejecución, puede capturar la pantalla mediante DRM (Ajustes → General → **Usar captura de pantalla DRM**); si no, use X11 donde su escritorio todavía lo ofrezca.
- Si SELinux esta en modo enforcing y ves `avc: denied`, sigue la guia SELinux de RustDesk.

## Instalación

### Ubuntu (≥ 18)

```sh
# por favor ignore el reporte erróneo de uso del disco
sudo apt install -fy ./rustdesk-<version>.deb
```

Para Ubuntu 18.04, por favor haga lo siguiente primero para [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883).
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
# Para Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# Para Ubuntu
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

En Wayland, RustDesk captura la pantalla a través de XDG Desktop Portal y PipeWire. La compatibilidad es experimental desde la versión 1.2.0.

- **La primera conexión** muestra un diálogo en el escritorio remoto para elegir la pantalla que se compartirá, por lo que alguien debe estar allí para aceptarlo. Con el servicio de RustDesk instalado, la elección se recuerda si el diálogo permite conservarla (KDE marca esta opción por defecto; en otros escritorios, actívela si el diálogo la ofrece). El diálogo vuelve a aparecer si la pantalla guardada ya no existe o se retiró el permiso. Puede borrar la elección en Ajustes → General → **Borrar la selección de pantalla Wayland**.
- **Acceso desatendido y pantalla de inicio de sesión:** desde la versión 1.5.4, RustDesk instalado desde el paquete nativo, con su servicio en ejecución, puede capturar la pantalla directamente desde la tarjeta gráfica en Ajustes → General → **Usar captura de pantalla DRM**, sin el diálogo e incluso en la pantalla de inicio de sesión. Flatpak y AppImage no lo incluyen. Puede que no funcione en todos los dispositivos (por ejemplo, algunas configuraciones NVIDIA propietarias y máquinas virtuales sin kernel mode setting); en ese caso, use X11 donde su escritorio todavía lo ofrezca (ver abajo).
- **Escritorios sin X11:** KDE Plasma 6.8 y GNOME 50 o posterior ya no tienen sesión X11 (en Arch Linux el paquete `plasma-x11-session` ya no existe y `gnome-session` solo incluye una sesión Wayland). Allí no es posible cambiar a X11; use los puntos anteriores.

### El diálogo para compartir pantalla no aparece

Si el lado remoto informa «La solicitud de compartir pantalla ha agotado el tiempo de espera en el dispositivo remoto» y no aparece ningún diálogo en el escritorio remoto, compruebe lo siguiente en el dispositivo remoto:

- **El backend del portal se bloquea tras una actualización.** Una actualización del sistema puede reemplazar las bibliotecas del escritorio (Qt en KDE, GTK en GNOME) mientras la sesión sigue abierta; el backend del portal en ejecución sigue usando las antiguas y puede fallar al mostrar su diálogo. Cierre la sesión y vuelva a iniciarla, o reinicie el backend:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **No hay backend de portal para el escritorio.** En gestores de ventanas e instalaciones mínimas, instale el backend de portal para su compositor y asegúrese de que `WAYLAND_DISPLAY` y `XDG_CURRENT_DESKTOP` lleguen al entorno de systemd y D-Bus del usuario (por ejemplo con `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### Servidor de visualización

Para cambiar la sesión de escritorio a X11, donde su escritorio todavía la ofrezca (versiones anteriores; ver arriba):
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Pantalla de inicio de sesión

Sin la captura de pantalla DRM (ver [Wayland](#x11-required)), la pantalla de inicio de sesión solo es accesible cuando se ejecuta en X11. En versiones cuyo GDM aún admite Xorg (por ejemplo Ubuntu 24.04 LTS), quite el comentario de esta línea en `/etc/gdm/custom.conf` o `/etc/gdm3/custom.conf` para que quede así:

```ini
WaylandEnable=false
```

Las versiones más recientes de GDM solo funcionan en Wayland; allí, use la captura de pantalla DRM.

{{% notice note %}}
Por favor **reinicie** para que los cambios anteriores tomen efecto.
{{% /notice %}}

