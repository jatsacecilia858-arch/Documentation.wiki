# Diagramme de flux

< un diagrame de flux (flowchart) est une représentation graphique d'un processus montrant les etapes et les décisions sous forme de blocs reliés par les flèches >

```mermaid
graph TD
    A[Début] --> B{Utilisateur connecté?}
    B -->|Oui| C[Afficher dashboard]
    B -->|Non| D[Page de connexion]d
    D --> E[Saisir identifiants]
    E --> F{Identifiants valides?}
    F -->|Oui| C
    F -->|Non| G[Afficher erreur]
    G --> D
```