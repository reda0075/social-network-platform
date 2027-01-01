# Plateforme de détection de communautés et de prédiction de liens

Projet Big Data : détecter les communautés d’un réseau social et recommander de nouvelles relations.

> État : sprint 1, mise en place du projet.

## Architecture prévue

```mermaid
flowchart LR
    A[Jeu de données public] --> B[PySpark : nettoyage et features]
    B --> C[K-Means et prédiction de liens]
    C --> D[(Neo4j)]
    D --> E[API Spring Boot]
    E --> F[Tableau de bord React]
```

## Technologies prévues

PySpark, GraphFrames, Spark MLlib, Neo4j, Java 21 (LTS), Spring Boot, Spring Data Neo4j, React, Docker Compose, GitHub Actions.

## Équipe

| Membre | Spécialité | Rôle Scrum |
|---|---|---|
| Reda EL HAMDAOUI | Backend et DevOps | Scrum Master, Developer |
| Youness EL MORABET | Data Science | Product Owner, Developer |
| Salaheddine Gaamoussi | Data Engineering | Developer |

## Structure

| Dossier | Contenu |
|---|---|
| `data/` | Petits échantillons uniquement |
| `data-pipeline/` | Ingestion, nettoyage, features, chargement Neo4j |
| `ml/` | Modèles et évaluation |
| `backend/` | API Spring Boot |
| `frontend/` | Tableau de bord |
| `docs/` | Contrat de données, diagrammes, notes de sprint |

## Méthode de travail

1. Une branche par tâche, par exemple `feature/US04-api-mock`.
2. Une pull request relue par un autre membre.
3. Fusion dans `main` quand la Definition of Done est respectée.
