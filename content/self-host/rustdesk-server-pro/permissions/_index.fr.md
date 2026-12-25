---
title: Contrôle d'accès
weight: 16
description: "Définissez quand RustDesk Server Pro exige une connexion au compte et qui peut accéder aux appareils attribués ou non, selon les règles des groupes."
keywords: ["contrôle d’accès RustDesk", "droits d’accès aux appareils", "accès par groupe d’utilisateurs", "autorisations de RustDesk Server Pro", "attribution des appareils"]
---

Le contrôle d’accès détermine qui peut se connecter à un appareil via RustDesk Server Pro. Le serveur vérifie le **compte connecté sur le client qui prend la main** et les **attributions de l’appareil distant**. Attribuer l’appareil de l’opérateur à un utilisateur dans la console web ne connecte pas cet utilisateur au client. Pour autoriser des actions en cours de session, comme le transfert de fichiers, consultez [Rôle de Contrôle](/docs/fr/self-host/rustdesk-server-pro/control-role/).

## Accès selon l’attribution de l’appareil

Un appareil activé peut être **attribué** ou **non attribué**. Pour accéder à un appareil attribué, l’opérateur doit se connecter à son compte sur le client de contrôle. Si l’appareil est attribué à un utilisateur et à un groupe d’appareils, une autorisation par l’une des deux voies suffit.

![L’accès à un appareil attribué peut venir de l’utilisateur désigné, d’une règle interne ou entre groupes d’utilisateurs, ou d’une autorisation du groupe d’appareils accordée à l’opérateur ou à son groupe. Pour un appareil non attribué, les paramètres d’identification s’appliquent.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-access-branches-fr.svg)

## Exiger une identification avant l’accès

1. Connectez-vous à la console web en tant qu’administrateur et ouvrez **Paramètres → Autres**.
2. Activez **L'extrémité de contrôle doit se connecter avant d'accéder**, puis cliquez sur **Soumettre**.
3. Sur l’appareil **depuis lequel vous lancez la connexion**, connectez-vous à votre compte RustDesk dans le client. Si votre session a expiré, identifiez-vous à nouveau avant d’établir une connexion.

![Identification obligatoire sur le client de contrôle et, juste en dessous, option distincte réservant l’accès aux administrateurs](/docs/en/self-host/rustdesk-server-pro/permissions/images/require-login.png)

L’accès à un appareil attribué à un utilisateur ou à un groupe d’appareils exige déjà une identification. Cette option étend l’exigence aux **appareils non attribués**, sans utilisateur ni groupe d’appareils. Les licences qui limitent le nombre de connexions simultanées imposent l’identification et verrouillent l’option en position activée.

Pour les appareils non attribués, choisissez les paramètres selon les personnes qui doivent y accéder.

| Qui peut se connecter à l’appareil ? | Paramètres |
| --- | --- |
| Tout le monde, même sans identification | Laissez les deux options désactivées. Ce choix est possible avec une licence sans limite de connexions simultanées. |
| Tout utilisateur connecté à son compte | Activez **L'extrémité de contrôle doit se connecter avant d'accéder** et laissez **Seul l'administrateur peut accéder aux appareils non attribués** désactivée. |
| Uniquement les administrateurs connectés | Activez **Seul l'administrateur peut accéder aux appareils non attribués**. Cette restriction s’applique quel que soit le réglage de l’identification. |

## Droits d’accès aux appareils

Dans **Appareils**, cliquez sur **Modifier** à côté de l’appareil distant. Renseignez **Utilisateur**, **Groupe** (groupe d’appareils) ou les deux, puis cliquez sur **OK**. Dans l’exemple, *Office-PC-01* est attribué à l’utilisateur *morgan* et au groupe d’appareils *Office PCs*.

![Formulaire d’attribution avec morgan comme utilisateur et Office PCs comme groupe](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-assignment.png)

