Implémente le port `VehiculeStatutEventPublisher` du domaine : il publie les événements sur le **bus d'événements Spring en mémoire** (`ApplicationEventPublisher`), sans broker externe. Il ne connaît pas les listeners qui consomment les événements.

Dépendances : `domain`, Spring Context.

## `VehiculeStatutSpringEventPublisher`

1. `VehiculeService.declareDamaged` enregistre le véhicule `EN_PANNE`, puis appelle `publish` sur le port.
2. L'adapter publie le `VehiculeEnPanneEvent` tel quel : c'est un record du domaine, sans sérialisation.
3. Les listeners abonnés s'exécutent **avant** le retour de `publish`.

## Choix techniques

- **Synchrone** : quand `declareDamaged` rend la main, les réservations sont déjà annulées.
- **Erreurs** : une exception levée par un listener est journalisée avec l'immatriculation, puis relancée telle quelle.
- **Remplaçable** : pour passer à un vrai broker (Kafka, RabbitMQ), il suffirait d'un autre adapter implémentant le même port. Le domaine ne changerait pas.

## Tests (5)

- `VehiculeStatutSpringEventPublisherTest` : publication de l'événement, propagation des erreurs, refus d'un événement nul (Mockito).
- `VehiculeStatutSpringEventPublisherIntegrationTest` : dans un contexte Spring minimal, un listener reçoit l'événement dans le même fil, et son exception remonte à l'émetteur.
