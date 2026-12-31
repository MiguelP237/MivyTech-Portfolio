[Français](README.md) | **English**

![MivyTech by Miguele Pokam. English desktop and French mobile views of the IT services platform.](assets/mivytech.jpg)

[**Booking walkthrough**](#booking-walkthrough) · [**Database design**](architecture/database-design.md) · [**Data flows**](architecture/data-flow.md) · [**System architecture**](architecture/system-design.md) · [**Gallery**](screenshots/)

# MivyTech | Engineering portfolio

Customers in Québec’s Eastern Townships can find IT services in French or English, book a visit and pay a deposit. Staff manage the same appointments alongside calendar events and payment records.

**Miguele Pokam** · Computer Science Technology student focused on data engineering · [GitHub](https://github.com/MiguelP237) · [Contribution profile](docs/my-contributions.md)

## Booking walkthrough

### 01 · Choose a time and review the deposit

A customer picks a [service](screenshots/desktop/booking-services.png), checks available times and reviews the amount due before paying. Select either screen to see the full detail.

| Available appointments | Deposit and remaining balance |
| :--- | :--- |
| [![Booking calendar and available time slots](screenshots/desktop/booking-availability.png)](screenshots/desktop/booking-availability.png) | [![Appointment summary and payment breakdown](screenshots/desktop/booking-payment-review.png)](screenshots/desktop/booking-payment-review.png) |

### 02 · Manage the schedule

The weekly calendar brings appointments and blocked periods into one view. An external calendar can change after a customer opens the booking page. That makes the age of the availability data important when confirming a time.

![Weekly administrator calendar with appointments and blocked time](screenshots/administration/calendar-week-desktop.png)

[Google Calendar settings](screenshots/administration/calendar-integration-desktop.png) · [Mobile schedule](screenshots/mobile/calendar-list-mobile.png) · [Booking management](screenshots/administration/booking-management.png)

### 03 · Follow changes after payment

A [rescheduled appointment](screenshots/desktop/booking-rescheduled.png) changes the schedule. A [cancellation](screenshots/desktop/booking-cancelled.png) can also require a refund. Staff need to distinguish the appointment status from the payment status while reviewing the [booking history](screenshots/administration/booking-history.png).

## Data engineering

**How many bookings did we receive?** Counting calendar entries can overstate demand when an appointment moves. For a reporting dataset, I would count each original booking once and track changes separately.

| Question | Unit of analysis | Data quality check |
| :--- | :--- | :--- |
| How many customers booked a service? | One customer per service in the reporting period | Count distinct customer identifiers and report unidentified bookings separately |
| How often do appointments move? | One rescheduling event | Distinguish a new change from a retried request |
| How much was refunded? | One successful refund | Reconcile amounts with payments in the same currency |

This is a proposed analytical use of operational data. The [relational model](architecture/database-design.md) and [workflow diagrams](architecture/data-flow.md) simplify the commercial system for public discussion.

## Accounts on mobile

| Registration | Email verification | Expired link |
| :---: | :---: | :---: |
| ![French sign-up form](screenshots/mobile/account-creation.png) | ![French email confirmation screen](screenshots/mobile/email-verification.png) | ![Expired account link](screenshots/mobile/expired-token.png) |

[Sign in](screenshots/desktop/login.png) · [Rate limiting](screenshots/desktop/rate-limiting.png) · [Password reset](screenshots/mobile/password-reset.png) · [Customer profile](screenshots/desktop/profile.png)

## Technical guide

| Explore | Technologies and practices |
| :--- | :--- |
| [Project overview](docs/project-overview.md) | [English homepage](screenshots/navigation/desktop-en.png), [French homepage](screenshots/navigation/desktop-fr.png), [mobile navigation](screenshots/navigation/mega-mobile-final.png) |
| [Application architecture](architecture/system-design.md) | TypeScript, Next.js, Stripe, Google Calendar and email notifications |
| [Database design](architecture/database-design.md) | PostgreSQL, Drizzle ORM, migrations and transactions |
| [Security](security/security-overview.md) | Better Auth, role-based permissions, rate limiting and Gitleaks |
| [Testing strategy](testing/testing-strategy.md) | Vitest, Playwright, Docker and GitHub Actions |

MivyTech is a collaborative business project. This portfolio shares selected interfaces and engineering notes. The application source code and production configuration remain private.
