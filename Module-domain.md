Le cœur hexagonal : le modèle et toutes les règles métier de la location. **Il ne dépend d'aucun framework** : ni Spring, ni MongoDB, ni API REST. Ses dépendances de production se limitent au JDK ; les tests utilisent JUnit 5.

## Contenu

| Package | Contenu |
| --- | --- |
| `model` | Entités `Client`, `Vehicule`, `Contrat` ; objets valeur `ClientId`, `ContractId`, `Immatriculation`, `NumPermis` ; énumérations `StatutVehicule`, `StatutContrat` |
| `port.in` | `ClientUseCase`, `VehiculeUseCase`, `ContractUseCase` : ce que le domaine propose aux adapters entrants |
| `port.out` | `ClientPersistenceProvider`, `VehiculePersistenceProvider`, `ContratPersistenceProvider`, `VehiculeStatutEventPublisher` : ce dont le domaine a besoin |
| `service` | `ClientService`, `VehiculeService`, `ContractService` : implémentent les ports IN en coordonnant modèle, validators et ports OUT |
| `validation` | `ClientValidator`, `VehiculeValidator`, `ContratValidator` : unicité, louabilité, chevauchement des périodes |
| `event` | `VehiculeEnPanneEvent` : record publié lors d'une panne |
| `exception` | `ExceptionMetier` et 12 exceptions métier nommées qui en dérivent |

## Points clés

- **Les entités protègent leurs transitions.** Un `Contrat` ne passe `EN_COURS` que depuis `EN_ATTENTE` ; un `Vehicule` ne se loue pas s'il est `EN_PANNE`. Les services ne peuvent pas contourner ces règles.
- **Les validators portent les règles transverses**, celles qui demandent de regarder d'autres objets : doublons de client, chevauchement avec les autres contrats du véhicule.
- **Les traitements planifiés sont idempotents** : relancer `markLateContracts` ou une annulation ne modifie pas des contrats déjà traités.
- **Le temps est injecté** par une `Clock`, ce qui rend les règles de date déterministes dans les tests.
- **La concurrence est déclarée, pas implémentée** : `VehiculePersistenceProvider.verrouillerPourReservation` exprime le besoin (« une seule réservation à la fois sur ce véhicule ») ; c'est l'adapter MongoDB qui le réalise. Voir [Choix d'architecture](Choix-d-architecture#8-transactions-mongodb-autour-du-port-in).

## Tests (57)

- `ValueObjectsTest`, `EntitesIdentityTest`, `ExceptionsMetierTest` : objets valeur, identité des entités, exceptions.
- `ClientAndVehiculeValidatorTest`, `ContratValidatorTest` : unicité, louabilité, chevauchements.
- `DomainServicesTest` : tous les cas d'utilisation, avec des persistances et un publisher en mémoire, et une `Clock` fixe.
- `VehiculeEnPanneEventTest` : validation et comportement de l'événement.
