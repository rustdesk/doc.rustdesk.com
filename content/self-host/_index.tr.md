---
title: Kendi sunucunuzu kurma
description: "RustDesk Server OSS ve Pro sürümlerini karşılaştırın. Kimlik ve aktarma sunucularının nasıl çalıştığını ve hangi bağlantı noktalarını kullandığını öğrenin."
keywords: ["RustDesk sunucusu", "sunucu kurulumu", "hbbs", "hbbr", "bağlantı noktaları"]
weight: 5
pre: "<b>2. </b>"
---

RustDesk'i kendi altyapınızda çalıştırdığınızda kimlik ve aktarma hizmetlerini siz yönetirsiniz. Böylece verilerinizi yönettiğiniz sistemlerde tutabilir ve uzaktan erişimi ağınıza ve mevzuat gereksinimlerinize göre yapılandırabilirsiniz.

OSS için [Discord](https://discord.com/invite/nDceKgxnkV), Pro için [e-posta](mailto:support@rustdesk.com) üzerinden destek alabilirsiniz.

{{% notice note %}}
[Kendi uzak masaüstü sunucunuzu neden kurmalısınız? (İngilizce)](https://rustdesk.com/blog/why-self-host-remote-desktop-software)
{{% /notice %}}

## Hangi sunucuyu seçmeliyim?

| Sürüm | Kimler için uygun? | Neler sunar? |
| --- | --- | --- |
| [RustDesk Server OSS](/docs/tr/self-host/rustdesk-server-oss/) | Ücretsiz, açık kaynaklı bir sunucu isteyen bireyler ve ekipler | `hbbs`, `hbbr`, topluluk desteği, elle kurulum ve yapılandırma |
| [RustDesk Server Pro (İngilizce)](/docs/en/self-host/rustdesk-server-pro/) | Merkezi yönetim gerektiren işletmeler | Web konsolu, API, OIDC, LDAP, iki faktörlü kimlik doğrulama, cihaz yönetimi, erişim denetimi ve birden çok aktarma sunucusunu yönetme |

## Bağlantı nasıl kurulur?

RustDesk iki hizmet kullanır. Kimlik sunucusu (`hbbs`) cihazları buluşturur ve bağlantı sinyallerini iletir. Aktarma sunucusu (`hbbr`) doğrudan bağlantı kurulamadığında trafiği taşır. Kurulum betiği, Docker Compose ve Debian paketi her iki hizmeti de kurar.

1. RustDesk çalıştığı sürece cihaz, güncel IP adresini ve bağlantı noktasını belirli aralıklarla kimlik sunucusuna bildirir.
2. A bilgisayarından B bilgisayarına bağlanmak istediğinizde A, kimlik sunucusuna bir istek gönderir.
3. Kimlik sunucusu NAT üzerinden doğrudan bağlantı kurmayı dener. Bu tekniğe *hole punching* denir.
4. Çoğu durumda cihazlar doğrudan bağlanır. Bağlantı kurulamazsa trafik aktarma sunucusu üzerinden geçer.

[Bağlantı şemalarını](https://github.com/rustdesk/rustdesk/wiki/How-does-RustDesk-work%3F) ve [sunucu kurulumuyla ilgili topluluk tartışmasını](https://www.reddit.com/r/rustdesk/comments/1cr8kfv/should_you_selfhost_a_rustdesk_server/) İngilizce olarak inceleyebilirsiniz.

## Gerekli bağlantı noktaları

Standart bağlantı için TCP üzerinden `21115–21117` ve UDP üzerinden `21116` gerekir. Diğer bağlantı noktaları kullandığınız özelliklere bağlıdır.

| Protokol ve bağlantı noktası | Hizmet | Kullanım |
| --- | --- | --- |
| TCP `21114` | `hbbs` | Pro sürümünün HTTP API'si |
| TCP `21115` | `hbbs` | NAT türünü belirleme |
| UDP `21116` | `hbbs` | Cihaz kaydı |
| TCP `21116` | `hbbs` | Cihaz kaydı ve NAT üzerinden doğrudan bağlantı |
| TCP `21117` | `hbbr` | Trafiği aktarma |
| TCP `21118` | `hbbs` | Kimlik sunucusu için WebSocket |
| TCP `21119` | `hbbr` | Aktarma sunucusu için WebSocket |

WebSocket kullanmıyorsanız `21118` ve `21119` bağlantı noktalarını kapalı tutun. Güvenli WebSocket (WSS) kullanırken bu bağlantı noktalarına yalnızca Nginx gibi bir ters vekil sunucunun erişmesi yeterlidir. [Örnek Nginx yapılandırmasına (İngilizce)](/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms) bakın.

Pro sürümünde SSL vekil sunucusu kullanmıyorsanız API için TCP `21114` gerekir. Sunucuda HTTPS (`443`) yapılandırdıysanız `21114` bağlantı noktasını internete açmanız gerekmez.

Yalnızca TCP `443` üzerinden erişime izin veren bir yapılandırma da mümkündür. Bu durumda iletişim WSS üzerinden aktarma sunucusuyla sağlanır. Cihazlar arasında doğrudan bağlantı kurulamaz.

{{% children depth="4" showhidden="true" %}}
