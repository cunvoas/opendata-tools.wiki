Bienvenue sur le wiki du projet **Parcs et Jardins Aut'MEL** — cartographie nationale des parcs et jardins accessibles au public et calcul de l'accessibilité piétonne au regard des seuils de l'OMS.

![résultats](https://github.com/cunvoas/opendata-tools/assets/4117092/9579205a-9ff1-45d2-9e06-70bbadd696c4)

**Site public :** [parcs-et-jardins.autmel.ovh](https://parcs-et-jardins.autmel.ovh/) · [version GitHub Pages](https://autmel.github.io/parcs-et-jardins)  
**Dépôt :** [cunvoas/opendata-tools](https://github.com/cunvoas/opendata-tools) · **Version actuelle : V2.1.8** ([CHANGELOG](https://github.com/cunvoas/opendata-tools/blob/main/CHANGELOG.md)) · **Licence : AGPL-3.0**

## Sommaire

- [À quoi sert le projet](#à-quoi-sert-le-projet)
- [Fonctionnalités principales](#fonctionnalités-principales)
- [Modules du dépôt](#modules-du-dépôt)
- [Méthodologie](#méthodologie)
- [Utilisateurs, rôles et écrans](#utilisateurs-rôles-et-écrans)
- [Parcours métier](#parcours-métier)
- [Démarrage rapide](#démarrage-rapide)
- [Documentation technique](#documentation-technique)
- [Contribuer](#contribuer)
- [Sécurité et données personnelles](#sécurité-et-données-personnelles)

## À quoi sert le projet

L'outil conçu pour un usage **national** référence toutes les EPCI de France et mesure, pour chaque territoire :

- les **isochrones piétons** : distance d'accès aux parcs depuis leurs entrées (300 m / 5 min en zone dense, 1 200 m / 20 min en périurbain) ;
- les **indicateurs OMS** : m² d'espaces verts accessibles par habitant, surfaces manquantes, parcs durables (≥ 5 000 m² à 300 m) ;
- la **végétalisation** via l'indice **NDVI** satellite (Sentinel-2 / Copernicus) de chaque parc ;
- des **propositions d'aménagement** (algorithmes automatiques et propositions manuelles dessinées) et la **simulation de projets** avec évaluation d'impact OMS.

La saisie des parcs et jardins est **participative** : habitants et associations complètent les données de leur territoire lorsque celles de leur collectivité sont absentes ou incomplètes. L'étude a débuté sur la Métropole Européenne de Lille (MEL) ; des études contradictoires (Préfecture du Nord, Direction du Territoire) ont permis de requalifier certaines données sans les effacer — les corrections restent traçables.

Sources de référence : INSEE (grille 200 m, IRIS, Filosofil 2015/2017/2019/2021), IGN (topo végétal, API isochrone v2, Géoplateforme), OpenStreetMap (Overpass), cadastre.data.gouv.fr, portails open data des collectivités, Copernicus CDSE (NDVI).

## Fonctionnalités principales

| Domaine | Ce que fait l'application |
|---|---|
| Calculs géospatiaux | Isochrones piétons par entrée puis fusionnés ; croisement avec les carreaux INSEE 200 m et les IRIS ; moteur **V4** optimisé (batch population, cache surfaces, mutualisation result/OMS) |
| Indicateurs OMS | m²/hab, déficit, surfaces manquantes, statistiques par commune et EPCI (tranches dense/périurbain, descripteur de territoire) |
| NDVI | Moyenne, min, max, écart-type et date de fenêtre par parc ; quota mensuel CDSE persisté (10 000 requêtes/mois), un appel par parc et par an à partir de septembre, non bloquant |
| Propositions | Algorithmes itératifs, PPC (Choco), χ², génétique, DBSCAN ; propositions manuelles (cercle/polygone) avec impact OMS persisté |
| Simulation | Évaluation de scénarios d'aménagement avec code couleur, export PDF |
| Publication | Export asynchrone GeoJSON + statistiques, garde `canPublish`, dashboard d'exports, commit/push Git unique vers le dépôt de données |
| Consultation | Carte publique Leaflet (parcs, entrées, isochrones, carreaux, IRIS, cadastre, NDVI), statistiques, PWA, police Luciole (accessibilité) |
| Administration | Gestion des parcs, entrées, associations, contributeurs, EPCI/communes (SIREN/COG), batchs, suivi des calculs et des NDVI |
| Sécurité | Authentification, rôles, Argon2, CSRF, limitation des tentatives de connexion, filtrage géographique/réseau |

## Modules du dépôt

| Sous-projet | Rôle | Stack | Port / URL locale |
|---|---|---|---|
| [geoservice-isochrone-v2](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/README.md) | Backend Spring Boot 4 : calculs isochrones, batchs, API REST, base PostGIS, back-office Thymeleaf, publication | Java 21, Spring Boot 4, Hibernate Spatial, Jackson 3, Thymeleaf, Leaflet, Flyway | `http://localhost:8980/isochrone/` |
| [geoservice-map-vue3](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-map-vue3/README.md) | Frontend public (carte interactive, écran NDVI, stats, PWA) | Vue 3, Vite, Leaflet, Tailwind CSS 4, Chart.js, Vitest | `http://localhost:5173` |
| [geoservice-bati](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-bati/README.md) | App LAN — hauteurs de bâtiments BDNB + OpenStreetMap (schéma `bati`) | Java 21, Spring Boot, Flyway | `http://localhost:8981` |
| [geoservice-lidar](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-lidar/README.md) | App LAN — LiDAR HD MNH IGN par parc (schéma `lidar`) | Java 21, Spring Boot, Flyway | `http://localhost:8982` |
| [dbf2csv](https://github.com/cunvoas/opendata-tools/blob/main/dbf2csv/README.md) | Convertisseur DBF → CSV pour données OpenData | Java | — |
| [docker](https://github.com/cunvoas/opendata-tools/tree/main/docker) | Images et déploiement (dev clé en main, images Java, reverse proxy, principale, CrowdSec) | Docker, PostgreSQL/PostGIS partagé | `localhost:5432` (base `postgis`) |
| [opendata-tool-spare-data](https://github.com/cunvoas/opendata-tool-spare-data/) | Sauvegarde des données sources brutes (pérennité) | — | — |

Le dépôt GitHub Pages [autmel/geoservice-data](https://github.com/autmel/geoservice-data) héberge les données publiées consommées par le front (`VITE_STATIC_ON_GIT`).

## Méthodologie

La méthodologie détaillée est intégrée à l'application de gestion (menu **Méthodologie**) et reprend les grands principes suivants :

1. **OpenData** : régions, EPCI, communes (clé stable = code INSEE), cadastre (contour communal), densité INSEE (catégories 1 et 2 = zone dense). Chaîne import → rattachement → contrôle spatial → qualification → publication.
2. **Parcs et OpenStreetMap** : imports open data des collectivités (MEL, Lyon, Toulouse, Nantes, Roubaix…), apport Overpass, appariement/enrichissement, puis détourage, saisie des entrées et fusion des isochrones par les contributeurs.
3. **INSEE et IGN** : population Filosofil carroyée à 200 m, maillage IRIS, API isochrone IGN v2 depuis chaque entrée.
4. **Végétalisation (NDVI)** : Sentinel-2 L2A, mosaïque `leastCC`, masque SCL, fenêtre glissante annuelle (par défaut juin, secours juillet), quota CDSE et rafraîchissement annuel.
5. **Les calculs** : seuils OMS dense (10 m² min / 12 m² conseillé, 300 s) et périurbain (25/45 m², 1 200 s), parc durable ≥ 5 000 m² à 300 m ; moteur V4 et file de jobs.
6. **Les propositions** : algorithmes (`ITERATIVE_2/3`, `PPC_3`, `CHI2_6`, `GENETIC_7`, DBSCAN…) et propositions manuelles, jamais appliquées automatiquement aux parcs réels.

Sources et cadrages : [dossier `framing-documents`](https://github.com/cunvoas/opendata-tools/tree/main/framing-documents), [synthèse du composant](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/geoservice-isochrone-v2-summary.md), [statistiques de surface](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/stats-surface.md).

## Utilisateurs, rôles et écrans

- **Anonyme** : consultation de la carte publique (`/isochrone/map/**`) en lecture seule.
- **Contributeur** : création/édition des parcs, entrées, détourage et fusion des isochrones.
- **Gestionnaire d'association (`ASSO_MANAGER`)** : accès aux batchs et au tableau de bord d'exports limité à son EPCI.
- **Administrateur (`ADMINISTRATOR`)** : toutes les fonctions, dont villes/EPCI, contributeurs, associations, lancement des calculs, publication et exports.

Navigation du back-office (Thymeleaf, `fragment-navLeft.html`) :

| Menu | Écrans / routes |
|---|---|
| Tableau de bord | Synthèse `/mvc/dashboard` ; compteurs carreaux, années, Filosofil, associations, communes, EPCI, parcs, contributeurs, jobs en attente, NDVI |
| Méthodologie | OpenData, Parcs, INSEE et IGN, NDVI/Végétalisation, Calculs, Propositions `/mvc/methodology/**` |
| Gestion des membres (admin) | Associations `/mvc/management/asso/list`, contributeurs `/mvc/management/contrib/list` |
| Gestion open data (admin) | Groupements de communes `/mvc/management/comm2co/list`, villes/EPCI `/mvc/management/cityassoc/list` |
| Carte | Consultation `/mvc/consult`, NDVI `/mvc/ndvi`, liste des parcs `/mvc/park/list`, nouveau parc `/mvc/park/new`, entrées `/mvc/entrance` |
| Calculs & propositions | Simulation `/mvc/simulation`, propositions `/mvc/proposal`, proposition manuelle `/mvc/proposal/manual` |
| Calculs Batchs (admin/asso) | Lancement `/mvc/management/compute/request`, suivi des calculs `/mvc/management/jobs/progress`, suivi NDVI `/mvc/management/jobs/ndvi/progress`, exports `/mvc/management/exports` |
| Compte | Profil, activités `/mvc/logs`, informations et CNIL `/mvc/infos`, détails des versions `/mvc/release-note`, aide vidéo `/mvc/videoHelp`, déconnexion |

Écrans publics et annexes : carte de consultation, demande de calcul (`requestCompute.html`), suivi de calcul (`computeProgress.html`), suivi NDVI (`ndviProgress.html`), page d'erreur, login, informations sécurité/CNIL, notes de version.

## Parcours métier

### Calcul (carreau 200 m + IRIS)

1. Modification d'un parc ou demande admin → `BatchJobService` crée des jobs (`compute_job`, `compute_iris_job`).
2. Planificateur `@Scheduled` toutes les 300 s (mono-thread), avec seuil de température CPU ralentissant le traitement.
3. Recherche des parcs dont l'isochrone atteint le carreau, calcul surface/habitant, indicateurs OMS et déficits, écriture PostGIS.
4. Jobs en erreur ou bloqués recyclés au prochain passage ; arrêt gracieux (60 s).

### NDVI par parc

1. Si `application.ndvi.enabled=true`, appel de l'API Statistical Copernicus (Sentinel-2 L2A) pendant le calcul OMS du parc.
2. Fenêtre glissante sur l'année précédente (configurable `MM-dd`) + fenêtre de secours.
3. Au plus un appel par parc et par an, à partir de septembre (`ndvi_request_date`).
4. Erreur non bloquante : colonnes NDVI nulles + log `WARN`.
5. Quota mensuel persisté en base (`ndvi_api_quota`), réservation atomique, remboursement si réponse non 2XX, débit limité à 2 req/s avec reprise sur `429`.

### Propositions et simulation

- Propositions automatiques par algorithmes (itératifs, PPC/MWIS, χ², génétique, DBSCAN) ou manuelles (cercle/polygone) ; impact OMS persisté (`ManualEvalWork`).
- Simulation de projet : isochrones IGN, impact sur les carreaux, code couleur, export PDF.

### Publication

1. `POST /mvc/ajax/publish/api/request` : vérifie `canPublish` (aucun job de l'EPCI en attente ou en erreur), réponse `202`.
2. Phase production : GeoJSON (référentiels, contours, isochrones, carreaux, IRIS), statistiques, `territoires.json` ; toute erreur → `PRODUCTION_FAILED`, aucun push.
3. Dashboard d'exports (`/mvc/management/exports`) : matrice EPCI/année, fichiers nouveaux/modifiés/manquants, anomalies.
4. Commit final unique via `POST /mvc/ajax/publish/api/commit` avec le hash du snapshot, puis push Git (états `PUBLISHED`, `PUSH_FAILED`, `PUSH_NOT_CONFIGURED`).

Détail : [publication.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/publication.md).

## Démarrage rapide

### Environnement complet en une commande

```bash
docker compose -f docker/dev/docker-compose.yml up --build -d
```

| Service | URL | Notes |
|---|---|---|
| Front Vue 3 | http://localhost:5173 | proxy `/isochrone` vers le backend |
| Backend isochrone | http://localhost:8980/isochrone/ | carte publique `/map/**` accessible sans compte |
| geoservice-bati | http://localhost:8981 | Basic auth `admin` / `change-me` (dev) |
| geoservice-lidar | http://localhost:8982 | Basic auth `admin` / `change-me` (dev) |
| PostgreSQL/PostGIS | `localhost:5432` | db `postgis`, user/password `postgis`/`postgis` |

Base vierge, batchs désactivés par défaut, secrets factices uniquement. Guide complet : [docker/dev/README.md](https://github.com/cunvoas/opendata-tools/blob/main/docker/dev/README.md).

### Frontend seul (sans Java/PostgreSQL)

```bash
cd geoservice-map-vue3
npm ci
npm run dev   # données statiques par défaut (autmel/geoservice-data)
npm test
```

Variables : `VITE_DATA_MODE=static|dynamic`, `VITE_FEATURE_NDVI=true|false` (inactif par défaut en build de prod). Détail : [geoservice-map-vue3/README.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-map-vue3/README.md).

### Backend et tests

```bash
cd geoservice-isochrone-v2
mvn test                                              # tests unitaires
mvn test -De2e=true -Dtest=TestCujSanityConsultMapE2E # E2E Testcontainers PostGIS (nécessite Docker)
cd ../geoservice-bati && mvn test
cd ../geoservice-lidar && mvn test
```

Guides : [TESTING_GUIDE.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/TESTING_GUIDE.md) · [QUICK_START_TESTS.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/QUICK_START_TESTS.md).

### Configuration et production

- Configuration externe montée dans `config/` (jamais dans l'image), profils `dev`, `lan`, `pi_nuc` ; secrets injectés par variables d'environnement.
- Checklist de mise en production et points de vigilance (`ddl-auto`, endpoints Actuator, OpenBao) : [config/README.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/config/README.md).
- OAuth Copernicus/NDVI : [copernicus-ndvi-oauth.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/copernicus-ndvi-oauth.md).

## Documentation technique

| Sujet | Document |
|---|---|
| Synthèse architecturale | [geoservice-isochrone-v2-summary.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/geoservice-isochrone-v2-summary.md) |
| File de calcul et recyclage | [BatchJobService.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/BatchJobService.md) |
| Moteur de calcul carreaux | [ComputeCarreServiceV4.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/ComputeCarreServiceV4.md) · [OPTIMISATION_Carre_Iris.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/OPTIMISATION_Carre_Iris.md) |
| Stratégies de proposition | [proposal-computation-strategy.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/proposal-computation-strategy.md) · [carre-recherche](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/carre-recherche-strategy.md) · [iterative2](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/iterative2-strategy.md) · [least-squares-neighbour2](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/least-squares-neighbour2-strategy.md) · [genetic1](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/genetic1-strategy.md) · [solver3](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/solver3-zones-ignorees-fix.md) |
| Publication et statistiques | [publication.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/publication.md) · [stats-surface.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/stats-surface.md) |
| NDVI / Copernicus | [README NDVI](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/README.md#indice-ndvi-des-parcs-copernicus-cdse) · [copernicus-ndvi-oauth.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/copernicus-ndvi-oauth.md) |
| Données et requêtes | [query-iris-parc-commune.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/query-iris-parc-commune.md) · [maj_insee_overpass_depuis_cadastre.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/docs/maj_insee_overpass_depuis_cadastre.md) · [scripts SQL](https://github.com/cunvoas/opendata-tools/tree/main/geoservice-isochrone-v2/scripts/sql) |
| Règles par contrôleur | [workflow-rules/README.md](https://github.com/cunvoas/opendata-tools/tree/main/geoservice-isochrone-v2/docs/workflow-rules) |
| Cadrages produit | [framing-documents](https://github.com/cunvoas/opendata-tools/tree/main/framing-documents) (BDNB/OSM bâtiments, LiDAR, NDVI, publication EPCI, RGAA, etc.) |
| Configuration | [config/README.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-isochrone-v2/config/README.md) |
| Bati / LiDAR | [geoservice-bati/README.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-bati/README.md) · [geoservice-lidar/README.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-lidar/README.md) |
| Frontend | [geoservice-map-vue3/README.md](https://github.com/cunvoas/opendata-tools/blob/main/geoservice-map-vue3/README.md) · [ADRs](https://github.com/cunvoas/opendata-tools/tree/main/geoservice-map-vue3/docs/adr) |

## Contribuer

Les besoins prioritaires sont **UX/UI, accessibilité (RGAA/WCAG) et frontend Vue 3**. Pas besoin de Java ni de PostgreSQL pour contribuer au front (données statiques par défaut).

1. Ouvrir ou commenter une issue pour discuter de la proposition.
2. Créer une branche depuis `main`, commits en [Conventional Commits](https://www.conventionalcommits.org/).
3. Tester localement (`npm test` / `mvn test`) et vérifier le build.
4. Ouvrir la Pull Request **en Draft** (obligatoire, template du dépôt), puis passer en *Ready for review*.

Guide : [CONTRIBUTING.md](https://github.com/cunvoas/opendata-tools/blob/main/CONTRIBUTING.md).

## Sécurité et données personnelles

- **Données personnelles** : pas de cookie tiers ; cookie de session uniquement pour l'authentification ; Matomo auto-hébergé (validé CNIL) pour la mesure d'audience.
- **Mots de passe** : majuscules, minuscules, chiffres et caractères spéciaux ; hachage Argon2 ; récupération via l'administrateur (email) ; stockage recommandé dans un coffre-fort (KeePass/ANSSI).
- **Anti-attaques** : blocage 2 heures après 3 échecs de connexion ; pays bloqués ; tentatives d'exploitation bloquées.
- **Signalement de vulnérabilité** : suivre [SECURITY.md](https://github.com/cunvoas/opendata-tools/blob/main/SECURITY.md).

---

*Documentation construite à partir des README, des documents techniques et des cadrages du dépôt, ainsi que des templates Thymeleaf de `geoservice-isochrone-v2` (navigation, tableau de bord, méthodologie, informations, aide vidéo, versions).*
