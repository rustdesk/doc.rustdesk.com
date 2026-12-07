---
title: FAQ untuk Windows
weight: 40
description: "Atasi masalah umum saat build RustDesk di Windows, termasuk kegagalan unduhan vcpkg, paket Cargo.lock yang hilang, konfigurasi VCPKG_ROOT, dan pengaturan LIBCLANG_PATH."
keywords: ["faq build rustdesk windows", "error vcpkg rustdesk", "error cargo lock rustdesk", "libclang path rustdesk", "troubleshooting build windows rustdesk"]
---

Gunakan FAQ ini untuk mengatasi error build RustDesk yang umum terjadi di Windows, terutama terkait `vcpkg`, dependensi Rust, dan konfigurasi `clang`.

## Kapan FAQ ini dibutuhkan?

Gunakan halaman ini jika lingkungan build Windows Anda sudah disiapkan, tetapi `cargo run`, `vcpkg`, atau `bindgen` masih gagal. Halaman ini membahas error dependensi dan environment variable yang paling sering muncul saat proses build RustDesk di Windows.

## Gagal mengunduh paket vcpkg

### Error

```
 -- Fetching https://chromium.googlesource.com/libyuv/libyuv 287158925b0e03ea4499a18b4e08478c5781541b...
   CMake Error at scripts/cmake/vcpkg_execute_required_process.cmake:127 (message):
       Command failed: D:/program/Git/mingw64/bin/git.exe fetch https://chromium.googlesource.com/libyuv/libyuv 287158925b0e03ea4499a18b4e08478c5781541b --depth 1 -n
```

### Solusi

Gunakan browser untuk mengunduh [libyuv-287158925b0e03ea4499a18b4e08478c5781541b.tar.gz](https://chromium.googlesource.com/libyuv/libyuv/+archive/287158925b0e03ea4499a18b4e08478c5781541b.tar.gz), lalu pindahkan ke folder `vcpkg/downloads` dan jalankan instalasi ulang.



## Paket di Cargo.lock tidak ditemukan

### Error

```
$ cargo run
       Updating git repository `https://github.com/open-trade/confy`
   warning: spurious network error (2 tries remaining): failed to receive response: Operation Timeout
   ; class=Os (2)
   error: failed to get `confy` as a dependency of package `hbb_common v0.1.0 (D:\rustdesk\rustdesk\rustdesk\libs\hbb_common)`

   Caused by:
     failed to load source for dependency `confy`

   Caused by:
     Unable to update https://github.com/open-trade/confy#27fa1294

   Caused by:
     object not found - no match for id (27fa12941291b44ccd856aef4a5452c1eb646047); class=Odb (9); code=NotFound (-3)
```

Kemungkinan pembuat paket melakukan `git force push` sehingga commit sebelumnya tertimpa.

### Solusi

Jalankan `cargo update` untuk memaksa pembaruan paket.



## VCPKG_ROOT belum diatur

### Error

```
thread 'main' panicked at 'Failed to find package: VcpkgNotFound("No vcpkg installation found. Set the VCPKG_ROOT environment variable or run 'vcpkg integrate install'")', libs\scrap\build.rs:7:45
```

### Solusi

Tambahkan environment variable `VCPKG_ROOT`, atau jalankan dengan `VCPKG_ROOT=<vcpkg_dir> cargo run`.



## clang belum terinstall, atau LIBCLANG_PATH belum diatur

### Error

```
thread 'main' panicked at 'Unable to find libclang: "couldn't find any valid shared libraries matching: ['clang.dll', 'libclang.dll'], set the `LIBCLANG_PATH` environment variable to a path where one of these files can be found (invalid: [])"', C:\Users\selfd\.cargo\registry\src\mirrors.ustc.edu.cn-61ef6e0cd06fb9b8\bindgen-0.59.2\src/lib.rs:2144:31
```

### Solusi

Install [LLVM](https://releases.llvm.org/download.html), lalu tambahkan environment variable `LIBCLANG_PATH` yang mengarah ke `llvm_install_dir/bin`.
