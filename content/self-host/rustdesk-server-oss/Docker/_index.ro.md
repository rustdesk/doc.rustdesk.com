---
title: Docker
weight: 7
description: "Documentație RustDesk pentru Docker. Găsiți ghiduri de instalare, configurare, implementare și depanare."
keywords: ["rustdesk docker", "rustdesk docker compose", "rustdesk server docker", "rustdesk hbbs hbbr docker", "rustdesk podman", "rustdesk self-host docker"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## Răspuns rapid

Docker este cea mai simplă metodă de a rula RustDesk Server OSS atunci când vrei o implementare reproductibilă și actualizări mai ușoare. Asigură-te că montezi date persistente și că atât `hbbs`, cât și `hbbr` sunt configurate corect.

## Puncte cheie

- Păstrează directorul de date persistent înainte să actualizezi sau să recreezi containerele
- Expune porturile RustDesk necesare
- Rulează atât `hbbs`, cât și `hbbr`
- Alege Compose dacă vrei operațiuni zilnice mai simple

<!-- GEO-LOCALIZED-INTRO:END -->

> Iată un alt tutorial bun: [Construirea propriului tău Remote Desktop: RustDesk Self-Hosted on Cloud cu Docker (Hetzner)](https://www.linkedin.com/pulse/building-your-own-remote-desktop-solution-rustdesk-cloud-montinaro-bv94f)

## Instalează propriul server cu Docker

### Cerințe
Trebuie să ai instalat Docker/Podman pentru a rula rustdesk-server ca un container Docker. Dacă nu ești sigur, instalează Docker urmând acest [ghid](https://docs.docker.com/engine/install) pentru a te asigura că ai cea mai recentă versiune!

Asigură-te că deschizi următoarele porturi în firewall:
- `hbbs`:
	- `21114` (TCP): folosit pentru consola web, disponibil doar în versiunea `Pro`.
	- `21115` (TCP): folosit pentru testul tipului NAT.
	- `21116` (TCP/UDP): **Reține că `21116` trebuie activat atât pentru TCP, cât și pentru UDP.** `21116/UDP` este folosit pentru înregistrarea ID-ului și serviciul de heartbeat. `21116/TCP` este folosit pentru TCP hole punching și serviciul de conectare.
	- `21118` (TCP): folosit pentru a suporta clienții web.
- `hbbr`:
	- `21117` (TCP): folosit pentru serviciile Relay.
	- `21119` (TCP): folosit pentru a suporta clienții web.

*Dacă nu ai nevoie de suport pentru clienți web, porturile corespunzătoare `21118`, `21119` pot fi dezactivate.*

{{% notice warning %}}
Când WebSocket este activat (porturile `21118`/`21119` sunt deschise pentru [clientul web](https://rustdesk.com/web/)), `hbbs`/`hbbr` au încredere în anteturile `X-Real-IP` / `X-Forwarded-For` ale conexiunilor WebSocket primite pentru a determina IP-ul real al clientului, astfel încât IP-ul clientului să fie păstrat atunci când traficul WebSocket trece printr-un reverse proxy ([WSS](/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms)). În versiunea 1.1.16 și în cele anterioare, aceste anteturi nu sunt validate, așa că oricine poate accesa direct `21118`/`21119` poate falsifica o adresă IP arbitrară cu anteturi contrafăcute, ocolind limitarea ratei și blocarea bazate pe IP și falsificând adresele IP înregistrate în loguri.

Începând cu versiunea 1.1.17, anteturile sunt acceptate doar de la proxy-uri de încredere, implicit de la adrese loopback, private, link-local și `100.64.0.0/10`. Dacă reverse proxy-ul tău se conectează de la o adresă IP publică, adaugă acea adresă în `TRUSTED_PROXY_CIDRS` atât pentru `hbbs`, cât și pentru `hbbr`, de exemplu `TRUSTED_PROXY_CIDRS=local,203.0.113.7`; altfel, toți clienții din spatele lui apar cu adresa IP a proxy-ului. Dacă setează doar `X-Forwarded-For` (implicit la Caddy și Apache), setează `IP_HEADER=X-Forwarded-For`. Vezi [variabilele de mediu](https://github.com/rustdesk/rustdesk-server/blob/master/docs/environment-variables.md).

Dacă folosești clientul web, expune porturile WebSocket doar printr-un reverse proxy care setează el însuși `X-Real-IP` și restricționează `21118`/`21119` cu reguli de firewall astfel încât doar reverse proxy-ul să se poată conecta la ele. Dacă nu folosești clientul web, păstrează porturile `21118` și `21119` închise.
{{% /notice %}}

### Exemple Docker

```sh
sudo docker image pull rustdesk/rustdesk-server
sudo docker run --name hbbs -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server hbbs
sudo docker run --name hbbr -v ./data:/root -td --net=host --restart unless-stopped rustdesk/rustdesk-server hbbr
```
<a name="net-host"></a>

{{% notice note %}}
`--net=host` funcționează doar pe **Linux**, ceea ce face ca `hbbs`/`hbbr` să vadă adresa IP reală de intrare în locul adresei IP a containerului (172.17.0.1).
Dacă `--net=host` funcționează corect, opțiunile `-p` nu se folosesc. Pe Windows, omite `sudo` și `--net=host`.

**Te rugăm să elimini `--net=host` dacă ai probleme de conectivitate pe platforma ta.**
{{% /notice %}}

{{% notice note %}}
Dacă nu poți vedea jurnalele cu `-td`, le poți vizualiza cu `docker logs hbbs`. Sau poți rula cu `-it`; în acest caz `hbbs/hbbr` nu vor rula în modul daemon.
{{% /notice %}}

### Exemple Docker Compose
Pentru a rula fișierele Docker cu `compose.yml` așa cum sunt descrise aici, trebuie să ai instalat [Docker Compose](https://docs.docker.com/compose/).

```yaml
services:
	hbbs:
		container_name: hbbs
		image: rustdesk/rustdesk-server:latest
		command: hbbs
		volumes:
			- ./data:/root
		network_mode: "host"

		depends_on:
			- hbbr
		restart: unless-stopped

	hbbr:
		container_name: hbbr
		image: rustdesk/rustdesk-server:latest
		command: hbbr
		volumes:
			- ./data:/root
		network_mode: "host"
		restart: unless-stopped
```

Dacă trebuie să faci modificări de configurare, de exemplu să setezi ALWAYS_USE_RELAY=Y, poți folosi variabile de mediu în `docker-compose.yml`:

```yaml
services:
	hbbs:
		container_name: hbbs
		image: rustdesk/rustdesk-server:latest
		environment:
			- ALWAYS_USE_RELAY=Y
		command: hbbs
		volumes:
			- ./data:/root
		network_mode: "host"

		depends_on:
			- hbbr
		restart: unless-stopped

	hbbr:
		container_name: hbbr
		image: rustdesk/rustdesk-server:latest
		command: hbbr
		volumes:
			- ./data:/root
		network_mode: "host"
		restart: unless-stopped
```

### Exemple Podman Quadlet

Dacă dorești să rulezi containerele cu Podman ca serviciu systemd poți folosi aceste configurații Quadlet de exemplu:

```ini
[Container]
AutoUpdate=registry
Image=rustdesk/rustdesk-server:latest
Exec=hbbs
Volume=/path/to/rustdesk-server/data:/root
Network=host

[Service]
Restart=always

[Install]
WantedBy=default.target
```

sau

```ini
[Container]
AutoUpdate=registry
Image=rustdesk/rustdesk-server:latest
Exec=hbbr
Volume=/path/to/rustdesk-server/data:/root
Network=host

[Service]
Restart=always

[Install]
WantedBy=default.target
```