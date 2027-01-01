---
title: Controllo di accesso
weight: 16
description: "Configura l’accesso ai dispositivi in RustDesk Server Pro tramite l’obbligo di autenticazione, l’assegnazione degli utenti e le regole dei gruppi."
keywords: ["controllo degli accessi RustDesk", "permessi dei dispositivi", "accesso tramite gruppi di utenti", "permessi di RustDesk Server Pro", "assegnazione dei dispositivi"]
---

Il controllo degli accessi stabilisce chi può connettersi a un dispositivo tramite RustDesk Server Pro. Il server verifica **l’account connesso sul client di controllo** e le **assegnazioni del dispositivo remoto**. Assegnare il dispositivo di controllo a un utente nella console web non autentica l’operatore sul client. Per configurare le azioni consentite durante la sessione, ad esempio il trasferimento di file, consulta [Ruolo di Controllo](/docs/it/self-host/rustdesk-server-pro/control-role/).

## Accesso in base all’assegnazione del dispositivo

Un dispositivo abilitato può essere **assegnato** o **non assegnato**. Per accedere a un dispositivo assegnato, l’operatore deve autenticarsi sul client di controllo. Se il dispositivo è assegnato sia a un utente sia a un gruppo di dispositivi, è sufficiente che una delle due assegnazioni conceda l’accesso.

![L’accesso a un dispositivo assegnato può derivare dall’utente assegnato, da una regola interna o tra gruppi di utenti, oppure da un permesso del gruppo di dispositivi per l’operatore o il suo gruppo. Per i dispositivi non assegnati valgono le impostazioni di login.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches-it.svg)

## Richiedere il login prima della connessione

1. Accedi alla console web come amministratore e apri **Impostazioni → Altro**.
2. Attiva **Il controller deve effettuare il login prima dell'accesso** e fai clic su **Invia**.
3. Sul dispositivo **da cui avvii la connessione**, accedi al tuo account RustDesk nel client. Se la sessione è scaduta, effettua di nuovo l’accesso prima di avviare una nuova connessione.

