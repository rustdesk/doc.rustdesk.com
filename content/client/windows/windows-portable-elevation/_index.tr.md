---
title: "Windows'ta taşınabilir sürümde yetki yükseltme"
weight: 49
description: "RustDesk taşınabilir uygulamasını Windows'ta yükseltin; böylece uzaktaki oturumlar UAC istemlerini, Görev Yöneticisi'ni ve diğer yönetici düzeyindeki pencereleri yönetebilir. Başlangıçta yükseltme, denetlenen uçta yükseltme ve istenerek yükseltme seçeneklerini karşılaştırın."
keywords: ["RustDesk", "Windows", "taşınabilir sürüm", "yetki yükseltme"]
---

RustDesk taşınabilir istemcisinin UAC istemlerini, yükseltilmiş uygulamaları ve tam girdi denetimini yönetebilmesi için yönetici ayrıcalıklarına ihtiyacı olduğunda Windows'ta taşınabilir yükseltmeyi kullanın.

Windows taşınabilir programların yönetici ayrıcalıkları yoktur; bu durum aşağıdaki sorunlara yol açabilir:

- UAC (Kullanıcı Hesabı Denetimi) penceresi açıldığında ekran aktarılamaz.
- Görev Yöneticisi gibi yükseltilmiş bir pencere açıldığında fare yanıt vermez.

Ayrıcalıkları yükselterek, RustDesk önyükleme sırasında veya bir oturumda yönetici ayrıcalıklarına sahip bir işlem oluşturabilir; böylece ekran görüntüsü alma ve fare işlemleri gerçekleştirebilir ve yukarıdaki sorunlardan kaçınabilir.

## Taşınabilir yükseltme ne zaman gereklidir?

Windows'taki taşınabilir RustDesk istemcisinin yönetici düzeyindeki arayüzle etkileşime girmesi gerektiğinde taşınabilir yükseltmeye ihtiyacınız vardır. En yaygın belirtiler; engellenen UAC istemleri, yükseltme iletişim pencereleri sırasında ekran aktarımının olmaması veya Görev Yöneticisi gibi yükseltilmiş pencerelerde fare kontrolünün bulunmamasıdır.

## Taşınabilir yükseltme hakkında hakkında kısa bilgiler

- Yükseltme yalnızca taşınabilir sürüm yönetici düzeyindeki Windows arayüzüyle etkileşime girmesi gerektiğinde gereklidir
- Önyükleme yükseltmesi, kontrol edilen tarafta kimse yokken en iyisidir
- Kontrol edilen taraftaki yükseltme, kullanıcı `Accept and Elevate` tıklayabildiğinde en iyisidir
- Kontrol tarafında talep edilen yükseltme, yine de kontrol edilen tarafta UAC istemini kabul edecek biri olmasını gerektirir
- Taşınabilir çalışma akışına özel olarak ihtiyaç duymuyorsanız, tam programı kurmak yine daha iyi bir seçenektir

## Önyükleme sırasında yükseltme

Bu şekilde, uzak kullanıcılar bağlanırken yükseltme talep etmek zorunda kalmaz. İki yöntem vardır:

* Yöntem 1: Taşınabilir programın adını `-qs-` veya `-qs.exe` veya `_qs.exe` (>= 1.4.6) içerecek şekilde değiştirin ya da `qs.exe` (1.2.0 ~ 1.4.5) ile bitirecek şekilde değiştirin. Çalıştırmak için sol fare tuşuna tıklayın, UAC penceresinde `Accept` tıklayın.

* Yöntem 2: Sağ tıklayın ve yönetici olarak çalıştırın.

## Kontrol edilen tarafta yükseltme

Kontrol edilen taraf, bağlanırken doğrudan `Accept and Elevate` tıklayabilir veya zaten bağlıyken `Elevate` tıklayabilir.

| Bağlanıyor | Bağlandı |
| :---: | :---: |
| ![](/docs/en/client/windows/windows-portable-elevation/images/cm_unauth.jpg) | ![](/docs/en/client/windows/windows-portable-elevation/images/cm_auth.jpg) |

## Kontrol tarafında yükseltme talebi

