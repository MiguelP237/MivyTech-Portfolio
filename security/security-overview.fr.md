**Français** | [English](security-overview.md)

# Sécurité des comptes et des données

MivyTech utilise Better Auth pour gérer les comptes et des rôles pour distinguer les autorisations des clients et du personnel. La limitation des tentatives intervient lorsqu’une opération est répétée trop souvent.

| Connexion | Limite de tentatives atteinte |
| :--- | :--- |
| ![Connexion](../screenshots/desktop/login.png) | ![Message de limitation des tentatives](../screenshots/desktop/rate-limiting.png) |

Le parcours comprend la [vérification du courriel](../screenshots/mobile/email-verification.png), la [réinitialisation du mot de passe](../screenshots/mobile/password-reset.png) et la gestion des [liens expirés](../screenshots/mobile/expired-token.png).

## Paiements et publication

Stripe intervient dans le traitement des paiements. Les identifiants et paramètres confidentiels sont exclus du portfolio. Gitleaks sert à repérer des secrets dans les fichiers préparés pour la publication.

Les captures illustrent les messages présentés aux utilisateurs. Un audit des contrôles côté serveur demanderait des vérifications supplémentaires.

[Retour au portfolio](../README.md)
