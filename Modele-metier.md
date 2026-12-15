L'application manipule trois entités : le **client**, le **véhicule** et le **contrat** qui les relie sur une période. Les statuts ne se saisissent jamais directement : ils changent uniquement par des **actions** (démarrer, clôturer, annuler, déclarer une panne, réparer) ou par les **traitements planifiés**.

## Entités et objets valeur

| Entité | Identifiant | Données | Unicité |
| --- | --- | --- | --- |
| `Client` | `ClientId` (UUID généré par le domaine) | nom, prénom, date de naissance, `NumPermis`, adresse | (nom, prénom, date de naissance) ; numéro de permis |
| `Vehicule` | `Immatriculation` (format SIV `AB-123-CD`, normalisé) | marque, modèle, motorisation, couleur, date d'acquisition, statut | immatriculation |
| `Contrat` | `ContractId` (UUID généré par le domaine) | client, véhicule, date de début, date de fin, statut | pas de chevauchement sur un même véhicule |

Les identifiants, l'immatriculation et le numéro de permis sont des **objets valeur** (records Java) : ils valident leur format à la construction et empêchent de confondre, par exemple, un identifiant client et un identifiant contrat.

Chaque refus métier est une **exception nommée** (`ChevauchementLocationException`, `VehiculeEnPanneException`, `ClientAvecContratsActifsException`…), toutes dérivées de `ExceptionMetier`. L'API REST les traduit en codes HTTP (voir [Module adapter-rest](Module-adapter-rest)).

## Cycle de vie d'un contrat

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE : réservation (POST /contrats)
    EN_ATTENTE --> EN_COURS : démarrage (entre dateDebut et dateFin, véhicule ni en panne ni loué)
    EN_ATTENTE --> ANNULE : annulation manuelle
    EN_ATTENTE --> ANNULE : véhicule en panne (listener ou scheduler)
    EN_ATTENTE --> ANNULE : véhicule non rendu par le contrat précédent (scheduler)
    EN_ATTENTE --> ANNULE : date de fin passée sans démarrage (scheduler)
    EN_COURS --> EN_RETARD : dateFin dépassée (scheduler)
    EN_COURS --> TERMINE : clôture
    EN_RETARD --> TERMINE : clôture
    TERMINE --> [*]
    ANNULE --> [*]
```

- Un contrat est **actif** s'il est `EN_ATTENTE`, `EN_COURS` ou `EN_RETARD`. Seul un contrat actif occupe le véhicule.
- Seul un contrat `EN_ATTENTE` est **modifiable** ou **annulable**. Un contrat `EN_COURS` ou `EN_RETARD` ne peut pas être supprimé.

## Cycle de vie d'un véhicule

```mermaid
stateDiagram-v2
    [*] --> DISPONIBLE : ajout au parc
    DISPONIBLE --> EN_LOCATION : démarrage d'un contrat
    EN_LOCATION --> DISPONIBLE : clôture du contrat
    DISPONIBLE --> EN_PANNE : déclaration de panne
    EN_LOCATION --> EN_PANNE : déclaration de panne
    EN_PANNE --> DISPONIBLE : réparation (aucun contrat en cours)
    EN_PANNE --> EN_LOCATION : réparation (un contrat est encore en cours ou en retard)
```

Une panne publie l'événement `VehiculeEnPanneEvent`, qui déclenche l'annulation des réservations en attente (voir [Flux principaux](Flux-principaux#panne-dun-véhicule)). Déclarer en panne un véhicule déjà en panne ne republie pas l'événement.

## Les règles du sujet et où elles sont appliquées

| Règle du sujet | Où elle est appliquée |
| --- | --- |
| Un client est unique par (nom, prénom, date de naissance) | `ClientValidator` + index unique composé (collation française, insensible à la casse) |
| Deux clients ne partagent pas un numéro de permis | `ClientValidator` + index unique sur `numPermis` |
| Un véhicule est unique par immatriculation | `VehiculeValidator` + immatriculation comme `_id` MongoDB |
| Un client peut louer plusieurs véhicules en même temps | aucun blocage côté client |
| Un véhicule n'est loué que par un client sur une période donnée | `ContratValidator` (chevauchement) + verrou transactionnel par véhicule |
| Un véhicule en panne ne peut pas être loué | `VehiculeValidator.validerLouable`, `ContractService.start` |
| Panne → les contrats en attente du véhicule sont annulés | événement + listener, rattrapé par le scheduler |
| Véhicule non rendu à la date de fin → contrat `EN_RETARD` | `ContratScheduler` → `markLateContracts` |
| Retard bloquant le contrat suivant → contrat suivant `ANNULE` | `ContratScheduler` → `cancelContractsWithUnreturnedVehicle` |
| *Règle ajoutée* : réservation jamais démarrée après sa date de fin → `ANNULE` | `ContratScheduler` → `cancelExpiredPendingContracts` |

## Règles de détail

- **Chevauchement** : les dates sont **inclusives**. Un contrat `EN_RETARD` occupe le véhicule **jusqu'à aujourd'hui**, pas seulement jusqu'à sa date de fin.
- **Dates** : la date de début d'un contrat est au plus tôt aujourd'hui (création et modification). La date de naissance d'un client et la date d'acquisition d'un véhicule ne sont jamais dans le futur. « Aujourd'hui » vient de la `Clock` injectée, en Europe/Paris.
- **Suppressions** : refusées pour un client ou un véhicule qui a un contrat actif, et pour un véhicule en location.
- **Retard** : la tolérance est de 0 jour. Un contrat passe `EN_RETARD` le lendemain de sa date de fin, et le contrat suivant est annulé dès son jour de début si le véhicule n'est pas rendu.

## Règle ajoutée par l'équipe

Le sujet invite à compléter les règles sur le temps qui passe. L'équipe a ajouté (PR #19) :

- **Client absent (« no-show »)** : une réservation `EN_ATTENTE` dont la date de fin est passée sans démarrage est annulée automatiquement par le scheduler. Sans cette règle, elle ne pourrait plus jamais démarrer (le démarrage est refusé après la date de fin) mais resterait active pour toujours, et bloquerait la suppression du client et du véhicule.

D'autres cas restent à trancher avec le métier : voir [Limites et pistes](Limites-et-pistes).
