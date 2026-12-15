Trois mécanismes font vivre les contrats : les **appels de l'API**, l'**événement de panne** et le **scheduler**. Cette page les suit pas à pas, à travers les modules.

## Réservation d'un véhicule

La réservation est le cas le plus délicat : deux clients peuvent demander le même véhicule au même moment. La vérification du chevauchement et l'enregistrement se font donc dans **une transaction MongoDB**, sérialisée par véhicule.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client HTTP
    participant R as ContratController<br/>(adapter-rest)
    participant T as TransactionalContractUseCase<br/>(application)
    participant S as ContractService<br/>(domain)
    participant V as VehiculeMongoPersistenceProvider<br/>(adapter-mongo)
    participant K as ContratMongoPersistenceProvider<br/>(adapter-mongo)
    C->>R: POST /api/v1/contrats
    R->>T: create(contrat)
    T->>T: ouvre une transaction
    T->>S: create(contrat)
    S->>S: date de début ≥ aujourd'hui, client et véhicule existent, véhicule louable
    S->>V: verrouillerPourReservation(immatriculation)
    Note over V: écrit sur le document du véhicule :<br/>une 2e transaction sur le même véhicule<br/>entre en conflit (WriteConflict)
    S->>K: findByVehiculeId(immatriculation)
    S->>S: aucun chevauchement avec un contrat actif ?
    S->>K: save(contrat EN_ATTENTE)
    T->>T: valide la transaction
    T-->>R: contrat créé
    R-->>C: 201 Created + Location
```

**Si deux réservations arrivent en même temps**, la seconde transaction échoue sur le conflit d'écriture (étape 6). `ExecuteurTransactionnel` la **rejoue entièrement**, avec une attente aléatoire croissante. Au second passage, elle voit le contrat de la première et est refusée par la règle de chevauchement (`409 Conflict`). Le test `ReservationConcurrenteIntegrationTest` lance 6 réservations simultanées et vérifie qu'une seule aboutit.

Le **démarrage** et la **clôture** passent par le même décorateur : le contrat et le véhicule sont enregistrés ensemble, ou pas du tout.

## Panne d'un véhicule

La panne est déclarée sur le véhicule, mais ce sont les **contrats** qui doivent réagir. Plutôt que de faire dépendre le service véhicule des contrats, le domaine publie un **événement**.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client HTTP
    participant R as VehiculeController<br/>(adapter-rest)
    participant VS as VehiculeService<br/>(domain)
    participant W as VehiculeStatutSpringEventPublisher<br/>(adapter-writer)
    participant L as VehiculeEnPanneEventListener<br/>(adapter-listener)
    participant CU as ContractUseCase<br/>(domain, transactionnel)
    C->>R: POST /vehicules/{immat}/panne
    R->>VS: declareDamaged(immat)
    VS->>VS: véhicule → EN_PANNE, enregistré
    VS->>W: publish(VehiculeEnPanneEvent)
    W->>L: bus Spring, même fil d'exécution
    L->>CU: cancelPendingContractsOfDamagedVehicle(immat)
    CU->>CU: contrats EN_ATTENTE → ANNULE<br/>(EN_COURS / EN_RETARD conservés)
    L-->>W: fin du traitement
    W-->>VS: retour de publish
    VS-->>R: véhicule EN_PANNE
    R-->>C: 200 OK
```

- **Synchrone** : le listener s'exécute dans le même fil, avant le retour de `publish`. Quand l'API répond, les réservations sont déjà annulées.
- **Découplage** : `adapter-writer` ne connaît pas `adapter-listener`. On pourrait remplacer le bus Spring par une file de messages sans toucher au domaine.
- **Si le listener échoue**, le véhicule est déjà enregistré `EN_PANNE`, mais les réservations ne sont pas annulées. Le **scheduler** les rattrape au cycle suivant (voir ci-dessous) et le journalise en `WARN`.
- Une location **déjà en cours** n'est pas annulée. L'événement le signale (`impacteUneLocationEnCours()`) et le listener écrit une alerte dans les logs.

## Traitements planifiés

`ContratScheduler` tourne toutes les 5 minutes (`scheduler.contrats.intervalle`, `PT5M` par défaut). Chaque cycle enchaîne des étapes **indépendantes** : si l'une échoue, les autres s'exécutent quand même.

```mermaid
flowchart TB
    START(["Cycle du scheduler"]) --> A
    subgraph E1["Étape 1 : le temps qui passe"]
        A["markLateContracts<br/>EN_COURS dont la date de fin est passée → EN_RETARD"]
        B["cancelContractsWithUnreturnedVehicle<br/>EN_ATTENTE bloqués par un retard → ANNULE"]
        A --> B
    end
    B --> X
    subgraph E2["Étape 2 : réservations expirées"]
        X["cancelExpiredPendingContracts<br/>EN_ATTENTE dont la date de fin est passée → ANNULE"]
    end
    X --> D
    subgraph E3["Étape 3 : filet de sécurité « panne »"]
        D["cancelPendingContractsOfDamagedVehicles<br/>EN_ATTENTE d'un véhicule EN_PANNE → ANNULE"]
    end
```

- **L'ordre compte** dans l'étape 1 : un contrat doit d'abord passer `EN_RETARD` pour que le contrat suivant soit annulé.
- **Idempotence** : relancer un cycle ne modifie rien de plus. C'est garanti par le domaine, pas par le scheduler (test `ContratSchedulerIdempotenceTest`).
- `fixedDelay` : un cycle ne démarre qu'après la fin du précédent, donc deux cycles ne se chevauchent jamais sur une même instance.
- L'étape 2 (PR #19) annule les réservations jamais démarrées dont la période est passée (client absent). Elle est décrite dans [Modèle métier](Modele-metier#règle-ajoutée-par-léquipe).
