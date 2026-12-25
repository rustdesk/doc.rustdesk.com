---
title: Pengaturan Lanjutan
weight: 49
description: "Referensi pengaturan lanjutan pada custom client RustDesk, termasuk tingkat prioritas dan perilaku opsi untuk setelan override, default, user, dan strategi."
keywords: ["rustdesk advanced settings", "rustdesk custom client settings", "rustdesk privilege levels", "rustdesk override settings", "rustdesk default settings"]
---

Gunakan referensi ini untuk memahami pengaturan lanjutan pada custom client RustDesk serta prioritas penerapannya di berbagai tingkatan.

Seluruh opsi konfigurasi lanjutan untuk custom client dibahas lengkap di halaman ini.

## Apa itu pengaturan lanjutan pada custom client RustDesk?

Pengaturan lanjutan adalah opsi konfigurasi teknis mendalam yang dapat Anda kendalikan lewat custom client RustDesk, setelan lokal pengguna, maupun kebijakan server (*Strategy*). Opsi ini penting saat Anda perlu menerapkan standarisasi konfigurasi secara seragam di banyak perangkat, atau ingin kontrol ketat terhadap keamanan, izin akses, dan perilaku antarmuka.

## Bagaimana prioritas pengaturan bekerja?

| Sumber | Prioritas |
| --- | --- |
| Override | Tertinggi |
| Strategy | Tinggi |
| User | Sedang |
| Default | Terendah |

## Ringkasan cepat pengaturan lanjutan

- Pengaturan Override memiliki prioritas tertinggi dan menimpa sumber lainnya
- Pengaturan Strategi (*Strategy*) dapat menimpa setelan pengguna dan setelan default
- Pengaturan Pengguna (*User*) hanya berlaku jika tidak ditimpa oleh Strategi atau Override
- Pengaturan Default (*Default*) berfungsi sebagai nilai cadangan awal jika belum diubah pengguna
- Halaman ini adalah referensi lengkap untuk key pengaturan, nilai yang valid, nilai default, dan contohnya

## Tingkat Prioritas Pengaturan

Terdapat empat tingkatan pengaturan:

1. Pengaturan Override, dikonfigurasi di `Web Console` → `Custom Clients`
2. Pengaturan Default, dikonfigurasi di `Web Console` → `Custom Clients`
3. Pengaturan Pengguna (*User*), diatur langsung di aplikasi client RustDesk
4. Pengaturan Strategi (*Strategy*), dikonfigurasi di `Web Console` → `Strategies`

Hierarki urutan prioritas pengaturan ini adalah: `Override > Strategy > User > Default`.

## Pengaturan Keamanan

### access-mode

Mengatur mode akses (izin kontrol) untuk koneksi masuk.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | custom, full, view | custom | `access-mode=custom` |

### enable-keyboard

Mengizinkan kontrol keyboard dan mouse untuk koneksi masuk.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable keyboard
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-keyboard=Y` |

### enable-clipboard

Mengizinkan salin-tempel (sinkronisasi clipboard) untuk koneksi masuk.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable clipboard
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-clipboard=Y` |

### enable-file-transfer

Mengizinkan salin-tempel file atau sesi transfer file untuk koneksi masuk.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable file transfer
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-file-transfer=Y` |


### enable-camera

Mengizinkan akses kamera untuk koneksi masuk.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable camera
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-camera=Y` |

### enable-terminal

Mengizinkan akses command line / terminal untuk koneksi masuk.

**Lokasi**:

**Desktop** Pengaturan → Keamanan → Izin → Izinkan terminal

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-terminal=Y` |

### enable-remote-printer

Mengizinkan pencetakan jarak jauh (printer remote) untuk koneksi masuk.

**Lokasi**:

1. **Windows** Pengaturan → Keamanan → Izin → Izinkan remote printer

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-remote-printer=Y` |

### enable-audio

Mengizinkan transmisi audio komputer lokal ke komputer pengendali.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable audio
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-audio=Y` |

### enable-tunnel

Mengaktifkan fitur TCP port forwarding / tunneling.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable TCP tunneling
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-tunnel=Y` |

### enable-remote-restart

Mengizinkan komputer pengendali untuk merestart komputer ini dari jarak jauh.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable remote restart
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-remote-restart=Y` |

### enable-record-session

Mengizinkan sesi remote ini direkam.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable recording session
2. **Mobile** Pengaturan → Bagikan layar → Izinkan perekaman sesi

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-record-session=Y` |

### enable-block-input

Mengizinkan komputer pengendali mengunci/memblokir input fisik dari pengguna lokal saat sesi berlangsung.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable blocking user input (Windows only)
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-block-input=Y` |

### enable-privacy-mode

Menentukan apakah komputer lokal mengizinkan pengendali mengaktifkan mode privasi (mematikan layar lokal).

Berbeda dengan [`privacy-mode`](#privacy-mode): opsi tersebut mengatur status default mode privasi pada setiap peer saat terhubung, sedangkan `enable-privacy-mode` adalah izin mutlak apakah mode privasi diperbolehkan atau ditolak.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable privacy mode

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-privacy-mode=Y` |

### allow-remote-config-modification

