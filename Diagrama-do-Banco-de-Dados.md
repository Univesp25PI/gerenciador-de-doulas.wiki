# 📊 Diagrama ER (`Mermaid`)

Abaixo está o diagrama de Entidade-Relacionamento (ER) representado em `Mermaid`:

```mermaid
---
config:
  theme: neutral
---
erDiagram
    DOULA {
        int id PK
        string name
        string phone
        string email
        datetime create_date
        datetime update_date
    }
    PREGNANT {
        int id PK
        int doula_id FK
        string name
        int age
        bool first_pregnancy
        date lmp_date
        string comorbidities
        datetime create_date
        datetime update_date
    }
    CLASS {
        int id PK
        int pregnant_id FK
        int class_number
        string class_type
        datetime class_date
        datetime create_date
        datetime update_date
    }
    DOULA ||--o{ PREGNANT : "assigned to"
    PREGNANT ||--o{ CLASS : "connected with"
