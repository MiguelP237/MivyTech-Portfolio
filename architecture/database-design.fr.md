**Français** | [English](database-design.md)

# Modélisation des données

MivyTech utilise PostgreSQL pour conserver les données de l’application et Drizzle ORM pour gérer le schéma et ses migrations.

## Modèle conceptuel simplifié

```mermaid
erDiagram
 CLIENT ||--o{ COMMANDE : passe
 CLIENT ||--o{ RESERVATION : effectue
 COMMANDE ||--|{ LIGNE_COMMANDE : contient
 SERVICE ||--o{ RESERVATION : concerne
 COMMANDE ||--o{ PAIEMENT : associe
```

Ce modèle illustre le parcours d’un client identifié. Les noms et les cardinalités servent à expliquer les relations. Le schéma de production reste privé.

## Intégrité des données

Les clés primaires identifient les enregistrements. Les clés étrangères relient, par exemple, une ligne de commande à sa commande. Une transaction permet de valider ou d’annuler ensemble plusieurs écritures liées. Les migrations permettent de retracer les modifications du schéma.

## Exemple d’analyse

Une commande de trois articles peut produire trois lignes après une jointure avec le détail des articles. Additionner le total de la commande sur chaque ligne triplerait le montant. Pour calculer le chiffre d’affaires, il faut définir le niveau de détail avant de joindre les données.

Une piste pour un futur traitement analytique serait de conserver une ligne par commande et une autre table pour les articles, en excluant les renseignements personnels inutiles.

[Flux de données](data-flow.fr.md)

[Retour au portfolio](../README.md)
