---
title: "Windows ile PM2 veya NSSM"
weight: 20
description: "RustDesk Server OSS'i Windows'ta PM2 veya NSSM ile çalıştırın. Bu rehber, hbbs ve hbbr'yi Windows'ta barındırmak için dengelemeleri, hizmet kurulum adımlarını ve günlük komutlarını açıklar."
keywords: ["RustDesk Server OSS", "Windows", "PM2", "NSSM"]
---

Daha basit bir kullanıcı düzeyinde kurulum mu yoksa Windows hizmeti yönetimi mi istediğinize bağlı olarak RustDesk Server OSS'i Windows'ta PM2 veya NSSM ile çalıştırmak için bu rehberi kullanın.

## RustDesk Server OSS'i Windows'ta çalıştırmalı mısınız?

RustDesk Server OSS'i Windows'ta çalıştırabilirsiniz, ancak çoğu üretim dağıtımı için Linux yine de daha güvenli varsayılan seçenektir. Windows, hâlihazırda Windows Server işleten ve hizmet modeline hâkim olan ekipler için çalışabilir, ancak uzun vadeli kendi sunucunuzda çalıştırma için genellikle daha kırılgandır.

## PM2 ile NSSM karşılaştırması

| Yöntem | En uygun olduğu durum | Neden kullanırdınız |
| --- | --- | --- |
| NSSM | Özel Windows Server dağıtımları | Windows hizmetleri olarak çalışır ve kullanıcı oturum açmadan başlar |
| PM2 | Karma kullanımlı Windows makineleri veya daha basit yönetici iş akışları | Zaten Node.js kullanıyorsanız ve ana makinede düzenli olarak oturum açıyorsanız yönetimi daha kolaydır |

## Windows'ta kendi sunucunuzda çalıştırma kontrol listesi

1. RustDesk Server Windows ikili dosyalarını indirin.
2. NSSM mi yoksa PM2 mi daha uygun olduğuna karar verin.
3. Seçtiğiniz süreç yöneticisini kurun.
4. `hbbs` ve `hbbr` hizmetlerini kaydedin ve başlatın.
5. Gerekli güvenlik duvarı bağlantı noktalarını açın ve her iki sürecin çevrimiçi kaldığını doğrulayın.

{{% notice note %}}
Windows güvenlik politikası karmaşıktır; bu öğreticinin sizin için çalışmadığı veya kararsız bağlantıyla karşılaştığınız durumlarda lütfen bir Linux sunucusuna geçin.
{{% /notice %}}

{{% notice note %}}
GUI sürümü olan `RustDeskServer.setup.exe` artık bakımla sürdürülmemektedir, önerilmez.
{{% /notice %}}

## Bir karar noktası
Artık iki seçeneğiniz var: RustDesk sunucusunu başlatmak için PM2'yi (daha kolay) veya NSSM'i (biraz daha zor) kullanabilirsiniz.
NSSM kullanmanın bazı avantajları vardır:
- Eski Windows sürümleriyle geriye dönük uyumluluk (Windows Server 2008 R2/Windows 7 ve öncesi, ancak test edilmemiştir).
- Windows Server için idealdir
- Oturum açmadan önyüklemede otomatik başlatma (Başlatma kaydını oluşturan kullanıcının başlaması için oturum açması gerekmez).
- Her iki ikili dosyanın Hizmet olarak çalıştırılması.
- Bağımsız (Node.js bağımlılığı yok)

PM2'nin avantajları ise şunlardır:
- Sunucuyu ana iş bilgisayarınızla aynı bilgisayarda çalıştırıyorsanız iyi bir seçenektir
- RustDesk başlatma kaydını oluşturan kullanıcıda düzenli olarak oturum açıyorsunuz
- Daha kullanıcı dostu

## NSSM ile kurulum

