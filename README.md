# CineFolio

API Java expérimentale pour découvrir des films grâce à [The Movie Database (TMDB)](https://www.themoviedb.org/). Ce dépôt est un prototype personnel et une base d'apprentissage, pas une application prête pour la production.

## Fonctionnalités

- Découvrir les films, les plus populaires et les sorties récentes.
- Rechercher par titre, genre ou plateforme disponible en France.
- Parcourir les résultats par page, en français.

## Technologies

Java 17, Spring Boot 3.3, Maven et API TMDB. La version actuelle expose des routes HTTP ; aucune interface graphique n'est incluse.

## Démarrage local

Installer un JDK 17 et obtenir un **API Read Access Token** auprès de TMDB. Définir la variable d'environnement ci-dessous sans jamais publier son jeton.

Sous PowerShell :

```powershell
$env:TMDB_API_TOKEN = "votre-jeton-tmdb"
.\mvnw.cmd spring-boot:run
```

Sous macOS ou Linux :

```sh
export TMDB_API_TOKEN="votre-jeton-tmdb"
./mvnw spring-boot:run
```

L'API est disponible sur http://localhost:8080. Spring Security protège les routes par défaut : utiliser l'identifiant `user` et le mot de passe temporaire affiché dans les journaux au démarrage (authentification HTTP Basic). Cette configuration est destinée aux essais locaux.

## Routes GET

| Route | Description |
| --- | --- |
| `/movies?page=1` | Découvrir des films |
| `/movies/title?title=Alien&page=1` | Rechercher par titre |
| `/movies/latest?page=1` | Sorties récentes |
| `/movies/popular?page=1` | Films populaires |
| `/movies/genres?genre=Action&page=1` | Rechercher par genre |
| `/movies/providers?provider=Netflix&page=1` | Rechercher par plateforme en France |

Les noms et la disponibilité dépendent des données TMDB.

## État du projet et contributions

La gestion des erreurs, la sécurité, les tests et la documentation peuvent être améliorés. Une interface utilisateur, une bibliothèque personnelle et les séries sont des idées à étudier, pas des fonctionnalités existantes.

Suggestions, rapports de bugs et propositions sont les bienvenus. Pour signaler un problème, précisez votre environnement, les étapes de reproduction et le résultat attendu. Ne publiez pas de secrets ou de données personnelles.

## Données et licence

Les données proviennent de TMDB et leur utilisation est soumise à ses conditions. Ce produit utilise l'API TMDB, mais n'est ni approuvé ni certifié par TMDB.

Le dépôt ne précise pas encore de licence open source : sa visibilité publique ne constitue pas à elle seule une autorisation générale de réutilisation.
