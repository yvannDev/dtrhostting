# Guide pratique : héberger une application web sur DTR Hosting

![Déploiement sur VPS](images/architecture-deploiement.svg)

Guide communautaire en français pour comprendre les offres DTR Hosting et déployer une application web sur un VPS Linux avec Docker Compose, Nginx, PostgreSQL et HTTPS.

> **Important :** ce dépôt est un tutoriel indépendant, non affilié à DTR Hosting. Les interfaces, prix, caractéristiques et procédures du fournisseur peuvent évoluer. Vérifiez toujours les informations dans votre espace client et auprès du support avant de commander.

## À qui s'adresse ce guide ?

Aux développeurs qui souhaitent mettre en ligne une application composée par exemple de :
- Frontend React, Vite ou Next.js ;
- API Node.js / Express ;
- PostgreSQL ;
- Docker et Docker Compose ;
- Nginx comme reverse proxy ;
- nom de domaine et certificat TLS.

Le parcours principal porte sur un **VPS Linux**. Un hébergement mutualisé/cPanel ou une offre Node.js managée ne donne pas nécessairement le même niveau d'accès système.

## Sommaire

| Document | Contenu |
|---|---|
| [01 — Comprendre DTR Hosting](docs/01-comprendre-dtrhosting.md) | Services, VPS ou mutualisé, choix d'une offre |
| [02 — Créer son compte et commander](docs/02-compte-et-commande.md) | Espace client, commande, informations à récupérer |
| [03 — Préparer le VPS](docs/03-preparer-le-vps.md) | SSH, mises à jour, utilisateur, pare-feu, Docker |
| [04 — Déployer l'application](docs/04-deployer-application.md) | Structure du projet, variables, Compose, lancement |
| [05 — Domaine, Nginx et HTTPS](docs/05-domaine-nginx-https.md) | DNS, reverse proxy, certificat Let's Encrypt |
| [06 — Sécurité, sauvegardes et dépannage](docs/06-securite-maintenance.md) | Sécurisation, sauvegardes, mises à jour, diagnostic |

## Architecture utilisée

![Architecture technique](images/architecture-deploiement.svg)

Le navigateur contacte Nginx sur les ports publics 80/443. Nginx transmet les requêtes au frontend ou à l'API. L'API communique avec PostgreSQL sur le réseau privé Docker. La base de données n'est pas exposée directement à Internet.

## Prérequis

- Un ordinateur sous Linux, macOS ou Windows (PowerShell/WSL).
- Un compte DTR Hosting et un VPS Linux activé.
- Un accès SSH et l'adresse IP du serveur.
- Un nom de domaine (facultatif pour tester, nécessaire pour un HTTPS classique).
- Un projet dont le déploiement fonctionne déjà en local.
- Des notions de terminal, Git et Docker.

## Démarrage rapide

1. Lire [Comprendre DTR Hosting](docs/01-comprendre-dtrhosting.md).
2. Commander un VPS et noter son IP, son système et les accès fournis.
3. Suivre [Préparer le VPS](docs/03-preparer-le-vps.md).
4. Adapter les fichiers Docker de son application puis suivre [Déployer l'application](docs/04-deployer-application.md).
5. Configurer le domaine et HTTPS avec [Domaine, Nginx et HTTPS](docs/05-domaine-nginx-https.md).

## Avertissements importants

- Ne publiez jamais un mot de passe, une clé privée SSH, un fichier `.env` ou un dump de base de données dans Git.
- Les commandes de ce guide ciblent un VPS Ubuntu/Debian récent. Vérifiez les versions et la documentation officielle des logiciels.
- Les commandes peuvent nécessiter une adaptation selon le projet, le système et les règles réseau du fournisseur.
- Un snapshot n'est pas un substitut à une sauvegarde indépendante.
- Ne supposez pas que les ports, la bande passante, les sauvegardes ou les options sont identiques entre toutes les offres.

## Sources utiles

- [Portail client DTR Hosting](https://my.dtrhosting.com/)
- [Catalogue VPS](https://my.dtrhosting.com/fr/services/vps)
- [VPS au Cameroun](https://my.dtrhosting.com/services/vps/serveur-vps-cameroun)
- [Base de connaissances : créer un compte](https://my.dtrhosting.com/fr/info/comment-creer-un-compte-sur-dtrhosting)
- [Base de connaissances : connexion SSH avec PuTTY](https://my.dtrhosting.com/article/comment-effectuer-une-connexion-ssh-sur-windows-avec-putty)
- [Documentation Docker Engine](https://docs.docker.com/engine/install/)
- [Documentation Docker Compose](https://docs.docker.com/compose/)
- [Documentation Nginx](https://nginx.org/en/docs/)
- [Certbot](https://certbot.eff.org/)

## Contribution

Les corrections, retours d'expérience et captures d'écran réelles (sans données personnelles) sont les bienvenus. Consultez [CONTRIBUTING.md](CONTRIBUTING.md).
