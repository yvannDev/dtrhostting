# 04 — Déployer une application avec Docker Compose

Ce chapitre montre une architecture générique. Les Dockerfiles, commandes de build et variables doivent être adaptés au dépôt réel. Le but est de garder PostgreSQL sur un réseau privé et de publier seulement le reverse proxy.

![Flux réseau](../images/flux-reseau.svg)

## 1. Architecture de référence

```text
Internet
   |
   v
Nginx (80/443)
   |--------------------|
   v                    v
Frontend             API Node/Express
                          |
                          v
                     PostgreSQL
```

Les conteneurs communiquent par leur nom de service Docker. L'API utilise `db:5432`, pas `localhost:5432`.

## 2. Préparer le code

Deux méthodes courantes :
- cloner un dépôt Git privé/public sur le serveur ;
- construire les images en CI puis les récupérer depuis un registre.

Ne place pas de secrets dans le dépôt. Pour un dépôt privé, utilise une clé de déploiement limitée ou une méthode d'authentification adaptée. Ne colle jamais un token dans une commande qui sera conservée dans l'historique.

Exemple de structure :

```text
mon-application/
├── frontend/
│   └── Dockerfile
├── backend/
│   └── Dockerfile
├── nginx/
│   └── default.conf
├── docker-compose.yml
├── .env
└── .gitignore
```

## 3. Préparer les variables d'environnement

Crée `.env` sur le serveur :

```env
POSTGRES_DB=appdb
POSTGRES_USER=appuser
POSTGRES_PASSWORD=REMPLACER_PAR_UN_SECRET_LONG_ET_UNIQUE
```

Génère un secret avec un gestionnaire de mots de passe ou un générateur cryptographiquement sûr. Ne réutilise pas un mot de passe personnel.

Ajoute au `.gitignore` :

```gitignore
.env
.env.*
!.env.example
```

Le fichier `.env.example` doit contenir uniquement des valeurs fictives et les noms des variables, jamais les secrets de production.

## 4. Exemple de Docker Compose

Cet exemple suppose que les deux Dockerfiles existent et que le backend écoute sur le port 4000. Adapte les chemins et ports à ton application.

```yaml
services:
  frontend:
    build:
      context: ./frontend
    restart: unless-stopped
    networks:
      - web

  api:
    build:
      context: ./backend
    restart: unless-stopped
    environment:
      NODE_ENV: production
      PORT: 4000
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
    depends_on:
      db:
        condition: service_healthy
    networks:
      - web
      - data

  db:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - data

  nginx:
    image: nginx:stable-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - frontend
      - api
    networks:
      - web

networks:
  web:
  data:
    internal: true

volumes:
  postgres_data:
```

Le réseau `data` est interne. La base n'a aucun mapping `ports:` vers l'hôte, donc elle n'est pas publiée directement.

**Attention aux migrations :** `depends_on` avec un healthcheck attend que PostgreSQL soit prêt, mais ne lance pas automatiquement les migrations de ton application. Prévois une commande de migration contrôlée avant la mise en production.

## 5. Exemple Nginx

Crée `nginx/default.conf` :

```nginx
server {
    listen 80;
    server_name exemple.com www.exemple.com;

    location /api/ {
        proxy_pass http://api:4000/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://frontend:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Ce fichier est un point de départ HTTP pour le challenge ACME. Il suppose que le frontend écoute sur 3000. Pour Vite, un site statique ou une autre configuration Next.js, adapte le service et le port. Vérifie aussi si ton backend attend `/api/...` ou `/...` : le slash final de `proxy_pass` change le traitement du chemin.

## 6. Vérifier la configuration et lancer

```bash
docker compose config
docker compose build
docker compose up -d
docker compose ps
```

Consulte les logs :

```bash
docker compose logs --tail=100
docker compose logs -f api
```

Vérifie depuis le serveur :

```bash
curl -I http://127.0.0.1
```

## 7. Mettre à jour l'application

Après une mise à jour du code :

```bash
git pull
docker compose build
docker compose up -d
docker image prune -f
```

Ne supprime pas les volumes de données. **N'utilise jamais `docker compose down -v` en production** sauf si tu veux explicitement supprimer les volumes et que tu as validé les conséquences.

Pour une application importante, utilise des tags d'images versionnés et une stratégie de retour arrière plutôt que de dépendre uniquement du tag `latest`.

## 8. Vérifier les points essentiels

- Le frontend répond.
- L'API répond et ses routes sont correctes.
- PostgreSQL est sain.
- Le port 5432 n'est pas accessible depuis Internet.
- Les données PostgreSQL sont dans un volume persistant.
- Les secrets sont absents de Git.
- Les logs ne révèlent pas de mots de passe ou tokens.
- Les migrations sont appliquées et testées.

Passe à [05 — Domaine, Nginx et HTTPS](05-domaine-nginx-https.md).
