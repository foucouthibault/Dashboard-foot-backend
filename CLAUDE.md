# CLAUDE.md — Dashboard Foot (backend)

Proxy Spring Boot 4 / Java 25 vers football-data.org v4, consommé par le frontend Vue
(dépôt `foucouthibault/Dashboard-foot`, cloné à côté dans `../Dashboard-foot`).
Le README décrit les routes, les choix techniques et la configuration : le lire avant
de modifier le comportement du service.

## Commandes

```bash
./mvnw test                        # tests unitaires (sans clé d'API, sans réseau)
./mvnw verify                      # tests + rapport de couverture JaCoCo (target/site/jacoco)
FOOTBALL_DATA_API_TOKEN=... ./mvnw spring-boot:run   # API sur http://localhost:8080
```

Toujours utiliser `./mvnw`, pas un `mvn` global.

```bash
docker build -t dashboard-foot-backend .                                  # image (JDK 25 → JRE 25)
docker run -p 8080:8080 -e FOOTBALL_DATA_API_TOKEN=... dashboard-foot-backend
```

```bash
docker compose up --build   # backend + frontend (../Dashboard-foot) sur http://localhost:3000
```

`docker-compose.yml` lit la clé dans `.env` (modèle : `.env.example`) et ne sert qu'en local. Le
nom de service `backend` est utilisé par le `nginx.conf` du frontend : ne pas le renommer seul.

Le `Dockerfile` ne doit jamais contenir de clé (`ENV`, `ARG`, `COPY .env`) : elle est passée au
lancement. Un fichier nécessaire à la construction doit sortir du `.dockerignore`.