Un appareil peut avoir un utilisateur et un groupe d’appareils. Pour une attribution par script, utilisez la commande `--assign` du client avec `--user_name` ou `--device_group_name`. Consultez [Attribution via Jeton depuis la Ligne de Commande](/docs/fr/self-host/rustdesk-server-pro/console/#attribution-via-jeton-depuis-la-ligne-de-commande).

| Attribution de l’appareil distant | Personnes autorisées |
| --- | --- |
| Utilisateur seul | L’utilisateur désigné et les personnes autorisées par les règles de son groupe. |
| Groupe d’appareils seul | Les utilisateurs cités dans les règles du groupe d’appareils et les membres des groupes d’utilisateurs qui y figurent. |
| Utilisateur et groupe d’appareils | Toute personne autorisée par l’une ou l’autre attribution. |
| Aucune | Les deux paramètres des appareils non attribués décrits plus haut s’appliquent. |

Un appareil désactivé refuse les connexions. Un utilisateur désactivé ne peut pas établir de connexion et les appareils qui lui sont attribués refusent aussi les connexions, même si une règle de groupe autorise l’accès.

Ces règles s’appliquent à l’ouverture d’une connexion. Pendant une session, **Paramètres → Autres → Autoriser l'inversion des rôles à contourner le contrôle d'accès** permet aux participants d’inverser les rôles même si les règles d’identification ou d’accès bloqueraient la connexion en sens inverse. Cette option est désactivée par défaut. Un appareil désactivé refuse toujours la connexion.

### Conserver l’utilisateur attribué à la connexion et à la déconnexion

Nécessite RustDesk Server Pro 1.8.9 ou une version ultérieure.

Par défaut, lorsqu’un utilisateur se connecte au client RustDesk ou que sa session est renouvelée, le serveur lui attribue l’appareil. Le serveur retire cette attribution à la déconnexion.

Pour conserver l’attribution, ouvrez **Paramètres → Autres** en tant qu’administrateur, activez **Désactiver l’attribution automatique des appareils aux utilisateurs à la connexion et le retrait de cette attribution à la déconnexion** et cliquez sur **Soumettre**.

Quand cette option est activée, *Office-PC-01* reste attribué à *morgan* même si un autre utilisateur se connecte puis se déconnecte. Si aucun utilisateur n’était attribué, le champ reste vide. Les administrateurs peuvent toujours attribuer un utilisateur manuellement ou via `preset-user-name` dans un client personnalisé.

## Accès entre groupes d’utilisateurs

Ouvrez **Groupes → Groupes d'utilisateurs** et cliquez sur **Modifier** à côté du groupe. Les trois réglages s’appliquent aux appareils attribués à des utilisateurs.

- **Autoriser les connexions au sein du groupe** permet aux membres d’accéder aux appareils des autres membres du même groupe. L’option est activée par défaut. Si vous la désactivez, chacun conserve l’accès à ses propres appareils.
- **Autoriser les connexions vers d'autres groupes** désigne les groupes dont les appareils sont accessibles aux membres du groupe en cours de modification.
- **Autoriser les connexions depuis d'autres groupes** désigne les groupes dont les membres peuvent accéder aux appareils des utilisateurs de ce groupe.

Pour que *Support* accède aux appareils attribués aux utilisateurs de *Finance*, modifiez *Support*, ajoutez *Finance* sous **Autoriser les connexions vers d'autres groupes** et enregistrez avec **OK**. Vous pouvez saisir la même règle en modifiant *Finance* et en ajoutant *Support* sous **Autoriser les connexions depuis d'autres groupes**. Une seule saisie suffit. Pour autoriser le sens inverse, ajoutez une seconde règle.

![Le groupe Support autorise les connexions vers Finance, sans groupe sélectionné pour les connexions entrantes.](/docs/en/self-host/rustdesk-server-pro/permissions/images/user-group-access.png)

## Accès aux groupes d’appareils

Un groupe d’appareils permet d’autoriser l’accès à plusieurs appareils à la fois. Dans cet exemple, tous les membres de *Support* et deux utilisateurs désignés individuellement, *alex* et *sam*, doivent accéder à tous les appareils de *Office PCs*.

1. Ouvrez **Groupes → Groupes d'appareils** et cliquez sur **Modifier** à côté de *Office PCs*.
2. Sous **Autoriser les connexions depuis des groupes d'utilisateurs**, sélectionnez *Support*. Sous **Autoriser les connexions depuis des utilisateurs**, sélectionnez *alex* et *sam*, puis cliquez sur **OK**.
3. Dans **Appareils**, vérifiez que le champ **Groupe** indique *Office PCs* pour les appareils concernés.

![Le groupe d’appareils Office PCs autorise le groupe d’utilisateurs Support et les utilisateurs alex et sam.](/docs/en/self-host/rustdesk-server-pro/permissions/images/device-group-access.png)

Dès qu’un appareil rejoint *Office PCs*, il est attribué même si le champ **Utilisateur** est vide. Si un utilisateur lui est aussi attribué, retirer *Support* des règles du groupe d’appareils laisse en vigueur les autorisations accordées par le groupe de cet utilisateur.

{{% notice note %}}
Les groupes d’appareils nécessitent le client RustDesk 1.3.8 ou ultérieur et RustDesk Server Pro 1.5.0 ou ultérieur.
{{% /notice %}}
