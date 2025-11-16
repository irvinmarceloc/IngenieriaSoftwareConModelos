```mermaid
graph TD
    subgraph Sistema["Sistema de Gestión de Proyectos - Módulo Analista"]
        UC1[Definir Tareas]
        UC2[Crear Tarea]
        UC3[Especificar Descripción]
        UC4[Estimar Tiempo de Realización]
        UC5[Consultar Disponibilidad de Programadores]
        UC6[Asignar Programadores a Tareas]
        UC7[Modificar Tarea]
        UC8[Reasignar Programador]
        UC9[Consultar Trabajos Realizados]
        UC10[Consultar Progreso de Tareas]
    end
    
    Analista((Analista))
    
    Analista --> UC1
    Analista --> UC5
    Analista --> UC6
    Analista --> UC7
    Analista --> UC8
    Analista --> UC9
    Analista --> UC10
    
    UC1 -.->|include| UC2
    UC2 -.->|include| UC3
    UC2 -.->|include| UC4
    
    UC6 -.->|require| UC5
    UC6 -.->|require| UC1
    UC8 -.->|extend| UC6
    
    style Sistema fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Analista fill:#f3e5f5,stroke:#4a148c,stroke-width:3px
  
```