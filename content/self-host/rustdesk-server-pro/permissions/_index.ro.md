---
title: Controlul accesului
weight: 16
description: "Configurează în RustDesk Server Pro autentificarea și accesul la dispozitivele atribuite sau neatribuite folosind regulile grupurilor de utilizatori și de dispozitive."
keywords: ["controlul accesului în RustDesk", "permisiuni pentru dispozitive", "acces prin grupuri de utilizatori", "permisiuni RustDesk Server Pro", "atribuirea dispozitivelor"]
---

Controlul accesului stabilește cine se poate conecta la un dispozitiv prin RustDesk Server Pro. Serverul verifică **identitatea utilizatorului autentificat în clientul de control** și **atribuirile dispozitivului la distanță**. Atribuirea dispozitivului de control unui utilizator în consola web nu îl autentifică pe operator în client. Pentru a configura acțiuni în timpul unei sesiuni, cum ar fi transferul de fișiere, consultă [Rol de Control](/docs/ro/self-host/rustdesk-server-pro/control-role/).

## Accesul în funcție de atribuirea dispozitivului

Un dispozitiv activat poate fi **atribuit** sau **neatribuit**. Pentru a accesa un dispozitiv atribuit, operatorul se autentifică în clientul de control. Dacă dispozitivul este atribuit atât unui utilizator, cât și unui grup de dispozitive, este suficient ca una dintre cele două atribuiri să acorde acces.

![Accesul la un dispozitiv atribuit poate proveni din atribuirea către utilizator, dintr-o regulă în cadrul unui grup sau între grupuri de utilizatori ori dintr-o permisiune acordată de grupul de dispozitive operatorului sau grupului său. Pentru dispozitivele neatribuite se aplică setările de autentificare.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches-ro.svg)

## Solicitarea autentificării înainte de acces

1. Autentifică-te în consola web ca administrator și deschide **Setări → Altele**.
2. Activează **Autentificare obligatorie pe clientul de control înainte de acces** (Login is required on the control end before access) și apasă **Trimite**.
3. Pe dispozitivul **de pe care inițiezi conexiunea**, autentifică-te în client folosind contul tău RustDesk. Dacă sesiunea a expirat, autentifică-te din nou înainte de a iniția altă conexiune.

