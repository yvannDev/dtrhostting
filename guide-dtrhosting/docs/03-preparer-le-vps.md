# 03 — Préparer et sécuriser le VPS Linux

Ce chapitre utilise Ubuntu ou Debian récent. Les menus de réinstallation et les identifiants exacts dépendent de la commande DTR Hosting.

## 1. Se connecter en SSH

Depuis Linux ou macOS :

```bash
ssh root@IP_DU_SERVEUR
```

Si le port SSH n'est pas 22 :

```bash
ssh -p PORT root@IP_DU_SERVEUR
```

Depuis Windows, tu peux utiliser PowerShell (client OpenSSH) ou PuTTY. DTR Hosting propose un guide officiel : [Connexion SSH avec PuTTY](https://my.dtrhosting.com/article/comment-effectuer-une-connexion-ssh-sur-windows-avec-putty).

À la première connexion, vérifie l'empreinte de clé du serveur via un canal fiable avant de l'accepter. Ne contourne pas un avertissement de clé modifiée sans investigation.

## 2. Mettre à jour le système

```bash
apt update
apt upgrade -y
apt install -y ca-certificates curl gnupg git ufw
```

Redémarre si une mise à jour du noyau le nécessite :

```bash
reboot
```

Reconnecte-toi après le redémarrage.

## 3. Créer un utilisateur administrateur

Remplace `deploy` par le nom que tu souhaites :

```bash
adduser deploy
usermod -aG sudo deploy
```

Configure ensuite l'authentification par clé SSH pour cet utilisateur avant de désactiver l'accès root par mot de passe.

Sur ton ordinateur local, génère une clé si tu n'en as pas :

```bash
ssh-keygen -t ed25519 -C "deploy-vps"
```

Copie la clé publique sur le serveur (méthode disponible selon ton système) :

```bash
ssh-copy-id deploy@IP_DU_SERVEUR
```

Teste dans un nouveau terminal :

```bash
ssh deploy@IP_DU_SERVEUR
```

Ne ferme pas ta session administrateur tant que la nouvelle connexion n'a pas été testée avec succès.

## 4. Configurer le pare-feu

Avant d'activer UFW, autorise SSH pour éviter de te verrouiller à l'extérieur :

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

N'ouvre pas publiquement le port PostgreSQL (5432), ni les ports internes du frontend/API si Nginx doit être le seul point d'entrée.

Vérifie aussi le pare-feu réseau éventuel dans le panel DTR Hosting.

## 5. Installer Docker Engine sur Ubuntu/Debian

Utilise la documentation officielle et sélectionne les instructions correspondant précisément à ta distribution :

- [Installer Docker Engine](https://docs.docker.com/engine/install/)
- [Installer le plugin Docker Compose](https://docs.docker.com/compose/install/linux/)

Évite les scripts d'installation copiés depuis des sources inconnues. La méthode recommandée est d'ajouter le dépôt officiel Docker, puis d'installer les paquets adaptés à la distribution.

Après installation :

```bash
sudo systemctl enable --now docker
sudo docker version
sudo docker compose version
```

Pour vérifier le moteur :

```bash
sudo docker run --rm hello-world
```

Tu peux ajouter `deploy` au groupe Docker :

```bash
sudo usermod -aG docker deploy
```

Déconnecte-toi puis reconnecte-toi pour appliquer le changement. **Attention :** le groupe `docker` donne des privilèges très élevés, proches de root. N'y ajoute que des utilisateurs de confiance. Tu peux aussi continuer à utiliser `sudo docker`.

## 6. Créer le répertoire de déploiement

```bash
sudo mkdir -p /opt/mon-application
sudo chown -R deploy:deploy /opt/mon-application
cd /opt/mon-application
```

## 7. Contrôles avant le déploiement

```bash
lsb_release -a || cat /etc/os-release
free -h
df -h
nproc
sudo ufw status
sudo docker info
```

Vérifie la mémoire, l'espace disque et les ressources réellement disponibles. Un VPS très limité peut manquer de RAM pendant la construction d'une image Docker.

Tu peux maintenant suivre [04 — Déployer l'application](04-deployer-application.md).
