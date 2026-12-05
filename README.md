# Apto

**Expedientes ambientales completos, trazables y a tiempo, antes de llegar a MiAmbiente.**

Un estudio de impacto ambiental reúne documentos, aprobaciones y plazos que fácilmente se pierden de vista. Apto es una plataforma web para que las consultoras ambientales de Panamá preparen cada expediente, lo aprueben internamente y le den seguimiento, mientras su cliente consulta el estado sin ver el trabajo interno.

Proyecto académico del curso *Tópicos Especiales I* (Universidad Tecnológica de Panamá), cerrado en diciembre de 2026. Este repositorio es una vitrina: **no contiene el código fuente**.

## Capturas

Tomadas de la aplicación con datos ficticios de demostración.

**Panel del director de proyectos:** estados, plazos e Índice de Preparación.

![Panel con indicadores de expedientes, plazos y preparación](capturas/panel.webp)

| Lista de expedientes | Tablero por estado |
|---|---|
| ![Lista de expedientes agrupados por estado](capturas/lista.webp) | ![Tablero de expedientes por estado](capturas/tablero.webp) |
| **Detalle del expediente** | **Cronograma de plazos** |
| ![Etapas, documentos e Índice de Preparación](capturas/detalle.webp) | ![Cronograma de plazos por consultor](capturas/cronograma.webp) |

**En el celular**

<img src="capturas/movil.webp" alt="Panel de Apto en un celular" width="300">

## Qué resuelve

| Rol | Qué hace |
|---|---|
| Director de proyectos | Aprueba internamente, devuelve con observaciones y administra su equipo |
| Consultor ambiental | Crea expedientes, sube documentos y los somete |
| Cliente | Consulta el estado, sin ver comentarios internos |
| Administrador de la plataforma | Gestiona consultoras y suscripciones, sin acceso a expedientes |

- **Documentos** por categoría, con versiones y código de trazabilidad.
- **Índice de Preparación**, que resume documentos, plazo y vigencia, y sugiere las próximas acciones.
- **Plazos en días hábiles** de Panamá, con semáforo y calendario.
- **Historial** de cada cambio.
- **Multiempresa:** cada consultora ve solo lo suyo.

## Vida de un expediente

```mermaid
stateDiagram-v2
    [*] --> Pendiente : Crear expediente
    Pendiente --> AprobadoInternamente : Documentos completos y visto bueno del director
    AprobadoInternamente --> Pendiente : Devolver con observaciones
    AprobadoInternamente --> EnEvaluacion : Someter
    EnEvaluacion --> Aprobado : Registrar resolución
    EnEvaluacion --> Rechazado : Registrar resolución
    Aprobado --> [*]
    Rechazado --> [*]
```

## Arquitectura

```mermaid
flowchart LR
    N["Navegador<br/>HTML y JavaScript"] -->|HTTPS| A["API Flask<br/>en Docker"]
    A --> D[("MySQL 8")]
    A --> F[("Almacenamiento<br/>de documentos")]
```

**Stack:** Python (Flask) · MySQL · HTML y JavaScript · Docker · Railway · GitHub Actions · Robot Framework · Playwright

## Resultados del equipo

Al cierre del Sprint 10:

- **31 de 31** criterios de aceptación.
- **541** pruebas automáticas: 334 unitarias, 198 de Robot Framework y 9 de navegador.
- p95 de **313 ms** con 20 usuarios simultáneos.

## Mi rol

Fui **Product Owner y Scrum Master** desde el Sprint 9, con sprint planning, Scrum, calidad guiada por GQM y desarrollo guiado por especificaciones (SDD).

## Equipo

Helio Castillo (Product Owner y Scrum Master) · Ismael Ramos (Backend y DevOps) · Louis Wiltshire (Calidad y Seguridad). Equipo fundador, del Sprint 0 al 6: Nathaly, José y Abdiel.

---

Apto no está afiliada a MiAmbiente ni a ninguna institución pública, y no reemplaza los sistemas oficiales de presentación ni el criterio técnico de quien evalúa.

**Helio Castillo** · [GitHub](https://github.com/hecastillosaenz) · [LinkedIn](https://linkedin.com/in/castillohelio)