![Autentificarea este obligatorie pe clientul de control. Dedesubt se află opțiunea separată pentru accesul exclusiv al administratorilor.](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

Accesul la un dispozitiv atribuit unui utilizator sau unui grup de dispozitive necesită deja autentificare. Opțiunea extinde cerința la **dispozitivele neatribuite**, care nu au utilizator și nici grup de dispozitive. Licențele cu un număr limitat de conexiuni simultane impun întotdeauna autentificarea și mențin opțiunea activată, fără posibilitatea de a o dezactiva.

Alege setările în funcție de cine trebuie să aibă acces la dispozitivele neatribuite.

| Cine se poate conecta | Setări |
| --- | --- |
| Oricine, inclusiv fără autentificare | Lasă ambele opțiuni dezactivate. Această variantă este disponibilă pentru licențele fără limită de conexiuni simultane. |
| Orice utilizator autentificat | Activează **Autentificare obligatorie pe clientul de control înainte de acces** și lasă **Doar administratorii pot accesa dispozitivele neatribuite** (Only admin can access unassigned devices) dezactivată. |
| Doar administratorii autentificați | Activează **Doar administratorii pot accesa dispozitivele neatribuite**. Restricția se aplică indiferent de setarea autentificării. |

## Permisiuni de acces la dispozitive

În **Dispozitive**, apasă **Editare** lângă dispozitivul la distanță. Completează câmpul **Utilizator**, câmpul **Grup** (grup de dispozitive) sau ambele și apasă **OK**. În exemplu, *Office-PC-01* este atribuit utilizatorului *morgan* și grupului de dispozitive *Office PCs*.

![Formularul de atribuire cu utilizatorul morgan și grupul Office PCs](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

Un dispozitiv poate avea un singur utilizator și un singur grup de dispozitive. Pentru atribuirea prin script, folosește comanda `--assign` a clientului cu `--user_name` sau `--device_group_name`. Consultă [Atribuire via token din linia de comandă](/docs/ro/self-host/rustdesk-server-pro/console/#atribuire-via-token-din-linia-de-comandă).

| Atribuirea dispozitivului la distanță | Cine se poate conecta |
| --- | --- |
| Doar utilizator | Utilizatorul desemnat și persoanele autorizate prin regulile grupului său de utilizatori. |
| Doar grup de dispozitive | Utilizatorii enumerați în regulile de acces ale grupului de dispozitive și membrii grupurilor de utilizatori enumerate acolo. |
| Utilizator și grup de dispozitive | Oricine primește acces prin cel puțin una dintre atribuiri. |
| Nicio atribuire | Se aplică cele două setări de mai sus pentru dispozitivele neatribuite. |

Un dispozitiv dezactivat respinge conexiunile. Un utilizator cu contul dezactivat nu poate iniția conexiuni, iar dispozitivele atribuite lui resping la rândul lor conexiunile, chiar dacă o regulă de grup ar permite accesul.

Aceste reguli se aplică la inițierea unei conexiuni. În timpul unei sesiuni, **Setări → Altele → Permite ocolirea controlului accesului la inversarea rolurilor** le permite participanților să inverseze rolurile chiar dacă regulile de autentificare sau de acces ar bloca o conexiune în sens invers. Opțiunea este dezactivată implicit. Un dispozitiv dezactivat respinge în continuare conexiunea.

### Păstrarea utilizatorului atribuit la autentificare și deconectare

Necesită RustDesk Server Pro 1.8.9 sau o versiune ulterioară.

În mod implicit, când un utilizator se autentifică în clientul RustDesk sau când sesiunea se reînnoiește, serverul îi atribuie dispozitivul. La deconectare, serverul anulează atribuirea.

Pentru a păstra utilizatorul atribuit, deschide **Setări → Altele** ca administrator, activează **Dezactivează atribuirea automată a dispozitivelor la autentificare și anularea atribuirii la deconectare** (Disable automatic device assignment to users on login and unassignment on logout) și apasă **Trimite**.

Dacă activezi opțiunea, *Office-PC-01* rămâne atribuit utilizatorului *morgan*, chiar dacă alt utilizator se autentifică și apoi se deconectează. Dacă dispozitivul nu avea un utilizator atribuit, câmpul rămâne gol. Administratorii pot atribui în continuare utilizatori manual sau prin `preset-user-name` într-un client personalizat.

## Accesul între grupuri de utilizatori

Deschide **Grupuri → Grupuri de utilizatori** și apasă **Editare** lângă grupul dorit. Cele trei setări se aplică dispozitivelor atribuite utilizatorilor.

- **Permite conexiuni în cadrul grupului** (Allow connections within group) permite membrilor să se conecteze la dispozitivele atribuite altor membri ai aceluiași grup. Opțiunea este activată implicit. După dezactivare, utilizatorii își păstrează accesul la propriile dispozitive.
- **Permite conexiuni către alte grupuri** (Allow connections to other groups) stabilește grupurile la ale căror dispozitive se pot conecta membrii grupului editat.
- **Permite conexiuni din alte grupuri** (Allow connections from other groups) stabilește grupurile ai căror membri se pot conecta la dispozitivele atribuite utilizatorilor din grupul editat.

Pentru a permite grupului *Support* să acceseze dispozitivele utilizatorilor din *Finance*, editează *Support*, adaugă *Finance* în **Permite conexiuni către alte grupuri** și salvează cu **OK**. Poți defini aceeași regulă editând *Finance* și adăugând *Support* în **Permite conexiuni din alte grupuri**. Este suficient să o introduci o singură dată. Pentru acces în sens invers, adaugă o a doua regulă.

![Grupul Support permite conexiuni către Finance, fără grupuri selectate pentru conexiuni primite.](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## Accesul la grupuri de dispozitive

Un grup de dispozitive permite acordarea accesului la mai multe dispozitive simultan. În exemplu, toți membrii grupului de utilizatori *Support* și doi utilizatori individuali, *alex* și *sam*, au nevoie de acces la toate dispozitivele din *Office PCs*.

1. Deschide **Grupuri → Grupuri de dispozitive** și apasă **Editare** lângă *Office PCs*.
2. În **Permite conexiuni de la grupuri de utilizatori** (Allow connections from user groups) selectează *Support*. În **Permite conexiuni de la utilizatori** (Allow connections from users) selectează atât *alex*, cât și *sam*, apoi apasă **OK**.
3. În **Dispozitive** verifică dacă dispozitivele vizate au *Office PCs* în câmpul **Grup**.

![Grupul de dispozitive Office PCs acordă acces grupului de utilizatori Support și utilizatorilor alex și sam.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

Adăugarea unui dispozitiv în *Office PCs* îl face dispozitiv atribuit chiar dacă nu ai completat câmpul **Utilizator**. Dacă are și un utilizator atribuit, eliminarea grupului *Support* din regulile grupului de dispozitive păstrează accesul acordat prin grupul acelui utilizator.

{{% notice note %}}
Grupurile de dispozitive necesită clientul RustDesk 1.3.8 sau mai recent și RustDesk Server Pro 1.5.0 sau mai recent.
{{% /notice %}}
