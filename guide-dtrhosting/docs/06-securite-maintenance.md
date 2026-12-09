# 06 — Sécurité, sauvegardes, maintenance et dépannage

Un VPS en production doit être entretenu. Installer l'application ne termine pas le travail.

## 1. Mesures de sécurité de base

- Maintiens le système et Docker à jour.
- Utilise un compte non-root pour les opérations courantes.
- Préfère les clés SSH et protège leur clé privée.
- Désactive l'authentification SSH par mot de passe uniquement après avoir testé une connexion par clé et conservé un accès de secours.
- Limite les ports publics à SSH, HTTP et HTTPS selon tes besoins.
- N'expose pas PostgreSQL, Redis ou les ports internes de tes conteneurs.
- Utilise des secrets uniques et robustes.
- Ne publie jamais `.env`, les dumps DB ou les clés privées.
- Active les protections de compte client proposées par le fournisseur.
- Surveille l'espace disque, la RAM, le CPU et les logs.

La modification de `/etc/ssh/sshd_config` peut couper ton accès si elle est incorrecte. Valide la syntaxe avec `sshd -t`, garde une session ouverte et teste une deuxième connexion avant de fermer la première.

## 2. Sauvegarder PostgreSQL

Pour une base PostgreSQL exécutée dans le service Compose `db` :

```bash
mkdir -p ~/backups
docker compose exec -T db pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB" > ~/backups/appdb-$(date +%F).sql
```

Cette commande suppose que les variables sont disponibles dans le shell. Sinon, récupère-les de façon sécurisée ou exécute la sauvegarde via un script protégé.

Compresse éventuellement le dump :

```bash
gzip ~/backups/appdb-$(date +%F).sql
```

Protège les sauvegardes : elles contiennent potentiellement des données personnelles et doivent être chiffrées et accessibles uniquement aux personnes autorisées.

**Une sauvegarde sur le même VPS n'est pas suffisante.** Copie régulièrement les sauvegardes vers un stockage indépendant, idéalement dans une autre infrastructure ou un autre compte. Vérifie les coûts, la rétention et les accès.

## 3. Tester la restauration

Une sauvegarde qui n'a jamais été restaurée n'est pas validée. Fais périodiquement un test sur une base séparée, vérifie les tables, les comptes et les données attendues, puis documente la durée de restauration.

Exemple de restauration SQL dans une base de test vide :

```bash
cat sauvegarde.sql | docker compose exec -T db psql -U "$POSTGRES_USER" -d base_test
```

Ne restaure pas sur la base de production sans plan, sauvegarde préalable et validation.

## 4. Contrôler les ressources

```bash
free -h
df -h
uptime
docker stats
docker compose ps
```

Consulte les journaux :

```bash
journalctl -p warning -n 100
docker compose logs --since=30m
```

## 5. Problèmes fréquents

| Symptôme | Vérifications |
|---|---|
| SSH timeout | IP, port, état VPS, pare-feu fournisseur, UFW |
| Permission denied SSH | utilisateur, clé publique, permissions `~/.ssh` |
| Site inaccessible | DNS, ports 80/443, Nginx, conteneurs |
| 502 Bad Gateway | service backend/frontend arrêté, mauvais port ou nom DNS Docker |
| API inaccessible | route, CORS, proxy, variables d'environnement |
| Connexion DB refusée | hôte `db`, port 5432, identifiants, healthcheck |
| Disque plein | `df -h`, logs, images inutilisées, rétention des sauvegardes |
| Manque de mémoire | `free -h`, `docker stats`, taille du VPS et consommation de build |

## 6. Commandes Docker utiles

```bash
docker compose ps
docker compose logs -f
docker compose restart api
docker compose pull
docker compose up -d
docker system df
```

Avant de supprimer des images ou conteneurs, assure-toi de ne pas supprimer les données utiles. Les volumes PostgreSQL doivent être traités avec une attention particulière.

## 7. Plan de maintenance

### Chaque semaine
- Vérifier l'état des conteneurs et les alertes.
- Vérifier l'espace disque.
- Contrôler les sauvegardes.

### Chaque mois
- Appliquer les mises à jour après vérification.
- Tester la restauration.
- Vérifier les certificats et le renouvellement.
- Réexaminer les comptes SSH et les ports ouverts.

### Avant chaque mise à jour importante
- Faire une sauvegarde externe.
- Lire les notes de version.
- Tester en environnement de préproduction si possible.
- Préparer une procédure de retour arrière.

## 8. Ressources officielles

- [DTR Hosting — portail client](https://my.dtrhosting.com/)
- [Docker Engine](https://docs.docker.com/engine/)
- [Docker Compose](https://docs.docker.com/compose/)
- [PostgreSQL — documentation](https://www.postgresql.org/docs/)
- [Nginx — documentation](https://nginx.org/en/docs/)
- [Ubuntu Server Guide](https://ubuntu.com/server/docs)
- [Debian Administrator's Handbook](https://www.debian.org/doc/)
