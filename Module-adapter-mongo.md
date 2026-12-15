Implémente les **ports de persistance** du domaine avec Spring Data MongoDB. Il convertit les objets du domaine en documents et inversement ; les règles métier restent dans `domain`.

Dépendances : `domain`, `spring-boot-starter-data-mongodb`.

## Collections

| Collection | Identifiant (`_id`) | Contenu |
| --- | --- | --- |
| `clients` | UUID | identité, date de naissance, numéro de permis, adresse |
| `vehicules` | immatriculation | caractéristiques, date d'acquisition, statut |
| `contrats` | UUID | identifiants client et véhicule, dates, statut |

Les dates sont stockées en chaînes ISO-8601 et les statuts par leur nom d'enum.

## Organisation

| Package | Rôle |
| --- | --- |
| `entities` | Documents MongoDB (`ClientEntity`, `VehiculeEntity`, `ContratEntity`), avec la déclaration des index |
| `mapper` | Conversions entité ↔ objet du domaine : les entités Mongo ne sortent jamais du module |
| `repositories` | Interfaces Spring Data |
| `providers` | Implémentations des ports OUT (`ClientMongoPersistenceProvider`, etc.), exposées sous l'interface du port |
| `config` | `MongoTransactionConfiguration` : déclare le gestionnaire de transactions MongoDB |

## Contraintes et concurrence

- **Unicité garantie par la base** : index composé unique sur (nom, prénom, date de naissance) avec une collation française insensible à la casse, index unique sur le permis, immatriculation comme `_id`. Un doublon est traduit en exception métier (`ClientDejaExistantException`, `PermisDejaUtiliseException`, `VehiculeDejaExistantException`).
- **Création d'un véhicule par `insert`**, pas `save`, pour refuser une immatriculation existante au lieu de l'écraser.
- **`verrouillerPourReservation`** incrémente un champ technique du document véhicule. Dans une transaction, deux réservations du même véhicule écrivent donc sur le même document : MongoDB détecte le conflit et une seule transaction passe. Voir [Flux principaux](Flux-principaux#réservation-dun-véhicule).

## Tests (13)

- `EntityMapperTest` : conversions dans les deux sens.
- `MongoPersistenceProviderTest` : comportement des providers avec des repositories simulés.
- `MongoPersistenceIntegrationTest` : index uniques et persistance sur un vrai MongoDB 7 (Testcontainers, Docker requis).
