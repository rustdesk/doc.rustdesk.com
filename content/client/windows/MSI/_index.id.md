---
title: MSI
weight: 49
description: "Install RustDesk di Windows menggunakan paket MSI dan parameter command-line untuk silent deployment. Pelajari cara mengatur folder instalasi, pintasan, dukungan printer, dan opsi upgrade dengan msiexec."
keywords: ["rustdesk msi", "rustdesk silent install", "rustdesk msiexec", "rustdesk windows msi", "rustdesk installfolder", "rustdesk printer install"]
---

Gunakan paket MSI RustDesk jika Anda ingin melakukan instalasi otomatis (silent) di Windows menggunakan `msiexec` serta menggunakan parameter instalasi yang tersedia.

## Kapan sebaiknya menggunakan paket MSI?

Gunakan paket MSI jika Anda perlu men-deploy RustDesk secara standar di Windows lewat `msiexec`, tool manajemen paket, atau skrip silent install. Opsi ini paling cocok untuk lingkungan perusahaan yang sudah terbiasa dengan proses rollout dan upgrade berbasis MSI.

## Ringkasan cepat MSI

- MSI paling cocok untuk silent deployment di Windows
- Anda bisa mengatur lokasi folder instalasi, membuat pintasan (shortcut), dan instalasi printer
- Proses upgrade dapat memakai ulang pengaturan instalasi sebelumnya
- Versi sebelum `2024-08-05` mungkin mengalami kendala saat silent install dan repair
- Gunakan `/l*v install.log` jika Anda membutuhkan log instalasi yang lengkap

## Parameter

## INSTALLFOLDER

Folder tujuan instalasi.

**Default**: `[ProgramFiles6432Folder]\[app name]`, biasanya `C:\Program Files\[app name]`.


## CREATESTARTMENUSHORTCUTS

Menentukan apakah akan membuat pintasan di Start Menu.

**Default**:
1. Instalasi baru: default `1`.
2. Upgrade: mengikuti opsi instalasi sebelumnya.

| No | Nilai | Keterangan |
| :---: | :---: | :---: |
| 1 | `1` | Ya |
| 2 | `0` | Tidak |
| 3 | `Y` | Ya, sama dengan `1` |
| 4 | `N` | Tidak, sama dengan `0` |

## CREATEDESKTOPSHORTCUTS

Menentukan apakah akan membuat pintasan di Desktop.

**Default**:
1. Instalasi baru: default `1`.
2. Upgrade: mengikuti opsi instalasi sebelumnya.

| No | Nilai | Keterangan |
| :---: | :---: | :---: |
| 1 | `1` | Ya |
| 2 | `0` | Tidak |
| 3 | `Y` | Ya, sama dengan `1` |
| 4 | `N` | Tidak, sama dengan `0` |

## INSTALLPRINTER

Menentukan apakah printer virtual akan diinstall. Printer ini digunakan untuk mencetak dokumen dari perangkat yang dikendalikan ke printer lokal.

Tersedia sejak versi `1.3.9`.

**Default**:
1. Instalasi baru: default `1`.
2. Upgrade: mengikuti opsi instalasi sebelumnya.

| No | Nilai | Keterangan |
| :---: | :---: | :---: |
| 1 | `1` | Ya |
| 2 | `0` | Tidak |
| 3 | `Y` | Ya, sama dengan `1` |
| 4 | `N` | Tidak, sama dengan `0` |

# Contoh

**Perhatian**: Untuk versi sebelum `2024-08-05`, terdapat kendala pada silent install dan silent repair. Silakan uninstall terlebih dahulu, lalu install ulang.

## Install dengan parameter tambahan

Skrip untuk menjalankan Silent install, mengatur folder instalasi, tanpa pintasan desktop, dan membuat pintasan pada Start Menu.

```
msiexec /i RustDesk-1.msi /qn INSTALLFOLDER="D:\Program Files\RustDesk" CREATESTARTMENUSHORTCUTS="Y" CREATEDESKTOPSHORTCUTS="N" INSTALLPRINTER="N" /l*v install.log
```

**Catatan**: `/l*v install.log` berfungsi untuk menyimpan log eksekusi ke file `install.log`.

## Upgrade tanpa parameter

Upgrade dengan tetap menggunakan folder instalasi dan opsi dari instalasi sebelumnya.

```
msiexec /i RustDesk-2.msi /qn /l*v install.log
```

## Upgrade sambil mengubah opsi instalasi

```
msiexec /i RustDesk-1.msi /qn INSTALLFOLDER="C:\Program Files\RustDesk" CREATESTARTMENUSHORTCUTS="N" CREATEDESKTOPSHORTCUTS="N" INSTALLPRINTER="N" /l*v install.log
```
