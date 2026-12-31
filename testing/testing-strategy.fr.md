**Français** | [English](testing-strategy.md)

# Stratégie de tests

MivyTech utilise Vitest et Playwright. GitHub Actions permet d’automatiser les vérifications lors des modifications du code.

| Niveau | Objectif |
| :--- | :--- |
| Tests unitaires | Vérifier une règle métier isolée |
| Tests d’intégration | Vérifier les échanges entre les modules et la base de données |
| Tests de bout en bout | Suivre un parcours complet dans le navigateur |

## Scénarios à vérifier

- **Réservation** · Comparer la [plage choisie](../screenshots/desktop/booking-availability.png) avec les informations du [récapitulatif](../screenshots/desktop/booking-payment-review.png).
- **Report** · Vérifier que le [nouvel horaire](../screenshots/desktop/booking-rescheduled.png) conserve la référence de la réservation.
- **Annulation** · Distinguer la [réservation annulée](../screenshots/desktop/booking-cancelled.png) du remboursement confirmé.
- **Compte client** · Vérifier la [confirmation du courriel](../screenshots/mobile/email-verification.png) et la [limitation des tentatives](../screenshots/desktop/rate-limiting.png).

Les captures présentent des scénarios de test. Les résultats d’exécution et les mesures de couverture ne sont pas publiés ici.

[Retour au portfolio](../README.md)
