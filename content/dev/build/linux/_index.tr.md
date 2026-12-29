---
title: "Linux"
weight: 10
description: "RustDesk'i gerekli sistem paketleri, vcpkg bağımlılıkları ve Rust araç zinciriyle Linux'ta derleyin. Cargo'yu çalıştırmadan önce Ubuntu, Fedora veya Arch tabanlı kurulum adımlarını izleyin."
keywords: ["RustDesk", "Linux", "derleme", "vcpkg"]
---

Bu rehber Linux için gerekli paketlerin kurulumunu, `vcpkg` yapılandırmasını ve RustDesk'in kaynak koddan derlenmesini anlatır.

## Linux'ta derleme yapmadan önce nelere ihtiyacınız var?

Linux'ta RustDesk'i derlemek için dağıtımınıza uygun sistem geliştirme paketleri, çalışan bir `vcpkg` kurulumu, `rustup` aracılığıyla yüklenmiş Rust ve `cargo` komutunu çalıştırmadan önce Sciter paylaşımlı kitaplığının derleme çıktı dizinine yerleştirilmesi gerekir.

## Linux derleme kontrol listesi

- Dağıtımınız için derleyiciyi ve masaüstü bağımlılıklarını yükleyin.
- `vcpkg` deposunu klonlayıp başlatın, ardından `VCPKG_ROOT` değişkenini dışa aktarın.
- Rust'ı `rustup` ile yükleyin ve cargo ortamını yükleyin.
- RustDesk deposunu alt modüllerle birlikte klonlayın.
- `libsciter-gtk.so` dosyasını `target/debug` dizinine indirin.
- Proje kök dizininden `cargo run` komutunu çalıştırın.

## Linux'ta nasıl derlenir

### Ubuntu 18 (Debian 10)

```sh
sudo apt install -y g++ gcc git curl wget nasm yasm libgtk-3-dev clang libxcb-randr0-dev libxdo-dev libxfixes-dev libxcb-shape0-dev libxcb-xfixes0-dev libasound2-dev libpulse-dev cmake
```

### Fedora 28 (CentOS 8)

```sh
sudo yum -y install gcc-c++ git curl wget nasm yasm gcc gtk3-devel clang libxcb-devel libxdo-devel libXfixes-devel pulseaudio-libs-devel cmake alsa-lib-devel
```

### Arch Linux (Manjaro)

```sh
sudo pacman -Syu --needed unzip git cmake gcc curl wget yasm nasm zip make pkg-config clang gtk3 xdotool libxcb libxfixes alsa-lib pulseaudio
```

### vcpkg kurulumu

```sh
git clone --recurse-submodules https://github.com/microsoft/vcpkg
cd vcpkg
git checkout 2023.10.19
cd ..
vcpkg/bootstrap-vcpkg.sh
export VCPKG_ROOT=$PWD/vcpkg
git clone --recurse-submodules https://github.com/rustdesk/rustdesk
(cd rustdesk && "$VCPKG_ROOT/vcpkg" install --x-install-root="$VCPKG_ROOT/installed")
```

### libvpx düzeltmesi (Fedora için)

```sh
cd vcpkg/buildtrees/libvpx/src
cd *
./configure
sed -i 's/CFLAGS+=-I/CFLAGS+=-fPIC -I/g' Makefile
sed -i 's/CXXFLAGS+=-I/CXXFLAGS+=-fPIC -I/g' Makefile
make
cp libvpx.a $VCPKG_ROOT/installed/x64-linux/lib/
cd
```

### Derleme

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
cd "$VCPKG_ROOT/../rustdesk"
mkdir -p target/debug
wget https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.lnx/x64/libsciter-gtk.so
mv libsciter-gtk.so target/debug
# Note: VCPKG_ROOT still set
cargo run
```
