---
title: Deployment Client
weight: 400
pre: "<b>2.4. </b>"
description: "Deploy client RustDesk dalam skala besar menggunakan PowerShell, batch script, atau bash macOS. Pasang RustDesk, terapkan string konfigurasi, dan atur kata sandi secara otomatis."
keywords: ["deployment client rustdesk", "deploy rustdesk powershell", "deployment massal rustdesk", "rustdesk intune", "rustdesk rmm", "silent install rustdesk"]
---

Panduan ini membahas instalasi dan deployment client RustDesk skala besar menggunakan skrip otomatisasi seperti PowerShell, batch file (CMD), dan shell bash untuk macOS/Linux. Jika Anda menginginkan cara termudah dan memiliki RustDesk Server Pro, gunakan generator client kustom (*custom client generator*): https://twitter.com/rustdesk/status/1788905463678951787.

{{% notice note %}}
Bacaan terkait: [menyiapkan akses tanpa pengawasan (unattended access)](https://rustdesk.com/blog/rustdesk-unattended-access-setup).
{{% /notice %}}

## Cara terbaik melakukan deployment client RustDesk skala besar

Untuk pengguna RustDesk Server Pro, metode termudah biasanya adalah **Custom Client Generator** karena pengaturan server sudah langsung ditanam ke dalam installer aplikasi. Bagi infrastruktur yang dikelola melalui sistem RMM, Microsoft Intune, GPO Active Directory, atau skrip internal perusahaan, penggunaan skrip PowerShell, batch, dan shell bash memberikan fleksibilitas penuh.

## Metode deployment mana yang sebaiknya Anda pilih?

| Metode | Paling cocok untuk | Alasan memilihnya |
| --- | --- | --- |
| Custom client generator | Pengguna RustDesk Server Pro | Paket installer siap pakai dengan pengaturan server terintegrasi |
| PowerShell | Manajemen armada Windows | Sangat ideal untuk integrasi RMM, Intune, dan instalasi otomatis |
| Batch / CMD | Skrip Windows sederhana | Berjalan langsung di lingkungan Windows tanpa konfigurasi execution policy |
| MSI | Deployment perangkat lunak Windows terpusat | Pilihan tepat jika alur kerja perusahaan berbasis paket installer MSI |
| Bash macOS | Manajemen armada komputer Mac | Instalasi otomatis lewat skrip untuk sistem operasi macOS |

## Parameter apa saja yang dibutuhkan skrip deployment?

Sebagian besar skrip deployment membutuhkan 3 hal mendasar:

- **String konfigurasi RustDesk** (`config string`) dari server Anda.
- **Hak akses administrator / root** agar skrip dapat memasang background service sistem.
- **Kebijakan kata sandi permanen**, baik di-generate acak oleh skrip maupun ditentukan secara manual.

Metode konfigurasi lainnya juga dibahas di panduan [Konfigurasi Client](/docs/id/self-host/client-configuration/).

Saat skrip dijalankan via RMM atau Intune, nilai ID dan kata sandi perangkat akan dicetak pada output terminal. Anda dapat menangkap nilai ini ke log terpusat. Untuk mengubah kata sandi acak menjadi kata sandi pilihan Anda sendiri, ganti baris penentu variabel kata sandi (`rustdesk_pw`) pada skrip yang sesuai.

## PowerShell (Windows)

```powershell
$ErrorActionPreference= 'silentlycontinue'

# Buat kata sandi acak 12 karakter untuk variabel password
$rustdesk_pw=(-join ((65..90) + (97..122) | Get-Random -Count 12 | % {[char]$_}))

# Ambil string konfigurasi dari Web Console server Anda dan masukkan di bawah ini
$rustdesk_cfg="configstring"

################################## Harap Jangan Ubah Baris di Bawah Ini #########################################

# Pastikan script berjalan sebagai Administrator di direktori saat ini
if (-Not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator))
{
    if ([int](Get-CimInstance -Class Win32_OperatingSystem | Select-Object -ExpandProperty BuildNumber) -ge 6000)
    {
        Start-Process PowerShell -Verb RunAs -ArgumentList "-NoProfile -ExecutionPolicy Bypass -Command `"cd '$pwd'; & '$PSCommandPath';`"";
        Exit;
    }
}

