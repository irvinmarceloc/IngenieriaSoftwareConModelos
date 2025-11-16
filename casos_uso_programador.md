```mermaid
graph TD
    subgraph Sistema["Sistema de Gestión de Proyectos - Módulo Programador"]
        UC1[Registrar Trabajo Diario]
        UC2[Ingresar Número de Horas]
        UC3[Ingresar Descripción del Trabajo]
        UC4[Consultar Tareas Asignadas]
        UC5[Consultar Historial de Trabajos]
        UC6[Modificar Registro de Trabajo]
        UC7[Notificar Problemas en Tarea]
        UC8[Consultar Tiempo Estimado vs Real]
    end
    
    Programador((Programador))
    Sistema_Notif[Sistema de<br/>Notificaciones]
    
    Programador --> UC1
    Programador --> UC4
    Programador --> UC5
    Programador --> UC6
    Programador --> UC7
    Programador --> UC8
    
    UC1 -.->|include| UC2
    UC1 -.->|include| UC3
    UC1 -.->|require| UC4
    
    UC7 -.->|notify| Sistema_Notif
    
    style Sistema fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Programador fill:#e8f5e9,stroke:#1b5e20,stroke-width:3px
    style Sistema_Notif fill:#ffebee,stroke:#c62828
```
