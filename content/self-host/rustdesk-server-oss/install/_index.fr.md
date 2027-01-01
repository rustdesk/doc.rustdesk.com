---
title: Installation
weight: 1
description: "Documentation RustDesk sur Installation. Consultez les guides d'installation, de configuration, de déploiement et de dépannage."
keywords: ["rustdesk server install", "install rustdesk server oss", "rustdesk docker install", "rustdesk server firewall ports", "rustdesk hbbs hbbr install", "rustdesk self-host install"]
---

<!-- GEO-LOCALIZED-INTRO:START -->

## Réponse rapide

Pour la plupart des nouveaux déploiements RustDesk Server OSS, Docker est la voie la plus rapide. N’utilisez une installation Linux native que si vous voulez explicitement des services système ou une configuration d’hôte gérée à la main.

## Points clés

- Les clients ont besoin de la valeur `ID Server`
- Les clients ont besoin de la `Key` publique du serveur
- Un `API Server` n’est nécessaire que si vous utilisez des fonctions Pro

<!-- GEO-LOCALIZED-INTRO:END -->

## Tutoriels vidéo
Il existe de nombreux tutoriels vidéo sur YouTube, https://github.com/rustdesk/rustdesk/wiki/FAQ#video-tutorials.

## Exigences du serveur
Les exigences matérielles sont très faibles ; la configuration minimale d'un serveur cloud de base est suffisante, et les exigences en CPU et mémoire sont minimales. Vous pouvez également utiliser un Raspberry Pi ou quelque chose de similaire. Concernant la taille du réseau, si la connexion directe par perçage TCP échoue, le trafic de relais sera consommé. Le trafic d'une connexion relais se situe entre 30 K/s et 3 M/s (écran 1920x1080) selon les paramètres de résolution et de mise à jour de l'écran. S'il s'agit uniquement d'une demande de travail de bureau, le trafic est d'environ 100 K/s.

## Pare-feu
Si vous avez UFW installé, utilisez les commandes suivantes pour configurer le pare-feu :
```
ufw allow 21115:21117/tcp
ufw allow 21116/udp
sudo ufw enable
```

{{% notice warning %}}
Lorsque WebSocket est activé (les ports `21118`/`21119` sont ouverts pour le [client web](https://rustdesk.com/web/)), `hbbs`/`hbbr` font confiance aux en-têtes `X-Real-IP` / `X-Forwarded-For` des connexions WebSocket entrantes pour déterminer l'adresse IP réelle du client, afin que celle-ci soit conservée lorsque le trafic WebSocket passe par un reverse proxy ([WSS](/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms)). Dans la version 1.1.16 et les versions antérieures, ces en-têtes ne sont pas validés : quiconque peut atteindre directement `21118`/`21119` peut usurper une adresse IP arbitraire avec des en-têtes falsifiés, contourner la limitation de débit et le blocage basés sur l'IP, et falsifier les adresses IP enregistrées dans les journaux.

Depuis la version 1.1.17, les en-têtes ne sont acceptés que s'ils proviennent de proxys de confiance : par défaut, les adresses de bouclage, privées, de lien local et `100.64.0.0/10`. Si votre reverse proxy se connecte depuis une adresse IP publique, ajoutez cette adresse à `TRUSTED_PROXY_CIDRS` pour `hbbs` et `hbbr`, par exemple `TRUSTED_PROXY_CIDRS=local,203.0.113.7` ; sinon, tous les clients passant par lui apparaissent avec l'adresse IP du proxy. S'il ne définit que `X-Forwarded-For` (cas par défaut de Caddy et d'Apache), définissez `IP_HEADER=X-Forwarded-For`. Voir les [variables d'environnement](https://github.com/rustdesk/rustdesk-server/blob/master/docs/environment-variables.md).

Si vous utilisez le client web, n'exposez les ports WebSocket qu'à travers un reverse proxy qui définit lui-même `X-Real-IP`, et restreignez `21118`/`21119` avec des règles de pare-feu afin que seul le reverse proxy puisse s'y connecter. Si vous n'utilisez pas le client web, laissez les ports `21118` et `21119` fermés.
{{% /notice %}}

## Installation
### Méthode 1 : Docker (Recommandé)

```
bash <(wget -qO- https://get.docker.com)
wget rustdesk.com/oss.yml -O compose.yml
sudo docker compose up -d
```

Pour plus de détails, veuillez consulter [Docker](/docs/en/self-host/rustdesk-server-oss/docker/).

### Méthode 2 : Installer votre propre serveur en tant que service systemd à l'aide d'un script d'installation simple
Le script est hébergé sur [Techahold](https://github.com/techahold/rustdeskinstall) et pris en charge sur notre [Discord](https://discord.com/invite/nDceKgxnkV).

Actuellement, le script téléchargera et configurera les serveurs de relais et de signal (hbbr et hbbs), générera des configurations et les hébergera sur une page Web protégée par mot de passe pour un déploiement simple sur les clients.

Exécutez les commandes suivantes :
```
wget https://raw.githubusercontent.com/techahold/rustdeskinstall/master/install.sh
chmod +x install.sh
./install.sh
```

Il y a aussi un script de mise à jour sur le dépôt de [Techahold](https://github.com/techahold/rustdeskinstall).

À partir de là, notez l'IP/DNS et la clé affichés à la fin de l'installation et insérez-les dans les champs `Serveur ID` et `Clé` de Paramètres > Réseau > Serveur ID/Relais du client, respectivement, en laissant les autres champs vides (voir note ci-dessous).

### Méthode 3 : Installer votre propre serveur en tant que service systemd en utilisant un fichier deb pour les distributions debian

Veuillez [télécharger](https://github.com/rustdesk/rustdesk-server/releases/latest) les fichiers deb vous-même et les installer avec `apt-get -f install <filename>.deb` ou `dpkg -i <filename>.deb`.

## Configurer le client
Veuillez consulter [ceci](/docs/en/self-host/client-configuration/#2-manual-config).