# Fungsi untuk mengambil versi dan tautan unduhan rilis terbaru
function getLatest()
{
    $Page = Invoke-WebRequest -Uri 'https://github.com/rustdesk/rustdesk/releases/latest' -UseBasicParsing
    $HTML = New-Object -Com "HTMLFile"
    try
    {
        $HTML.IHTMLDocument2_write($Page.Content)
    }
    catch
    {
        $src = [System.Text.Encoding]::Unicode.GetBytes($Page.Content)
        $HTML.write($src)
    }

    # Contoh tautan: https://github.com/rustdesk/rustdesk/releases/download/1.2.6/rustdesk-1.2.6-x86_64.exe
    $Downloadlink = ($HTML.Links | Where {$_.href -match '(.)+\/rustdesk\/rustdesk\/releases\/download\/\d{1}.\d{1,2}.\d{1,2}(.{0,3})\/rustdesk(.)+x86_64.exe'} | select -first 1).href

    # Perbaikan jika URL diawali "about:"
    $Downloadlink = $Downloadlink.Replace('about:', 'https://github.com')

    $Version = "unknown"
    if ($Downloadlink -match './rustdesk/rustdesk/releases/download/(?<content>.*)/rustdesk-(.)+x86_64.exe')
    {
        $Version = $matches['content']
    }

    if ($Version -eq "unknown" -or $Downloadlink -eq "")
    {
        Write-Output "ERROR: Versi atau link unduhan tidak ditemukan."
        Exit
    }

    # Kembalikan objek data
    $params += @{Version = $Version}
    $params += @{Downloadlink = $Downloadlink}
    $Result = New-Object PSObject -Property $params

    return($Result)
}

$RustDeskOnGitHub = getLatest

