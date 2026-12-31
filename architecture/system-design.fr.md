**Français** | [English](system-design.md)

# Architecture du système

Les clients et le personnel utilisent deux interfaces d’une même application Next.js écrite en TypeScript. Le schéma présente la répartition logique des responsabilités.

```mermaid
flowchart TD
 A["Espace client"] --> N["Application Next.js"]
 B["Administration"] --> N
 N --> H["Identité et permissions"]
 N --> M["Modules métier"]
 M --> P[(PostgreSQL)]
 M --> S["Stripe"]
 M --> G["Google Agenda"]
 M --> E["Courriels"]
```

| Composant | Responsabilité |
| :--- | :--- |
| Interfaces | Afficher les services et les horaires en français et en anglais |
| Modules métier | Traiter les demandes de réservation, les commandes et les paiements |
| PostgreSQL | Conserver les données liées aux opérations |
| Intégrations | Communiquer avec les services de paiement, de calendrier et de messagerie |
| Contrôle des accès | Déterminer les actions permises selon le rôle |

Docker sert au développement local et GitHub Actions à l’intégration continue.

[Suivre une réservation](data-flow.fr.md)

[Retour au portfolio](../README.md)
