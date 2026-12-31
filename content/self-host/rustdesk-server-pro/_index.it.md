---
title: RustDesk Server Pro
description: "Guida completa a RustDesk Server Pro - la soluzione premium auto-ospitata per desktop remoto. Funzionalità di autenticazione aziendale (OIDC, LDAP, 2FA), console web, accesso API e controlli di sicurezza avanzati per distribuzione professionale."
keywords: ["rustdesk server pro", "server rustdesk pro", "server desktop remoto", "accesso remoto aziendale", "rustdesk professionale", "rdp auto-ospitato", "rustdesk aziendale", "soluzione desktop remoto", "licenza rustdesk", "console web rustdesk"]
weight: 200
pre: "<b>2.2. </b>"
---

RustDesk Server Pro ha più funzionalità rispetto alla versione open source.

## Risposte rapide su RustDesk Server Pro

- Scegli Pro quando hai bisogno di amministrazione centralizzata, integrazioni di identità o controllo delle policy.
- Per partire più velocemente, inizia da [Docker](/docs/it/self-host/rustdesk-server-pro/installscript/docker/).
- Se vuoi un deployment scriptato su Linux con `systemd`, usa [install.sh](/docs/it/self-host/rustdesk-server-pro/installscript/script/).
- Il [percorso di installazione Windows](/docs/it/self-host/rustdesk-server-pro/installscript/windows/) va considerato legacy.
- Dopo l'avvio del server, pianifica subito HTTPS, licenza e configurazione dei client.

- Account
- [Console web](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/console/)
- [API](https://github.com/rustdesk/rustdesk/wiki/FAQ#api-of-rustdesk-server-pro)
- [OIDC](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/oidc/), [LDAP](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/ldap/), [2FA](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/2fa/)
- [Rubrica](/docs/it/self-host/rustdesk-server-pro/address-book/)
- [Gestione dei log](/docs/it/self-host/rustdesk-server-pro/audit-logs/) (connessione, trasferimento file, allarme, ecc.)
- Gestione dei dispositivi
- [Sincronizzazione delle impostazioni di sicurezza](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/strategy/)
- [Controllo degli accessi](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/permissions/)
- [Server di relay multipli](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/relay/) (seleziona automaticamente il relay più vicino)
- [Generatore di client personalizzato](https://rustdesk.com/docs/en/self-host/client-configuration/#1-custom-client-generator-pro-only)
- WebSocket
- Self-hosting del client web

{{% notice note %}}
Se costruisci il tuo server a casa/ufficio e non riesci a connetterti tramite IP pubblico/dominio, controlla [questo articolo](https://rustdesk.com/docs/en/self-host/nat-loopback-issues/).
{{% /notice %}}

{{% notice note %}}
Consigliamo di leggere prima questo, [Come funziona il server self-hosted?](/docs/en/self-host/#how-does-self-hosted-server-work).
{{% /notice %}}

## Requisiti hardware

Il livello VPS più basso è sufficiente per i tuoi casi d'uso. Il software del server non è intensivo in termini di CPU e memoria. Il nostro server ID pubblico ospitato su un server Vultr da 2 CPU/4 GB serve oltre 1,0 milioni di endpoint. Ogni connessione relay consuma in media 180 kb al secondo. 1 core CPU e 1 GB di RAM sono sufficienti per supportare 1000 connessioni relay simultanee.

## Tutorial articoli
[Guida passo-passo: Self-Host RustDesk Server Pro su Cloud tramite Docker per accesso remoto sicuro](https://www.linkedin.com/pulse/step-by-step-guide-self-host-rustdesk-server-pro-cloud-montinaro-fwnmf/)

## Tutorial video

[Guida per principianti: Self-Host RustDesk Server Pro per utenti Linux alle prime armi](https://www.youtube.com/watch?v=MclmfYR3frk)

[Guida veloce: Self-Host RustDesk Server Pro per utenti Linux avanzati](https://youtu.be/gMKFEziajmo)

## Licenza

Puoi ottenere la licenza da https://rustdesk.com/pricing.html, controlla la [pagina della licenza](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/license/) per maggiori dettagli.

## Iniziare
### 1. Installazione

```
bash <(wget -qO- https://get.docker.com)
wget rustdesk.com/pro.yml -O compose.yml
docker compose up -d
```

Per maggiori dettagli, controlla [Docker](/docs/en/self-host/rustdesk-server-pro/installscript/docker/).

### 2. Porte richieste

Quando imposti le regole del firewall e il mapping delle porte Docker, apri solo le porte di cui hai bisogno:

- TCP `21115`-`21117` e UDP `21116`: necessarie, a meno che tutti i client usino WebSocket.
- TCP `21114` (console web e API), e TCP `21118` e `21119` (WebSocket, se lo usi): necessarie solo senza un reverse proxy. Se il tuo server è raggiungibile da Internet, configura HTTPS (passo 4) e non lasciarle aperte.

{{% notice warning %}}
Dopo aver configurato un reverse proxy, chiudi le porte TCP `21114`, `21118` e `21119` verso Internet. Servono solo al reverse proxy. Segui [questi passaggi](/docs/it/self-host/rustdesk-server-pro/faq/#close-ports), perché prima vanno modificati i client.
{{% /notice %}}

Per maggiori informazioni su queste porte, controlla [qui](/docs/it/self-host/#porte-richieste).

### 3. Impostare la licenza

Apri la tua console web accedendo a `http://<server ip>:21114`, [accedi](/docs/en/self-host/rustdesk-server-pro/console/#log-in) utilizzando le credenziali predefinite admin/test1234 `admin`/`test1234`. Segui [questa guida](/docs/en/self-host/rustdesk-server-pro/license/#set-license) per impostare la licenza.

### 4. Configurare HTTPS per la console web

> Puoi saltare questo passaggio se non vuoi usare HTTPS durante la prova, ma ricorda di cambiare l'indirizzo API del client dopo aver configurato HTTPS.

Ecco un semplice tutorial per la [configurazione manuale di HTTPS](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#set-up-https-for-web-console-manually).

### 5. Configurare il client per utilizzare il server self-hosted

https://rustdesk.com/docs/en/self-host/client-configuration/

### 6. Configurare WebSocket

Per abilitare il client web o [client desktop/mobile](/docs/en/self-host/client-configuration/advanced-settings/#allow-websocket) per funzionare correttamente con WebSocket, devi aggiungere le seguenti impostazioni alla configurazione del tuo reverse proxy.

https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms

## Aggiornamento del server

Questa [guida](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#there-is-a-new-version-of-rustdesk-server-pro-out-how-can-i-upgrade) copre come aggiornare RustDesk Server Pro da una versione inferiore, affrontando diversi metodi di installazione.

## Migrazione a un nuovo host e backup/ripristino

Ecco un [tutorial dettagliato](https://github.com/rustdesk/rustdesk-server-pro/discussions/184).

## Migrare la licenza

Segui questa [guida](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/license/#invoices-license-retrieval-and-migration).

## Aggiornare la licenza

Segui [questa guida](/docs/en/self-host/rustdesk-server-pro/license/#renewupgrade-license) per aggiornare la tua licenza per più utenti e dispositivi in qualsiasi momento.

## Informazioni sulla sicurezza

https://github.com/rustdesk/rustdesk/discussions/9835