$rdver = ((Get-ItemProperty  "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\RustDesk\").Version)

if ($rdver -eq $RustDeskOnGitHub.Version)
{
    Write-Output "RustDesk $rdver sudah merupakan versi terbaru."
    Exit
}

if (!(Test-Path C:\Temp))
{
    New-Item -ItemType Directory -Force -Path C:\Temp | Out-Null
}

cd C:\Temp

Invoke-WebRequest $RustDeskOnGitHub.Downloadlink -Outfile "rustdesk.exe"
Start-Process .\rustdesk.exe --silent-install
Start-Sleep -seconds 20

$ServiceName = 'Rustdesk'
$arrService = Get-Service -Name $ServiceName -ErrorAction SilentlyContinue

if ($arrService -eq $null)
{
    Write-Output "Memasang background service..."
    cd $env:ProgramFiles\RustDesk
    Start-Process .\rustdesk.exe --install-service
    Start-Sleep -seconds 20
    $arrService = Get-Service -Name $ServiceName
}

while ($arrService.Status -ne 'Running')
{
    Start-Service $ServiceName
    Start-Sleep -seconds 5
    $arrService.Refresh()
}

cd $env:ProgramFiles\RustDesk\
.\rustdesk.exe --get-id | Write-Output -OutVariable rustdesk_id

.\rustdesk.exe --config $rustdesk_cfg

.\rustdesk.exe --password $rustdesk_pw

Write-Output "..............................................."
# Cetak nilai ID perangkat
Write-Output "RustDesk ID: $rustdesk_id"

# Cetak nilai Password perangkat
Write-Output "Password: $rustdesk_pw"
Write-Output "..............................................."
```

## Batch / CMD (Windows)

```bat
@echo off

REM Generate password acak 12 karakter
setlocal ENABLEEXTENSIONS ENABLEDELAYEDEXPANSION
set alfanum=ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789
set rustdesk_pw=
for /L %%b in (1, 1, 12) do (
    set /A rnd_num=!RANDOM! %% 62
    for %%c in (!rnd_num!) do (
        set rustdesk_pw=!rustdesk_pw!!alfanum:~%%c,1!
    )
)

REM Masukkan string konfigurasi dari web console Anda di bawah ini
set rustdesk_cfg="configstring"

REM ############################### Harap Jangan Ubah Baris di Bawah Ini #########################################

if not exist C:\Temp\ md C:\Temp\
cd C:\Temp\

curl -L "https://github.com/rustdesk/rustdesk/releases/download/1.2.6/rustdesk-1.2.6-x86_64.exe" -o rustdesk.exe

rustdesk.exe --silent-install
timeout /t 20

cd "C:\Program Files\RustDesk\"
rustdesk.exe --install-service
timeout /t 20

for /f "delims=" %%i in ('rustdesk.exe --get-id ^| more') do set rustdesk_id=%%i

rustdesk.exe --config %rustdesk_cfg%

rustdesk.exe --password %rustdesk_pw%

echo ...............................................
REM Tampilkan nilai variabel ID
echo RustDesk ID: %rustdesk_id%

REM Tampilkan nilai variabel Password
echo Password: %rustdesk_pw%
echo ...............................................
```

## MSI (Windows)

Anda juga dapat mendistribusikan installer `.msi` sebagai pengganti `rustdesk.exe --silent-install`.

Pelajari selengkapnya di [Panduan MSI Windows](/docs/id/client/windows/msi/).

## Bash macOS

```sh
#!/bin/bash

# Buat kata sandi acak untuk variabel password
rustdesk_pw=$(openssl rand -hex 4)

# Masukkan string konfigurasi dari Web Console server Anda
rustdesk_cfg="configstring"

################################## Harap Jangan Ubah Baris di Bawah Ini #########################################

# Minta hak akses root (sudo) jika belum berjalan sebagai root
[ "$UID" -eq 0 ] || exec sudo bash "$0" "$@"

# Direktori mount sementara untuk file DMG
mount_point="/Volumes/RustDesk"

# Unduh file rustdesk.dmg resmi
echo "Mengunduh installer RustDesk..."

if [[ $(arch) == 'arm64' ]]; then
    rd_link=$(curl -sL https://github.com/rustdesk/rustdesk/releases/latest | grep -Eo "(http|https)://[a-zA-Z0-9./?=_-]*/\d{1}.\d{1,2}.\d{1,2}/rustdesk.\d{1}.\d{1,2}.\d{1,2}.aarch64.dmg")
    dmg_file=$(echo $rd_link | grep -Eo "rustdesk.\d{1}.\d{1,2}.\d{1,2}.aarch64.dmg")
    curl -L "$rd_link" --output "$dmg_file"
else
    rd_link=$(curl -sL https://github.com/rustdesk/rustdesk/releases/latest | grep -Eo "(http|https)://[a-zA-Z0-9./?=_-]*/\d{1}.\d{1,2}.\d{1,2}/rustdesk.\d{1}.\d{1,2}.\d{1,2}.x86_64.dmg")
    dmg_file=$(echo $rd_link | grep -Eo "rustdesk.\d{1}.\d{1,2}.\d{1,2}.x86_64.dmg")
    curl -L "$rd_link" --output "$dmg_file"
fi

# Pasang (mount) file DMG
hdiutil attach "$dmg_file" -mountpoint "$mount_point" &> /dev/null

# Periksa apakah proses mounting berhasil
if [ $? -eq 0 ]; then
    # Salin aplikasi ke folder /Applications
    cp -R "$mount_point/RustDesk.app" "/Applications/" &> /dev/null

    # Lepas (unmount) file DMG
    hdiutil detach "$mount_point" &> /dev/null
else
    echo "Gagal memasang file DMG RustDesk. Instalasi dibatalkan."
    exit 1
fi

# Jalankan perintah untuk mendapatkan ID perangkat
cd /Applications/RustDesk.app/Contents/MacOS/
rustdesk_id=$(./RustDesk --get-id)

# Pasang kata sandi dan konfigurasi server
./RustDesk --server &
/Applications/RustDesk.app/Contents/MacOS/RustDesk --password $rustdesk_pw &> /dev/null

/Applications/RustDesk.app/Contents/MacOS/RustDesk --config $rustdesk_cfg

# Hentikan proses RustDesk sementara
rdpid=$(pgrep RustDesk)
kill $rdpid &> /dev/null

echo "..............................................."
# Periksa apakah ID berhasil diperoleh
if [ -n "$rustdesk_id" ]; then
    echo "RustDesk ID: $rustdesk_id"
else
    echo "Gagal mendapatkan RustDesk ID."
fi

# Tampilkan kata sandi perangkat
echo "Password: $rustdesk_pw"
echo "..............................................."

echo "Silakan selesaikan konfigurasi izin pada antarmuka macOS jika diperlukan."
open -n /Applications/RustDesk.app
```

## Linux

```sh
#!/bin/bash

# Buat kata sandi acak 8 karakter
rustdesk_pw=$(cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 8 | head -n 1)

# Masukkan string konfigurasi server Anda
rustdesk_cfg="configstring"

################################## Harap Jangan Ubah Baris di Bawah Ini #########################################

# Wajib dijalankan sebagai root
if [[ $EUID -ne 0 ]]; then
    echo "Skrip ini wajib dijalankan sebagai root."
    exit 1
fi

# Deteksi distribusi Linux
if [ -f /etc/os-release ]; then
    . /etc/os-release
    OS=$NAME
    VER=$VERSION_ID

    UPSTREAM_ID=${ID_LIKE,,}

    if [ "${UPSTREAM_ID}" != "debian" ] && [ "${UPSTREAM_ID}" != "ubuntu" ]; then
        UPSTREAM_ID="$(echo ${ID_LIKE,,} | sed s/\"//g | cut -d' ' -f1)"
    fi

elif type lsb_release >/dev/null 2>&1; then
    OS=$(lsb_release -si)
    VER=$(lsb_release -sr)
elif [ -f /etc/lsb-release ]; then
    . /etc/lsb-release
    OS=$DISTRIB_ID
    VER=$DISTRIB_RELEASE
elif [ -f /etc/debian_version ]; then
    OS=Debian
    VER=$(cat /etc/debian_version)
elif [ -f /etc/SuSE-release ]; then
    OS=SuSE
    VER=$(cat /etc/SuSE-release)
elif [ -f /etc/redhat-release ]; then
    OS=RedHat
    VER=$(cat /etc/redhat-release)
else
    OS=$(uname -s)
    VER=$(uname -r)
fi

# Pasang paket RustDesk sesuai distro
echo "Menginstall RustDesk..."
if [ "${ID}" = "debian" ] || [ "$OS" = "Ubuntu" ] || [ "$OS" = "Debian" ] || [ "${UPSTREAM_ID}" = "ubuntu" ] || [ "${UPSTREAM_ID}" = "debian" ]; then
    wget https://github.com/rustdesk/rustdesk/releases/download/1.2.6/rustdesk-1.2.6-x86_64.deb
    apt-get install -fy ./rustdesk-1.2.6-x86_64.deb > /dev/null
elif [ "$OS" = "CentOS" ] || [ "$OS" = "RedHat" ] || [ "$OS" = "Fedora Linux" ] || [ "${UPSTREAM_ID}" = "rhel" ] || [ "$OS" = "Almalinux" ] || [ "$OS" = "Rocky*" ] ; then
    wget https://github.com/rustdesk/rustdesk/releases/download/1.2.6/rustdesk-1.2.6-0.x86_64.rpm
    yum localinstall ./rustdesk-1.2.6-0.x86_64.rpm -y > /dev/null
else
    echo "Distribusi Linux tidak didukung skrip ini secara otomatis."
    exit 1
fi

# Ambil ID perangkat RustDesk
rustdesk_id=$(rustdesk --get-id)

# Pasang kata sandi dan string konfigurasi
rustdesk --password $rustdesk_pw &> /dev/null

rustdesk --config $rustdesk_cfg

systemctl restart rustdesk

echo "..............................................."
if [ -n "$rustdesk_id" ]; then
    echo "RustDesk ID: $rustdesk_id"
else
    echo "Gagal mendapatkan RustDesk ID."
fi

echo "Password: $rustdesk_pw"
echo "..............................................."
```

## Deployment Eksplisit untuk Perangkat Baru (Server Pro)

Secara default, client RustDesk otomatis terdaftar di database server saat pertama kali terhubung. Pada mode standar ini, tidak diperlukan langkah deployment tambahan.

Namun, jika Anda mengaktifkan opsi **Pengaturan → Lainnya → Wajibkan deployment untuk perangkat baru** (*Require deployment for new devices*) di web console server Pro, setiap komputer baru wajib diotorisasi terlebih dahulu melalui token sebelum diizinkan mendaftar.

Buat [API Token](/docs/id/self-host/rustdesk-server-pro/console/#api-token) di web console menggunakan akun administrator. Token tersebut wajib memiliki izin **Devices** dengan level **Read and write**. Jalankan perintah deployment berikut pada tiap komputer baru setelah RustDesk terpasang:

### Windows, macOS, dan Linux

Di Windows, buka Command Prompt atau PowerShell sebagai Administrator:

```bat
rustdesk --deploy --token <api_token>
```

Di macOS dan Linux, jalankan perintah dengan `sudo`:

```sh
sudo rustdesk --deploy --token <api_token>
```

### Menentukan ID Kustom (Opsional)

Untuk mendaftarkan komputer dengan ID RustDesk tertentu sesuai keinginan Anda, tambahkan parameter `--id <custom_id>`:

```sh
rustdesk --deploy --token <api_token> --id <custom_id>
```

Jika ID tersebut sudah dipakai oleh perangkat lain di server Anda, proses deployment akan ditolak dengan pesan bahwa ID telah digunakan.

### Android

Perangkat Android tidak menggunakan antarmuka baris perintah (CLI). Saat server mewajibkan otorisasi deployment dan aplikasi Android belum terdaftar, RustDesk akan memunculkan dialog **Deploy**. Ketuk **OK**, masukkan API Token di kolom yang tersedia, dan masukkan ID kustom jika diinginkan. Anda juga dapat membuka dialog ini secara manual melalui menu **Pengaturan → Deploy**.

Setelah proses deploy berhasil, perangkat akan tercantum di daftar perangkat web console dan client dapat berkomunikasi secara normal.
