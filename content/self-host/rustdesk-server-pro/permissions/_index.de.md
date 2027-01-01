---
title: Zugriffskontrolle
weight: 16
description: "Legen Sie in RustDesk Server Pro fest, wann eine Anmeldung nötig ist und welche Benutzer oder Gruppen auf zugewiesene und nicht zugewiesene Geräte zugreifen dürfen."
keywords: ["RustDesk Zugriffskontrolle", "RustDesk Geräteberechtigungen", "Zugriff über Benutzergruppen", "RustDesk Server Pro Berechtigungen", "Gerätezuweisung"]
---

Die Zugriffskontrolle legt fest, wer sich über RustDesk Server Pro mit einem Gerät verbinden darf. Der Server prüft das **am steuernden Client angemeldete Konto** und die **Zuweisungen des Zielgeräts**. Wenn Sie das steuernde Gerät in der Webkonsole einem Benutzer zuweisen, wird dieser dadurch nicht am Client angemeldet. Berechtigungen für Aktionen während einer Sitzung, etwa Dateiübertragungen, konfigurieren Sie über die [Kontrollrolle](/docs/de/self-host/rustdesk-server-pro/control-role/).

## Zugriff nach Gerätezuweisung

Ein aktiviertes Gerät kann **zugewiesen** oder **nicht zugewiesen** sein. Für den Zugriff auf ein zugewiesenes Gerät ist eine Anmeldung am steuernden Client erforderlich. Ist das Gerät sowohl einem Benutzer als auch einer Gerätegruppe zugewiesen, genügt eine Freigabe über eine der beiden Zuweisungen.

![Zugriff auf ein zugewiesenes Gerät ist über den zugewiesenen Benutzer, Regeln innerhalb oder zwischen Benutzergruppen oder eine Freigabe der Gerätegruppe für den Benutzer oder seine Gruppe möglich. Bei nicht zugewiesenen Geräten gelten die Anmeldeeinstellungen.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches-de.svg)

## Anmeldung vor dem Zugriff verlangen

1. Melden Sie sich als Administrator an der Webkonsole an und öffnen Sie **Einstellungen → Sonstiges**.
2. Aktivieren Sie **Steuerende muss sich vor dem Zugriff anmelden** und klicken Sie auf **Absenden**.
3. Melden Sie sich auf dem Gerät, **von dem aus Sie die Verbindung herstellen**, im RustDesk-Client mit Ihrem RustDesk-Konto an. Ist Ihre Sitzung abgelaufen, melden Sie sich vor der nächsten Verbindung erneut an.

