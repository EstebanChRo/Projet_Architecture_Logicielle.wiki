# Choix d'architecture

Cette page recense les décisions importantes du projet. Pour chacune : le problème posé, la solution retenue, les alternatives écartées et ce que le choix implique.

| # | Décision | En une phrase |
| --- | --- | --- |
| 1 | [Hexagonal en modules Maven](#1-architecture-hexagonale-en-modules-maven) | Les règles de dépendance sont imposées par la compilation et par ArchUnit |
| 2 | [Domaine sans framework](#2-un-domaine-sans-framework) | Les services sont déclarés dans `application`, exposés sous leur port |
| 3 | [Objets valeur et `Clock`](#3-objets-valeur-et-temps-injecté) | Formats validés à la construction, dates testables |
| 4 | [MongoDB](#4-mongodb-pour-la-persistance) | Persistance documentaire, contraintes par index uniques |
| 5 | [Statuts changés par des actions](#5-des-actions-plutôt-que-des-statuts-modifiables) | `POST /contrats/{id}/demarrage` plutôt que `PUT statut` |
| 6 | [Événement de panne synchrone](#6-un-événement-pour-la-panne-sur-un-bus-en-mémoire) | Découple véhicules et contrats, sans broker |
| 7 | [Filet de sécurité planifié](#7-un-filet-de-sécurité-dans-le-scheduler) | Le scheduler rattrape un listener en échec |
| 8 | [Transactions autour du port IN](#8-transactions-mongodb-autour-du-port-in) | Pas de double réservation, démarrage et clôture atomiques |
| 9 | [Erreurs Problem Details](#9-erreurs-au-format-problem-details) | Codes HTTP cohérents et code d'erreur métier lisible |
| 10 | [Conteneurs isolés](#10-conteneurs-et-isolation-réseau) | Une commande pour tout lancer, MongoDB jamais exposé |

---

## 1. Architecture hexagonale en modules Maven

**Contexte.** Le sujet demande une architecture hexagonale. Rangée dans un seul projet, l'organisation en packages ne serait qu'une convention : rien n'empêcherait un controller d'appeler directement un repository.

**Décision.** Un module Maven par hexagone ou adapter (7 au total). Chaque `pom.xml` ne déclare que les dépendances autorisées. `ArchitectureTest` (ArchUnit) complète ce que Maven ne voit pas, comme l'injection d'un service concret au lieu de son port.

**Alternatives écartées.** Un module unique découpé en packages, plus simple mais sans garantie. Des modules Java (JPMS), plus stricts mais lourds à configurer avec Spring.

**Conséquences.** Un mauvais import ne compile pas. En contrepartie, il y a plus de fichiers de build, et le module `application` doit tout assembler.

## 2. Un domaine sans framework

**Contexte.** Si les services portent `@Service` ou `@Transactional`, le domaine dépend de Spring et ne peut plus être testé seul.

**Décision.** Les services et validators sont du Java pur. `DomainConfiguration` (module `application`) les instancie avec des méthodes `@Bean` et leur passe les ports OUT par constructeur. Chaque bean est déclaré avec le **type de son port IN**, pas celui de la classe concrète.

**Conséquences.** Les tests du domaine utilisent des persistances en mémoire et tournent en quelques secondes. Le câblage est explicite et vérifié par `ApplicationWiringTest`.

## 3. Objets valeur et temps injecté

**Contexte.** Une immatriculation, un numéro de permis ou un identifiant ne sont pas de simples chaînes : ils ont un format, et on ne doit pas pouvoir les confondre. Les règles de retard et de date dépendent de « aujourd'hui ».

**Décision.** Des records (`Immatriculation`, `NumPermis`, `ClientId`, `ContractId`) valident leur format à la construction. Le domaine génère lui-même les identifiants (UUID). Le temps vient d'une `Clock` injectée, réglée sur Europe/Paris.

**Conséquences.** Une donnée invalide est refusée dès son entrée dans le domaine. Les tests fixent la date (`Clock.fixed`) et sont reproductibles. Seules les plaques au format SIV sont acceptées : les anciennes plaques FNI sont refusées.

## 4. MongoDB pour la persistance

**Contexte.** Il faut stocker trois agrégats simples, sans jointures complexes. Les contraintes d'unicité du sujet doivent tenir même si deux requêtes arrivent en même temps.

**Décision.** MongoDB 7, via Spring Data. Les contraintes d'unicité sont doublées d'**index uniques** : le domaine vérifie d'abord, et la base garantit en dernier recours. L'immatriculation sert de clé primaire (`_id`) des véhicules.

**Alternatives écartées.** Une base relationnelle (PostgreSQL), plus naturelle pour les relations client–contrat–véhicule et pour les transactions. Elle aurait été tout aussi compatible avec l'hexagonal : seul `adapter-mongo` changerait.

**Conséquences.** Les dates sont stockées en chaînes ISO-8601 et les statuts par leur nom. Les transactions exigent un **replica set** (voir la décision 8).

## 5. Des actions plutôt que des statuts modifiables

**Contexte.** Si le client de l'API peut écrire `"statut": "TERMINE"` dans un `PUT`, il peut contourner toutes les règles de transition.

**Décision.** Les statuts ne sont jamais saisis. Ils changent par des sous-ressources d'action : `POST /contrats/{id}/demarrage`, `/cloture`, `/annulation`, `POST /vehicules/{immat}/panne`, `/reparation`. Un `PUT` ne modifie que les données descriptives.

**Conséquences.** Chaque transition passe par une méthode du domaine qui vérifie ses conditions. L'API est un peu moins « CRUD pur », mais elle reflète le vocabulaire métier.

## 6. Un événement pour la panne, sur un bus en mémoire

**Contexte.** Une panne de véhicule doit annuler des contrats. Si `VehiculeService` appelait directement `ContractService`, les deux services seraient couplés.

**Décision.** `VehiculeService` publie un `VehiculeEnPanneEvent` (un record du domaine) par le port `VehiculeStatutEventPublisher`. `adapter-writer` le pose sur le bus d'événements de Spring, et `adapter-listener` le reçoit et appelle `ContractUseCase`. L'exécution est **synchrone** : quand l'API répond, les réservations sont déjà annulées.

**Alternatives écartées.**
- Un broker (Kafka, RabbitMQ) : durable et adapté à plusieurs instances, mais disproportionné pour ce projet.
- `@Async` : la réponse HTTP arriverait avant l'annulation, et une erreur serait silencieuse.

**Conséquences.** Le writer et le listener ne se connaissent pas. En revanche, le bus est en mémoire : si l'application s'arrête au mauvais moment, l'événement est perdu. Le cours recommande une file de rejet ; ici, c'est le filet de sécurité de la décision 7 qui compense.

## 7. Un filet de sécurité dans le scheduler

**Contexte.** Si le listener échoue, le véhicule est déjà `EN_PANNE`, mais ses réservations ne sont pas annulées. Redéclarer la panne ne republie pas l'événement.

**Décision.** À chaque cycle, le scheduler appelle aussi `cancelPendingContractsOfDamagedVehicles`, qui annule les réservations de tous les véhicules en panne. Une annulation faite à ce moment-là est journalisée en `WARN`, car elle révèle un échec du listener.

**Conséquences.** Le système revient à un état cohérent en 5 minutes au plus. L'opération étant idempotente, la rejouer ne casse rien.

## 8. Transactions MongoDB autour du port IN

**Contexte.** L'audit du projet a montré deux défauts :
- **Double réservation** : la règle « pas de chevauchement » se vérifie en deux temps (lire les contrats du véhicule, puis enregistrer). Deux réservations simultanées passaient toutes les deux.
- **Écritures non atomiques** : le démarrage et la clôture enregistrent le contrat puis le véhicule. Une panne entre les deux laissait un état incohérent, par exemple un contrat terminé avec un véhicule toujours en location.

**Décision** (PR #18).
- MongoDB tourne en **replica set à un nœud** (`rs0`, initialisé par le healthcheck de `compose.yaml`), condition pour avoir des transactions.
- `TransactionalContractUseCase` (module `application`) est un **décorateur** du port IN : il exécute chaque opération d'écriture de `ContractService` dans une transaction. Le domaine ne voit ni Spring ni MongoDB.
- Avant de vérifier les chevauchements, le domaine appelle `VehiculePersistenceProvider.verrouillerPourReservation`. L'adapter MongoDB écrit alors sur le document du véhicule : deux transactions sur le même véhicule entrent en conflit, et une seule passe.
- `ExecuteurTransactionnel` **rejoue** la transaction perdante (8 tentatives au plus, attente exponentielle avec part aléatoire). Au second passage, elle voit le contrat de la première et est refusée pour chevauchement.

**Alternatives écartées.**
- `@Transactional` sur les services : simple, mais il ferait dépendre le domaine de Spring.
- Un verrou Java en mémoire (PR #21) : protège une seule instance de l'application, pas plusieurs.
- Une collection « un document par véhicule et par jour réservé » avec index unique : robuste, mais elle change le modèle de données.

**Conséquences.** Pas de double réservation, même avec plusieurs instances. Le démarrage et la clôture sont atomiques. Le test `ReservationConcurrenteIntegrationTest` le prouve contre un vrai MongoDB. Le revers : il faut un replica set, et seul `ContractUseCase` est transactionnel (`VehiculeUseCase` et `ClientUseCase` ne le sont pas).

## 9. Erreurs au format Problem Details

**Contexte.** Le client de l'API doit savoir pourquoi une requête est refusée, avec un code HTTP cohérent.

**Décision.** `RestExceptionHandler` traduit chaque exception en réponse **Problem Details (RFC 9457)**, avec une propriété `code` qui donne le type d'erreur métier :

| Code HTTP | Cas |
| --- | --- |
| 400 | Requête mal formée, champ manquant ou invalide (le détail est dans `erreurs`) |
| 404 | Ressource introuvable |
| 409 | Conflit : doublon (client, permis, immatriculation), chevauchement, suppression d'une ressource liée à des contrats actifs |
| 422 | Une règle métier refuse l'opération (véhicule en panne, transition interdite…) |
| 500 | Erreur inattendue, journalisée sans détail technique dans la réponse |

**Conséquences.** Le domaine lève des exceptions métier sans rien savoir du HTTP ; la traduction est concentrée dans l'adapter REST.

## 10. Conteneurs et isolation réseau

**Décision.** Un `Dockerfile` multi-étapes construit l'application avec Maven, puis l'exécute sur une image JRE légère, avec un utilisateur non root. `compose.yaml` démarre MongoDB puis l'application. MongoDB n'est sur aucun port public : il est seulement sur un réseau interne partagé avec l'application, et seule l'API est exposée (port 8080).

**Conséquences.** `docker compose up -d --build` suffit pour tout lancer. Pour développer, `compose.dev.yaml` expose MongoDB uniquement sur `127.0.0.1`.
