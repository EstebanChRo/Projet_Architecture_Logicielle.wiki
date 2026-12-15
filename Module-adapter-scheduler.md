Déclenche **périodiquement** les traitements de contrats liés au temps qui passe. Il appelle uniquement le port `ContractUseCase` : ni règle métier, ni accès à la persistance.

Dépendances : `domain`, Spring Context. L'activation de `@EnableScheduling` appartient au module `application`.

## `ContratScheduler`

Chaque cycle enchaîne trois étapes indépendantes : si l'une échoue, les autres s'exécutent quand même.

1. **Le temps qui passe**
   1. `markLateContracts` : les contrats `EN_COURS` dont la date de fin est passée deviennent `EN_RETARD`.
   2. `cancelContractsWithUnreturnedVehicle` : les contrats `EN_ATTENTE` qui ne peuvent pas démarrer, parce que le véhicule n'a pas été rendu, deviennent `ANNULE`.
2. **Réservations expirées** (PR #19) : `cancelExpiredPendingContracts` annule les contrats `EN_ATTENTE` jamais démarrés dont la date de fin est passée (client absent, « no-show »). Une annulation faite ici est journalisée en `INFO`.
3. **Filet de sécurité « panne »** : `cancelPendingContractsOfDamagedVehicles` annule les contrats `EN_ATTENTE` des véhicules `EN_PANNE` que le listener n'a pas traités. Une annulation faite ici est journalisée en `WARN`.

L'ordre de l'étape 1 compte : le second traitement doit voir les contrats que le premier vient de passer `EN_RETARD`.

## Choix techniques

- **Intervalle** : `scheduler.contrats.intervalle`, au format ISO-8601, `PT5M` par défaut.
- **`fixedDelay`** : le délai court à partir de la fin d'un cycle. Deux cycles ne se chevauchent jamais sur une même instance.
- **Erreurs** : une exception est journalisée en `ERROR` et n'est pas relancée. Le cycle suivant réessaie.
- **Idempotence** : garantie par le domaine. Relancer un cycle ne retraite pas les contrats déjà traités.
- **Plusieurs instances** : le scheduler ne se coordonne pas entre instances. On le désactive sur les instances secondaires avec `scheduler.actif=false`.

## Tests (10)

- `ContratSchedulerTest` : ordre des appels des trois étapes, indépendance des étapes, gestion des erreurs, reprise au cycle suivant (Mockito).
- `ContratSchedulerIntegrationTest` : exécution périodique réelle dans un contexte Spring minimal (Awaitility).
- `ContratSchedulerIdempotenceTest` : cycles répétés avec le vrai `ContractService`, des persistances en mémoire et une `Clock` fixe ; aucun enregistrement supplémentaire après le premier cycle.
