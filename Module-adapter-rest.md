Expose les cas d'utilisation par une **API HTTP JSON** (Spring MVC). Les controllers valident la **forme** des requêtes, convertissent les DTO en objets du domaine et délèguent aux **ports IN**. Ils ne portent aucune règle métier.

Dépendances : `domain`, Spring Web, Bean Validation, springdoc-openapi.

## Ressources

| Méthode et chemin | Action |
| --- | --- |
| `GET /api/v1/clients`, `GET /api/v1/clients/{id}` | Lister, lire un client |
| `POST /api/v1/clients` | Créer un client (`201` + en-tête `Location`) |
| `PUT /api/v1/clients/{id}` | Modifier un client |
| `DELETE /api/v1/clients/{id}` | Supprimer (`204`), refusé s'il a des contrats actifs |
| `GET /api/v1/vehicules`, `GET /api/v1/vehicules/{immatriculation}` | Lister, lire un véhicule |
| `POST /api/v1/vehicules` | Ajouter un véhicule, `DISPONIBLE` |
| `PUT /api/v1/vehicules/{immatriculation}` | Modifier ses caractéristiques (ni l'immatriculation, ni le statut) |
| `DELETE /api/v1/vehicules/{immatriculation}` | Supprimer, refusé s'il est loué ou a des contrats actifs |
| `POST /api/v1/vehicules/{immatriculation}/panne` | Déclarer une panne |
| `POST /api/v1/vehicules/{immatriculation}/reparation` | Déclarer le véhicule réparé |
| `GET /api/v1/contrats`, `GET /api/v1/contrats/{id}` | Lister, lire un contrat |
| `POST /api/v1/contrats` | Réserver (contrat `EN_ATTENTE`) |
| `PUT /api/v1/contrats/{id}` | Modifier une réservation `EN_ATTENTE` |
| `DELETE /api/v1/contrats/{id}` | Supprimer, refusé si `EN_COURS` ou `EN_RETARD` |
| `POST /api/v1/contrats/{id}/demarrage` | Démarrer la location |
| `POST /api/v1/contrats/{id}/cloture` | Clôturer la location |
| `POST /api/v1/contrats/{id}/annulation` | Annuler la réservation |

La documentation interactive est servie par Swagger UI (`/swagger-ui.html`) et la description OpenAPI 3.1 par `/v3/api-docs`.

## Organisation

Un package par ressource (`client`, `vehicule`, `contrat`), chacun avec son controller, son mapper (`*RestMapper`) et ses DTO (`*Request`, `*Response`). Le package `common` contient `RestExceptionHandler` et `OpenApiConfiguration`.

## Validation et erreurs

- **Les DTO vérifient la forme** : champs obligatoires, tailles, types, dates présentes.
- **Le domaine vérifie le fond** : formats métier (immatriculation, permis), unicité, chevauchements, transitions.
- `RestExceptionHandler` traduit les exceptions en **Problem Details (RFC 9457)**, avec une propriété `code` : `400` requête invalide, `404` introuvable, `409` conflit (doublon, chevauchement, ressource liée), `422` règle métier refusée, `500` erreur inattendue.

## Tests (41)

- `ClientControllerTest`, `VehiculeControllerTest`, `ContratControllerTest` : délégation aux ports (mockés), codes HTTP, conversions de DTO.
- `RestExceptionHandlerTest` : correspondance exception → code HTTP, format des erreurs.
- `OpenApiDocumentationTest` : la documentation OpenAPI est générée.
