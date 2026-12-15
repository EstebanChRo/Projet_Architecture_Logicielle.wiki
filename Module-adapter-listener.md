Reçoit les **événements métier** publiés sur le bus d'événements Spring et délègue leur traitement aux **ports IN**. Il ne connaît pas le module `adapter-writer` qui publie les événements.

Dépendances : `domain`, Spring Context.

## `VehiculeEnPanneEventListener`

1. `VehiculeService.declareDamaged` passe le véhicule `EN_PANNE` et publie `VehiculeEnPanneEvent`.
2. Le listener (`@EventListener`) reçoit l'événement et appelle `ContractUseCase.cancelPendingContractsOfDamagedVehicle`.
3. Le domaine annule les contrats `EN_ATTENTE` du véhicule ; les contrats `EN_COURS` et `EN_RETARD` sont conservés.
4. Si une location en cours est touchée (`impacteUneLocationEnCours()`), le listener journalise une alerte.

Aucune règle métier n'est dans le listener : le choix des contrats, l'idempotence et la vérification que le véhicule est toujours en panne sont faits dans `ContractService`.

## Choix techniques

- **Synchrone** (pas de `@Async`) : la réaction s'exécute dans le même fil que la déclaration de panne. La réponse de l'API reflète donc l'état final.
- **Erreurs** : une exception est journalisée puis relancée telle quelle, pour que l'appelant garde le type d'erreur métier.
- **Transaction** : l'annulation passe par `ContractUseCase`, qui est transactionnel. La déclaration de panne elle-même ne l'est pas : si le listener échoue, le véhicule reste `EN_PANNE` et le [scheduler](Module-adapter-scheduler) rattrape les annulations.

Le flux complet est dessiné dans [Flux principaux](Flux-principaux#panne-dun-véhicule).

## Tests (5)

- `VehiculeEnPanneEventListenerTest` : délégation au port (Mockito), propagation des erreurs.
- `VehiculeEnPanneEventListenerIntegrationTest` : un événement publié atteint le listener dans un contexte Spring minimal.
