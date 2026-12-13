# CineFolio

Prototype personnel de découverte et de suivi de films, composé d'une démonstration web autonome et d'une API Java expérimentale.

## Essayer la démonstration

[Ouvrir CineFolio](https://neidrasa.github.io/cinefolio/)

La démo propose un catalogue fixe de 12 films, la recherche par titre ou année, un filtre par genre et une liste personnelle enregistrée uniquement dans le navigateur. Elle fonctionne sans compte ni clé et **n'est pas reliée à l'API Java ou à TMDB**. Le stockage peut être effacé avec les données du navigateur.

## API Java

L'API utilise Java 17, Spring Boot 3.3, Maven et [TMDB](https://www.themoviedb.org/). Elle permet de rechercher des films par titre, genre ou plateforme disponible en France et de parcourir les films populaires et récents.

### Démarrage local

Installer un JDK 17 et obtenir un API Read Access Token auprès de TMDB. Ne publiez jamais votre jeton.

PowerShell :

```powershell
$env:TMDB_API_TOKEN = "votre-jeton-tmdb"
.\mvnw.cmd spring-boot:run
```

macOS ou Linux :

```sh
export TMDB_API_TOKEN="votre-jeton-tmdb"
./mvnw spring-boot:run
```

L'API écoute sur http://localhost:8080. La configuration Spring Security par défaut protège les routes : utiliser l'identifiant `user` et le mot de passe temporaire affiché au démarrage (authentification HTTP Basic). Elle est destinée aux essais locaux.

| Route GET | Description |
| --- | --- |
| `/movies?page=1` | Découvrir des films |
| `/movies/title?title=Alien&page=1` | Rechercher par titre |
| `/movies/latest?page=1` | Sorties récentes |
| `/movies/popular?page=1` | Films populaires |
| `/movies/genres?genre=Action&page=1` | Rechercher par genre |
| `/movies/providers?provider=Netflix&page=1` | Rechercher par plateforme en France |

## État et contributions

CineFolio est un prototype, pas une application prête pour la production. La gestion des erreurs, la sécurité, les tests et le raccordement de l'interface à l'API restent à améliorer. Les suggestions et signalements sont bienvenus via les issues. Précisez les étapes de reproduction et ne publiez pas de secrets.

## Données et licence

L'API utilise les données de TMDB, soumises à ses conditions. Ce produit utilise l'API TMDB, mais n'est ni approuvé ni certifié par TMDB. La démonstration utilise une sélection locale indépendante. Le code est distribué sous [licence MIT](LICENSE).
