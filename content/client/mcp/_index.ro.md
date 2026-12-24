---
title: Server MCP
description: "Permite unui agent AI precum Claude sau Codex să controleze computere la distanță prin RustDesk: activează serverul MCP integrat, adaugă-l în clientul MCP și află cum funcționează aprobarea."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk include un server [MCP](https://modelcontextprotocol.io). Cu ajutorul lui, un agent AI precum Claude sau Codex poate vedea și folosi un computer la distanță prin clientul tău RustDesk, după ce aprobi fiecare conexiune.

{{% notice note %}}
Serverul MCP face parte din clientul desktop pentru Windows, macOS și Linux începând cu versiunea `1.5.6`. Este dezactivat implicit. Computerul la distanță are nevoie doar de un client RustDesk obișnuit, fără configurare suplimentară.
{{% /notice %}}

## Configurare

### 1. Activează serverul

Deschide Setări → General și bifează **Enable MCP server**. Cardul arată configurația pentru clientul tău MCP, cu un buton de copiere.

![](/docs/en/client/mcp/images/settings.png)

### 2. Adaugă RustDesk în clientul MCP

Folosește comanda afișată pe card, deoarece calea depinde de locul în care este instalat RustDesk.

**Claude Desktop și majoritatea celorlalți clienți** folosesc configurația JSON de pe card:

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

### 3. Pornește mai întâi RustDesk

Ține RustDesk pornit, cu serverul activat, înainte de a porni clientul MCP. Apoi cere-i agentului, de exemplu: *Conectează-te la 123456789 și verifică dacă s-a terminat copia de rezervă.*

## Aprobă o conexiune

RustDesk te întreabă înainte ca un agent să deschidă o conexiune. Dialogul arată ID-ul la care vrea să se conecteze și expiră după 60 de secunde.

![](/docs/en/client/mcp/images/request.png)

Dacă computerul la distanță cere o parolă sau un cod de autentificare în doi pași, introdu-l în fereastra RustDesk. Agentul nu îl vede niciodată.

Un agent poate cere și controlul unei sesiuni deschise de tine. Și pentru aceasta este nevoie de aprobarea ta.

## Preia din nou controlul

Cât timp agentul deține controlul, tastatura și mouse-ul tău sunt blocate în acea sesiune și se afișează un banner. Fă clic pe **Take over** pentru a opri agentul și a folosi tu sesiunea.

![](/docs/en/client/mcp/images/banner.png)

Închiderea clientului MCP nu redă controlul. Fă clic pe Take over sau dezactivează serverul.

## Ce poate face agentul

| Instrument | Scop |
| --- | --- |
| `connect`, `disconnect` | Deschide sau închide o sesiune după ID-ul RustDesk |
| `list_sessions`, `get_session` | Vede sesiunile deschise de un agent sau încredințate lui |
| `request_control`, `release_control` | Cere controlul sau îl redă |
| `screenshot` | Vede ecranul la distanță (RustDesk la distanță `1.4.0` sau mai nou) |
| `mouse`, `scroll` | Mută, face clic, trage și derulează |
| `type_text`, `paste_text`, `press_key` | Introduce text și apasă taste |
| `remote_action` | Trimite Ctrl+Alt+Del sau blochează ecranul |

Capturile de ecran și introducerea de date funcționează doar cât timp agentul deține controlul. Agentul nu vede celelalte sesiuni ale tale și nici dispozitivele recente sau salvate.

## Securitate

- Nu se deschide niciun port de rețea. Clientul MCP pornește `rustdesk --mcp`, care comunică cu RustDesk aflat în execuție printr-un canal local al contului tău de utilizator.
- Orice program pe care îl rulezi poate porni `rustdesk --mcp`, așa că citește fiecare cerere înainte de a o aproba.
- Agentul se conectează doar după ID-ul RustDesk, printr-un server cu cheie, astfel încât computerul la distanță să fie verificat, iar conexiunea să fie criptată de la un capăt la altul. Conexiunile IP directe și serverele proprii fără cheie sunt refuzate.
- Ce se află pe ecranul la distanță ajunge la serviciul AI folosit de clientul tău. Închide ce nu ar trebui să vadă.
- Sincronizarea clipboardului între cele două computere continuă cât timp agentul deține controlul.
- Toți clienții MCP pe care îi rulezi comunică cu același RustDesk, așa că împart sesiunile lui și controlul pe care l-ai acordat.

## Depanare

| Problemă | Ce trebuie făcut |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | Pornește RustDesk, activează serverul, apoi repornește serverul în clientul MCP |
| Sesiunea apare ca `unverified` | Folosește ID-ul RustDesk în locul unei adrese IP și setează cheia serverului propriu |
| Agentul refuză un computer cu autentificare automată în sistemul de operare | Conectează-te tu, apoi lasă agentul să ceară controlul |
| Agentul nu poate tasta sau face clic | Dezactivează **Mod vizualizare** și permite tastatura și mouse-ul pe computerul la distanță |
| Textul nu apare în aplicația la distanță | Cere-i agentului să folosească `type_text` în loc de `paste_text` sau invers |
| Pe Windows, un client MCP rulat ca administrator nu poate ajunge la RustDesk | Rulează clientul MCP fără drepturi de administrator |
| Agentul nu poate captura un alt monitor | Selectează acel monitor în fereastra sesiunii |

Executabilul portabil pentru Windows, AppImage și Flatpak nu pot fi folosite drept comandă. Instalează RustDesk cu programul de instalare `.exe` sau `.msi` ori din pachetul nativ pentru Linux.
