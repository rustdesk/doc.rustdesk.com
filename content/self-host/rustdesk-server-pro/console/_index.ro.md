---
title: Consolă web
weight: 10
description: "Documentație RustDesk pentru Consolă web. Găsiți ghiduri de instalare, configurare, implementare și depanare."
keywords: ["rustdesk web console", "rustdesk server pro console", "rustdesk port 21114", "rustdesk device management", "rustdesk admin console"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## Răspuns rapid

Consola web RustDesk Server Pro este locul central pentru administrarea utilizatorilor, dispozitivelor, grupurilor, licențelor, configurațiilor, relay-urilor, logurilor și tokenurilor API. Administratorii noi ar trebui să înceapă cu login, licență, email și setările de acces înainte de schimbări mai ample.

## Puncte cheie

- Verifică mai întâi login-ul și licența
- Apoi revizuiește utilizatori, dispozitive, grupuri și strategii
- Configurează email, relay-uri și tokenuri API doar după ce accesul de bază funcționează

<!-- GEO-LOCALIZED-INTRO:END -->

Consola web este integrată în RustDesk Server Pro și rulează pe portul `21114`.

Funcționalități:

- Răsfoire dispozitive
- Adăugare/modificare utilizatori și grupuri de utilizatori
- Modificare permisiuni de acces ale dispozitivelor
- Răsfoire jurnale de conexiuni și alte jurnale
- Actualizare setări
- Management sincronizare setări client
- Gestionare agende partajate
- Generare build client personalizat

## Autentificare

Portul implicit al consolei web este 21114. Introdu `http://<adresa-serverului>:21114` în browser pentru a accesa consola, așa cum se arată în figura de mai jos. Numele de utilizator/parola implicită pentru administrator este `admin`/`test1234`:

![](/docs/en/self-host/rustdesk-server-pro/console/images/console-login.png)

Dacă ai nevoie de suport HTTPS, instalează un server web precum `Nginx` sau folosește `IIS` pe Windows.

{{% notice warning %}}
După ce configurezi un reverse proxy, închide porturile TCP `21114`, `21118` și `21119` către Internet. Doar reverse proxy-ul are nevoie de ele. Urmează [acești pași](/docs/ro/self-host/rustdesk-server-pro/faq/#close-ports), deoarece mai întâi trebuie modificați clienții.
{{% /notice %}}

După autentificare schimbă parola: din meniul contului (colțul din dreapta sus) selectează `Settings` pentru a intra pe pagina de modificare a parolei, așa cum se arată mai jos. Poți crea și un alt cont de administrator și șterge pe cel implicit. Este recomandat să activezi verificarea prin email la autentificare.

<a name=console-home></a>
![](/docs/en/self-host/rustdesk-server-pro/console/images/console-home.png?v2)

Utilizatorii non-administrator pot, de asemenea, să se autentifice pentru a-și vizualiza dispozitivele și jurnalele și pentru a-și modifica setările de utilizator.

## Configurări automate
Făcând click pe `Windows EXE` poți obține configurațiile pentru propriul RustDesk Server Pro — utile pentru configurarea clienților.

Pentru clienții Windows poți omite configurația serverului personalizat și pune informațiile de configurare direct în numele fișierului `rustdesk.exe`. Așa cum se arată mai sus, mergi la pagina de bun venit a consolei și apasă `Windows EXE`. **Client ≥ 1.1.9 necesar.**

Poți folosi aceasta în combinație cu [config client](https://rustdesk.com/docs/en/self-host/client-configuration/) și [scripturi de deployment](https://rustdesk.com/docs/en/self-host/client-deployment/) pentru a configura clienții.

## Utilizatori, dispozitive și grupuri

### Lista de utilizatori

![Lista de utilizatori cu exemple de conturi, roluri și grupuri și cu butoanele de creare și invitare în partea de sus](/docs/en/self-host/rustdesk-server-pro/console/images/user-list.png)

### Lista de dispozitive

![Lista de dispozitive cu Office-PC-01 atribuit utilizatorului morgan și grupului Office PCs și opțiunea Editare în coloana Acțiune](/docs/en/self-host/rustdesk-server-pro/console/images/device-list.png)

### Lista grupurilor de utilizatori

Fă clic pe numele unui grup de utilizatori pentru a vedea membrii grupului.

![Membrii grupului Support se pot conecta la dispozitivele atribuite utilizatorilor din grupurile Design, Finance și Operations.](/docs/en/self-host/rustdesk-server-pro/console/images/user-groups.png)

### Lista grupurilor de dispozitive

Fă clic pe numele unui grup de dispozitive pentru a vedea dispozitivele din grup.

![Grupul Support și utilizatorii alex și sam au acces la dispozitivele din grupul Office PCs.](/docs/en/self-host/rustdesk-server-pro/console/images/device-groups.png)

## Crearea unui utilizator nou în afară de utilizatorul implicit `admin`

{{% notice note %}}
Planul `Individual` nu are această funcționalitate.
{{% /notice %}}

1. Click pe `Users` în meniul din stânga.
2. Creează un cont nou și activează `administrator`.
3. Autentifică-te cu noul cont administrativ.
4. Șterge utilizatorul `admin` din pagina `Users`.

## Crearea unui utilizator nou
1. Click pe `Users` în meniul din stânga.
2. Creează un utilizator nou.
3. Selectează grupul din care să facă parte (dacă trebuie să adaugi grupuri noi, vezi secțiunea următoare).

## Adăugarea unui grup nou
1. Click pe `Groups` în meniul din stânga.
2. Creează un grup nou.
3. După creare poți permite accesul între grupuri: click `Edit`.
4. Selectează grupurile relevante cărora vrei să le permiți acces (se adaugă automat în grupul corespunzător).

## Configurarea mai multor servere relay
1. Mergi la `Settings` în meniul din stânga.
2. Click pe `Relay` din submenu.
3. Apasă `+` lângă `Relay Servers`.
4. Introdu adresa DNS sau IP a serverului Relay și apasă <kbd>Enter</kbd>.
5. Dacă ai mai multe servere Relay continuă să apeși `+` și ajustează setările Geo dacă este necesar (amintește-ți să copiezi cheia către celelalte servere).

## Setare sau schimbare licență
1. Mergi la `Settings` în meniul din stânga.
2. Click pe `License` din submenu.
3. Apasă `Edit` și lipește codul licenței.
4. Apasă `OK`.

## Vizualizare jurnale
În meniul din stânga click pe `Logs`.

## Configurare emailuri
Exemplu folosind Gmail:

1. Mergi la `Settings` în meniul din stânga.
2. Click pe `SMTP` din submenu.
3. Introdu serverul SMTP `smtp.gmail.com`.
4. În `SMTP Port` introdu 587.
5. În `Mail Account` pune contul Gmail, ex. `myrustdeskserver@gmail.com`.
6. Introdu parola (s-ar putea să ai nevoie de o parolă de aplicație).
7. În `From` pune același cont Gmail `myrustdeskserver@gmail.com`.
8. Click `Check` pentru a salva.

## Atribuirea utilizatorilor/strategiilor/grupurilor de dispozitive prin Consola Web

Utilizatorul este contul RustDesk conectat pe dispozitiv sau atribuit dispozitivului prin click pe **Edit** lângă dispozitiv; click în câmpul **User** și alege din listă. Poți atribui în masă dispozitive unui utilizator din **User List** → **More → Assign Devices**.

Pentru a adăuga un dispozitiv într-un grup de dispozitive, click pe **Edit** lângă dispozitiv în **Device List** și modifică **Group**, sau mergi la lista **Device Groups**, click pe numele grupului și ajustează dispozitivele din acel grup.

Pentru a atribui o strategie unui dispozitiv, plasează cursorul în partea dreaptă a listei **Strategy** și click pe **Edit Devices**, **Edit Users** sau **Edit Device Groups** pentru a adăuga device-urile, dispozitivele utilizatorilor sau grupurile de dispozitive corespunzătoare strategiei selectate.

---

## Token API

Mai întâi trebuie să mergi la **Settings → Tokens → Create** și să creezi un token cu permisiunile necesare: **Device, Audit Log, User, Group, Strategy, Address Book, Admin Role, Control Role**.

Odată creat, poți folosi aceste token-uri din linia de comandă sau din CLI Python pentru a efectua acțiuni cu permisiunile respective.

### Atribuire via token din linia de comandă

Poți folosi executabilul RustDesk cu parametrul `--assign` pentru a face atribuiri din linia de comandă:

Exemplu:

```bash
"C:\Program Files\RustDesk\rustdesk.exe" --assign --token <generatedtoken> --user_name <username>
```

Parametri suportati

| Parameter                               | Descriere                             | RustDesk Server Pro | RustDesk Client |
| --------------------------------------- | ------------------------------------- | ------------------- | --------------- |
| `--user_name <username>`                | Atribuie un utilizator dispozitivului  |                     |                 |
| `--strategy_name <strategyname>`        | Atribuie o strategie dispozitivului    |                     |                 |
| `--address_book_name <addressbookname>` | Atribuie dispozitivul la o agendă      |                     |                 |
| `--address_book_tag <addressbooktag>`   | Atribuire folosind tag-ul agendei      |                     |                 |
| `--address_book_alias <alias>`          | Atribuire folosind aliasul             | 1.5.8               | 1.4.1           |
| `--address_book_password <password>`    | Setează parola pentru înregistrare     | 1.6.6               | 1.4.3           |
| `--address_book_note <note>`            | Setează nota pentru înregistrare       | 1.6.6               | 1.4.3           |
| `--device_group_name <devicegroupname>` | Atribuie dispozitiv la grup            |                     |                 |
| `--note <note>`                         | Adaugă o notă dispozitivului           | 1.6.6               | 1.4.3           |
| `--device_username <device_username>`   | Setează username pentru dispozitiv     | 1.6.6               | 1.4.3           |
| `--device_name <device_name>`           | Setează numele dispozitivului          | 1.6.6               | 1.4.3           |
| [`--deploy`](/docs/en/self-host/client-deployment/#explicit-deployment-for-new-devices) | Înregistrează un dispozitiv nou când **Necesită implementare pentru dispozitive noi** este activat. Necesită un token API cu permisiunea **Dispozitive** setată la **Citire și scriere**. | 1.8.3 | 1.4.7 |

Linia de comandă pe Windows nu afișează output implicit. Pentru a obține output rulează comanda astfel: `"C:\Program Files\RustDesk\rustdesk.exe" <arg1> <arg2> ... | more` sau `"C:\Program Files\RustDesk\rustdesk.exe" <arg1> <arg2> ... | Out-String` (vezi discuție referință în repo).

### Unelte CLI Python

#### Management utilizatori (`users.py`)

**Afișează help:**  
`./users.py -h`

**Vezi utilizatori:**  
`./users.py --url <url> --token <token> view [--name <username>] [--group_name <group_name>]`

**Filtre:**
- `--name`: username (căutare aproximativă)
- `--group_name`: grup utilizatori (potrivire exactă)

**Exemplu:**  
`./users.py --url https://example.com --token <token> view --group_name Default`

**Operații de bază:**

- **Dezactivează utilizator:**  
  `./users.py --url <url> --token <token> disable --name testuser`

- **Activează utilizator:**  
  `./users.py --url <url> --token <token> enable --name testuser`

- **Șterge utilizator:**  
  `./users.py --url <url> --token <token> delete --name testuser`

**Creare și invitare utilizatori:**

- **Creează utilizator nou:**  
  `./users.py --url <url> --token <token> new --name username --password 'password123' --group_name Default [--email user@example.com] [--note "notă"]`
  
  Necesar: `--name`, `--password`, `--group_name`  
  Opțional: `--email`, `--note`

- **Invită utilizator prin email:**  
  `./users.py --url <url> --token <token> invite --email user@example.com --name username --group_name Default [--note "notă"]`
  
  Necesar: `--email`, `--name`, `--group_name`  
  Opțional: `--note`

**Operații 2FA și securitate:**

- **Activează impunere 2FA:**  
  `./users.py --url <url> --token <token> enable-2fa-enforce --name username --web-console-url <console_url>`
  
  Necesar: `--web-console-url`

- **Dezactivează impunere 2FA:**  
  `./users.py --url <url> --token <token> disable-2fa-enforce --name username [--web-console-url <console_url>]`
  
  Opțional: `--web-console-url`

- **Resetează 2FA:**  
  `./users.py --url <url> --token <token> reset-2fa --name username`

- **Dezactivează verificare email:**  
  `./users.py --url <url> --token <token> disable-email-verification --name username`

- **Deconectare forțată:**  
  `./users.py --url <url> --token <token> force-logout --name username`

**Notă:**
- La operații pe mai mulți utilizatori (potriviți prin filtre), se va solicita confirmare
- Dacă nu există utilizatori potriviți, se va afișa "Found 0 users"

---

#### Management grupuri utilizatori (`user-groups.py`)

**Afișează help:**  
`./user-groups.py -h`

**Vezi grupuri utilizatori:**  
`./user-groups.py --url <url> --token <token> view [--name <group_name>]`

**Exemplu:**  
`./user-groups.py --url https://example.com --token <token> view --name "Echipa Vânzări"`

**Operații pe grupuri:**

- **Creează grup utilizatori:**  
  `./user-groups.py --url <url> --token <token> add --name "NumeGrup" [--note "descriere"] [--accessed-from '<json>'] [--access-to '<json>']`
  
  Exemplu cu control acces:  
  `./user-groups.py --url <url> --token <token> add --name "Inginerie" --accessed-from '[{"type":0,"name":"Manageri"}]' --access-to '[{"type":1,"name":"Servere Dev"}]'`

- **Actualizează grup utilizatori:**  
  `./user-groups.py --url <url> --token <token> update --name "NumeGrup" [--new-name "Nume Nou"] [--note "notă nouă"] [--accessed-from '<json>'] [--access-to '<json>']`

- **Șterge grup utilizatori:**  
  `./user-groups.py --url <url> --token <token> delete --name "NumeGrup"`
  
  Suportă nume separate prin virgulă: `--name "Grup1,Grup2,Grup3"`

**Management utilizatori în grupuri:**

- **Vezi utilizatori în grup:**  
  `./user-groups.py --url <url> --token <token> view-users [--name <group_name>] [--user-name <username>]`
  
  Filtre:
  - `--name`: nume grup (potrivire exactă, opțional)
  - `--user-name`: username (căutare aproximativă, opțional)
  
  Exemplu:  
  `./user-groups.py --url <url> --token <token> view-users --name Default --user-name john`

- **Adaugă utilizatori în grup:**  
  `./user-groups.py --url <url> --token <token> add-users --name "NumeGrup" --users "user1,user2,user3"`

**Parametri control acces:**

- `--accessed-from`: array JSON ce definește cine poate accesa acest grup de utilizatori
  - Type 0 = Grup utilizatori (ex. `[{"type":0,"name":"Admins"}]`)
  - Type 2 = Utilizator (ex. `[{"type":2,"name":"john"}]`)

- `--access-to`: array JSON ce definește la ce poate accesa acest grup de utilizatori
  - Type 0 = Grup utilizatori (ex. `[{"type":0,"name":"Suport"}]`)
  - Type 1 = Grup dispozitive (ex. `[{"type":1,"name":"Servere"}]`)

**Notă:** Folosiți ghilimele simple în jurul array-urilor JSON pentru a evita probleme de parsare shell.

**Cerințe de permisiuni:**
- Comenzile `view/add/update/delete/add-users` necesită **Permisiune Grup Utilizatori**
- Comanda `view-users` necesită **Permisiune Utilizator**

---

#### Gestionarea rolurilor de administrator (`admin-roles.py`)

Tokenul trebuie să aparțină unui administrator complet și să aibă permisiunea **Rol de administrator** de citire sau citire/scriere. Comenzile care identifică numele utilizatorilor sau listează membrii rolului necesită și permisiunea **Utilizator** de citire.

**Vizualizarea rolurilor:**

```bash
# Listează rolurile, filtrate opțional după numele exact sau tip
./admin-roles.py --url <url> --token <token> view [--name <role_name>] [--type global|individual|group]

# Vizualizează un rol după GUID
./admin-roles.py --url <url> --token <token> view --guid <role_guid>
```

**Crearea unui rol:**

```bash
# Rol global
./admin-roles.py --url <url> --token <token> add \
  --name "Support Admin" --type global \
  --permissions "users.view,devices.view,audits.view" --note "Read-only support"

# Rol cu domeniu de aplicare la nivel de grup
./admin-roles.py --url <url> --token <token> add \
  --name "Support Scope" --type group \
  --permissions "users.view,devices.view,devices.enable_disable" \
  --user-groups "Support" --device-groups "Servers" --unassigned
```

Tipul rolului nu poate fi schimbat după creare. `--permissions` acceptă nume de permisiuni, ID-uri zecimale sau ID-uri cu prefixul `0x`, separate prin virgulă; formatele pot fi combinate. De exemplu, `users.view,513,0x0203` este echivalent cu `257,513,515`. Serverul respinge permisiunile care nu sunt valide pentru tipul de rol selectat.

Comanda `view` convertește ID-urile de permisiuni cunoscute înapoi la numele de mai jos. Un ID necunoscut scriptului este păstrat ca număr, astfel încât permisiunile adăugate de o versiune mai nouă a serverului să nu fie ascunse.

| Zonă | Permisiuni | Tipuri de rol valide |
| --- | --- | --- |
| Utilizatori | `users.view` (`257`); `users.create` (`259`); `users.invite` (`260`); `users.delete` (`261`); `users.enable_disable` (`262`); `users.edit_email` (`263`); `users.edit_password` (`264`); `users.edit_note` (`265`); `users.manage_2fa` (`266`); `users.force_logout` (`267`); `users.change_strategy` (`269`); `users.change_control_role` (`270`); `users.edit_display_name` (`271`) | global, group |
| Utilizatori | `users.change_group` (`268`) | global |
| Dispozitive | `devices.view` (`513`) | global, group |
| Dispozitive | `devices.enable_disable` (`515`); `devices.delete` (`516`); `devices.edit_info` (`517`); `devices.change_strategy` (`520`) | global, individual, group |
| Dispozitive | `devices.assign_to_user` (`518`); `devices.change_group` (`519`) | global |
| Grupuri de utilizatori | `user_groups.view` (`769`); `user_groups.edit` (`770`) | global |
| Grupuri de dispozitive | `device_groups.view` (`1025`); `device_groups.edit` (`1026`); `device_groups.change_strategy` (`1027`) | global |
| Audituri | `audits.view` (`1281`); `audits.edit` (`1282`) | global, individual |
| Strategii | `strategies.view` (`1537`); `strategies.edit` (`1538`) | global |
| Clienți personalizați | `custom_clients.view` (`1793`); `custom_clients.edit` (`1794`) | global |
| Roluri de control | `control_roles.view` (`2049`); `control_roles.edit` (`2050`) | global |

**Actualizarea sau ștergerea unui rol:**

```bash
./admin-roles.py --url <url> --token <token> update --name "Support Admin" \
  [--new-name "Helpdesk Admin"] [--note "new note"] [--permissions "users.view,devices.view"] \
  [--user-groups "Support"] [--device-groups "Servers"] [--unassigned|--no-unassigned]

./admin-roles.py --url <url> --token <token> delete --name "Support Admin"
```

Transmiteți o valoare goală pentru a șterge `--note`, `--permissions`, `--user-groups` sau `--device-groups`, de exemplu `--permissions ""`.

**Gestionarea membrilor rolului:**

```bash
./admin-roles.py --url <url> --token <token> view-users --name "Support Admin"
./admin-roles.py --url <url> --token <token> add-users --name "Support Admin" --users "user1,user2"
./admin-roles.py --url <url> --token <token> remove-users --name "Support Admin" --users "user1,user2"
```

Rolurile țintă și utilizatorii pot fi specificați și prin GUID. Numele utilizatorilor și GUID-urile pot fi combinate în `--users`.

---

#### Gestionarea rolurilor de control (`control-roles.py`)

Tokenul necesită permisiunea **Rol de control** de citire sau citire/scriere. Comenzile care identifică numele utilizatorilor sau listează membrii rolului necesită și permisiunea **Utilizator** de citire.

**Vizualizarea rolurilor:**

```bash
./control-roles.py --url <url> --token <token> view [--name <role_name>] [--status enabled|disabled]
./control-roles.py --url <url> --token <token> view --guid <role_guid>
```

**Crearea, actualizarea, ștergerea, activarea sau dezactivarea unui rol:**

```bash
./control-roles.py --url <url> --token <token> add --name "Contractors" [--note "Restricted access"]
./control-roles.py --url <url> --token <token> update --name "Contractors" [--new-name "Vendors"] [--note "new note"]
./control-roles.py --url <url> --token <token> delete --name "Contractors"
./control-roles.py --url <url> --token <token> enable --name "Contractors"
./control-roles.py --url <url> --token <token> disable --name "Contractors"
```

Rolurile noi create de acest script nu includ permisiuni de control. Configurați-le în consola web înainte de a atribui utilizatori. Acest script nu gestionează și nu afișează definițiile permisiunilor de control.

**Gestionarea membrilor rolului:**

```bash
./control-roles.py --url <url> --token <token> view-users --name "Contractors"
./control-roles.py --url <url> --token <token> assign-users --name "Contractors" --users "user1,user2"
./control-roles.py --url <url> --token <token> remove-users --users "user1,user2"
```

Rolurile țintă și utilizatorii pot fi specificați și prin GUID. `remove-users` elimină rolul de control curent al fiecărui utilizator, deci nu acceptă `--name` sau `--guid`. Pentru rolul rezervat `Default`, `view-users` listează numai atribuirile explicite; utilizatorii fără un rol de control atribuit moștenesc, de asemenea, rolul `Default`. Rolul rezervat `Not Logged` nu poate fi atribuit utilizatorilor, iar rolurile rezervate nu pot fi redenumite, nu pot primi o notă și nu pot fi șterse.

---

#### Management grupuri dispozitive (`device-groups.py`)

**Afișează help:**  
`./device-groups.py -h`

**Vezi grupuri dispozitive:**  
`./device-groups.py --url <url> --token <token> view [--name <group_name>]`

**Exemplu:**  
`./device-groups.py --url https://example.com --token <token> view`

**Operații pe grupuri:**

- **Creează grup dispozitive:**  
  `./device-groups.py --url <url> --token <token> add --name "NumeGrup" [--note "descriere"] [--accessed-from '<json>']`
  
  Exemplu:  
  `./device-groups.py --url <url> --token <token> add --name "Producție" --accessed-from '[{"type":0,"name":"Admins"}]'`

- **Actualizează grup dispozitive:**  
  `./device-groups.py --url <url> --token <token> update --name "NumeGrup" [--new-name "Nume Nou"] [--note "notă nouă"] [--accessed-from '<json>']`

- **Șterge grup dispozitive:**  
  `./device-groups.py --url <url> --token <token> delete --name "NumeGrup"`
  
  Suportă nume separate prin virgulă: `--name "Grup1,Grup2,Grup3"`

**Management dispozitive în grupuri:**

- **Vezi dispozitive în grup:**  
  `./device-groups.py --url <url> --token <token> view-devices [filtre]`
  
  Filtre disponibile:
  - `--name`: nume grup dispozitive (potrivire exactă)
  - `--id`: ID dispozitiv (căutare aproximativă)
  - `--device-name`: nume dispozitiv (căutare aproximativă)
  - `--user-name`: username/proprietar (căutare aproximativă)
  - `--device-username`: username conectat pe dispozitiv (căutare aproximativă)
  
  Exemple:  
  ```bash
  # Vezi toate dispozitivele dintr-un grup
  ./device-groups.py --url <url> --token <token> view-devices --name Producție
  
  # Caută după nume dispozitiv
  ./device-groups.py --url <url> --token <token> view-devices --device-name server
  
  # Combină filtre
  ./device-groups.py --url <url> --token <token> view-devices --name Producție --user-name john
  ```

- **Vezi grupuri dispozitive accesibile:**  
  `./device-groups.py --url <url> --token <token> accessible`
  
  Afișează toate grupurile de dispozitive accesibile utilizatorului curent.

- **Adaugă dispozitive în grup:**  
  `./device-groups.py --url <url> --token <token> add-devices --name "NumeGrup" --ids "deviceid1,deviceid2"`

- **Elimină dispozitive din grup:**  
  `./device-groups.py --url <url> --token <token> remove-devices --name "NumeGrup" --ids "deviceid1,deviceid2"`

**Parametru control acces:**

- `--accessed-from`: array JSON ce definește cine poate accesa acest grup de dispozitive
  - Type 0 = Grup utilizatori (ex. `[{"type":0,"name":"Ingineri"}]`)
  - Type 2 = Utilizator (ex. `[{"type":2,"name":"admin"}]`)

**Cerințe permisiuni:**
- Comenzile `view/add/update/delete/add-devices/remove-devices` necesită **Permisiune Grup Dispozitive**
- Comanda `view-devices` necesită **Permisiune Dispozitiv**

---

#### Management dispozitive (`devices.py`)

**Afișează help:**  
`./devices.py -h`

**Vezi dispozitive:**  
`./devices.py --url <url> --token <token> view [--id <device_id>] [--device_name <device_name>] [--user_name <user_name>] [--group_name <group_name>] [--device_group_name <device_group_name>] [--offline_days <days>]`

**Filtre:**  
`--id`: ID dispozitiv  
`--device_name`: nume dispozitiv  
`--user_name`: utilizator atribuit  
`--group_name`: grup utilizatori  
`--device_group_name`: grup dispozitive  
`--offline_days`: zile de când este offline

**Exemplu:**  
`./devices.py --url https://example.com --token <token> view --user_name mike`

**Operații:**  
`view` poate fi înlocuit cu `enable`, `disable`, `delete`, sau `assign`.

**Exemplu (atribuie device):**  
`./devices.py --url https://example.com --token <token> assign --device_name PC01 --assign_to user_name=mike`

---

#### Management agendă (`ab.py`)

**Afișează help:**  
`./ab.py -h`

**Vezi agende partajate:**  
`./ab.py --url <url> --token <token> view-ab [--ab-name <address_book_name>]`

**Obține GUID-ul agendei personale:**  
`./ab.py --url <url> --token <token> get-personal-ab`

**Adaugă o agendă partajată:**  
`./ab.py --url <url> --token <token> add-ab --ab-name <name> [--note <note>] [--password <password>]`

**Actualizează sau șterge o agendă partajată:**  
`./ab.py --url <url> --token <token> update-ab --ab-guid <guid> [--ab-update-name <new_name>] [--note <note>]`  
`./ab.py --url <url> --token <token> delete-ab --ab-guid <guid>`

**Vezi peer-ii dintr-o agendă:**  
`./ab.py --url <url> --token <token> view-peer --ab-guid <guid> [--peer-id <peer_id>] [--alias <alias>]`

**Adaugă/actualizează/șterge un peer:**  
`./ab.py --url <url> --token <token> add-peer --ab-guid <guid> --peer-id <peer_id> [--alias <alias>] [--note <note>] [--tags tag1,tag2]`  
`./ab.py --url <url> --token <token> update-peer --ab-guid <guid> --peer-id <peer_id> [--alias <alias>] [--note <note>] [--tags tag1,tag2]`  
`./ab.py --url <url> --token <token> delete-peer --ab-guid <guid> --peer-id <peer_id>`

**Management tag-uri:**  
`./ab.py --url <url> --token <token> view-tag --ab-guid <guid>`  
`./ab.py --url <url> --token <token> add-tag --ab-guid <guid> --tag-name <name> [--tag-color 0xFF00FF00]`  
`./ab.py --url <url> --token <token> update-tag --ab-guid <guid> --tag-name <name> --tag-color 0xFFFF0000`  
`./ab.py --url <url> --token <token> delete-tag --ab-guid <guid> --tag-name <name>`

**Management reguli de acces:**  
`./ab.py --url <url> --token <token> view-rule --ab-guid <guid>`  
`./ab.py --url <url> --token <token> add-rule --ab-guid <guid> [--rule-type user|group|everyone] [--rule-user <user>] [--rule-group <group>] --rule-permission ro|rw|full`  
`./ab.py --url <url> --token <token> update-rule --rule-guid <rule_guid> --rule-permission rw`  
`./ab.py --url <url> --token <token> delete-rule --rule-guid <rule_guid>`

**Exemplu (adaugă regulă read-only pentru utilizatorul "mike"):**  
`./ab.py --url https://example.com --token <token> add-rule --ab-guid <guid> --rule-user mike --rule-permission ro`

---

#### Gestionarea Strategiilor (`strategies.py`)

**Afișați ajutor:**  
`./strategies.py -h`

**Listați toate strategiile:**  
`./strategies.py --url <url> --token <token> list`

**Vezi o strategie specifică:**  
```bash
# După nume
./strategies.py --url <url> --token <token> view --name "Default"

# După GUID
./strategies.py --url <url> --token <token> view --guid "01983006-fcca-7c12-9a91-b1df483c6073"
```

**Activați sau dezactivați o strategie:**  
```bash
./strategies.py --url <url> --token <token> enable --name "NumeStrategie"
./strategies.py --url <url> --token <token> disable --name "NumeStrategie"
```

**Atribuiți strategia dispozitivelor, utilizatorilor sau grupurilor de dispozitive:**  
```bash
# Atribuiți dispozitivelor (după ID dispozitiv)
./strategies.py --url <url> --token <token> assign --name "Default" --peers "1849118658,1337348840"

# Atribuiți utilizatorilor (după nume utilizator)
./strategies.py --url <url> --token <token> assign --name "Default" --users "admin,user1"

# Atribuiți grupurilor de dispozitive (după nume grup)
./strategies.py --url <url> --token <token> assign --name "Default" --device-groups "device_group1,Production"

# Atribuire mixtă
./strategies.py --url <url> --token <token> assign \
  --name "Default" \
  --peers "1849118658" \
  --users "admin" \
  --device-groups "device_group1"
```

**Anulați atribuirea strategiei:**  
```bash
# Anulați de la dispozitive
./strategies.py --url <url> --token <token> unassign --peers "1849118658,1337348840"

# Anulați de la utilizatori
./strategies.py --url <url> --token <token> unassign --users "admin"

# Anulați de la grupuri de dispozitive
./strategies.py --url <url> --token <token> unassign --device-groups "device_group1"
```

**Note:**
- Scriptul acceptă atât nume cât și GUID-uri pentru utilizatori și grupuri de dispozitive
- ID-urile dispozitivelor sunt convertite automat în GUID-uri
- Toate operațiunile assign/unassign pot lucra cu mai multe ținte simultan

**Cerințe de permisiuni:**
- Comenzile `list/view/enable/disable/assign/unassign` necesită **Permisiune Strategie**
- `--peers` necesită **Permisiune Dispozitiv:r** (pentru căutarea ID la GUID)
- `--users` necesită **Permisiune Utilizator:r** (pentru căutarea nume utilizator la GUID)
- `--device-groups` necesită **Permisiune Grup Dispozitive:r** (pentru căutarea nume grup la GUID)

---


#### Audits (`audits.py`)

**Afișează help:**  
`./audits.py -h`

**Vezi audituri conexiuni:**  
`./audits.py --url <url> --token <token> view-conn [--remote <peer_id>] [--conn-type <type>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Vezi audituri fișiere:**  
`./audits.py --url <url> --token <token> view-file [--remote <peer_id>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Vezi audituri alarme:**  
`./audits.py --url <url> --token <token> view-alarm [--device <device_id>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Vezi audituri consolă:**  
`./audits.py --url <url> --token <token> view-console [--operator <username>] [--page-size <n>] [--current <n>] [--created-at <"YYYY-MM-DD HH:MM:SS">] [--days-ago <n>]`

**Filtre:**  
`--remote`: Peer ID (pentru conexiuni sau audituri fișiere)  
`--conn-type`: 0=Remote Desktop, 1=File Transfer, 2=Port Transfer, 3=View Camera, 4=Terminal  
`--device`: ID dispozitiv (pentru audit alarme)  
`--operator`: username operator (pentru audit consolă)  
`--created-at`: Filtru după timp local, ex. "2025-09-16 14:15:57"  
`--days-ago`: Filtru pentru înregistrări mai noi decât numărul de zile  
`--page-size` / `--current`: Paginare

**Exemplu:**  
`./audits.py --url https://example.com --token <token> view-conn --remote 123456789 --days-ago 7`

##### Închiderea unei conexiuni active

Endpointul `POST /api/audits/disconnect` necesită RustDesk Server Pro 1.8.9 sau o versiune ulterioară. Verifică dacă `./audits.py -h` afișează comanda `disconnect`. Pentru tokenul API al administratorului, setează permisiunea pentru jurnalele de audit (**Audit Log Permission**) la **Read and write** (`audits: rw`).

În rezultatele comenzii `view-conn`, caută conexiunea pe care vrei să o închizi și verifică dacă înregistrarea conține `"running": true`. Transmite valoarea `guid` a înregistrării prin `--audit-guid` (alias `--guid`).

`./audits.py --url <url> --token <token> disconnect --audit-guid <guid>`

Scriptul trimite `{"audit_guid": "<guid>"}` și raportează succesul numai dacă serverul returnează `{"succ": true}`.

## Căutarea unui dispozitiv
1. Mergi la Devices.
2. În câmpul Device Name tastează numele și apasă `Query` sau <kbd>Enter</kbd>.
3. Pentru wildcard adaugă `%` la început, sfârșit sau ambele părți ale termenului de căutare.
