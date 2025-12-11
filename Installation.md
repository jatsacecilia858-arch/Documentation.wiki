## Diagramme de sequénce

< un diagramme de sequence montre comment les objets ou composants d'un systeme interagissent dans le temps. il représente les messages échangés entre les participants(acteurs ou systemes) sous forme de fléches verticales et horizontale >


 ```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Database

    Client->>API: POST /users
    API->>Database: INSERT user
    Database-->>API: User created
    API-->>Client: 201 Created
```


