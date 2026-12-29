---
title: "İstemci dağıtımı"
weight: 400
pre: "<b>2.4. </b>"
description: "RustDesk istemcilerini PowerShell, toplu iş veya macOS bash betikleri ile toplu olarak dağıtın. RustDesk'i kurmak, yapılandırma dizelerini uygulamak ve parolaları otomatik olarak ayarlamak için bu dağıtım örneklerini kullanın."
keywords: ["RustDesk", "istemci dağıtımı", "otomatik yapılandırma", "cihaz kaydı"]
---

Bu rehber, PowerShell, batch ve macOS bash gibi betikler ve otomasyon araçlarıyla büyük ölçekli RustDesk istemci dağıtımını kapsar. En basit deneyimi istiyorsanız ve RustDesk Server Pro'ya sahipseniz, özel istemci oluşturucu ile başlayın: https://twitter.com/rustdesk/status/1788905463678951787.

{{% notice note %}}
İlgili kaynaklar: [gözetimsiz erişim kurulumu](https://rustdesk.com/blog/rustdesk-unattended-access-setup).
{{% /notice %}}

## RustDesk istemcileri büyük ölçekte nasıl dağıtılmalıdır?

RustDesk Server Pro için en kolay büyük ölçekli dağıtım yolu genellikle özel istemci oluşturucudur; çünkü sunucu ayarlarınızı istemci derlemesine paketler. RMM, Intune, GPO veya özel otomasyonla yönetilen ortamlar için PowerShell, batch ve shell betikleri daha esnektir.

## Hangi dağıtım yöntemini seçmelisiniz?

| Yöntem | En uygun olduğu durum | Neden kullanırdınız |
| --- | --- | --- |
| Özel istemci oluşturucu | RustDesk Server Pro ekipleri | Ön yüklenmiş ayarlarla en basit paketlenmiş dağıtım |
| PowerShell | Windows filo otomasyonu | RMM, Intune ve betikle kurulumlar için uygun |
| Batch veya cmd | Temel Windows betikleme | PowerShell yoğun araç gereği gerektirmeyen daha basit Windows ortamlarında çalışır |
| MSI | Yönetilen Windows yazılım dağıtımı | Zaten MSI tabanlı paketleme iş akışları kullanıyorsanız daha uygun |
| macOS bash | Mac filo dağıtımı | macOS makineları için betikle kurulabilir kurulum ve yapılandırma |

## Dağıtım betikleri hangi girdilere ihtiyaç duyar?

Çoğu dağıtım betiği üç şeye ihtiyaç duyar:

- Bir RustDesk yapılandırma dizesi
- Yönetici veya root ayrıcalıklarıyla çalışabilen bir dağıtım yöntemi
- Rastgele ya da dağıtım sırasında açıkça belirlenen bir parola politikası

Bir dizi yöntemle dağıtım yapabilirsiniz; bazıları [İstemci Yapılandırması](/docs/tr/self-host/client-configuration/) içinde ele alınmıştır.

Alternatif olarak RMM, Intune vb. ile toplu dağıtım betiklerini kullanabilirsiniz. Kimlik ve parola betik tarafından çıktılanır. Bunu toplamanız veya kimlik ile parolayı toplamak için farklı betiklere bölmeniz gerekir.

Kalıcı parolayı, PowerShell için `rustdesk_pw` içindeki `()` içeriğini tercih ettiğiniz parolayla değiştirerek ve diğer platformlar için ilgili satırı düzenleyerek rastgele olanı tercih ettiğiniz bir parole dönüştürebilirsiniz.

## PowerShell

```powershell
$ErrorActionPreference= 'silentlycontinue'

# Assign the value random password to the password variable
$rustdesk_pw=(-join ((65..90) + (97..122) | Get-Random -Count 12 | % {[char]$_}))

# Get your config string from your Web portal and Fill Below
$rustdesk_cfg="configstring"

################################## Please Do Not Edit Below This Line #########################################

# Run as administrator and stays in the current directory
if (-Not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator))
{
    if ([int](Get-CimInstance -Class Win32_OperatingSystem | Select-Object -ExpandProperty BuildNumber) -ge 6000)
    {
        Start-Process PowerShell -Verb RunAs -ArgumentList "-NoProfile -ExecutionPolicy Bypass -Command `"cd '$pwd'; & '$PSCommandPath';`"";
        Exit;
    }
}