Déployé sur Render (https://dashboard-foot-backend.onrender.com) depuis `render.yaml`. Les
secrets y sont en `sync: false` : leurs valeurs ne vivent que dans le tableau de bord Render.
Chaque commit sur `main` redéploie l'API publique une fois la CI passée.

## Architecture

- `controller/CompetitionProxyController` : valide `id` (`^[a-zA-Z0-9_-]+$`) et `season`
  (4 chiffres), puis délègue. Aucune logique métier ici ; une entrée invalide lève
  `InvalidRequestException`.
- `controller/ApiExceptionHandler` : traduit les exceptions du paquet `exception` en
  `ProblemDetail` (RFC 9457, `application/problem+json`) au `detail` fixe ; étend
  `ResponseEntityExceptionHandler` pour que les erreurs de Spring MVC aient le même format.
- `service/FootballDataProxyService` : cache, copie de secours, appel HTTP, désérialisation
  en records, erreurs par exceptions, contrôle SSRF, découpage des buteurs.
- `service/StaleResponse` + `controller/StaleResponseAgeAdvice` : l'âge d'une copie de secours
  servie est posé en attribut de la requête, puis traduit en en-tête `Age` ; une réponse fraîche
  n'en porte pas.
- `model/` : records des réponses (`CompetitionResponse`, `StandingsResponse`,
  `MatchesResponse`, `ScorersResponse`), limités aux champs lus par le frontend. Listes
  immuables : les instances sont partagées par le cache.
- `service/FootballDataRateLimiter` : quota global à fenêtre glissante, `Clock` injectable.
- `config/CacheConfig` : quatre caches Caffeine (compétitions 24 h, saison terminée 30 jours ;
  matchs et saison en cours : durée calculée par `MatchAwareTtl` à partir des matchs de la
  compétition déjà en cache, 60 s pendant un match, sinon jusqu'au prochain coup d'envoi entre
  60 s et 1 h, 5 min pour le classement et les buteurs si les matchs ne sont pas en cache ; clés
  construites par `matchesKey`/`seasonKey`), chacun doublé d'une copie de secours plus durable
  (`fallbackCacheName`, 7 jours / 6 h / 24 h / 60 jours), avec un `Ticker` injectable pour les tests.
- `config/CorsConfig` : CORS sur `/api/**`, `GET` uniquement, pour les origines de
  `app.cors.allowed-origins` (vide par défaut : aucune origine externe). Expose `Retry-After`,
  que le frontend lit sur un `429`, `X-Request-Id` et `Age` ; n'accepte que les en-têtes `Accept`, `Accept-Language`,
  `sentry-trace` et `baggage`.
- `config/SentryConfig` + `config/SentryEventFilter` : remontée des erreurs vers Sentry,
  désactivée sans `SENTRY_DSN`. Le filtre écarte les erreurs attendues (`429` interne, `400`,
  `403`/`404` relayés) et retire en-têtes, cookies, IP et utilisateur. `ApiExceptionHandler`
  envoie explicitement ce qu'il gère et qui signale une panne (`502`, `429` de football-data.org) ;
  le service fait de même pour une panne masquée par la copie de secours (jamais pour le `429`
  interne) ; le starter ne voit que les exceptions non gérées.
- `config/RequestIdFilter` : met un `requestId` dans le MDC (repris d'un `X-Request-Id` sûr,
  sinon UUID) et le renvoie dans `X-Request-Id`. Logs JSON en production (`LOG_FORMAT=logstash`) ;
  les lignes notables du service portent un champ `event` stable (`quota_atteint`,
  `amont_erreur`…), décrit dans le README : ne pas le renommer sans mettre la doc à jour.
- `config/OpenApiConfig` : description OpenAPI (springdoc) ; toutes les propriétés des
  réponses y sont obligatoires, un champ qui peut être `null` porte `@Schema(nullable = true)`.

## Invariants à ne pas casser

- **Quota football-data.org : 10 appels/minute pour tout le monde.** Tout appel sortant
  passe par `rateLimiter.tryAcquire()` ; un hit de cache ne doit jamais le consommer.
  Toute nouvelle route doit passer par `cached(...)`, qui charge via `Cache.get(clé, chargeur)` :
  un seul appel sortant par clé, même pour des requêtes simultanées.
- **Seules les réponses 2xx sont mises en cache.**
- **Copie de secours** : chaque réponse réussie est aussi copiée dans le cache de secours. Elle
  n'est servie (avec `Age`) qu'après un échec passager : quota interne, `429`/`5xx` amont, panne
  réseau ou réponse illisible. Un `400`/`403`/`404` amont reste relayé. La servir ne consomme pas
  de quota et ne remplit pas le cache principal.
- **Les buteurs sont toujours demandés avec `limit=50`** puis découpés localement :
  le `limit` du client ne fait pas partie de la clé de cache.
- **Saison terminée = année < année civile en cours** (`isHistoricalSeason`). Le frontend
  calcule ses saisons de la même façon : changer l'un implique de vérifier l'autre.
- **Sécurité** : le jeton reste côté serveur ; seuls `Accept` et `Accept-Language` sont
  relayés ; l'URL sortante doit garder le schéma, l'hôte et le port de
  `football-data.api.base-url` (`isAllowedApiUri`) ; une exception réseau donne un `502`
  sans exposer son message ; le corps d'une erreur de football-data.org ne va que dans
  les logs (seul son statut est renvoyé).
- **Santé** : seul `/actuator/health` est exposé, sans détails ; il ne doit jamais appeler
  football-data.org (pas d'indicateur de santé qui consomme le quota).
- **Les tests ne touchent jamais la vraie API** : `RestTemplate` est mocké avec Mockito et
  le temps est simulé via `Clock`. Ne pas ajouter de test qui consomme le quota.
- **Sentry ne reçoit rien de personnel ni de secret**, et rien hors production : pas de DSN par
  défaut ; dans les tests, le transport est remplacé par `RecordingSentryTransport`.

## Contrat avec le frontend

Les 4 routes `GET /api/competitions/{id}[/standings|/matches|/scorers]` renvoient la
structure JSON de football-data.org réduite aux champs des records de `model/`, qui doivent
rester alignés sur `../Dashboard-foot/src/types/index.ts` : un champ dont le frontend a
besoin s'ajoute des deux côtés.

Le contrat est versionné dans `openapi.json` (racine) : `OpenApiContractTest` le régénère à
chaque `./mvnw test` et échoue s'il a changé. Committer alors le fichier régénéré. La CI du
frontend télécharge le `openapi.json` de `main` et vérifie que ses types restent compatibles :
un changement incompatible casse le frontend. Une fonctionnalité qui change une route ou un
paramètre se fait donc avec une branche dans chaque dépôt et deux PR qui se référencent ; la
PR backend est mergée en premier.

## Travailler à partir d'une issue

- Les tâches sont des issues GitHub (`gh issue list`), une par PR, avec des critères de fin.
  Étiquettes : `qualite`, `deploiement`, `tests`, `refacto`, `outillage`,
  `fonctionnalite` (optionnel), `vitrine` (présentation du projet, en pause).
- Ordre de traitement : les issues sont rangées dans des jalons numérotés
  (« 1 – Filet de sécurité », « 2 – Backend propre », « 3 – Mise en ligne »…), à traiter
  dans l'ordre. La prochaine tâche est une issue ouverte du plus petit jalon qui n'est
  bloquée par aucune autre : `gh issue list --milestone "<titre>"`. Les jalons « optionnel »
  et « en pause » ne se traitent que sur demande.
- Avant de commencer : lire l'issue (`gh issue view <n>`) et vérifier qu'aucune issue ne la
  bloque encore (liens « bloqué par » de GitHub, y compris vers l'autre dépôt :
  `gh api repos/foucouthibault/<dépôt>/issues/<n>/dependencies/blocked_by`).
- La PR reprend les critères de fin cochés et contient `Closes #<n>` pour fermer l'issue
  au merge. Un critère non rempli est signalé dans la PR, pas coché.

## Conventions

- Code, commentaires, messages de log, commits et PR en **français**.
- Commits à l'impératif présent, sans préfixe : « Ajoute … », « Corrige … », « Épingle … ».
- Jamais de push sur `main` : une branche (`feat/…`, `fix/…`, `chore/…`, `docs/…`) et une PR.
- Injection par constructeur ; les propriétés configurables vont dans
  `application.properties` avec une valeur par défaut, et dans le tableau du README.
- Tout changement de comportement s'accompagne d'un test.

## CI et qualité

- `.github/workflows/maven.yml` : job `build` (`mvn verify` puis analyse SonarQube Cloud,
  projet `foucouthibault_Dashboard-foot-backend`, quality gate bloquant sur la PR) et job
  `docker` (valide `docker-compose.yml`, construit l'image sans la publier, puis vérifie
  `/actuator/health` du conteneur).
- Toute nouvelle action GitHub tierce est épinglée sur un SHA complet avec la version
  en commentaire (règle Sonar S7637), même si certains workflows existants utilisent
  encore des tags.
- Dependabot ouvre une PR groupée par mois et par écosystème (Maven, GitHub Actions) ; une
  mise à jour de sécurité arrive tout de suite, à part. Espacer les merges de quelques minutes :
  chacun redéploie Render et retélécharge depuis Maven Central.
- Résultats Sonar lisibles sans token (projet public) :
  `curl "https://sonarcloud.io/api/issues/search?componentKeys=foucouthibault_Dashboard-foot-backend&resolved=false"`
  (ajouter `&pullRequest=<n>` pour une PR).
- Avant de déclarer une PR prête : `./mvnw verify` passe en local, puis `gh pr checks <n>`.

## Ne jamais committer

- `FOOTBALL_DATA_API_TOKEN` ou toute autre clé (les fichiers `.env` sont ignorés).
- `target/`, `.mcp.json`, `.claude/settings.local.json`.
