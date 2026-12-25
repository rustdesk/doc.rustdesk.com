---
title: Kontrola dostępu
weight: 16
description: "Skonfiguruj w RustDesk Server Pro wymóg logowania i dostęp do przypisanych oraz nieprzypisanych urządzeń za pomocą reguł grup użytkowników i grup urządzeń."
keywords: ["kontrola dostępu RustDesk", "uprawnienia dostępu do urządzeń", "dostęp grup użytkowników", "uprawnienia RustDesk Server Pro", "przypisywanie urządzeń"]
---

Kontrola dostępu określa, kto może połączyć się z urządzeniem za pośrednictwem RustDesk Server Pro. Serwer sprawdza **konto zalogowane w kliencie sterującym** oraz **przypisania urządzenia zdalnego**. Przypisanie urządzenia sterującego do użytkownika w konsoli internetowej nie powoduje zalogowania operatora. Uprawnienia do czynności w trakcie sesji, takich jak przesyłanie plików, opisuje strona [Rola Kontroli](/docs/pl/self-host/rustdesk-server-pro/control-role/).

## Dostęp według przypisania urządzenia

Włączone urządzenie może być **przypisane** lub **nieprzypisane**. Dostęp do przypisanego urządzenia wymaga zalogowania się w kliencie sterującym. Jeśli urządzenie jest przypisane zarówno do użytkownika, jak i do grupy urządzeń, wystarczy uprawnienie wynikające z jednego z tych przypisań.

![Dostęp do przypisanego urządzenia może wynikać z przypisania do użytkownika, reguły w grupie lub między grupami użytkowników albo uprawnienia nadanego przez grupę urządzeń operatorowi lub jego grupie. W przypadku urządzeń nieprzypisanych obowiązują ustawienia logowania.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches-pl.svg)

## Wymaganie logowania przed nawiązaniem połączenia

1. Zaloguj się do konsoli internetowej jako administrator i otwórz **Ustawienia → Inne**.
2. Włącz **Logowanie wymagane po stronie sterującej przed połączeniem** (Login is required on the control end before access) i kliknij **Zatwierdź**.
3. Na urządzeniu, **z którego inicjujesz połączenie**, zaloguj się na swoje konto RustDesk w kliencie. Jeśli sesja wygasła, zaloguj się ponownie przed nawiązaniem kolejnego połączenia.