Eylem menüsünden `Request Elevation` seçeneğini seçin. Uzak kullanıcının yönetici ayrıcalıkları varsa `Ask the remote user for authentication` seçeneğini seçin. Uzak kullanıcının standart bir Windows hesabı varsa `Transmit the username and password of administrator` seçeneğini seçin ve yönetici kimlik bilgilerini kontrol eden bilgisayarda girin. Bunu bir uygulamayı yönetici olarak açmadan önce, bağlanır bağlamaz yapabilirsiniz. **Her iki seçenek de uzak bilgisayardaki birinin RustDesk UAC isteğine yanıt vermesini gerektirir.**

| Menü | İletişim penceresi |
| :---: | :---: |
| ![](/docs/en/client/windows/windows-portable-elevation/images/menu.png) | ![](/docs/en/client/windows/windows-portable-elevation/images/dialog.png) |
| **Bekleme** | **Başarı** |
| ![](/docs/en/client/windows/windows-portable-elevation/images/wait.png) | ![](/docs/en/client/windows/windows-portable-elevation/images/success.png) |

### Uygulamalar ve RustDesk için UAC istemleri

Bir uygulamayı yönetici olarak çalıştırmak ve RustDesk'i yükseltmek ayrı ayrı UAC istemlerini tetikler. RustDesk yükseltmesini talep ettiğinizde uygulamanın istemi zaten açık ise, uzak kullanıcıdan önce bunu işlemesini isteyin.

1. **Uygulamanın isteminde** (örneğin, **Windows Command Processor**), uygulamayı yönetici olarak çalıştırmak için **Evet**'e veya iptal etmek için **Hayır**'a tıklayın.
2. **`rustdesk.exe` isteminde**, RustDesk'i yükseltmek için **Evet**'e tıklayın. Windows isterse önce yönetici kimlik bilgilerini girin.

RustDesk yükseltildikten sonra, UAC istemlerini yanıtlayabilir ve yönetici ayrıcalıkları gerektiren düğmeleri kontrol eden bilgisayardan tıklayabilirsiniz. Uzak kullanıcı uygulamanın başlatmasını iptal ettiyse, artık onu yönetici olarak yeniden açabilirsiniz.

### RustDesk UAC istemi kimlik bilgilerini yeniden isterse

RustDesk, yönetici hesabı altında bir yardımcı işlem başlatmak için gönderdiğiniz kimlik bilgilerini kullanır. Bu işlem yükseltme talep ettiğinde, Windows **Kullanıcı Hesabı Denetimi: Yönetici Onay Kipinde Yöneticiler İçin Yükseltme İsteminin Davranışı** ilkesini uygular. İlke İlkelerinde bunu **Bilgisayar Yapılandırması → İlkeler → Windows Ayarları → Güvenlik Ayarları → Yerel İlkeler → Güvenlik Seçenekleri** altında bulabilirsiniz.

**Güvenli masasında kimlik bilgileri istenecek** seçeneğiyle, kontrol eden bilgisayardan zaten göndermiş olsanız bile, uzak bilgisayardaki birinin `rustdesk.exe` için UAC isteminde yönetici kimlik bilgilerini girmesi gerekir. Bu, başka herhangi bir uygulama açmadan önce yükseltme talep ettiğinizde de geçerlidir. [Microsoft'un UAC ilkesi referansı](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/settings-and-configuration)

## Nasıl Seçilir

| Senaryo | Yöntem |
| :---: | :---: |
| Yükseltme gerekmiyor | Programı kurun |
| Kontrol edilen tarafta kullanıcı yok | Adı yeniden değiştirin<br/>*veya*<br/> Yönetici olarak çalıştırın |
| Kontrol edilen tarafta kullanıcı var<br/>*ve*<br/> Bağlanıldığında anında yükseltme<br/>*ve*<br/> Tıklayarak kabul ile bağlantı | Kontrol edilen tarafta bağlantı alırken `Accept and Elevate` tıklayın |
| Kontrol edilen tarafta kullanıcı var<br/>*ve*<br/> Gerektiğinde yükseltme | Kontrol edilen taraftaki bağlantı yönetim penceresinde `Elevate` tıklayın<br/>*veya*<br/> Kontrol tarafında yükseltme talep edin |
