---
title: Mac 
weight: 3
description: "Documentazione RustDesk su Mac. Consulta le guide per installazione, configurazione, distribuzione e risoluzione dei problemi."
keywords: ["rustdesk mac", "rustdesk macos", "rustdesk mac install", "rustdesk screen recording permission", "rustdesk accessibility permission", "rustdesk mac remote control"]
---

## Di cosa ha bisogno RustDesk su macOS?

Su macOS non basta installare l'app. Per controllare correttamente un altro Mac, in genere devi spostare RustDesk in `Applications`, consentirne l'esecuzione e concedere i permessi `Accessibility`, `Screen Recording` e, in alcuni casi, `Input Monitoring`.

## Risposte rapide per macOS

- Installa RustDesk dal `.dmg` in `Applications`.
- Se Gatekeeper blocca l'app, autorizzala nelle impostazioni di sicurezza di macOS.
- Concedi `Accessibility` (chiamato "Ignora protezioni di sistema e app" su macOS 27.3 e versioni successive) e `Screen Recording` ("Registrazione schermo e audio di sistema" su macOS 15 e versioni successive) per il controllo remoto.
- Se tastiera o mouse continuano a non funzionare, concedi anche `Input Monitoring`.
- Se il reset dei permessi non basta, riavvia il Mac.

## Quali permessi macOS sono importanti?

| Permesso | A cosa serve |
| --- | --- |
| Accessibility | Permette a RustDesk di controllare tastiera e mouse. Si chiama "Controllo del dispositivo e accesso ai dati" su macOS 27.0-27.2 ed è stato sostituito da "Ignora protezioni di sistema e app" su macOS 27.3 e versioni successive |
| Screen Recording | Permette a RustDesk di acquisire lo schermo locale. Si chiama "Registrazione schermo e audio di sistema" su macOS 15 e versioni successive |
| Input Monitoring | Necessario sulle versioni recenti di macOS quando l'acquisizione input locale continua a fallire |

## Installazione

Apri il file .dmg e trascina `RustDesk` in `Applicazioni` come mostrato di seguito.

![](/docs/en/client/mac/images/dmg.png)

Assicurati di aver chiuso tutte le istanze di RustDesk in esecuzione. Assicurati anche di chiudere il servizio RustDesk mostrato nella barra delle applicazioni.

![](/docs/en/client/mac/images/tray.png)

## Consentire l'esecuzione di RustDesk

| Sblocca per modificare | Clicca su `App Store e sviluppatori identificati` |
| --- | --- |
| ![](/docs/en/client/mac/images/allow2.png) | ![](/docs/en/client/mac/images/allow.png) |

## Abilitare i permessi

### macOS 27.3 e versioni successive

Su macOS 27.3 `Accessibility` (Accessibilità) è stata suddivisa e non è più possibile aggiungervi le app generiche. Concedi invece a RustDesk il permesso di controllo in questo modo:

1. Apri Impostazioni di Sistema -> Privacy e sicurezza -> Ignora protezioni di sistema e app (`System & App Protection Override`).
2. Clicca su + e seleziona RustDesk.
3. Quando ti viene chiesto quali app può controllare RustDesk, scegli "Eludi le protezioni di sistema" (`Override System Protections`) e conferma le richieste (Consenti).
4. Abilita "Registrazione schermo e audio di sistema" per RustDesk.
5. Esci da RustDesk e riavvialo.

"Monitoraggio input" (`Input Monitoring`) è necessario solo se il controllo di tastiera o mouse continua a non funzionare.
### macOS 27.2 e versioni precedenti


Su macOS 27.0-27.2 la stessa impostazione si chiama "Controllo del dispositivo e accesso ai dati"; su macOS 26 e versioni precedenti è `Accessibility` (Accessibilità), come descritto di seguito.

{{% notice note %}}
A causa del cambiamento della politica di sicurezza di macOS, la nostra API che cattura l'input sul lato locale non funziona più. È necessario abilitare il permesso "Monitoraggio input" sul lato Mac locale.
Segui questo
[https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923](https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923).

Nella versione 1.2.4, puoi provare `Input source 2` che può essere visualizzato cliccando sull'icona della tastiera nella barra degli strumenti.
{{% /notice %}}

Per catturare lo schermo, devi concedere a RustDesk il permesso di **Accessibilità** e il permesso di **Registrazione schermo**. RustDesk ti guiderà alla finestra delle impostazioni.

| Finestra RustDesk | Finestra impostazioni |
| --- | --- |
| ![](/docs/en/client/mac/images/acc.png) | ![](/docs/en/client/mac/images/acc3.png?v2) |

Se l'hai abilitato nella finestra delle impostazioni, ma RustDesk continua ad avvisare. Rimuovi `RustDesk` dalla finestra delle impostazioni con il pulsante `-`, e clicca sul pulsante `+`, seleziona `RustDesk` in `Applicazioni`.

{{% notice note %}}
[https://github.com/rustdesk/rustdesk/issues/3261](https://github.com/rustdesk/rustdesk/issues/3261) <br>
Altri tentativi inutili: <br>
`tccutil reset ScreenCapture com.carriez.RustDesk` <br>
`tccutil reset Accessibility com.carriez.RustDesk` <br>
È comunque richiesto il riavvio.
{{% /notice %}}

| Pulsanti `-` e `+` | Seleziona `RustDesk` |
| --- | --- |
| ![](/docs/en/client/mac/images/acc2.png) | ![](/docs/en/client/mac/images/add.png?v2) |

Ripeti i passaggi sopra per il permesso di **Registrazione schermo**.

![](/docs/en/client/mac/images/screen.png?v2)