### NSSM kurulumu
[NSSM arşivini indirin](https://github.com/dkxce/NSSM/releases/download/v2.25/NSSM_v2.25.zip). Windows mimarinize uygun klasörün içeriğini çıkarın. x86 için win32, x64 için win64 klasörünü kullanın.

Hizmeti başlattıktan sonra NSSM dosyasını taşıyamazsınız. Bu nedenle dosyayı önce kurulum sürücünüzdeki `Program Files` dizininin altında `Program Files\NSSM` klasörüne yerleştirin. Klasörün tam yolunu (örneğin `C:\Program Files\NSSM`) PATH değişkenine eklemeniz önerilir.

### NSSM kurulumunu doğrulama

`C:\Program Files\NSSM` klasöründe yalnızca `nssm.exe` dosyası olmalıdır. Windows'u farklı bir sürücüye kurduysanız yolu buna göre değiştirin.

Bu örnekte `C:\Program Files\NSSM` kullanacağız.

Komut İstemi’ni yönetici olarak açın ve `nssm` komutunu çalıştırın; bir yardım sayfası görürseniz bir sonraki adıma geçmeye hazırsınız demektir.

### hbbr ve hbbs'yi çalıştırma
[RustDesk Server](https://github.com/rustdesk/rustdesk-server/releases) Windows sürümünü indirin.
Programı `C:\Program Files\RustDesk Server` klasörüne açın (istediğiniz herhangi bir yere açabilirsiniz, yalnızca hizmet
kurulduktan sonra yerinin değişmediğinden emin olun). Şimdi Komut istemine geri dönün.

Bu örnekte `C:\Program Files\RustDesk Server` kullanacağız.
```cmd
nssm install "RustDesk hbbs service" "C:\Program Files\RustDesk Server\hbbs.exe"
nssm install "RustDesk hbbr service" "C:\Program Files\RustDesk Server\hbbr.exe"
```
**Not:**
- hbbs hizmetine vermek istediğiniz isim için `RustDesk hbbs service` değerini değiştirebilirsiniz
- hbbr hizmetine vermek istediğiniz isim için `RustDesk hbbr service` değerini değiştirebilirsiniz
- RustDesk ikili dosyalarını koyduğunuz yer için `C:\Program Files\RustDesk Server\hbbs.exe` değerini değiştirebilirsiniz
- RustDesk ikili dosyalarını koyduğunuz yer için `C:\Program Files\RustDesk Server\hbbr.exe` değerini değiştirebilirsiniz

**Komut şablonları:**

Sadece kopyalayıp yapıtırmak ve düzenlemek istediğiniz durumlar için komut şablonu.

```cmd
nssm install <Desired hbbs servicename> <RustDesk hbbs binary path> <RustDesk hbbs arguments>
nssm install <Desired hbbr servicename> <RustDesk hbbr binary path> <RustDesk hbbr arguments>
```

**Hizmetleri başlatma**

Hizmetleri başlatmak için kurulumda verdiğiniz adları tırnak içinde kullanın.
```cmd
nssm start "RustDesk hbbs service"
nssm start "RustDesk hbbr service"
```

**Tamamlandı!**

(Yukarıdaki yöntem Windows Server Core 2022 Standard üzerinde test edilmiştir).

## veya

## PM2 ile kurulum

### Node.js kurulumu

Lütfen Node.js'i [indir](https://nodejs.org/dist/v16.14.2/node-v16.14.2-x86.msi) ve kurun.
Node.js, PM2'nin çalışma zamanı ortamıdır, bu nedenle önce Node.js'i kurmanız gerekir.

### PM2 kurulumu

Aşağıdakileri `cmd.exe` girin, her satır için <kbd>Enter</kbd> tuşuna basın ve satır satır çalıştırın.

```cmd
npm install -g pm2
npm install pm2-windows-startup -g
pm2-startup install
```

### hbbr ve hbbs'yi çalıştırma

[RustDesk Server](https://github.com/rustdesk/rustdesk-server/releases) Windows sürümünü indirin. Programı C: diskine açın. Aşağıdaki dört komutu çalıştırın:

```cmd
cd C:\rustdesk-server-windows-x64
pm2 start hbbs.exe
pm2 start hbbr.exe
pm2 save
```

### Günlüğü görüntüleme

```cmd
pm2 log hbbr
pm2 log hbbs
```

## Alternatif eğitimler
https://pedja.supurovic.net/setting-up-self-hosted-rustdesk-server-on-windows/?lang=lat
