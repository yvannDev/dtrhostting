# 01 — Comprendre DTR Hosting et choisir son hébergement

## 1. Qu'est-ce que DTR Hosting ?

DTR Hosting est un fournisseur d'hébergement et de services d'infrastructure. Son catalogue public présente plusieurs familles : hébergement web, VPS, serveurs dédiés, cloud et services complémentaires.

Liens officiels :
- [Portail client](https://my.dtrhosting.com/)
- [Offres VPS](https://my.dtrhosting.com/fr/services/vps)
- [VPS Cameroun](https://my.dtrhosting.com/services/vps/serveur-vps-cameroun)
- [Hébergement web](https://my.dtrhosting.com/services/hosting)

## 2. Mutualisé, hébergement Node.js ou VPS : quelle différence ?

| Solution | Accès | Cas d'usage | Limites à vérifier |
|---|---|---|---|
| Hébergement mutualisé | Panneau web, FTP/SFTP, parfois SSH limité | Site statique, PHP, CMS | Pas forcément de Docker, root ou services système |
| Hébergement Node.js managé | Environnement Node fourni par l'hébergeur | API ou application Node compatible avec l'offre | Versions Node, processus, ports, variables, base de données et limites |
| VPS Linux | Accès administrateur/root, système à gérer | Stack personnalisée, Docker, Nginx, DB | Administration, sécurité, mises à jour et sauvegardes à ta charge |

Le site DTR Hosting présente une offre d'hébergement Node.js et des offres VPS. Cela ne signifie pas que toutes les formules mutualisées acceptent Docker ou donnent un accès root. Vérifie les caractéristiques exactes de l'offre choisie.

## 3. Pourquoi choisir un VPS pour ce tutoriel ?

Un VPS fournit une machine virtuelle avec un système d'exploitation. Tu peux y installer et administrer les composants nécessaires à ton application : Docker, Nginx, runtime, monitoring et outils de sauvegarde.

Cette liberté implique aussi une responsabilité : tu dois sécuriser et maintenir le serveur.

## 4. Lire les caractéristiques d'une offre

Avant d'acheter, compare au minimum :

- **vCPU :** capacité de calcul disponible ;
- **RAM :** mémoire utilisée par le système, les conteneurs et les caches ;
- **Stockage :** capacité et type (NVMe, SSD ou SATA) ;
- **Réseau :** débit, trafic inclus, éventuelles limites et politique d'usage ;
- **Localisation :** distance avec tes utilisateurs et exigences de résidence des données ;
- **Système :** Ubuntu/Debian ou autre distribution disponible ;
- **Sauvegardes/snapshots :** fréquence, rétention, coût et possibilité de restauration ;
- **Accès :** root, console de secours, réinstallation et support ;
- **Renouvellement :** prix, taxes, durée d'engagement et conditions de résiliation.

### Exemples de caractéristiques affichées publiquement

Les pages DTR Hosting consultées affichent notamment :

- Gamme VPS France : une formule STARTER affichée avec 2 CPU, 4 Go RAM, 30 Go SSD NVMe et réseau annoncé à 1 000 Mbit/s.
- Gamme VPS Cameroun : une formule DTR CS affichée avec 2 CPU, 2 Go RAM et 20 Go SATA.

Les prix et conditions peuvent changer. Certaines pages localisées présentent des informations réseau différentes : la page anglophone du VPS Cameroun indique une limitation réseau à 2 Mbps, alors que la page française consultée présente le trafic comme illimité. **Demande une confirmation écrite du débit réel, du trafic et des conditions de l'offre exacte avant paiement.**

Ne choisis pas uniquement selon le nombre de CPU. Pour une petite stack Docker avec frontend, API et PostgreSQL, la RAM et le stockage sont particulièrement importants. Un VPS de 2 Go peut être très contraint ; 4 Go ou davantage donne généralement plus de marge, sans garantir les performances.

## 5. Quelle localisation choisir ?

Choisis selon les utilisateurs visés, la latence mesurée, le coût et les obligations de traitement des données. Un serveur au Cameroun peut réduire la distance réseau pour certains visiteurs locaux, mais la qualité de la route réseau et le débit sont tout aussi importants. Un datacenter européen peut être intéressant pour un public international, mais teste depuis les réseaux de tes utilisateurs.

## 6. Questions à poser au support avant de commander

1. Le VPS donne-t-il un accès root complet ?
2. Puis-je installer Docker Engine et Docker Compose ?
3. Quels ports entrants sont autorisés (22, 80, 443) ?
4. Quel est le débit réseau garanti ou maximal et quelle est la politique de trafic ?
5. Les sauvegardes automatiques sont-elles incluses ? Quelle rétention ?
6. Les snapshots sont-ils facturés séparément ?
7. Puis-je réinstaller le système depuis le panel ?
8. Quelle est la procédure de récupération si SSH devient inaccessible ?
9. Le prix affiché inclut-il les taxes et quel est le prix de renouvellement ?

## 7. Décision

Pour suivre ce guide, commande un **VPS Linux avec accès root**. Si tu souhaites seulement publier un site statique ou un CMS, un hébergement mutualisé peut être plus simple. Si tu souhaites exécuter Node.js sans administrer tout un serveur, examine l'offre Node.js managée et ses limites.

---

**Référence :** les informations commerciales sont celles affichées publiquement lors de la rédaction de ce guide. Elles ne constituent pas une garantie contractuelle.
