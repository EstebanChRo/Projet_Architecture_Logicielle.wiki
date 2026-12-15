L'application couvre toutes les règles du sujet. Cette page liste ce qu'elle ne fait pas encore, et comment l'équipe le traiterait.

## Cas métier non tranchés

Le sujet invite à compléter les règles. Ces cas demandent une décision du métier avant d'être codés :

| Cas | Situation actuelle | Piste |
| --- | --- | --- |
| Client absent (« no-show ») | Une réservation jamais démarrée reste `EN_ATTENTE` et bloque la suppression du client et du véhicule | Annulation automatique après la date de fin : proposée dans la PR #19 |
| Panne pendant une location | Le contrat `EN_COURS` est conservé, une alerte est journalisée | Véhicule de remplacement, ou clôture anticipée avec dédommagement |
| Délai de grâce | Le contrat suivant est annulé dès son jour de début si le véhicule n'est pas rendu | Délai configurable avant l'annulation |
| Historique | Supprimer un client ou un véhicule qui n'a que des contrats terminés laisse ces contrats sans référence | Suppression logique (archivage), ou refus dès qu'un historique existe |
| Âge et permis | Rien n'empêche de louer à un mineur ou avec un permis récent | Règles d'âge minimal et d'ancienneté du permis dans `ClientValidator` |
| Prolongation | Un contrat en cours ne peut pas être prolongé | Action `POST /contrats/{id}/prolongation`, avec contrôle du chevauchement |

## Limites techniques assumées

- **Bus d'événements en mémoire** : si l'application s'arrête entre l'enregistrement de la panne et l'annulation, l'événement est perdu. Le scheduler rattrape en 5 minutes au plus. Pour plusieurs instances ou une garantie forte, il faudrait un broker (Kafka, RabbitMQ) avec une file de rejet, ou le pattern « outbox ».
- **Scheduler sur une seule instance** : il ne se coordonne pas entre instances. Avec plusieurs instances, on le désactive sur les secondaires (`scheduler.actif=false`) ou on ajoute un verrou distribué (ShedLock).
- **Transactions limitées aux contrats** : seul `ContractUseCase` est transactionnel. La déclaration de panne et la suppression d'un client ou d'un véhicule ne le sont pas.
- **Replica set obligatoire** : les transactions MongoDB l'exigent. En local, un replica set à un nœud suffit.
- **Pas d'authentification** : l'API expose des données personnelles (permis, date de naissance, adresse). Le sujet ne le demande pas, mais une mise en production exigerait un jeton (OAuth2 / JWT, via Spring Security).
- **API REST de niveau 2 (Richardson)** : ressources, verbes et codes HTTP sont utilisés correctement, mais les réponses ne contiennent pas de liens vers les ressources liées (HATEOAS). Les listes ne sont pas paginées.
- **Immatriculations** : seul le format SIV (`AB-123-CD`) est accepté. Les anciennes plaques FNI sont refusées.

## Questions probables, et éléments de réponse

| Question | Réponse |
| --- | --- |
| Pourquoi l'hexagonal ? | Les règles métier sont testables sans base ni serveur, les technologies sont remplaçables, et les dépendances sont vérifiées par Maven et ArchUnit |
| Que se passe-t-il si deux personnes réservent en même temps ? | Transaction MongoDB par véhicule, rejouée en cas de conflit : une seule réservation passe, l'autre reçoit un `409`. Prouvé par `ReservationConcurrenteIntegrationTest` |
| Pourquoi un événement pour la panne ? | Pour découpler le service véhicule des contrats. Le scheduler rattrape un listener en échec |
| Pourquoi pas `@Transactional` sur les services ? | Le domaine dépendrait de Spring. Le décorateur pose la transaction autour du port, dans `application` |
| Pourquoi MongoDB ? | Trois agrégats simples, index uniques pour les contraintes. Une base relationnelle aurait aussi convenu : seul `adapter-mongo` changerait |
| Et avec plusieurs instances ? | Les réservations restent sûres (verrou dans la base). Le bus en mémoire et le scheduler sont les deux points à faire évoluer |
