---
title: macOS
weight: 21
description: "Build RustDesk di macOS menggunakan Homebrew, vcpkg, Rust, serta Sciter atau Flutter. Panduan ini mencakup persiapan toolchain, dependensi, dan alur pengemasan untuk build desktop."
keywords: ["build rustdesk macos", "rustdesk mac build", "rustdesk sciter mac", "build rustdesk flutter macos", "rustdesk vcpkg macos"]
---

Gunakan panduan ini untuk mem-build RustDesk di macOS menggunakan `Xcode`, `Homebrew`, `vcpkg`, Rust, serta stack desktop Sciter atau Flutter.

Ada beberapa cara untuk melakukannya; panduan ini mengasumsikan `Xcode`, `Git`, dan `Homebrew` sudah terinstall.

## Jalur build macOS mana yang sebaiknya digunakan?

| Kebutuhan | Jalur terbaik |
| --- | --- |
| Build UI desktop versi lama | Sciter |
| Build stack desktop versi baru | Flutter |
| Menyiapkan dependensi native | Homebrew + `vcpkg` + Rust |

## Daftar periksa build macOS

- Pastikan `Xcode`, `Git`, dan `Homebrew` sudah terinstall.
- Install paket yang diperlukan melalui Homebrew.
- Clone dan bootstrap `vcpkg`, lalu export `VCPKG_ROOT`.
- Install dan atur Rust menggunakan `rustup`.
- Clone repositori source RustDesk beserta submodule-nya.
- Tambahkan runtime Sciter atau toolchain Flutter sebelum melakukan build.

