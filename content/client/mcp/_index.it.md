---
title: Server MCP
description: "Consenti a un agente IA come Claude o Codex di controllare computer remoti tramite RustDesk: attiva il server MCP integrato, aggiungilo al client MCP e scopri approvazione e ripresa del controllo."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk include un server [MCP](https://modelcontextprotocol.io). Con esso un agente IA come Claude o Codex può vedere e usare un computer remoto tramite il tuo client RustDesk, dopo che hai approvato ogni connessione.

{{% notice note %}}
Il server MCP fa parte del client desktop per Windows, macOS e Linux dalla versione `1.5.6`. È disattivato per impostazione predefinita. Al computer remoto basta un normale client RustDesk, senza altre configurazioni.
{{% /notice %}}

## Configurazione

### 1. Attivare il server

Apri Impostazioni → Generale e seleziona **Enable MCP server**. La scheda mostra la voce per il tuo client MCP, con un pulsante per copiarla.

![](/docs/en/client/mcp/images/settings.png)

### 2. Aggiungere RustDesk al client MCP

Usa il comando mostrato nella scheda, perché il percorso dipende da dove è installato RustDesk.

**Claude Desktop e la maggior parte degli altri client** usano la voce JSON della scheda:

```json
{
  "mcpServers": {
    "rustdesk": {
      "command": "/Applications/RustDesk.app/Contents/MacOS/RustDesk",
      "args": ["--mcp"]
    }
  }
}
```

**Claude Code:**

```sh
claude mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

**Codex:**

```sh
codex mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

### 3. Avviare prima RustDesk

Tieni RustDesk in esecuzione, con il server attivo, prima di avviare il client MCP. Poi chiedi all'agente, per esempio: *Connettiti a 123456789 e controlla se il backup è terminato.*

## Approvare una connessione

RustDesk chiede conferma prima che un agente apra una connessione. La finestra indica l'ID a cui vuole connettersi e scade dopo 60 secondi.

![](/docs/en/client/mcp/images/request.png)

Se il computer remoto chiede una password o un codice a due fattori, inseriscilo nella finestra di RustDesk. L'agente non lo vede mai.

Un agente può anche chiedere il controllo di una sessione aperta da te. Anche in questo caso serve la tua approvazione.

## Riprendere il controllo

Mentre l'agente ha il controllo, i tuoi input da tastiera e mouse in quella sessione vengono trattenuti e appare un banner. Fai clic su **Take over** per fermare l'agente e usare tu la sessione.

![](/docs/en/client/mcp/images/banner.png)

Chiudere il client MCP non restituisce il controllo. Fai clic su Take over o disattiva il server.

## Cosa può fare l'agente

| Strumento | Scopo |
| --- | --- |
| `connect`, `disconnect` | Aprire o chiudere una sessione tramite ID RustDesk |
| `list_sessions`, `get_session` | Vedere le sessioni aperte da un agente o affidate a lui |
| `request_control`, `release_control` | Chiedere il controllo o restituirlo |
| `screenshot` | Vedere lo schermo remoto (RustDesk remoto `1.4.0` o successivo) |
| `mouse`, `scroll` | Spostare, fare clic, trascinare e scorrere |
| `type_text`, `paste_text`, `press_key` | Inserire testo e premere tasti |
| `remote_action` | Inviare Ctrl+Alt+Canc o bloccare lo schermo |

Schermate e input funzionano solo mentre l'agente ha il controllo. L'agente non vede le tue altre sessioni né i dispositivi recenti o salvati.

## Sicurezza

- Non viene aperta alcuna porta di rete. Il client MCP avvia `rustdesk --mcp`, che comunica con RustDesk in esecuzione tramite un canale locale del tuo account utente.
- Qualsiasi programma che esegui può avviare `rustdesk --mcp`, quindi leggi ogni richiesta prima di approvarla.
- L'agente si connette solo tramite ID RustDesk, attraverso un server con chiave, così il computer remoto è verificato e la connessione è crittografata end-to-end. Le connessioni IP dirette e i server self-hosted senza chiave vengono rifiutati.
- Ciò che appare sullo schermo remoto arriva al servizio di IA usato dal tuo client. Chiudi ciò che non deve vedere.
- La sincronizzazione degli appunti tra i due computer continua mentre l'agente ha il controllo.
- Tutti i client MCP che esegui comunicano con lo stesso RustDesk, quindi ne condividono le sessioni e il controllo che hai concesso.

## Risoluzione dei problemi

| Problema | Cosa fare |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | Avvia RustDesk, attiva il server, poi riavvia il server nel client MCP |
| La sessione risulta `unverified` | Usa l'ID RustDesk invece di un indirizzo IP e imposta la chiave del tuo server self-hosted |
| L'agente rifiuta un computer con accesso automatico al sistema operativo | Connettiti tu, poi lascia che l'agente chieda il controllo |
| L'agente non riesce a digitare o a fare clic | Disattiva **Modalità visualizzazione** e consenti tastiera e mouse sul computer remoto |
| Il testo non compare nell'applicazione remota | Chiedi all'agente di usare `type_text` invece di `paste_text`, o viceversa |
| In Windows un client MCP eseguito come amministratore non riesce a raggiungere RustDesk | Esegui il client MCP senza diritti di amministratore |
| L'agente non riesce a catturare un altro monitor | Seleziona quel monitor nella finestra della sessione |

L'eseguibile portatile di Windows, AppImage e Flatpak non possono essere usati come comando. Installa RustDesk con il programma di installazione `.exe` o `.msi`, oppure con il pacchetto Linux nativo.
