Assemble le domaine et tous les adapters en une application **Spring Boot**. C'est le **seul module qui dépend de tous les autres**, et il ne contient aucune règle métier.

## Contenu

| Classe | Rôle |
| --- | --- |
| `LocationApplication` | Classe main `@SpringBootApplication`, dans le package racine `com.architecture` pour que le scan trouve les adapters |
| `config/DomainConfiguration` | Déclare les services et validators du domaine en `@Bean`, chacun exposé **sous son port IN**. Déclare aussi la `Clock` (Europe/Paris). Enveloppe `ContractService` dans `TransactionalContractUseCase` |
| `config/SchedulingConfiguration` | Active `@EnableScheduling`, désactivable par `scheduler.actif=false` |
| `config/TransactionConfiguration` | Crée l'`ExecuteurTransactionnel` et définit ce qu'est une erreur transitoire (conflit d'écriture MongoDB) |
| `transaction/TransactionalContractUseCase` | Décorateur du port `ContractUseCase` : chaque écriture s'exécute dans une transaction |
| `transaction/ExecuteurTransactionnel` | Exécute une opération en transaction et la rejoue en cas de conflit (8 tentatives au plus, attente exponentielle avec part aléatoire) |

Le détail du mécanisme transactionnel est dans [Choix d'architecture](Choix-d-architecture#8-transactions-mongodb-autour-du-port-in).

## Configuration (`application.yml`)

| Propriété | Défaut | Rôle |
| --- | --- | --- |
| `spring.data.mongodb.uri` | `mongodb://localhost:27017/location?directConnection=true` (surchargeable par `MONGODB_URI`) | Connexion MongoDB |
| `spring.data.mongodb.auto-index-creation` | `true` | Crée les index uniques au démarrage |
| `location.fuseau-horaire` | `Europe/Paris` | Fuseau de la `Clock` : fixe la « date du jour » des règles métier |
| `scheduler.actif` | `true` | Active le scheduler |
| `scheduler.contrats.intervalle` | `PT5M` | Intervalle entre deux cycles |

## Lancement et image Docker

- `docker compose up -d --build` construit l'image et démarre MongoDB (replica set `rs0`, à un nœud) puis l'application.
- Le `Dockerfile` est multi-étapes : build Maven, puis exécution sur `eclipse-temurin:21-jre-alpine`, avec un utilisateur non root. Le jar est découpé en couches pour accélérer les reconstructions.
- MongoDB n'est sur aucun port public : seul le port 8080 de l'API est exposé. `compose.dev.yaml` publie MongoDB sur `127.0.0.1` pour le développement.

## Tests (20)

- `ArchitectureTest` (ArchUnit, 6 règles) : le domaine ne dépend d'aucun framework ni adapter ; les adapters ne dépendent pas les uns des autres et passent par les ports.
- `ApplicationWiringTest` : chaque port est implémenté par le bon bean, et `ContractUseCase` est bien le décorateur transactionnel.
- `VehiculeEnPanneFlowTest` : la chaîne panne → writer → bus → listener → `ContractUseCase` dans le vrai contexte Spring.
- `ExecuteurTransactionnelTest`, `TransactionConfigurationTest` : rejeu des conflits, reconnaissance des erreurs transitoires.
- `ReservationConcurrenteIntegrationTest` : 6 réservations simultanées du même véhicule sur un vrai MongoDB ; une seule aboutit (Testcontainers).
- `LocationApplicationEndToEndTest` : API REST → MongoDB réel → panne → contrat annulé (Testcontainers).

La couverture de tous les modules est agrégée ici par JaCoCo : `mvn clean verify`, puis `application/target/site/jacoco-aggregate/index.html`.
