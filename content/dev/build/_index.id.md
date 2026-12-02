---
title: Build
weight: 1
description: "Build dan kemas RustDesk dari source code. Mulai dari sini untuk panduan build kontributor di berbagai platform desktop yang didukung."
keywords: ["build rustdesk", "build source rustdesk", "pengemasan rustdesk", "panduan build kontributor rustdesk"]
---

Gunakan panduan build ini jika Anda ingin mengompilasi RustDesk dari source code untuk platform desktop. Lihat [build.py](https://github.com/rustdesk/rustdesk/blob/master/build.py) untuk pengemasan versi desktop.

## Apa saja yang dibahas di bagian build?

Bagian build membahas persiapan kontributor desktop untuk Linux, Windows, dan macOS. Gunakan panduan sesuai platform untuk instalasi dependensi, setup `vcpkg`, persiapan toolchain Rust, serta perintah build atau pengemasan akhir.

## Panduan build mana yang sebaiknya dipilih?

| Platform | Panduan |
| --- | --- |
| Linux | [Linux](/docs/id/dev/build/linux/) |
| Windows | [Windows](/docs/id/dev/build/windows/) |
| macOS | [macOS](/docs/id/dev/build/osx/) |
| Troubleshooting Windows | [FAQ untuk Windows](/docs/id/dev/build/faq/) |

{{% children depth="3" showhidden="true" %}}
