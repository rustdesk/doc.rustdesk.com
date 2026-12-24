---
title: MCP-Server
description: "Lassen Sie einen KI-Agenten wie Claude oder Codex entfernte Computer über RustDesk steuern: integrierten MCP-Server einschalten, zum MCP-Client hinzufügen, Freigabe und Übernahme verstehen."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk enthält einen [MCP](https://modelcontextprotocol.io)-Server. Damit kann ein KI-Agent wie Claude oder Codex einen entfernten Computer über Ihren RustDesk-Client sehen und bedienen, nachdem Sie jede Verbindung freigegeben haben.

{{% notice note %}}
Der MCP-Server ist Teil des Desktop-Clients für Windows, macOS und Linux ab Version `1.5.6` und standardmäßig ausgeschaltet. Auf dem entfernten Computer genügt ein gewöhnlicher RustDesk-Client ohne weitere Einrichtung.
{{% /notice %}}

## Einrichten

### 1. Server einschalten

Öffnen Sie Einstellungen → Allgemein und aktivieren Sie **Enable MCP server**. Die Karte zeigt den Eintrag für Ihren MCP-Client mit einer Schaltfläche zum Kopieren.

![](/docs/en/client/mcp/images/settings.png)

### 2. RustDesk zum MCP-Client hinzufügen

Verwenden Sie den auf der Karte angezeigten Befehl, denn der Pfad hängt davon ab, wo RustDesk installiert ist.

**Claude Desktop und die meisten anderen Clients** übernehmen den JSON-Eintrag von der Karte:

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

### 3. RustDesk zuerst starten

RustDesk muss mit eingeschaltetem Server laufen, bevor Sie den MCP-Client starten. Geben Sie dem Agenten dann einen Auftrag, zum Beispiel: *Verbinde dich mit 123456789 und prüfe, ob die Sicherung fertig ist.*

## Verbindung freigeben

RustDesk fragt Sie, bevor ein Agent eine Verbindung öffnet. Der Dialog nennt die ID, zu der er sich verbinden will, und läuft nach 60 Sekunden ab.

![](/docs/en/client/mcp/images/request.png)

Verlangt der entfernte Computer ein Passwort oder einen Zwei-Faktor-Code, geben Sie ihn im RustDesk-Fenster ein. Der Agent sieht ihn nicht.

Ein Agent kann auch die Steuerung einer Sitzung anfragen, die Sie selbst geöffnet haben. Auch das müssen Sie freigeben.

## Steuerung zurücknehmen

Während der Agent steuert, werden Ihre eigenen Tastatur- und Mauseingaben für diese Sitzung zurückgehalten und ein Banner wird angezeigt. Klicken Sie auf **Take over**, um den Agenten zu stoppen und die Sitzung selbst zu bedienen.

![](/docs/en/client/mcp/images/banner.png)

Das Schließen des MCP-Clients gibt die Steuerung nicht zurück. Klicken Sie auf Take over oder schalten Sie den Server aus.

## Was der Agent kann

| Werkzeug | Zweck |
| --- | --- |
| `connect`, `disconnect` | Eine Sitzung per RustDesk-ID öffnen oder schließen |
| `list_sessions`, `get_session` | Sitzungen sehen, die ein Agent geöffnet oder übernommen hat |
| `request_control`, `release_control` | Steuerung anfragen oder zurückgeben |
| `screenshot` | Den entfernten Bildschirm sehen (entferntes RustDesk ab `1.4.0`) |
| `mouse`, `scroll` | Bewegen, klicken, ziehen und scrollen |
| `type_text`, `paste_text`, `press_key` | Text eingeben und Tasten drücken |
| `remote_action` | Strg+Alt+Entf senden oder den Bildschirm sperren |

Bildschirmfotos und Eingaben sind nur möglich, solange der Agent steuert. Ihre anderen Sitzungen sowie zuletzt verwendete und gespeicherte Gegenstellen sieht er nicht.

## Sicherheit

- Es wird kein Netzwerkport geöffnet. Der MCP-Client startet `rustdesk --mcp`, das über einen lokalen Kanal Ihres Benutzerkontos mit dem laufenden RustDesk spricht.
- Jedes Programm, das Sie ausführen, kann `rustdesk --mcp` starten. Lesen Sie daher jede Anfrage, bevor Sie sie freigeben.
- Der Agent verbindet sich nur per RustDesk-ID über einen Server mit Schlüssel, damit der entfernte Computer verifiziert und die Verbindung Ende-zu-Ende verschlüsselt ist. Direkte IP-Verbindungen und selbst gehostete Server ohne Schlüssel werden abgelehnt.
- Was auf dem entfernten Bildschirm zu sehen ist, gelangt zum KI-Dienst Ihres Clients. Schließen Sie, was er nicht sehen soll.
- Die Synchronisierung der Zwischenablage zwischen beiden Computern läuft weiter, während der Agent steuert.
- Alle MCP-Clients, die Sie ausführen, sprechen mit demselben RustDesk und teilen sich daher dessen Sitzungen und die Steuerung, die Sie übergeben haben.

## Fehlerbehebung

| Problem | Lösung |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | RustDesk starten, Server einschalten und den Server danach im MCP-Client neu starten |
| Die Sitzung wird als `unverified` gemeldet | Die RustDesk-ID statt einer IP-Adresse verwenden und den Schlüssel Ihres selbst gehosteten Servers eintragen |
| Der Agent lehnt einen Computer mit automatischer Betriebssystem-Anmeldung ab | Selbst verbinden und den Agenten dann die Steuerung anfragen lassen |
| Der Agent kann nicht tippen oder klicken | **Ansichtsmodus** ausschalten und auf dem entfernten Computer Tastatur und Maus erlauben |
| Text erscheint nicht in der entfernten Anwendung | Den Agenten bitten, `type_text` statt `paste_text` zu verwenden oder umgekehrt |
| Unter Windows erreicht ein als Administrator ausgeführter MCP-Client RustDesk nicht | Den MCP-Client ohne Administratorrechte ausführen |
| Der Agent kann kein Bildschirmfoto eines anderen Monitors aufnehmen | Diesen Monitor im Sitzungsfenster auswählen |

Die portable Windows-Datei, AppImage und Flatpak können nicht als Befehl verwendet werden. Installieren Sie RustDesk mit dem `.exe`- oder `.msi`-Installationsprogramm oder aus dem nativen Linux-Paket.
