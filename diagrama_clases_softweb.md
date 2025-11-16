```mermaid
classDiagram
    class Empresa {
        -String nombre
        -String NIF
        -String domicilioSocial
        +registrar()
    }
    
    class Contrato {
        -String identificador
        -Date fechaFirma
        -String informeRequerimientos
        +firmar()
    }
    
    class Proyecto {
        -String id
        -Date fechaInicio
        -Date fechaFinalizacionEstimada
        +crear()
        +modificar()
        +asignarAnalista()
    }
    
    class Empleado {
        <<abstract>>
        -String id
        -String nombre
        -String email
    }
    
    class Director {
        +crearProyecto()
        +modificarProyecto()
    }
    
    class Analista {
        +definirTareas()
        +asignarProgramadores()
    }
    
    class Programador {
        +registrarTrabajo()
    }
    
    class Tarea {
        -int numeroSecuencial
        -String descripcion
        -int tiempoEstimado
        +crear()
    }
    
    class Trabajo {
        -Date fecha
        -int numeroHoras
        -String descripcion
        +registrar()
    }
    
    Empresa "1" -- "1..*" Contrato : solicita
    Contrato "1" -- "1" Proyecto : genera
    Proyecto "1" -- "1..*" Tarea : contiene
    Tarea "1" -- "0..*" Trabajo : registra
    
    Director --|> Empleado
    Analista --|> Empleado
    Programador --|> Empleado
    
    Director "1" -- "0..*" Proyecto : crea/modifica
    Analista "1" -- "0..*" Proyecto : responsable
    Analista "1" -- "0..*" Tarea : define
    Programador "*" -- "*" Tarea : realiza
    Programador "1" -- "0..*" Trabajo : registra
```