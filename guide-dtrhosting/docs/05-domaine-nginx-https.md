# 05 — Relier un domaine, configurer Nginx et activer HTTPS

## 1. Comprendre le DNS

Un nom de domaine doit pointer vers l'adresse IP publique du VPS. Le fournisseur du domaine peut être DTR Hosting ou un autre registrar.

En général, tu configures :
- un enregistrement `A` pour `exemple.com` vers l'IPv4 du VPS ;
- un enregistrement `A` pour `www` vers la même IPv4, ou un `CNAME` vers le domaine principal ;
- un enregistrement `AAAA` uniquement si le serveur dispose d'une IPv6 correctement configurée.

![Parcours DNS et HTTPS](../images/flux-reseau.svg)

Les noms et les champs de l'interface DNS dépendent du fournisseur. La propagation peut prendre un certain temps selon les TTL et les caches.

Guide DTR Hosting sur les domaines : [Qu'est-ce qu'un nom de domaine ?](https://www.my.dtrhosting.com/article/quest-ce-quun-nom-de-domaine-guide-du-debutant).

## 2. Vérifier la résolution DNS

Depuis ton ordinateur :

```bash
dig +short exemple.com
dig +short www.exemple.com
```

Les résultats doivent correspondre à l'adresse publique du VPS. Si `dig` n'est pas installé, utilise un outil DNS reconnu ou `nslookup`.

## 3. Préparer Nginx

Le fichier Nginx du chapitre précédent écoute sur le port 80 et route les requêtes vers les services Docker. Vérifie les noms de services et les ports internes réels.

Contrôle la configuration :

```bash
docker compose exec nginx nginx -t
```

Si le conteneur ne démarre pas, consulte :

```bash
docker compose logs nginx
```

## 4. Obtenir un certificat TLS

Une fois le DNS correct et le port 80 accessible depuis Internet, tu peux utiliser Let's Encrypt avec Certbot ou une méthode ACME compatible avec ton architecture.

Documentation :
- [Certbot — instructions selon le serveur](https://certbot.eff.org/)
- [Let's Encrypt](https://letsencrypt.org/docs/)

La méthode Certbot dépend du choix de Nginx installé directement sur l'hôte ou dans un conteneur. Ne mélange pas des instructions destinées à deux architectures différentes.

Avec un Nginx installé directement sur l'hôte Ubuntu/Debian, le plugin Nginx de Certbot peut automatiser une partie de la configuration. Avec Nginx en conteneur, prévois une stratégie explicite pour partager les certificats et renouveler ceux-ci sans interrompre le service.

## 5. Points de contrôle HTTPS

- Le certificat correspond exactement au domaine et aux sous-domaines utilisés.
- Le renouvellement automatique est configuré et testé.
- HTTP redirige vers HTTPS après validation du certificat.
- Les cookies sensibles sont `Secure`, `HttpOnly` et configurés avec un `SameSite` adapté.
- Le backend fait confiance aux en-têtes proxy uniquement depuis le reverse proxy maîtrisé.
- Les secrets et les identifiants ne sont jamais envoyés dans les URL.

## 6. Si le domaine ne fonctionne pas

1. Vérifie les enregistrements DNS.
2. Vérifie que l'IP publique est la bonne.
3. Vérifie les règles réseau DTR Hosting et UFW pour 80/443.
4. Vérifie que Nginx tourne et écoute.
5. Vérifie les logs Nginx.
6. Vérifie que le nom de domaine du certificat correspond au `server_name`.

Ne désactive pas la vérification TLS dans le navigateur ou dans ton application pour contourner un certificat invalide.
