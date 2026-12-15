# Lien avec le cours

Cette page relie chaque notion du cours d'architecture logicielle à son application dans le projet, et signale les écarts assumés.

## Architecture hexagonale

| Notion du cours | Dans le projet |
| --- | --- |
| Le domaine est indépendant de la technique et testable seul | Module `domain` sans framework ; vérifié par `ArchitectureTest` ; 55 tests en Java pur |
| Ports IN : ce que le domaine propose | `ClientUseCase`, `VehiculeUseCase`, `ContractUseCase` |
| Ports OUT : ce dont le domaine a besoin | 3 `PersistenceProvider` et `VehiculeStatutEventPublisher` |
| Adapters IN (REST, lecteurs d'événements, batchs) | `adapter-rest`, `adapter-listener`, `adapter-scheduler` |
| Adapters OUT | `adapter-mongo`, `adapter-writer` |
| Mappers entre les modèles de chaque couche | `*RestMapper` (DTO ↔ domaine), `*EntityMapper` (domaine ↔ documents MongoDB) |
| L'application assemble les pièces | `DomainConfiguration`, seul endroit qui connaît les implémentations |

## Événements

| Notion du cours | Dans le projet |
| --- | --- |
| Un événement est un objet simple et frugal | `VehiculeEnPanneEvent` : un record avec l'immatriculation, le statut précédent et la date |
| Le producteur ne connaît pas le consommateur | `adapter-writer` et `adapter-listener` ne dépendent pas l'un de l'autre |
| Ne pas acquitter un événement non traité ; file de rejet | **Écart assumé** : bus en mémoire sans rejeu. Le scheduler joue le rôle de rattrapage (voir [Choix d'architecture](Choix-d-architecture#7-un-filet-de-sécurité-dans-le-scheduler)) |

## API REST

| Règle du cours | Dans le projet |
| --- | --- |
| URI qui désignent des ressources, au pluriel | `/api/v1/clients`, `/vehicules`, `/contrats` |
| Verbes HTTP selon l'action | `GET`, `POST`, `PUT`, `DELETE` ; les transitions par des sous-ressources d'action |
| Codes de retour significatifs | `201` + `Location`, `204`, `400`, `404`, `409`, `422` |
| Liens entre ressources (HATEOAS) | **Non fait** : l'API est au niveau 2 du modèle de Richardson |
| Authentification par jeton | **Non fait**, hors du périmètre du sujet |

## Tests

| Notion du cours | Dans le projet |
| --- | --- |
| Tests unitaires avec doublures | Domaine avec persistances en mémoire ; controllers et adapters avec Mockito |
| Tests d'intégration en simulant les dépendances externes | **Écart assumé** : Testcontainers lance un vrai MongoDB, plus réaliste, mais qui exige Docker |

## Design patterns présents dans le code

| Pattern | Où |
| --- | --- |
| **Adapter** | Chaque adapter OUT rend MongoDB ou le bus Spring compatibles avec une interface du domaine |
| **Decorator** | `TransactionalContractUseCase` ajoute les transactions autour de `ContractService` sans le modifier |
| **Observer** | Publication de `VehiculeEnPanneEvent` et réaction du listener |
| **Factory** | `ClientId.generate()`, `ContractId.generate()` |
| **Strategy** | Un port OUT accepte plusieurs implémentations interchangeables : MongoDB en production, en mémoire dans les tests |
| **Singleton** | Chaque bean Spring n'existe qu'en un exemplaire |
