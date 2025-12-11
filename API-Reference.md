### Diagramme de classes 

< un diagramme de classes représente les objets d'un systeme, leurs attributs , leurs méthode et les relations entre eux >

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +login()
        +logout()
    }
    class Task {
        +int id
        +string title
        +boolean completed
        +complete()
    }
    User "1" --> "*" Task : owns
```