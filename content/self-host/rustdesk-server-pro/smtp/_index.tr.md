---
title: "SMTP"
weight: 16
description: "Kendi sunucunuzdan davetiyeleri, oturum doğrulama e-postalarını ve bağlantı alarmlarını göndermek için RustDesk Server Pro'da SMTP'yi yapılandırın."
keywords: ["RustDesk Server Pro", "SMTP", "e-posta bildirimleri", "oturum doğrulama"]
---

RustDesk Server Pro için SMTP ile giden e-postayı yapılandırmak için bu kılavuzu kullanın.

SMTP kurulumu, sunucunuzun kullanıcı davetleri, oturum doğrulamaları ve bağlantı alarmları gibi e-posta bildirimleri göndermesini sağlar.

## RustDesk Server Pro'da SMTP ne için kullanılır?

SMTP, RustDesk Server Pro dağıtımınızdan giden e-postalar için kullanılır. Uygulamada bu genellikle davetiye e-postaları, oturum doğrulama kodları ve bağlantı alarmı bildirimleri anlamına gelir.

## SMTP kurulum kontrol listesi

1. Barındırma ortamınızdan giden e-postaya izin veren bir SMTP sunucusu seçin.
2. Sunucu, bağlantı noktası, kullanıcı adı, parola ve gönderen adresini toplayın.
3. Bu ayarları RustDesk Server Pro Web Konsolu'nda ekleyin.
4. Kullanıcılar için e-posta tabanlı akışları etkinleştirmeden önce konsoldan bir test çalıştırın.

## E-posta çalışmıyorsa ilk olarak nelere bakmalısınız?

- VPS sağlayıcınızın `25`, `465` veya `587` gibi bağlantı noktalarını engelleyip engellemediği
- E-posta sağlayıcınızın uygulama parolası veya aktarmaya özel kimlik bilgileri isteyip istemediği
- `From` adresinin e-posta sağlayıcınız tarafından izin verilip verilmediği
- TLS ve seçilen SMTP bağlantı noktasının e-posta sağlayıcınızın gereksinimleriyle eşleşip eşleşmediği

Microsoft 365 OAuth2 kurulumu için [Microsoft 365](microsoft-365/) sayfasına bakın.

[Video Eğitim](https://youtu.be/0LyQY1JS4Uc)
