**Français** | [English](data-flow.md)

# Flux de données

## Du choix du service à la confirmation

```mermaid
flowchart TD
 A["Choix du service"] --> B["Disponibilités"]
 B --> C["Demande de réservation"]
 C --> D["Validation"]
 D --> E[(Données de réservation)]
 D --> F["Paiement"]
 E --> G["Calendrier"]
 E --> H["Notifications"]
```

Les flèches représentent les dépendances logiques. L’ordre précis des appels peut varier selon le parcours.

## Gestion des commandes

Un client peut renvoyer une demande s’il ne reçoit pas la confirmation de sa commande. L’idempotence consiste à reconnaître la même opération lors d’une nouvelle tentative pour éviter de créer une seconde commande.

| Risque | Contrôle à prévoir |
| :--- | :--- |
| Demande répétée | Identifier l’opération pour éviter les doublons |
| Écritures partielles | Regrouper les écritures liées dans une transaction |
| Données invalides | Valider les champs côté serveur |
| Service externe indisponible | Suivre les erreurs et rapprocher les états après la reprise |
| Données confidentielles | Limiter la collecte et les accès |

Ces contrôles sont des critères de conception. Leur application à chaque scénario reste à vérifier.

[Modèle relationnel](database-design.fr.md)

[Retour au portfolio](../README.md)
