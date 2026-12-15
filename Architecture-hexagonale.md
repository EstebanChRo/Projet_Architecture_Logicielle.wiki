# Architecture hexagonale

Le projet sépare strictement le **métier** (les règles de location) de la **technique** (HTTP, MongoDB, Spring). Le métier ne connaît aucune technologie : il expose ce qu'il sait faire (**ports IN**) et décrit ce dont il a besoin (**ports OUT**). Les **adapters** traduisent entre ces ports et le monde extérieur.

## Pourquoi ce choix

- **Tester les règles métier seules**, sans base de données ni serveur web : les 55 tests du domaine tournent en quelques secondes avec des fausses persistances en mémoire.
- **Changer une technologie sans toucher au métier** : remplacer MongoDB par PostgreSQL ne demanderait qu'un nouvel adapter OUT ; ajouter un canal d'entrée (file de messages, serveur MCP pour un agent IA) qu'un nouvel adapter IN.
- **Rendre les dépendances lisibles** : chaque module a un rôle unique, et un mauvais import est refusé à la compilation (Maven) ou par les tests (ArchUnit).

## Les 7 modules Maven

```mermaid
flowchart TB
    APP["application<br/>(composition root)"]
    REST["adapter-rest"]
    LIS["adapter-listener"]
    SCH["adapter-scheduler"]
    MON["adapter-mongo"]
    WRI["adapter-writer"]
    DOM["domain"]
    APP --> REST & LIS & SCH & MON & WRI
    APP --> DOM
    REST --> DOM
    LIS --> DOM
    SCH --> DOM
    MON --> DOM
    WRI --> DOM
```

*Une flèche signifie « dépend de ». Toutes les dépendances pointent vers le domaine.*

| Module | Rôle | Type | Page |
| --- | --- | --- | --- |
| `domain` | Modèle, règles métier, ports IN et OUT | Cœur | [Module domain](Module-domain) |
| `adapter-rest` | API HTTP JSON (controllers, DTO, erreurs) | Adapter IN | [Module adapter-rest](Module-adapter-rest) |
| `adapter-listener` | Réagit aux événements métier | Adapter IN | [Module adapter-listener](Module-adapter-listener) |
| `adapter-scheduler` | Traitements planifiés (retards, filet de sécurité) | Adapter IN | [Module adapter-scheduler](Module-adapter-scheduler) |
| `adapter-mongo` | Persistance MongoDB | Adapter OUT | [Module adapter-mongo](Module-adapter-mongo) |
| `adapter-writer` | Publication des événements sur le bus Spring | Adapter OUT | [Module adapter-writer](Module-adapter-writer) |
| `application` | Assemble tout, configuration, transactions | Composition root | [Module application](Module-application) |

## Ports IN et ports OUT

| Port | Sens | Implémenté par | Utilisé par |
| --- | --- | --- | --- |
| `ClientUseCase` | IN | `ClientService` | adapter-rest |
| `VehiculeUseCase` | IN | `VehiculeService` | adapter-rest |
| `ContractUseCase` | IN | `ContractService`, enveloppé par `TransactionalContractUseCase` | adapter-rest, adapter-listener, adapter-scheduler |
| `ClientPersistenceProvider` | OUT | `ClientMongoPersistenceProvider` | `ClientService`, `ContractService` |
| `VehiculePersistenceProvider` | OUT | `VehiculeMongoPersistenceProvider` | `VehiculeService`, `ContractService` |
| `ContratPersistenceProvider` | OUT | `ContratMongoPersistenceProvider` | les trois services |
| `VehiculeStatutEventPublisher` | OUT | `VehiculeStatutSpringEventPublisher` | `VehiculeService` |

Les ports sont de simples interfaces Java dans le module `domain` (`com.architecture.port.in` et `com.architecture.port.out`).

## Les règles de dépendance, et comment elles sont vérifiées

1. **`domain` ne dépend de rien** : ni Spring, ni MongoDB, ni Jackson. Ses seules dépendances de production sont celles du JDK.
2. **Chaque adapter ne dépend que de `domain`**, jamais d'un autre adapter. Le writer ne connaît pas le listener : ils communiquent par le bus d'événements.
3. **Seul `application` dépend de tout**, pour assembler les pièces.
4. **Les adapters passent par les ports**, jamais par les services concrets.

Ces règles sont garanties à deux niveaux :

- **Maven** : un module ne peut importer que ce qui est déclaré dans son `pom.xml`. Un import de `adapter-mongo` dans `adapter-rest` ne compile pas.
- **ArchUnit** (`ArchitectureTest`, module `application`) : vérifie ce que Maven ne voit pas. Les services et les ports sont dans le même jar `domain`, donc Maven laisserait un adapter injecter `ContractService` au lieu de `ContractUseCase`. ArchUnit le refuse.

## Le domaine reste sans Spring

Les services du domaine n'ont **aucune annotation** (`@Service`, `@Transactional`…). Ils sont créés dans `application`, par `DomainConfiguration`, avec des méthodes `@Bean` qui leur passent les ports OUT par constructeur. Chaque bean est exposé **uniquement sous son port IN** : un adapter ne peut donc injecter que l'interface.

Même logique pour les **transactions** : plutôt que d'annoter le domaine avec `@Transactional`, l'application enveloppe `ContractService` dans un **décorateur**, `TransactionalContractUseCase`, qui ouvre la transaction autour de chaque appel (voir [Choix d'architecture](Choix-d-architecture#8-transactions-mongodb-autour-du-port-in)).

Le temps est lui aussi injecté : le domaine reçoit une `Clock` (fuseau Europe/Paris), ce qui rend toutes les règles de date testables avec une date fixe.
