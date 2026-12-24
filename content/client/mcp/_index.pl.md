---
title: Serwer MCP
description: "Pozwól agentowi AI, takiemu jak Claude lub Codex, sterować zdalnymi komputerami przez RustDesk: włącz wbudowany serwer MCP, dodaj go do klienta MCP i poznaj zasady zatwierdzania i przejmowania."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk ma wbudowany serwer [MCP](https://modelcontextprotocol.io). Dzięki niemu agent AI, taki jak Claude lub Codex, może widzieć i obsługiwać zdalny komputer przez Twojego klienta RustDesk, po zatwierdzeniu przez Ciebie każdego połączenia.

{{% notice note %}}
Serwer MCP jest częścią klienta na komputery z systemem Windows, macOS i Linux od wersji `1.5.6`. Domyślnie jest wyłączony. Na zdalnym komputerze wystarczy zwykły klient RustDesk, bez dodatkowej konfiguracji.
{{% /notice %}}

## Konfiguracja

### 1. Włącz serwer

Otwórz Ustawienia → Ogólne i zaznacz **Enable MCP server**. Karta pokazuje wpis dla klienta MCP wraz z przyciskiem kopiowania.

![](/docs/en/client/mcp/images/settings.png)

### 2. Dodaj RustDesk do klienta MCP

Użyj polecenia pokazanego na karcie, ponieważ ścieżka zależy od miejsca instalacji RustDesk.

**Claude Desktop i większość innych klientów** korzysta z wpisu JSON z karty:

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

### 3. Najpierw uruchom RustDesk

Przed uruchomieniem klienta MCP uruchom RustDesk z włączonym serwerem. Następnie wydaj agentowi polecenie, na przykład: *Połącz się z 123456789 i sprawdź, czy kopia zapasowa się zakończyła.*

## Zatwierdzanie połączenia

RustDesk pyta o zgodę, zanim agent otworzy połączenie. Okno podaje ID, z którym agent chce się połączyć, i wygasa po 60 sekundach.

![](/docs/en/client/mcp/images/request.png)

Jeśli zdalny komputer poprosi o hasło lub kod dwuskładnikowy, wpisz je w oknie RustDesk. Agent nigdy ich nie widzi.

Agent może też poprosić o kontrolę nad sesją otwartą przez Ciebie. To również wymaga Twojej zgody.

## Odzyskiwanie kontroli

Gdy agent ma kontrolę, Twoje działania klawiaturą i myszą w tej sesji są wstrzymywane i widać baner. Kliknij **Take over**, aby zatrzymać agenta i samodzielnie korzystać z sesji.

![](/docs/en/client/mcp/images/banner.png)

Zamknięcie klienta MCP nie zwraca kontroli. Kliknij Take over albo wyłącz serwer.

## Co może zrobić agent

| Narzędzie | Zastosowanie |
| --- | --- |
| `connect`, `disconnect` | Otwieranie i zamykanie sesji według ID RustDesk |
| `list_sessions`, `get_session` | Podgląd sesji otwartych przez agenta lub mu przekazanych |
| `request_control`, `release_control` | Prośba o kontrolę lub jej oddanie |
| `screenshot` | Podgląd zdalnego ekranu (zdalny RustDesk `1.4.0` lub nowszy) |
| `mouse`, `scroll` | Ruch, klikanie, przeciąganie i przewijanie |
| `type_text`, `paste_text`, `press_key` | Wpisywanie tekstu i naciskanie klawiszy |
| `remote_action` | Wysłanie Ctrl+Alt+Del lub zablokowanie ekranu |

Zrzuty ekranu i wprowadzanie danych działają tylko wtedy, gdy agent ma kontrolę. Agent nie widzi innych Twoich sesji ani ostatnich i zapisanych urządzeń.

## Bezpieczeństwo

- Nie jest otwierany żaden port sieciowy. Klient MCP uruchamia `rustdesk --mcp`, które komunikuje się z działającym RustDesk przez lokalny kanał Twojego konta użytkownika.
- Każdy uruchomiony przez Ciebie program może wywołać `rustdesk --mcp`, dlatego przeczytaj każdą prośbę przed jej zatwierdzeniem.
- Agent łączy się wyłącznie przez ID RustDesk, za pośrednictwem serwera z kluczem, dzięki czemu zdalny komputer jest zweryfikowany, a połączenie szyfrowane end-to-end. Bezpośrednie połączenia IP i własne serwery bez klucza są odrzucane.
- Zawartość zdalnego ekranu trafia do usługi AI używanej przez Twojego klienta. Zamknij to, czego nie powinna widzieć.
- Synchronizacja schowka między komputerami działa nadal, gdy agent ma kontrolę.
- Wszystkie uruchomione przez Ciebie klienty MCP komunikują się z tym samym RustDesk, więc współdzielą jego sesje i przekazaną przez Ciebie kontrolę.

## Rozwiązywanie problemów

| Problem | Co zrobić |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | Uruchom RustDesk, włącz serwer, a potem uruchom serwer ponownie w kliencie MCP |
| Sesja jest oznaczona jako `unverified` | Użyj ID RustDesk zamiast adresu IP i ustaw klucz własnego serwera |
| Agent odrzuca komputer z ustawionym automatycznym logowaniem do systemu | Połącz się samodzielnie, a potem pozwól agentowi poprosić o kontrolę |
| Agent nie może pisać ani klikać | Wyłącz opcję **Tylko podgląd** i zezwól na klawiaturę i mysz na zdalnym komputerze |
| Tekst nie pojawia się w zdalnej aplikacji | Poproś agenta, aby użył `type_text` zamiast `paste_text` lub odwrotnie |
| W systemie Windows klient MCP uruchomiony jako administrator nie może połączyć się z RustDesk | Uruchom klienta MCP bez uprawnień administratora |
| Agent nie może wykonać zrzutu ekranu innego monitora | Wybierz ten monitor w oknie sesji |

Przenośnego pliku wykonywalnego dla Windows, AppImage ani Flatpak nie można użyć jako polecenia. Zainstaluj RustDesk instalatorem `.exe` lub `.msi` albo z natywnego pakietu dla systemu Linux.
