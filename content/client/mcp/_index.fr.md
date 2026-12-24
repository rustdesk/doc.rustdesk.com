---
title: Serveur MCP
description: "Laissez un agent IA comme Claude ou Codex contrôler des ordinateurs distants via RustDesk : activez le serveur MCP intégré, ajoutez-le à votre client MCP et découvrez l'approbation et la reprise."
keywords: ["rustdesk mcp", "rustdesk mcp server", "rustdesk ai agent", "rustdesk claude", "rustdesk codex", "model context protocol remote desktop", "ai remote desktop control"]
weight: 5
---

RustDesk intègre un serveur [MCP](https://modelcontextprotocol.io). Grâce à lui, un agent IA comme Claude ou Codex peut voir et utiliser un ordinateur distant à travers votre client RustDesk, une fois que vous avez approuvé chaque connexion.

{{% notice note %}}
Le serveur MCP fait partie du client de bureau pour Windows, macOS et Linux à partir de la version `1.5.6`. Il est désactivé par défaut. L'ordinateur distant n'a besoin que d'un client RustDesk ordinaire, sans configuration supplémentaire.
{{% /notice %}}

## Configuration

### 1. Activer le serveur

Ouvrez Paramètres → Général et cochez **Enable MCP server**. La carte affiche l'entrée destinée à votre client MCP, avec un bouton de copie.

![](/docs/en/client/mcp/images/settings.png)

### 2. Ajouter RustDesk à votre client MCP

Utilisez la commande affichée sur la carte, car le chemin dépend de l'emplacement d'installation de RustDesk.

**Claude Desktop et la plupart des autres clients** utilisent l'entrée JSON de la carte :

```json
{
  "mcpServers": {
    "rustdesk": {
      "command": "/Applications/RustDesk.app/Contents/MacOS/RustDesk",
      "args": ["--mcp"]
    }
  }
}
```

**Claude Code :**

```sh
claude mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

**Codex :**

```sh
codex mcp add rustdesk -- /Applications/RustDesk.app/Contents/MacOS/RustDesk --mcp
```

### 3. Démarrer RustDesk en premier

RustDesk doit être en cours d'exécution, serveur activé, avant le démarrage du client MCP. Demandez ensuite à l'agent, par exemple : *Connecte-toi à 123456789 et vérifie si la sauvegarde est terminée.*

## Approuver une connexion

RustDesk vous demande votre accord avant qu'un agent n'ouvre une connexion. La boîte de dialogue indique l'ID visé et expire au bout de 60 secondes.

![](/docs/en/client/mcp/images/request.png)

Si l'ordinateur distant demande un mot de passe ou un code à deux facteurs, saisissez-le dans la fenêtre RustDesk. L'agent ne le voit jamais.

Un agent peut aussi demander le contrôle d'une session que vous avez ouverte vous-même. Cela nécessite également votre approbation.

## Reprendre le contrôle

Pendant que l'agent a le contrôle, vos propres saisies au clavier et à la souris dans cette session sont retenues et un bandeau s'affiche. Cliquez sur **Take over** pour arrêter l'agent et utiliser la session vous-même.

![](/docs/en/client/mcp/images/banner.png)

Fermer le client MCP ne rend pas le contrôle. Cliquez sur Take over ou désactivez le serveur.

## Ce que l'agent peut faire

| Outil | Usage |
| --- | --- |
| `connect`, `disconnect` | Ouvrir ou fermer une session par ID RustDesk |
| `list_sessions`, `get_session` | Voir les sessions qu'un agent a ouvertes ou qui lui ont été confiées |
| `request_control`, `release_control` | Demander le contrôle ou le rendre |
| `screenshot` | Voir l'écran distant (RustDesk distant `1.4.0` ou ultérieur) |
| `mouse`, `scroll` | Déplacer, cliquer, glisser et faire défiler |
| `type_text`, `paste_text`, `press_key` | Saisir du texte et appuyer sur des touches |
| `remote_action` | Envoyer Ctrl+Alt+Suppr ou verrouiller l'écran |

Les captures d'écran et les saisies ne fonctionnent que lorsque l'agent a le contrôle. Il ne voit ni vos autres sessions, ni vos appareils récents ou enregistrés.

## Sécurité

- Aucun port réseau n'est ouvert. Le client MCP lance `rustdesk --mcp`, qui communique avec votre RustDesk en cours d'exécution par un canal local de votre compte utilisateur.
- Tout programme que vous exécutez peut lancer `rustdesk --mcp` : lisez donc chaque demande avant de l'approuver.
- L'agent se connecte uniquement par ID RustDesk, via un serveur doté d'une clé, afin que l'ordinateur distant soit vérifié et la connexion chiffrée de bout en bout. Les connexions IP directes et les serveurs auto-hébergés sans clé sont refusés.
- Ce qui s'affiche sur l'écran distant est transmis au service d'IA utilisé par votre client. Fermez ce qu'il ne doit pas voir.
- La synchronisation du presse-papiers entre les deux ordinateurs se poursuit pendant que l'agent a le contrôle.
- Tous les clients MCP que vous exécutez communiquent avec le même RustDesk : ils partagent donc ses sessions et le contrôle que vous avez accordé.

## Dépannage

| Problème | Que faire |
| --- | --- |
| "RustDesk is not running, or its MCP server is turned off" | Démarrez RustDesk, activez le serveur, puis redémarrez le serveur dans votre client MCP |
| La session est signalée comme `unverified` | Utilisez l'ID RustDesk plutôt qu'une adresse IP et indiquez la clé de votre serveur auto-hébergé |
| L'agent refuse un ordinateur configuré avec une connexion automatique au système | Connectez-vous vous-même, puis laissez l'agent demander le contrôle |
| L'agent ne peut ni saisir ni cliquer | Désactivez **Mode vue** et autorisez le clavier et la souris sur l'ordinateur distant |
| Le texte n'apparaît pas dans l'application distante | Demandez à l'agent d'utiliser `type_text` au lieu de `paste_text`, ou l'inverse |
| Sous Windows, un client MCP exécuté en tant qu'administrateur ne peut pas joindre RustDesk | Exécutez le client MCP sans droits d'administrateur |
| L'agent ne peut pas capturer un autre moniteur | Sélectionnez ce moniteur dans la fenêtre de la session |

L'exécutable portable Windows, AppImage et Flatpak ne peuvent pas servir de commande. Installez RustDesk avec le programme d'installation `.exe` ou `.msi`, ou avec le paquet Linux natif.
