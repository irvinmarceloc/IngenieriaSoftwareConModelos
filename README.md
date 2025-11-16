# Sistema de Gestión de Proyectos - SoftWeb

Proyecto académico de modelado UML para un sistema de gestión de proyectos de desarrollo de software.

## Descripción

SoftWeb es una empresa dedicada al desarrollo de proyectos de informatización para grandes empresas. Este proyecto contiene el análisis y diseño UML completo del sistema de gestión de proyectos, incluyendo diagramas de clases y casos de uso.

## Funcionalidades Principales

- Gestión de Contratos: Registro y firma de contratos con empresas clientes
- Gestión de Proyectos: Creación, planificación y seguimiento de proyectos
- Gestión de Tareas: Definición y asignación de tareas a programadores
- Registro de Trabajos: Seguimiento diario de las actividades realizadas
- Gestión de Recursos: Asignación y control de empleados (Director, Analista, Programador)

## Diagramas UML

### Diagrama de Clases

El diagrama de clases muestra la estructura completa del sistema con todas las entidades y sus relaciones:

**Entidades principales:**
- Empresa
- Contrato
- Proyecto
- Empleado (Director, Analista, Programador)
- Tarea
- Trabajo

[Ver Diagrama de Clases](diagrama_clases_softweb.md)

### Diagramas de Casos de Uso

#### 1. Vista General del Sistema

Diagrama completo que muestra todos los actores y casos de uso principales del sistema:

[Ver Diagrama de Casos de Uso General](diagrama_casos_uso_softweb.md)

#### 2. Casos de Uso por Actor

**Director**

Funcionalidades específicas del Director:
- Registrar empresas
- Crear y modificar proyectos
- Asignar analistas responsables
- Generar reportes
- Cerrar proyectos

[Ver Diagrama del Director](casos_uso_director.md)

**Analista**

Funcionalidades específicas del Analista:
- Definir tareas del proyecto
- Consultar disponibilidad de programadores
- Asignar programadores a tareas
- Consultar progreso y trabajos realizados

[Ver Diagrama del Analista](casos_uso_analista.md)

**Programador**

Funcionalidades específicas del Programador:
- Registrar trabajos diarios
- Consultar tareas asignadas
- Consultar historial de trabajos
- Notificar problemas en tareas

[Ver Diagrama del Programador](casos_uso_programador.md)

## Arquitectura del Sistema

### Actores del Sistema

| Actor | Rol | Responsabilidades |
|-------|-----|-------------------|
| Empresa Cliente | Externo | Solicita servicios y firma contratos |
| Director | Interno | Gestiona proyectos, empresas y recursos |
| Analista | Interno | Planifica tareas y asigna programadores |
| Programador | Interno | Ejecuta tareas y registra trabajos |
| Equipo de Expertos | Interno | Elabora la planificación del proyecto |

### Flujo de Trabajo Principal

1. **Inicio del Proyecto**
   - La empresa cliente solicita servicios
   - Se firma un contrato
   - El Director crea el proyecto con los requerimientos

2. **Planificación**
   - El equipo de expertos elabora la planificación
   - El Director establece fechas y asigna un Analista responsable
   - El Analista define las tareas necesarias

3. **Ejecución**
   - El Analista asigna programadores a las tareas
   - Los Programadores registran trabajos diarios
   - Se realiza seguimiento continuo del progreso

4. **Cierre**
   - Revisión de objetivos cumplidos
   - Generación de reportes finales
   - Cierre formal del proyecto

## Tecnologías Utilizadas

- UML: Lenguaje de Modelado Unificado
- Mermaid: Herramienta de diagramación (sintaxis markdown)
- GitHub: Control de versiones y documentación

## Documentación Académica

Este proyecto fue desarrollado como parte de la asignatura **Gestión de Proyectos** de la:

**Maestría en Tecnologías de la Información y la Comunicación (TICs)**  
Facultad Politécnica - Universidad Nacional de Asunción (FP-UNA)  
Profesor: Universidad Politécnica de Valencia (UPV), España

### Requisitos del Ejercicio

- Diagrama de Clases completo
- Diagrama de Casos de Uso general
- Diagramas de Casos de Uso por actor (detallado)

## Cómo Visualizar los Diagramas

### Opción 1: Directamente en GitHub
GitHub renderiza automáticamente los diagramas Mermaid en archivos `.md`

### Opción 2: Mermaid Live Editor
1. Visita [mermaid.live](https://mermaid.live)
2. Copia el contenido de cualquier archivo `.md`
3. Pega en el editor para ver y exportar

### Opción 3: VS Code
1. Instala la extensión "Markdown Preview Mermaid Support"
2. Abre cualquier archivo `.md`
3. Usa `Ctrl+Shift+V` para previsualizar

## Contribuciones

Este es un proyecto académico personal, pero sugerencias y mejoras son bienvenidas mediante issues o pull requests.

## Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## Autor

**Irvin Cardozo**
- GitHub: [@irvinmarceloc](https://github.com/irvinmarceloc)
- LinkedIn: [Irvin Cardozo](https://www.linkedin.com/in/irvin-cardozo-9149a4bb/)

---

Si este proyecto te fue útil, considera darle una estrella en GitHub