# This function will return the latest version and download link as an object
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

    # Current example link: https://github.com/rustdesk/rustdesk/releases/download/1.2.6/rustdesk-1.2.6-x86_64.exe
    $Downloadlink = ($HTML.Links | Where {$_.href -match '(.)+\/rustdesk\/rustdesk\/releases\/download\/\d{1}.\d{1,2}.\d{1,2}(.{0,3})\/rustdesk(.)+x86_64.exe'} | select -first 1).href

    # bugfix - sometimes you need to replace "about:"
    $Downloadlink = $Downloadlink.Replace('about:', 'https://github.com')

    $Version = "unknown"
    if ($Downloadlink -match './rustdesk/rustdesk/releases/download/(?<content>.*)/rustdesk-(.)+x86_64.exe')
    {
        $Version = $matches['content']
    }

    if ($Version -eq "unknown" -or $Downloadlink -eq "")
    {
        Write-Output "ERROR: Version or download link not found."
        Exit
    }

    # Create object to return
    $params += @{Version = $Version}
    $params += @{Downloadlink = $Downloadlink}
    $Result = New-Object PSObject -Property $params

    return($Result)
}

$RustDeskOnGitHub = getLatest


$rdver = ((Get-ItemProperty  "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\RustDesk\").Version)

if ($rdver -eq $RustDeskOnGitHub.Version)
{
    Write-Output "RustDesk $rdver is the newest version."
}
else
{
    if (!(Test-Path C:\Temp))
    {
        New-Item -ItemType Directory -Force -Path C:\Temp | Out-Null
    }

    cd C:\Temp

    Invoke-WebRequest $RustDeskOnGitHub.Downloadlink -Outfile "rustdesk.exe"
    Start-Process .\rustdesk.exe --silent-install
    Start-Sleep -seconds 20
}

$ServiceName = 'Rustdesk'
try {
    $rustdeskExe = Join-Path $env:ProgramFiles 'RustDesk\rustdesk.exe' -ErrorAction Stop
    if (!(Test-Path -LiteralPath $rustdeskExe -PathType Leaf -ErrorAction Stop)) {
        throw "RustDesk executable not found: $rustdeskExe"
    }

    $service = Get-Service -Name $ServiceName -ErrorAction SilentlyContinue
    if ($null -eq $service) {
        Write-Output "Installing service"
        Start-Process -FilePath $rustdeskExe -ArgumentList '--install-service' -Wait -ErrorAction Stop
        $service = Get-Service -Name $ServiceName -ErrorAction Stop
    }

    if ($service.Status -eq 'Stopped') {
        $service.Start()
    }
    $service.WaitForStatus('Running', [TimeSpan]::FromSeconds(60))
} catch {
    Write-Error "Cannot start RustDesk service: $_" -ErrorAction Continue
    exit 1
}

& $rustdeskExe --get-id | Write-Output -OutVariable rustdesk_id
& $rustdeskExe --config $rustdesk_cfg
& $rustdeskExe --password $rustdesk_pw

Write-Output "..............................................."
# Show the value of the ID Variable
Write-Output "RustDesk ID: $rustdesk_id"

# Show the value of the Password Variable
Write-Output "Password: $rustdesk_pw"
Write-Output "..............................................."
```

## Windows batch/cmd

```bat
@echo off

REM Assign the value random password to the password variable
setlocal ENABLEEXTENSIONS ENABLEDELAYEDEXPANSION
set alfanum=ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789
set rustdesk_pw=
for /L %%b in (1, 1, 12) do (
    set /A rnd_num=!RANDOM! %% 62
    for %%c in (!rnd_num!) do (
        set rustdesk_pw=!rustdesk_pw!!alfanum:~%%c,1!
    )
)

REM Get your config string from your Web portal and Fill Below
set rustdesk_cfg="configstring"

REM ############################### Please Do Not Edit Below This Line #########################################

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
REM Show the value of the ID Variable
echo RustDesk ID: %rustdesk_id%

REM Show the value of the Password Variable
echo Password: %rustdesk_pw%
echo ...............................................
```

## MSI

Ayrıca `rustdesk.exe --silent-install` yerine msi de kullanabilirsiniz.

https://rustdesk.com/docs/tr/client/windows/msi/


## macOS Bash

```sh
#!/bin/bash

# Assign the value random password to the password variable
rustdesk_pw=$(openssl rand -hex 4)

# Get your config string from your Web portal and Fill Below
rustdesk_cfg="configstring"

################################## Please Do Not Edit Below This Line #########################################

# Root password request for privilege escalation
[ "$UID" -eq 0 ] || exec sudo bash "$0" "$@"

# Specify the mount point for the DMG (temporary directory)
mount_point="/Volumes/RustDesk"

# Download the rustdesk.dmg file
echo "Downloading RustDesk Now"

if [[ $(arch) == 'arm64' ]]; then
    rd_link=$(curl -sL https://github.com/rustdesk/rustdesk/releases/latest | grep -Eo "(http|https)://[a-zA-Z0-9./?=_-]*/\d{1}.\d{1,2}.\d{1,2}/rustdesk.\d{1}.\d{1,2}.\d{1,2}.aarch64.dmg")
    dmg_file=$(echo $rd_link | grep -Eo "rustdesk.\d{1}.\d{1,2}.\d{1,2}.aarch64.dmg")
    curl -L "$rd_link" --output "$dmg_file"
else
    rd_link=$(curl -sL https://github.com/rustdesk/rustdesk/releases/latest | grep -Eo "(http|https)://[a-zA-Z0-9./?=_-]*/\d{1}.\d{1,2}.\d{1,2}/rustdesk.\d{1}.\d{1,2}.\d{1,2}.x86_64.dmg")
    dmg_file=$(echo $rd_link | grep -Eo "rustdesk.\d{1}.\d{1,2}.\d{1,2}.x86_64.dmg")
    curl -L "$rd_link" --output "$dmg_file"
fi

# Mount the DMG file to the specified mount point
hdiutil attach "$dmg_file" -mountpoint "$mount_point" &> /dev/null

# Check if the mounting was successful
if [ $? -eq 0 ]; then
    # Move the contents of the mounted DMG to the /Applications folder
    cp -R "$mount_point/RustDesk.app" "/Applications/" &> /dev/null

    # Unmount the DMG file
    hdiutil detach "$mount_point" &> /dev/null
else
    echo "Failed to mount the RustDesk DMG. Installation aborted."
    exit 1
fi

# Run the rustdesk command with --get-id and store the output in the rustdesk_id variable
cd /Applications/RustDesk.app/Contents/MacOS/
rustdesk_id=$(./RustDesk --get-id)

# Apply new password to RustDesk
./RustDesk --server &
/Applications/RustDesk.app/Contents/MacOS/RustDesk --password $rustdesk_pw &> /dev/null

/Applications/RustDesk.app/Contents/MacOS/RustDesk --config $rustdesk_cfg

# Kill all processes named RustDesk
rdpid=$(pgrep RustDesk)
kill $rdpid &> /dev/null

echo "..............................................."
# Check if the rustdesk_id is not empty
if [ -n "$rustdesk_id" ]; then
    echo "RustDesk ID: $rustdesk_id"
else
    echo "Failed to get RustDesk ID."
fi

# Echo the value of the password variable
echo "Password: $rustdesk_pw"
echo "..............................................."

echo "Please complete install on GUI, launching RustDesk now."
open -n /Applications/RustDesk.app
```

## Linux

```sh
#!/bin/bash

# Assign a random value to the password variable
rustdesk_pw=$(cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 8 | head -n 1)

# Get your config string from your Web portal and Fill Below
rustdesk_cfg="configstring"

################################## Please Do Not Edit Below This Line #########################################

# Check if the script is being run as root
if [[ $EUID -ne 0 ]]; then
    echo "This script must be run as root."
    exit 1
fi

# Identify OS
if [ -f /etc/os-release ]; then
    # freedesktop.org and systemd
    . /etc/os-release
    OS=$NAME
    VER=$VERSION_ID

    UPSTREAM_ID=${ID_LIKE,,}

    # Fallback to ID_LIKE if ID was not 'ubuntu' or 'debian'
    if [ "${UPSTREAM_ID}" != "debian" ] && [ "${UPSTREAM_ID}" != "ubuntu" ]; then
        UPSTREAM_ID="$(echo ${ID_LIKE,,} | sed s/\"//g | cut -d' ' -f1)"
    fi

elif type lsb_release >/dev/null 2>&1; then
    # linuxbase.org
    OS=$(lsb_release -si)
    VER=$(lsb_release -sr)
elif [ -f /etc/lsb-release ]; then
    # For some versions of Debian/Ubuntu without lsb_release command
    . /etc/lsb-release
    OS=$DISTRIB_ID
    VER=$DISTRIB_RELEASE
elif [ -f /etc/debian_version ]; then
    # Older Debian, Ubuntu, etc.
    OS=Debian
    VER=$(cat /etc/debian_version)
elif [ -f /etc/SuSE-release ]; then
    # Older SuSE etc.
    OS=SuSE
    VER=$(cat /etc/SuSE-release)
elif [ -f /etc/redhat-release ]; then
    # Older Red Hat, CentOS, etc.
    OS=RedHat
    VER=$(cat /etc/redhat-release)
else
    # Fall back to uname, e.g. "Linux <version>", also works for BSD, etc.
    OS=$(uname -s)
    VER=$(uname -r)
fi

# Install RustDesk

echo "Installing RustDesk"
if [ "${ID}" = "debian" ] || [ "$OS" = "Ubuntu" ] || [ "$OS" = "Debian" ] || [ "${UPSTREAM_ID}" = "ubuntu" ] || [ "${UPSTREAM_ID}" = "debian" ]; then
    wget https://github.com/rustdesk/rustdesk/releases/download/1.2.6/rustdesk-1.2.6-x86_64.deb
    apt-get install -fy ./rustdesk-1.2.6-x86_64.deb > /dev/null
elif [ "$OS" = "CentOS" ] || [ "$OS" = "RedHat" ] || [ "$OS" = "Fedora Linux" ] || [ "${UPSTREAM_ID}" = "rhel" ] || [ "$OS" = "Almalinux" ] || [ "$OS" = "Rocky*" ] ; then
    wget https://github.com/rustdesk/rustdesk/releases/download/1.2.6/rustdesk-1.2.6-0.x86_64.rpm
    yum localinstall ./rustdesk-1.2.6-0.x86_64.rpm -y > /dev/null
else
    echo "Unsupported OS"
    # here you could ask the user for permission to try and install anyway
    # if they say yes, then do the install
    # if they say no, exit the script
    exit 1
fi

# Run the rustdesk command with --get-id and store the output in the rustdesk_id variable
rustdesk_id=$(rustdesk --get-id)

# Apply new password to RustDesk
rustdesk --password $rustdesk_pw &> /dev/null

rustdesk --config $rustdesk_cfg

systemctl restart rustdesk

echo "..............................................."
# Check if the rustdesk_id is not empty
if [ -n "$rustdesk_id" ]; then
    echo "RustDesk ID: $rustdesk_id"
else
    echo "Failed to get RustDesk ID."
fi

# Echo the value of the password variable
echo "Password: $rustdesk_pw"
echo "..............................................."
```

## Yeni cihazlar için açık dağıtım

varsayılan olarak bir RustDesk istemcisi, sunucuya ilk kez bağlandığında kendi sunucunuzda çalıştırılan sunucuya kaydedilir. Normal kipte ek bir dağıtım adımı gerekmez.

Sunucu web konsolunda **Ayarlar → Diğerleri → Yeni cihazlar için dağıtım gereklidir** seçeneğini etkinleştirirseniz, yeni cihazların bu sunucuya kaydedilebilmesi için açıkça dağıtılması gerekir.

Sunucu web konsolunda bir yönetici hesabıyla bir [API belirteci](/docs/tr/self-host/rustdesk-server-pro/console/#api-belirteci) oluşturun. Belirtecin **Cihazlar** izni **Okuma ve yazma** olarak ayarlanmış olmalıdır. Ardından RustDesk kurulup kendi sunucunuzda çalıştırmayı kullanacak şekilde yapılandırıldıktan sonra her yeni masaüstü cihazda dağıtım komutunu çalıştırın.

### Windows, macOS ve Linux

Windows'ta Komut İstemi'ni veya PowerShell'i yönetici olarak çalıştırın:

```bat
rustdesk --deploy --token <api_token>
```

macOS ve Linux'ta komutu `sudo` ile çalıştırın:

```sh
sudo rustdesk --deploy --token <api_token>
```

### İsteğe bağlı özel kimlik

Cihazı belirli bir RustDesk kimliğiyle dağıtmak için `--id <custom_id>` ekleyin:

```sh
rustdesk --deploy --token <api_token> --id <custom_id>
```

Kimlik zaten başka bir makine tarafından kullanılıyorsa dağıtım başarısız olur ve RustDesk kimliğin alındığını bildirir.

### Android

Android, komut satırı dağıtım akışını kullanmaz. Sunucu dağıtım gerektirdiğinde ve Android istemcisi henüz dağıtılmamışsa RustDesk bir **Dağıt** istemi gösterir. **Tamam**'a dokunun, dağıtım iletişim penceresinde API belirtecini girin ve isteğe bağlı olarak özel bir kimlik girin. Aynı iletişim penceresini **Ayarlar → Dağıt**'dan manuel olarak da açabilirsiniz.

Dağıtım başarıyla tamamlandıktan sonra cihaz sunucu cihaz listesine eklenir ve istemci normal şekilde kaydedilebilir.