Mengizinkan komputer pengendali mengubah pengaturan pada aplikasi RustDesk komputer yang dikontrol.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Izin → Enable remote configuration modification
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-remote-config-modification=Y` |

### enable-lan-discovery

Mengizinkan perangkat lain di jaringan lokal (LAN) mendeteksi keberadaan komputer ini.

Setelah deteksi LAN aktif, fitur [WOL](https://en.wikipedia.org/wiki/Wake-on-LAN) (Wake-on-LAN) dapat digunakan jika didukung oleh kartu jaringan lokal.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Keamanan → Tolak deteksi LAN
2. **Mobile** Pengaturan → Bagikan layar → Tolak deteksi LAN

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| Y | Y, N | Y | `enable-lan-discovery=Y` |

### direct-server

Mengaktifkan koneksi langsung antarperangkat via IP tanpa melalui server ID/Relay.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Keamanan → Izinkan akses langsung via IP
2. **Mobile** Pengaturan → Bagikan layar → Akses langsung via IP

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `direct-server=Y` |

### direct-access-port

Nomor port yang digunakan untuk akses langsung via IP.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Keamanan → Port akses langsung IP (tampil jika opsi akses IP dicentang)
2. **Mobile** Pengaturan → Bagikan layar → Akses langsung via IP

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N |  | 21118 | `direct-access-port=21118` |

### ip-blacklist

Klien yang dikendalikan memblokir koneksi masuk jika IP sumber cocok dengan entri dalam daftar blokir, meskipun `whitelist` mengizinkannya.

Untuk menerapkan `ip-blacklist` melalui strategi Server Pro, klien yang dikendalikan harus menyertakan perubahan dari [PR #17759](https://github.com/rustdesk/rustdesk/pull/17759). Klien lama mengabaikan aturan ini tanpa peringatan.

**Lokasi**

1. **Desktop** Pengaturan → Keamanan → Keamanan → Gunakan daftar IP yang diblokir
2. **Mobile** Pengaturan → Bagikan Layar → Gunakan daftar IP yang diblokir

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Alamat IPv4/IPv6 atau rentang CIDR, dipisahkan dengan koma | Kosong atau `,` (nonaktif) | `ip-blacklist=192.0.2.7,203.0.113.0/24,2001:db8::/64` |

### whitelist

Mengaktifkan daftar putih (whitelist) alamat IP yang diizinkan terhubung.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Keamanan → Gunakan whitelist IP
2. **Mobile** Pengaturan → Bagikan layar → Gunakan whitelist IP

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | `,` or `<ip1>,<ip2>,<ip3>` | `,` means no filter | `whitelist=,` |

Mendukung notasi CIDR, contoh: `whitelist=192.168.1.0/24,10.0.0.5`.

### id-whitelist

Mengaktifkan daftar putih (whitelist) ID. Hanya ID yang terdaftar yang boleh terhubung ke komputer ini.

Mendukung wildcard: `*` untuk banyak karakter acak, `?` untuk tepat satu karakter. Pemeriksaan tidak membedakan huruf besar/kecil (*case-insensitive*).

**Catatan**: Fitur ini hanya menyaring siapa yang boleh mencoba masuk, bukan sebagai pengganti kata sandi atau 2FA.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Keamanan → Gunakan whitelist ID
2. **Mobile** Pengaturan → Bagikan layar → Gunakan whitelist ID

| Perlu Instalasi | Nilai | Default | Contoh | Version |
| :------: | :------: | :------: | :------: | :------: |
| N | `,` or `<id1>,<id2>,<id3>` | `,` means no filter | `id-whitelist=123456789,98765432?,abc*` | >= 1.5.0 |

### allow-auto-disconnect & auto-disconnect-timeout

Menutup sesi remote masuk secara otomatis jika tidak ada aktivitas pengguna dalam rentang waktu tertentu.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Keamanan → Putus sesi otomatis saat tidak aktif
2. **Mobile** Pengaturan → Bagikan layar → Putus sesi otomatis saat tidak aktif

| Option | Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: | :------: |
| allow-auto-disconnect | N | Y, N | N | `allow-auto-disconnect=Y` |
| auto-disconnect-timeout | N | Timeout in minutes | 10 | `auto-disconnect-timeout=10` |

### allow-only-conn-window-open

Hanya mengizinkan koneksi masuk jika jendela aplikasi RustDesk sedang terbuka.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Keamanan → Hanya izinkan koneksi saat jendela terbuka
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| Y | Y, N | N | `allow-only-conn-window-open=N` |

### approve-mode

Metode persetujuan koneksi masuk: otomatis via password, klik manual, atau keduanya.

**Lokasi**:

1. **Desktop** Pengaturan → Keamanan → Kata sandi → Menu dropdown
2. **Mobile** Bagikan layar → Menu dropdown di pojok kanan atas

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | password, click, password-click | password-click | `approve-mode=password-click` |

### verification-method

Jenis password yang diizinkan untuk otentikasi. `temporary password` merujuk ke password acak satu kali pakai.

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | use-temporary-password, use-permanent-password, use-both-passwords | use-both-passwords | `verification-method=use-permanent-password` |

### temporary-password-length

1. **Desktop** Pengaturan → Keamanan → Kata sandi → Panjang password sekali pakai
2. **Mobile** Bagikan layar → Menu dropdown di pojok kanan atas → One-time password length

Jumlah karakter untuk password sementara (*one-time password*).

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | 6, 8, 10 | `temporary-password-length=6` |

### proxy-url

Alamat URL server proxy.

Saat ini mendukung protokol `http` dan `socks5`.

**Lokasi**:

1. **Desktop** Pengaturan → Jaringan → Proxy → Proxy Socks5/Http(s)
2. **Mobile**

Contoh:

1. **http** `proxy-url=http://192.168.0.2:12345`
2. **https** `proxy-url=https://192.168.0.2:12345`
3. **socks5** `proxy-url=socks5://192.168.0.2:1080`

### proxy-username & proxy-password

Nama pengguna dan kata sandi otentikasi proxy.

**Lokasi**:

1. **Desktop** Pengaturan → Jaringan → Proxy → Proxy Socks5/Http(s)
2. **Mobile**

| Option | Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: | :------: |
| proxy-username | N | | | `proxy-username=user` |
| proxy-password | N | | | `proxy-password=pass` |

## Pengaturan Umum

### theme

Mengatur tema tampilan aplikasi client RustDesk.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Tema
2. **Mobile** Pengaturan → Pengaturan → Tema

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | dark, light, system | system | `theme=system` |

### lang

Mengatur bahasa antarmuka aplikasi client RustDesk.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Bahasa
2. **Mobile** Pengaturan → Pengaturan → Bahasa

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | default, ar, bg, ... | default | `lang=default` |

Bahasa yang saat ini tersedia:

ar, bg, ca, cs, da, de, el, en, eo, es, et, fa, fr, he, hr, hu, id, it, ja, ko, kz, lt, lv, nb, nl, pl, pt, ro, ru, sk, sl, sq, sr, sv, th, tr, uk, vn, zh-cn, zh-tw

