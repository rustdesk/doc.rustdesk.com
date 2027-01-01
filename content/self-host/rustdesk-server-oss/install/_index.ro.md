---
title: Instalare
weight: 1
description: "Documentație RustDesk pentru Instalare. Găsiți ghiduri de instalare, configurare, implementare și depanare."
keywords: ["rustdesk server install", "install rustdesk server oss", "rustdesk docker install", "rustdesk server firewall ports", "rustdesk hbbs hbbr install", "rustdesk self-host install"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## Răspuns rapid

Pentru majoritatea implementărilor noi RustDesk Server OSS, Docker este cea mai rapidă opțiune. Alege o instalare nativă pe Linux doar dacă vrei în mod explicit servicii de sistem sau o configurație manuală a hostului.

## Puncte cheie

- Clienții au nevoie de valoarea `ID Server`
- Clienții au nevoie de `Key`-ul public al serverului
- `API Server` este necesar doar dacă folosești funcții Pro

<!-- GEO-LOCALIZED-INTRO:END -->

## Tutoriale video
Există multe tutoriale video pe YouTube: https://github.com/rustdesk/rustdesk/wiki/FAQ#video-tutorials.

## Cerințe server
Cerințele hardware sunt foarte mici; o configurație minimă a unui server cloud de bază este suficientă, iar cerințele de CPU și memorie sunt minime. Poți folosi, de asemenea, un Raspberry Pi sau ceva similar. În ceea ce privește consumul de rețea, dacă conexiunea directă prin TCP hole punching eșuează, traficul va trece prin relay. Traficul unei conexiuni relay variază între 30 K/s și 3 M/s (ecran 1920x1080), în funcție de setările de rezoluție și de actualizarea ecranului. Dacă este folosit doar pentru activități de birou, traficul este în jur de 100 K/s.

## Firewall
Dacă ai UFW instalat, folosește următoarele comenzi pentru a configura firewall-ul:
```
ufw allow 21115:21117/tcp
ufw allow 21116/udp
sudo ufw enable
```

{{% notice warning %}}
Când WebSocket este activat (porturile `21118`/`21119` sunt deschise pentru [clientul web](https://rustdesk.com/web/)), `hbbs`/`hbbr` au încredere în anteturile `X-Real-IP` / `X-Forwarded-For` ale conexiunilor WebSocket primite pentru a determina IP-ul real al clientului, astfel încât IP-ul clientului să fie păstrat atunci când traficul WebSocket trece printr-un reverse proxy ([WSS](/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms)). În versiunea 1.1.16 și în cele anterioare, aceste anteturi nu sunt validate, așa că oricine poate accesa direct `21118`/`21119` poate falsifica o adresă IP arbitrară cu anteturi contrafăcute, ocolind limitarea ratei și blocarea bazate pe IP și falsificând adresele IP înregistrate în loguri.

Începând cu versiunea 1.1.17, anteturile sunt acceptate doar de la proxy-uri de încredere, implicit de la adrese loopback, private, link-local și `100.64.0.0/10`. Dacă reverse proxy-ul tău se conectează de la o adresă IP publică, adaugă acea adresă în `TRUSTED_PROXY_CIDRS` atât pentru `hbbs`, cât și pentru `hbbr`, de exemplu `TRUSTED_PROXY_CIDRS=local,203.0.113.7`; altfel, toți clienții din spatele lui apar cu adresa IP a proxy-ului. Dacă setează doar `X-Forwarded-For` (implicit la Caddy și Apache), setează `IP_HEADER=X-Forwarded-For`. Vezi [variabilele de mediu](https://github.com/rustdesk/rustdesk-server/blob/master/docs/environment-variables.md).

Dacă folosești clientul web, expune porturile WebSocket doar printr-un reverse proxy care setează el însuși `X-Real-IP` și restricționează `21118`/`21119` cu reguli de firewall astfel încât doar reverse proxy-ul să se poată conecta la ele. Dacă nu folosești clientul web, păstrează porturile `21118` și `21119` închise.
{{% /notice %}}

## Instalare
### Metoda 1: Docker (Recomandat)

```
bash <(wget -qO- https://get.docker.com)
wget rustdesk.com/oss.yml -O compose.yml
sudo docker compose up -d
```

Pentru mai multe detalii, verifică [Docker](/docs/en/self-host/rustdesk-server-oss/docker/).

### Metoda 2: Instalează propriul server ca serviciu systemd folosind un script de instalare ușor de rulat
Scriptul este găzduit la [Techahold](https://github.com/techahold/rustdeskinstall) și este susținut în comunitatea noastră de pe [Discord](https://discord.com/invite/nDceKgxnkV).

În prezent, scriptul va descărca și configura serverele Relay și Signal (hbbr și hbbs), va genera configurațiile și le va găzdui pe o pagină web protejată prin parolă pentru o implementare simplă către clienți.

Rulează următoarele comenzi:
```
wget https://raw.githubusercontent.com/techahold/rustdeskinstall/master/install.sh
chmod +x install.sh
./install.sh
```

Există, de asemenea, un script de actualizare în repository-ul [Techahold](https://github.com/techahold/rustdeskinstall).

După instalare, notează IP/DNS și Key afișate la final și introdu-le în client la Settings > Network > câmpurile `ID server` și `Key`, lăsând celelalte câmpuri necompletate (vezi nota de mai jos).

### Metoda 3: Instalează propriul server ca serviciu systemd folosind pachet .deb pentru distribuții Debian

Te rog [descarcă](https://github.com/rustdesk/rustdesk-server/releases/latest) fișierele .deb și instalează-le cu `apt-get -f install <filename>.deb` sau `dpkg -i <filename>.deb`.

## Configurează clientul
Te rog verifică [această pagină](/docs/en/self-host/client-configuration/#2-manual-config).