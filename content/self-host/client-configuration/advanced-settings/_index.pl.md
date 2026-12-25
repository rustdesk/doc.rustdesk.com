---
title: Zaawansowane ustawienia
weight: 49
description: "Dokumentacja RustDesk dotycząca Zaawansowane ustawienia. Zawiera instrukcje instalacji, konfiguracji, wdrażania i rozwiązywania problemów."
keywords: ["rustdesk advanced settings", "rustdesk custom client settings", "rustdesk privilege levels", "rustdesk override settings", "rustdesk default settings"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## Szybka odpowiedź

Zaawansowane ustawienia w niestandardowych klientach RustDesk pozwalają administratorom wstępnie zdefiniować, zasugerować lub zablokować opcje przed wdrożeniem. Warto ich używać, aby zachować spójne zachowanie zabezpieczeń i interfejsu na zarządzanych urządzeniach.

## Najważniejsze punkty

- Ustawienia o wyższym priorytecie nadpisują wartości o niższym priorytecie
- Wymuszone ustawienia uniemożliwiają użytkownikom zmianę krytycznych opcji
- Najpierw przetestuj profil na jednym kliencie, zanim wdrożysz go szerzej

<!-- GEO-LOCALIZED-INTRO:END -->

Wszystkie zaawansowane ustawienia w niestandardowych klientach zostały omówione tutaj.

## Poziomy uprawnień dla ustawień

Istnieją cztery rodzaje ustawień:

1. Nadpisy ustawień w `Konsola webowa` → `Niestandardowe klienty`
2. Ustawienia domyślne, w `Konsola webowa` → `Niestandardowe klienty`
3. Ustawienia użytkownika, w kliencie RustDeska
4. Ustawienia strategii, w `Konsola webowa` → `Strategie`

Hierarchia uprawnień dla tych ustawień jest następująca: `Nadpisy > Strategia > Użytkownika > Domyślne`

## Ustawienia zabezpieczeń

### access-mode

Ustaw tryb dostępu (uprawnienia) dla połączeń przychodzących.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | custom, full, view | custom | `access-mode=custom` |

### enable-keyboard

Włącz obsługę klawiatury/myszy dla połączeń przychodzących.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz klawiaturę
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-keyboard=Y` |

### enable-clipboard

Włącz kopiowanie i wklejanie dla połączeń przychodzących.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz schowek
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-clipboard=Y` |

### enable-file-transfer

Włącz kopiowanie i wklejanie plików lub transfer plików (sesja) dla połączeń przychodzących.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz transfer pliku
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-file-transfer=Y` |


### enable-camera

Włącz kamerę dla połączeń przychodzących.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz aparat (kamerę)
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-camera=Y` |

### enable-terminal

Włącz terminal dla połączeń przychodzących.

**Lokalizacja**:

**K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz terminal

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-terminal=Y` |

### enable-remote-printer

Włącz zdalną drukarkę dla połączeń przychodzących.

**Lokalizacja**:

1. **Windows** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz zdalną drukarkę

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-remote-printer=Y` |

### enable-audio

Włącz nagrywanie dźwięku i przesyłanie do partnera.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz dźwięk
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-audio=Y` |

### enable-tunnel

Włącz tunelowanie TCP.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz tunelowanie TCP
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-tunnel=Y` |

### enable-remote-restart

Włącz ponowne uruchamianie przez stronę sterującą.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz zdalny restart
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-remote-restart=Y` |

### enable-record-session

Włącz nagrywanie sesji.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz nagrywanie sesji
2. **Smartfon** Ustawienia → Udostępnianie ekranu → Włącz nagrywanie sesji

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-record-session=Y` |

### enable-block-input

Zezwól stronie kontrolowanej na blokowanie wejścia innych użytkowników.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz blokowanie wejścia (Windows only)
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-block-input=Y` |

### enable-privacy-mode

Kontroluje, czy strona kontrolowana pozwala stronie kontrolującej używać trybu prywatnego.

Różni się to od [`privacy-mode`](#privacy-mode): to ustawienie określa domyślne zachowanie trybu prywatnego dla każdego partnera po pierwszym połączeniu, natomiast `enable-privacy-mode` kontroluje, czy tryb prywatny jest dozwolony.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz tryb prywatny

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-privacy-mode=Y` |

### allow-remote-config-modification

Zezwól stronie kontrolującej na zmianę ustawień w kontrolowanym interfejsie RustDeska.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Uprawnienia → Włącz zdalną modyfikację konfiguracji
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-remote-config-modification=Y` |

### enable-lan-discovery

Pozwala innym użytkownikom sieci LAN na wykrywanie mnie.

Po wykryciu sieci LAN funkcja [WOL](https://pl.wikipedia.org/wiki/Wake_on_LAN) może działać, jeśli jest obsługiwana lokalnie.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Zabezpieczenia → Odmów wykrywania w sieci LAN
2. **Smartfon** Ustawienia → Udostępnianie ekranu → Odmów wykrywania w sieci LAN

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| Y | Y, N | Y | `enable-lan-discovery=Y` |

### direct-server

Włącz bezpośredni dostęp poprzez adres IP.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Zabezpieczenia → Włącz bezpośredni dostęp przez IP
2. **Smartfon** Ustawienia → Udostępnianie ekranu → Bezpośredni dostęp przez IP

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `direct-server=Y` |

### direct-access-port

Port bezpośredniego dostępu poprzez IP.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Zabezpieczenia → Port bezpośredniego dostępu IP (pokazane jeśli "Włącz bezpośredni dostęp poprzez adres IP" jest zaznaczone)
2. **Smartfon** Ustawienia → Udostępnianie ekranu → Bezpośredni dostęp przez IP

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N |  | 21118 | `direct-access-port=21118` |

### ip-blacklist

Klient na sterowanym urządzeniu blokuje połączenia przychodzące, gdy źródłowy adres IP pasuje do wpisu na liście blokowanych adresów, nawet jeśli `whitelist` go dopuszcza.

Aby zastosować `ip-blacklist` w ramach strategii Server Pro, klient na sterowanym urządzeniu musi zawierać zmiany z [PR #17759](https://github.com/rustdesk/rustdesk/pull/17759). Starsze wersje ignorują regułę bez ostrzeżenia.

**Lokalizacja**

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Zabezpieczenia → Użyj listy blokowanych adresów IP
2. **Smartfon** Ustawienia → Udostępnianie ekranu → Użyj listy blokowanych adresów IP

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Adresy IPv4/IPv6 lub zakresy CIDR oddzielone przecinkami | Puste pole lub `,` (wyłączone) | `ip-blacklist=192.0.2.7,203.0.113.0/24,2001:db8::/64` |

### whitelist

Użyj białej listy adresów IP.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Zabezpieczenia → Użyj białej listy adresów IP
2. **Smartfon** Ustawienia → Udostępnianie ekranu → Użyj białej listy adresów IP

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | `,` lub `<ip1>,<ip2>,<ip3>` | `,` oznacza brak filtru | `whitelist=,` |

Obsługiwana jest notacja CIDR, na przykład `whitelist=192.168.1.0/24,10.0.0.5`.

### id-whitelist

Użyj białej listy ID. Tylko wymienione ID mogą łączyć się z tym urządzeniem.

Obsługiwane są symbole wieloznaczne: `*` odpowiada dowolnej liczbie znaków, `?` dokładnie jednemu znakowi. Wielkość liter nie ma znaczenia.

**Uwaga**: ID jest zgłaszane przez łączącego się klienta, więc nie jest to mechanizm uwierzytelniania. Ta biała lista zmniejsza ekspozycję, nie zastępuje hasła ani 2FA.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Zabezpieczenia → Użyj białej listy ID
2. **Smartfon** Ustawienia → Udostępnianie ekranu → Użyj białej listy ID

| Wymagana instalacja | Wartości | Domyślne | Przykład | Wersja |
| :------: | :------: | :------: | :------: | :------: |
| N | `,` lub `<id1>,<id2>,<id3>` | `,` oznacza brak filtru | `id-whitelist=123456789,98765432?,abc*` | >= 1.5.0 |

### allow-auto-disconnect i auto-disconnect-timeout

Automatycznie zamykaj sesje przychodzące po okresie braku aktywności użytkownika.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Zabezpieczenia → Automatycznie zamykaj sesje przychodzące w przypadku braku aktywności użytkownika
2. **Smartfon** Ustawienia → Udostępnianie ekranu → Automatycznie zamykaj sesje przychodzące w przypadku braku aktywności użytkownika

| Option | Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: | :------: |
| allow-auto-disconnect | N | Y, N | N | `allow-auto-disconnect=Y` |
| auto-disconnect-timeout | N | Timeout in minutes | 10 | `auto-disconnect-timeout=10` |

### allow-only-conn-window-open

Zezwól na połączenie tylko wtedy, gdy okno RustDeska jest otwarte.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Zabezpieczenia → Zezwól na połączenie tylko wtedy, gdy okno RustDeska jest otwarte
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| Y | Y, N | N | `allow-only-conn-window-open=N` |

### approve-mode

Akceptuj połączenia przychodzące za pomocą hasła lub ręcznego kliknięcia.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Hasło → Rozwijane menu
2. **Smartfon** Udostępnianie ekranu → Rozwijane menu w prawym górnym rogu

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | password, click, password-click | password-click | `approve-mode=password-click` |

### verification-method

Jakiego rodzaju hasło można użyć? `Hasło tymczasowe` odnosi się do jednorazowego hasła losowego.

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | use-temporary-password, use-permanent-password, use-both-passwords | use-both-passwords | `verification-method=use-permanent-password` |

### temporary-password-length

1. **K. stacjonarny** Ustawienia → Zabezpieczenia → Hasło → Długość hasła jednorazowego
2. **Smartfon** Udostępnianie ekranu → Rozwijane menu w prawym górnym rogu → Długość hasła jednorazowego

Długość tymczasowego hasła.

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | 6, 8, 10 | `temporary-password-length=6` |

### proxy-url

Adres URL serwera proxy.

Obecnie obsługiwane są protokoły `http` i `socks5`.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Sieć → Proxy → Proxy Socks5/Http(s)
2. **Smartfon**

Przykłady:

1. **http** `proxy-url=http://192.168.0.2:12345`
2. **https** `proxy-url=https://192.168.0.2:12345`
3. **socks5** `proxy-url=socks5://192.168.0.2:1080`

### proxy-username & proxy-password

Nazwa użytkownika i hasło serwera proxy.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Sieć → Proxy → Proxy Socks5/Http(s)
2. **Smartfon**

| Option | Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: | :------: |
| proxy-username | N | | | `proxy-username=user` |
| proxy-password | N | | | `proxy-password=pass` |

## Ustawienia ogólne

### theme

Kontroluje motyw interfejsu klienta RustDeska.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Motyw
2. **Smartfon** Ustawienia → Ustawienia → Motyw

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | dark, light, system | system | `theme=system` |

### lang

Kontroluje język klienta RustDeska.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Język
2. **Smartfon** Ustawienia → Ustawienia → Język

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | default, ar, bg, ... | default | `lang=default` |

Obecnie dostępne języki to:

ar, bg, ca, cs, da, de, el, en, eo, es, et, fa, fr, he, hr, hu, id, it, ja, ko, kz, lt, lv, nb, nl, pl, pt, ro, ru, sk, sl, sq, sr, sv, th, tr, uk, vn, zh-cn, zh-tw

Najnowszą listę języków można sprawdzić w kodzie [LANGS](https://github.com/rustdesk/rustdesk/blob/master/src/lang.rs#L45).

### allow-auto-record-incoming

Automatycznie nagrywaj przychodzące sesje.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Nagrywanie → Automatycznie nagrywaj przychodzące sesje
2. **Smartfon** Ustawienia → Nagrywanie → Automatycznie nagrywaj przychodzące sesje

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-auto-record-incoming=Y` |

### allow-auto-record-outgoing

Automatycznie nagrywaj sesje wychodzące.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Nagrywanie → Automatycznie nagrywaj sesje wychodzące
2. **Smartfon** Ustawienia → Nagrywanie → Automatycznie nagrywaj sesje wychodzące

| Wymagana instalacja | Wartości | Domyślne | Przykład | Version |
| :------: | :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-auto-record-outgoing=Y` | >= 1.3.2 |

### hide-recording-button

Ukrywa przycisk nagrywania w sesjach zdalnych po stronie sterującej. Nie wyłącza to nagrywania. Jeśli automatyczne nagrywanie sesji wychodzących jest włączone, sesje nadal są nagrywane, ale użytkownicy nie mogą zatrzymać nagrywania z paska narzędzi sesji.

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `hide-recording-button=Y` |

### video-save-directory

Katalog, w którym zapisywane są nagrane filmy.

W przypadku nagrań wykonywanych po stronie sterowanej przez zainstalowaną usługę Windows użyj [`windows-service-video-save-directory`](#windows-service-video-save-directory).

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Nagrywanie → Katalog zapisu filmów
2. **Smartfon** Ustawienia → Nagrywanie

Domyślne wartości:

1. **macOS** ~/Movies/**app_name**
2. **Linux** ~/Videos/**app_name**
3. **Windows** %USERPROFILE%\Videos\\**app_name**
4. **Android** /Storage/emulated/0/**app_name**/ScreenRecord

**Notka**: **app_name** oznacza aktualną nazwę aplikacji.

### windows-service-video-save-directory

Katalog, w którym zainstalowany klient Windows zapisuje nagrania podczas działania jako usługa. Ścieżka musi być bezwzględna. Pusta lub względna ścieżka jest ignorowana, a RustDesk używa zamiast niej katalogu domyślnego.

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| Y | Bezwzględna ścieżka Windows | `<dysk systemowy>\ProgramData\<app_name>\recording` | `windows-service-video-save-directory=D:\RustDesk\recordings` |

### allow-auto-update

Zezwalaj na automatyczne aktualizacje. Po włączeniu klient automatycznie pobierze i zainstaluje najnowszą wersję z oficjalnych wydań GitHub, gdy będzie dostępna nowa wersja.

To ustawienie działa tylko w systemie Windows, gdy typ połączenia jest ustawiony na dwukierunkowe lub przychodzące. Nie działa dla połączeń wychodzących.

**Lokalizacja**:

1. **Windows** Ustawienia → Ogólne → Inne → Automatyczna aktualizacja

| Wymagana instalacja | Wartości | Domyślnie | Przykład | Wersja |
| :------: | :------: | :------: | :------: | :------: |
| Y | Y, N | N | `allow-auto-update=Y` | >= 1.4.6 |

### enable-confirm-closing-tabs

Kontroluje, czy przed zamknięciem wszystkich zdalnych kart ma być wyświetlane okno dialogowe z potwierdzeniem.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Inne → Potwierdź przed zamknięciem wielu kart
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-confirm-closing-tabs=Y` |

### allow-close-other-connections-on-remote-desktop-window-close

Ustaw tę opcję lokalną na `Y` w natywnym kliencie Flutter na urządzeniu sterującym. Gdy ręcznie zamkniesz ostatnią kartę lub okno pulpitu zdalnego danego urządzenia, klient zakończy też transfery plików, sesje kamery, terminale, tunele TCP i połączenia RDP z tym urządzeniem. Połączenia z innymi urządzeniami pozostaną otwarte.

Opcja nie zadziała, jeśli inny widok pulpitu tego samego urządzenia pozostaje otwarty lub połączenie z pulpitem zostanie chwilowo przerwane. [PR #17447](https://github.com/rustdesk/rustdesk/pull/17447)

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-close-other-connections-on-remote-desktop-window-close=Y` |

### enable-abr

Włącz adaptacyjną szybkość transmisji bitów.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Inne → Adaptacyjną szybkość transmisji bitów
2. **Smartfon** Ustawienia → Udostępnianie ekranu → Adaptacyjną szybkość transmisji bitów (beta)

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-abr=Y` |

### allow-remove-wallpaper

Usuń tapetę podczas sesji przychodzących.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Inne → Usuń tapetę podczas sesji przychodzących
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-remove-wallpaper=N` |

### enable-open-new-connections-in-tabs

Kontroluje, czy do otwarcia nowego połączenia ma zostać użyta nowa karta, czy nowe okno.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Inne → Otwórz połączenie w nowej karcie
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-open-new-connections-in-tabs=Y` |

### allow-always-software-render

Zawsze używaj renderowania programowego.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Inne → Zawsze używaj renderowania programowego
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `allow-always-software-render=N` |

### enable-hwcodec

Włącz kodowanie sprzętowe, aby obraz był płynniejszy.

**Lokalizacja**:

1. **K. stacjonarny**
2. **Smartfon** Ustawienia → Kodowanie sprzętowe

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | Y | `enable-hwcodec=Y` |

### peer-card-ui-type

Kontroluje widok kart partnerów, obejmuje opcje "Duże kafelki", "Małe kafelki" i "Lista".

**Lokalizacja**:

1. **K. stacjonarny** Strona główna → Panel partnerów → Ikona siatki w prawym górnym rogu
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | 0, 1, 2 | 0 | `peer-card-ui-type=0` |

**0** Duże kafelki
**1** Małe kafelki 
**2** Lista

### peer-sorting

Kontroluje kolejność kart partnerów.

**Lokalizacja**:

1. **K. stacjonarny** Strona główna → Panel partnerów → Ikona sortowania w prawym górnym rogu
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Remote ID, Remote Host, Username | Remote ID | `peer-sorting=Remote ID` |

### sync-ab-with-recent-sessions

Kontroluje, czy synchronizować książkę adresową z ostatnimi sesjami.

**Lokalizacja**:

1. **K. stacjonarny** Strona główna → Panel partnerów → Książka adresowa → Tagi → Menu rozwijane → Synchronizuj z ostatnimi sesjami
2. **Smartfon** Strona główna → Panel partnerów → Książka adresowa → Tagi → Menu rozwijane → Synchronizuj z ostatnimi sesjami

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `sync-ab-with-recent-sessions=N` |

### sync-ab-tags

Kontroluje, czy sortować tagi w książce adresowej.

**Lokalizacja**:

1. **K. stacjonarny** Strona główna → Panel partnerów → Książka adresowa → Tagi → Menu rozwijane → Sortuj tagi
2. **Smartfon** Strona główna → Panel partnerów → Książka adresowa → Tagi → Menu rozwijane → Sortuj tagi

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `sync-ab-tags=N` |

### filter-ab-by-intersection

Filtruj książkę adresową według przecięcia tagów.

**Podgląd**: [PR #5985](https://github.com/rustdesk/rustdesk/pull/5985)

**Lokalizacja**:

1. **K. stacjonarny** Strona główna → Panel partnerów → Książka adresowa → Tagi → Menu rozwijane → Filtruj według przecięcia
2. **Smartfon** Strona główna → Panel partnerów → Książka adresowa → Tagi → Menu rozwijane → Filtruj według przecięcia

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `filter-ab-by-intersection=N` |

### use-texture-render

**Lokalizacja**:

**K. stacjonarny** Ustawienia → Ogólne → Inne → Użyj renderowania tekstury

Użyj renderowania tekstur, aby uzyskać płynniejsze obrazy. Jeśli napotkasz problemy z renderowaniem, możesz wyłączyć tę opcję. Dostępne tylko na komputerach stacjonarnych.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | linux:Y, macOS:N, win7:N, win10+:Y | `use-texture-render=Y` |

### enable-tcp-punch

Włącza tworzenie tunelu TCP (hole punching). Opcja jest domyślnie włączona zarówno dla serwerów hostowanych samodzielnie, jak i publicznych.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Inne → Włącz tworzenie tunelu TCP
2. **Smartfon** Ustawienia → Włącz tworzenie tunelu TCP

Dostępne od wersji RustDesk 1.5.0

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | Y | `enable-tcp-punch=N` |

### enable-udp-punch

**Lokalizacja**:

**K. stacjonarny** Ustawienia → Ogólne → Inne → Włącz funkcję przebijania prez NAT (p. UDP)
**Smartfon** Settings → Włącz funkcję przebijania prez NAT (p. UDP)

Dostępne od wersji RustDesk 1.4.1, RustDesk w wersji Pro od 1.6.2

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | selfhost:N, otherwise:Y | `enable-udp-punch=N` |

### enable-ipv6-punch

**Lokalizacja**:

**K. stacjonarny** Ustawienia → Ogólne → Inne → Włącz połączenie IPv6 P2P
**Smartfon** Ustawienia → Ogólne → Inne → Włącz połączenie IPv6 P2P

Dostępne od wersji RustDesk 1.4.1, RustDesk w wersji Pro od 1.6.2

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | selfhost:N, otherwise:Y | `enable-ipv6-punch=N` |

### enable-webrtc

Włącza połączenia P2P WebRTC. Podobnie jak przebijanie NAT przez UDP i połączenia P2P IPv6, ta opcja jest domyślnie wyłączona dla serwerów hostowanych samodzielnie. Ustaw `enable-webrtc=Y`, aby ją jawnie włączyć.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Ogólne → Inne → Włącz połączenie P2P WebRTC
2. **Smartfon** Ustawienia → Włącz połączenie P2P WebRTC

Dostępne od wersji RustDesk 1.5.0, RustDesk Server Pro 1.8.7

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | selfhost:N, otherwise:Y | `enable-webrtc=Y` |

### relay-fallback-delay

Czas w sekundach, przez jaki już nawiązane połączenie przez przekaźnik czeka na bezpośrednie połączenie WebRTC, zanim zostanie użyty przekaźnik. Zwiększ tę wartość, aby dać wolnemu połączeniu bezpośredniemu więcej czasu; zmniejsz ją, aby wcześniej użyć przekaźnika, gdy nie można nawiązać połączenia bezpośredniego.

Ma zastosowanie tylko wtedy, gdy WebRTC jest włączone (`enable-webrtc`). Pole w kliencie stacjonarnym jest ukryte, gdy WebRTC jest wyłączone. Pozostaw je puste, aby użyć wartości domyślnej 2.5 sekundy. Nieprawidłowe wartości, zero lub wartości ujemne również powodują użycie wartości domyślnej.

**Lokalizacja**:

**K. stacjonarny** Ustawienia → Ogólne → Inne → Włącz połączenie P2P WebRTC → Opóźnienie przed przejściem na przekaźnik w sekundach

Dostępne od wersji RustDesk 1.5.0

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Dodatnia liczba sekund lub puste pole | 2.5 | `relay-fallback-delay=2.5` |

### api-idle-heartbeat-interval-seconds

Określa, jak często klient wysyła sygnał aktywności do serwera API, gdy nie ma aktywnych sesji. Dłuższy odstęp zmniejsza zużycie danych na łączach taryfowych. Podczas aktywnej sesji klient wysyła sygnał co 3 sekundy. Ustawienie dotyczy wersji na komputery i Androida.

Dostępne od wersji RustDesk 1.5.4

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Od 15 do 300 sekund (liczby całkowite) | 15 | `api-idle-heartbeat-interval-seconds=60` |

## Ustawienia wyświetlania

### view-only

Ta opcja ustawi opcję "tylko do przeglądania" dla każdego partnera po pierwszym połączeniu.

Wówczas opcja "tylko do przeglądania" w ustawieniach każdego z partnerów będzie kontrolować, czy połączenie jest tylko do przeglądania.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Tryb wyświetlania
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Tryb wyświetlania

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `view-only=Y` |

### show-monitors-toolbar

Kontroluje, czy monitory mają być wyświetlane na pasku narzędzi.

![show-monitors-toolbar](/docs/en/self-host/client-configuration/advanced-settings/images/show-monitors-toolbar.png)

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Pokaż pasek narzędzi monitorów
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-monitors-toolbar=Y` |

### collapse-toolbar

Kontroluje, czy pasek narzędzi zdalnego sterowania zostanie zwinięty po nawiązaniu połączenia.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Zwiń pasek narzędzi
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `collapse-toolbar=Y` |

### show-remote-cursor

Ta opcja ustawi opcję "show-remote-cursor" dla każdego partnera po pierwszym połączeniu.

Wówczas opcja "pokaż kursor zdalny" w ustawieniach każdego z partnerów będzie kontrolować, czy kursor zdalny jest wyświetlany na stronie zdalnego sterowania.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Pokaż zdalny kursor
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Pokaż zdalny kursor

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-remote-cursor=N` |

### follow-remote-cursor

Ta opcja ustawi opcję "follow-remote-cursor" dla każdego partnera po pierwszym połączeniu.

Wówczas opcja "follow-remote-cursor" w ustawieniach każdego z partnerów będzie kontrolować, czy należy śledzić kursor zdalny.

**Podgląd**: [PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Śledź kursor zdalny
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Śledź kursor zdalny

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `follow-remote-cursor=Y` |

### follow-remote-window

Ta opcja ustawi opcję "follow-remote-window" dla każdego partnera po pierwszym połączeniu.

Wówczas opcja "follow-remote-window" w ustawieniach każdego z partnerów będzie kontrolować, czy należy śledzić okno zdalne.

**Podgląd**: [PR 7717](https://github.com/rustdesk/rustdesk/pull/7717)

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Śledź fokus okna zdalnego
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Śledź fokus okna zdalnego

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `follow-remote-window=Y` |

### zoom-cursor

Ta opcja ustawi opcję "zoom-cursor" dla każdego partnera po pierwszym połączeniu.

Opcja "zoom-cursor" w ustawieniach każdego partnera będzie wtedy kontrolować, czy kursor jest skalowany w oparciu o aktualną skalę obrazu.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Zoom kursora
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `zoom-cursor=Y` |

### show-quality-monitor

Ta opcja ustawi opcję "show-quality-monitor" dla każdego partnera po pierwszym połączeniu.

Opcja "pokaż monitor jakości" w ustawieniach każdego z partnerów będzie wtedy kontrolować, czy wyświetlać monitor jakości.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Wyświetlaj monitor jakości
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Wyświetlaj monitor jakości

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `show-quality-monitor=Y` |

### disable-audio

Ta opcja ustawi opcję "disable-audio" dla każdego partnera po pierwszym połączeniu.

Opcja "wyłącz dźwięk" w ustawieniach każdego z partnerów będzie wtedy decydować o tym, czy dźwięk będzie odtwarzany.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Wycisz
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Wycisz

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `disable-audio=Y` |

### enable-file-copy-paste

Ta opcja ustawi opcję "enable-file-copy-paste" dla każdego partnera po pierwszym połączeniu.

Opcja "enable-file-copy-paste" w ustawieniach każdego z partnerów będzie wtedy kontrolować włączenie funkcji kopiowania i wklejania plików w połączeniu.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Włącz kopiowanie i wklejanie plików (tylko Windows)
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `enable-file-copy-paste=Y` |

### disable-clipboard

Ta opcja ustawi opcję "disable-clipboard" dla każdego partnera po pierwszym połączeniu.

Opcja "disable-clipboard" w ustawieniach każdego partnera będzie wtedy decydować o tym, czy włączyć kopiowanie i wklejanie tekstu.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Wyłącz schowek
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Wyłącz schowek

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `disable-clipboard=Y` |

### lock-after-session-end

Ta opcja ustawi opcję "lock-after-session-end" dla każdego partnera po pierwszym połączeniu.

Opcja "lock-after-session-end" w ustawieniach każdego partnera będzie wtedy kontrolować, czy urządzenie partnera ma zostać zablokowane po zakończeniu sesji.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Zablokuj po zakończeniu sesji
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Zablokuj po zakończeniu sesji

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `lock-after-session-end=Y` |

### privacy-mode

Ta opcja ustawi opcję "privacy-mode" dla każdego peer po pierwszym połączeniu.

Opcja "privacy-mode" w ustawieniach każdego z partnerów będzie wtedy decydować o tym, czy po nawiązaniu połączenia zostanie włączony tryb prywatny.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Tryb prywatny
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Tryb prywatny

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `privacy-mode=Y` |

### i444

Ta opcja ustawi opcję "i444" dla każdego partnera po pierwszym połączeniu.

Opcja "i444" w ustawieniach każdego z partnerów będzie wtedy kontrolować, czy używać prawdziwych kolorów.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → True color (4:4:4)
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → True color (4:4:4)

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `i444=Y` |

### reverse-mouse-wheel

Ta opcja ustawi opcję "reverse-mouse-wheel" dla każdego partnera po pierwszym połączeniu.

Opcja "reverse-mouse-wheel" w ustawieniach każdego partnera będzie wtedy kontrolować, czy kółko myszy ma działać odwrotnie.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Odwrócenie działania kółka myszy
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Odwrócenie działania kółka myszy

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `reverse-mouse-wheel=Y` |

### swap-left-right-mouse

Ta opcja ustawi opcję "swap-left-right-mouse" dla każdego partnera po pierwszym połączeniu.

Opcja "swap-left-right-mouse" w ustawieniach każdego partnera pozwoli ci zdecydować, czy chcesz zamienić lewy i prawy przycisk myszy.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Zamień lewy i prawy przycisk myszy
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Zamień lewy i prawy przycisk myszy

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `swap-left-right-mouse=Y` |

### displays-as-individual-windows

Ta opcja ustawi opcję "displays-as-individual-windows" dla każdego partnera po pierwszym połączeniu.

Opcja "displays-as-individual-windows" w ustawieniach każdego z partnerów będzie wtedy decydować o tym, czy wyświetlać ekrany jako osobne okna.

**Podgląd**: [PR 5945](https://github.com/rustdesk/rustdesk/pull/5945)

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Wyświetlaj ekrany jako osobne okna
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `displays-as-individual-windows=Y` |

### use-all-my-displays-for-the-remote-session

Ta opcja ustawi opcję "use-all-my-displays-for-the-remote-session" dla każdego partnera po pierwszym połączeniu.

Opcja "use-all-my-displays-for-the-remote_session" w ustawieniach każdego z partnerów będzie wtedy kontrolować, czy wszystkie twoje wyświetlacze mają być używane do sesji zdalnej.

**Podgląd**: [PR 6064](https://github.com/rustdesk/rustdesk/pull/6064)

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Użyj wszystkich moich wyświetlaczy do sesji zdalnej
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `use-all-my-displays-for-the-remote-session=Y` |

### keyboard-mode

Ustawia domyślny tryb klawiatury dla urządzeń zdalnych bez zapisanego trybu.

**Komputer i przeglądarka** Ustawienia → Wyświetlanie → Tryb klawiatury

Dostępne od wersji RustDesk 1.5.4

| Wymagana instalacja | Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: | :------: |
| N | `map`, `translate`, `legacy` | `map` | `keyboard-mode=translate` |

### view-style

Ta opcja ustawi opcję "view-style" dla każdego partnera po pierwszym połączeniu.

Opcja "view-style" w ustawieniach każdego partnera będzie wtedy kontrolować styl widoku.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Domyślny styl widoku
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Domyślny styl widoku

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | original, adaptive | original | `view-style=original` |

### scroll-style

Ta opcja ustawi opcję "scroll-style" dla każdego partnera po pierwszym połączeniu.

Opcja "scroll-style" w ustawieniach każdego partnera będzie wtedy kontrolować styl przewijania.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Domyślny styl przewijania
2. **Smartfon**

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | scrollauto, scrollbar, scrolledge | scrollauto | `scroll-style=scrollauto` |

**Uwaga**: Opcja `scrolledge` jest dostępna od RustDesk 1.4.4.

### edge-scroll-edge-thickness

Ta opcja kontroluje grubość krawędzi, gdy `scroll-style` jest ustawiony na `scrolledge`. Grubość krawędzi określa rozmiar obszaru przewijanego na krawędziach ekranu.

Ta opcja jest skuteczna tylko wtedy, gdy `scroll-style=scrolledge`.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Grubość krawędzi przewijania

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | 20-150 | 100 | `edge-scroll-edge-thickness=100` |

**Uwaga**: Ta opcja jest dostępna od RustDesk 1.4.4.

### image-quality

Ta opcja ustawi opcję "image-quality" dla każdego partnera po pierwszym połączeniu.

Opcja "image-quality" w ustawieniach każdego partnera będzie wtedy kontrolować jakość obrazu.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Domyślna jakość obrazu
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Domyślna jakość obrazu

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | best, balanced, low, custom | balanced | `image-quality=balanced` |

### custom-image-quality

Ta opcja ustawi opcję "custom-image-quality" dla każdego partnera po pierwszym połączeniu.

Opcja "custom-image-quality" w ustawieniach każdego partnera będzie wtedy kontrolować jakość obrazu, jeśli opcja "image-quality" jest ustawiona na custom.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Domyślna jakość obrazu → Niestandardowa
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Domyślna jakość obrazu → Niestandardowa

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | [10.0, 2000.0] | 50.0 | `custom-image-quality=50` |

### custom-fps

Ta opcja ustawi opcję "custom-fps" dla każdego partnera po pierwszym połączeniu.

Opcja "custom-fps" w ustawieniach każdego partnera będzie wtedy kontrolować liczbę klatek na sekundę, jeśli opcja "image-quality" jest ustawiona na custom.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Domyślna jakość obrazu → Niestandardowa
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Domyślna jakość obrazu → Niestandardowa

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | [5, 120] | 30 | `custom-fps=30` |

### codec-preference

Ta opcja ustawi opcję "codec-preference" dla każdego partnera po pierwszym połączeniu.

Opcja "codec-preference" w ustawieniach każdego partnera będzie wtedy kontrolować kodek dla obrazów.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Domyślny kodek
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Domyślny kodek

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | auto, vp8, vp9, av1, h264, h265 | auto | `codec-preference=auto` |

**Uwaga**: Opcje inne niż "vp8" i "vp9" mogą nie działać. Zależy to od tego, co obsługuje twoje urządzenie.

### terminal-persistent

Ta opcja ustawi opcję "terminal-persistent" dla każdego partnera po pierwszym połączeniu.

Opcja "terminal-persistent" w ustawieniach każdego partnera będzie wtedy kontrolować, czy sesje terminalowe mają być utrzymywane po rozłączeniu.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Inne domyślne opcje → Zachowaj sesje terminala po rozłączeniu
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Inne domyślne opcje → Zachowaj sesje terminala po rozłączeniu

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `terminal-persistent=Y` |

### trackpad-speed

Ta opcja ustawi opcję "trackpad-speed" dla każdego partnera po pierwszym połączeniu.

Opcja "trackpad-speed" w ustawieniach każdego partnera będzie wtedy kontrolować liczbę klatek na sekundę, jeśli "trackpad-speed" jest ustawiony na niestandardowy.

**Lokalizacja**:

1. **K. stacjonarny** Ustawienia → Wyświetlanie → Domyślna prędkość trackpada
2. **Smartfon** Ustawienia → Ustawienia wyświetlania → Domyślna prędkość trackpada

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | [10, 1000] | 100 | `trackpad-speed=100` |

## Inne

### preset-address-book-name & preset-address-book-tag & preset-address-book-alias & preset-address-book-note

Nazwa książki adresowej, tag urządzenia, alias urządzenia, notatka urządzenia wstępnie ustawione, https://github.com/rustdesk/rustdesk-server-pro/issues/257.
Wartość preset-address-book-name można ustawić tylko wtedy, gdy nie chcesz ustawiać tagu.
Użyj prawidłowej nazwy książki adresowej i tagu na stronie książki adresowej konsoli webowej.

| Option | Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: | :------: |
| preset-address-book-name | N | | | `preset-address-book-name=<nazwa książki adresowej>` |
| preset-address-book-tag | N | | | `preset-address-book-tag=<nazwa tagu książki adresowej>` |
| preset-address-book-alias | N | | | `preset-address-book-alias=<alias urządzenia>` |
| preset-address-book-note | N | | | `preset-address-book-note=<notatka urządzenia>` |

preset-address-book-alias, preset-address-book-note są dostępne w kliencie RustDesk >=1.4.3, pro >= 1.6.6.

### disable-group-panel

Wyłącz panel grupowy (obok panelu książki adresowej, od wersji 1.3.8 nazywa się "Dostępne urządzenia") w kliencie RustDeska, https://github.com/rustdesk/rustdesk-server-pro/issues/250.

| Option | Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: | :------: |
| disable-group-panel | N | Y, N | N | `disable-group-panel=Y` |

### pre-elevate-service

Automatyczne podnoszenie podczas uruchamiania dla systemu Windows, https://github.com/rustdesk/rustdesk-server-pro/issues/252.

| Option | Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: | :------: |
| pre-elevate-service | N | Y, N | N | `pre-elevate-service=Y` |

### disable-floating-window

Po uruchomieniu usługi Android wyświetli się okno pływające, które zapobiega zamknięciu usługi RustDeska przez system.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `disable-floating-window=Y` |

### floating-window-size

Po uruchomieniu usługi Android wyświetli się okno pływające, które zapobiega zamknięciu usługi RustDeska przez system. Gdy rozmiar okna jest mniejszy niż 120, trudno będzie je kliknąć. Bardzo mały rozmiar może uniemożliwić utrzymanie usługi w tle na niektórych urządzeniach.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| [32, 320] | 120 | `floating-window-size=120` |

### floating-window-untouchable

Domyślnie kliknięcie na okno pływające spowoduje wyświetlenie menu. Po ustawieniu opcji "niedotykalne" kliknięcie lub przesunięcie palcem spowoduje przejście przez okno pływające i zostanie przekazane do okna znajdującego się pod spodem. Po ustawieniu opcji "niedotykalne" pozycja okna pływającego nie może zostać zmieniona, a system może automatycznie ustawić okno pływające jako półprzezroczyste. Jednak ta funkcja może nie działać w niewielkiej liczbie aplikacji, takich jak aplikacja GitHub.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `floating-window-untouchable=Y` |

### floating-window-transparency

Okna pływające w systemie Android mają regulowaną przezroczystość. Jeśli chcesz włączyć okno pływające, ale je ukryć, możesz ustawić przezroczystość na 0. Okno pływające zostanie automatycznie ustawione jako 'niedotykalne', aby przepuszczać zdarzenia kliknięcia.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| [0, 10] | 10 | `floating-window-transparency=5` |

### floating-window-svg

Jeśli nie ustawiono ikony dla pływającego okna systemu Android, domyślnie wyświetlana będzie ikona RustDeska.
Podczas ustawiania należy wpisać treść tekstową SVG w jednym wierszu i zwrócić uwagę na [ograniczenia obsługi SVG](https://bigbadaboom.github.io/androidsvg/index.html).

| Domyślnie | Przykład |
| :------: | :------: |
| Ikona RustDeska | `floating-window-svg=<?xml version="1.0" standalone="no"?><!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"><svg t="1717559129252" class="icon" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg" p-id="4248" xmlns:xlink="http://www.w3.org/1999/xlink" width="32" height="32"><path d="M950.857143 512c0 242.285714-196.571429 438.857143-438.857143 438.857143S73.142857 754.285714 73.142857 512 269.714286 73.142857 512 73.142857s438.857143 196.571429 438.857143 438.857143z" fill="#1296db" p-id="4249"></path></svg>` |

### keep-screen-on

Dotyczy to kontrolowanego Androida. Należy pamiętać, że utrzymanie ekranu w stanie włączonym zależy od okna pływającego.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| never, during-controlled, service-on | during-controlled | `keep-screen-on=never` |

### keep-awake-during-incoming-sessions

Utrzymuje ekran aktywny podczas przychodzących sesji pulpitu zdalnego. Pomaga to zapobiec przechodzeniu urządzenia w stan uśpienia, gdy aplikacja jest aktywnie używana do połączeń zdalnych.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-incoming-sessions=N` |

### keep-awake-during-outgoing-sessions

Utrzymuje ekran aktywny podczas wychodzących sesji pulpitu zdalnego. Pomaga to zapobiec przechodzeniu urządzenia w stan uśpienia, gdy aplikacja jest aktywnie używana do połączeń zdalnych.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | Y | `keep-awake-during-outgoing-sessions=N` |

### enable-directx-capture

Dotyczy to kontrolowanego Windowsa. Jeśli nie napotkasz żadnych problemów, zaleca się korzystanie z ustawień domyślnych, które priorytetowo traktują użycie DirectX do tworzenia zrzutów ekranu zamiast bezpośredniego użycia GDI.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | Y | `enable-directx-capture=N` |

### enable-android-software-encoding-half-scale

Dotyczy to kontrolowanego Androida. Domyślnie, gdy rozdzielczość jest większa niż 1200, kodowanie sprzętowe wykorzystuje oryginalną rozdzielczość, natomiast kodowanie programowe wykorzystuje połowę rozdzielczości, ponieważ kodowanie programowe jest wolniejsze. Ta opcja służy do ustawienia, czy kodowanie programowe powinno być skalowane do połowy rozdzielczości.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | Y | `enable-android-software-encoding-half-scale=N` |

### allow-remote-cm-modification

Kontroluje, czy strona kontrolująca może klikać okno akceptacji (okno zarządzania połączeniem) w celu akceptowania połączeń, zmiany uprawnień itp.

https://github.com/rustdesk/rustdesk/issues/7425

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-remote-cm-modification=Y` |

### enable-perm-change-in-accept-window

Kontroluje, czy użytkownicy mogą zmieniać uprawnienia w oknie akceptacji (oknie zarządzania połączeniem) przed zaakceptowaniem sesji przychodzącej.

Na komputerze stacjonarnym dotyczy to wszystkich uprawnień w oknie akceptacji (oknie zarządzania połączeniem). W Androidzie dotyczy uprawnień: Transfer plików, Przechwytywanie dźwięku i Włącz schowek. Nie dotyczy: Przechwytywanie ekranu i Kontrola wejścia.

**Podgląd**: https://github.com/rustdesk/rustdesk/pull/14875

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | Y | `enable-perm-change-in-accept-window=Y` |

### remove-preset-password-warning

Kontroluje, czy usunąć ostrzeżenie dotyczące bezpieczeństwa w GUI, gdy w niestandardowym kliencie istnieje wstępnie ustawione hasło.

https://github.com/rustdesk/rustdesk-server-pro/discussions/286

https://github.com/rustdesk/rustdesk/discussions/7956

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | Y | `remove-preset-password-warning=Y` |

### hide-general-settings

Kontroluje, czy ukrywać kartę `Ogólne` na stronie ustawień. W przeciwieństwie do pozostałych opcji `hide-*-settings` ta działa również wtedy, gdy opcja `Wyłącz ustawienia` jest włączona, ponieważ `Wyłącz ustawienia` nie ukrywa karty `Ogólne`.

https://github.com/rustdesk/rustdesk-server-pro/issues/1001

Dostępne od RustDesk 1.5.0

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `hide-general-settings=Y` |

### hide-security-settings / hide-network-settings / hide-server-settings / hide-proxy-settings / hide-websocket-settings / hide-remote-printer-settings

Kontroluje, czy ukrywać niektóre ustawienia. Upewnij się, że opcja `Wyłącz ustawienia` jest wyłączona, w przeciwnym razie nie będą one działać.

https://github.com/rustdesk/rustdesk-server-pro/issues/263

https://github.com/rustdesk/rustdesk-server-pro/issues/276

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `hide-security-settings=Y` |

### hide-account-password-login

Wartość `Y` ukrywa pola nazwy użytkownika i hasła w oknie logowania do konta. Użytkownicy mogą się logować za pośrednictwem dowolnego skonfigurowanego dostawcy OpenID Connect (OIDC). Jeśli żaden dostawca nie jest dostępny, w oknie pojawi się komunikat i zalogowanie się z tego miejsca nie będzie możliwe.

Ta opcja dotyczy wyłącznie okna logowania w niestandardowych klientach korzystających z Fluttera. Ustawienia serwera określają, czy użytkownicy mogą logować się hasłem, czy muszą korzystać z OIDC. [PR #17092](https://github.com/rustdesk/rustdesk/pull/17092)

Dostępne od wersji RustDesk 1.5.4

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `hide-account-password-login=Y` |

### Widoczność menu połączeń wychodzących

Na urządzeniu sterującym ustaw opcję na `Y`, aby ukryć odpowiednie polecenie w menu karty urządzenia, w menu obok pola zdalnego ID, w podmenu próśb o zatwierdzenie i na pasku narzędzi sesji. Domyślna wartość `N` zachowuje zwykłe ustawienia menu i paska narzędzi.

| Opcja | Pozycje ukrywane przy wartości `Y` |
| --- | --- |
| `hide-view-camera-menu` | Podgląd kamery |
| `hide-terminal-menu` | Terminal i Terminal (Uruchom jako administrator) |
| `hide-tcp-tunneling-menu` | Tunelowanie TCP i RDP |

Nadal można nawiązywać połączenia z wiersza poleceń lub przez łącza `rustdesk://`. Obowiązują te same uprawnienia na urządzeniu zdalnym. [PR #17442](https://github.com/rustdesk/rustdesk/pull/17442)

### Widoczność elementów paska narzędzi sesji

Ustaw wartość `Y` po stronie sterującej, aby ukryć odpowiedni element paska narzędzi sesji. Każda opcja ma domyślną wartość `N`. Na przykład ustawienie wyłącznie `hide-toolbar-terminal=Y` ukrywa terminal na pasku narzędzi. W obsługiwanych systemach można go nadal otworzyć z ekranu głównego lub karty urządzenia.

Dostępne od wersji RustDesk 1.5.4

| Opcja | Element ukrywany przy wartości `Y` |
| --- | --- |
| `hide-toolbar-os-password` | Hasło systemu operacyjnego. Klient natywny pomija również automatyczne wpisywanie zapisanego hasła do systemu. |
| `hide-toolbar-send-clipboard-keystrokes` | Wysyła naciśnięcia klawiszy ze schowka (wpisuje tekst z lokalnego schowka na urządzeniu zdalnym). |
| `hide-toolbar-view-camera` | Podgląd kamery |
| `hide-toolbar-terminal` | Terminal |
| `hide-toolbar-tcp-tunneling` | Tunelowanie TCP |
| `hide-toolbar-switch-sides` | Zamień Strony |
| `hide-toolbar-screenshot` | Zrób zrzut ekranu |
| `hide-toolbar-voice-call` | Rozmowa głosowa. Czat tekstowy pozostaje dostępny. |
| `hide-toolbar-display-settings` | Ustawienia wyświetlania, w tym opcje klawiatury znajdujące się w tym menu na urządzeniach mobilnych. |
| `hide-toolbar-keyboard-settings` | Ustawienia klawiatury |

Ukrytej akcji nie można też uruchomić skrótem klawiszowym sesji. Ukrycie menu ustawień wyświetlania lub klawiatury wyłącza skróty z odpowiedniej grupy.

### hide-username-on-card

Kontroluje, czy wyświetlać nazwę użytkownika na liście urządzeń. Ponieważ czasami nazwa użytkownika jest zbyt długa, może zasłaniać inne informacje.

https://github.com/rustdesk/rustdesk-server-pro/issues/284#issuecomment-2216521407

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `hide-username-on-card=Y` |

### hide-help-cards

Kontroluje, czy wyświetlać ostrzeżenia UAC / ostrzeżenia o uprawnienieniach w GUI.

https://github.com/rustdesk/rustdesk/issues/8687

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `hide-help-cards=Y` |

### display-name

Zmień swoją nazwę wyświetlaną, która będzie widoczna w oknie podręcznym po połączeniu się z urządzeniem zdalnym. Domyślnie wyświetlana jest najpierw nazwa użytkownika logującego się, w przeciwnym razie wyświetlana jest nazwa użytkownika systemu operacyjnego.

https://github.com/rustdesk/rustdesk-server-pro/issues/277

### disable-udp

Kontroluje, czy używać wyłącznie protokołu TCP. Nie będzie już używać protokołu UDP 21116, zamiast tego zostanie użyty protokół TCP 21116.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `disable-udp=Y` |

### preset-user-name / preset-strategy-name / preset-device-group-name / preset-device-username / preset-device-name / preset-note

Przypisz użytkownika / strategię / grupę urządzeń / nazwę użytkownika urządzenia / nazwę urządzenia(hostname) / notatkę do urządzenia. Możesz to również zrobić za pomocą [wiersza poleceń](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/console/#assign-device-usersgroupsstrategies-to-devices).

https://github.com/rustdesk/rustdesk-server-pro/discussions/304

funkcja grup urządzeń jest dostępna w klientach RustDeska >=1.3.8, pro >= 1.5.0

preset-device-username, preset-device-name, preset-note są dostępne w kliencie RustDesk >=1.4.3, pro >= 1.6.6.

### default-connect-password

Używasz `domyślnego hasła połączenia`, żeby połączyć się z urządzeniami zdalnymi. Hasło to jest konfigurowane po stronie kontrolującej i nie należy go mylić z żadnym [hasłem domyślnym](https://github.com/rustdesk/rustdesk/wiki/FAQ#how-can-we-set-up-a-client-with-a-fixed-password-for-unattended-remote-access) znajdującym się na kliencie kontrolowanym (tylko przychodzącym).
np. `default-connect-password=abcd1234`

### enable-trusted-devices

Zezwól zaufanym urządzeniom na pominięcie weryfikacji 2FA.

https://github.com/rustdesk/rustdesk/discussions/8513#discussioncomment-10234494

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | Y | `enable-trusted-devices=N` |

### hide-tray

Wyłącz ikonę w zasobniku systemowym.

https://github.com/rustdesk/rustdesk-server-pro/issues/332

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `hide-tray=Y` |

### hide-stop-service

Ukrywa kontrolki zatrzymywania/przełączania usługi, gdy usługa jest uruchomiona. Jest to przeznaczone głównie dla niestandardowych klientów, aby uniemożliwić użytkownikom zatrzymanie usługi z interfejsu użytkownika (ustawienia pulpitu, menu zasobnika, strona serwera Androida i menu pływającego okna Androida).

Gdy usługa jest zatrzymana, wpis uruchomienia/włączenia pozostaje widoczny.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `hide-stop-service=Y` |

### one-way-clipboard-redirection

Wyłącz synchronizację schowka ze strony kontrolowanej do strony kontrolującej, dostępne w kliencie RustDeska >=1.3.1 (strona kontrolowana)

https://github.com/rustdesk/rustdesk/discussions/7837

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `one-way-clipboard-redirection=Y` |

### one-way-file-transfer

Wyłącz transfer plików ze strony kontrolowanej do strony kontrolującej, dostępne w kliencie RustDeska >=1.3.1 (strona kontrolowana)

https://github.com/rustdesk/rustdesk/discussions/7837

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `one-way-file-transfer=Y` |


### sync-init-clipboard

Jeśli synchronizujesz początkowy schowek podczas nawiązywania połączenia (tylko od strony kontrolującej do strony kontrolowanej), dostępne w kliencie RustDeska >=1.3.1 (strona kontrolująca)

https://github.com/rustdesk/rustdesk/discussions/9010

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `sync-init-clipboard=Y` |

### allow-logon-screen-password

Jeśli zezwolisz na wprowadzanie hasła na ekranie logowania podczas korzystania z trybu zatwierdzania wyłącznie kliknięciem (https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#approve-mode), dostępnego w kliencie RustDeska >=1.3.1 (strona kontrolowana).

Po włączeniu stałe hasło jest również dozwolone, gdy bieżąca sesja znajduje się na ekranie logowania lub blokady. Dotyczy to trybów zatwierdzania Click, Password i Both. Dostępne w kliencie RustDesk >=1.4.7 (strona kontrolowana)

https://github.com/rustdesk/rustdesk/discussions/9269

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-logon-screen-password=Y` |

### allow-https-21114

Zazwyczaj protokół HTTPS korzysta z portu 443. Jeśli port serwera API zostanie błędnie ustawiony na 21114, klient RustDesak domyślnie usunie ustawienie portu 21114. Ustawienie opcji na Y pozwala na użycie portu 21114 jako portu HTTPS. Dostępne w kliencie RustDeska >=1.3.9.

https://github.com/rustdesk/rustdesk-server-pro/discussions/570

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-https-21114=Y` |

### allow-d3d-render

Renderowanie D3D pozwala uzyskać wysoką liczbę klatek na sekundę i zmniejszyć obciążenie procesora, ale na niektórych urządzeniach ekran zdalnego sterowania może być czarny. Dostępne w kliencie RustDeska >=1.3.9, tylko dla systemu Windows.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-d3d-render=Y` |

### allow-hostname-as-id

[Użyj nazwy hosta jako identyfikatora] (https://github.com/rustdesk/rustdesk-server-pro/discussions/483), spacje w nazwie hosta są zastępowane znakiem „-”. Nie jest to gwarantowane w 100% i ma miejsce tylko przy pierwszym uruchomieniu klienta RustDeska (tj. na nowo zainstalowanym kliencie); w przypadku konfliktu zostanie przypisany losowy identyfikator.

Dostępne w kliencie RustDeska w wersji 1.4.0 i nowszych.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-hostname-as-id=Y` |

### allow-websocket

Użyj protokołu WebSocket do połączenia serwera i klienta. Dostępne tylko w kliencie RustDeska >=1.4.0 i serwerze Pro >= 1.5.7. Należy pamiętać, że WebSocket obsługuje tylko połączenia przekaźnikowe.

Aby WebSocket działał poprawnie, należy odpowiednio skonfigurować zwrotny serwer proxy, https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms

**Lokalizacja**:

**Komputer** Ustawienia → Sieć → Użyj Websocket
**Mobilny** Ustawienia → Użyj Websocket

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-websocket=Y` |

### allow-numeric-one-time-password

Ta opcja włącza lub wyłącza użycie jednorazowych haseł składających się wyłącznie z cyfr.
Dostępna tylko w kliencie RustDeska >=1.4.1 i serwerze Pro >= 1.5.9.

**Dyskusja**: https://github.com/rustdesk/rustdesk-server-pro/discussions/685

**Podgląd**: https://github.com/rustdesk/rustdesk/pull/11846

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-numeric-one-time-password=Y` |

### register-device

Nie rejestruj urządzenia, nie będzie ono widoczne na stronie urządzeń w konsoli webowej.

**Dostępne tylko w serwerze Pro >= 1.6.0 i wymaga [licencji custom2](https://rustdesk.com/pricing#custom2) oraz liczby jednoczesnych połączeń >= 2.**

Jeśli `register-device=N`, poniższe nie będzie działać dla tego urządzenia.
- Logowanie się
- Polecenie `--assign`
- `preset-address-book-name`, `preset-address-book-tag`, `preset-address-book-alias`, `preset-address-book-note` `preset-user-name`, `preset-strategy-name`, `preset-device-group-name`, `preset-device-username`, `preset-device-name`, `preset-note`
- Dzienniki audytowe
- Strategie

**Dyskusje**: https://github.com/rustdesk/rustdesk-server-pro/discussions/672 i https://github.com/rustdesk/rustdesk-server-pro/discussions/182

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | Y | `register-device=N` |

### main-window-always-on-top

Zawsze trzymaj główne okno na wierzchu.

**Dyskusja**: https://github.com/rustdesk/rustdesk-server-pro/issues/761

Dostępne tylko w kliencie RustDesk 1.4.2.

| Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: |
| N | Y, N | N | `main-window-always-on-top=N` |

### relay-server

https://github.com/rustdesk/rustdesk-server-pro/issues/776#issuecomment-3306524913

### disable-discovery-panel

Wyłącz panel "Odkryte" (obok panelu "Ulubione") w kliencie RustDesk.

| Opcja | Wymagana instalacja | Wartości | Domyślne | Przykład |
| :------: | :------: | :------: | :------: | :------: |
| disable-discovery-panel | N | Y, N | N | `disable-discovery-panel=Y` |

### touch-mode

Kontroluje, czy podczas sesji zdalnego sterowania używany jest tryb dotykowy czy tryb myszy.

#### Różnice w zachowaniu w zależności od wersji

##### RustDesk (strona kontrolująca) < 1.4.3

Po pierwszym połączeniu ta opcja ustawia parametr "touch-mode" dla każdego peer. Następnie indywidualne ustawienia każdego peer decydują o użyciu trybu dotykowego lub trybu myszy.

**Lokalizacja**:

1. **Desktop**
2. **Mobile** Ustawienia → Ekran → Inne domyślne opcje → Tryb dotyku

##### RustDesk (strona kontrolująca) >= 1.4.3

Opcja ta jednolicie kontroluje, czy wszystkie urządzenia peer używają trybu dotykowego czy trybu myszy, nadpisując indywidualne ustawienia urządzeń.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `touch-mode=Y` |

### show-virtual-mouse

https://github.com/rustdesk/rustdesk/pull/12911

Kontroluje wyświetlanie wirtualnego kursora przy trybie mobile → desktop.

**Lokalizacja**:

1. **Desktop**
2. **Mobile** Sesja zdalna → dolny pasek nawigacji → pomocnik gestów

Dostępne od RustDesk 1.4.3

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-mouse=Y` |

**Uwaga**: Opcja ta powinna być skonfigurowana w **Default settings**, a nie w **Override settings**.

### show-virtual-joystick

https://github.com/rustdesk/rustdesk/pull/12911

Kontroluje wyświetlanie wirtualnego joysticka przy trybie mobile → desktop.

Opcja ta wymaga, aby **show-virtual-mouse** był włączony.

**Lokalizacja**:

1. **Desktop**
2. **Mobile** Sesja zdalna → dolny pasek nawigacji → pomocnik gestów

Dostępne od RustDesk 1.4.3

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `show-virtual-joystick=Y` |

**Uwaga**: Opcja ta powinna być skonfigurowana w **Default settings**, a nie w **Override settings**.

### allow-insecure-tls-fallback

Domyślnie RustDesk weryfikuje certyfikat serwera dla protokołów używających TLS.

Po włączeniu tej opcji RustDesk w przypadku niepowodzenia weryfikacji pominie etap weryfikacji i będzie kontynuował.

**Lokalizacja**:

**Komputer** Ustawienia → Sieć → Zezwalaj na niezabezpieczone powrót do TLS
**Mobilny** Ustawienia → Zezwalaj na niezabezpieczone powrót do TLS

Dostępne od RustDesk 1.4.4

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-insecure-tls-fallback=Y` |

### allow-ask-for-note

Prosi stronę kontrolującą o wpisanie notatki po zakończeniu połączenia.

Jeśli włączysz tę opcję w interfejsie klienta i nie jesteś jeszcze zalogowany, RustDesk najpierw poprosi Cię o zalogowanie.

**Lokalizacja**:

1. **Komputer** Ustawienia → Inne → Poproś o notatkę po zakończeniu połączenia
2. **Mobilny** Ustawienia → Poproś o notatkę po zakończeniu połączenia

Dostępne od RustDesk 1.4.4.

**Dyskusja**: https://github.com/rustdesk/rustdesk/discussions/14606

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-ask-for-note=Y` |

### disable-change-permanent-password

Wyłącza możliwość zmiany hasła stałego. Po włączeniu użytkownicy nie mogą ustawiać ani modyfikować hasła stałego przez interfejs użytkownika lub wiersz poleceń.

Dostępne od RustDesk 1.4.5

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-permanent-password=Y` |

### disable-change-id

Wyłącza możliwość zmiany ID urządzenia. Po włączeniu użytkownicy nie mogą zmieniać ID przez interfejs użytkownika lub wiersz poleceń.

Dostępne od RustDesk 1.4.5

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `disable-change-id=Y` |

### disable-unlock-pin

Wyłącza używanie kodu PIN do odblokowywania ustawień. Po włączeniu użytkownicy muszą używać uprawnień administratora systemu do odblokowywania ustawień, nawet jeśli kod PIN został ustawiony.

Dostępne od RustDesk 1.4.5

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `disable-unlock-pin=Y` |

### allow-command-line-settings-when-settings-disabled

Umożliwia konfigurację za pomocą ustawień wiersza poleceń, gdy `Wyłącz ustawienia` jest włączone w niestandardowym kliencie. Po ustawieniu na Y, tylko ustawienia interfejsu użytkownika są wyłączone, ale ustawienia wiersza poleceń nadal mogą być używane do konfiguracji klienta.

Dostępne od RustDesk 1.4.7

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Y, N | N | `allow-command-line-settings-when-settings-disabled=Y` |

### quit-button-text

Dostosowuje tekst przycisku zamykania aplikacji w głównym oknie klientów stacjonarnych, które zezwalają tylko na połączenia przychodzące.

Jeśli opcja nie jest ustawiona, jest pusta lub zawiera wyłącznie białe znaki, używana jest dotychczasowa zlokalizowana etykieta przycisku. Niestandardowy tekst jest wyświetlany bez tłumaczenia.

| Wartości | Domyślnie | Przykład |
| :------: | :------: | :------: |
| Tekst | Puste (zlokalizowana etykieta przycisku zamykania aplikacji) | `quit-button-text=Zamknij` |