Tantangan terbesarnya biasanya adalah mencari versi semua tool yang saling cocok, terutama karena bagian toolchain seperti Xcode dan LLVM bergantung pada versi macOS Anda. Versi yang dipakai di panduan ini mungkin bukan versi yang harus Anda gunakan. Sebagai langkah awal untuk mengetahui versi yang tepat, lihat [workflow build GitHub](https://github.com/rustdesk/rustdesk/blob/master/.github/workflows/flutter-build.yml) untuk versi RustDesk yang ingin Anda build. Pilih tag versi yang ingin dilihat di pojok kiri atas halaman. Namun, itu belum tentu langsung berhasil karena versi tool macOS di GitHub runner bisa berbeda dengan yang ada di sistem lokal Anda.

### Export
`export` digunakan untuk mengatur berbagai environment variable. Saat Anda menjalankan `export`, variabel tersebut hanya berlaku untuk sesi terminal saat ini, sehingga harus diulang di setiap jendela terminal baru yang dipakai untuk mem-build RustDesk. Umumnya, lebih praktis menambahkan semua perintah `export` ke skrip yang otomatis dijalankan setiap kali terminal dibuka, misalnya `~/.bash_profile`. Perintah `export` lengkap di sini bisa langsung ditambahkan ke file tersebut, tetapi tetap harus dijalankan di terminal saat ini karena file profil baru dibaca saat terminal *baru* dibuka.

## Install tool yang dibutuhkan dari Homebrew

```sh
brew install python3 create-dmg nasm cmake gcc wget ninja pkg-config wget rustup
```

Beberapa instalasi mungkin gagal karena folder tujuan belum ada di sistem Anda. Jika itu terjadi, buat foldernya, atur pemilik dan izinnya, lalu jalankan ulang perintah `brew`. Contoh jika `/usr/local/include` belum ada:
```sh
sudo mkdir /usr/local/include
sudo chown <username>:admin /usr/local/include
sudo chmod 775 /usr/local/include
```

## Install vcpkg
Vcpkg digunakan untuk mengelola dependensi C/C++ yang dipakai RustDesk. Tentukan lokasi instalasi yang Anda inginkan, lalu jalankan perintah berikut dari folder tempat folder `vcpkg` akan disimpan. Pada contoh ini digunakan `/Users/<username>/repos/` sebagai lokasi, dan tag `2023.04.15` sebagai versinya.

```sh
git clone https://github.com/microsoft/vcpkg
cd vcpkg
git checkout 2023.04.15
./bootstrap-vcpkg.sh -disableMetrics
./vcpkg install libvpx libyuv opus aom
export VCPKG_ROOT=~/repos/vcpkg
```

## Install dan atur Rust
Kita menggunakan `rustup` untuk mengelola Rust, yang sudah diinstall di atas lewat Homebrew. Namun, `rustup` tetap perlu dikonfigurasi. Ikuti petunjuknya dan pastikan `rustup` serta `rustc` ada di `PATH`. Pada contoh ini kita memakai Rust versi `1.75.0`, tetapi Anda mungkin perlu versi lain. Anda bisa menginstall dan mengelola beberapa versi Rust dengan `rustup`.

```sh
rustup-init
rustup default 1.75.0
rustup component add rustfmt
```
Untuk melihat daftar toolchain Rust yang terinstall dan yang menjadi default, jalankan `rustup show`.

## Unduh file source RustDesk

Tentukan lokasi penyimpanan file source RustDesk, lalu jalankan perintah berikut dari folder tempat folder `rustdesk` akan disimpan. Pada contoh ini digunakan `/Users/<username>/repos/`.

```sh
git clone --recurse-submodules https://github.com/rustdesk/rustdesk
cd rustdesk/libs/portable/
python3 -m pip install --upgrade pip
pip3 install -r requirements.txt
```

Jika `python3` atau `pip` tidak dikenali, tambahkan ke `PATH` seperti berikut (sesuaikan dengan nama folder Anda):
```sh
export PATH=~/Library/Python/3.9/bin:$PATH
```
Setelah itu, jalankan ulang perintah yang gagal tadi. Jangan lupa juga untuk mengedit `~/.bash_profile`.

## Install komponen antarmuka pengguna (UI)
RustDesk dapat di-build menggunakan [Sciter](https://sciter.com/) maupun [Flutter](https://flutter.dev/). Keduanya membutuhkan komponen tambahan, jadi ikuti langkah untuk versi yang sesuai, atau keduanya.

### Sciter

Dari folder `rustdesk`, jalankan:
```sh
wget https://github.com/c-smile/sciter-sdk/raw/master/bin.osx/libsciter.dylib
```

### Flutter

[FVM](https://fvm.app/) memudahkan Anda mengatur versi Flutter yang digunakan, dan merupakan cara termudah untuk mencoba berbagai versi Flutter.

```sh
brew tap leoafarias/fvm
brew install fvm cocoapods
```
Install dan gunakan, misalnya Flutter `3.16.9`, dengan perintah:

```sh
fvm global 3.16.9
```
FVM sebenarnya mendukung pengaturan yang lebih kompleks untuk memakai versi Flutter berbeda di tiap proyek, tetapi kita tidak akan membahasnya di panduan ini. Sebagai gantinya, cukup tambahkan lokasi Flutter default dari FVM ke `PATH` secara manual, yang berarti Anda harus memakai `fvm global` untuk mengganti versi Flutter:

```sh
export PATH=$HOME/fvm/default/bin:$PATH
```

Setelah selesai, nonaktifkan telemetri dan periksa apakah semuanya sudah siap:

```sh
flutter --disable-analytics
dart --disable-analytics
flutter doctor -v
```
Tidak masalah jika beberapa pemeriksaan gagal (biasanya memang begitu); yang terpenting adalah pemeriksaan untuk lingkungan yang akan Anda gunakan berstatus OK, yaitu `Xcode`. Jika ada masalah yang dilaporkan, selesaikan terlebih dahulu sebelum melanjutkan.

Setelah Flutter siap, saatnya menginstall "bridge" yang menghubungkan Rust dan Flutter. Ini juga salah satu komponen yang versinya harus cocok dengan komponen lain; pada contoh ini kita memakai `1.80.1`:

```sh
cargo install flutter_rust_bridge_codegen --version "1.80.1" --features "uuid"
```

## Build

Jalankan build dari folder `rustdesk`. Build versi Sciter dengan:

```sh
python3 ./build.py
```

Build versi Flutter dengan:
```sh
flutter_rust_bridge_codegen --rust-input ./src/flutter_ffi.rs --dart-output ./flutter/lib/generated_bridge.dart --c-output ./flutter/macos/Runner/bridge_generated.h
python3 ./build.py --flutter
```
Jika semuanya berjalan lancar, Anda akan mendapatkan file `dmg` yang siap diinstall di dalam folder `rustdesk`.
