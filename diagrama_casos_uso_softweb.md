```mermaid
graph TD
    subgraph Sistema["Sistema de Gestión de Proyectos SoftWeb"]
        UC1[Firmar Contrato]
        UC2[Registrar Empresa]
        UC3[Crear Proyecto]
        UC4[Elaborar Planificación]
        UC5[Modificar Proyecto]
        UC6[Asignar Analista]
        UC7[Definir Tareas]
        UC8[Asignar Programadores]
        UC9[Registrar Trabajo Diario]
    end
    
    Empresa((Empresa<br/>Cliente))
    Director((Director))
    Analista((Analista))
    Programador((Programador))
    Equipo((Equipo de<br/>Expertos))
    
    Empresa --> UC1
    Director --> UC2
    Director --> UC3
    Equipo --> UC4
    Director --> UC5
    Director --> UC6
    Analista --> UC7
    Analista --> UC8
    Programador --> UC9
    
    UC1 -.->|include| UC2
    UC3 -.->|require| UC1
    UC5 -.->|include| UC6
    UC4 -.->|precede| UC5
    UC7 -.->|require| UC5
    UC8 -.->|require| UC7
    UC9 -.->|require| UC8
    
    style Sistema fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Empresa fill:#e1f5ff,stroke:#01579b
    style Director fill:#fff9c4,stroke:#f57f17
    style Analista fill:#f3e5f5,stroke:#4a148c
    style Programador fill:#e8f5e9,stroke:#1b5e20
    style Equipo fill:#fff3e0,stroke:#e65100
```
