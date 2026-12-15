Le projet compte **151 tests**, répartis par module. Chaque couche est testée avec l'outil le plus léger possible : le domaine seul en Java pur, les adapters avec des doublures, et quelques tests de bout en bout sur un vrai MongoDB.

## Répartition

| Module | Tests | Technique principale |
| --- | --- | --- |
| [domain](Module-domain) | 57 | JUnit 5, persistances en mémoire, `Clock` fixe |
| [adapter-rest](Module-adapter-rest) | 41 | `@WebMvcTest`, ports mockés (`@MockitoBean`) |
| [adapter-mongo](Module-adapter-mongo) | 13 | Mappers en Java pur, providers avec repositories simulés, Testcontainers |
| [adapter-listener](Module-adapter-listener) | 5 | Mockito, contexte Spring minimal |
| [adapter-writer](Module-adapter-writer) | 5 | Mockito, contexte Spring minimal |
| [adapter-scheduler](Module-adapter-scheduler) | 10 | Mockito, Awaitility, vrai `ContractService` avec persistances en mémoire |
| [application](Module-application) | 20 | ArchUnit (6 règles), contexte Spring complet, Testcontainers |

## Stratégie par niveau

```mermaid
flowchart TB
    E2E["Bout en bout (Testcontainers)<br/>API → MongoDB réel → panne → annulation<br/>6 réservations simultanées : une seule aboutit"]
    INT["Intégration<br/>contexte Spring : câblage, bus d'événements, scheduler<br/>persistance MongoDB réelle"]
    UNIT["Unitaires<br/>règles métier en Java pur, controllers, mappers, adapters"]
    ARCH["Architecture (ArchUnit)<br/>règles de dépendance entre modules"]
    E2E --- INT --- UNIT
    ARCH -.-> UNIT
```

- **Unitaires du domaine** : les ports OUT sont remplacés par des implémentations en mémoire écrites dans les tests. On teste les vraies règles, sans mock du domaine ni base de données.
- **Adapters** : les ports IN sont mockés. On vérifie la traduction (DTO, codes HTTP, documents MongoDB), pas les règles métier.
- **Intégration** : un contexte Spring vérifie ce qu'un test unitaire ne voit pas, comme le câblage des beans ou la livraison d'un événement par le bus.
- **Bout en bout** : `LocationApplicationEndToEndTest` et `ReservationConcurrenteIntegrationTest` démarrent un vrai MongoDB en replica set dans Docker (Testcontainers). Ils sont ignorés automatiquement si Docker n'est pas disponible.
- **Architecture** : `ArchitectureTest` fait échouer le build si une règle de dépendance est violée.

## Cas difficiles couverts

| Risque | Test |
| --- | --- |
| Deux réservations simultanées du même véhicule | `ReservationConcurrenteIntegrationTest` (6 en parallèle, une seule acceptée) |
| Conflit transactionnel mal reconnu ou non rejoué | `ExecuteurTransactionnelTest`, `TransactionConfigurationTest` |
| Scheduler relancé plusieurs fois | `ContratSchedulerIdempotenceTest` (aucune écriture après le premier cycle) |
| Listener en échec après une panne | `ContratSchedulerIdempotenceTest` (le filet de sécurité rattrape) |
| Erreur dans une étape du scheduler | `ContratSchedulerTest` (les autres étapes s'exécutent quand même) |
| Réservation jamais démarrée (client absent) | `DomainServicesTest`, `ContratSchedulerIdempotenceTest` (annulée une seule fois) |
| Règles de date selon le jour | `DomainServicesTest` avec `Clock.fixed` |
| Doublons malgré la vérification du domaine | `MongoPersistenceIntegrationTest` (index uniques) |

## Lancer les tests et la couverture

```bash
mvn test                 # tous les tests (Docker requis pour Testcontainers)
mvn -pl domain test      # le domaine seul, en quelques secondes
mvn clean verify         # tests + rapport de couverture JaCoCo agrégé
```

Le rapport de couverture se trouve dans `application/target/site/jacoco-aggregate/index.html`. Le module `application` est le seul qui dépend de tous les autres : c'est donc là que JaCoCo rassemble les mesures de chaque module.