![Włączony wymóg logowania po stronie sterującej, a poniżej osobny przełącznik ograniczający dostęp do administratorów](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

Urządzenie przypisane do użytkownika lub grupy urządzeń już wymaga zalogowania operatora. Przełącznik rozszerza ten wymóg na **urządzenia nieprzypisane**, które nie mają użytkownika ani grupy urządzeń. Licencje z limitem jednoczesnych połączeń zawsze wymagają logowania. Przełącznik pozostaje wtedy włączony i nie można go zmienić.

Dobierz ustawienia do osób, które mają mieć dostęp do urządzeń nieprzypisanych.

| Kto może się połączyć | Ustawienia |
| --- | --- |
| Każdy, również bez zalogowania | Pozostaw oba przełączniki wyłączone. Ten wariant jest dostępny przy licencji bez limitu jednoczesnych połączeń. |
| Każdy zalogowany użytkownik | Włącz **Logowanie wymagane po stronie sterującej przed połączeniem** i pozostaw **Tylko administrator może korzystać z nieprzypisanych urządzeń** (Only admin can access unassigned devices) wyłączone. |
| Tylko zalogowani administratorzy | Włącz **Tylko administrator może korzystać z nieprzypisanych urządzeń**. Ograniczenie obowiązuje niezależnie od ustawienia wymogu logowania. |

## Uprawnienia dostępu do urządzeń

W sekcji **Urządzenia** kliknij **Edytuj** obok urządzenia zdalnego. Wypełnij pole **Użytkownik**, pole **Grupa** (grupa urządzeń) lub oba pola i kliknij **OK**. W przykładzie urządzenie *Office-PC-01* przypisano do użytkownika *morgan* i grupy urządzeń *Office PCs*.

![Formularz przypisania urządzenia z użytkownikiem morgan i grupą Office PCs](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

Urządzenie może być przypisane do jednego użytkownika i jednej grupy urządzeń. W skryptach użyj polecenia klienta `--assign` z opcją `--user_name` lub `--device_group_name`. Więcej informacji zawiera sekcja [Przypisywanie za pomocą tokenu z wiersza poleceń](/docs/pl/self-host/rustdesk-server-pro/console/#przypisywanie-za-pomocą-tokenu-z-wiersza-poleceń).

| Przypisanie urządzenia zdalnego | Kto może się połączyć |
| --- | --- |
| Tylko użytkownik | Przypisany użytkownik oraz osoby uprawnione na podstawie reguł jego grupy użytkowników. |
| Tylko grupa urządzeń | Użytkownicy wskazani w regułach dostępu grupy urządzeń oraz członkowie wskazanych tam grup użytkowników. |
| Użytkownik i grupa urządzeń | Każdy, komu dostęp zapewnia co najmniej jedno z przypisań. |
| Brak przypisania | Obowiązują dwa opisane wyżej ustawienia dotyczące urządzeń nieprzypisanych. |

Wyłączone urządzenie odrzuca połączenia. Użytkownik z wyłączonym kontem nie może inicjować połączeń, a przypisane do niego urządzenia również je odrzucają, nawet jeśli reguła grupy zezwalałaby na dostęp.

Reguły te obowiązują podczas nawiązywania połączenia. W trakcie sesji opcja **Ustawienia → Inne → Zezwalaj na pominięcie kontroli dostępu przy zamianie ról** pozwala uczestnikom zamienić się rolami, nawet jeśli wymóg logowania lub reguły dostępu blokowałyby połączenie w przeciwnym kierunku. Opcja jest domyślnie wyłączona. Wyłączone urządzenie nadal odrzuca połączenie.

### Zachowanie przypisania użytkownika przy logowaniu i wylogowywaniu

Wymaga RustDesk Server Pro w wersji 1.8.9 lub nowszej.

Domyślnie przy logowaniu do klienta RustDesk i odświeżaniu sesji serwer przypisuje urządzenie zalogowanemu użytkownikowi. Przy wylogowaniu serwer usuwa to przypisanie.

Aby zachować przypisanie, jako administrator otwórz **Ustawienia → Inne**, włącz **Wyłącz automatyczne przypisywanie urządzeń użytkownikom przy logowaniu i usuwanie przypisania przy wylogowaniu** (Disable automatic device assignment to users on login and unassignment on logout) i kliknij **Zatwierdź**.

Po włączeniu tej opcji urządzenie *Office-PC-01* pozostaje przypisane do użytkownika *morgan*, nawet gdy inny użytkownik zaloguje się i wyloguje. Jeśli urządzenie nie miało przypisanego użytkownika, pole pozostaje puste. Administratorzy nadal mogą przypisywać użytkowników ręcznie lub za pomocą opcji `preset-user-name` w niestandardowym kliencie.

## Ustawienia dostępu między grupami użytkowników

Otwórz **Grupy → Grupy użytkowników** i kliknij **Edytuj** obok grupy. Trzy ustawienia dotyczą urządzeń przypisanych do użytkowników.

- **Zezwalaj na połączenia w obrębie grupy** (Allow connections within group) pozwala członkom grupy łączyć się z urządzeniami przypisanymi do innych członków tej samej grupy. Opcja jest domyślnie włączona. Po jej wyłączeniu użytkownicy nadal mają dostęp do własnych urządzeń.
- **Zezwalaj na połączenia do innych grup** (Allow connections to other groups) wskazuje grupy, do których należą użytkownicy urządzeń dostępnych dla członków edytowanej grupy.
- **Zezwalaj na połączenia z innych grup** (Allow connections from other groups) wskazuje grupy, których członkowie mogą korzystać z urządzeń przypisanych użytkownikom edytowanej grupy.

Aby grupa *Support* mogła łączyć się z urządzeniami użytkowników *Finance*, edytuj *Support*, dodaj *Finance* w polu **Zezwalaj na połączenia do innych grup** i zapisz zmiany przyciskiem **OK**. Tę samą regułę można ustawić, edytując *Finance* i dodając *Support* w polu **Zezwalaj na połączenia z innych grup**. Wystarczy wpisać ją raz. Aby zezwolić na dostęp w drugą stronę, dodaj drugą regułę.

![Grupa Support zezwala na połączenia wychodzące do Finance. Pole grup dla połączeń przychodzących jest puste.](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## Ustawienia dostępu dla grup urządzeń

Grupa urządzeń pozwala przyznać dostęp do wielu urządzeń naraz. W przykładzie wszyscy członkowie grupy *Support* oraz dwoje indywidualnie wskazanych użytkowników, *alex* i *sam*, potrzebują dostępu do wszystkich urządzeń w *Office PCs*.

1. Otwórz **Grupy → Grupy urządzeń** i kliknij **Edytuj** obok *Office PCs*.
2. W polu **Zezwalaj na połączenia z grup użytkowników** (Allow connections from user groups) wybierz *Support*. W polu **Zezwalaj na połączenia od użytkowników** (Allow connections from users) wybierz *alex* i *sam*, a następnie kliknij **OK**.
3. W sekcji **Urządzenia** sprawdź, czy pole **Grupa** urządzeń docelowych zawiera *Office PCs*.

![Grupa urządzeń Office PCs przyznaje dostęp grupie użytkowników Support oraz użytkownikom alex i sam.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

Po dodaniu urządzenia do *Office PCs* staje się ono urządzeniem przypisanym, nawet jeśli pole **Użytkownik** jest puste. Jeśli ma także przypisanego użytkownika, usunięcie *Support* z reguł grupy urządzeń pozostawia uprawnienia wynikające z grupy tego użytkownika.

{{% notice note %}}
Grupy urządzeń wymagają klienta RustDesk w wersji 1.3.8 lub nowszej oraz RustDesk Server Pro w wersji 1.5.0 lub nowszej.
{{% /notice %}}
