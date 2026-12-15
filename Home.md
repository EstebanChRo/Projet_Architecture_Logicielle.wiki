# API de location de véhicules

Ce wiki présente l'architecture du projet : les choix que l'équipe a faits, la façon dont ils sont implémentés, et le rôle de chaque module.

L'application gère les **clients**, le **parc de véhicules** et les **contrats de location** d'une agence. C'est une API REST en **Java 21 / Spring Boot 3.4**, avec **MongoDB** pour la persistance, construite selon une **architecture hexagonale** (ports et adapters).

## En une image

```mermaid
flowchart LR
    subgraph IN["Adapters IN (entrées)"]
        REST["adapter-rest<br/>API HTTP"]
        LIS["adapter-listener<br/>événements"]
        SCH["adapter-scheduler<br/>tâches planifiées"]
    end
    subgraph DOM["domain (cœur métier, Java pur)"]
        PIN(["Ports IN<br/>UseCases"])
        SVC["Services + validators<br/>modèle métier"]
        POUT(["Ports OUT<br/>Providers, Publisher"])
        PIN --> SVC --> POUT
    end
    subgraph OUT["Adapters OUT (sorties)"]
        MON["adapter-mongo<br/>persistance"]
        WRI["adapter-writer<br/>publication"]
    end
    REST --> PIN
    LIS --> PIN
    SCH --> PIN
    POUT -. "implémenté par" .-> MON
    POUT -. "implémenté par" .-> WRI
    WRI == "VehiculeEnPanneEvent<br/>(bus Spring)" ==> LIS
```

Le **domaine** est au centre et ne dépend d'aucun framework. Les adapters se branchent sur ses **ports**. Le module **application** assemble le tout (voir [Architecture hexagonale](Architecture-hexagonale)).

## Sommaire

| Page | Contenu |
| --- | --- |
| [Architecture hexagonale](Architecture-hexagonale) | Principe, découpage en 7 modules Maven, règles de dépendance et leur vérification |
| [Modèle métier](Modele-metier) | Entités, objets valeur, cycles de vie des contrats et des véhicules, règles du sujet |
| [Flux principaux](Flux-principaux) | Réservation, panne d'un véhicule, traitements planifiés, en diagrammes de séquence |
| [Choix d'architecture](Choix-d-architecture) | Les décisions importantes, les alternatives écartées et leurs conséquences |
| Modules | [domain](Module-domain) · [adapter-rest](Module-adapter-rest) · [adapter-mongo](Module-adapter-mongo) · [adapter-listener](Module-adapter-listener) · [adapter-writer](Module-adapter-writer) · [adapter-scheduler](Module-adapter-scheduler) · [application](Module-application) |
| [Tests et qualité](Tests-et-qualite) | Stratégie de test par couche, concurrence, couverture JaCoCo |
| [Limites et pistes](Limites-et-pistes) | Ce que l'application ne fait pas encore, et comment on le ferait |
| [Lien avec le cours](Lien-avec-le-cours) | Correspondance entre les notions du cours et le code |

## Lancer le projet

Seul Docker est nécessaire :

```bash
docker compose up -d --build     # MongoDB (replica set, réseau interne) + application
```

- API : `http://localhost:8080/api/v1/{clients,vehicules,contrats}`
- Documentation interactive (Swagger UI) : `http://localhost:8080/swagger-ui.html`
- Description OpenAPI 3.1 : `http://localhost:8080/v3/api-docs`

Pour développer (application lancée depuis l'IDE ou Maven, JDK 21) :

```bash
docker compose -f compose.yaml -f compose.dev.yaml up -d mongodb
mvn -pl application -am spring-boot:run
```

Tests : `mvn test` (Docker requis pour les tests Testcontainers, ignorés sinon). Couverture : `mvn clean verify`, puis ouvrir `application/target/site/jacoco-aggregate/index.html`.

## Équipe

Projet réalisé dans le cadre du cours d'architecture logicielle de l'IMT Nord Europe. Le suivi du travail est visible dans les [pull requests](https://github.com/EstebanChRo/Projet_Architecture_Logicielle/pulls?q=is%3Apr) : chaque fonctionnalité a été développée sur une branche, relue puis fusionnée.
