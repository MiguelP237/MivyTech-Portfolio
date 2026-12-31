[Français](system-design.fr.md) | **English**

# System architecture

MivyTech is a bilingual IT services and commerce platform built around a modular Next.js and TypeScript application.

## Logical architecture

```mermaid
flowchart TD
 U[Customer interface] --> A[Next.js application]
 M[Administration interface] --> A
 A --> B[Business modules]
 A --> H[Authentication and authorization]
 B --> D[(PostgreSQL)]
 B --> S[Stripe]
 B --> C[Google Calendar]
 B --> E[Email notifications]
```

The diagram describes logical responsibilities, not physical deployment topology.

| Layer | Responsibility |
| --- | --- |
| Presentation | Responsive French and English interfaces |
| Application | Request handling and business workflows |
| Persistence | Relational business data and schema migrations |
| Integrations | Payments, scheduling and notifications |
| Security | Identity and access management |

Docker supports local development. GitHub Actions supports continuous integration.

[Return to portfolio](../README.en.md)
