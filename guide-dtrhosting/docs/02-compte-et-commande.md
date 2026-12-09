# 02 — Créer son compte et commander un VPS

> Les libellés exacts du portail peuvent changer. Les étapes ci-dessous décrivent le parcours général ; suis toujours les instructions affichées dans ton espace client.

## 1. Ouvrir le portail

Rends-toi sur [https://my.dtrhosting.com/](https://my.dtrhosting.com/).

Depuis le portail, tu peux accéder à la connexion ou à la création d'un compte.

## 2. Créer le compte client

La base de connaissances officielle indique un parcours comprenant notamment :
1. Ouvrir le site DTR Hosting.
2. Choisir la création d'un nouveau compte.
3. Renseigner le type de compte, le nom, le prénom, l'adresse e-mail et le pays.
4. Compléter les informations de localisation et définir un mot de passe.
5. Accepter les conditions applicables et terminer la vérification anti-robot si elle est demandée.
6. Valider l'inscription et vérifier les éventuels e-mails de confirmation.

Guide officiel : [Comment créer un compte sur DTR Hosting](https://my.dtrhosting.com/fr/info/comment-creer-un-compte-sur-dtrhosting).

**Conseil :** utilise une adresse e-mail à laquelle tu as durablement accès et active les protections proposées pour ton compte.

## 3. Choisir la catégorie VPS

Ouvre le catalogue [VPS DTR Hosting](https://my.dtrhosting.com/fr/services/vps), puis sélectionne la localisation souhaitée : France, Cameroun ou autre emplacement disponible.

Vérifie que tu commandes bien un VPS Linux et non un hébergement mutualisé ou un serveur Windows, si tu veux suivre les commandes Linux de ce tutoriel.

## 4. Sélectionner la configuration

Examine :
- nombre de vCPU ;
- mémoire RAM ;
- stockage et type de disque ;
- localisation ;
- système d'exploitation ;
- bande passante et trafic ;
- options de sauvegarde/snapshot ;
- prix initial, taxes et renouvellement.

Pour une stack Docker avec plusieurs services, évite de sous-dimensionner la RAM. La consommation réelle dépend des applications, de PostgreSQL, du trafic et des tâches de fond.

## 5. Finaliser la commande

Suis les étapes du panier et de paiement affichées par le fournisseur. Ne communique jamais tes informations de paiement ou ton mot de passe à une tierce personne.

Après validation, attends la livraison/activation du VPS et consulte les e-mails ainsi que l'espace client.

## 6. Informations à récupérer après activation

Garde ces informations dans un gestionnaire de mots de passe ou un coffre sécurisé :

| Information | Exemple fictif |
|---|---|
| Adresse IP | `203.0.113.10` |
| Utilisateur initial | `root` ou utilisateur communiqué |
| Port SSH | `22` (à confirmer) |
| Système | Ubuntu LTS ou Debian |
| Mot de passe initial | Ne pas inscrire dans un fichier |
| Console de secours | Lien depuis le panel, si disponible |

L'adresse IP ci-dessus est une adresse de documentation, pas celle de ton serveur.

**Ne publie pas** les accès SSH, les captures montrant des secrets ou les factures contenant des informations personnelles.

## 7. Si le VPS n'est pas accessible

- Vérifie que la commande est bien activée.
- Confirme l'adresse IP et le port SSH dans l'espace client.
- Vérifie que ton réseau local ne bloque pas la connexion.
- Utilise la console de secours du panel si elle est proposée.
- Contacte le support en transmettant l'identifiant de service, sans envoyer ton mot de passe en clair.

Passe ensuite au document [03 — Préparer le VPS](03-preparer-le-vps.md).
