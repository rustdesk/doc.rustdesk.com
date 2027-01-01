---
title: Mac
weight: 3
description: "Documentație RustDesk pentru Mac. Găsiți ghiduri de instalare, configurare, implementare și depanare."
keywords: ["rustdesk mac", "rustdesk macos", "rustdesk mac install", "rustdesk screen recording permission", "rustdesk accessibility permission", "rustdesk mac remote control"]
---

## De ce are nevoie RustDesk pe macOS?

Pe macOS nu este suficient doar să instalezi aplicația. Ca să controlezi corect un alt Mac, de obicei trebuie să muți RustDesk în `Applications`, să permiți rularea lui și să acorzi permisiunile `Accessibility`, `Screen Recording` și, în unele cazuri, `Input Monitoring`.

## Răspunsuri rapide pentru macOS

- Instalează RustDesk din `.dmg` în `Applications`.
- Dacă Gatekeeper blochează aplicația, autorizeaz-o în setările de securitate macOS.
- Acordă `Accessibility` (numită „Evitare protecție sistem și aplicații” pe macOS 27.3 și versiunile ulterioare) și `Screen Recording` („Înregistrare ecran și audio sistem” pe macOS 15 și versiunile ulterioare) pentru control de la distanță.
- Dacă tastatura sau mouse-ul încă nu funcționează, acordă și `Input Monitoring`.
- Dacă resetarea permisiunilor nu ajută, repornește Mac-ul.

## Ce permisiuni macOS sunt importante?

| Permisiune | Rol |
| --- | --- |
| Accessibility | Permite RustDesk să controleze tastatura și mouse-ul. Se numește „Control al dispozitivului și acces la date” pe macOS 27.0-27.2 și a fost înlocuită de „Evitare protecție sistem și aplicații” pe macOS 27.3 și versiunile ulterioare |
| Screen Recording | Permite RustDesk să captureze ecranul local. Se numește „Înregistrare ecran și audio sistem” pe macOS 15 și versiunile ulterioare |
| Input Monitoring | Necesară pe versiunile noi de macOS când capturarea intrărilor locale încă eșuează |

## Instalare

Deschideți fișierul .dmg și trageți `RustDesk` în `Applications` după cum se arată mai jos.

![](/docs/en/client/mac/images/dmg.png)

Asigurați-vă că ați închis toate instanțele RustDesk care rulează. De asemenea, închideți serviciul RustDesk care apare în bara de sistem (tray).

![](/docs/en/client/mac/images/tray.png)

## Permiteți rularea RustDesk

| Deblocați pentru a modifica | Faceți clic pe `App Store and identified developers` |
| --- | --- |
| ![](/docs/en/client/mac/images/allow2.png) | ![](/docs/en/client/mac/images/allow.png) |

## Activarea permisiunilor

### macOS 27.3 și versiunile ulterioare

Pe macOS 27.3, permisiunea `Accessibility` (Accesibilitate) a fost împărțită, iar aplicațiile obișnuite nu mai pot fi adăugate acolo. Acordați în schimb aplicației RustDesk permisiunea de control astfel:

1. Deschideți Configurări sistem -> Intimitate și securitate -> Evitare protecție sistem și aplicații (`System & App Protection Override`).
2. Faceți clic pe + și selectați RustDesk.
3. Când sunteți întrebat ce aplicații poate controla RustDesk, alegeți „Ocoliți protecțiile sistemului” (`Override System Protections`) și confirmați solicitările (Permiteți).
4. Activați „Înregistrare ecran și audio sistem” pentru aplicația RustDesk.
5. Închideți RustDesk și porniți-l din nou.

„Monitorizare intrare” (`Input Monitoring`) este necesară doar dacă tastatura sau mouse-ul tot nu pot fi controlate.
### macOS 27.2 și versiunile anterioare


Pe macOS 27.0-27.2, aceeași setare se numește „Control al dispozitivului și acces la date”; pe macOS 26 și versiunile anterioare este `Accessibility` (Accesibilitate), așa cum este descris mai jos.

{{% notice note %}}
Din cauza unei schimbări în politica de securitate a macOS, API-ul nostru care capturează input-ul local nu mai funcționează implicit. Trebuie să activați permisiunea „Input Monitoring” (Monitorizare intrare) pe Mac-ul local.
Vă rugăm să urmați această discuție: [https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923](https://github.com/rustdesk/rustdesk/issues/974#issuecomment-1185644923).

În versiunea 1.2.4 puteți încerca `Input source 2`, vizibil făcând clic pe pictograma tastaturii din bara de instrumente.
{{% /notice %}}

Pentru a captura ecranul, trebuie să acordați RustDesk permisiunile **Accessibility** și **Screen Recording**. RustDesk vă va ghida către fereastra de setări.

| Fereastra RustDesk | Fereastra de setări |
| --- | --- |
| ![](/docs/en/client/mac/images/acc.png) | ![](/docs/en/client/mac/images/acc3.png?v2) |

Dacă ați activat permisiunile în fereastra de setări, dar RustDesk încă afișează avertismente, eliminați `RustDesk` din fereastra de setări folosind butonul `-`, apoi apăsați `+` și selectați `RustDesk` din `Applications`.

{{% notice note %}}
[https://github.com/rustdesk/rustdesk/issues/3261](https://github.com/rustdesk/rustdesk/issues/3261) <br>
Alte încercări neajutorătoare: <br>
`tccutil reset ScreenCapture com.carriez.RustDesk` <br>
`tccutil reset Accessibility com.carriez.RustDesk` <br>
Este posibil să fie necesară repornirea sistemului.
{{% /notice %}}

| Butonul `-` și `+` | Selectați `RustDesk` |
| --- | --- |
| ![](/docs/en/client/mac/images/acc2.png) | ![](/docs/en/client/mac/images/add.png?v2) |

Vă rugăm să repetați pașii de mai sus și pentru permisiunea **Screen Recording**.

![](/docs/en/client/mac/images/screen.png?v2)
