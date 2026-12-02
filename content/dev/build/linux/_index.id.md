---
title: Linux
weight: 10
description: "Build RustDesk di Linux dengan paket yang diperlukan, dependensi vcpkg, dan toolchain Rust. Ikuti langkah persiapan untuk Ubuntu, Fedora, atau Arch sebelum menjalankan cargo."
keywords: ["build rustdesk linux", "rustdesk linux build", "rustdesk vcpkg linux", "rustdesk cargo run linux", "build rustdesk ubuntu"]
---

Gunakan panduan ini untuk mem-build RustDesk di Linux, menginstall paket yang diperlukan, menyiapkan `vcpkg`, dan mengompilasi aplikasi desktop dari source code.

## Apa yang dibutuhkan sebelum build di Linux?

Untuk mem-build RustDesk di Linux, Anda memerlukan paket pengembangan sistem sesuai distro, setup `vcpkg` yang berfungsi, Rust yang diinstall melalui `rustup`, serta shared library Sciter yang diletakkan di direktori output build sebelum menjalankan `cargo`.

## Daftar periksa build Linux

- Install compiler dan dependensi desktop untuk distro Anda.
- Clone dan bootstrap `vcpkg`, lalu export `VCPKG_ROOT`.
- Install Rust dengan `rustup` dan muat environment cargo.
- Clone repositori RustDesk beserta submodule-nya.
- Unduh `libsciter-gtk.so` ke dalam `target/debug`.
- Jalankan `cargo run` dari root proyek.

## Cara build di Linux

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

### Install vcpkg

```sh
git clone --recurse-submodules https://github.com/microsoft/vcpkg
cd vcpkg
git checkout 2023.10.19
cd ..
vcpkg/bootstrap-vcpkg.sh
export VCPKG_ROOT=$PWD/vcpkg
vcpkg/vcpkg install --x-install-root="$VCPKG_ROOT/installed"
```

### Perbaiki libvpx (untuk Fedora)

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

### Build

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
git clone --recurse-submodules https://github.com/rustdesk/rustdesk
cd rustdesk
mkdir -p target/debug
wget https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.lnx/x64/libsciter-gtk.so
mv libsciter-gtk.so target/debug
# Catatan: VCPKG_ROOT masih harus terpasang
cargo run
```
