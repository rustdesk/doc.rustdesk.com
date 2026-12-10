---
title: Linux
description: "Ubuntu, Fedora, CentOS, Arch, openSUSE, NixOS를 포함한 Linux 배포판에 RustDesk를 설치하기. Wayland 참고사항, AppImage 및 Flatpak 옵션, SELinux 문제 해결 방법을 검토하세요."
keywords: ["rustdesk linux", "rustdesk ubuntu", "rustdesk fedora", "rustdesk arch", "rustdesk appimage", "rustdesk flatpak", "rustdesk wayland", "rustdesk selinux"]
weight: 4
---

Linux 가이드를 사용하여 주요 배포판에 RustDesk를 설치하고, Wayland 및 로그인 화면의 제한 사항을 검토하며, SELinux 정책 차단과 같은 일반적인 권한 문제를 해결하세요.

## 어떤 Linux 패키지를 사용해야 하나요?

| 상황 | 최적의 패키지 |
| --- | --- |
| Ubuntu 또는 Debian 기반 시스템 | `.deb` |
| Fedora 또는 CentOS 기반 시스템 | `.rpm` |
| Arch Linux 또는 Manjaro | `.pkg.tar.zst` |
| openSUSE | SUSE 전용 `.rpm` |
| 휴대용 단일 파일 사용 | `AppImage` |
| 샌드박스 데스크톱 설치 | `Flatpak` |

## Linux 빠른 답변

- 가능하면 배포판의 기본 패키지를 사용하세요.
- Wayland 지원은 RustDesk `1.2.0`부터 실험적 기능입니다. KDE Plasma 6.8과 GNOME 50 이상은 더 이상 X11 세션을 제공하지 않으므로, 이 환경에서는 Wayland가 유일한 선택지입니다.
- Wayland에서 무인 접속과 로그인 화면을 사용하려면, 네이티브 패키지로 설치하고 서비스가 실행 중인 RustDesk `1.5.4` 이상에서 DRM으로 화면을 캡처할 수 있습니다(설정 → 일반 → **DRM 화면 캡처 사용**). 그렇지 않으면 데스크톱이 아직 X11을 제공하는 경우 X11을 사용하세요.
- SELinux가 강제되고 `avc: denied`가 표시되는 경우, RustDesk SELinux 정책 지침을 적용하세요.

## 설치

### Ubuntu (≥ 18)

```sh
# please ignore the wrong disk usage report
sudo apt install -fy ./rustdesk-<version>.deb
```

Ubuntu 18.04의 경우, [pipewire](https://github.com/rustdesk/rustdesk/discussions/6148#discussioncomment-9295883)에 대해 먼저 아래와 같이 수행해 주세요.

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
# For Fedora
sudo yum install libnsl
./rustdesk-<version>.AppImage
```

```sh
# For Ubuntu
sudo yum install libfuse2
./rustdesk-<version>.AppImage
```

### 플랫팩

```sh
flatpak --user remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak --user install ./rustdesk-<version>.flatpak
flatpak run com.rustdesk.RustDesk
```

<!-- The app links here as #x11-required (doc_fix_wayland). -->
<a id="x11-required"></a>

## Wayland

Wayland에서 RustDesk는 XDG Desktop Portal과 PipeWire를 통해 화면을 캡처합니다. 버전 1.2.0부터 실험적으로 지원됩니다.

- **첫 연결** 시 원격 데스크톱에 공유할 화면을 선택하는 대화 상자가 표시되므로, 누군가가 그 자리에서 승인해야 합니다. RustDesk 서비스가 설치되어 있으면, 대화 상자에서 선택을 유지하도록 허용한 경우 선택이 기억됩니다(KDE는 이 옵션이 기본으로 선택되어 있으며, 다른 데스크톱에서는 대화 상자에 해당 항목이 있으면 켜 주세요). 저장된 화면이 더 이상 없거나 권한이 철회되면 대화 상자가 다시 나타납니다. 선택은 설정 → 일반 → **Wayland 화면 선택 지우기**에서 지울 수 있습니다.
- **무인 접속과 로그인 화면:** 버전 1.5.4부터 네이티브 패키지로 설치하고 서비스가 실행 중인 RustDesk는 설정 → 일반 → **DRM 화면 캡처 사용**에서 그래픽 카드로부터 직접 화면을 캡처할 수 있으며, 대화 상자 없이 로그인 화면에서도 동작합니다. Flatpak과 AppImage에는 이 기능이 포함되지 않습니다. 모든 장치에서 동작하지 않을 수 있습니다(예: 일부 독점 NVIDIA 구성 및 커널 모드 설정이 없는 가상 머신). 동작하지 않으면 데스크톱이 아직 X11을 제공하는 경우 X11을 사용하세요(아래 참조).
- **X11이 없는 데스크톱:** KDE Plasma 6.8과 GNOME 50 이상에는 더 이상 X11 세션이 없습니다(Arch Linux에서는 `plasma-x11-session` 패키지가 사라졌고 `gnome-session`은 Wayland 세션만 제공합니다). 이 환경에서는 X11로 전환할 수 없으므로 위의 방법을 사용하세요.

### 화면 공유 대화 상자가 나타나지 않음

원격 측에서 "원격 장치에서 화면 공유 요청이 시간 초과되었습니다"라고 표시되고 원격 데스크톱에 대화 상자가 나타나지 않으면, 원격 장치에서 다음을 확인하세요:

- **업데이트 후 포털 백엔드가 멈춤.** 로그인한 상태에서 시스템을 업데이트하면 데스크톱 라이브러리(KDE는 Qt, GNOME은 GTK)가 교체될 수 있습니다. 실행 중인 포털 백엔드는 이전 라이브러리를 계속 사용하므로 대화 상자를 그릴 때 실패할 수 있습니다. 로그아웃 후 다시 로그인하거나 백엔드를 다시 시작하세요:

  ```sh
  # KDE Plasma
  systemctl --user restart plasma-xdg-desktop-portal-kde
  # GNOME
  systemctl --user restart xdg-desktop-portal-gnome
  ```

- **데스크톱용 포털 백엔드가 없음.** 창 관리자나 최소 설치 환경에서는 사용하는 컴포지터용 포털 백엔드를 설치하고, `WAYLAND_DISPLAY`와 `XDG_CURRENT_DESKTOP`이 사용자의 systemd 및 D-Bus 환경에 전달되는지 확인하세요(예: `dbus-update-activation-environment --systemd WAYLAND_DISPLAY XDG_CURRENT_DESKTOP`).

## X11

### 디스플레이 서버

데스크톱이 아직 X11 세션을 제공하는 경우(이전 릴리스, 위 참조) X11로 전환하려면:
[Ubuntu](https://askubuntu.com/questions/1260142/ubuntu-set-default-login-desktop) | 
[Fedora](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/) | 
[Arch Linux](https://wiki.archlinux.org/title/Display_manager#Session_configuration)

### 로그인 화면

DRM 화면 캡처 없이는([Wayland](#x11-required) 참조) 로그인 화면이 X11에서 실행될 때만 접속할 수 있습니다. GDM이 아직 Xorg를 지원하는 릴리스(예: Ubuntu 24.04 LTS)에서는 `/etc/gdm/custom.conf` 또는 `/etc/gdm3/custom.conf`에서 다음 줄의 주석을 해제하여 아래와 같이 만드세요:

```ini
WaylandEnable=false
```

최신 GDM 릴리스는 Wayland에서만 실행되므로, 이 경우 DRM 화면 캡처를 사용하세요.

{{% notice note %}}
위의 변경 사항이 적용되도록 **재부팅**해 주세요.
{{% /notice %}}