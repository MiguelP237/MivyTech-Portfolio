**Français** | [English](README.en.md)

![MivyTech, portfolio technique de Miguele Pokam. Accueil en anglais sur ordinateur et en français sur téléphone.](assets/mivytech-fr.jpg)

[**Réservation**](#réservation) · [**Modèle de données**](architecture/database-design.fr.md) · [**Flux de données**](architecture/data-flow.fr.md) · [**Architecture**](architecture/system-design.fr.md) · [**Galerie**](screenshots/)

# MivyTech | Portfolio technique

En Estrie, les clients de MivyTech peuvent choisir un service informatique en français ou en anglais, réserver une plage horaire et verser un acompte. L’équipe peut ensuite suivre les rendez-vous, les paiements et les changements à l’horaire.

**Miguele Pokam** · Étudiant en techniques de l’informatique à Sherbrooke, passionné d’ingénierie des données · [GitHub](https://github.com/MiguelP237) · [Mon parcours](docs/my-contributions.fr.md)

## Réservation

### 01 · Choisir une plage horaire et vérifier l’acompte

Après avoir choisi un [service](screenshots/desktop/booking-services.png), le client consulte les disponibilités et vérifie le montant à payer. Cliquez sur une capture pour l’agrandir.

| Plages disponibles | Acompte et solde à payer |
| :--- | :--- |
| [![Sélection de la date et de l’heure](screenshots/desktop/booking-availability.png)](screenshots/desktop/booking-availability.png) | [![Résumé du rendez-vous et du paiement](screenshots/desktop/booking-payment-review.png)](screenshots/desktop/booking-payment-review.png) |

### 02 · Coordonner les horaires

La vue hebdomadaire regroupe les rendez-vous et les périodes d’indisponibilité. Si un événement s’ajoute dans Google Agenda après l’ouverture du formulaire, la plage choisie peut devenir indisponible. La date de la dernière synchronisation devient donc importante au moment de confirmer la réservation.

![Calendrier hebdomadaire de l’équipe](screenshots/administration/calendar-week-desktop.png)

[Paramètres de Google Agenda](screenshots/administration/calendar-integration-desktop.png) · [Horaire sur téléphone](screenshots/mobile/calendar-list-mobile.png) · [Gestion des réservations](screenshots/administration/booking-management.png)

### 03 · Suivre les changements après le paiement

Un [report](screenshots/desktop/booking-rescheduled.png) modifie l’horaire. Une [annulation](screenshots/desktop/booking-cancelled.png) peut aussi entraîner un remboursement. Dans [l’historique](screenshots/administration/booking-history.png), l’équipe doit pouvoir distinguer un rendez-vous annulé d’un paiement effectivement remboursé.

## Ingénierie des données

**Combien de réservations avons-nous reçues cette semaine?** Si un client déplace deux fois le même rendez-vous, il a fait une réservation et deux changements. Pour mesurer la demande, je compterais chaque réservation une seule fois, à sa date de création.

| Question | Unité d’analyse | Contrôle de qualité |
| :--- | :--- | :--- |
| Combien de clients ont réservé chaque service? | Un client par service et par période | Compter les clients distincts et isoler les réservations sans identifiant client |
| Combien de reports ont eu lieu? | Un changement d’horaire | Distinguer un nouveau report de la retransmission d’une demande |
| Quel montant a été remboursé? | Un remboursement confirmé | Rapprocher les remboursements et les paiements dans la même devise |

Ces indicateurs illustrent une piste d’analyse. Le [modèle relationnel](architecture/database-design.fr.md) et les [flux de données](architecture/data-flow.fr.md) présentent une version simplifiée du système.

## Comptes clients sur mobile

| Inscription | Vérification du courriel | Lien expiré |
| :---: | :---: | :---: |
| ![Création de compte](screenshots/mobile/account-creation.png) | ![Confirmation du courriel](screenshots/mobile/email-verification.png) | ![Lien de récupération expiré](screenshots/mobile/expired-token.png) |

[Connexion](screenshots/desktop/login.png) · [Limitation des tentatives](screenshots/desktop/rate-limiting.png) · [Réinitialisation du mot de passe](screenshots/mobile/password-reset.png) · [Profil client](screenshots/desktop/profile.png)

## Documentation technique

| Rubrique | Technologies et exemples |
| :--- | :--- |
| [Présentation du projet](docs/project-overview.fr.md) | [Accueil en français](screenshots/navigation/desktop-fr.png), [accueil en anglais](screenshots/navigation/desktop-en.png), [navigation mobile](screenshots/navigation/mega-mobile-final.png) |
| [Architecture](architecture/system-design.fr.md) | TypeScript, Next.js, Stripe, Google Agenda et notifications par courriel |
| [Base de données](architecture/database-design.fr.md) | PostgreSQL, Drizzle ORM, migrations et transactions |
| [Sécurité](security/security-overview.fr.md) | Better Auth, permissions par rôle, limitation des tentatives et Gitleaks |
| [Stratégie de tests](testing/testing-strategy.fr.md) | Vitest, Playwright, Docker et GitHub Actions |

MivyTech est un projet entrepreneurial collaboratif. Ce portfolio présente des captures de l’application dans ses deux langues. Le code source et la configuration de production restent privés.
