---
title: "Windows"
weight: 20
description: "RustDesk'i Windows'ta MSVC, Rust, vcpkg, Sciter ve LLVM ile derleyin. Bu rehber, masaüstü uygulamasını kaynaktan derlemeden önce gerekli araç zinciri kurulumunu kapsar."
keywords: ["RustDesk", "Windows", "derleme", "Visual Studio"]
---

RustDesk'i Windows'ta derlemek için önce MSVC araç zincirini, Rust'ı, `vcpkg`'ı, Sciter'ı ve LLVM'i hazırlayarak bu rehberi kullanın.

{{% notice note %}}
Buradaki komut satırı komutları komut isteminde değil Git Bash'te çalıştırılmalıdır; aksi hâlde sözdizimi hataları alırsınız.
{{% /notice %}}

## Windows'ta derleme yapmadan önce nelere ihtiyacınız var?

RustDesk'i Windows'ta derlemek için bir Visual Studio C++ araç zinciri, Rust, `vcpkg`, `sciter.dll` ve `LIBCLANG_PATH` yapılandırılmış LLVM gereklidir. Örneklerin ve ortam değişimi sözdiziminin olduğu gibi çalışması için kabuk komutlarını Git Bash üzerinden çalıştırın.

## Windows derleme kontrol listesi

- Visual Studio'yu C++ iş yükü ile birlikte kurun.
- Rust'ı `rustup-init.exe` aracılığıyla kurun.
- `vcpkg` deposunu klonlayın ve başlatın, ardından `VCPKG_ROOT` değerini ayarlayın.
- Masaüstü arayüzü için `sciter.dll` dosyasını indirin.
- LLVM'i kurun ve `LIBCLANG_PATH` değerini onun `bin` dizinine ayarlayın.
- RustDesk deposunu klonlayın ve Git Bash'te varsayılan derleme adımlarını çalıştırın.

## Bağımlılıklar

### C++ derleme ortamı

[MSVC](https://visualstudio.microsoft.com/) dosyasını indirin ve kurun.
Geliştirici makinesi işletim sistemi olarak `Windows` seçeneğini seçin ve `C++` kutusunu işaretleyin, ardından Visual Studio Community sürümünü indirip kurun. Kurulum biraz zaman alabilir.

### Rust geliştirme ortamı

[rustup-init.exe](https://static.rust-lang.org/rustup/dist/x86_64-pc-windows-msvc/rustup-init.exe) dosyasını indirin ve `rust` kurulumunu yapmak için yönetici olarak çalıştırın.

### vcpkg

vcpkg'i klonlamak istediğiniz klasöre gidin ve [Git Bash](https://git-scm.com/download/win) kullanarak aşağıdaki komutları çalıştırın, `vcpkg` dosyasını indirin, `libvpx`, `libyuv` ve `opus` paketlerinin 64-bit sürümlerini kurun.
`Git` kurulu değilse, `Git` dosyasını [buradan](https://git-scm.com/download/win) edinin.

```sh
git clone https://github.com/microsoft/vcpkg
vcpkg/bootstrap-vcpkg.bat
export VCPKG_ROOT=$PWD/vcpkg
vcpkg/vcpkg install libvpx:x64-windows-static libyuv:x64-windows-static opus:x64-windows-static aom:x64-windows-static
```

`VCPKG_ROOT`=`<path>\vcpkg` sistem ortam değişkenini ekleyin. `<path>` değeri, `vcpkg` deposunu klonlamak için yukarıda seçtiğiniz konum olmalıdır.

![](/docs/en/dev/build/windows/images/env.png)

### Sciter

Masaüstü sürümleri arayüz için [Sciter](https://sciter.com/) kullanır, lütfen [sciter.dll](https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.win/x64/sciter.dll) dosyasını indirin.

### LLVM

`rust-bindgen`, `clang` bağımlılığına sahiptir, [LLVM](https://github.com/llvm/llvm-project/releases) dosyasını indirip kurun ve `LIBCLANG_PATH`=`<llvm_install_dir>/bin` sistem ortam değişkenini ekleyin.

LLVM ikili dosyalarının 15.0.2 sürümünü buradan indirebilirsiniz: [64 bit](https://github.com/llvm/llvm-project/releases/download/llvmorg-15.0.2/LLVM-15.0.2-win64.exe) / [32 bit](https://github.com/llvm/llvm-project/releases/download/llvmorg-15.0.2/LLVM-15.0.2-win32.exe).

## Derleme

### Varsayılan

```sh
git clone --recurse-submodules https://github.com/rustdesk/rustdesk
cd rustdesk
mkdir -p target/debug
wget https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.win/x64/sciter.dll
mv sciter.dll target/debug
cargo run
```
