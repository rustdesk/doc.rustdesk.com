---
title: Windows
weight: 20
description: "Build RustDesk di Windows menggunakan MSVC, Rust, vcpkg, Sciter, dan LLVM. Panduan ini membahas persiapan toolchain yang diperlukan sebelum mengompilasi aplikasi desktop dari source code."
keywords: ["build rustdesk windows", "rustdesk windows build", "rustdesk vcpkg windows", "rustdesk sciter dll", "rustdesk llvm libclang"]
---

Gunakan panduan ini untuk mem-build RustDesk di Windows dengan menyiapkan toolchain MSVC, Rust, `vcpkg`, Sciter, dan LLVM terlebih dahulu.

{{% notice note %}}
Perintah command-line di sini harus dijalankan di Git Bash, bukan Command Prompt, agar tidak terjadi error sintaks.
{{% /notice %}}

## Apa yang dibutuhkan sebelum build di Windows?

Untuk mem-build RustDesk di Windows, Anda memerlukan toolchain C++ Visual Studio, Rust, `vcpkg`, `sciter.dll`, dan LLVM dengan `LIBCLANG_PATH` yang sudah diatur. Jalankan perintah shell dari Git Bash agar contoh perintah dan sintaks environment variable berjalan sesuai panduan.

## Daftar periksa build Windows

- Install Visual Studio dengan workload C++.
- Install Rust melalui `rustup-init.exe`.
- Clone dan bootstrap `vcpkg`, lalu atur `VCPKG_ROOT`.
- Unduh `sciter.dll` untuk UI desktop.
- Install LLVM dan arahkan `LIBCLANG_PATH` ke direktori `bin`-nya.
- Clone RustDesk dan jalankan langkah build default di Git Bash.

## Dependensi

### Lingkungan build C++

Unduh [MSVC](https://visualstudio.microsoft.com/) dan install.
Pilih `Windows` pada bagian *Developer machine OS* dan centang `C++`, lalu unduh versi Visual Studio Community dan install. Proses instalasi mungkin memakan waktu cukup lama.

### Lingkungan pengembangan Rust

Unduh [rustup-init.exe](https://static.rust-lang.org/rustup/dist/x86_64-pc-windows-msvc/rustup-init.exe) dan jalankan sebagai administrator untuk menginstall `rust`.

### vcpkg

Pilih folder untuk menyimpan `vcpkg` (manajer paket C++), lalu buka [Git Bash](https://git-scm.com/download/win) di folder tersebut dan jalankan perintah berikut untuk mengunduh `vcpkg` beserta dependensi `x64-windows-static` (`libvpx`, `libyuv`, `opus`, `aom`).
Jika belum menginstall `Git`, unduh terlebih dahulu [di sini](https://git-scm.com/download/win).

```sh
git clone https://github.com/microsoft/vcpkg
vcpkg/bootstrap-vcpkg.bat
export VCPKG_ROOT=$PWD/vcpkg
vcpkg/vcpkg install libvpx:x64-windows-static libyuv:x64-windows-static opus:x64-windows-static aom:x64-windows-static
```

Tambahkan System environment variable `VCPKG_ROOT`=`<path>\vcpkg`. `<path>` harus sesuai dengan lokasi yang Anda pilih di atas untuk meng-clone `vcpkg`.

![](/docs/en/dev/build/windows/images/env.png)

### Sciter

Versi desktop menggunakan [Sciter](https://sciter.com/) untuk GUI; silakan unduh [sciter.dll](https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.win/x64/sciter.dll).

### LLVM

`rust-bindgen` bergantung pada `clang`; unduh [LLVM](https://github.com/llvm/llvm-project/releases) dan install, lalu tambahkan System environment variable `LIBCLANG_PATH`=`<llvm_install_dir>/bin`.

Anda dapat mengunduh biner LLVM versi 15.0.2 di sini: [64 bit](https://github.com/llvm/llvm-project/releases/download/llvmorg-15.0.2/LLVM-15.0.2-win64.exe) / [32 bit](https://github.com/llvm/llvm-project/releases/download/llvmorg-15.0.2/LLVM-15.0.2-win32.exe).

## Build

### Default

```sh
git clone --recurse-submodules https://github.com/rustdesk/rustdesk
cd rustdesk
mkdir -p target/debug
wget https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.win/x64/sciter.dll
mv sciter.dll target/debug
cargo run
```
