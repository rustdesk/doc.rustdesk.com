---
title: "LDAP"
weight: 17
description: "Sunucu ana makinesi, bağlantı noktası, temel DN, kapsam ve ilgili dizin eşleme seçeneklerini ayarlayarak RustDesk Server Pro'da LDAP kimlik doğrulamayı yapılandırın."
keywords: ["RustDesk Server Pro", "LDAP", "kimlik doğrulama", "dizin hizmeti"]
---

Merkezi kimlik doğrulama ve kullanıcı sorgulama için RustDesk Server Pro'yu LDAP dizininize bağlamak için bu kılavuzu kullanın.

## LDAP, RustDesk Server Pro'da ne işe yarar?

LDAP, RustDesk Server Pro'nun her hesap için ayrı yerel kimlik bilgileri yönetmek yerine kullanıcıları dizin hizmetiniz üzerinden kimlik doğrulamasını yapmasını sağlar. İlk başarılı oturum açmasında RustDesk, LDAP kimliği temelinde kullanıcıyı otomatik olarak oluşturur.

## LDAP kurulum kontrol listesi

1. LDAP ana makinenizi, bağlantı noktanızı ve şifreleme modunuzu (`389`, `636` veya StartTLS) belirleyin.
2. Geçerli bir Bind DN ve parolaya sahip bir hizmet hesabı seçin.
3. Doğru Temel DN, kapsam ve kullanıcı filtresini ayarlayın.
4. `uid` veya `sAMAccountName` gibi doğru kullanıcı adı özniteliğini ayarlayın.
5. Devreye almadan önce yapılandırmayı RustDesk web konsolunda test edin.

## LDAP hakkında kısa bilgiler

- RustDesk, ilk başarılı LDAP girişinde kullanıcıyı oluşturur
- Konsol, yapılandırmayı gönderdiğinizde LDAP bağlantısını doğrular
- Yerel kullanıcıların LDAP kullanıcılarına dönüştürülmesi henüz desteklenmiyor
- LDAP grupları henüz desteklenmiyor

## Yapılandırma
Lütfen aşağıda belirtildiği gibi `LDAP` ayarlar sayfasına gidin.

![](/docs/en/self-host/rustdesk-server-pro/ldap/images/ldap.png)

- **LDAP Host:** LDAP sunucusunun ana bilgisayar adı veya IP adresidir. Örneğin `ldap.example.com` veya `192.0.2.1`.

- **LDAP Port:** LDAP sunucusunun dinlediği bağlantı noktası numarasıdır. LDAP için varsayılan bağlantı noktası `389`, LDAPS (SSL üzerinden LDAP) için ise `636`'dır.

- **Base DN:** LDAP aramasının başlangıç noktasıdır. Örneğin, dc=example,dc=com.

- **Scope:** LDAP dizinindeki arama kapsamını belirler. one (temel DN'nin hemen altındaki girdiler) veya sub (temel DN'nin hemen altındaki girdiler) olabilir.

- **Bind DN / Password:** Hizmet hesabınızın yönetici kullanıcı adı ve parolasıdır. Bu hesap, diğer kullanıcıları kimlik doğrulamak için LDAP'a bağlanmak amacıyla kullanılır. Genellikle `cn=admin,dc=example,dc=com` gibi bir kullanıcı DN'sidir.

- **Filter:** LDAP sorgusu için arama filtresidir. Örneğin `(objectClass=person)` veya `(&(age=28)(!(name=Bob)))`.

- **Username Attribute:** Kullanıcı adını içeren özniteliktir. Örneğin `uid` veya `sAMAccountName`. Varsayılan olarak `uid` ve `cn` kullanır. Bu konuda bir [tartışma](https://github.com/rustdesk/rustdesk-server-pro/issues/140#issuecomment-1916804393) buradadır.

- **StartTLS:** Bağlantıyı güvenli bir bağlantıya yükseltmek için StartTLS kullanılıp kullanılmayacağını belirler.

- **NoTLSVerify:** TLS sertifikası doğrulamasının atlanıp atlanmayacağını belirler. Ne yaptığınızdan emin olmadıkça bunun false (yani sertifika doğrulaması yapılsın) olarak bırakılması önerilir.

## Nasıl çalışır?
- LDAP girişleri nasıl çalışıyor, örneğin önce yeni bir kullanıcı oluşturmam mı gerekiyor, RustDesk ilk girişte bir kullanıcı oluşturuyor mu vb.?
  > RustDesk ilk girişte bir kullanıcı oluşturur
- LDAP'ın çalıştığını nasıl kontrol edebilirim (ideali, keşfedilen kullanıcıları döndüren bir komut)?
  > Yapılandırmayı gönderdiğinizde, verdiğiniz binddn/parola ile LDAP sunucunuza bağlanır ve çalışıp çalışmadığını doğrular.
- Yerel kullanıcıları LDAP kullanıcılarına nasıl dönüştürürüm?
  > Henüz mümkün değil
- LDAP gruplarını destekliyor mu?
  > Henüz mümkün değil
