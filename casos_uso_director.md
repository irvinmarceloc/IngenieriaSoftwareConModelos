```mermaid
graph TD
    subgraph Sistema["Sistema de Gestión de Proyectos - Módulo Director"]
        UC1[Registrar Empresa]
        UC2[Crear Proyecto]
        UC3[Modificar Proyecto]
        UC4[Establecer Fecha de Inicio]
        UC5[Establecer Fecha de Finalización]
        UC6[Asignar Analista Responsable]
        UC7[Consultar Estado del Proyecto]
        UC8[Generar Reportes]
        UC9[Cerrar Proyecto]
        UC10[Consultar Historial de Contratos]
    end
    
    Director((Director))
    Empresa((Empresa<br/>Cliente))
    
    Director --> UC1
    Director --> UC2
    Director --> UC3
    Director --> UC7
    Director --> UC8
    Director --> UC9
    Director --> UC10
    
    Empresa -.->|solicita| UC2
    
    UC3 -.->|include| UC4
    UC3 -.->|include| UC5
    UC3 -.->|include| UC6
    
    UC2 -.->|extend| UC1
    UC9 -.->|require| UC7
    
    style Sistema fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Director fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style Empresa fill:#e1f5ff,stroke:#01579b
```
