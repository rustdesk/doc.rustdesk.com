---
title: Rol de Administrator
weight: 17
description: "Documentație RustDesk pentru Rol de Administrator. Găsiți ghiduri de instalare, configurare, implementare și depanare."
keywords: ["rustdesk admin role", "rustdesk delegated admin", "rustdesk server pro permissions", "rustdesk role management", "rustdesk web console roles"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## Răspuns rapid

Folosește un rol de administrator atunci când mai mulți administratori au nevoie de același set limitat de permisiuni în consola web. Este mai simplu să întreții și să atribui un singur rol decât să modifici fiecare cont separat.

## Puncte cheie

- Grupează permisiunile administrative repetitive într-un singur rol
- Oferă acces complet de administrator doar unde este cu adevărat necesar
- Verifică aria rolului cu un cont de test care nu este owner

<!-- GEO-LOCALIZED-INTRO:END -->

Rolul de Administrator permite administratorilor să delege permisiuni parțiale de gestionare utilizatorilor non-administratori. Puteți defini permisiuni pentru resurse globale (precum strategii, roluri de control și clienți personalizați) precum și pentru utilizatori și dispozitive în diferite domenii.

Odată ce un Rol de Administrator este atribuit unui utilizator, acesta va vedea paginile și meniurile corespunzătoare în consola web conform permisiunilor acordate.

## Administratori vs Roluri de Administrator

- Doar administratorii pot edita Rolurile de Administrator și le pot atribui utilizatorilor.
- Administratorii nu sunt restricționați de Rolurile de Administrator, deși li se pot atribui.
- Utilizatorii non-admin nu pot edita conturile de administrator, chiar cu permisiuni globale de utilizator.

## Tipuri de Rol

Rolurile de Administrator vin în trei tipuri, fiecare cu domeniu și permisiuni diferite.

| Tip | Descriere |
|------|-------------|
| **Global** | Poate gestiona toate resursele întregii echipe |
| **Individual** | Poate gestiona doar propriile dispozitive și jurnale de audit |
| **Domeniu de Grup** | Poate gestiona utilizatori și dispozitive în grupurile specificate |

### Despre Domeniul de Grup

| Permisiuni selectate | Aplicat la |
|-------|-------------|
| **Permisiuni Utilizator** | Se aplică utilizatorilor din grupurile selectate |
| **Permisiuni Dispozitiv** | Se aplică dispozitivelor din: <ul><li>Grupuri de dispozitive selectate</li><li>Dispozitive atribuite utilizatorilor din grupurile selectate</li><li>Dispozitive neatribuite (dacă este activat)</li></ul> |

Puteți selecta doar Permisiuni Utilizator sau doar Permisiuni Dispozitiv într-un rol cu Domeniu de Grup pentru a face permisiunile și domeniul mai clare. De exemplu, selectarea doar a Permisiunilor Utilizator permite gestionarea utilizatorilor fără acces la dispozitive, în timp ce selectarea doar a Permisiunilor Dispozitiv permite gestionarea dispozitivelor prin selectarea grupurilor de utilizatori, grupurilor de dispozitive sau dispozitivelor neatribuite ca domeniu.

## Reguli de Permisiuni

### Orice Permisiune de Editare Include Permisiunea de Vizualizare Corespunzătoare

Orice permisiune de editare include automat permisiunea de vizualizare corespunzătoare.

### Permisiunea de Editare Nu Include Atribuirea

Permisiunile de editare pentru resurse permit doar editarea resurselor, nu includ permisiunea de atribuire a lor.

### Permisiunea de Vizualizare Nu Include Membrii

Permisiunile de vizualizare permit doar vizualizarea resurselor, nu includ permisiunea de vizualizare a membrilor din ele.

{{% notice note %}}
Citirea dispozitivelor pentru agendele de adrese nu este restricționată de Rolurile de Administrator. Tab-ul dispozitivelor accesibile din client este controlat doar de **Setări → Altele → Dezactivare recuperare dispozitive accesibile** în consolă și nu este restricționat nici de Rolurile de Administrator.
{{% /notice %}}

## Operațiuni Consolă

### Crearea unui Rol

1. Navigați la pagina **Roluri de Administrator** și faceți clic pe **Creare**
2. Introduceți un **Nume** pentru rol
3. Selectați un **Tip** (pentru **Domeniu de Grup**, configurați și domeniul)
4. Selectați **Permisiunile** de acordat

![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-name.png)
![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-create-permission.png)

### Atribuirea Rolurilor

Există două moduri de a atribui Roluri de Administrator utilizatorilor:

1. **Pagina Utilizatori** → Faceți clic pe **Editare** la un utilizator → Selectați roluri în câmpul **Roluri de Administrator**
2. **Pagina Roluri de Administrator** → Faceți clic pe **numărul de utilizatori** sau **Atribuire Utilizatori** → Adăugați sau eliminați utilizatori

![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-user-page.png)
![](/docs/en/self-host/rustdesk-server-pro/admin-role/images/admin-role-assign-role-page.png)

{{% notice note %}}
- Un utilizator poate avea mai multe Roluri de Administrator. Permisiunile tuturor rolurilor sunt combinate.
{{% /notice %}}

## Gestionarea mai multor departamente pe un singur server

Într-un mediu multi-tenant, mai multe departamente folosesc aceeași instalare RustDesk Server Pro și fiecare își administrează independent utilizatorii și dispozitivele. În exemplul universității, echipa IT centrală păstrează toate drepturile de administrator și folosește roluri limitate la grupuri pentru a restrânge drepturile administratorilor de chimie și fizică la grupurile de utilizatori și dispozitive ale propriului departament.

### Configurarea accesului pentru fiecare departament

1. În **Grupuri → Grupuri de utilizatori**, creați câte un grup pentru fiecare departament și adăugați personalul acestuia.

   ![Grupuri de utilizatori pentru chimie, fizică, prestatorii externi și echipa IT centrală. Simbolurile X roșii arată că sunt dezactivate conexiunile în cadrul fiecărui grup.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-user-groups.png)

2. În **Grupuri → Grupuri de dispozitive**, grupați dispozitivele care au aceleași reguli de acces. Departamentul de chimie are două grupuri, *Chemistry Teaching Lab* și *Chemistry NMR*, iar cel de fizică are un singur grup, *Physics Optics Lab*.
3. În **Dispozitive**, atribuiți fiecare dispozitiv de laborator grupului corespunzător. Lăsați câmpul **Utilizator** necompletat pentru aceste dispozitive partajate, astfel încât grupul să stabilească cine se poate conecta.
4. Editați fiecare grup de dispozitive și selectați departamentul autorizat în **Permite conexiuni de la grupuri de utilizatori**. Pentru un prestator extern, adăugați contul tehnicianului în **Permite conexiuni de la utilizatori** numai în grupul pentru care asigură mentenanța. În exemplu, `nmr.service` are acces la *Chemistry NMR*, care conține doar consola spectrometrului RMN.

![Regulile permit personalului de la chimie să acceseze ambele laboratoare de chimie, celui de la fizică să acceseze laboratorul de optică, iar contului nmr.service să acceseze doar Chemistry NMR.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-device-access.png)

Aceste liste de control al accesului (ACL) reglementează conexiunile la distanță. Pentru alte moduri de atribuire a dispozitivelor și efectul lor asupra accesului, consultați [Controlul accesului](/docs/ro/self-host/rustdesk-server-pro/permissions/#permisiuni-de-acces-la-dispozitive).

### Delegarea administrării consolei

În **Roluri → Roluri de administrator**, creați pentru fiecare departament două roluri de tip **Domeniu de grup**. Selectați grupurile și permisiunile necesare fiecărui administrator.

| Exemplu de rol | Domeniu | Permisiuni |
| --- | --- | --- |
| Chemistry Device Admin | În **Grupuri de dispozitive**, selectați doar *Chemistry Teaching Lab* și *Chemistry NMR*. | În **Dispozitive**, selectați **Vizualizare**, **Activare/Dezactivare** și **Editare informații**. |
| Chemistry User Admin | În **Grupuri de utilizatori**, selectați doar *Chemistry*. | În **Utilizatori**, selectați **Vizualizare**, **Activare/Dezactivare** și **Editare adresă de e-mail**. |

Pentru fizică, limitați rolul de administrare a dispozitivelor la *Physics Optics Lab* și pe cel de administrare a utilizatorilor la *Physics*.

![Cele patru roluri de administrator cu domeniu de grup indică grupurile de dispozitive sau de utilizatori și permisiunile fiecărui departament.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-admin-scopes.png)

Folosiți **Atribuire utilizatori** pentru a acorda fiecare rol persoanei responsabile. În exemplu, Alex Chen gestionează dispozitivele departamentului de chimie, iar Robin Lee gestionează conturile utilizatorilor din același departament. Contul **University Central IT** păstrează statutul de **Administrator** și poate gestiona întreaga instalare.

![Pagina Utilizatori arată administratorul IT central, persoanele cărora li s-au atribuit cele patru roluri și contul de mentenanță RMN fără rol de administrator.](/docs/en/self-host/rustdesk-server-pro/admin-role/images/department-role-assignments.png)

## Referință Permisiuni

### Permisiuni Globale

| Permisiune | Descriere |
|------------|-------------|
| Users-View | Citire informații utilizatori. |
| Users-Create | Creare utilizatori. |
| Users-Invite | Invitare utilizatori. |
| Users-Delete | Ștergere utilizatori. |
| Users-Enable/Disable | Activare/dezactivare utilizatori. |
| Users-Edit Email | Modificare email utilizatori. |
| Users-Edit Password | Modificare parolă utilizatori. |
| Users-Edit Note | Modificare note utilizatori. |
| Users-Manage 2FA | Gestionare 2FA utilizatori. |
| Users-Force Logout | Forțare deconectare utilizatori. |
| Users-Update Group | Modificare grup utilizatori. |
| Users-Update Strategy | Modificare strategie utilizatori. |
| Users-Update Control Role | Modificare rol de control utilizatori. |
| Devices-View | Citire informații dispozitive. |
| Devices-Enable/Disable | Activare/dezactivare dispozitive. |
| Devices-Delete | Ștergere dispozitive. |
| Devices-Edit Info | Editare informații dispozitive. |
| Devices-Assign to User | Atribuire dispozitive utilizatorilor. |
| Devices-Update Group | Modificare grup dispozitive. |
| Devices-Update Strategy | Modificare strategie dispozitive. |
| User Groups-View | Citire grupuri utilizatori. |
| User Groups-Edit | Creare, editare și ștergere grupuri utilizatori. |
| Device Groups-View | Citire grupuri dispozitive. |
| Device Groups-Edit | Creare, editare și ștergere grupuri dispozitive. |
| Device Groups-Update Strategy | Modificare strategie grupuri dispozitive. |
| Audit Logs-View | Citire jurnale. |
| Audit Logs-Edit | Deconectare conexiuni active. |
| Strategies-View | Citire strategii. |
| Strategies-Edit | Creare, editare și ștergere strategii. |
| Control Roles-View | Citire roluri de control. |
| Control Roles-Edit | Creare, editare și ștergere roluri de control. |
| Custom Clients-View | Citire clienți personalizați. |
| Custom Clients-Edit | Creare, editare și ștergere clienți personalizați. |

### Permisiuni Individuale

| Permisiune | Descriere |
|------------|-------------|
| Devices-View | Citire propriile dispozitive. |
| Devices-Enable/Disable | Activare/dezactivare propriile dispozitive. |
| Devices-Delete | Ștergere propriile dispozitive. |
| Devices-Edit Info | Editare informații propriile dispozitive. |
| Devices-Update Strategy | Modificare strategie propriile dispozitive. |
| Audit Logs-View | Citire propriile jurnale. |
| Audit Logs-Edit | Deconectare propriile conexiuni. |

### Permisiuni Domeniu de Grup

| Permisiune | Descriere |
|------------|-------------|
| Users-View | Citire utilizatori din grupurile selectate. |
| Users-Create | Creare utilizatori în grupurile selectate. |
| Users-Invite | Invitare utilizatori în grupurile selectate. |
| Users-Delete | Ștergere utilizatori din grupurile selectate. |
| Users-Enable/Disable | Activare/dezactivare utilizatori din grupurile selectate. |
| Users-Edit Email | Modificare email utilizatori din grupurile selectate. |
| Users-Edit Password | Modificare parolă utilizatori din grupurile selectate. |
| Users-Edit Note | Modificare note utilizatori din grupurile selectate. |
| Users-Manage 2FA | Gestionare 2FA utilizatori din grupurile selectate. |
| Users-Force Logout | Forțare deconectare utilizatori din grupurile selectate. |
| Users-Update Strategy | Modificare strategie utilizatori din grupurile selectate. |
| Users-Update Control Role | Modificare rol de control utilizatori din grupurile selectate. |
| Devices-View | Citire dispozitive gestionate de rol. |
| Devices-Enable/Disable | Activare/dezactivare dispozitive gestionate de rol. |
| Devices-Delete | Ștergere dispozitive gestionate de rol. |
| Devices-Edit Info | Editare informații dispozitive gestionate de rol. |
| Devices-Update Strategy | Modificare strategie dispozitive gestionate de rol. |
