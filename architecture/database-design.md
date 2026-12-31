[Français](database-design.fr.md) | **English**

# Database engineering

PostgreSQL provides relational persistence for the platform. Drizzle supports schema management and migrations.

## Conceptual data model

```mermaid
erDiagram
 CUSTOMER ||--o{ ORDER : places
 CUSTOMER ||--o{ BOOKING : requests
 ORDER ||--|{ ORDER_ITEM : contains
 SERVICE ||--o{ BOOKING : concerns
 ORDER ||--o{ PAYMENT : associates
```

This simplified model illustrates business relationships. Entity names, cardinalities and boundaries are illustrative, not an export of the production schema.

## Engineering considerations

- Primary and foreign keys support entity identity and referential integrity.
- Schema migrations make database evolution reviewable and reproducible.
- Transactions protect related writes from partial completion.
- Idempotency helps prevent duplicate effects when operations are retried.
- Constraints and validation help preserve consistent business records.

## Data engineering relevance

Operational records can support future analytical datasets for booking activity, order lifecycle and service demand. Any future analytical pipeline should define its grain, handle duplicates and exclude unnecessary personal information. This is an extension opportunity, not a claim of an existing production warehouse.

[Return to portfolio](../README.en.md)
