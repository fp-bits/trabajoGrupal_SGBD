# Diagramas de Flujo - Sistema Gimnasio

## 1. Flujo de Ejecución MVP (mvp.py)

```mermaid
flowchart TD
    A[Inicio: python mvp.py] --> B{¿Existe gimnasio.db?}
    B -->|NO| C[Crear conexión SQLite]
    B -->|SÍ| D[Mensaje: BD ya existe]

    C --> E[Activar PRAGMA foreign_keys]
    E --> F[Leer gimnasio.sql]
    F --> G[Ejecutar SQL Script completo]

    G --> H[CREATE TABLE salas]
    H --> I[CREATE TABLE trabajadores]
    I --> J[CREATE TABLE usuarios]
    J --> K[CREATE TABLE clases]
    K --> L[CREATE TABLE horarios]
    L --> M[CREATE TABLE clases_usuario]

    M --> N[INSERT datos de ejemplo]
    N --> O[COMMIT transacción]
    O --> P[Cerrar conexión]
    P --> Q[Mensaje: BD creada!]

    D --> R[Abrir conexión a gimnasio.db]
    Q --> R

    R --> S[Activar PRAGMA foreign_keys]
    S --> T[SELECT * FROM clases]
    T --> U[fetchall - recuperar resultados]
    U --> V[Iterar y mostrar cada clase]

    V --> W[Mostrar: ID, Nombre, Descripción, Duración, Sala]
    W --> X[Cerrar conexión]
    X --> Y[Fin]

    style C fill:#90EE90
    style G fill:#FFD700
    style N fill:#87CEEB
    style T fill:#FFA500
    style Y fill:#FF6B6B
```

## 2. Diagrama Entidad-Relación (ER)

```mermaid
erDiagram
    SALAS ||--o{ CLASES : "tiene"
    TRABAJADORES ||--o{ HORARIOS : "imparte"
    CLASES ||--o{ HORARIOS : "tiene"
    CLASES ||--o{ CLASES_USUARIO : "inscrita_en"
    USUARIOS ||--o{ CLASES_USUARIO : "se_apunta_a"

    SALAS {
        int id PK
        varchar nombre
        int aforo
    }

    TRABAJADORES {
        int id PK
        varchar nombre
        varchar apellido
        varchar dni
        varchar telefono
        date fecha_alta
        date fecha_nac
    }

    USUARIOS {
        int id PK
        varchar nombre
        varchar apellido
        varchar dni
        date fecha_alta
        date fecha_baja
    }

    CLASES {
        int id PK
        varchar nombre
        varchar descripcion
        int duracion
        int sala_id FK
    }

    HORARIOS {
        int id PK
        int clase_id FK
        int monitor_id FK
        time horaInicio
        time horaFin
    }

    CLASES_USUARIO {
        int id PK
        int usuario_id FK
        int clase_id FK
    }
```

## 3. Flujo de Integridad Referencial

```mermaid
flowchart LR
    A[USUARIOS] -->|usuario_id| E[CLASES_USUARIO]
    B[CLASES] -->|clase_id| E
    B -->|clase_id| F[HORARIOS]
    C[TRABAJADORES] -->|monitor_id| F
    D[SALAS] -->|sala_id| B

    style E fill:#FFB6C1
    style F fill:#DDA0DD
    style A fill:#98FB98
    style B fill:#87CEEB
    style C fill:#F0E68C
    style D fill:#FFE4B5
```

## 4. Ciclo de Vida de Datos

```mermaid
sequenceDiagram
    participant P as mvp.py
    participant S as gimnasio.sql
    participant DB as gimnasio.db
    participant U as Usuario

    P->>DB: ¿Existe?

    alt Base de datos NO existe
        DB-->>P: NO
        P->>S: Leer script SQL
        S-->>P: Devolver contenido
        P->>DB: CREATE TABLES
        P->>DB: INSERT datos ejemplo
        P->>DB: COMMIT
        DB-->>P: BD creada OK
    else Base de datos existe
        DB-->>P: SÍ
        P->>P: Saltar creación
    end

    P->>DB: SELECT clases
    DB-->>P: Resultados (fetchall)
    P->>U: Mostrar en consola
    U-->>P: Ver listado clases
```

## 5. Modelo de Consultas Disponibles (MVP)

```mermaid
graph TD
    A[Base de Datos gimnasio.db] --> B[Consulta Implementada]
    A --> C[Consultas Potenciales]

    B --> B1[SELECT clases completas]

    C --> C1[Ver horarios por monitor]
    C --> C2[Clases de un usuario específico]
    C --> C3[Aforo disponible por sala]
    C --> C4[Trabajadores activos]
    C --> C5[Usuarios dados de alta/baja]

    style B fill:#90EE90
    style B1 fill:#32CD32
    style C fill:#FFE4B5
    style C1 fill:#FFDAB9
    style C2 fill:#FFDAB9
    style C3 fill:#FFDAB9
    style C4 fill:#FFDAB9
    style C5 fill:#FFDAB9
```

## Leyenda de Colores

| Color | Significado |
|:------|:------------|
| **Verde** | Operaciones de creación/inicialización |
| **Dorado** | Operaciones DDL (CREATE TABLE) |
| **Azul** | Operaciones DML (INSERT/SELECT) |
| **Naranja** | Consultas SELECT |
| **Rojo** | Fin de proceso |
| **Rosa/Morado** | Tablas relacionales (junction tables) |
| **Amarillo/Beige** | Funcionalidades pendientes |

## Notas Técnicas

- Todas las tablas usan `AUTOINCREMENT` para claves primarias
- `PRAGMA foreign_keys = ON` se activa en cada conexión
- Las restricciones FK se aplican en cascada implícitamente
- El script SQL es compatible con MySQL (con ajustes comentados)
