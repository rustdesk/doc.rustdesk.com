---
title: Mac
weight: 3
description: "Dokumentacja RustDesk dotycząca Mac. Zawiera instrukcje instalacji, konfiguracji, wdrażania i rozwiązywania problemów."
keywords: ["rustdesk mac", "rustdesk macos", "rustdesk mac install", "rustdesk screen recording permission", "rustdesk accessibility permission", "rustdesk mac remote control"]
---

## Czego RustDesk potrzebuje na macOS?

Na macOS samo zainstalowanie aplikacji nie wystarczy. Aby poprawnie sterować innym Makiem, zwykle trzeba przenieść RustDesk do `Applications`, zezwolić na uruchomienie oraz nadać uprawnienia `Accessibility`, `Screen Recording`, a czasem także `Input Monitoring`.

## Szybkie odpowiedzi dla macOS

- Zainstaluj RustDesk z `.dmg` do `Applications`.
- Jeśli Gatekeeper blokuje aplikację, zezwól na nią w ustawieniach bezpieczeństwa macOS.
- Nadaj `Accessibility` (w macOS 27.3 i nowszych „Obejście ochrony systemowej i aplikacji”) i `Screen Recording` (w macOS 15 i nowszych „Nagrywanie ekranu i dźwięku systemowego”) do zdalnego sterowania.
- Jeśli klawiatura lub mysz nadal nie działają, nadaj również `Input Monitoring`.
- Jeśli reset uprawnień nie pomaga, uruchom Mac ponownie.

## Które uprawnienia macOS są ważne?

| Uprawnienie | Do czego służy |
| --- | --- |
| Accessibility | Pozwala RustDesk sterować klawiaturą i myszą. W macOS 27.0-27.2 nosi nazwę „Sterowanie urządzeniami i dostęp do danych”, a w macOS 27.3 i nowszych zostało zastąpione przez „Obejście ochrony systemowej i aplikacji” |
| Screen Recording | Pozwala RustDesk przechwytywać lokalny ekran. W macOS 15 i nowszych nosi nazwę „Nagrywanie ekranu i dźwięku systemowego” |
| Input Monitoring | Potrzebne w nowszych wersjach macOS, gdy lokalne przechwytywanie wejścia nadal zawodzi |

## Instalacja

Otwórz plik .dmg i przeciągnij `RustDesk` do `Aplikacje` jak poniżej.

![](/docs/en/client/mac/images/dmg.png)

Upewnij się, że zamknąłeś wszystkie uruchomione instancje RustDeska. Dodatkowo bądź pewien, że wyłączyłeś usługę RustDeska (widoczną na pasku zadań).

![](/docs/en/client/mac/images/tray.png)

## Zezwól na uruchomienie RustDesk

| Odblokuj aby zmienić | Kliknij na `App Store i zidentyfikowani deweloperzy` |
| --- | --- |
| ![](/docs/en/client/mac/images/allow2.png) | ![](/docs/en/client/mac/images/allow.png) |

## Włącz uprawnienia

### macOS 27.3 i nowsze

W macOS 27.3 uprawnienie `Accessibility` (Dostępność) zostało podzielone i nie można już dodawać tam zwykłych aplikacji. Zamiast tego nadaj aplikacji RustDesk uprawnienie do sterowania w następujący sposób:

1. Otwórz Ustawienia systemowe -> Prywatność i ochrona -> Obejście ochrony systemowej i aplikacji (`System & App Protection Override`).
2. Kliknij + i wybierz RustDesk.
3. Gdy pojawi się pytanie, którymi aplikacjami może sterować RustDesk, wybierz „Pomiń ochronę systemu” (`Override System Protections`) i potwierdź monity (Pozwól).
4. Włącz „Nagrywanie ekranu i dźwięku systemowego” dla aplikacji RustDesk.
5. Zamknij RustDesk i uruchom go ponownie.

„Monitorowanie wprowadzania” (`Input Monitoring`) jest potrzebne tylko wtedy, gdy sterowanie klawiaturą lub myszą nadal nie działa.
### macOS 27.2 i starsze wersje


W macOS 27.0-27.2 to samo ustawienie nosi nazwę „Sterowanie urządzeniami i dostęp do danych”, a w macOS 26 i starszych jest to `Accessibility` (Dostępność), zgodnie z opisem poniżej.

{{% notice note %}}
Ze względu na zmiany w polityce bezpieczeństwa macOSa nasze API, które przechwytuje dane wejściowe po stronie
lokalnej przestało działać. Musisz włączyć uprawnienie "Monitorowanie wejścia" po lokalnej stronie.
Proszę postępować zgodnie z poniższymi instrukcjami.
[https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923](https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923).

W wersji 1.2.4, możesz wypróbować `Źródło wejścia 2`, które można wybrać po kliknięciu na ikonę klawiatury na pasku narzędzi.
{{% /notice %}}

Aby przechwytywać ekran musisz zezwolić RustDeskowi na uprawnienia **Dostępność** i **Nagrywanie ekranu**. RustDesk poprowadzi cię do okna ustawień.

| Okno RustDesk | Okno ustawień |
| --- | --- |
| ![](/docs/en/client/mac/images/acc.png) | ![](/docs/en/client/mac/images/acc3.png?v2) |

Jeżeli już na nie zezwoliłeś, ale RustDesk dalej wyświetla ostrzeżenia: spróbuj usunąć `RustDesk` z okien ustawień używając przycisku `-` i kliknij na przycisk `+`, zaznacz `RustDesk` w `Aplikacje`.

<!-- Translation note: "Inne bezskuteczne próby" ????? -->

{{% notice note %}}
[https://github.com/rustdesk/rustdesk/issues/3261](https://github.com/rustdesk/rustdesk/issues/3261) <br>
Inne bezskuteczne próby: <br>
`tccutil reset ScreenCapture com.carriez.RustDesk` <br>
`tccutil reset Accessibility com.carriez.RustDesk` <br>
Nadal wymagane jest ponowne uruchomienie systemu.
{{% /notice %}}

| Przyciski `-` i `+` | Zaznacz `RustDesk` |
| --- | --- |
| ![](/docs/en/client/mac/images/acc2.png) | ![](/docs/en/client/mac/images/add.png?v2) |

Powtórz powyższe czynności dla uprawnienia **Nagrywanie ekranu**.

![](/docs/en/client/mac/images/screen.png?v2)