Anda dapat melihat file [LANGS](https://github.com/rustdesk/rustdesk/blob/master/src/lang.rs#L45) pada source code untuk daftar bahasa terbaru.

### allow-auto-record-incoming

Merekam sesi koneksi masuk secara otomatis.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Perekaman → Rekam sesi masuk otomatis
2. **Mobile** Pengaturan → Perekaman → Rekam sesi masuk otomatis

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-auto-record-incoming=Y` |

### allow-auto-record-outgoing

Merekam sesi koneksi keluar secara otomatis.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Perekaman → Rekam sesi keluar otomatis
2. **Mobile** Pengaturan → Perekaman → Rekam sesi keluar otomatis

| Perlu Instalasi | Nilai | Default | Contoh | Version |
| :------: | :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-auto-record-outgoing=Y` | >= 1.3.2 |

### hide-recording-button

Menyembunyikan tombol rekam pada toolbar sesi remote di sisi pengendali. Opsi ini tidak mematikan perekaman otomatis; jika perekaman keluar aktif, sesi tetap direkam tanpa bisa dihentikan oleh user dari toolbar.

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `hide-recording-button=Y` |

### video-save-directory

Folder penyimpanan file video hasil rekaman sesi.

Jika komputer Windows ini dikontrol orang lain dan berjalan sebagai service, gunakan opsi [`windows-service-video-save-directory`](#windows-service-video-save-directory) untuk menentukan lokasi rekaman.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Perekaman → Folder penyimpanan rekaman
2. **Mobile** Pengaturan → Perekaman

Nilai default:

1. **macOS** ~/Movies/**app_name**
2. **Linux** ~/Videos/**app_name**
3. **Windows** %USERPROFILE%\Videos\\**app_name**
4. **Android** /Storage/emulated/0/**app_name**/ScreenRecord

**Catatan**: Ganti **app_name** dengan nama aplikasi Anda saat ini (misalnya RustDesk).

### windows-service-video-save-directory

Lokasi folder penyimpanan rekaman saat client Windows berjalan sebagai service sistem. Path wajib berupa jalur absolut. Path relatif atau kosong akan diabaikan dan menggunakan folder default.

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| Y | Absolute Windows path | `<system drive>\ProgramData\<app_name>\recording` | `windows-service-video-save-directory=D:\RustDesk\recordings` |

### allow-auto-update

Mengizinkan pembaruan otomatis. Saat aktif, client akan mengunduh dan menginstal rilis resmi terbaru dari GitHub saat versi baru tersedia.

Opsi ini hanya berlaku pada Windows jika Tipe Koneksi diatur ke Dua Arah (*Bidirectional*) atau Masuk (*Incoming*). Tidak berlaku untuk koneksi Keluar (*Outgoing*).

**Lokasi**:

1. **Windows** Pengaturan → Umum → Lainnya → Pembaruan otomatis

| Perlu Instalasi | Nilai | Default | Contoh | Version |
| :------: | :------: | :------: | :------: | :------: |
| Y | Y, N | N | `allow-auto-update=Y` | >= 1.4.6 |

### enable-confirm-closing-tabs

Menentukan apakah perlu menampilkan dialog konfirmasi sebelum menutup semua tab remote.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Lainnya → Konfirmasi sebelum menutup banyak tab
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-confirm-closing-tabs=Y` |

### allow-close-other-connections-on-remote-desktop-window-close

Atur opsi lokal ini ke `Y` di client Flutter native pada perangkat pengendali. Saat Anda menutup tab atau jendela desktop jarak jauh terakhir untuk suatu perangkat secara manual, client juga menutup transfer file, sesi kamera, terminal, terowongan TCP, dan koneksi RDP ke perangkat tersebut. Koneksi ke perangkat lain tetap terbuka.

Opsi ini tidak terpicu jika tampilan desktop lain untuk perangkat yang sama masih terbuka atau jika koneksi desktop terputus sementara. [PR #17447](https://github.com/rustdesk/rustdesk/pull/17447)

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-close-other-connections-on-remote-desktop-window-close=Y` |

### enable-abr

Mengaktifkan penyesuaian bitrate otomatis sesuai kualitas jaringan (*adaptive bitrate*).

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Lainnya → Bitrate adaptif
2. **Mobile** Pengaturan → Bagikan layar → Bitrate adaptif (beta)

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-abr=Y` |

### allow-remove-wallpaper

Menghilangkan wallpaper desktop saat ada koneksi masuk untuk menghemat bandwidth.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Lainnya → Hapus wallpaper saat sesi masuk
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-remove-wallpaper=N` |

### enable-open-new-connections-in-tabs

Menentukan apakah koneksi baru dibuka di tab baru atau jendela terpisah.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Lainnya → Buka koneksi di tab baru
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-open-new-connections-in-tabs=Y` |

### allow-always-software-render

Selalu menggunakan rendering grafis berbasis software (CPU) tanpa akselerasi hardware.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Lainnya → Selalu gunakan software rendering
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-always-software-render=N` |

### enable-hwcodec

Mengaktifkan enkoding grafis berbasis hardware (GPU) agar tampilan lebih lancar dan hemat CPU.

**Lokasi**:

1. **Desktop**
2. **Mobile** Pengaturan → Hardware codec

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-hwcodec=Y` |

### peer-card-ui-type

Mengatur tata letak kartu perangkat: "Kotak besar", "Kotak kecil", atau "Daftar".

**Lokasi**:

1. **Desktop** Beranda → Panel peer → Ikon grid pojok kanan atas
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | 0, 1, 2 | 0 | `peer-card-ui-type=0` |

**0** Big tiles  
**1** Small tiles  
**2** List

### peer-sorting

Mengatur urutan tampilan kartu perangkat.

**Lokasi**:

1. **Desktop** Beranda → Panel peer → Ikon sortir pojok kanan atas
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Remote ID, Remote Host, Username | Remote ID | `peer-sorting=Remote ID` |

### sync-ab-with-recent-sessions

Menentukan apakah daftar sesi terakhir otomatis disinkronkan ke buku alamat (*address book*).

**Lokasi**:

1. **Desktop** Beranda → Panel peer → Buku alamat → Tag → Menu dropdown → Sinkronkan sesi terakhir
2. **Mobile** Beranda → Panel peer → Buku alamat → Tag → Menu dropdown → Sinkronkan sesi terakhir

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `sync-ab-with-recent-sessions=N` |

### sync-ab-tags

Menentukan apakah tag pada buku alamat perlu diurutkan.

**Lokasi**:

1. **Desktop** Beranda → Panel peer → Buku alamat → Tag → Menu dropdown → Urutkan tag
2. **Mobile** Beranda → Panel peer → Buku alamat → Tag → Menu dropdown → Urutkan tag

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `sync-ab-tags=N` |

### filter-ab-by-intersection

Memfilter perangkat di buku alamat berdasarkan irisan (*intersection*) tag yang dipilih.

**Pratinjau**: [PR #5985](https://github.com/rustdesk/rustdesk/pull/5985)

**Lokasi**:

1. **Desktop** Beranda → Panel peer → Buku alamat → Tag → Menu dropdown → Filter irisan tag
2. **Mobile** Beranda → Panel peer → Buku alamat → Tag → Menu dropdown → Filter irisan tag

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `filter-ab-by-intersection=N` |

### use-texture-render

**Lokasi**:

**Desktop** Pengaturan → Umum → Lainnya → Gunakan rendering tekstur

Menggunakan rendering tekstur GPU agar gambar lebih halus. Nonaktifkan jika terjadi masalah tampilan pada monitor tertentu. Khusus desktop.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | linux:Y, macOS:N, win7:N, win10+:Y | `use-texture-render=Y` |

### enable-tcp-punch

Mengaktifkan teknik TCP hole punching untuk koneksi langsung peer-to-peer. Aktif secara default.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Lainnya → Izinkan TCP hole punching
2. **Mobile** Pengaturan → Izinkan TCP hole punching

Tersedia mulai RustDesk 1.5.0

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | Y | `enable-tcp-punch=N` |

### enable-udp-punch

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Lainnya → Izinkan UDP hole punching
2. **Mobile** Pengaturan → Izinkan UDP hole punching

Tersedia mulai RustDesk 1.4.1, RustDesk Server Pro 1.6.2

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | selfhost:N, otherwise:Y | `enable-udp-punch=N` |

### enable-ipv6-punch

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Lainnya → Izinkan koneksi P2P IPv6
2. **Mobile** Pengaturan → Umum → Lainnya → Izinkan koneksi P2P IPv6

Tersedia mulai RustDesk 1.4.1, RustDesk Server Pro 1.6.2

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | selfhost:N, otherwise:Y | `enable-ipv6-punch=N` |

### enable-webrtc

Mengaktifkan koneksi peer-to-peer berbasis WebRTC. Pada server self-host opsi ini nonaktif secara default; atur `enable-webrtc=Y` untuk mengaktifkannya.

**Lokasi**:

1. **Desktop** Pengaturan → Umum → Lainnya → Izinkan koneksi P2P WebRTC
2. **Mobile** Pengaturan → Izinkan koneksi P2P WebRTC

Tersedia mulai RustDesk 1.5.0, RustDesk Server Pro 1.8.7

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | selfhost:N, otherwise:Y | `enable-webrtc=Y` |

### relay-fallback-delay

Berapa lama (dalam detik) koneksi relay menunggu upaya koneksi langsung WebRTC sebelum relay mengambil alih sepenuhnya. Perpanjang waktu jika koneksi internet lambat, atau persingkat jika ingin langsung memakai relay.

Hanya berlaku jika WebRTC aktif (`enable-webrtc`). Kolom disembunyikan jika WebRTC nonaktif. Kosongkan untuk memakai nilai default 2.5 detik.

**Lokasi**:

**Desktop** Pengaturan → Umum → Lainnya → Izinkan koneksi P2P WebRTC → Waktu tunda relay (detik)

Tersedia mulai RustDesk 1.5.0

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Positive number of seconds, or empty | 2.5 | `relay-fallback-delay=2.5` |

### api-idle-heartbeat-interval-seconds

Atur seberapa sering client mengirim heartbeat ke API server saat tidak ada sesi aktif. Interval lebih panjang mengurangi trafik pada koneksi meteran. Selama sesi aktif, client mengirim heartbeat setiap 3 detik. Pengaturan ini berlaku untuk client desktop dan Android.

Tersedia mulai RustDesk 1.5.4

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Whole seconds from 15 to 300 | 15 | `api-idle-heartbeat-interval-seconds=60` |

## Pengaturan Tampilan

### view-only

Mengatur opsi "hanya lihat" (*view-only*) secara default pada setiap peer setelah koneksi pertama.

Selanjutnya opsi "view-only" di pengaturan masing-masing peer akan mengontrol izin interaksi sesi.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Mode lihat
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Mode lihat

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `view-only=Y` |

### show-monitors-toolbar

Menentukan apakah tombol pemilihan monitor ditampilkan di toolbar sesi.

![show-monitors-toolbar](/docs/en/self-host/client-configuration/advanced-settings/images/show-monitors-toolbar.png)

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Tampilkan toolbar monitor
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-monitors-toolbar=Y` |

### collapse-toolbar

Menentukan apakah toolbar remote otomatis disembunyikan/diciutkan setelah terhubung.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Ciutkan toolbar
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `collapse-toolbar=Y` |

### show-remote-cursor

Mengatur opsi tampilan kursor remote secara default untuk setiap peer setelah koneksi pertama.

Selanjutnya opsi kursor remote di tiap perangkat akan mengatur apakah kursor mouse lawan terlihat di layar.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Tampilkan kursor remote
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Tampilkan kursor remote

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-remote-cursor=N` |

### follow-remote-cursor

Mengatur opsi pergerakan layar mengikuti kursor remote secara default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur apakah layar otomatis bergeser mengikuti pergerakan kursor.

**Pratinjau**: [PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Ikuti kursor remote
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Ikuti kursor remote

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `follow-remote-cursor=Y` |

### follow-remote-window

Mengatur opsi fokus layar mengikuti jendela aktif lawan secara default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur apakah layar otomatis bergeser mengikuti fokus jendela aktif lawan.

**Pratinjau**: [PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Ikuti fokus jendela remote
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Ikuti fokus jendela remote

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `follow-remote-window=Y` |

### zoom-cursor

Mengatur opsi pembesaran kursor secara default untuk setiap peer setelah koneksi pertama.

Selanjutnya opsi di tiap perangkat akan mengatur apakah ukuran kursor ikut diskalakan sesuai rasio layar.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Perbesar kursor
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `zoom-cursor=Y` |

### show-quality-monitor

Mengatur opsi penampil status kualitas jaringan (ping/FPS) secara default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur apakah indikator performa ditampilkan di layar.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Tampilkan monitor kualitas
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Tampilkan monitor kualitas

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-quality-monitor=Y` |

### disable-audio

Mengatur opsi pembisuan suara remote secara default untuk setiap peer setelah koneksi pertama.

Selanjutnya opsi di tiap perangkat akan mengatur apakah audio dari komputer lawan diputar atau dibisukan.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Bisukan suara
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Bisukan suara

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `disable-audio=Y` |

### enable-file-copy-paste

Mengatur izin salin-tempel file via clipboard secara default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur apakah transfer file lewat clipboard diizinkan.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Izinkan salin-tempel file (khusus Windows)
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `enable-file-copy-paste=Y` |

### disable-clipboard

Mengatur opsi penonaktifan sinkronisasi clipboard teks secara default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur apakah salin-tempel teks diizinkan.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Matikan sinkronisasi clipboard
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Matikan sinkronisasi clipboard

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `disable-clipboard=Y` |

### lock-after-session-end

Mengatur opsi penguncian komputer remote otomatis saat sesi berakhir secara default.

Selanjutnya opsi di tiap perangkat akan menentukan apakah komputer remote langsung terkunci saat Anda keluar.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Kunci layar saat sesi berakhir
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Kunci layar saat sesi berakhir

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `lock-after-session-end=Y` |

### privacy-mode

Mengatur status mode privasi secara default untuk setiap peer setelah koneksi pertama.

Selanjutnya opsi di tiap perangkat akan mengatur apakah mode privasi otomatis aktif saat terhubung.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Mode privasi
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Mode privasi

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `privacy-mode=Y` |

### i444

Mengatur opsi color sampling kualitas penuh (YUV444 True Color) secara default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur apakah warna ditampilkan tanpa kompresi chroma subsampling.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → True color (4:4:4)
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → True color (4:4:4)

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `i444=Y` |

### reverse-mouse-wheel

Mengatur pembalikan arah scroll roda mouse secara default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur arah putaran scroll mouse.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Balik putaran roda mouse
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Balik putaran roda mouse

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `reverse-mouse-wheel=Y` |

### swap-left-right-mouse

Mengatur penukaran tombol klik kiri dan kanan mouse secara default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur penukaran tombol primer dan sekunder mouse.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Tukar klik kiri-kanan mouse
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Tukar klik kiri-kanan mouse

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `swap-left-right-mouse=Y` |

### displays-as-individual-windows

Mengatur tampilan multi-monitor lawan agar terpisah menjadi jendela masing-masing secara default.

Selanjutnya opsi di tiap perangkat akan mengatur pemisahan jendela monitor.

**Pratinjau**: [PR 5945](https://github.com/rustdesk/rustdesk/pull/5945)

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Tampilkan tiap monitor di jendela terpisah
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `displays-as-individual-windows=Y` |

### use-all-my-displays-for-the-remote-session

Mengatur penggunaan seluruh layar fisik lokal untuk sesi multi-monitor lawan secara default.

Selanjutnya opsi di tiap perangkat akan mengatur pemanfaatan seluruh layar fisik lokal.

**Pratinjau**: [PR 6064](https://github.com/rustdesk/rustdesk/pull/6064)

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Gunakan semua monitor lokal untuk remote
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `use-all-my-displays-for-the-remote-session=Y` |

### keyboard-mode

Atur mode keyboard default untuk peer yang belum punya preferensi tersimpan.

**Desktop dan Web** Pengaturan → Tampilan → Mode keyboard

Tersedia mulai RustDesk 1.5.4

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | `map`, `translate`, `legacy` | `map` | `keyboard-mode=translate` |

### view-style

Mengatur gaya tampilan layar default (skala asli vs adaptif) untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur gaya penskalaan layar.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Gaya tampilan default
2. **Mobile** Pengaturan → Pengaturan tampilan → Gaya tampilan default

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | original, adaptive | original | `view-style=original` |

### scroll-style

Mengatur gaya scrolling layar default jika resolusi remote lebih besar dari layar lokal.

Selanjutnya opsi di tiap perangkat akan mengatur metode scroll (otomatis, scrollbar, atau tepi layar).

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Gaya scroll default
2. **Mobile**

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | scrollauto, scrollbar, scrolledge | scrollauto | `scroll-style=scrollauto` |

**Catatan**: The `scrolledge` option is available starting from RustDesk 1.4.4.

### edge-scroll-edge-thickness

Mengatur ketebalan area tepi layar yang memicu scroll saat `scroll-style` diatur ke `scrolledge`.

Opsi ini hanya berlaku jika `scroll-style=scrolledge`.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Ketebalan batas scroll layar

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | 20-150 | 100 | `edge-scroll-edge-thickness=100` |

**Catatan**: Opsi ini tersedia mulai dari RustDesk 1.4.4.

### image-quality

Mengatur profil kualitas gambar bawaan untuk setiap peer setelah koneksi pertama.

Selanjutnya opsi di tiap perangkat akan mengatur tingkat kualitas gambar (terbaik, seimbang, rendah, atau kustom).

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Kualitas gambar default
2. **Mobile** Pengaturan → Pengaturan tampilan → Kualitas gambar default

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | best, balanced, low, custom | balanced | `image-quality=balanced` |

### custom-image-quality

Mengatur nilai bitrate/kualitas gambar kustom secara default jika profil kualitas disetel ke kustom.

Selanjutnya opsi di tiap perangkat akan mengatur nilai kualitas kustom tersebut.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Kualitas gambar default → Custom
2. **Mobile** Pengaturan → Pengaturan tampilan → Kualitas gambar default → Custom

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | [10.0, 2000.0] | 50.0 | `custom-image-quality=50` |

### custom-fps

Mengatur batas frame-rate (FPS) default jika profil kualitas disetel ke kustom.

Selanjutnya opsi di tiap perangkat akan menentukan target FPS pada mode kustom.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Kualitas gambar default → Custom
2. **Mobile** Pengaturan → Pengaturan tampilan → Kualitas gambar default → Custom

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | [5, 120] | 30 | `custom-fps=30` |

### codec-preference

Mengatur preferensi codec video (kompresi grafis) default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur pemilihan codec grafis.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Codec video default
2. **Mobile** Pengaturan → Pengaturan tampilan → Codec video default

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | auto, vp8, vp9, av1, h264, h265 | auto | `codec-preference=auto` |

**Perhatian**: Options other than "vp8" and "vp9" may not work. This depends on what your machine supports.

### terminal-persistent

Mengatur agar sesi terminal tetap berjalan di latar belakang saat koneksi terputus.

Selanjutnya opsi di tiap perangkat akan mengatur persistensi sesi terminal.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Opsi default lainnya → Pertahankan sesi terminal saat terputus
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Pertahankan sesi terminal saat terputus

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `terminal-persistent=Y` |

### trackpad-speed

Mengatur kecepatan respon touchpad/trackpad secara default untuk setiap peer.

Selanjutnya opsi di tiap perangkat akan mengatur sensitivitas geseran trackpad.

**Lokasi**:

1. **Desktop** Pengaturan → Tampilan → Kecepatan trackpad default
2. **Mobile** Pengaturan → Pengaturan tampilan → Kecepatan trackpad default

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | [10, 1000] | 100 | `trackpad-speed=100` |

## Pengaturan Lainnya

### preset-address-book-name & preset-address-book-tag & preset-address-book-alias & preset-address-book-note

Menetapkan nama buku alamat, tag, alias, dan catatan perangkat secara otomatis saat deployment, https://github.com/rustdesk/rustdesk-server-pro/issues/257.
Anda dapat mengisi `preset-address-book-name` saja jika tidak ingin menyertakan tag.
Pastikan menggunakan nama buku alamat dan tag yang valid sesuai data di web console server Pro Anda.

| Option | Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: | :------: |
| preset-address-book-name | N | | | `preset-address-book-name=<address book name>` |
| preset-address-book-tag | N | | | `preset-address-book-tag=<address book tag name>` |
| preset-address-book-alias | N | | | `preset-address-book-alias=<device alias>` |
| preset-address-book-note | N | | | `preset-address-book-note=<device note>` |

`preset-address-book-alias` dan `preset-address-book-note` tersedia mulai RustDesk client >= 1.4.3, Pro >= 1.6.6.

### disable-group-panel

Menyembunyikan panel grup perangkat (panel di samping buku alamat, bernama "Perangkat yang dapat diakses" sejak v1.3.8) pada client RustDesk.

| Option | Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: | :------: |
| disable-group-panel | N | Y, N | N | `disable-group-panel=Y` |

### pre-elevate-service

Meminta hak akses administrator (UAC elevation) secara otomatis saat RustDesk versi portabel dijalankan.

| Option | Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: | :------: |
| pre-elevate-service | N | Y, N | N | `pre-elevate-service=Y` |

### disable-floating-window

Saat service Android aktif, jendela melayang (*floating window*) akan muncul agar sistem operasi tidak mematikan service RustDesk di latar belakang.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `disable-floating-window=Y` |

### floating-window-size

Saat service Android aktif, jendela melayang (*floating window*) akan muncul agar sistem operasi tidak mematikan service RustDesk di latar belakang. Jika ukurannya di bawah 120, tombol melayang akan sulit diklik. Ukuran yang terlalu kecil juga bisa membuat aplikasi latar belakang tetap dimatikan oleh sistem di beberapa perangkat.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| [32, 320] | 120 | `floating-window-size=120` |

### floating-window-untouchable

Secara default, mengetuk jendela melayang Android akan memunculkan menu. Jika diatur ke 'untouchable', sentuhan layar akan menembus jendela melayang ke aplikasi di bawahnya.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `floating-window-untouchable=Y` |

### floating-window-transparency

Mengatur tingkat transparansi jendela melayang Android. Nilai 0 menyamarkan jendela sepenuhnya sehingga tidak mengganggu pandangan.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| [0, 10] | 10 | `floating-window-transparency=5` |

### floating-window-svg

Ikon custom untuk jendela melayang Android dalam format SVG.
Saat mengisi nilai, tulis konten teks SVG dalam satu baris utuh dan perhatikan [batasan dukungan SVG](https://bigbadaboom.github.io/androidsvg/index.html).

| Default | Example |
| :------: | :------: |
| RustDesk icon | `floating-window-svg=<?xml version="1.0" standalone="no"?><!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg t="1717559129252" class="icon" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg" p-id="4248" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32"><path d="M950.857143 512c0 242.285714-196.571429 438.857143-438.857143 438.857143S73.142857 754.285714 73.142857 512 269.714286 73.142857 512 73.142857s438.857143 196.571429 438.857143 438.857143z" fill="#1296db" p-id="4249"></path></svg>` |

### keep-screen-on

Mencegah layar perangkat Android mati/tidur saat service aktif atau sedang dikontrol.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| never, during-controlled, service-on | during-controlled | `keep-screen-on=never` |

### keep-awake-during-incoming-sessions

Menjaga layar tetap menyala selama ada sesi remote masuk agar perangkat tidak masuk ke mode tidur (*sleep*).

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-incoming-sessions=N` |

### keep-awake-during-outgoing-sessions

Menjaga layar tetap menyala selama melakukan sesi remote keluar agar koneksi tidak terputus karena mode tidur.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-outgoing-sessions=N` |

### enable-directx-capture

Khusus sisi Windows yang dikontrol. Memprioritaskan tangkapan layar berbasis DirectX untuk performa maksimal dibanding metode lawas GDI.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | Y | `enable-directx-capture=N` |

### enable-android-software-encoding-half-scale

Khusus sisi Android yang dikontrol. Menentukan apakah enkoding software diskalakan ke separuh resolusi asli guna meningkatkan kelancaran streaming.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | Y | `enable-android-software-encoding-half-scale=N` |

### allow-remote-cm-modification

Menentukan apakah komputer pengendali diizinkan mengklik jendela persetujuan (*accept window*) untuk menyetujui koneksi atau mengubah izin.

https://github.com/rustdesk/rustdesk/issues/7425

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-remote-cm-modification=Y` |

### enable-perm-change-in-accept-window

Menentukan apakah pengguna lokal boleh mengubah izin hak akses pada jendela persetujuan sebelum menerima sesi masuk.

Pada desktop, opsi ini berlaku untuk seluruh daftar izin di jendela persetujuan. Pada Android, berlaku untuk: Transfer file, Rekam audio, dan Clipboard.

**Pratinjau**: https://github.com/rustdesk/rustdesk/pull/14875

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | Y | `enable-perm-change-in-accept-window=Y` |

### remove-preset-password-warning

Menghilangkan peringatan keamanan pada aplikasi jika custom client dipasangi kata sandi bawaan (*preset password*). 

https://github.com/rustdesk/rustdesk-server-pro/discussions/286

https://github.com/rustdesk/rustdesk/discussions/7956

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | Y | `remove-preset-password-warning=Y` |

### hide-general-settings

Menyembunyikan tab pengaturan `Umum` (*General*). Opsi ini tetap bekerja meskipun fitur `Disable settings` aktif.

https://github.com/rustdesk/rustdesk-server-pro/issues/1001

Tersedia mulai RustDesk 1.5.0

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `hide-general-settings=Y` |

### hide-security-settings / hide-network-settings / hide-server-settings / hide-proxy-settings / hide-websocket-settings / hide-remote-printer-settings

Menyembunyikan halaman tab pengaturan tertentu pada antarmuka client (Keamanan, Jaringan, Server, Proxy, WebSocket, Printer Remote).

https://github.com/rustdesk/rustdesk-server-pro/issues/263

https://github.com/rustdesk/rustdesk-server-pro/issues/276

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `hide-security-settings=Y` |

### hide-account-password-login

Atur opsi ini ke `Y` untuk menyembunyikan form username dan password pada dialog masuk akun client. Pengguna dapat masuk lewat penyedia OpenID Connect (OIDC) yang dikonfigurasi. Jika tidak ada penyedia tersedia, dialog menampilkan pesan dan pengguna tidak dapat masuk dari dialog tersebut.

Opsi ini hanya mengatur dialog masuk pada custom client berbasis Flutter. Pengaturan server menentukan apakah pengguna dapat masuk dengan password atau wajib memakai OIDC. [PR #17092](https://github.com/rustdesk/rustdesk/pull/17092)

Tersedia mulai RustDesk 1.5.4

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `hide-account-password-login=Y` |

### Visibilitas menu koneksi keluar

Di client pengendali, atur opsi ke `Y` untuk menyembunyikan tindakan terkait di menu kartu peer, menu di samping kolom ID jarak jauh, submenu permintaan persetujuan, dan toolbar sesi. Nilai default `N` mempertahankan pengaturan menu dan toolbar yang biasa digunakan.

| Opsi | Entri yang disembunyikan jika nilainya `Y` |
| --- | --- |
| `hide-view-camera-menu` | Lihat kamera |
| `hide-terminal-menu` | Terminal dan Terminal (Jalankan sebagai administrator) |
| `hide-tcp-tunneling-menu` | Terowongan TCP dan RDP |

Anda tetap dapat memulai koneksi melalui baris perintah atau tautan `rustdesk://` dengan izin yang sama pada perangkat tujuan. [PR #17442](https://github.com/rustdesk/rustdesk/pull/17442)

### Visibilitas toolbar sesi

Atur salah satu opsi ini ke `Y` pada client pengendali untuk menyembunyikan entri toolbar sesi terkait. Nilai default setiap opsi adalah `N`. Misalnya, jika Anda hanya mengatur `hide-toolbar-terminal=Y`, Terminal akan disembunyikan di toolbar tetapi tetap dapat dibuka dari layar utama atau kartu peer jika didukung.

Tersedia mulai RustDesk 1.5.4

| Opsi | Entri toolbar yang disembunyikan oleh `Y` |
| --- | --- |
| `hide-toolbar-os-password` | OS Password. Client native juga melewati pengisian otomatis OS password tersimpan. |
| `hide-toolbar-send-clipboard-keystrokes` | Send clipboard keystrokes (mengetik teks clipboard lokal pada perangkat remote). |
| `hide-toolbar-view-camera` | View camera |
| `hide-toolbar-terminal` | Terminal |
| `hide-toolbar-tcp-tunneling` | TCP tunneling |
| `hide-toolbar-switch-sides` | Switch sides |
| `hide-toolbar-screenshot` | Take screenshot |
| `hide-toolbar-voice-call` | Voice call. Chat teks tetap tersedia. |
| `hide-toolbar-display-settings` | Display settings, termasuk kontrol keyboard di dalam menu tersebut pada mobile. |
| `hide-toolbar-keyboard-settings` | Keyboard settings |

Menyembunyikan aksi juga mencegah shortcut sesi memulainya. Menyembunyikan menu Display atau Keyboard settings menonaktifkan shortcut dalam grup tersebut.

### hide-username-on-card

Menyembunyikan nama user OS pada kartu perangkat agar tampilan daftar perangkat lebih rapi dan tidak terpotong.

https://github.com/rustdesk/rustdesk-server-pro/issues/284#issuecomment-2216521407

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `hide-username-on-card=Y` |

### hide-help-cards

Menyembunyikan kartu peringatan hak akses UAC atau izin sistem pada antarmuka aplikasi.

https://github.com/rustdesk/rustdesk/issues/8687

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `hide-help-cards=Y` |

### display-name

Mengubah nama tampilan (*display name*) Anda yang muncul pada dialog persetujuan di komputer lawan saat Anda menghubungi.

https://github.com/rustdesk/rustdesk-server-pro/issues/277

### disable-udp

Memaksa client hanya menggunakan protokol TCP port 21116 (tidak menggunakan UDP 21116 sama sekali).

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `disable-udp=Y` |

### preset-user-name / preset-strategy-name / preset-device-group-name / preset-device-username / preset-device-name / preset-note

Menugaskan user, strategi, grup, atau nama perangkat secara otomatis ke server Pro saat client pertama kali berjalan.

https://github.com/rustdesk/rustdesk-server-pro/discussions/304

Grup perangkat tersedia mulai RustDesk client >= 1.3.8, Pro >= 1.5.0.

`preset-device-username`, `preset-device-name`, dan `preset-note` tersedia mulai RustDesk client >= 1.4.3, Pro >= 1.6.6.

### default-connect-password

Password default yang otomatis dipakai oleh sisi pengendali saat menghubungi komputer remote.

e.g. `default-connect-password=abcd1234`

### enable-trusted-devices

Mengizinkan perangkat terpercaya melewati verifikasi 2FA (*Two-Factor Authentication*).

https://github.com/rustdesk/rustdesk/discussions/8513#discussioncomment-10234494

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | Y | `enable-trusted-devices=N` |

### hide-tray

Menyembunyikan ikon RustDesk pada area notifikasi taskbar (*system tray*).

https://github.com/rustdesk/rustdesk-server-pro/issues/332

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `hide-tray=Y` |

### hide-stop-service

Menyembunyikan tombol untuk mematikan background service agar pengguna lokal tidak bisa mematikan service RustDesk sembarangan.

Saat service dalam keadaan mati, tombol untuk menyalakan service tetap ditampilkan.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `hide-stop-service=Y` |

### one-way-clipboard-redirection

Mencegah sinkronisasi clipboard dari komputer yang dikontrol ke komputer pengendali. Tersedia di RustDesk client >= 1.3.1 (sisi yang dikontrol).

https://github.com/rustdesk/rustdesk/discussions/7837

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `one-way-clipboard-redirection=Y` |

### one-way-file-transfer

Mencegah transfer file dari komputer yang dikontrol ke komputer pengendali. Tersedia di RustDesk client >= 1.3.1 (sisi yang dikontrol).

https://github.com/rustdesk/rustdesk/discussions/7837

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `one-way-file-transfer=Y` |


### sync-init-clipboard

Menyinkronkan isi awal clipboard saat koneksi pertama kali terhubung (hanya dari sisi pengendali ke komputer yang dikontrol). Tersedia di RustDesk client >= 1.3.1 (sisi pengendali).

https://github.com/rustdesk/rustdesk/discussions/9010

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `sync-init-clipboard=Y` |

### allow-logon-screen-password

Mengizinkan input kata sandi pada layar logon saat [mode persetujuan hanya-klik (click-only approve mode)](https://rustdesk.com/docs/id/self-host/client-configuration/advanced-settings/#approve-mode) digunakan. Tersedia di RustDesk client >= 1.3.1 (sisi yang dikontrol).

Saat aktif, kata sandi permanen juga diizinkan saat sesi berada di layar login atau layar kunci. Berlaku untuk mode persetujuan Klik, Kata Sandi, dan Keduanya. Tersedia di RustDesk client >= 1.4.7 (sisi yang dikontrol).

https://github.com/rustdesk/rustdesk/discussions/9269

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-logon-screen-password=Y` |

### allow-https-21114

Biasanya HTTPS menggunakan port 443. Jika port API server Anda secara khusus diatur ke 21114, client RustDesk secara default akan menghapus port tersebut. Mengatur opsi ini ke `Y` mengizinkan penggunaan port 21114 sebagai port HTTPS. Tersedia di RustDesk client >= 1.3.9.

https://github.com/rustdesk/rustdesk-server-pro/discussions/570

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-https-21114=Y` |

### allow-d3d-render

Rendering Direct3D (D3D) dapat menghasilkan FPS lebih tinggi dan mengurangi penggunaan CPU, tetapi layar remote mungkin menjadi hitam di beberapa perangkat. Tersedia di RustDesk client >= 1.3.9 (khusus Windows).

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-d3d-render=Y` |

### allow-hostname-as-id

[Gunakan nama komputer (hostname) sebagai ID](https://github.com/rustdesk/rustdesk-server-pro/discussions/483). Spasi pada nama komputer akan otomatis diganti tanda hubung (`-`). Pengaturan ini tidak dijamin 100% dan hanya berlaku saat pertama kali aplikasi dijalankan (pada client yang baru diinstal); jika terjadi bentrok ID, ID acak akan diberikan.

Tersedia di RustDesk client versi 1.4.0 dan lebih baru.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-hostname-as-id=Y` |

### allow-websocket

Menggunakan protokol WebSocket untuk menghubungkan server dan client. Hanya tersedia di RustDesk client >= 1.4.0 dan Server Pro >= 1.5.7. Perlu diingat bahwa WebSocket hanya mendukung koneksi melalui relay.

Agar WebSocket dapat berfungsi, Anda harus mengonfigurasi reverse proxy dengan benar: https://rustdesk.com/docs/id/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms

**Lokasi**:

1. **Desktop** Pengaturan → Jaringan → Gunakan WebSocket
2. **Mobile** Pengaturan → Gunakan WebSocket

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-websocket=Y` |

### allow-numeric-one-time-password

Mengaktifkan atau menonaktifkan password sekali pakai yang hanya berisi angka (*numeric only*).
Tersedia mulai dari RustDesk client >= 1.4.1 dan Server Pro >= 1.5.9.

**Diskusi**: https://github.com/rustdesk/rustdesk-server-pro/discussions/685

**Pratinjau**: https://github.com/rustdesk/rustdesk/pull/11846

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-numeric-one-time-password=Y` |

### register-device

Jangan daftarkan perangkat ini ke web console server Pro. 

**Hanya tersedia pada Server Pro >= 1.6.0 dan membutuhkan [lisensi custom2](https://rustdesk.com/pricing#custom2) serta kuota koneksi bersamaan >= 2.**

Jika `register-device=N`, fitur-fitur berikut tidak akan berfungsi pada perangkat ini:
- Log in
- `--assign` command
- `preset-address-book-name`, `preset-address-book-tag`, `preset-address-book-alias`, `preset-address-book-note` `preset-user-name`, `preset-strategy-name`, `preset-device-group-name`, `preset-device-username`, `preset-device-name`, `preset-note`
- Audit Logs
- Strategy

**Diskusi**: https://github.com/rustdesk/rustdesk-server-pro/discussions/672 and https://github.com/rustdesk/rustdesk-server-pro/discussions/182

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | Y | `register-device=N` |

### main-window-always-on-top

Selalu tampilkan jendela utama RustDesk di posisi paling depan (*always on top*).

**Diskusi**: https://github.com/rustdesk/rustdesk-server-pro/issues/761

Hanya tersedia di RustDesk client 1.4.2.

| Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `main-window-always-on-top=N` |

### relay-server

https://github.com/rustdesk/rustdesk-server-pro/issues/776#issuecomment-3306524913

### disable-discovery-panel

Menyembunyikan tab/panel `Terdeteksi` (*Discovered*) pada antarmuka client RustDesk.

| Option | Perlu Instalasi | Nilai | Default | Contoh |
| :------: | :------: | :------: | :------: | :------: |
| disable-discovery-panel | N | Y, N | N | `disable-discovery-panel=Y` |

### touch-mode

Mengatur apakah sesi remote control menggunakan mode sentuh (*touch mode*) atau mode mouse biasa.

#### Perbedaan Perilaku Versi

##### RustDesk (Sisi Pengendali) < 1.4.3

Setelah koneksi pertama, opsi ini menetapkan setelan "touch-mode" untuk masing-masing perangkat. Selanjutnya, setelan tersendiri pada setiap perangkat menentukan apakah mode sentuh atau mode mouse yang digunakan.

**Lokasi**:

1. **Desktop**
2. **Mobile** Pengaturan → Pengaturan tampilan → Opsi default lainnya → Mode sentuh

##### RustDesk (Sisi Pengendali) >= 1.4.3

Opsi ini mengontrol secara seragam apakah semua perangkat lawan menggunakan mode sentuh atau mode mouse, menimpa setelan masing-masing perangkat.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `touch-mode=Y` |

### show-virtual-mouse

https://github.com/rustdesk/rustdesk/pull/12911

Menampilkan kursor mouse virtual di layar saat mengontrol desktop dari HP Android/iOS.

**Lokasi**:

1. **Desktop**
2. **Mobile** Sesi remote -> bilah navigasi bawah -> bantuan gestur

Tersedia mulai RustDesk 1.4.3

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-mouse=Y` |

**Catatan**: Opsi ini sebaiknya dikonfigurasi pada **Pengaturan Default** (*Default settings*) bukan pada **Pengaturan Override** (*Override settings*).

### show-virtual-joystick

https://github.com/rustdesk/rustdesk/pull/12911

Menampilkan joystick virtual di layar saat mengontrol desktop dari perangkat mobile.

Opsi ini membutuhkan fitur **show-virtual-mouse** dalam kondisi aktif.

**Lokasi**:

1. **Desktop**
2. **Mobile** Sesi remote -> bilah navigasi bawah -> bantuan gestur

Tersedia mulai RustDesk 1.4.3

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-joystick=Y` |

**Catatan**: Opsi ini sebaiknya dikonfigurasi pada **Pengaturan Default** (*Default settings*) bukan pada **Pengaturan Override** (*Override settings*).

### allow-insecure-tls-fallback

Secara default, RustDesk memverifikasi validitas sertifikat SSL/TLS server.

Saat opsi ini aktif, RustDesk akan melewati pemeriksaan sertifikat jika terjadi kegagalan verifikasi TLS (berguna untuk sertifikat self-signed).

**Lokasi**:

1. **Desktop** Pengaturan → Jaringan → Izinkan fallback TLS tidak aman
2. **Mobile** Pengaturan → Izinkan fallback TLS tidak aman

Tersedia mulai RustDesk 1.4.4

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-insecure-tls-fallback=Y` |

### allow-ask-for-note

Meminta pihak pengendali mengisi catatan/log ringkas saat sesi remote selesai.

Jika opsi ini diaktifkan lewat antarmuka client dan Anda belum login, RustDesk akan meminta Anda login terlebih dahulu.

**Lokasi**:

1. **Desktop** Pengaturan → Lainnya → Minta catatan di akhir koneksi
2. **Mobile** Pengaturan → Minta catatan di akhir koneksi

Tersedia mulai RustDesk 1.4.4.

**Diskusi**: https://github.com/rustdesk/rustdesk/discussions/14606

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-ask-for-note=Y` |

### disable-change-permanent-password

Mencegah pengguna mengubah kata sandi permanen baik melalui antarmuka grafis maupun baris perintah.

Tersedia mulai RustDesk 1.4.5

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-permanent-password=Y` |

### disable-change-id

Mencegah pengguna mengganti ID perangkat baik melalui UI maupun baris perintah.

Tersedia mulai RustDesk 1.4.5

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-id=Y` |

### disable-unlock-pin

Menonaktifkan pembukaan kunci pengaturan menggunakan PIN. Pengguna wajib memiliki hak akses administrator sistem operasi.

Tersedia mulai RustDesk 1.4.5

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `disable-unlock-pin=Y` |

### allow-command-line-settings-when-settings-disabled

Mengizinkan konfigurasi melalui baris perintah (*command line*) meskipun menu pengaturan di antarmuka grafis telah dikunci.

Tersedia mulai RustDesk 1.4.7

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Y, N | N | `allow-command-line-settings-when-settings-disabled=Y` |

### quit-button-text

Mengubah label teks tombol Keluar (*Quit*) pada jendela utama client desktop mode penerima (*incoming-only*).

Jika opsi tidak diatur, kosong, atau hanya berisi spasi, label lokal bawaan tombol Keluar akan digunakan. Teks kustom ditampilkan apa adanya tanpa diterjemahkan.

| Nilai | Default | Contoh |
| :------: | :------: | :------: |
| Teks | Kosong (label lokal tombol Keluar) | `quit-button-text=Tutup` |
