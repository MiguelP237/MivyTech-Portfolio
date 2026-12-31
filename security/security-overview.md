[Français](security-overview.fr.md) | **English**

# Security overview

Security is a cross-cutting concern in MivyTech, particularly for customer accounts, administrative operations and payment-related workflows.

## Security areas

| Area | Approach |
| --- | --- |
| Identity | Better Auth and account lifecycle workflows |
| Authorization | Role-based access control |
| Abuse prevention | Rate limiting |
| Configuration | Keep credentials outside public version control |
| Secret detection | Gitleaks |
| Payments | Stripe integration |

## Application evidence

| Login | Rate limiting |
| --- | --- |
| ![Login](../screenshots/desktop/login.png) | ![Rate limiting](../screenshots/desktop/rate-limiting.png) |

Additional account lifecycle examples: [email verification](../screenshots/mobile/email-verification.png), [password reset](../screenshots/mobile/password-reset.png) and [expired link handling](../screenshots/mobile/expired-token.png).

This overview is not a penetration test, compliance certification or guarantee of security. Production configuration and proprietary implementation details are intentionally excluded.

[Return to portfolio](../README.en.md)