![Aktivierte Anmeldepflicht für den steuernden Client, darunter der separate Schalter für den Administratorzugriff auf nicht zugewiesene Geräte](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

Bei Geräten mit zugewiesenem Benutzer oder zugewiesener Gerätegruppe ist die Anmeldung bereits erforderlich. Der Schalter erweitert diese Pflicht auf **nicht zugewiesene Geräte** ohne Benutzer und ohne Gerätegruppe. Bei Lizenzen mit einer Obergrenze für gleichzeitige Verbindungen ist die Anmeldepflicht immer eingeschaltet und der Schalter gesperrt.

Wählen Sie die Einstellungen nach dem gewünschten Zugriff auf nicht zugewiesene Geräte.

| Wer darf sich verbinden? | Einstellungen |
| --- | --- |
| Alle, auch ohne Anmeldung | Lassen Sie beide Schalter ausgeschaltet. Das ist bei Lizenzen ohne Obergrenze für gleichzeitige Verbindungen möglich. |
| Alle angemeldeten Benutzer | Aktivieren Sie **Steuerende muss sich vor dem Zugriff anmelden** und lassen Sie **Nur Admin kann auf nicht zugeordnete Geräte zugreifen** ausgeschaltet. |
| Nur angemeldete Administratoren | Aktivieren Sie **Nur Admin kann auf nicht zugeordnete Geräte zugreifen**. Diese Einschränkung gilt unabhängig vom Anmeldeschalter. |

## Zugriffsberechtigungen für Geräte

Klicken Sie unter **Geräte** neben dem Zielgerät auf **Bearbeiten**. Wählen Sie einen Eintrag unter **Benutzer**, unter **Gruppe** (Gerätegruppe) oder in beiden Feldern und bestätigen Sie mit **OK**. Im Beispiel ist *Office-PC-01* dem Benutzer *morgan* und der Gerätegruppe *Office PCs* zugewiesen.

![Gerätezuweisung mit morgan als Benutzer und Office PCs als Gruppe](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

Ein Gerät kann einem Benutzer und einer Gerätegruppe zugewiesen sein. Für die Zuweisung per Skript verwenden Sie den Client-Befehl `--assign` mit `--user_name` oder `--device_group_name`. Siehe [Zuweisung über Token in der Befehlszeile](/docs/de/self-host/rustdesk-server-pro/console/#zuweisung-über-token-in-der-befehlszeile).

| Zuweisung des Zielgeräts | Wer darf sich verbinden? |
| --- | --- |
| Nur Benutzer | Der zugewiesene Benutzer und alle, denen die Regeln seiner Benutzergruppe Zugriff gewähren. |
| Nur Gerätegruppe | Die in den Zugriffsregeln der Gerätegruppe aufgeführten Benutzer und die Mitglieder der dort aufgeführten Benutzergruppen. |
| Benutzer und Gerätegruppe | Alle, die über mindestens eine der beiden Zuweisungen Zugriff haben. |
| Keine Zuweisung | Es gelten die beiden oben beschriebenen Einstellungen für nicht zugewiesene Geräte. |

Ein deaktiviertes Gerät lehnt Verbindungen ab. Deaktivierte Benutzer können keine Verbindung herstellen. Ihnen zugewiesene Geräte lehnen Verbindungen auch dann ab, wenn eine Gruppenregel den Zugriff erlauben würde.

Diese Regeln gelten beim Verbindungsaufbau. Während einer Sitzung ermöglicht **Einstellungen → Sonstiges → Seitenwechsel darf Zugriffssteuerung umgehen** den Seitenwechsel auch dann, wenn Anmelde- oder Zugriffsregeln die Verbindung in Gegenrichtung sperren würden. Die Option ist standardmäßig ausgeschaltet. Ein deaktiviertes Gerät lehnt die Verbindung weiterhin ab.

### Benutzerzuweisung bei An- und Abmeldung beibehalten

Erfordert RustDesk Server Pro 1.8.9 oder höher.

Standardmäßig weist der Server das Gerät bei der Anmeldung im RustDesk-Client und bei der Aktualisierung der Sitzung dem angemeldeten Benutzer zu. Beim Abmelden hebt der Server die Zuweisung auf.

Um die Zuweisung beizubehalten, aktivieren Sie als Administrator unter **Einstellungen → Sonstiges** die Option **Automatische Gerätezuweisung an Benutzer bei der Anmeldung und Aufhebung der Zuweisung bei der Abmeldung deaktivieren** und klicken Sie auf **Absenden**.

Bei aktivierter Option bleibt *Office-PC-01* dem Benutzer *morgan* zugewiesen, auch wenn sich ein anderer Benutzer an- und abmeldet. Geräte ohne Benutzerzuweisung behalten das leere Benutzerfeld. Administratoren können Benutzer weiterhin manuell oder über `preset-user-name` in einem benutzerdefinierten Client zuweisen.

## Zugriff über Benutzergruppen

Öffnen Sie **Gruppen → Benutzergruppen** und klicken Sie neben der Gruppe auf **Bearbeiten**. Die drei Einstellungen gelten für Geräte, die Benutzern zugewiesen sind.

- **Verbindungen innerhalb der Gruppe erlauben** erlaubt Mitgliedern den Zugriff auf Geräte anderer Mitglieder derselben Gruppe. Die Option ist standardmäßig eingeschaltet. Nach dem Ausschalten können Benutzer weiterhin auf ihre eigenen Geräte zugreifen.
- **Verbindungen zu anderen Gruppen erlauben** legt fest, auf die Geräte welcher anderen Gruppen die Mitglieder dieser Gruppe zugreifen dürfen.
- **Verbindungen von anderen Gruppen erlauben** legt fest, welche anderen Gruppen auf Geräte zugreifen dürfen, die Mitgliedern dieser Gruppe zugewiesen sind.

Damit *Support* auf die Geräte von *Finance* zugreifen kann, bearbeiten Sie *Support*, fügen unter **Verbindungen zu anderen Gruppen erlauben** die Gruppe *Finance* hinzu und speichern mit **OK**. Dieselbe Regel lässt sich bei *Finance* eintragen, indem Sie unter **Verbindungen von anderen Gruppen erlauben** die Gruppe *Support* hinzufügen. Ein Eintrag genügt. Für den Zugriff in Gegenrichtung brauchen Sie eine zweite Regel.

![Die Benutzergruppe Support darf Verbindungen zu Finance herstellen. Für eingehende Verbindungen ist keine Gruppe ausgewählt.](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## Zugriff über Gerätegruppen

Über eine Gerätegruppe können Sie Zugriff auf mehrere Geräte gewähren. Im Beispiel benötigen alle Mitglieder der Benutzergruppe *Support* sowie die einzelnen Benutzer *alex* und *sam* Zugriff auf alle Geräte in *Office PCs*.

1. Öffnen Sie **Gruppen → Gerätegruppen** und klicken Sie neben *Office PCs* auf **Bearbeiten**.
2. Wählen Sie unter **Verbindungen von Benutzergruppen erlauben** die Gruppe *Support* und unter **Verbindungen von Benutzern erlauben** die beiden Benutzer *alex* und *sam*. Klicken Sie auf **OK**.
3. Prüfen Sie unter **Geräte**, ob bei den Zielgeräten im Feld **Gruppe** der Eintrag *Office PCs* steht.

![Die Gerätegruppe Office PCs gewährt der Benutzergruppe Support sowie den Benutzern alex und sam Zugriff.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

Sobald ein Gerät zu *Office PCs* gehört, gilt es auch bei leerem Feld **Benutzer** als zugewiesen. Ist ihm zusätzlich ein Benutzer zugewiesen, bleiben Freigaben über dessen Benutzergruppe bestehen, wenn Sie *Support* aus den Regeln der Gerätegruppe entfernen.

{{% notice note %}}
Gerätegruppen setzen RustDesk-Client 1.3.8 oder neuer und RustDesk Server Pro 1.5.0 oder neuer voraus.
{{% /notice %}}