![Login obbligatorio sul client di controllo e, sotto, opzione separata per riservare l’accesso agli amministratori](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

Per i dispositivi assegnati a un utente o a un gruppo di dispositivi il login è già obbligatorio. L’opzione estende questo requisito ai **dispositivi non assegnati**, privi sia di utente sia di gruppo di dispositivi. Le licenze con un limite di connessioni simultanee richiedono sempre il login e mantengono l’interruttore bloccato sulla posizione attiva.

Per i dispositivi non assegnati, scegli le impostazioni in base alle persone da autorizzare.

| Chi può connettersi | Impostazioni |
| --- | --- |
| Chiunque, anche senza login | Lascia disattivati entrambi gli interruttori. Questa scelta è disponibile con licenze senza limite di connessioni simultanee. |
| Qualsiasi utente autenticato | Attiva **Il controller deve effettuare il login prima dell'accesso** e lascia disattivata l’opzione **Solo l'amministratore può accedere ai dispositivi non assegnati**. |
| Solo gli amministratori autenticati | Attiva **Solo l'amministratore può accedere ai dispositivi non assegnati**. La restrizione vale indipendentemente dall’interruttore del login. |

## Permessi di accesso ai dispositivi

In **Dispositivi**, fai clic su **Modifica** accanto al dispositivo remoto. Seleziona un **Utente**, un **Gruppo** (gruppo di dispositivi) o entrambi e fai clic su **OK**. Nell’esempio *Office-PC-01* è assegnato all’utente *morgan* e al gruppo di dispositivi *Office PCs*.

![Assegnazione del dispositivo con morgan come utente e Office PCs come gruppo](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

Un dispositivo può avere un utente e un gruppo di dispositivi assegnati. Per l’assegnazione tramite script, usa il comando `--assign` del client con `--user_name` o `--device_group_name`. Consulta [Assegnazione tramite Token dalla Linea di Comando](/docs/it/self-host/rustdesk-server-pro/console/#assegnazione-tramite-token-dalla-linea-di-comando).

| Assegnazione del dispositivo remoto | Chi può connettersi |
| --- | --- |
| Solo utente | L’utente assegnato e le persone autorizzate dalle regole del suo gruppo di utenti. |
| Solo gruppo di dispositivi | Gli utenti elencati nelle regole del gruppo di dispositivi e i membri dei gruppi di utenti inclusi nelle stesse regole. |
| Utente e gruppo di dispositivi | Chiunque sia autorizzato da almeno una delle due assegnazioni. |
| Nessuna | Si applicano le due impostazioni per i dispositivi non assegnati descritte sopra. |

Un dispositivo disabilitato rifiuta le connessioni. Un utente disabilitato non può avviare connessioni e anche i dispositivi a lui assegnati le rifiutano, persino quando una regola di gruppo consentirebbe l’accesso.

Queste regole si applicano all’avvio di una connessione. Durante una sessione, **Impostazioni → Altro → Consenti allo scambio ruoli di ignorare il controllo degli accessi** consente di invertire i ruoli anche quando le regole di login o di accesso bloccherebbero la connessione in senso inverso. L’opzione è disattivata per impostazione predefinita. Un dispositivo disabilitato continua a rifiutare la connessione.

### Mantenere l’utente assegnato all’accesso e alla disconnessione

Richiede RustDesk Server Pro 1.8.9 o successivo.

Per impostazione predefinita, quando un utente accede al client RustDesk o la sessione viene aggiornata, il server gli assegna il dispositivo. Alla disconnessione il server revoca l’assegnazione.

Per mantenere l’utente assegnato, apri **Impostazioni → Altro** come amministratore, attiva **Disattiva l’assegnazione automatica dei dispositivi agli utenti all’accesso e la revoca dell’assegnazione alla disconnessione** e fai clic su **Invia**.

Con questa opzione attiva, *Office-PC-01* rimane assegnato a *morgan* anche se un altro utente accede e poi si disconnette. Se il dispositivo non ha un utente assegnato, il campo rimane vuoto. Gli amministratori possono ancora assegnare gli utenti manualmente o tramite `preset-user-name` in un client personalizzato.

## Accesso tra gruppi di utenti

Apri **Gruppi → Gruppi utente** e fai clic su **Modifica** accanto al gruppo. Le tre impostazioni si applicano ai dispositivi assegnati agli utenti.

- **Consenti connessioni all'interno del gruppo** consente ai membri di connettersi ai dispositivi assegnati ad altri membri dello stesso gruppo. È attiva per impostazione predefinita. Disattivandola, gli utenti mantengono l’accesso ai propri dispositivi.
- **Consenti connessioni ad altri gruppi** indica a quali altri gruppi appartengono gli utenti i cui dispositivi sono accessibili ai membri di questo gruppo.
- **Consenti connessioni da altri gruppi** indica quali altri gruppi possono accedere ai dispositivi assegnati agli utenti di questo gruppo.

Per consentire a *Support* di accedere ai dispositivi degli utenti di *Finance*, modifica *Support*, aggiungi *Finance* in **Consenti connessioni ad altri gruppi** e salva con **OK**. Puoi impostare la stessa regola modificando *Finance* e aggiungendo *Support* in **Consenti connessioni da altri gruppi**. Basta inserirla una volta. Per consentire l’accesso nella direzione opposta, aggiungi una seconda regola.

![Il gruppo Support consente le connessioni in uscita verso Finance, senza gruppi selezionati per le connessioni in entrata.](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## Accesso ai gruppi di dispositivi

Un gruppo di dispositivi consente di concedere l’accesso a più dispositivi insieme. Nell’esempio, tutti i membri del gruppo *Support* e due singoli utenti, *alex* e *sam*, devono poter accedere a tutti i dispositivi di *Office PCs*.

1. Apri **Gruppi → Gruppi dispositivo** e fai clic su **Modifica** accanto a *Office PCs*.
2. Seleziona *Support* in **Consenti connessioni da gruppi di utenti**. In **Consenti connessioni dagli utenti**, seleziona sia *alex* sia *sam*, quindi fai clic su **OK**.
3. In **Dispositivi**, controlla che il campo **Gruppo** dei dispositivi interessati contenga *Office PCs*.

![Il gruppo di dispositivi Office PCs autorizza il gruppo di utenti Support e i singoli utenti alex e sam.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

Quando aggiungi un dispositivo a *Office PCs*, risulta assegnato anche se il campo **Utente** è vuoto. Se è assegnato anche a un utente, rimuovendo *Support* dalle regole del gruppo di dispositivi rimangono valide le autorizzazioni concesse dal gruppo di quell’utente.

{{% notice note %}}
I gruppi di dispositivi richiedono il client RustDesk 1.3.8 o successivo e RustDesk Server Pro 1.5.0 o successivo.
{{% /notice %}}
