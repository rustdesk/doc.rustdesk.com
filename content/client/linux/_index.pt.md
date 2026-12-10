---
title: Linux
weight: 4
description: "Documentação do RustDesk sobre Linux. Consulte guias de instalação, configuração, implantação e solução de problemas."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
---

## Qual pacote Linux você deve usar?

| Situação | Melhor pacote |
| --- | --- |
| Distribuições baseadas em Ubuntu ou Debian | `.deb` |
| Distribuições baseadas em Fedora ou CentOS | `.rpm` |
| Arch Linux ou Manjaro | `.pkg.tar.zst` |
| openSUSE | `.rpm` específico para SUSE |
| Uso portátil em arquivo único | `AppImage` |
| Instalação desktop em sandbox | `Flatpak` |

## Respostas rápidas para Linux

- Use o pacote nativo da sua distribuição sempre que possível.
- O suporte ao Wayland é experimental desde o RustDesk `1.2.0`. O KDE Plasma 6.8 e o GNOME 50 e posteriores não oferecem mais uma sessão X11, então lá o Wayland é a única opção.
- Para acesso autônomo e a tela de login no Wayland, o RustDesk `1.5.4` ou posterior, instalado pelo pacote nativo com o serviço em execução, pode capturar a tela via DRM (Configurações → Geral → **Usar captura de tela DRM**); caso contrário, use X11 onde seu desktop ainda o oferecer.
- Se o SELinux estiver em enforcing e você vir `avc: denied`, siga o guia SELinux do RustDesk.

## Instalação

### Ubuntu (≥ 18)

```sh
# por favor ignore o relatório de uso de disco incorreto
sudo apt install -fy ./rustdesk-<version>.deb
```

Para Ubuntu 18.04, faça primeiro o seguinte para [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883).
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

No Wayland, o RustDesk captura a tela por meio do XDG Desktop Portal e do PipeWire. O suporte é experimental desde a versão 1.2.0.

- **A primeira conexão** mostra no desktop remoto uma caixa de diálogo para escolher a tela a ser compartilhada, então alguém precisa estar lá para aceitá-la. Com o serviço do RustDesk instalado, a escolha é lembrada se a caixa de diálogo puder mantê-la (o KDE marca essa opção por padrão; em outros desktops, ative-a se a caixa de diálogo oferecer). A caixa de diálogo aparece novamente se a tela salva não existir mais ou se a permissão tiver sido retirada. Você pode limpar a escolha em Configurações → Geral → **Limpar seleção de tela do Wayland**.
- **Acesso autônomo e tela de login:** a partir da versão 1.5.4, o RustDesk instalado pelo pacote nativo, com o serviço em execução, pode capturar a tela diretamente da placa de vídeo em Configurações → Geral → **Usar captura de tela DRM**, sem a caixa de diálogo, inclusive na tela de login. Flatpak e AppImage não incluem isso. Pode não funcionar em todos os dispositivos (por exemplo, algumas configurações NVIDIA proprietárias e máquinas virtuais sem kernel mode setting); nesse caso, use X11 onde seu desktop ainda o oferecer (veja abaixo).
- **Desktops sem X11:** o KDE Plasma 6.8 e o GNOME 50 e posteriores não têm mais sessão X11 (no Arch Linux o pacote `plasma-x11-session` deixou de existir e o `gnome-session` fornece apenas uma sessão Wayland). Lá não é possível mudar para X11; use os pontos acima.

### A caixa de diálogo de compartilhamento de tela não aparece

Se o lado remoto informar "A solicitação de compartilhamento de tela expirou no dispositivo remoto" e nenhuma caixa de diálogo aparecer no desktop remoto, verifique o seguinte no dispositivo remoto:

- **O backend do portal trava após uma atualização.** Uma atualização do sistema pode substituir as bibliotecas do desktop (Qt no KDE, GTK no GNOME) enquanto você continua conectado; o backend do portal em execução ainda usa as antigas e pode falhar ao exibir sua caixa de diálogo. Saia e entre novamente, ou reinicie o backend:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **Nenhum backend de portal para o desktop.** Em gerenciadores de janelas e instalações mínimas, instale o backend de portal do seu compositor e verifique se `WAYLAND_DISPLAY` e `XDG_CURRENT_DESKTOP` chegam ao ambiente systemd e D-Bus do usuário (por exemplo com `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### Servidor de Display

Para mudar a sessão do desktop para X11, onde seu desktop ainda oferecer uma (versões mais antigas; veja acima):
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### Tela de Login

Sem a captura de tela DRM (veja [Wayland](#x11-required)), a tela de login só é acessível quando roda em X11. Em versões cujo GDM ainda suporta Xorg (por exemplo Ubuntu 24.04 LTS), remova o comentário desta linha em `/etc/gdm/custom.conf` ou `/etc/gdm3/custom.conf` para que fique assim:

```ini
WaylandEnable=false
```

Versões mais novas do GDM rodam apenas no Wayland; nelas, use a captura de tela DRM.

{{% notice note %}}
Por favor **reinicie** para que as alterações acima tenham efeito.
{{% /notice %}}

