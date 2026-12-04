<h2 style="text-align:center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/f/fc/UPC_logo_transparente.png"
       alt="logo-upc" width="200" height="200"
       style="display:block; margin:0 auto;">
</h2>

<h1 style="text-align:center">Universidad Peruana de Ciencias Aplicadas</h1>

<h3 style="text-align:center; margin-top:18px; margin-bottom:18px;">
  Ingeniería de Software
  <br><br>
  Ciclo: 2026-20
  <br><br>
  Curso: Arquitecturas De Software Emergentes
  <br><br>
  Sección: 9056
  <br><br>  
  Profesor: Enrique Alejandro Valdivia Verde
  <br><br>
  Informe del Trabajo Final
  <br><br>
  Startup: HampCoders
  <br><br>
  Producto: ElectroLink
</h3>

<table style="margin: 0 auto; width: auto; display: table; border-collapse: collapse; font-size: 12pt;">
  <thead>
    <tr>
      <th style="border:1px solid #000; padding:6px 12px; text-align:center;">Alumno</th>
      <th style="border:1px solid #000; padding:6px 12px; text-align:center;">Código</th>
      <th style="border:1px solid #000; padding:6px 12px; text-align:center;">Carrera</th>
    </tr>
  </thead>
  <tbody>
    <tr><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Cesar Augusto Arostegui Alzamora</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">U202114548</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Ingeniería de Software</td></tr>
    <tr><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Vanessa May Lang Choy Robles</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">U202317450</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Ingeniería de Software</td></tr>
    <tr><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Natalia Ximena Valverde Portuguez</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">U20231A816</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Ingeniería de Software</td></tr>
    <tr><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Leandro Saul Contreras López</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">U20231E215</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Ingeniería de Software</td></tr>
    <tr><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Ivo Marcelo Machado Bracamonte</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">U20231C368</td><td style="border:1px solid #000; padding:6px 12px; text-align:center;">Ingeniería de Software</td></tr>
  </tbody>
</table>

<div style="text-align:center; margin-top:18px;"> Diciembre 2026 </div>

<hr>

<div style="page-break-after: always;"></div>

# Registro de Versiones del Informe
---

En esta sección se registra el historial de cambios del informe del proyecto ElectroLink, solución IoT para el monitoreo de la infraestructura eléctrica y la continuidad operativa en cadenas de comida rápida en Lima Metropolitana. Cada versión identifica fecha, responsable y detalle específico de lo elaborado para asegurar trazabilidad del trabajo colaborativo.

<div align="center">

| Versión | Fecha       | Autor(es)                                                                 | Descripción de modificación |
|---------|-------------|---------------------------------------------------------------------------|------------------------------|
|   TB1   | 2026-09-19  | Valverde Portuguez, Natalia Ximena                                       | Redacción integral del Capítulo I Introducción con descripción de la startup HampCoders y del producto ElectroLink, perfiles del equipo, antecedentes y problemática del sector, proceso Lean UX con declaraciones de problema, supuestos, hipótesis y lienzo, y caracterización de los segmentos objetivo Trabajador del Local y Manager del Local con sustento estadístico |
|   TB1   | 2026-09-19  | Arostegui Alzamora, Cesar Augusto                                         | Redacción del Capítulo II Requirements Elicitation and Analysis con análisis competitivo y paisaje competitivo, estrategias y tácticas frente a competidores, análisis de entrevistas del segmento Manager del Local, matriz de tareas, escenarios actuales As Is de ambos segmentos y lenguaje ubicuo del dominio eléctrico, IoT y gestión operativa |
|   TB1   | 2026-09-19  | Contreras López, Leandro Saúl                                             | Redacción del Capítulo II con diseño de entrevistas por segmento, registro detallado de entrevistas a personal operativo y gerencial con evidencias audiovisuales y análisis del segmento Trabajador del Local, y avance del Capítulo IV con modelado de flujos de mensajes de dominio para los escenarios de detección de anomalías, reporte operativo, verificación de apagado, sincronización de telemetría, suscripción y evidencia normativa |
|   TB1   | 2026-09-19  | Choy Robles, Vanessa May Lang                                             | Redacción integral del Capítulo III Requirements Specification con escenario futuro To Be de ambos segmentos, historias de usuario por épicas de seguridad operativa, monitoreo técnico, gestión energética, cumplimiento normativo y control de acceso con criterios de aceptación en formato Gherkin, mapa de impacto y backlog de producto priorizado con puntaje por historia |
|   TB1   | 2026-09-19  | Machado Bracamonte, Ivo Marcelo                                           | Redacción del Capítulo IV Strategic Level Software Design con EventStorming, descubrimiento de contextos candidatos, lienzos de contextos delimitados para identidad y acceso, suscripción y pagos, perfiles, diseño y operación de servicios, activos, monitoreo IoT y analítica, mapa de contexto y arquitectura de software en niveles de paisaje, contexto, contenedores y despliegue, y apoyo en la matriz de trazabilidad |
|   TP1   | 2026-10-09  | Arostegui Alzamora, Cesar Augusto                                         | Correcciones del Capítulo III con historias de visitante para página de aterrizaje, historias técnicas con rol de desarrollo y criterios en formato Gherkin con escenarios felices, alternos y de error, reordenamiento del backlog por valor de negocio, e implementación de las Secciones 6.1, 6.2 y 6.3 del Capítulo VI (Solution UX Design) con guías de estilo, arquitectura de información, esquema estructural y maqueta de página de aterrizaje |
|   TP1   | 2026-10-09  | Contreras López, Leandro Saúl | Corrección del Capítulo IV en decisiones mediante etapas de taller de atributos de calidad con matriz comparativa de patrones, corrección de EventStorming con técnica explícita, redefinición del dominio central hacia seguridad y monitoreo en cocina con lienzos delimitados y flujos actualizados, y avance del Capítulo V (Tactical-Level Software Design) en capas de dominio y aplicación con trazabilidad hacia riesgos de cocina |
|   TP1   | 2026-10-09  | Machado Bracamonte, Ivo Marcelo | Corrección del Capítulo IV en mapa de contextos con sentido ascendente y descendente y patrón explícito por relación, actualización de diagramas de paisaje, contexto, contenedores y despliegue con panel local junto a pasarela de borde y detección de anomalías para operación aun sin internet, y avance del Capítulo V (Tactical-Level Software Design) en componentes, código y base de datos por contexto |
|   TP1   | 2026-10-09  | Valverde Portuguez, Natalia Ximena                                       | Diseño de wireframes y wireflows de navegación de aplicación web para perfiles de trabajo operativo y gestión, en coherencia plena con historias, backlog y contextos de cocina |
|   TP1   | 2026-10-09  | Choy Robles, Vanessa May Lang                                             | Diseño de wireframes y wireflows de navegación de aplicación móvil para perfiles de trabajo operativo y gestión, con énfasis en reporte inmediato, consulta de estado y continuidad operativa en tienda |
|   TB2   | 2026-11-14  | Arostegui Alzamora, Cesar Augusto                                         | Avance del Frontend Web Applications y avance del RESTful Web Services, con implementación de la interfaz web y de los servicios backend que soportan la solución ElectroLink |
|   TB2   | 2026-11-14  | Machado Bracamonte, Ivo Marcelo                                           | Redacción del Sprint 1 y del Capítulo VII (Product Implementation, Validation & Deployment), documentando la planificación, el backlog, las evidencias de desarrollo, pruebas, despliegue y colaboración del equipo |
|   TB2   | 2026-11-14  | Choy Robles, Vanessa May Lang                                             | Applications Mock-ups, Applications User Flow Diagrams y Applications Prototyping de la aplicación móvil, con prototipo interactivo orientado a reporte inmediato y continuidad operativa en tienda |
|   TB2   | 2026-11-14  | Contreras López, Leandro Saúl                                             | Avance del RESTful Web Services y registro de las entrevistas de validación 7, con implementación backend y evidencias de validación con usuarios |
|   TB2   | 2026-11-14  | Valverde Portuguez, Natalia Ximena                                       | Applications Mock-ups, Applications User Flow Diagrams y Applications Prototyping de la aplicación web, con prototipo interactivo orientado a los perfiles operativo y de gestión |


</div>

# Project Report Collaboration Insights

En esta sección se presenta el URL del repositorio en la organización de GitHub del equipo y un resumen de cómo se ha desarrollado la elaboración del informe, asegurando la participación de todos los miembros del equipo en cada entrega.

**Repositorio del Project Report:**
[https://github.com/Hampcoders-Emergentes/project-documento](https://github.com/Hampcoders-Emergentes/project-documento)

**Organización del equipo:**
[https://github.com/Hampcoders-Emergentes](https://github.com/Hampcoders-Emergentes)

## Desarrollo de las actividades de elaboración del informe

El equipo ha trabajado de manera colaborativa siguiendo un registro de versiones claro y detallado, que refleja la contribución de cada miembro en la entrega TB1 del proyecto ElectroLink. La solución propone un ecosistema IoT para monitorear tableros y equipos de cocina en cadenas de comida rápida en Lima Metropolitana, con alertas locales y remotas, dashboard multisede e historial para mantenimiento y cumplimiento normativo. A continuación se describe cómo se organizaron el trabajo y las evidencias de colaboración:

### TB1

1. Valverde Portuguez Natalia Ximena elaboró el Capítulo I con la visión de la startup HampCoders, la problemática del monitoreo eléctrico en cadenas de comida rápida en Lima Metropolitana y el proceso Lean UX completo, unificando el lenguaje del dominio para todo el equipo.
2. Arostegui Alzamora Cesar Augusto y Contreras López Leandro Saúl desarrollaron el Capítulo II con análisis competitivo frente a soluciones internacionales, entrevistas a personal operativo y gerencial, análisis por segmento, needfinding con personas, matriz de tareas, mapas de empatía, escenarios actuales y lenguaje ubicuo.
3. Choy Robles Vanessa May Lang desarrolló el Capítulo III con escenarios futuros, historias de usuario por épicas, mapa de impacto y backlog priorizado, asegurando trazabilidad entre necesidades detectadas y funcionalidades propuestas.
4. Contreras López Leandro Saúl y Machado Bracamonte Ivo Marcelo avanzaron el Capítulo IV con propósito de diseño, entradas de diseño guiado por atributos, drivers arquitectónicos, decisiones entre monolito modular y microservicios, refinamiento de escenarios, EventStorming, descubrimiento de contextos, flujos de mensajes, lienzos de contexto, mapa de contexto y diagramas de paisaje, contexto, contenedores y despliegue.
5. El equipo configuró el control de versiones con ramas por capítulo, solicitudes de integración revisadas y registro de anexos con enlaces a organización, repositorio y carpeta compartida, asegurando revisión cruzada antes de la consolidación en la rama principal.

### TP1

1. Arostegui Alzamora Cesar Augusto corrigió el Capítulo III con historias de visitante para la página de aterrizaje, historias técnicas con escenarios de petición y respuesta en formato Gherkin, criterios ampliados con casos alternos y de error, y backlog reordenado por valor de negocio, y redactó las secciones 6.1, 6.2 y 6.3 con lineamientos de estilo, arquitectura de información, esquema estructural y maqueta de la página de aterrizaje.
2. Contreras López Leandro Saúl corrigió decisiones mediante etapas de taller de atributos de calidad con matriz comparativa de patrones, corrección de EventStorming con técnica explícita, redefinición del dominio central hacia seguridad y monitoreo en cocina con lienzos delimitados y flujos actualizados, y avance del Capítulo V (Tactical-Level Software Design) en capas de dominio y aplicación.
3. Machado Bracamonte Ivo Marcelo corrigió el mapa de contextos con sentido ascendente y descendente y patrón explícito por relación, actualizó diagramas de paisaje, contexto, contenedores y despliegue con panel local junto a pasarela de borde y detección de anomalías para operación aun sin internet, y avance del Capítulo V (Tactical-Level Software Design) en componentes, código y base de datos por contexto.
4. Valverde Portuguez Natalia Ximena diseñó wireframes y wireflows de navegación de la aplicación web, con recorridos diferenciados para trabajo operativo y gestión y coherencia plena con historias y backlog.
5. Choy Robles Vanessa May Lang diseñó wireframes y wireflows de navegación de la aplicación móvil, con énfasis en reporte inmediato, consulta de estado y continuidad operativa en tienda.
6. El equipo integró correcciones y nuevos capítulos mediante ramas por aporte, revisión cruzada y consolidación en la rama principal, y alineó artefactos de UXPressia, tablero de EventStorming, herramienta C4 y backlog con lo expuesto en video, con carátula actualizada a diciembre de 2026.

### TB2

1. Arostegui Alzamora Cesar Augusto avanzó el Frontend Web Applications y el RESTful Web Services, implementando la interfaz web y los servicios backend que soportan la solución ElectroLink.
2. Machado Bracamonte Ivo Marcelo redactó el Sprint 1 y el Capítulo VII, documentando la planificación, el backlog, las evidencias de desarrollo, pruebas, despliegue y colaboración del equipo.
3. Choy Robles Vanessa May Lang diseñó los Applications Mock-ups, Applications User Flow Diagrams y el Applications Prototyping de la aplicación móvil, con un prototipo interactivo orientado al reporte inmediato y la continuidad operativa en tienda.
4. Contreras López Leandro Saúl avanzó el RESTful Web Services y registró las entrevistas de validación 7, con implementación backend y evidencias de validación con usuarios.
5. Valverde Portuguez Natalia Ximena diseñó los Applications Mock-ups, Applications User Flow Diagrams y el Applications Prototyping de la aplicación web, con un prototipo interactivo orientado a los perfiles operativo y de gestión.
6. El equipo integró los avances de frontend, backend, prototipos móviles y web y la documentación del Sprint 1 mediante ramas por aporte, revisión cruzada y consolidación en la rama principal, alineando las evidencias de colaboración con el repositorio del informe.

## Evidencia de colaboración en GitHub

A continuación se presenta la evidencia de colaboración en GitHub correspondiente a la entrega TB1, con el historial de commits y la actividad del repositorio del informe:

![Project Report Collaboration Insights](assets/general/project-report-collaboration-insights-av1.png)

A continuación se presenta la evidencia correspondiente a la entrega TP1, con historial de commits, revisión cruzada por ramas y consolidación en la rama principal.

![Project Report Collaboration Insights](assets/general/project-report-collaboration-insights-tp1.png)

A continuación se presenta la evidencia correspondiente a la entrega TB2, con historial de commits, revisión cruzada por ramas y consolidación en la rama principal.

![Project Report Collaboration Insights](assets/general/project-report-collaboration-insights-tb2.png)

---

# Contenido
- [Registro de Versiones del Informe](#registro-de-versiones-del-informe)
- [Project Report Collaboration Insights](#project-report-collaboration-insights)
- [Contenido](#contenido)
- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](#capítulo-i-introducción)
  - [1.1. Startup Profile](#11-startup-profile)
    - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
    - [1.2.2. Lean UX Process](#122-lean-ux-process)
      - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
      - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
      - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
  - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
  - [2.1. Competidores](#21-competidores)
    - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2. Entrevistas](#22-entrevistas)
    - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
    - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
  - [2.3. Needfinding](#23-needfinding)
    - [2.3.1. User Personas](#231-user-personas)
    - [2.3.2. User Task Matrix](#232-user-task-matrix)
    - [2.3.3. Empathy Mapping](#233-empathy-mapping)
    - [2.3.4. As-is Scenario Mapping](#234-as-is-scenario-mapping)
  - [2.4. Ubiquitous Language](#24-ubiquitous-language)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
  - [3.1. To-Be Scenario Mapping](#31-to-be-scenario-mapping)
  - [3.2. User Stories](#32-user-stories)
  - [3.3. Impact Mapping](#33-impact-mapping)
  - [3.4. Product Backlog](#34-product-backlog)
- [Capítulo IV: Strategic-Level Software Design](#capítulo-iv-strategic-level-software-design)
  - [4.1. Strategic-Level Attribute-Driven Design](#41-strategic-level-attribute-driven-design)
    - [4.1.1. Design Purpose](#411-design-purpose)
    - [4.1.2. Attribute-Driven Design Inputs](#412-attribute-driven-design-inputs)
      - [4.1.2.1. Primary Functionality (Primary User Stories)](#4121-primary-functionality-primary-user-stories)
      - [4.1.2.2. Quality Attribute Scenarios](#4122-quality-attribute-scenarios)
      - [4.1.2.3. Constraints](#4123-constraints)
    - [4.1.3. Architectural Drivers Backlog](#413-architectural-drivers-backlog)
    - [4.1.4. Architectural Design Decisions](#414-architectural-design-decisions)
    - [4.1.5. Quality Attribute Scenario Refinements](#415-quality-attribute-scenario-refinements)
  - [4.2. Strategic-Level Domain-Driven Design](#42-strategic-level-domain-driven-design)
    - [4.2.1. EventStorming](#421-eventstorming)
    - [4.2.2. Candidate Context Discovery](#422-candidate-context-discovery)
    - [4.2.3. Domain Message Flows Modeling](#423-domain-message-flows-modeling)
    - [4.2.4. Bounded Context Canvases](#424-bounded-context-canvases)
    - [4.2.5. Context Mapping](#425-context-mapping)
  - [4.3. Software Architecture](#43-software-architecture)
    - [4.3.1. Software Architecture System Landscape Diagram](#431-software-architecture-system-landscape-diagram)
    - [4.3.1. Software Architecture Context Level Diagrams](#431-software-architecture-context-level-diagrams)
    - [4.3.2. Software Architecture Container Level Diagrams](#432-software-architecture-container-level-diagrams)
    - [4.3.3. Software Architecture Deployment Diagrams](#433-software-architecture-deployment-diagrams)
- [Capítulo V: Tactical-Level Software Design](#capítulo-v-tactical-level-software-design)
  - [5.X. Bounded Context: \<Bounded Context Name\>](#5x-bounded-context-bounded-context-name)
    - [5.X.1. Domain Layer](#5x1-domain-layer)
    - [5.X.2. Interface Layer](#5x2-interface-layer)
    - [5.X.3. Application Layer](#5x3-application-layer)
    - [5.X.4. Infrastructure Layer](#5x4-infrastructure-layer)
    - [5.X.6. Bounded Context Software Architecture Component Level Diagrams](#5x6-bounded-context-software-architecture-component-level-diagrams)
    - [5.X.7. Bounded Context Software Architecture Code Level Diagrams](#5x7-bounded-context-software-architecture-code-level-diagrams)
      - [5.X.7.1. Bounded Context Domain Layer Class Diagrams](#5x71-bounded-context-domain-layer-class-diagrams)
      - [5.X.7.2. Bounded Context Database Design Diagram](#5x72-bounded-context-database-design-diagram)
- [Capítulo VI: Solution UX Design](#capítulo-vi-solution-ux-design)
  - [6.1. Style Guidelines](#61-style-guidelines)
    - [6.1.1. General Style Guidelines](#611-general-style-guidelines)
    - [6.1.2. Web, Mobile & Devices Style Guidelines](#612-web-mobile--devices-style-guidelines)
  - [6.2. Information Architecture](#62-information-architecture)
    - [6.2.2. Labeling Systems](#622-labeling-systems)
    - [6.2.3. Searching Systems](#623-searching-systems)
    - [6.2.4. SEO Tags and Meta Tags](#624-seo-tags-and-meta-tags)
    - [6.2.5. Navigation Systems](#625-navigation-systems)
  - [6.3. Landing Page UI Design](#63-landing-page-ui-design)
    - [6.3.1. Landing Page Wireframe](#631-landing-page-wireframe)
    - [6.3.2. Landing Page Mock-up](#632-landing-page-mock-up)
  - [6.4. Applications UX/UI Design](#64-applications-uxui-design)
    - [6.4.1. Applications Wireframes](#641-applications-wireframes)
    - [6.4.2. Applications Wireflow Diagrams](#642-applications-wireflow-diagrams)
    - [6.4.3. Applications Mock-ups](#643-applications-mock-ups)
    - [6.4.4. Applications User Flow Diagrams](#644-applications-user-flow-diagrams)
  - [6.5. Applications Prototyping](#65-applications-prototyping)
- [Capítulo VII: Product Implementation, Validation & Deployment](#capítulo-vii-product-implementation-validation--deployment)
  - [7.1. Software Configuration Management](#71-software-configuration-management)
    - [7.1.1. Software Development Environment Configuration](#711-software-development-environment-configuration)
    - [7.1.2. Source Code Management](#712-source-code-management)
    - [7.1.3. Source Code Style Guide & Conventions](#713-source-code-style-guide--conventions)
    - [7.1.4. Software Deployment Configuration](#714-software-deployment-configuration)
  - [7.2. Solution Implementation](#72-solution-implementation)
    - [7.2.1. Sprint 1](#721-sprint-1)
      - [7.2.1.1. Sprint Planning 1](#7211-sprint-planning-1)
      - [7.2.1.2. Sprint Backlog 1](#7212-sprint-backlog-1)
      - [7.2.1.3. Development Evidence for Sprint Review](#7213-development-evidence-for-sprint-review)
      - [7.2.1.4. Testing Suite Evidence for Sprint Review](#7214-testing-suite-evidence-for-sprint-review)
      - [7.2.1.5. Execution Evidence for Sprint Review](#7215-execution-evidence-for-sprint-review)
      - [7.2.1.6. Services Documentation Evidence for Sprint Review](#7216-services-documentation-evidence-for-sprint-review)
      - [7.2.1.7. Software Deployment Evidence for Sprint Review](#7217-software-deployment-evidence-for-sprint-review)
      - [7.2.1.8. Team Collaboration Insights during Sprint](#7218-team-collaboration-insights-during-sprint)
  - [7.3. Validation Interviews](#73-validation-interviews)
    - [7.3.1. Diseño de Entrevistas](#731-diseño-de-entrevistas)
    - [7.3.2. Registro de Entrevistas](#732-registro-de-entrevistas)
    - [7.3.3. Evaluaciones según heurísticas](#733-evaluaciones-según-heurísticas)
  - [7.4. Video About-the-Product](#74-video-about-the-product)
- [Conclusiones](#conclusiones)
  - [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
  - [Video About-the-Team](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)
  - [Lámina del equipo para el Final Project Keynote](#lámina-del-equipo-para-el-final-project-keynote)
  - [Términos y Condiciones y Política de Privacidad](#términos-y-condiciones-y-política-de-privacidad)
  - [Servicios desplegados en el Sprint 1](#servicios-desplegados-en-el-sprint-1)

# Student Outcome

## ABET – EAC - Student Outcome 3

Criterio: Capacidad de comunicarse efectivamente con un rango de audiencias. En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 3. 

| Criterio específico | Acciones realizadas | Conclusiones |
| :--- | :--- | :--- |
| **Comunica oralmente sus ideas y/o resultados con objetividad a público de diferentes especialidades y niveles jerárquicos, en el marco del desarrollo de un proyecto en ingeniería.** | **Arostegui Alzamora, Cesar Augusto**<br>**TB1:** Se logró el análisis competitivo y el análisis de entrevistas del segmento Manager, traduciendo hallazgos técnicos sobre seguridad eléctrica y consumo energético a mensajes claros para perfiles operativos y gerenciales.<br>**TP1:** Expuso la versión corregida de historias de visitante para página de aterrizaje, historias técnicas con escenarios de petición y respuesta, criterios ampliados con casos felices, alternos y de error, backlog reordenado por valor de negocio, guías de estilo, arquitectura de información, esquema estructural y maqueta, con argumentación serena ante perfiles técnicos y gerenciales.<br>**TB2:** Expuso el avance del Frontend Web Applications y del RESTful Web Services, comunicando con claridad la implementación de la interfaz web y de los servicios backend ante perfiles de desarrollo y gestión.<br><br>**Choy Robles, Vanessa May Lang**<br>**TB1:** Sintetizó la dinámica del escenario futuro To Be explicando cómo la interacción con el sistema impacta en el flujo operativo del Trabajador del Local correspondiente a operarios y en las decisiones estratégicas del Manager del Local correspondiente a administradores.<br>**TP1:** Expuso esquemas estructurales y flujos de navegación de aplicación móvil con énfasis en reporte inmediato y continuidad en tienda, donde se mejoró la claridad del recorrido y la legibilidad de cada estado.<br>**TB2:** Expuso los Applications Mock-ups, Applications User Flow Diagrams y el Applications Prototyping de la aplicación móvil, comunicando el recorrido interactivo orientado al reporte inmediato y la continuidad operativa en tienda.<br><br>**Valverde Portuguez, Natalia Ximena**<br>**TB1:** Se logró realizar la visión de la startup HampCoders, la problemática del sector y el lienzo Lean UX ante el equipo, adaptando el mensaje a audiencia técnica y no técnica para alinear el alcance de ElectroLink.<br>**TP1:** Expuso esquemas estructurales y flujos de navegación de aplicación web con recorridos diferenciados por perfil, donde se mejoró la coherencia entre necesidad detectada y recorrido propuesto.<br>**TB2:** Expuso los Applications Mock-ups, Applications User Flow Diagrams y el Applications Prototyping de la aplicación web, comunicando los recorridos interactivos orientados a los perfiles operativo y de gestión.<br><br>**Contreras López, Leandro Saúl**<br>**TB1:** Dirigió entrevistas a personal operativo y gerencial explicando la propuesta IoT de monitoreo preventivo con lenguaje simple y empático, y sustentó ante el equipo los hallazgos sobre protocolos ante fallas, tiempos de respuesta y disposición hacia la suscripción.<br>**TP1:** Sustentó decisiones entre patrones con matriz comparativa, contextos redefinidos hacia seguridad y monitoreo en cocina, lienzos delimitados, mapa con patrón explícito por relación y diagramas de paisaje, contexto, contenedores y despliegue con panel local, donde se corrigió la trazabilidad entre riesgo y respuesta.<br>**TB2:** Sustentó el avance del RESTful Web Services y el registro de las entrevistas de validación 7, comunicando la implementación backend y las evidencias de validación con usuarios de forma objetiva.<br><br>**Machado Bracamonte, Ivo Marcelo**<br>**TB1:** Condujo la entrevista a gerencia de tienda con comunicación objetiva y contextualizada al ritmo operativo de comida rápida, y explicó al equipo los flujos de dominio y la arquitectura estratégica con lenguaje técnico y funcional según la audiencia.<br>**TP1:** Sustentó el modelado táctico por contexto delimitado y diagramas actualizados con actores de local y operación aun sin internet, donde se mejoró la precisión técnica y la explicación del valor para gestión multisede.<br>**TB2:** Expuso la redacción del Sprint 1 y del Capítulo VII, comunicando con claridad la planificación, el backlog, las evidencias de desarrollo, pruebas, despliegue y colaboración del equipo. | **TB1:** Se logro comunicar oralmente ideas y resultados con objetividad ante personal operativo, gerencia de tienda y equipo técnico, adaptando el nivel de detalle y el vocabulario a cada audiencia, lo cual se evidencia en entrevistas conducidas con empatía, sustentaciones internas alineadas y explicación clara de flujos, arquitectura y valor de ElectroLink para la seguridad y la continuidad operativa.<br><br>**TP1:** Se consolidó la comunicación oral mediante exposición a cámara con nombre y rol, muestra de artefactos en sus herramientas de origen y coherencia plena entre informe y video, con lo cual se atienden las observaciones de forma y se acredita solvencia comunicativa ante tribunal académico, personal operativo y gestión.<br>**TB2:** Se consolidó la comunicación oral mediante exposición de los avances de frontend, backend, prototipos móvil y web y la documentación del Sprint 1, acreditando solvencia comunicativa ante tribunal académico, personal operativo y gestión. |
| **Comunica en forma escrita ideas y/o resultados con objetividad a público de diferentes especialidades y niveles jerárquicos, en el marco del desarrollo de un proyecto en ingeniería.** | **Arostegui Alzamora, Cesar Augusto**<br>**TB1:** Redactó el análisis competitivo, las estrategias frente a competidores, el análisis del segmento Manager, la matriz de tareas, los escenarios actuales y el lenguaje ubicuo del Capítulo II con redacción objetiva y estructurada para audiencia técnica y de negocio.<br>**TP1:** Redactó historias de visitante para página de aterrizaje, historias técnicas con escenarios de petición y respuesta, criterios ampliados en formato Gherkin, backlog reordenado por valor, guías de estilo, arquitectura de información, esquema estructural y maqueta, donde se corrigió la redacción de criterios y se mejoró la fundamentación del orden por valor.<br>**TB2:** Redactó la documentación del avance del Frontend Web Applications y del RESTful Web Services, estructurando la descripción técnica de la interfaz web y de los servicios backend.<br><br>**Choy Robles, Vanessa May Lang**<br>**TB1:** Redactó y estructuró integralmente la documentación técnica del Capítulo III, incluyendo el escenario futuro To Be, las historias de usuario con criterios de aceptación en formato Gherkin, el mapa de impacto alineado a objetivos y el backlog de producto consolidado.<br>**TP1:** Documentó esquemas estructurales y flujos de navegación de aplicación móvil orientados a reporte inmediato y consulta de estado, donde se mejoró la descripción de cada paso y estado.<br>**TB2:** Documentó los Applications Mock-ups, Applications User Flow Diagrams y el Applications Prototyping de la aplicación móvil, describiendo cada pantalla, flujo y estado del prototipo interactivo.<br><br>**Valverde Portuguez, Natalia Ximena**<br>**TB1:** Redactó el Capítulo I con descripción de la startup, antecedentes y problemática con técnica de preguntas guía, proceso Lean UX completo y segmentos objetivo, con redacción clara orientada a público técnico, comercial y académico.<br>**TP1:** Documentó esquemas estructurales y flujos de navegación de aplicación web con recorridos por perfil operativo y de gestión, donde se mejoró la trazabilidad entre necesidad y recorrido.<br>**TB2:** Documentó los Applications Mock-ups, Applications User Flow Diagrams y el Applications Prototyping de la aplicación web, describiendo cada pantalla, flujo y estado del prototipo interactivo.<br><br>**Contreras López, Leandro Saúl**<br>**TB1:** Documentó el diseño y registro de entrevistas de ambos segmentos con contexto, aspectos clave y evidencias, el análisis del segmento operativo y los flujos de mensajes de dominio del Capítulo IV, con trazabilidad entre voz del usuario y decisiones de diseño.<br>**TP1:** Documentó decisiones entre patrones con matriz comparativa, contextos de seguridad y monitoreo en cocina, lienzos delimitados y mapa con patrón explícito, donde se corrigió la coherencia entre texto y diagrama.<br>**TB2:** Documentó el avance del RESTful Web Services y las entrevistas de validación 7, estructurando la descripción técnica de los servicios backend y las evidencias de validación con usuarios.<br><br>**Machado Bracamonte, Ivo Marcelo**<br>**TB1:** Documentó el EventStorming, el descubrimiento de contextos candidatos, los lienzos de contextos delimitados, el mapa de contexto y los diagramas de paisaje, contexto, contenedores y despliegue del Capítulo IV, con descripciones precisas para lector técnico y gerencial.<br>**TP1:** Documentó modelado táctico por contexto, diagramas de paisaje, contexto, contenedores y despliegue con panel local junto a pasarela de borde, donde se mejoró la precisión descriptiva para lector técnico y gerencial.<br>**TB2:** Redactó el Sprint 1 y el Capítulo VII, documentando de forma estructurada la planificación, el backlog, las evidencias de desarrollo, pruebas, despliegue y colaboración del equipo. | **TB1:** Se logro comunicar en forma escrita ideas y resultados con objetividad para audiencias técnicas, gerenciales y académicas, mediante capítulos articulados, trazabilidad entre hallazgos, historias, backlog y arquitectura, y uso consistente del lenguaje del dominio, lo cual sustenta el logro del resultado estudiantil correspondiente a comunicación efectiva en el marco del proyecto ElectroLink.<br><br>**TP1:** Se afianzó la comunicación escrita donde se corrigió la redacción de historias, criterios y decisiones y se mejoró la articulación entre voz de campo, requerimientos, arquitectura y diseño de experiencia, con registro que acredita el aporte individual, con lo cual se sustenta el logro comunicativo ante audiencias técnicas, gerenciales y académicas.<br>**TB2:** Se afianzó la comunicación escrita documentando los avances de frontend, backend, prototipos móvil y web y el Sprint 1, mejorando la trazabilidad entre requerimientos, diseño, UX y arquitectura, con registro que acredita el aporte individual ante audiencias técnicas, gerenciales y académicas.  |

# Capítulo I: Introducción

## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

Hampcoders es una startup enfocada en el desarrollo de soluciones tecnológicas innovadoras que integran Internet de las Cosas (IoT) y desarrollo de software para el sector de la restauración y retail en Lima Metropolitana. La empresa nace con la visión de transformar la gestión operativa y de seguridad en entornos comerciales de alto tráfico.

Nuestra propuesta de valor se centra en ElectroLink, un ecosistema inteligente que combina hardware y software para monitorear en tiempo real la infraestructura eléctrica de cadenas de comida rápida, previniendo accidentes laborales y optimizando el consumo energético. Nos posicionamos como un aliado estratégico escalable que ayuda a las franquicias a reducir costos por paradas no programadas y a cumplir rigurosamente con los estándares de seguridad industrial.

### 1.1.2. Perfiles de integrantes del equipo

|   Código   |     Apellidos      |     Nombres     |                                                                                                                                                                         Perfil Académico y Profesional                                                                                                                                                                          | Perfil                                               |
|:----------:|:------------------:|:---------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|------------------------------------------------------|
| u202317450 |   Choy Robles    | Vanessa May Lang | Estudiante de Ingeniería de Software con experiencia en distintos lenguajes de programación, diseño UX/UI y trabajo bajo metodologías ágiles como Scrum. Aporto al equipo una visión orientada tanto a la funcionalidad como a la experiencia del usuario, contribuyendo en el desarrollo y mejora continua del producto. Me caracterizo por mi responsabilidad, cumplimiento de plazos y participación activa en el trabajo colaborativo. | ![vanessa-choy.png](assets-emergentes/vanessa-choy.jpg)         |
| U20231A816 | Valverde Portuguez | Natalia Ximena  | Estudiante de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC). Cuento con conocimientos de Marketing y estoy interesada en el UX Design y base de datos con sql. Experiencia en trabajos de creación de startups en el ámbito laboral, lo que fortalece mis capacidades tanto en trabajos grupales e individuales para las bases de un proyecto. | ![natalia-valverde.png](assets/cap1/natalia-valverde.png) |  
| U20231E215 | Contreras López | Leandro Saúl | Mucho gusto, soy Leandro Contreras, estudiante de la carrera de Ingeniería de Software en la UPC, sede San Miguel. Tengo 20 años y estoy cursando el séptimo ciclo académico. Me considero una persona adaptativa, perseverante y comprometida con lo que me propongo. En este proyecto tengo como objetivo buscar múltiples soluciones que beneficien a todo el grupo. Por experiencia propia, suelo trabajar de manera colaborativa y eficaz. Al terminar la carrera de ingeniería, me gustaría estudiar una segunda carrera: Gastronomía y Gestión Culinaria. | ![widdsito.png](assets-emergentes/leandro.png) |
| U20231C368 | Machado Bracamonte | Ivo Marcelo | Mi nombre es Ivo Machado, tengo 19 años y soy estudiante del sexto ciclo de Ingeniería de Software en la UPC. Me caracterizo por mi mentalidad resiliente, ya que no me rindo con facilidad y no le tengo miedo al error. Tengo empatía con los demás, disfruto resolver problemas y busco mejorar constantemente en lo que hago. Poseo conocimientos en lenguajes de programación como C++, Java y Python, así como en HTML, CSS y JavaScript. Además, domino el inglés y tengo conocimientos de portugués y alemán. | ![ivo.png](assets-emergentes/ivo.png) |
| U202114548 | Arostegui Alzamora | César Augusto | Soy César Augusto, estudiante de Ingeniería de Software. Actualmente tengo 21 años. Mi lenguaje de programación más utilizado y favorito es TypeScript. Actualmente me encuentro desarrollando habilidades en áreas como DevOps y frameworks de desarrollo móvil. | ![cesar.png](assets-emergentes/cesar.png) |

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

El sector de comida rápida en Lima Metropolitana opera bajo un ritmo constante de alta exigencia operacional donde la maquinaria pesada de cocina (freidoras, hornos, congeladores) funciona de forma ininterrumpida. Según reportes técnicos del Organismo Supervisor de la Inversión en Energía y Minería (OSINERGMIN), la falta de sistemas de monitoreo técnico preventivo expone a las cadenas a fallas críticas e incidentes de seguridad de alta severidad.

Esta problemática cobró relevancia pública tras el trágico accidente eléctrico registrado en un local de la cadena McDonald's en el distrito de Pueblo Libre, documentado por medios nacionales como RPP Noticias (2019), donde dos jóvenes trabajadores perdieron la vida a causa de una descarga eléctrica proveniente de una máquina con mantenimiento deficiente. Este evento evidenció vacíos en la supervisión de la infraestructura eléctrica y la urgencia de contar con herramientas tecnológicas que permitan detectar fugas de corriente o anomalías antes de que desencadenen fatalidades.

Para definir de forma estructurada el problema planteado, se aplica la técnica 5 "W"s y 2 "H"s:

**Who (Quiénes):** Operarios de cocina, personal de limpieza y administradores de tiendas de cadenas de comida rápida en Lima Metropolitana.

**What (Qué):** Riesgo elevado de accidentes eléctricos por falta de mantenimiento predictivo, sumado al sobrecosto por consumo energético ineficiente y fallas inesperadas de maquinaria.

**Where (Dónde):** En los locales comerciales y áreas operativas de cocina de cadenas de comida rápida ubicadas en Lima Metropolitana.

**When (Cuándo):** Durante el horario de atención operacional continuo y los procesos de mantenimiento/limpieza diaria de los equipos.

**Why (Por qué):** Ausencia de sistemas automatizados en tiempo real que alerten sobre fluctuaciones, fugas de energía o fallas a tierra, dependiendo actualmente de inspecciones manuales y reactivas.

**How (Cómo):** Se implementa la solución ElectroLink, mediante sensores inteligentes conectables a los tableros y equipos eléctricos, integrados a una plataforma de alertas preventivas y un dashboard analítico para la toma de decisiones.

**How Much (Cuánto):** Pérdidas económicas por multas administrativas, clausuras temporales o definitivas de locales, indemnizaciones legales, reemplazo prematuro de equipos y sobrecostos del 15% al 25% en la facturación eléctrica mensual por ineficiencias de red según el Ministerio de Energía y Minas (MINEM).

### 1.2.2. Lean UX Process

#### 1.2.2.1. Lean UX Problem Statements

**Domain:** Seguridad industrial y gestión de energía basada en IoT para franquicias gastronómicas.  

**Customer Segments:** Gerentes de operaciones y administradores de locales de cadenas de comida rápida en Lima Metropolitana.  

**Pain Points:**
- Imposibilidad de detectar fallas eléctricas no visibles en el equipo de cocina hasta que ocurre un accidente o una avería total.  - Altas planillas de pago por consumo eléctrico sin visibilidad del equipo específico que genera el consumo anómalo.  
- Temor a sanciones e inspecciones de entes fiscalizadores (SUNAFIL, INDECI, OSINERGMIN).

**Gap:** Las soluciones actuales de mantenimiento son manuales, costosas y reactivas, sin integración con alertas preventivas en tiempo real dirigidas al personal en tienda.  

**Vision/Strategy:** Crear la plataforma ElectroLink, combinando sensores IoT de fácil instalación con alertas inmediatas al personal operativo y analítica centralizada para la administración.  

**Initial Segment:** Cadenas de comida rápida en Lima Metropolitana con más de 5 locales operativos.

**Declaración del Problema (Problem Statement):**

El servicio de monitoreo de infraestructura en las cadenas de comida rápida en Lima Metropolitana está pensado para atender fallas eléctricas de forma reactiva. Hemos detectado que la falta de supervisión continua e inteligente impide a los administradores anticiparse a fallas en equipos de cocina y fugas de energía, lo cual expone al personal a riesgos de electrocución y genera gastos innecesarios.

*¿Cómo podríamos proporcionar una herramienta de monitoreo IoT en tiempo real que prevenga accidentes laborales, optimice el consumo energético y garantice la continuidad operacional en las tiendas de comida rápida de Lima Metropolitana?*

#### 1.2.2.2. Lean UX Assumptions

**Business Outcomes** 

- **Creemos que nuestros usuarios necesitan una solución que les permita** monitorear la salud de su red eléctrica y consumo de maquinaria pesada de cocina en tiempo real, previniendo accidentes laborales (fugas a tierra/electrocución) y fallas críticas antes de que ocurran, ya que actualmente solo reaccionan cuando el equipo se avería o inspeccionan manualmente.
  
- **Estas necesidades se pueden resolver mediante** el desarrollo de una plataforma IoT compuesta por sensores integrados a tableros/maquinaria en cocina, alertas audibles/visibles inmediatas en tienda y un dashboard analítico centralizado para la gestión operativa.
  
- **Nuestros clientes iniciales son** gerentes de operaciones, administradores de tienda y Jefes de Seguridad y Salud en el Trabajo (SST) de cadenas y franquicias de comida rápida en Lima Metropolitana con más de 5 locales operativos.
  
- **El valor #1 que los clientes quieren de nuestro servicio es** garantizar la seguridad de su personal operativo evitando fatalidades por descargas eléctricas y previniendo la paralización de la cocina en horas de alto flujo de ventas.
  
- **El cliente también puede obtener estos beneficios adicionales** como reducción en la facturación eléctrica mensual por corrección de ineficiencias de red, cumplimiento normativo ante fiscalizaciones (SUNAFIL, OSINERGMIN) y prolongación de la vida útil de sus equipos industriales.
  
- **Vamos a adquirir la mayoría de los clientes a través de** venta directa B2B a casas matrices de franquicias gastronómicas, alianzas con la Sociedad Nacional de Industrias (sector restaurantes) y demostraciones en vivo del ahorro energético y mitigación de riesgos.
  
- **Haremos dinero a través de** un modelo de suscripción Software as a Service (SaaS) mensual por local monitoreado, sumado al costo de venta/instalación de los kits de sensores IoT.
  
- **Nuestra competencia de mercado serán** empresas tradicionales de mantenimiento eléctrico correctivo/preventivo y sistemas genéricos de gestión de instalaciones (facility management) que no ofrecen alertas IoT en tiempo real focalizadas en cocina.
  
- **Los venceremos debido a** nuestra especializada arquitectura IoT preventiva centrada en la seguridad del trabajador en cocina, alertas inmediatas para personal no técnico y analítica de consumo por máquina en una sola plataforma integrada.
  
- **Nuestro mayor riesgo de producto es** que las cadenas perciban la instalación de los sensores como una interrupción en su operación o duden de la precisión del sistema frente a entornos de grasa/calor extremo en cocina.
  
- **Resolveremos esto a través de** pruebas piloto gratuitas en cocinas de prueba, sensores con protección industrial adecuados para gastronomía y demostraciones cuantificables del retorno de inversión por prevención de fallas.
  
- **Qué otras suposiciones tenemos que, de probarse falsas, pueden causar que nuestro proyecto fracase:**
  - Creemos que los administradores de comida rápida priorizarán la prevención de riesgos y la eficiencia energética sobre la compra de mantenimiento correctivo tradicional.
  - Creemos que los operarios de cocina acatarán las alertas del sistema y detendrán el uso de una máquina si se reporta una anomalía o fuga de corriente.
  - Creemos que la instalación del hardware IoT en los tableros eléctricos no interferirá con la continuidad del servicio del restaurante.

**User Outcomes** 

- **¿Quién será el usuario?**
  - **Usuarios administradores:** Gerentes de Operaciones, Jefes de SST y Administradores de Local de comida rápida.
  - **Usuarios operativos:** Personal de cocina, cajeros y brigadistas de seguridad en tienda.
    
- **¿Dónde encaja nuestro producto en su trabajo o vida?**
  - Para los **administradores**, se integra en la supervisión técnica remota de la red de tiendas, permitiéndoles auditar consumos, planificar mantenimientos y mitigar riesgos legales.
  - Para los **operarios de cocina**, se integra en su rutina diaria de preparación de alimentos como un guardián de seguridad que les notifica en pantalla o mediante alertas locales si un equipo representa un peligro inminente.
    
- **¿Qué problemas busca resolver nuestro producto?**
  - Invisibilidad de fallas invisibles y fugas a tierra en maquinaria pesada de cocina.
  - Alto riesgo de electrocución o accidentes fatales del personal de cocina.
  - Costos excesivos en la factura de luz por equipos ineficientes o sobrecargados.
  - Pérdida de ventas por apagones locales o averías en horas de mayor demanda.

- **¿Cuándo y cómo es usado nuestro producto?**
  - **Cuándo:**
    - De forma ininterrumpida (24/7) en segundo plano para la captura de datos de red.
    - Al instante de detectar un sobrevoltaje, fuga de energía o sobrecalentamiento.
    - Durante las revisiones semanales de gestión de costos de la administración.
  - **Cómo:**
    - A través del Dashboard Web de analítica para la administración centralizada.
    - Mediante notificaciones push, SMS y señalizadores locales en la cocina ante emergencias.
      
- **¿Qué características son importantes?**
  - Monitoreo en tiempo real del voltaje, amperaje y temperatura de equipos clave.
  - Módulo de alerta temprana de fugas de corriente con protocolo de apagado seguro.
  - Dashboard de consumo energético con desglose de costos aproximados por máquina.
  - Historial de eventos y reporte de salud técnica para fiscalizaciones de seguridad.
  
- **¿Cómo debe comportarse y verse nuestro producto?**
  - **Interfaz administrativa:** Visualización de métricas clara, ejecutiva y enfocada en indicadores de riesgo y costo.
  - **Interfaz operativa/tienda:** Interfaz extremadamente simple, con códigos de colores intuitivos (Verde/Amarillo/Rojo) e instructivos de acción rápida ante emergencias.
  - **Comportamiento:** Respuesta inmediata (latencia mínima) en el envío de alertas críticas para prevenir riesgos de electrocución.

#### 1.2.2.3. Lean UX Hypothesis Statements

- **Hipótesis 1: Sobre el Monitoreo Preventivo y la Seguridad Laboral.**
  **Creemos que** la implementación de sensores IoT y alertas en tiempo real reduzca los accidentes laborales por descargas eléctricas y prevenga fallas críticas en los equipos de cocina.
  **Sabremos que** estamos en lo cierto **cuando veamos** los siguientes comentarios del mercado: una reducción del 80% en las incidencias por sobrecalentamiento o fugas de corriente y un aumento del 40% en solicitudes de mantenimiento preventivo programado antes de que ocurra una falla crítica en un periodo de 6 meses.
  
- **Hipótesis 2: Sobre la Eficiencia Energética y Reducción de Costos.**
  **Creemos que** proporcionar a los administradores un dashboard analítico con el desglose del consumo eléctrico en tiempo real por cada máquina incrementará la adopción de medidas de ahorro energético.
  **Sabremos que** hemos tenido éxito **cuando veamos** una disminución de al menos un 12% en el costo total de la facturación eléctrica mensual en el 70% de los locales monitoreados durante su primer trimestre de uso.

- **Hipótesis 3: Sobre la Valoración Operativa y Continuidad del Servicio.**
  **Creemos que** los gerentes de operaciones preferirán ElectroLink porque las alertas locales e informes técnicos previenen la paralización imprevista de las cocinas en horas pico de venta.
  **Sabremos que** esto es cierto **cuando veamos** una reducción del 50% en paradas no programadas por fallas eléctricas y una tasa de renovación de suscripciones del 85% por parte de las cadenas de comida rápida tras el periodo de prueba piloto.
  
- **Hipótesis 4: Sobre el Cumplimiento Normativo y Auditorías.**
  **Creemos que** ofrecer un historial descargable de auditorías y eventos de seguridad facilitará el cumplimiento de las normativas de Seguridad y Salud en el Trabajo (SST).
  **Sabremos que** hemos tenido éxito **cuando veamos** que el 90% de los administradores de tienda descarguen y presenten estos reportes en sus inspecciones internas y fiscalizaciones oficiales (SUNAFIL e INDECI).

#### 1.2.2.4. Lean UX Canvas

![Lean-UX-Canvas](assets/cap1/lean-ux-canvas.png)


## 1.3. Segmentos objetivo

**Segmento objetivo #1: Trabajadores del Local (Staff Operativo y de Limpieza)**

- **Descripción:** Jóvenes operarios encargados de la cocina, atención en caja, despacho de pedidos y tareas de mantenimiento/limpieza de turnos en restaurantes de comida rápida en Lima Metropolitana.
  
- **Aspectos demográficos:**
  - Sexo: Masculino y Femenino.
  - Edades: Entre 18 y 28 años (muchos combinan estudios universitarios/técnicos con trabajo a tiempo parcial o completo).
  - Nivel socioeconómico: C y B.
    
- **Aspectos geográficos:** Residentes en Lima Metropolitana, que desempeñan sus labores en locales de comida rápida situados en avenidas principales, patios de comidas en centros comerciales o locales de vía pública.

- **Aspectos psicográficos:**
  - Realizan sus labores en entornos de alta velocidad y presión constante.
  - Poseen pocos o nulos conocimientos técnicos sobre electricidad o mantenimiento industrial.
  - Buscan garantías de seguridad para desempeñar sus labores sin poner en peligro su integridad física al manipular agua, mopas o artefactos de alto voltaje.

- **Necesidades clave:**
  - Conocer de manera clara e inmediata si un equipo es seguro de tocar o limpiar (por ejemplo, antes del baldeado o trapeado de la cocina).
  - Contar con una vía simple de notificación para reportar anomalías o ruidos extraños en los equipos sin descuidar sus tareas de atención.
  - Disponer de entornos laborales seguros donde no corran riesgos de electrocución o quemaduras.

- **Sustento estadístico:** El sector de comida rápida en Lima Metropolitana es uno de los mayores empleadores de jóvenes técnicos y universitarios en el país. De acuerdo con informes y registros de la Superintendencia Nacional de Fiscalización Laboral (SUNAFIL), las deficiencias en las condiciones de seguridad e higiene industrial en cocinas comerciales constituyen uno de los principales motivos de inspección, siendo las fallas mecánicas y descargas eléctricas en zonas operativas los eventos con mayor potencial de lesiones graves o fatalidades.

**Segmento objetivo #2: Manager del Local (Administrador / Jefe de Tienda)**

- **Descripción:** Profesional a cargo de la gestión de la tienda, responsable del cumplimiento de las metas de venta, la seguridad e higiene (SST), el control de costos operativos y el mantenimiento técnico de la infraestructura.
  
- **Aspectos demográficos:**
  - Cargos: Store Manager, Administrador de Local, Supervisor de Turno, Jefe de SST.
  - Edades: Entre 25 y 50 años.
  - Nivel socioeconómico: B y A.

- **Aspectos geográficos:** Encargados de establecimientos de comida rápida en Lima Metropolitana.

- **Aspectos psicográficos:**
  - Orientados al cumplimiento estricto de KPIs de servicio, presupuestos de mantenimiento y normativas legales/laborales (SUNAFIL, OSINERGMIN, INDECI e Inspecciones Municipales).
  - Buscan evitar a toda costa contingencias que afecten la imagen de la marca, clausuras temporales/definitivas o demandas legales por negligencia.
  - Valoran los datos centralizados para coordinar de forma preventiva con los equipos de mantenimiento corporativo.
  
- **Necesidades clave:**
  - Garantizar un ambiente de trabajo 100% seguro contra riesgos eléctricos para todo su personal.
  - Disponer de visibilidad del consumo energético por máquina para controlar costos y reducir la factura de energía.
  - Programar mantenimientos predictivos evitando que las cocinas, congeladoras o freidoras se malogren en horas de alta demanda o generen mermas de insumos.
  
- **Sustento estadístico:** En Lima Metropolitana operan más de 1,200 locales pertenecientes a cadenas y franquicias de comida rápida (hamburgueserías, pollerías, pizzerías). Según reportes del sector retail y gastronómico, los costos asociados a servicios básicos y mantenimiento técnico representan entre el 15% y 20% de los gastos operativos mensuales de cada tienda, donde las ineficiencias de red pueden elevar la facturación hasta un 25% si no se detectan anomalías a tiempo. 

# Capítulo II: Requirements Elicitation & Analysis

En esta sección se presentan los resultados del análisis de requerimientos, incluyendo la identificación de competidores, entrevistas con stakeholders y la definición de necesidades clave para el desarrollo de la solución ElectroLink.

## 2.1. Competidores

Tenemos los siguientes competidores directos e indirectos en el mercado de soluciones IoT para monitoreo energético y seguridad eléctrica en restaurantes multisede:

| Empresa / solución | Tipo | Descripción | Similitud con ElectroLink |
|---|---|---|---|
| ElectroLink | Solución propia | Plataforma IoT para monitorear tableros y equipos de cocina con alertas locales, remotas, dashboard multisede e historial. | Propuesta de referencia. Orientada a cadenas de comida rápida en Lima. |
| Powerhouse Dynamics – Open Kitchen | Competidor directo | Plataforma IoT e inteligencia energética para restaurantes multisede. Supervisa cocina, refrigeración, HVAC, iluminación y consumo por circuito en cloud. | Alta. Atiende restaurantes, monitorea equipos y circuitos, centraliza información y gestiona energía y operaciones. |
| MachineQ Foodservice | Competidor directo | Monitoreo IoT para equipos, enchufes, breakers y activos. MQinsights con datos actuales e históricos, tendencias, alertas configurables e información predictiva. | Alta en monitoreo energético y prevención de paradas. Menor en seguridad eléctrica laboral y cumplimiento local. |
| Acrel Smart Power Distribution | Competidor directo o indirecto especializado | Ecosistema de medidores, sensores, gateways y plataforma IoT para distribución eléctrica, energía, alarmas y seguridad multisede. | Alta en tableros, circuitos y alarmas. Enfoque más industrial que gastronómico. |

### 2.1.1. Análisis competitivo

Realizando una comparación de las soluciones mencionadas, se observa que ElectroLink se diferencia por su enfoque en la seguridad eléctrica laboral y la prevención de accidentes en entornos de cocina, mientras que los competidores se centran más en la eficiencia energética y el monitoreo de equipos. Además, ElectroLink busca adaptarse a las necesidades específicas de las cadenas de comida rápida, ofreciendo una solución local y personalizada.

#### Competitive Analysis Landscape

| ¿Por qué llevar a cabo este análisis? | Escriba en el recuadro la pregunta que busca responder o el objetivo de este análisis. |
|---|---|
| Conocer cómo se posiciona ElectroLink frente a soluciones internacionales de monitoreo energético, gestión IoT y seguridad eléctrica para restaurantes multisede. | ¿Qué ventajas, limitaciones y oportunidades tiene ElectroLink frente a Powerhouse Dynamics–Open Kitchen, MachineQ Foodservice y Acrel Smart Power Distribution? |
| Identificar funcionalidades ya validadas en el mercado. | ¿Qué características debe incluir el producto mínimo viable de ElectroLink para ser competitivo? |
| Encontrar un espacio de diferenciación. | ¿Cómo puede ElectroLink competir desde la seguridad eléctrica, la prevención de accidentes y la adaptación a cadenas de comida rápida en Lima Metropolitana? |
| Comparar modelos comerciales y canales de llegada al cliente. | ¿Qué propuesta de producto, precio, distribución y marketing resulta más conveniente para una startup local? |

|  | ![assets/cap2/logos/hampcoders_logo](assets/cap2/logos/hampcoders_logo.png) | ![assets/cap2/logos/powerhouse-straight_logo](assets/cap2/logos/powerhouse-straight_logo.png) | ![assets/cap2/logos/machineq_logo](assets/cap2/logos/machineq_logo.png) | ![assets/cap2/logos/acrel_logo](assets/cap2/logos/acrel_logo.png) |
|---|---|---|---|---|
|  | **ElectroLink** | **Powerhouse Dynamics – Open Kitchen** | **MachineQ Foodservice** | **Acrel Smart Power Distribution** |
| **Overview** | Plataforma IoT enfocada en seguridad eléctrica, eficiencia energética y continuidad operativa en cadenas de comida rápida de Lima. | Plataforma empresarial IoT para optimizar energía, refrigeración, HVAC, iluminación y equipos de restaurantes multisede. | Plataforma IoT para monitorear consumo y utilización de equipos mediante datos en tiempo real, históricos, tendencias y alertas. | Sistema de distribución eléctrica inteligente con medidores, sensores, gateways, alarmas y plataforma cloud para instalaciones multisede. |

**Perfil de Marketing**

| Perfil | Factor de análisis | ElectroLink | Open Kitchen | MachineQ | Acrel |
|---|---|---|---|---|---|
| **Perfil de Marketing** | **Ventaja competitiva ¿Qué valor ofrece a los clientes?** | Prevención de accidentes eléctricos, detección temprana de anomalías, alertas para personal no técnico, reducción de consumo y evidencia para mantenimiento y SST. | Visibilidad centralizada de locales, automatización energética, control de equipos y reducción de costos operativos. | Información accionable sobre consumo y rendimiento de activos, prevención de downtime y optimización del uso energético. | Medición detallada de parámetros eléctricos, alarmas configurables, monitoreo remoto y gestión de seguridad de la distribución. |
|  | **Mercado objetivo** | Cadenas y franquicias de comida rápida en Lima con más de 5 locales. Compradores: operaciones, SST, mantenimiento corporativo. Usuarios: cocina y limpieza. | Marcas de restaurantes, foodservice, retail y operadores multisede con infraestructura energética compleja. | Empresas de foodservice y organizaciones que necesitan monitorear equipos, consumo, utilización y mantenimiento. | Restaurantes, retail, edificios, centros industriales e instalaciones comerciales que requieren gestión multisede. |
|  | **Estrategias de marketing** | Venta B2B directa, pilotos en locales, demos de ahorro y seguridad, alianzas con mantenimiento eléctrico, asociaciones empresariales y consultores SST. | Venta empresarial, demostraciones, alianzas con fabricantes de equipos y paquetes con hardware, instalación y servicios administrados. | Venta consultiva B2B basada en casos de ahorro, monitoreo remoto, reducción de fallas e integración con sistemas empresariales. | Venta técnica por cotización, distribuidores, integradores eléctricos y proyectos de infraestructura o automatización. |

**Perfil de Producto**

| Perfil | Factor de análisis | ElectroLink | Open Kitchen | MachineQ | Acrel |
|---|---|---|---|---|---|
| **Perfil de Producto** | **Productos & Servicios** | Kit de sensores corriente, voltaje y temperatura; detección de fugas; gateway; dashboard web; alertas push/SMS/locales; historial; reportes; mantenimiento preventivo. | Open Kitchen, monitoreo por circuito, control HVAC, refrigeración, iluminación, alertas, analítica, reportes, instalación/soporte y reducción de demanda con IA. | MQinsights, transformadores de corriente, smart plugs, gateways, monitoreo por activo/enchufe/breaker, alertas, tendencias y predictivo. | Medidores mono/trifásicos, sensores inalámbricos y temperatura, gateways, plataforma IoT EMS, alarmas, históricos, monitoreo y control. |
|  | **Precios & Costos** | Modelo propuesto: costo inicial por kit + instalación + suscripción SaaS mensual por local/tablero. Accesible para cadenas medianas, piloto de bajo riesgo. | Cotización empresarial. Ref. no oficial USD 150-400 mensual por local. Incluye hardware, instalación, software y servicios. No hay tarifa pública. | Cotización según sensores, activos, conectividad, locales, integración y servicios. Depende de infraestructura IoT y suscripción. | Cotización por proyecto. Ref. hardware desde USD 200-1.000 por caja inteligente. No equivale al costo total de implementación. |
|  | **Canales de distribución (Web y/o Móvil)** | Dashboard web central, interfaz simple en tienda, push/SMS y señalizadores locales. Futuro: app móvil para técnicos y administradores. | Plataforma cloud en navegador, reportes centralizados y control remoto. Enfoque en gestión empresarial multisede. | Plataforma MQinsights, dashboards, alertas e integración por API REST o integraciones nativas empresariales. | Plataforma cloud y paneles; gateways con Modbus, RS485, Wi-Fi, 4G o LoRa según dispositivo. |

**Análisis SWOT**

| Perfil | Factor de análisis | ElectroLink | Open Kitchen | MachineQ | Acrel |
|---|---|---|---|---|---|
| **Análisis SWOT** | **Fortalezas** | Propuesta vertical para restaurantes; prioridad en seguridad laboral; alertas simples; adaptación a Lima y SST; integra seguridad, energía y mantenimiento. | Marca y experiencia IoT; enfoque restaurantes; amplia cobertura; monitoreo por circuito; control HVAC y refrigeración; escala grande. | Arquitectura escalable; monitoreo por activo/enchufe/breaker; datos históricos y tiempo real; alertas configurables; predictiva; APIs. | Amplio catálogo hardware; medición multicircuito; alarmas e históricos; seguridad eléctrica; personalización y arquitectura distribuida. |
|  | **Debilidades** | Startup sin historial ni casos; hardware y algoritmos por validar en grasa, calor y humedad; requiere certificación e instalación segura; debe validar reducción de accidentes. | Posiblemente sobredimensionada y costosa para cadenas pequeñas; depende de implementación empresarial; más eficiencia que prevención de electrocución. | Requiere varios dispositivos y arquitectura compleja; propuesta horizontal no adaptada a normativa peruana, SST o limpieza en cocinas. | Enfoque técnico-industrial; complejo para no técnicos; requiere personal eléctrico para instalación; no diseñado para flujo de restaurante. |
|  | **Oportunidades** | Ser solución local en seguridad foodservice; implementación rápida y bajo costo; reportes SST; alianzas con instaladores, aseguradoras y mantenimiento; expansión a retail, hoteles y dark kitchens. | Crecimiento multisede y necesidad de reducir costos energéticos favorecen plataformas inteligentes. Ampliación vía fabricantes. | Demanda de visibilidad energética, sostenibilidad, menos downtime y gestión remota. API permite integración con software existente. | Expansión IoT energético y modernización comercial crean oportunidad para distribución conectada, medición por circuito y alarmas remotas. |
|  | **Amenazas** | Competidores con capital y marca; resistencia a hardware; falsas alarmas; responsabilidad legal; dificultad para demostrar ROI; certificación y seguridad eléctrica. | Puede capturar cuentas grandes con solución integral, marca internacional, instalación y soporte administrado. | Puede competir con plataforma IoT reutilizable multindustria y respaldo Comcast/MachineQ. | Puede competir por precio en hardware, vía integradores locales y como proveedor de infraestructura en proyectos grandes. |

**Comparación de capacidades**

| Capacidad | ElectroLink | Open Kitchen | MachineQ | Acrel |
|---|---|---|---|---|
| Orientación específica a restaurantes | Alta | Alta | Alta en foodservice | Media |
| Monitoreo por local | Sí | Sí | Sí | Sí |
| Monitoreo por circuito | Sí, como función central | Sí | Sí | Sí |
| Monitoreo de corriente y voltaje | Sí | Sí, según configuración | Sí | Sí |
| Monitoreo de temperatura | Sí, en equipos y tableros | Sí, principalmente en equipos y refrigeración | Disponible según sensores y caso de uso | Sí |
| Detección de fugas o fallas a tierra | Debe ser función central, validada técnicamente | No aparece como eje principal | No aparece como eje principal | Puede cubrir condiciones eléctricas y alarmas, según componentes |
| Alertas configurables | Sí | Sí | Sí | Sí |
| Alertas para personal no técnico | Sí, mediante interfaz local simple | Principalmente gestión centralizada | Principalmente dashboard y notificaciones | Principalmente alarmas técnicas |
| Analítica energética | Sí | Sí, con funciones avanzadas de demanda | Sí | Sí |
| Mantenimiento predictivo | En desarrollo; debe validarse con datos piloto | Sí, mediante monitoreo de equipos y analítica | Sí, con insights predictivos | Sí, mediante monitoreo de condición y alarmas |
| Control remoto de equipos | Opcional o futura | Sí, especialmente HVAC, iluminación y equipos compatibles | Depende de los dispositivos instalados | Disponible según dispositivos y salidas |
| Gestión de órdenes de trabajo | Debe integrarse en el roadmap | Puede requerir integración o servicio adicional | Puede integrarse mediante API | Puede requerir integración con CMMS |
| Reportes para SST y auditorías locales | Diferenciador principal | Reportes operativos y energéticos | Reportes de consumo, activos y eventos | Registros técnicos y de eventos |
| Adaptación a Perú | Alta, si se implementa correctamente | Baja o requiere localización | Baja o requiere localización | Baja o requiere integrador local |
| Complejidad para una cadena mediana | Diseñable como baja o media | Media o alta | Media | Media o alta |
| Modelo comercial | Kit + instalación + SaaS | Cotización empresarial | Cotización empresarial | Hardware/proyecto + plataforma/cotización |

**SWOT consolidado de ElectroLink**

| Fortalezas | Debilidades |
|---|---|
| Enfoque especializado en cadenas de comida rápida y cocinas de alta exigencia. | Falta de validación comercial y técnica en condiciones reales. |
| Integra seguridad eléctrica, consumo energético y mantenimiento preventivo. | Dependencia de la precisión de sensores y algoritmos de detección. |
| Alertas diseñadas para usuarios no técnicos en la tienda. | Costos iniciales de diseño, certificación, instalación y soporte. |
| Posibilidad de generar evidencia para inspecciones y auditorías internas. | Riesgo de falsas alarmas o de que el personal ignore las alertas. |
| Adaptación a procesos, idioma, operación y necesidades regulatorias locales. | Todavía no cuenta con marca, referencias ni economías de escala de proveedores internacionales. |
| Modelo SaaS recurrente por local, tablero o conjunto de sensores. | La detección de fugas y el protocolo de apagado seguro requieren validación por especialistas eléctricos. |
| **Oportunidades** | **Amenazas** |
| Digitalización de la operación de cadenas y franquicias. | Open Kitchen puede ofrecer una plataforma integral a grandes cadenas. |
| Necesidad de disminuir paradas, accidentes, consumo y costos de mantenimiento. | MachineQ puede aprovechar una plataforma IoT horizontal y escalable. |
| Alianzas con empresas de mantenimiento eléctrico, SST, aseguradoras e integradores. | Acrel puede competir con hardware de menor costo y amplia variedad de medidores. |
| Venta de pilotos para demostrar ahorro y reducción de riesgos. | Las cadenas pueden preferir proveedores eléctricos tradicionales. |
| Expansión a minimarkets, hoteles, dark kitchens, centros comerciales y retail. | Problemas de conectividad, calor, grasa, humedad o interferencias en cocina. |
| Integración con CMMS, ERP, sistemas de tickets y plataformas de mantenimiento. | Una falla del sistema podría generar responsabilidad operativa o reputacional. |
| Posibilidad de construir una base de datos local para modelos predictivos. | Requisitos de seguridad eléctrica, certificación, responsabilidad profesional y protección de datos. |

### 2.1.2. Estrategias y tácticas frente a competidores

ElectroLink no debería competir únicamente con el argumento de medir el consumo. Open Kitchen, MachineQ y Acrel ya cubren medición energética, monitoreo remoto, alarmas y análisis de activos. La oportunidad está en combinar esas capacidades con seguridad eléctrica del trabajador, respuesta inmediata en tienda y trazabilidad del mantenimiento.

Posicionamiento recomendado: ElectroLink es una plataforma IoT de seguridad eléctrica y continuidad operativa para cadenas de restaurantes, capaz de detectar anomalías en tableros y equipos, alertar al personal antes de una falla crítica y generar evidencia para la gestión de mantenimiento y SST.

Prioridades del producto mínimo viable:

1. Medición segura y confiable de corriente, voltaje y temperatura.
2. Detección técnicamente validada de sobrecargas, sobrecalentamiento, pérdida de fase y eventos anómalos.
3. Alertas locales claras, con instrucciones de acción para personal no técnico.
4. Dashboard multisede para administradores y gerentes de operaciones.
5. Historial de eventos, responsables, acciones correctivas y reportes descargables.
6. Pilotos controlados en uno o dos locales antes de prometer porcentajes de ahorro o reducción de accidentes.
7. Integración posterior con órdenes de trabajo, mantenimiento corporativo y sistemas de auditoría.

Conviene validar antes de la versión final las cifras sobre accidentes, número de locales, porcentajes de sobrecosto energético y requisitos de OSINERGMIN, SUNAFIL e INDECI. Debe distinguirse entre detectar una anomalía eléctrica y garantizar la ausencia de riesgo de electrocución: ElectroLink debe complementar, no reemplazar, las protecciones eléctricas, inspecciones certificadas y procedimientos de SST.

## 2.2. Entrevistas


### 2.2.1. Diseño de entrevistas
En esta sección se presenta el diseño de las entrevistas por segmento objetivo.

**Segmento #1: Trabajadores del Local (Staff Operativo y de Limpieza)**

**Preguntas principales:**
- ¿Cómo actúas cuando surge un problema eléctrico, como un corte de luz, una freidora o que deja de funcionar un horno?
- ¿Qué tan rápido se atiende normalmente ese tipo de problemas en tu local?
- ¿De qué manera una falla eléctrica afecta tu trabajo con relación a la atención al cliente, tiempos de entrega y seguridad?
- ¿Has vivido alguna situación donde una instalación mal hecha o falta de mantenimiento haya causado un problema mayor en el local? ¿Cómo se resolvió?
- ¿Con qué frecuencia ves que se hace mantenimiento preventivo a los equipos e instalaciones eléctricas de tu local?
- ¿Qué importancia le das a que las reparaciones eléctricas del local cumplan normas de seguridad y cumplimiento normativo?
- ¿Considerarías útil usar una plataforma que permita reportar rápido una falla y conectar con proveedores verificados para tu zona?
- ¿Qué funcionalidades crees que harían esa plataforma útil para ti en el día a día (reporte en 1 clic, seguimiento en tiempo real, historial de fallas, chat con técnico)?

**Preguntas complementarias:**
- ¿Qué sueles hacer o buscar en internet cuando no sabes si una falla es eléctrica o del equipo?
- ¿Cuánto confías en que tu reporte será atendido rápidamente por el encargado o un técnico?
- ¿En qué momentos específicos del turno crees que sería más útil tener acceso a soporte eléctrico certificado (hora punta, cierre, apertura)?
- ¿Te sentirías cómodo usando una aplicación para reportar fallas y agendar mantenimientos preventivos sin depender solo de WhatsApp o aviso verbal?

**Segmento #2: Manager del Local (Administrador / Jefe de Tienda)**

**Preguntas principales:**
- ¿Cómo está actualmente con la forma en que gestionas fallas y mantenimientos eléctricos en tu local?
- ¿Qué haces normalmente cuando necesitas encontrar a alguien que repare o revise una instalación eléctrica del local?
- ¿Qué tan fácil o difícil te resulta encontrar técnicos eléctricos certificados que atiendan con la rapidez que exige una cadena de comida rápida?
- ¿Cuando has contratado un servicio eléctrico antes, ¿qué fue lo que más te preocupó (tiempo de inactividad, costo, seguridad alimentaria, cumplimiento normativo)?
- ¿Qué cosas valoras más al contratar un proveedor para tu local (disponibilidad 24/7, certificación, garantía, precio, rapidez, facturación formal)?
- ¿Con qué frecuencia realizas mantenimiento preventivo a tableros, cableado, refrigeración y equipos de cocina eléctrica?
- ¿Te ha pasado que una instalación mal hecha haya causado pérdida de ventas, cierre temporal o riesgo sanitario? ¿Cómo lo resolviste?
- ¿Estarías dispuesto a pagar una suscripción mensual si eso te garantiza proveedores verificados, atención prioritaria y monitoreo preventivo? ¿Por qué?
- ¿Qué funcionalidades crees que te facilitarían la gestión desde una plataforma (panel multi-local, Acuerdo de Nivel de Servicio y tiempos de atención, calificaciones, pagos y facturación, historial y alertas preventivas)?

**Preguntas complementarias:**
- ¿Dónde buscas actualmente técnicos o proveedores (contactos de la cadena, Facebook, WhatsApp, proveedores corporativos)?
- ¿Has probado plataformas para solicitar servicios de mantenimiento? ¿Cómo fue la experiencia?
- ¿Qué herramientas digitales usas hoy para organizar mantenimientos y pedidos (Excel, WhatsApp, sistema interno de la franquicia)?
- ¿Qué tan dispuesto estarías a formar parte de una red de locales y proveedores certificados con estándares comunes de seguridad eléctrica?

### 2.2.2. Registro de entrevistas

En la fase de descubrimiento se registraron tres entrevistas por segmento. Para trabajadores constan Mark Mori, Anyelina Rivera y Akemy Garcia. Para Managers constan Juan Carrión, Brayan Serna y Renzo Llontop. El distrito no consta en las fichas. La cobertura de la validación posterior de prototipos se presenta por separado en la [sección 7.3.2](#732-registro-de-entrevistas).

**Segmento #1: Trabajadores del Local (Staff Operativo y de Limpieza)**

- Entrevista: Mark Mori
- Edad: 21 años
- Link: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQC_gpWtSKeTSrFrsrdrAfTKAe0JfPhBuHVNk-_JEgFhSUE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=jVrcff>
- Inicia en: 0:10
- Duración: 7:38
- Entrevistador: Leandro Saul Contreras López

![assets/cap2/interviews/entrevista_1_1](assets/cap2/interviews/entrevista_1_1.png)

**Contexto de la entrevista**
El objetivo de la charla fue conocer la perspectiva del personal operativo sobre una propuesta de proyecto basada en dispositivos IoT (sensores inteligentes) para medir el consumo eléctrico, evitar sobrecalentamientos y prevenir accidentes en locales comerciales.

**Aspectos clave mencionados por el entrevistado:**
- Protocolos ante fallas eléctricas: Cuando ocurre un corte de luz o falla un equipo (como freidoras u hornos), se avisa inmediatamente al gerente de turno. El gerente baja el interruptor y se emite un ticket de soporte. Priorizan revisar las llaves termomagnéticas para asegurar que las cámaras de frío no pierdan temperatura y se echen a perder los insumos.
- Tiempos de respuesta: Para fallas críticas reportadas por su plataforma interna, el tiempo estimado de atención y arreglo por parte de los técnicos es de 1 a 3 horas, ya que no pueden detener operaciones esenciales.
Impacto de las fallas en el trabajo y servicio:
- Atención y ventas: Se paralizan las operaciones. Caen los sistemas POS (puntos de venta) por falta de internet y las pantallas de cocina se apagan, impidiendo ver o tomar nuevos pedidos.
- Delivery: Los repartidores no pueden ser despachados.
- Seguridad: Las fallas incrementan el riesgo de accidentes, posibles fugas de gas o problemas de iluminación en el entorno de la cocina.
**Mantenimientos preventivos y seguridad:**
El mantenimiento en su local se realiza cada dos meses. Es vital porque la grasa y el calor constante de la cocina pueden afectar los circuitos.
Mark considera crítico el cumplimiento normativo. Reciben capacitaciones mensuales sobre cómo actuar en estas emergencias, lo cual es fundamental al convivir con pisos húmedos, freidoras y altas temperaturas.
**Opinión sobre la plataforma propuesta (IoT y reportes):**
Considera útil la idea para el seguimiento en tiempo real, aunque menciona que actualmente su empresa ya terceriza esa función con proveedores establecidos.
Funcionalidades deseadas: Si utilizara esta nueva plataforma en el día a día, le gustaría que incluyera el seguimiento en tiempo real del ticket de soporte, la opción de adjuntar fotografías del problema, un historial de fallas y un chat directo con el técnico para agilizar la solución y mejorar la trazabilidad.

---

- Entrevista: Anyelina Rivera
- Edad: 21 años
- Link: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQAX6Iov-xwKTo_Qebu0DG0XAeUEGuaYWgN4DCkzuRwMtwU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=rgjWEW>
- Inicia en: 0:02
- Duración: 10:48
- Entrevistador: Leandro Saul Contreras López

![assets/cap2/interviews/entrevista_2_1](assets/cap2/interviews/entrevista_2_1.png)

**Contexto de la entrevista**
Al igual que en la primera entrevista, el objetivo fue conocer la perspectiva de un trabajador de restaurante de comida rápida sobre una propuesta de proyecto IoT para monitorear componentes eléctricos en la cocina y prevenir accidentes.

**Aspectos clave mencionados por la entrevistada:**
- Protocolos ante fallas eléctricas: Lo primero que hacen es avisar al encargado de turno. Si es un corte general, esperan indicaciones; pero si es un equipo específico (freidora, horno, plancha), evitan manipularlo por seguridad (especialmente si hay humo, chispas o cables dañados). Mientras tanto, el equipo de cocina se reorganiza para seguir trabajando con las máquinas operativas y priorizar pedidos.
- Tiempos de respuesta: Depende de la gravedad. Si la falla afecta directamente la producción y operación, se reporta rápidamente como emergencia para coordinar con mantenimiento. Si es algo menor, puede esperar. Los tiempos también dependen de la disponibilidad del técnico o de si se necesitan repuestos.

**Impacto de las fallas en el trabajo y servicio:**
- Atención y tiempos: Los pedidos se acumulan, el tiempo de preparación aumenta y los clientes terminan esperando más de lo habitual, lo cual afecta la calidad del servicio de comida rápida.
- Seguridad: Anyelina resalta que la seguridad es prioritaria. Preferirán detener el uso de un equipo antes que arriesgarse a una descarga eléctrica o accidente mayor por querer sacar los pedidos rápido.

**Mantenimientos preventivos y seguridad:**
Sabe que hay un mantenimiento periódico coordinado por los encargados, aunque los empleados no manejan el cronograma exacto.
Considera vital el mantenimiento preventivo porque en un restaurante los equipos se usan intensamente todo el día. Esperar a que se malogren genera más costos y afecta la atención.
Cumplimiento normativo: Le da mucha importancia. Las reparaciones no solo deben hacer que la máquina vuelva a funcionar, sino que deben garantizar la seguridad del personal, dado que trabajan en un entorno riesgoso con calor, agua, grasa y electricidad.

**Opinión sobre la plataforma propuesta (IoT y reportes):**
Considera que sería muy útil para ordenar y acelerar el proceso. Valora especialmente que la plataforma ofrezca técnicos y proveedores verificados, ya que los temas eléctricos no deben dejarse en manos de cualquier persona.
Funcionalidades deseadas:
- Reportes rápidos y sencillos: Seleccionar el equipo, hacer una descripción corta y poder adjuntar fotos/videos de prueba sin que sea un proceso engorroso.
- Seguimiento en tiempo real: Saber si el técnico ya fue asignado y a qué hora llegará.
- Historial de fallas: Para identificar si un equipo se malogra repetidamente y evaluar si es mejor reemplazarlo.
- Chat directo con el técnico: Para poder explicar mejor el problema antes de que llegue al local.

---

- Entrevista: Akemy Garcia 
- Edad: 19 años
- Link: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQC32NumMX-ARa1xo0SfJfSFARvM3lt5n7Bb8uW5LlNo7RY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=oJpFbp>
- Inicia: 0:08
- Duración: 4:21
- Entrevistador: Leandro Saul Contreras López

![assets/cap2/interviews/entrevista_3_1](assets/cap2/interviews/entrevista_3_1.png)

**Contexto de la entrevista**
Esta entrevista continúa explorando la perspectiva del personal de atención y operaciones (en este caso, en cines) frente a la propuesta de usar sensores IoT para medir el consumo eléctrico y evitar el sobrecalentamiento de los equipos.

**Aspectos clave mencionados por la entrevistada:**
- Protocolos ante fallas eléctricas: Su primera acción es avisar al encargado y dejar de usar el equipo inmediatamente para evitar cualquier accidente. Si la situación es más grave, se recurre a llamar a un técnico.
- Tiempos de respuesta: La rapidez de la atención depende del tipo de problema. Si afecta considerablemente el trabajo y la operación, intentan solucionarlo lo más rápido posible, aunque Akemy señala que a veces el técnico se demora en llegar.
  
**Impacto de las fallas en el trabajo y servicio:**
- Atención al cliente: Considera que afecta bastante porque retrasa los pedidos, genera molestias directas en los clientes y puede llegar a paralizar por completo parte de la atención.
- Seguridad: También lo identifica como un riesgo latente para la integridad de los propios trabajadores.

Experiencias previas con malas instalaciones: Ha vivido situaciones donde un equipo empezó a fallar debido a una conexión en mal estado. La solución fue detener el uso de la máquina y llamar a un técnico para que revisara y cambiara la instalación.

**Mantenimientos preventivos y seguridad:**
- Frecuencia: Señala que el mantenimiento preventivo no es muy seguido. Generalmente, los equipos solo se revisan de manera reactiva (cuando ya presentan alguna falla) en lugar de tener revisiones preventivas constantes.
- Cumplimiento normativo: Le da bastante importancia a las normas de seguridad, ya que una reparación mal hecha puede causar accidentes graves, dañar aún más los equipos o generar problemas a futuro.

**Opinión sobre la plataforma propuesta:**
- Considera que sería una herramienta muy útil, especialmente si permite hacer el reporte de manera rápida y ayuda a encontrar técnicos confiables (verificados) que estén cerca del local.
 
**Funcionalidades deseadas:** Para que le sea útil en su día a día, le gustaría que la plataforma incluyera:
- Reporte rápido de la falla.
- Seguimiento del técnico y su tiempo estimado de llegada.
- Chat directo.
- Un historial que registre las fallas y las reparaciones previas.

---

**Segmento #2: Manager del Local (Administrador / Jefe de Tienda)**

- Entrevista: Juan Carrion
- Edad: 30 años
- Link: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQDlpevVloNBT6gdiUm1e88qAR_TuWgp_v3K431_OOzYjQk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=fVegXG>
- Inicia en: 0:17
- Duración: 5:51
- Entrevistador: Vanessa May Lang Choy Robles

![assets/cap2/interviews/entrevista_1_2](assets/cap2/interviews/entrevista_1_2.png)

**Contexto de la entrevista**
Esta entrevista explora la perspectiva de la gestión administrativa y operativa en el rubro de comida rápida (con Juan Carrión, administrador) frente a los desafíos del mantenimiento eléctrico, la búsqueda de técnicos calificados y la disposición a adoptar una plataforma digital con modelo de suscripción para soporte preventivo y correctivo.

**Aspectos clave mencionados por la entrevistada:**
- Protocolos ante fallas eléctricas: Actualmente lo gestionan de manera reactiva; al ocurrir un incidente buscan resolverlo lo antes posible para no frenar la operación. Su primer recurso es recurrir a contactos conocidos y, si no están disponibles, buscar en internet.
- Tiempos de respuesta y disponibilidad: Requieren una respuesta prácticamente inmediata ante una emergencia. Destaca que encontrar técnicos en sí no es complejo, pero hallar uno que esté disponible de inmediato, sea confiable, esté certificado y sepa trabajar con la rapidez que demanda una cadena de comida rápida resulta bastante difícil.
  
**Impacto de las fallas en el trabajo y servicio:**
- Atención y continuidad del negocio: Una avería crítica (por ejemplo, en cocinas o refrigeración) puede causar pérdidas directas de ventas, merma de insumos o incluso la paralización parcial o total de la operación del local.
- Seguridad y riesgos: La seguridad es una de sus principales preocupaciones; priorizan la calidad y confiabilidad técnica por encima de un costo bajo si este último implica incurrir en mayores riesgos operativos o de integridad.

**Mantenimientos preventivos y seguridad:**
- Frecuencia y enfoque: Intentan realizar mantenimientos de manera periódica según el tipo de equipo y las políticas corporativas, pero admiten que en las instalaciones eléctricas generales suelen terminar actuando de forma reactiva cuando ya se presenta el problema.
- Criterios de contratación: Valora que el proveedor ofrezca rapidez, disponibilidad, certificación técnica, garantía por el trabajo efectuado y facturación formal.

**Opinión sobre la plataforma propuesta:**
- Disposición de pago: Estaría dispuesto a pagar una suscripción mensual que ofrezca proveedores verificados, monitoreo preventivo y atención prioritaria, siempre que la tarifa sea razonable y garantice el nivel de servicio requerido para emergencias comerciales.
 
**Funcionalidades deseadas:** Para optimizar la gestión del local, le gustaría que la plataforma incorporara:
- Panel centralizado con historial de incidencias para facilitar evaluaciones preventivas.
- Tiempos de atención claramente definidos (SLA de respuesta).
- Seguimiento del técnico en tiempo real ante servicios de emergencia.
- Sistema de calificación y reseñas de proveedores.
- Emisión y gestión directa de facturación formal a través de la misma plataforma.

---

- Entrevista: Brayan Serna
- Edad: 22 años
- Link: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQCtaN_OFEvlQ7zNkrOtlpl_AQnp0_46b9VtNGby__Ef7uc?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=9cNZyk>
- Inicia en: 0:25
- Duración: 7:33
- Entrevistador: Ivo Marcelo Machado Bracamonte

![assets/cap2/interviews/entrevista_2_2](assets/cap2/interviews/entrevista_2_2.png)

**Contexto de la entrevista**
Esta entrevista explora la perspectiva operativa y de gestión de tienda en el rubro de comida rápida con Brayan Serna, gerente de tienda de Little Caesars Arenales frente a los desafíos del mantenimiento correctivo y preventivo de equipos e instalaciones eléctricas, el protocolo de escalamiento interno y la disposición a adoptar una plataforma digital con modelo de suscripción para asegurar continuidad operativa y altos estándares de inocuidad.

**Aspectos clave mencionados por el entrevistado**
- PProtocolos ante fallas eléctricas: Siguen una línea de reporte jerárquica; ante una avería, el gerente de tienda notifica de inmediato al gerente zonal, quien coordina y gestiona la asignación de técnicos tercerizados ya homologados por la empresa. Si la incidencia es de extrema urgencia, se prioriza contactar al técnico o cuadrilla disponible más cercana al local.
- Tiempos de respuesta y disponibilidad: Requieren resolución inmediata debido al impacto directo en la producción continua. Brayan resalta que, ante imprevistos graves (como un corte de energía reciente de 30 minutos), la velocidad de respuesta para suministrar soluciones de contingencia como conectar un grupo electrógeno al tablero general es determinante para no detener la operación.
  
**Impacto de las fallas en el trabajo y servicio:**
- Atención y continuidad del negocio: Una avería crítica en maquinaria clave puede frenar por completo el flujo de venta y elevar los sobrecostos. Relata un incidente con la batidora industrial de masa tras un mal servicio técnico, lo que obligó a suspender la producción diaria de masa, trasladar insumos y una máquina pesada desde otra sucursal (Miraflores), y asumir altos costos logísticos y operativos.
- Seguridad y riesgos: Su máxima preocupación al ingresar personal externo es la inocuidad y seguridad alimentaria. Teme que técnicos dejen residuos o herramientas en áreas de preparación que puedan generar focos infecciosos o riesgos sanitarios antes de la apertura de tienda.

**Mantenimientos preventivos y seguridad:**
- Frecuencia y enfoque: Manejan programas periódicos para componentes críticos (limpieza de hornos, sumideros y cámaras frigoríficas), aunque reconoce que con frecuencia se termina actuando y priorizando intervenciones cuando ya se manifiesta una falla.
- Criterios de contratación: Exige indispensables como facturación formal obligatoria, certificaciones técnicas que garanticen pericia, rapidez de llegada y disponibilidad permanente ante imprevistos en plena operación.

**Opinión sobre la plataforma propuesta:**
- Disposición de pago: Totalmente dispuesto a pagar una suscripción mensual, siempre que garantice una reducción comprobable en tiempos de respuesta, disminuya la frecuencia de averías y asegure técnicos verificados y confiables que respalden la operación en tiempo real. También muestra gran interés en integrarse a una red con estándares comunes de seguridad.
 
**Funcionalidades deseadas:** Para optimizar el control y mantenimiento de la tienda, desearía que la plataforma incorporara:
- Registro e historial detallado por el equipo o dispositivo especificando qué intervenciones y reparaciones se le han realizado.
- Catálogo de técnicos certificados disponibles en la zona con tiempos de atención.
- Sistema automatizado de alertas y recordatorios de vencimiento para mantenimientos regulatorios y preventivos.
- Módulo de gestión y emisión de facturación formal para agilizar la rendición corporativa.

---

- Entrevista: Renzo LLontop
- Edad: 33 años
- Link: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231e215_upc_edu_pe/IQC2fFE-AwWBRIpyQ-H9BOR2Ad6CiMUm5RY42tvdyMJz8EQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=XUjm7t>
- Inicia en: 0:01
- Duración: 7:49
- Entrevistador: Leandro Saul Contreras Lopez

![assets/cap2/interviews/entrevista_3_2](assets/cap2/interviews/entrevista_3_2.png)

**Contexto de la entrevista**
A diferencia de las entrevistas anteriores enfocadas en el personal operativo, esta charla explora la perspectiva gerencial respecto a la propuesta de usar dispositivos IoT para monitorear el consumo eléctrico y prevenir fallas en un local de alta demanda.

**Aspectos clave mencionados por el entrevistado:**
- Gestión de fallas y mantenimiento preventivo: Por normas de la empresa, realizan una revisión de todas las instalaciones eléctricas cada 3 meses para asegurar que todo esté en buen estado.
Cuentan con un pequeño generador en el edificio (aunque no siempre es suficiente) y tienen contratada a una empresa externa que se encarga de todo el tema eléctrico y de utilería. Si hay una falla, simplemente los llaman, los técnicos resuelven el problema y luego pasan la factura.

- Tiempos de respuesta e impacto operativo: El tiempo de respuesta de los técnicos debe ser muy rápido, ya que sin electricidad la tienda queda inoperativa por completo: no pueden cobrar, las máquinas de café no funcionan, los hornos se apagan y se cae el Wi-Fi. Renzo destaca que cada minuto u hora sin operación se traduce en miles de dólares en pérdida.

- Experiencia con fallas eléctricas: Aunque no han tenido problemas por "instalaciones mal hechas", sí han sufrido pérdidas económicas importantes por cortes de luz imprevistos (la última vez fue entre febrero y marzo de ese año).

**Opinión sobre pagar una suscripción por la plataforma IoT:** Si su local no tuviera ya una empresa contratada, probablemente sí pagaría la suscripción que ofrece proveedores verificados y atención prioritaria.
Sin embargo, como administrador, tendría que evaluar el costo-beneficio. Si en todo el año solo tienen una falla eléctrica, pagar una suscripción mensual no le resultaría rentable. Lo vería más útil si se enfoca puramente en el aspecto preventivo para evitar esa única gran falla.

**Funcionalidades y usabilidad de la app:**

- Renzo hace una observación clave sobre la usabilidad: si la aplicación solo sirve para reportar emergencias, la usaría muy poco y probablemente la terminaría borrando del teléfono. En una urgencia, siente que es mucho más rápido llamar por teléfono que abrir una app.
- Acepta que la plataforma sería útil si le permite ver información adicional de valor (como facturas, estado de las revisiones o reportes técnicos pasados), pero recalca que la acción principal ante una falla debe ser garantizar una respuesta rápida (por ejemplo, con una llamada directa).

---

### 2.2.3. Análisis de entrevistas

**Segmento #1: Trabajadores del Local (Staff Operativo y de Limpieza)**

Para este análisis se revisaron 3 entrevistas: Mark Mori (21 años, comida rápida), Anyelina Rivera (21 años, comida rápida) y Akemy Garcia (19 años, atención en cines). Los tres trabajan en atención al público y operación diaria, por lo que conocen de primera mano lo que pasa cuando falla un equipo eléctrico.

#### a) Resumen comparativo de lo encontrado

| Tema | Mark Mori | Anyelina Rivera | Akemy Garcia | En qué coinciden |
|---|---|---|---|---|
| **Qué hacen ante una falla** | Avisa al gerente, el gerente baja la llave y genera un ticket. Revisan que no se apaguen las cámaras de frío. | Avisa al encargado y no toca el equipo si ve humo, chispas o cables dañados. Siguen trabajando con las otras máquinas. | Avisa al encargado y deja de usar el equipo. Si es grave, llaman al técnico. | **Todos avisan al encargado y prefieren no tocar el equipo por seguridad.** |
| **Cuánto demoran en atenderlos** | De 1 a 3 horas cuando es una falla grave. | Depende de qué tan grave sea y si hay técnico o repuestos disponibles. | Depende del problema, a veces el técnico demora en llegar. | **Solo lo urgente se atiende rápido. Sienten que la ayuda demora.** |
| **Cómo les afecta en su trabajo** | Se paraliza todo: no hay ventas, se apagan pantallas, no salen deliveries. | Se acumulan pedidos, los clientes esperan más y se molestan. | Se retrasan los pedidos y los clientes se incomodan. | **Toda falla eléctrica frena la atención y molesta al cliente.** |
| **Mantenimiento** | Lo hacen cada 2 meses y les dan charlas cada mes. La grasa y el calor dañan los cables. | Sabe que hay mantenimiento, pero no conoce las fechas. Dice que esperar a que se malogre sale más caro. | Casi no hay mantenimiento, solo revisan cuando algo ya se malogró. | **No todos tienen mantenimiento seguido y el trabajador no sabe cuándo toca.** |
| **Seguridad y normas** | Lo ve muy importante porque trabajan con pisos mojados, freidoras y calor. | Lo ve vital: no basta con que la máquina prenda, tiene que ser segura para usarla. | También lo ve importante: una mala reparación puede causar un accidente. | **Los 3 están muy preocupados por su seguridad, aunque no sean técnicos.** |
| **Qué opinan de la plataforma propuesta** | Le parece útil para ver el estado del reporte. Pide seguimiento del ticket, subir fotos, historial y chat con el técnico. | Le parece muy útil y ordenaría el trabajo. Pide reporte rápido con foto/video, saber cuándo llega el técnico, historial y chat. | Le parece muy útil si es rápida y conecta con técnicos de confianza. Pide lo mismo: reporte rápido, seguimiento, chat e historial. | **A los 3 les gusta la idea, siempre que sea fácil de usar. Piden las mismas 4 funciones.** |

#### b) Ideas que se repiten en las 3 entrevistas

1. **No tocan, solo avisan:** los trabajadores detectan señales como ruidos raros, olor a quemado o pequeños toques eléctricos, pero su única opción es avisar al encargado y alejarse. A veces demoran en avisar por miedo a parar la venta y que les llamen la atención.
2. **Los avisos se pierden:** hoy avisan de palabra o por WhatsApp (“la máquina suena raro”), sin foto ni registro. Por eso la misma máquina se malogra varias veces y nadie lleva la cuenta.
3. **La seguridad está primero:** aunque estén en hora pico y con presión por sacar pedidos, los 3 dicen que prefieren apagar el equipo antes que arriesgarse a una descarga. Esto confirma que lo que más valoran es trabajar sin miedo a accidentarse.
4. **Limpiar es el momento de más miedo:** cuando trapean o echan agua cerca de enchufes y cables sienten mucho temor a electrocutarse. No tienen ninguna señal que les confirme que es seguro limpiar.
5. **Quieren algo simple y rápido:** no piden gráficos ni datos complicados. Piden lo mismo en los 3 casos: reportar con 1 clic y foto, saber si ya viene el técnico y a qué hora llega, ver el historial de fallas y poder chatear con el técnico.

#### c) En qué se diferencian

- **No todos tienen el mismo orden:** Mark ya trabaja con tickets y tiempos de 1 a 3 horas, mientras Akemy trabaja en un local donde solo actúan cuando algo se malogra. La solución debe servir para ambos casos.
- **Distinto rubro, mismo problema:** Akemy trabaja en cines y no en comida rápida, pero cuenta lo mismo. Esto muestra que el problema existe en otros locales, aunque por ahora el proyecto se enfoca en cocinas de comida rápida.
- **Distinto nivel de detalle:** Mark y Anyelina ya piensan en usar el historial para decidir si conviene cambiar una máquina que falla mucho, mientras Akemy solo pide que el técnico llegue rápido y sea de confianza.

**Conclusión del segmento:** el trabajador operativo no necesita ver gráficos ni datos técnicos. Necesita tres cosas bien simples; que le digan si es seguro tocar o limpiar, que pueda avisar rápido con su celular o pantalla sin dejar de atender, y que le confirmen que su aviso fue recibido y que ya viene ayuda. Si ElectroLink logra eso, lo van a ver como una protección y no como un control más. 

---

**Segmento 2: Manager del Local, Administrador y Jefe de Tienda**

Para este análisis se revisaron tres entrevistas: Juan Carrion, de 30 años, administrador de comida rápida; Brayan Serna, de 22 años, gerente de tienda Little Caesars Arenales; y Renzo LLontop, de 33 años, perfil gerencial. Los tres son responsables de continuidad operativa, costos, seguridad e inocuidad en locales de alta demanda.

#### A. Resumen comparativo de lo encontrado

| Tema | Juan Carrion | Brayan Serna | Renzo LLontop | En qué coinciden |
|---|---|---|---|---|
| **Cómo gestionan fallas** | Reactivo. Recurre a contactos conocidos y, si no obtiene respuesta, busca en internet. | Jerárquico. Reporta a gerente zonal, quien asigna técnicos tercerizados homologados. Si la urgencia es extrema, busca la cuadrilla más cercana. | Tercerizado fijo. Revisión cada tres meses por norma y empresa externa contratada. Ante una falla, los llama, ellos resuelven y luego facturan. | **Ninguno resuelve con personal propio. Todos dependen de terceros y actúan de forma reactiva cuando falla el sistema eléctrico general.** |
| **Tiempos de respuesta** | Exige inmediatez. Encontrar un técnico es sencillo, pero encontrar uno disponible en el momento, certificado y rápido para el ritmo de comida rápida resulta complejo. | Exige resolución inmediata. En un corte de 30 minutos, fue determinante conectar el grupo electrógeno al tablero general para no detener la operación. | Exige rapidez total. Sin electricidad la tienda queda inoperativa: no es posible cobrar, no funcionan las máquinas de café ni los hornos y se pierde la conexión wifi. Cada minuto detenido representa miles de dólares en pérdida. | **La velocidad es innegociable. Treinta minutos detenidos generan pérdida directa de ventas.** |
| **Cómo les afecta** | Una avería crítica en cocina o refrigeración genera pérdida de ventas, merma de insumos y paralización parcial o total. | Una avería en la batidora industrial por un mal servicio obligó a suspender la producción de masa, trasladar insumos y una máquina pesada desde Miraflores, con un alto costo logístico. | No sufrió por mala instalación interna, pero sí por cortes externos ocurridos entre febrero y marzo. El último corte generó una pérdida económica importante. | **Toda falla crítica frena la venta y genera sobrecosto logístico y operativo.** |
| **Mantenimiento** | Intenta un esquema periódico según tipo de equipo y política corporativa, pero en el sistema eléctrico general termina actuando de forma reactiva. | Maneja un programa periódico en equipos críticos como hornos, sumideros y cámaras, pero reconoce que se prioriza la intervención cuando ya existe una falla. | Cumple revisión cada tres meses por norma y cuenta con un generador pequeño que resulta insuficiente. El preventivo está contratado y no lo gestiona directamente. | **El preventivo existe en documentos y políticas, pero el sistema eléctrico se atiende cuando ya falló.** |
| **Seguridad y criterios de contratación** | Prioriza calidad y confiabilidad sobre costo bajo. Valora rapidez, disponibilidad, certificación, garantía y facturación formal. | Su máxima preocupación es la inocuidad. Teme que personal externo deje residuos o herramientas en zona de preparación. Exige facturación formal, certificación, rapidez y disponibilidad permanente. | Prioriza continuidad y costo beneficio. No le preocupa tanto quién atiende, sino que responda de inmediato y que la tienda no se detenga. | **No contratan por precio. Contratan por certificación, garantía, factura formal y disponibilidad.** |
| **Disposición a pagar suscripción** | Sí, si la tarifa es razonable y garantiza acuerdo de nivel de servicio para emergencias. | Totalmente dispuesto, si reduce tiempos, disminuye la frecuencia de averías y asegura técnicos verificados. Desea una red con estándares comunes. | Postura condicional y escéptica. Si no contara con empresa contratada, sí pagaría. Con su empresa actual, si solo ocurre una falla al año, la mensualidad no resulta rentable. Solo lo considera útil con enfoque puramente preventivo. | **Dos de tres pagarían de inmediato. El tercero solo pagaría si se demuestra retorno preventivo y no solo correctivo.** |
| **Funcionalidades deseadas** | Panel centralizado con historial, acuerdos de servicio definidos, seguimiento en tiempo real, calificación de proveedores y facturación en plataforma. | Historial por equipo o dispositivo, catálogo de certificados por zona con tiempos de atención, alertas y recordatorios de vencimiento, además de facturación formal. | No desea otra aplicación solo para emergencias, pues dejaría de usarla. En una urgencia prefiere llamar antes que abrir una aplicación. Sí valora ver facturas, estado de revisiones y reportes pasados, con botón de llamada directa. | **Todos solicitan la misma base: historial, tiempos de atención definidos, seguimiento y factura. Renzo agrega el filtro de usabilidad.** |

#### B. Ideas que se repiten en las tres entrevistas

1. **Operan a ciegas hasta que ocurre la falla:** abren con lista de verificación en papel y desconocen qué circuito o equipo consume en exceso o presenta fuga. Se enteran cuando se dispara la llave termomagnética en plena hora pico.
2. **Lo reactivo resulta muy costoso:** merma, traslado entre locales, tarifa de emergencia, uso de generador y ventas perdidas. El preventivo programado no evita la falla intempestiva.
3. **El problema no es la falta de técnicos, sino la falta del técnico correcto en el momento necesario:** el dolor no es el precio, es la disponibilidad inmediata, la certificación, el conocimiento del ritmo de comida rápida, el cuidado de la inocuidad y la emisión de factura formal para rendir cuentas a nivel corporativo.
4. **La suscripción solo se justifica si previene:** están dispuestos a pagar una mensualidad, pero no por un directorio. Pagan si garantiza atención prioritaria con acuerdos de servicio medibles, menos averías y evidencia para justificar el gasto ante la gerencia regional.
5. **Desean gestión y no solo alertas:** panel central para varios locales, historial por máquina para decidir entre reemplazo y reparación, recordatorios de mantenimiento regulatorio y preventivo, y facturación dentro de la misma plataforma.
6. **Existe riesgo de abandono:** si ElectroLink se presenta solo como botón de emergencia, no la usarán a diario. Debe aportar valor de consulta frecuente, como consumo en soles por máquina, estado de revisiones y reportes descargables, y resolver la emergencia en un solo toque mediante llamada directa y no solo con un ticket en la aplicación.

#### C. En qué se diferencian

- **Modelo de abastecimiento distinto:** Juan usa red informal y buscadores, Brayan usa red corporativa homologada mediante el nivel zonal, Renzo mantiene contrato fijo con empresa externa. La solución debe servir para los tres casos: no imponer un único proveedor, sino integrar y homologar los existentes y medir su nivel de servicio.
- **Naturaleza del incidente:** Brayan sufrió mala praxis técnica interna en la batidora, Renzo sufrió corte externo de red entre febrero y marzo, Juan teme falla en cocina o refrigeración. Esto obliga a separar en el producto la anomalía interna detectable con sensores IoT de la interrupción externa no prevenible pero mitigable con grupo electrógeno y protocolo definido.
- **Postura frente al pago:** Juan y Brayan son promotores tempranos de la suscripción. Renzo representa el freno económico: exige cálculo de costo beneficio anual y enfoque preventivo puro. Este caso permite justificar el módulo de eficiencia energética con ahorro de 12 por ciento en factura como fuente de pago de la suscripción.
- **Énfasis funcional:** Juan solicita control mediante acuerdos de servicio y calificación, Brayan solicita estandarización e inocuidad mediante protocolos y alertas de vencimiento, Renzo solicita simplicidad extrema para ver facturas y reportes y llamar de inmediato.

**Conclusión del segmento:** el Manager no necesita otro buscador de electricistas. Necesita tres condiciones para firmar: primero, visibilidad preventiva por equipo para no enterarse por el disparo de la llave en viernes por la noche; segundo, respuesta de emergencia garantizada con acuerdo de servicio, seguimiento y facturación formal sin fricción corporativa; y tercero, evidencia descargable para SST, SUNAFIL e INDECI y para justificar sobrecostos ante el nivel regional. Si ElectroLink solo promete monitoreo sin acuerdo operativo, Renzo no renovará. Si combina sensores IoT, acuerdo de servicio y ahorro energético comprobable, Juan y Brayan sí pagarán e impulsarán la red de locales.

---

## 2.3. Needfinding

Continuando con esta sección, se presentan los hallazgos de las entrevistas y la investigación de campo, organizados en herramientas de análisis de necesidades, incluyendo la creación de user personas, matrices de tareas, mapas de empatía y escenarios actuales (as-is).

### 2.3.1. User Personas

Segmento 1:

![assets/cap2/needfinding/arturo_sanchez_user_persona](assets/cap2/needfinding/arturo_sanchez_user_persona.png)

Segmento 2:

![assets/cap2/needfinding/patricia_morales_user_persona](assets/cap2/needfinding/patricia_morales_user_persona.png)

### 2.3.2. User Task Matrix

En esta sección se detallan las tareas que realizan los diferentes segmentos de usuarios representados por los User Personas de ElectroLink, con el objetivo de cumplir sus metas relacionadas con la prevención de accidentes laborales, el monitoreo y control técnico, y la optimización del consumo eléctrico en cadenas de comida rápida.

**Segmento: Trabajadores del Local (Staff Operativo y de Limpieza)**

| Persona | Actividad | Frecuencia | Importancia |
| :--- | :--- | :--- | :--- |
| Arturo Sanchez - Operario de Cocina y Limpieza | Verificar el indicador visual de seguridad antes de baldear o limpiar la cocina | Frecuentemente | Alta |
| Arturo Sanchez - Operario de Cocina y Limpieza | Recibir alertas inmediatas ante fugas de corriente o sobrecalentamiento en máquinas | Frecuentemente | Alta |
| Arturo Sanchez - Operario de Cocina y Limpieza | Reportar anomalías físicas o ruidos extraños en los equipos de cocina | Frecuentemente | Alta |
| Arturo Sanchez - Operario de Cocina y Limpieza | Detener el uso o desconexión de una máquina riesgosa ante una alerta crítica | Ocasionalmente | Alta |
| Arturo Sanchez - Operario de Cocina y Limpieza | Confirmar el restablecimiento seguro de un equipo tras la intervención de mantenimiento | Ocasionalmente | Media |
| Arturo Sanchez - Operario de Cocina y Limpieza | Revisar instructivos rápidos de seguridad y apagado seguro en pantalla de cocina | Ocasionalmente | Media |

---

**Segmento: Managers del Local (Administradores / Jefes de Tienda)**

| Persona | Actividad | Frecuencia | Importancia |
| :--- | :--- | :--- | :--- |
| Patricia Morales - Store Manager | Monitorear en tiempo real la salud de la red y el estado de los equipos críticos | Frecuentemente | Alta |
| Patricia Morales - Store Manager | Recibir y gestionar notificaciones de fugas eléctricas y riesgos de electrocución | Frecuentemente | Alta |
| Patricia Morales - Store Manager | Coordinar servicios de mantenimiento preventivo y correctivo con técnicos | Frecuentemente | Alta |
| Patricia Morales - Store Manager | Analizar reportes de consumo energético detallados por máquina | Ocasionalmente | Alta |
| Patricia Morales - Store Manager | Descargar bitácoras y reportes de seguridad para inspecciones (SUNAFIL / INDECI) | Ocasionalmente | Alta |
| Patricia Morales - Store Manager | Evaluar indicadores de ahorro energético y sobrecostos en la facturación mensual | Ocasionalmente | Alta |
| Patricia Morales - Store Manager | Supervisar el historial de alertas e incidencias técnicas de la tienda | Ocasionalmente | Media |

### 2.3.3. Empathy Mapping

Segmento 1:

![assets/cap2/needfinding/arturo_sanchez_empathy_mapping](assets/cap2/needfinding/arturo_sanchez_empathy_mapping.png)


Segmento 2:

![assets/cap2/needfinding/patricia_morales_empathy_mapping](assets/cap2/needfinding/patricia_morales_empathy_mapping.png)

### 2.3.4. As-is Scenario Mapping

En esta sección se modela la situación operativa y de gestión actual ("As-Is") en las tiendas de comida rápida de Lima Metropolitana, evidenciando las fricciones, riesgos y vacíos tecnológicos que existen antes de la adopción de ElectroLink.

### As-Is Scenario Mapping - Segmento 1: Trabajadores del Local (Staff Operativo y de Limpieza)

| Fases | Fase 1: Inicio de Turno e Inspección Empírica | Fase 2: Operación Diaria Bajo Presión | Fase 3: Aparición de Falla No Notificada | Fase 4: Limpieza y Baldeado de Alto Riesgo | Fase 5: Cierre de Turno y Reporte Verbal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Doing** | Enciende freidoras, tostadoras y hornos directamente por inercia, confiando únicamente en que la máquina encienda sin emitir chispas a simple vista. | Prepara alimentos a alta velocidad en hora pico; manipula perillas, carcasas y switches sin saber si existe una fuga de corriente parásita en la carcasa. | Siente un leve hormigueo ("toque") al rozar la freidora o percibe un olor sutil a cable caliente; no sabe si es normal y duda si avisar para no detener la línea de despacho. | Arroja baldes con agua y desengrasante sobre el piso de la cocina para trapear rápido, pasando trapeadores húmedos cerca de cables de conexión y enchufes industriales a nivel del suelo. | Apaga las máquinas manualmente de prisa para no perder el último transporte nocturno; le avisa de pasada o por WhatsApp al supervisor sobre "el zumbido extraño" del equipo. |
| **Thinking** | *"Ojalá todo prenda bien hoy; no tengo forma de saber si los cables de atrás están pelados o haciendo masa."* | *"Tengo que sacar los combos en menos de 3 minutos, no me da el tiempo para fijarme en detalles técnicos."* | *"Sentí una descarga pequeña al tocar el borde metálico, pero si paro la freidora la jefa me llamará la atención por retrasar los pedidos."* | *"Tengo que baldear con mucho cuidado; el piso está inundado de agua cerca de las conexiones y temo electrocutarme como ocurrió en otros locales."* | *"Ya le dije al encargado que esa máquina da toques; espero que no se le olvide y que mañana nadie se accidente."* |
| **Feeling** | Incertidumbre y resignación. | Estrés constante y distracción por temor al entorno de trabajo. | Miedo, duda e indefensión ante un peligro invisible. | Pánico latente, vulnerabilidad y extrema tensión física. | Agotamiento, frustración e intranquilidad por la seguridad del equipo. |

---

### As-Is Scenario Mapping - Segmento 2: Manager del Local (Administrador / Jefe de Tienda)

| Fases | Fase 1: Apertura y Revisión Manual | Fase 2: Operación Ciegas del Consumo | Fase 3: Ocurrencia de Avería Intempestiva | Fase 4: Mantenimiento Correctivo de Emergencia | Fase 5: Cierre Mensual y Enfrentamiento de Costos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Doing** | Firma checklists físicos de apertura en hojas de papel; verifica visualmente que las luces del tablero no estén bajadas, sin conocer los niveles reales de voltaje ni fugas. | Supervisa la operación de venta ignorando por completo qué equipo específico está provocando picos de demanda o fugas a tierra durante la jornada. | Recibe el reporte urgente del colapso de una conservadora en pleno viernes por la noche; el interruptor termomagnético general salta y deja a oscuras parte de la cocina. | Llama de urgencia a servicios técnicos externos no verificados; suspende temporalmente la venta de ítems del menú y reubica insumos perecibles para evitar mermas masivas. | Recibe la factura eléctrica con un sobrecosto del 20% que no puede justificar ante la gerencia regional; llena manualmente bitácoras desactualizadas ante una inspección de SUNAFIL. |
| **Thinking** | *"Lleno estos formatos de seguridad en papel por protocolo, pero no garantizan que la red interna esté a salvo de un cortocircuito."* | *"No sé qué máquina consume más luz; solo me entero de los gastos cuando llega el recibo a fin de mes."* | *"Justo colapsa en la hora de mayor venta; perderemos miles de soles en pedidos y los insumos de la congeladora corren riesgo."* | *"El técnico cobrará tarifa de emergencia y demorará horas en llegar; la cocina está paralizada y el personal expuesto a riesgos."* | *"El recibo vino altísimo otra vez y no sé qué falló; si me cae una auditoría de SUNAFIL o INDECI no tengo reportes técnicos para sustentar el estado del local."* |
| **Feeling** | Falsa sensación de control y desconfianza en los registros manuales. | Ceguera operativa e impotencia presupuestal. | Desesperación, estrés extremo y alarma ante la paralización de ventas. | Agobio, reactividad y preocupación por la continuidad de la franquicia. | Frustración financiera, incertidumbre legal y alta presión corporativa. |

## 2.4. Ubiquitous Language

### 1. Términos del Dominio de Seguridad y Parámetros Eléctricos

*   **Fuga a tierra (Ground Fault Leakage):** Derivación anómala de corriente eléctrica hacia partes metálicas o carcasa exterior de una máquina debido a fallas en el aislamiento o humedad. Es el principal precursor de descargas eléctricas y accidentes laborales en cocina.
*   **Corriente Residual (Residual Current):** Diferencia medible entre la corriente que entra y la que sale de un circuito cerrado; indica la presencia activa de una fuga hacia tierra o masa.
*   **Sobrecorriente / Sobrecarga (Overcurrent / Overload):** Condición operativa en la que la demanda de corriente supera la capacidad nominal de diseño de un circuito o motor por un tiempo prolongado, generando sobrecalentamiento.
*   **Caída de Tensión (Voltage Sag):** Disminución transitoria del voltaje nominal en la red interna de la tienda producida por el arranque simultáneo de cargas inductivas pesadas (motores, compresores).
*   **Pozo a Tierra (Grounding System):** Mecanismo de seguridad obligatorio en instalaciones eléctricas que disipa hacia el suelo las corrientes de falla y sobretensiones, protegiendo tanto a los operarios como a los equipos.
*   **Temperatura de Circuito/Equipo (Operating Temperature):** Nivel térmico medido en bornes, cables y carcasas de maquinaria para prevenir conatos de incendio y desgaste de material dieléctrico.

### 2. Términos de Hardware e Infraestructura IoT

*   **Kit de Sensores (Sensor Kit):** Conjunto modular de hardware industrial compuesto por transformadores de corriente de núcleo abierto (sensores de efecto Hall/corriente), sondas térmicas y módulos de medición de voltaje instalados sin cortar el suministro de la red.
*   **Gateway IoT (IoT Edge Gateway):** Dispositivo central de comunicaciones local instalado en el tablero general que recolecta, preprocesa y encripta las lecturas de telemetría de los sensores de cocina para enviarlas a la nube mediante Wi-Fi o red celular (4G/LTE).
*   **Tablero de Distribución / General (Distribution Board):** Panel eléctrico que aloja los interruptores termomagnéticos, diferenciales y barras de conexión que alimentan los subcircuitos de la tienda.
*   **Telemetría Eléctrica (Electrical Telemetry):** Flujo de datos periódicos de alta resolución (amperaje, voltaje, factor de potencia, temperatura) transmitido en tiempo real desde el hardware IoT hacia la plataforma cloud.

### 3. Términos de Software, Alertas y Operación en Tienda

*   **Umbral de Disparo (Alert Threshold):** Límite paramétrico preestablecido (ej. corriente de fuga > 30 mA, temperatura de cable > 65 °C) que, al superarse, activa automáticamente eventos de contingencia en el sistema.
*   **Alerta Crítica (Critical Alert / Hazard):** Notificación de máxima prioridad desencadenada por una falla que compromete la vida humana o la integridad estructural de la tienda (ej. fuga eléctrica viva en entorno húmedo). Requiere apagado o bloqueo inmediato.
*   **Alerta Preventiva (Warning / Anomaly):** Notificación temprana emitida cuando una máquina opera fuera de su curva normal de consumo o temperatura, anticipando una falla antes de su interrupción total.
*   **Semáforo de Seguridad (Visual Safety Indicator):** Interfaz simplificada para el personal de piso que traduce métricas técnicas en estados cromáticos comprensibles:
    *   *Verde (Seguro):* Parámetros óptimos; seguro para operar y baldear.
    *   *Amarillo (Precaución):* Fluctuación o anomalía leve registrada; requiere supervisión.
    *   *Rojo (Peligro Inminente):* Fuga activa o sobrecalentamiento crítico; prohibido tocar o limpiar el equipo.
*   **Protocolo de Apagado Seguro (Safe Shutdown Protocol):** Secuencia asistida de instrucciones que guía al personal operativo para aislar la maquinaria comprometida de la fuente de energía antes de intervenirla físicamente.
*   **Bitácora Técnica Digital (Digital Incident Log):** Registro inmutable y cronológico de todas las lecturas de telemetría, anomalías disparadas, alertas notificadas y acciones de mitigación adoptadas por el personal de tienda.

### 4. Términos de Gestión Operativa, Auditoría y Negocio

*   **Monitoreo por Circuito (Circuit-Level Monitoring):** Capacidad analítica de aislar y auditar el comportamiento eléctrico y consumo energético de una sola línea dedicada o máquina específica (ej. freidora de papas, cámara de congelación).
*   **Continuidad Operativa (Uptime / Operational Continuity):** Métrica que evalúa el tiempo que la línea de preparación y despacho de alimentos se mantiene en servicio ininterrumpido durante los horarios de atención al cliente.
*   **Eficiencia de Red (Power Quality Efficiency):** Razón entre la energía activa efectivamente utilizada y la energía reactiva/pérdida facturada por distorsiones armónicas o sobrecargas en equipos envejecidos.
*   **Reporte de Cumplimiento SST (OSH Compliance Report):** Documento descargable generado por la plataforma que consolida evidencias técnicas sobre la estabilidad eléctrica de la tienda, utilizado en auditorías ante la SUNAFIL, OSINERGMIN e INDECI.
*   **Store Manager (Administrador de Tienda):** Usuario directivo responsable de la gestión de costos, cumplimiento normativo, respuesta ante fiscalizaciones y coordinación de órdenes de mantenimiento en el local.
*   **Operario de Cocina / Limpieza (Kitchen Crew):** Usuario operativo expuesto directamente a la interacción física con la maquinaria pesada de cocina y a tareas de limpieza profunda (baldeado de pisos).

# Capítulo III: Requirements Specification

## 3.1. To-Be Scenario Mapping

### To-Be Scenario Mapping - Segmento 1: Trabajadores del Local (Staff Operativo y de Limpieza)

| Fases | Fase 1: Inicio de Turno y Verificación | Fase 2: Operación Diaria de Equipos | Fase 3: Detección y Notificación de Anomalía | Fase 4: Protocolo de Limpieza Segura | Fase 5: Cierre de Turno y Reporte |
| :--- | :--- | :--- |
| **Doing** | Revisa el panel táctil/señalizador local en cocina antes de encender freidoras y hornos. | Trabaja en la preparación de alimentos observando los indicadores visuales en verde. | Escucha una alerta auditiva local y ve que la pantalla cambia a indicador Rojo "Fuga Detectada". | Consulta el estado del equipo en la pantalla local antes de trapear o baldear la zona de cocina. | Presiona el botón de reporte rápido de fin de turno para confirmar equipos seguros. |
| **Thinking** | "Es genial poder ver con una luz verde si los equipos están seguros antes de empezar a trabajar." | "Puedo concentrarme en sacar los pedidos rápido sin miedo a tocar una máquina en mal estado." | "El sistema me avisa de inmediato que hay peligro; debo alejarme y reportar según el protocolo." | "No debo preocuparme por un shock eléctrico al trapear la cocina porque la pantalla me confirma la seguridad." | "Terminé mi turno tranquilo sabiendo que dejé todo reportado sin trámites complicados." |
| **Feeling** | Confianza y tranquilidad. | Seguridad y concentración. | Alerta pero respaldado por la señalización clara. | Alivio y protección. | Satisfacción y seguridad laboral. |

### To-Be Scenario Mapping - Segmento 2: Manager del Local (Administrador / Jefe de Tienda)

| Fases | Fase 1: Supervisión Inicial del Dashboard | Fase 2: Monitoreo Continuo de Consumo | Fase 3: Gestión Inmediata de Alerta Crítica | Fase 4: Coordinación de Mantenimiento | Fase 5: Auditoría y Cierre Mensual |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Doing** | Abre el Dashboard Web de ElectroLink al inicio de la jornada para verificar el estado de la red. | Revisa la gráfica de consumo en kWh y Soles por máquina para identificar ineficiencias. | Recibe una alerta push/SMS sobre sobrecalentamiento en un congelador clave. | Revisa la recomendación del sistema y agenda revisión técnica en horario fuera de pico. | Exporta el reporte consolidado en PDF para la inspección interna y cumplimiento de SST. |
| **Thinking** | "Tengo visibilidad completa de toda la tienda desde mi laptop sin tener que revisar tablero por tablero." | "Veo claramente qué freidora está consumiendo más energía de lo normal este mes." | "La alerta me llegó a tiempo; puedo actuar antes de que la máquina se queme o cause un accidente." | "Puedo programar la reparación técnica sin interrumpir el flujo de ventas de la hora pico." | "Tengo toda la documentación lista y sustentada para presentar ante fiscalizaciones oficiales." |
| **Feeling** | Control y certidumbre. | Claridad y capacidad de optimización. | Urgencia gestionada con efectividad. | Proactividad y alivio. | Respaldo, cumplimiento y profesionalismo. |

---

## 3.2. User Stories

### Epics

| Epic ID | Título | Descripción |
| --- | --- | --- |
| **EP01** | **Presentación y Acceso mediante Landing Page** | Módulo orientado a presentar la propuesta de valor de ElectroLink a visitantes y dirigir hacia la aplicación web. |
| **EP02** | **Gestión de Seguridad Operativa en Tienda** | Módulo orientado a proteger la integridad física del staff operativo mediante monitoreo y señalización local. |
| **EP03** | **Monitoreo Técnico y Alertas para la Administración** | Módulo central para la gestión preventiva, supervisión de red y notificaciones ejecutivas. |
| **EP04** | **Gestión Energética y Costos Operativos** | Módulo para la visualización, desglose y optimización del consumo eléctrico en el local. |
| **EP05** | **Cumplimiento Normativo y Reportes de Seguridad** | Módulo para la generación de evidencias técnicas exigidas por entes reguladores. |
| **EP06** | **Configuración de Perfiles y Control de Acceso** | Módulo administrativo para la personalización de usuarios y acceso a datos del local. |

---

#### User Stories

| ID | Título | Descripción | Criterios de Aceptación | Relacionado con |
| --- | --- | --- | --- | --- |
| **US01** | Conocimiento de propuesta de valor y acceso a aplicación web | Como Visitante, desea conocer la propuesta de valor de ElectroLink en la sección principal de la landing page, para acceder a la aplicación web y explorar el monitoreo eléctrico. | Scenario 1: Consulta exitosa de propuesta de valor<br>**Given** el visitante accede a la sección principal de la landing page<br>**When** consulta el contenido de propuesta de valor<br>**Then** visualiza la descripción del monitoreo eléctrico y el vínculo hacia la aplicación web<br><br>Scenario 2: Acceso exitoso a aplicación web<br>**Given** el visitante selecciona el vínculo hacia la aplicación web<br>**When** el servicio de la aplicación responde<br>**Then** accede a la aplicación web y visualiza el inicio de sesión<br><br>Scenario 3: Vínculo hacia aplicación sin respuesta<br>**Given** el vínculo hacia la aplicación web no responde<br>**When** el visitante selecciona el acceso<br>**Then** visualiza un mensaje de servicio no disponible y recibe la opción de reintentar | EP01 |
| **US02** | Comprensión de problemática operativa del sector | Como Visitante, desea comprender la problemática de seguridad eléctrica en cadenas de comida rápida, para valorar la necesidad de monitoreo continuo. | Scenario 1: Consulta exitosa de problemática<br>**Given** el visitante accede a la sección de problemática<br>**When** consulta el contenido<br>**Then** visualiza datos de riesgo eléctrico y consecuencias operativas<br><br>Scenario 2: Contenido sin carga por falla de red<br>**Given** el contenido de problemática no carga por falla de red<br>**When** el visitante intenta consultar la sección<br>**Then** visualiza un mensaje de contenido no disponible y recibe la opción de reintentar<br><br>Scenario 3: Consulta con conexión inestable<br>**Given** el visitante accede con conexión inestable<br>**When** consulta la sección<br>**Then** visualiza el contenido esencial y recibe el aviso de conexión limitada | EP01 |
| **US03** | Consulta de beneficios de seguridad para personal operativo | Como Visitante del segmento Trabajador del Local, desea conocer los beneficios de seguridad operativa de ElectroLink, para valorar la protección durante la jornada en cocina. | Scenario 1: Consulta exitosa de beneficios operativos<br>**Given** el visitante del segmento Trabajador accede a la sección de beneficios operativos<br>**When** consulta el contenido<br>**Then** visualiza la explicación de alerta temprana y protocolo de actuación segura<br><br>Scenario 2: Equipo con sensor sin señal<br>**Given** el sensor de un equipo no emite señal<br>**When** el visitante consulta el ejemplo de monitoreo<br>**Then** visualiza el aviso de equipo sin supervisión y la recomendación de reporte al Manager<br><br>Scenario 3: Pérdida de conexión durante la consulta<br>**Given** la landing page pierde conexión a internet durante la consulta<br>**When** el visitante intenta ver los beneficios<br>**Then** visualiza el mensaje de reconexión y conserva el acceso al contenido ya cargado | EP01 |
| **US04** | Consulta de beneficios de gestión para administración del local | Como Visitante del segmento Manager del Local, desea conocer los beneficios de gestión energética y control de costos, para valorar la suscripción al servicio. | Scenario 1: Consulta exitosa de beneficios de gestión<br>**Given** el visitante del segmento Manager accede a la sección de beneficios de gestión<br>**When** consulta el contenido<br>**Then** visualiza la explicación de ahorro energético y continuidad operativa<br><br>Scenario 2: Equipo con umbral sin configurar<br>**Given** el umbral de un equipo no se encuentra configurado<br>**When** el visitante consulta el ejemplo de alerta<br>**Then** visualiza el aviso de configuración pendiente y la explicación del valor por defecto<br><br>Scenario 3: Acceso exitoso desde beneficios de gestión<br>**Given** el visitante selecciona el vínculo hacia la aplicación web desde esta sección<br>**When** el servicio responde<br>**Then** accede a la aplicación web y visualiza el inicio de sesión | EP01 |
| **US05** | Comprensión del funcionamiento del ecosistema conectado | Como Visitante, desea comprender el funcionamiento del ecosistema de sensores y analítica, para entender el flujo desde la detección hasta la alerta. | Scenario 1: Consulta exitosa de funcionamiento<br>**Given** el visitante accede a la sección de funcionamiento<br>**When** consulta el contenido<br>**Then** visualiza la explicación del ciclo de medición y generación de alertas<br><br>Scenario 2: Sensor con pérdida de conexión<br>**Given** un sensor pierde conexión con la plataforma<br>**When** el visitante consulta el ejemplo de estado<br>**Then** visualiza el aviso de sensor desconectado y la explicación de almacenamiento temporal<br><br>Scenario 3: Contenido multimedia sin carga<br>**Given** el contenido multimedia no carga<br>**When** el visitante consulta la sección<br>**Then** visualiza la descripción textual alternativa y conserva el acceso al vínculo hacia la aplicación web | EP01 |
| **US06** | Consulta de planes y evidencia para cumplimiento normativo | Como Visitante del segmento Manager del Local, desea conocer los planes de suscripción y la evidencia para fiscalización, para evaluar la contratación del servicio. | Scenario 1: Consulta exitosa de planes<br>**Given** el visitante del segmento Manager accede a la sección de planes<br>**When** consulta el contenido<br>**Then** visualiza la descripción de planes por local y la evidencia para fiscalización<br><br>Scenario 2: Información de precios sin disponibilidad<br>**Given** la información de precios no se encuentra disponible por falla del servicio<br>**When** el visitante consulta la sección<br>**Then** visualiza el mensaje de información temporalmente no disponible y la opción de contacto<br><br>Scenario 3: Vínculo hacia aplicación sin respuesta desde planes<br>**Given** el visitante selecciona el vínculo hacia la aplicación web desde la sección de planes<br>**When** el servicio no responde<br>**Then** visualiza el mensaje de reintento y conserva el acceso al contenido de planes | EP01 |
| **US07** | Solicitud de demostración y contacto comercial | Como Visitante, desea solicitar una demostración del servicio mediante los datos de contacto, para recibir atención comercial y acceso guiado a la aplicación web. | Scenario 1: Solicitud exitosa de demostración<br>**Given** el visitante accede a la sección de contacto<br>**When** registra datos válidos de contacto y solicita la demostración<br>**Then** recibe la confirmación de solicitud y el vínculo hacia la aplicación web<br><br>Scenario 2: Registro con datos inválidos<br>**Given** el visitante registra datos inválidos de contacto<br>**When** solicita la demostración<br>**Then** visualiza el mensaje de datos inválidos y recibe la indicación de corrección<br><br>Scenario 3: Servicio de registro sin respuesta<br>**Given** el servicio de registro no responde<br>**When** el visitante solicita la demostración<br>**Then** visualiza el mensaje de intento no procesado y conserva los datos ingresados para reintentar | EP01 |
| **US08** | Consulta de nivel de riesgo operativo por equipo | Como Trabajador del Local, desea conocer el nivel de riesgo operativo de cada equipo, para decidir su manipulación con seguridad durante la jornada. | Scenario 1: Detección exitosa de condición riesgosa<br>**Given** el sensor registra una fuga de corriente en un equipo<br>**When** el sistema evalúa la medición recibida<br>**Then** comunica el nivel de peligro del equipo y la indicación de no manipulación<br><br>Scenario 2: Sensor sin señal<br>**Given** el sensor de un equipo no emite señal<br>**When** el sistema evalúa el estado de supervisión<br>**Then** comunica el estado sin supervisión y la recomendación de reporte al Manager<br><br>Scenario 3: Panel local sin conexión a internet<br>**Given** el panel local pierde conexión a internet<br>**When** el trabajador consulta el estado de un equipo<br>**Then** conserva la señal local de riesgo y registra el evento para sincronización posterior | EP02 |
| **US09** | Reporte operativo de anomalía en equipo | Como Trabajador del Local, desea reportar una anomalía percibida en un equipo, para alertar al Manager sin interrumpir la atención. | Scenario 1: Reporte exitoso de anomalía<br>**Given** el trabajador percibe un ruido inusual en un equipo<br>**When** registra el reporte operativo con la identificación del equipo<br>**Then** el Manager recibe la alerta con equipo, hora y responsable de turno<br><br>Scenario 2: Panel local sin conexión a internet<br>**Given** el panel local pierde conexión a internet<br>**When** el trabajador registra el reporte operativo<br>**Then** el sistema conserva el reporte en almacenamiento local y lo sincroniza al recuperar la conexión<br><br>Scenario 3: Reporte duplicado para el mismo equipo<br>**Given** existe un reporte abierto para el mismo equipo<br>**When** el trabajador registra un nuevo reporte<br>**Then** el sistema vincula el reporte al caso existente y comunica la confirmación al trabajador | EP02 |
| **US10** | Recepción de aviso sonoro ante fuga crítica | Como Trabajador del Local, desea recibir un aviso sonoro local ante una fuga crítica, para alejarse del equipo con rapidez. | Scenario 1: Fuga crítica con aviso exitoso<br>**Given** el sensor registra una fuga de corriente crítica en un equipo<br>**When** el sistema evalúa la medición recibida<br>**Then** emite el aviso sonoro local y comunica la indicación de alejamiento<br><br>Scenario 2: Panel local sin conexión a internet<br>**Given** el panel local pierde conexión a internet<br>**When** el sensor registra una fuga crítica<br>**Then** emite el aviso sonoro local y registra el evento para sincronización posterior<br><br>Scenario 3: Sensor sin señal<br>**Given** el sensor de un equipo no emite señal<br>**When** el sistema evalúa el estado de supervisión<br>**Then** comunica el estado sin supervisión y la recomendación de reporte al Manager | EP02 |
| **US11** | Confirmación de condición segura para limpieza | Como Trabajador del Local, desea confirmar la condición segura del área antes de la limpieza, para realizar el aseo sin riesgo eléctrico. | Scenario 1: Confirmación exitosa de condición segura<br>**Given** el circuito del área se encuentra aislado<br>**When** el trabajador consulta la condición de seguridad del área<br>**Then** recibe la confirmación de área segura para limpieza<br><br>Scenario 2: Condición insegura del área<br>**Given** el circuito del área mantiene energía<br>**When** el trabajador consulta la condición de seguridad del área<br>**Then** recibe la indicación de no limpieza y la recomendación de reporte al Manager<br><br>Scenario 3: Sensor sin señal<br>**Given** el sensor del área no emite señal<br>**When** el trabajador consulta la condición de seguridad del área<br>**Then** recibe el aviso de estado sin verificación y la recomendación de no limpieza | EP02 |
| **US12** | Consulta de protocolo de apagado seguro | Como Trabajador del Local, desea conocer el protocolo de apagado seguro de un equipo, para actuar con seguridad ante una alerta. | Scenario 1: Consulta exitosa de protocolo<br>**Given** el equipo cuenta con protocolo de apagado definido<br>**When** el trabajador consulta el protocolo del equipo en alerta<br>**Then** recibe la secuencia de pasos seguros para el corte de energía<br><br>Scenario 2: Protocolo sin definir para el equipo<br>**Given** el equipo no cuenta con protocolo de apagado definido<br>**When** el trabajador consulta el protocolo del equipo<br>**Then** recibe la indicación de no manipulación y la recomendación de reporte al Manager<br><br>Scenario 3: Panel local sin conexión a internet<br>**Given** el panel local pierde conexión a internet<br>**When** el trabajador consulta el protocolo de un equipo<br>**Then** recibe el protocolo conservado en almacenamiento local | EP02 |
| **US13** | Registro de estado de equipos al cierre de turno | Como Trabajador del Local, desea registrar el estado de los equipos al cierre de turno, para dejar constancia al siguiente grupo de trabajo. | Scenario 1: Cierre de turno con registro exitoso<br>**Given** el trabajador finaliza su turno en cocina<br>**When** registra el cierre con el estado de los equipos<br>**Then** el sistema conserva el registro con responsable y hora y lo comunica al Manager<br><br>Scenario 2: Panel local sin conexión a internet<br>**Given** el panel local pierde conexión a internet<br>**When** el trabajador registra el cierre de turno<br>**Then** el sistema conserva el registro en almacenamiento local y lo sincroniza al recuperar la conexión<br><br>Scenario 3: Cierre sin responsable identificado<br>**Given** ningún trabajador se encuentra identificado en el turno<br>**When** se intenta registrar el cierre de turno<br>**Then** el sistema solicita la identificación del responsable y conserva el intento como pendiente | EP02 |
| **US14** | Consulta de guía de actuación ante incidente eléctrico | Como Trabajador del Local, desea conocer la guía de actuación ante un incidente eléctrico, para apoyar con seguridad a un compañero afectado. | Scenario 1: Consulta exitosa de guía<br>**Given** ocurre un incidente eléctrico en cocina<br>**When** el trabajador consulta la guía de actuación<br>**Then** recibe las instrucciones de aislamiento y socorro inmediato<br><br>Scenario 2: Panel local sin conexión a internet<br>**Given** el panel local pierde conexión a internet<br>**When** el trabajador consulta la guía de actuación<br>**Then** recibe la guía conservada en almacenamiento local<br><br>Scenario 3: Guía sin contenido disponible<br>**Given** la guía de actuación no se encuentra disponible para el local<br>**When** el trabajador consulta la guía<br>**Then** recibe la indicación de no intervención directa y la recomendación de aviso al Manager | EP02 |
| **US15** | Advertencia por humedad cerca de tableros | Como Trabajador del Local, desea conocer la condición de humedad cerca de tableros, para evitar la operación en superficie riesgosa. | Scenario 1: Detección exitosa de humedad<br>**Given** el sensor ambiental registra humedad excesiva cerca del tablero<br>**When** el sistema evalúa la medición recibida<br>**Then** comunica la advertencia de superficie húmeda y la recomendación de no conexión<br><br>Scenario 2: Sensor ambiental sin señal<br>**Given** el sensor ambiental no emite señal<br>**When** el sistema evalúa el estado de supervisión<br>**Then** comunica el estado sin supervisión ambiental y la recomendación de precaución<br><br>Scenario 3: Panel local sin conexión a internet<br>**Given** el panel local pierde conexión a internet<br>**When** el sensor ambiental registra humedad excesiva<br>**Then** conserva la advertencia local y registra el evento para sincronización posterior | EP02 |
| **US16** | Consulta de estado de la red eléctrica del local | Como Manager del Local, desea conocer el estado de la red eléctrica del local, para anticipar fallas en horas de alta demanda. | Scenario 1: Consulta exitosa del estado de red<br>**Given** los sensores del local emiten señal con normalidad<br>**When** el Manager consulta el estado de la red eléctrica<br>**Then** recibe el estado técnico con voltaje y temperatura por equipo<br><br>Scenario 2: Sensor sin señal<br>**Given** el sensor de un equipo no emite señal<br>**When** el Manager consulta el estado de la red eléctrica<br>**Then** recibe el estado sin supervisión para ese equipo con la recomendación de revisión<br><br>Scenario 3: Conexión a internet interrumpida<br>**Given** la conexión a internet del local se interrumpe<br>**When** el Manager consulta el estado de la red eléctrica<br>**Then** recibe el último estado sincronizado con el aviso de datos no actualizados | EP03 |
| **US17** | Recepción de alertas automáticas de emergencia | Como Manager del Local, desea recibir alertas automáticas ante sobrevoltajes o fugas de energía, para actuar con rapidez. | Scenario 1: Alerta exitosa ante sobrecorriente<br>**Given** el sensor registra amperaje sobre el límite seguro en un equipo<br>**When** el sistema evalúa la medición recibida<br>**Then** envía la alerta de emergencia al Manager con equipo y nivel de severidad<br><br>Scenario 2: Canal principal sin disponibilidad<br>**Given** el canal principal de notificación no se encuentra disponible<br>**When** el sistema genera una alerta crítica<br>**Then** envía la alerta por el canal alternativo y registra el cambio de canal<br><br>Scenario 3: Umbral sin configurar<br>**Given** el umbral del equipo no se encuentra configurado<br>**When** el sensor registra una medición elevada<br>**Then** aplica el valor por defecto y comunica el aviso de configuración pendiente | EP03 |
| **US18** | Definición de límites de temperatura y amperaje por equipo | Como Manager del Local, desea definir los límites de temperatura y amperaje por equipo, para adaptar las alertas a cada máquina. | Scenario 1: Definición exitosa de límites<br>**Given** el Manager define límites dentro del rango válido para una freidora<br>**When** guarda la configuración del equipo<br>**Then** el sistema aplica la nueva lógica de alertas para ese equipo<br><br>Scenario 2: Valor fuera de rango válido<br>**Given** el Manager define un límite fuera del rango válido<br>**When** intenta guardar la configuración<br>**Then** el sistema rechaza el valor y solicita la corrección con el rango permitido<br><br>Scenario 3: Equipo con umbral sin configurar<br>**Given** un equipo no cuenta con umbral configurado<br>**When** el Manager consulta la configuración del equipo<br>**Then** el sistema muestra el valor por defecto con el aviso de configuración pendiente | EP03 |
| **US19** | Consulta de historial de alertas con filtros | Como Manager del Local, desea consultar el historial de alertas con filtros por fecha, severidad y equipo, para analizar patrones de falla recurrentes. | Scenario 1: Consulta exitosa con filtros<br>**Given** existen alertas registradas en el periodo consultado<br>**When** el Manager aplica filtros por severidad y equipo<br>**Then** recibe el listado de alertas que cumplen los filtros<br><br>Scenario 2: Consulta sin resultados<br>**Given** no existen alertas para los filtros aplicados<br>**When** el Manager aplica los filtros<br>**Then** recibe el mensaje de búsqueda sin resultados y la opción de ampliar el periodo<br><br>Scenario 3: Conexión a internet interrumpida<br>**Given** la conexión a internet se interrumpe<br>**When** el Manager consulta el historial<br>**Then** recibe el último historial sincronizado con el aviso de datos no actualizados | EP03 |
| **US20** | Asignación de alerta a técnico de mantenimiento | Como Manager del Local, desea asignar una alerta a un técnico de mantenimiento, para programar la revisión oportuna del equipo. | Scenario 1: Asignación exitosa de alerta<br>**Given** existe una alerta pendiente de atención<br>**When** el Manager asigna la alerta a un técnico disponible<br>**Then** el técnico recibe el detalle del equipo con nivel de urgencia y plazo sugerido<br><br>Scenario 2: Técnico sin disponibilidad<br>**Given** el técnico seleccionado no se encuentra disponible<br>**When** el Manager asigna la alerta<br>**Then** el sistema sugiere un técnico alternativo y conserva la alerta como pendiente<br><br>Scenario 3: Alerta ya atendida<br>**Given** la alerta ya cuenta con atención registrada<br>**When** el Manager intenta asignarla<br>**Then** el sistema informa el estado atendido y vincula el intento al caso existente | EP03 |
| **US21** | Consulta de estado de conexión de sensores | Como Manager del Local, desea conocer el estado de conexión de cada sensor, para asegurar cobertura total de monitoreo en cocina. | Scenario 1: Consulta exitosa de conectividad<br>**Given** los sensores emiten señal con normalidad<br>**When** el Manager consulta la conectividad<br>**Then** recibe el estado conectado por sensor y equipo asociado<br><br>Scenario 2: Sensor sin señal<br>**Given** un sensor deja de emitir señal<br>**When** el sistema evalúa la comunicación esperada<br>**Then** comunica el estado desconectado con hora de última señal y equipo afectado<br><br>Scenario 3: Conexión a internet interrumpida<br>**Given** la conexión a internet del local se interrumpe<br>**When** el Manager consulta la conectividad<br>**Then** recibe el último estado sincronizado con el aviso de verificación pendiente | EP03 |
| **US22** | Recepción de recomendaciones de mantenimiento predictivo | Como Manager del Local, desea recibir recomendaciones de mantenimiento predictivo, para programar revisiones sin afectar la venta. | Scenario 1: Recomendación exitosa de mantenimiento<br>**Given** el sistema detecta desgaste elevado en un horno<br>**When** la probabilidad de falla supera el límite definido<br>**Then** el Manager recibe la recomendación con ventana sugerida fuera de hora pico<br><br>Scenario 2: Datos insuficientes para recomendación<br>**Given** el equipo cuenta con pocas mediciones históricas<br>**When** el sistema evalúa la probabilidad de falla<br>**Then** comunica la espera de más mediciones y conserva el monitoreo reforzado<br><br>Scenario 3: Sensor sin señal<br>**Given** el sensor del equipo no emite señal<br>**When** el sistema evalúa la necesidad de mantenimiento<br>**Then** comunica la recomendación de revisión de conectividad antes del mantenimiento | EP03 |
| **US23** | Consulta de responsable de turno durante alerta | Como Manager del Local, desea conocer el responsable de turno durante una alerta, para el seguimiento operativo correspondiente. | Scenario 1: Consulta exitosa de responsable<br>**Given** una alerta cuenta con turno y responsable registrados<br>**When** el Manager consulta el detalle de la alerta<br>**Then** recibe el nombre del trabajador y el turno correspondiente<br><br>Scenario 2: Alerta sin responsable identificado<br>**Given** la alerta no cuenta con responsable identificado<br>**When** el Manager consulta el detalle<br>**Then** recibe el aviso de responsable sin identificar y la opción de completar el registro<br><br>Scenario 3: Turno sin conexión a internet<br>**Given** la conexión a internet se interrumpe durante el turno<br>**When** el Manager consulta el responsable de una alerta<br>**Then** recibe el último registro sincronizado con el aviso de verificación pendiente | EP03 |
| **US24** | Consulta de consumo eléctrico por equipo | Como Manager del Local, desea conocer el consumo eléctrico detallado por máquina, para identificar los equipos que elevan la factura mensual. | Scenario 1: Consulta exitosa por periodo<br>**Given** existen mediciones registradas en el periodo consultado<br>**When** el Manager consulta el consumo por equipo<br>**Then** recibe el detalle en energía y costo estimado por máquina<br><br>Scenario 2: Periodo sin mediciones<br>**Given** no existen mediciones en el periodo consultado<br>**When** el Manager consulta el consumo por equipo<br>**Then** recibe el mensaje de periodo sin datos y la opción de ampliar el rango<br><br>Scenario 3: Sensor sin señal<br>**Given** el sensor de un equipo no emite señal<br>**When** el Manager consulta el consumo por equipo<br>**Then** recibe el consumo parcial con el aviso de equipo sin supervisión | EP04 |
| **US25** | Comparación de consumo entre periodos | Como Manager del Local, desea comparar el gasto energético entre periodos, para evaluar si las medidas de ahorro generan resultado. | Scenario 1: Comparación exitosa entre meses<br>**Given** existen mediciones en ambos periodos comparados<br>**When** el Manager solicita la comparación mensual<br>**Then** recibe la variación porcentual de consumo y costo<br><br>Scenario 2: Periodo sin mediciones<br>**Given** uno de los periodos no cuenta con mediciones<br>**When** el Manager solicita la comparación<br>**Then** recibe el aviso de comparación parcial con el periodo disponible<br><br>Scenario 3: Conexión a internet interrumpida<br>**Given** la conexión a internet se interrumpe<br>**When** el Manager solicita la comparación<br>**Then** recibe la última comparación sincronizada con el aviso de datos no actualizados | EP04 |
| **US26** | Detección de consumo fuera de horario comercial | Como Manager del Local, desea conocer consumos registrados fuera del horario comercial, para detectar máquinas encendidas por error. | Scenario 1: Detección exitosa fuera de horario<br>**Given** un equipo registra consumo sobre el modo reposo con local cerrado<br>**When** el sistema evalúa la medición recibida<br>**Then** envía la alerta de consumo inusual con equipo y hora<br><br>Scenario 2: Consumo dentro del modo reposo<br>**Given** el equipo mantiene consumo dentro del modo reposo<br>**When** el sistema evalúa la medición<br>**Then** conserva el registro sin generar alerta<br><br>Scenario 3: Sensor sin señal<br>**Given** el sensor del equipo no emite señal durante la noche<br>**When** el sistema evalúa la cobertura nocturna<br>**Then** comunica el estado sin supervisión nocturna y la recomendación de revisión | EP04 |
| **US27** | Proyección de costo eléctrico al cierre de mes | Como Manager del Local, desea conocer la proyección del costo eléctrico al cierre del mes, para ajustar el presupuesto operativo del local. | Scenario 1: Proyección exitosa con datos suficientes<br>**Given** el mes cuenta con mediciones suficientes para estimación<br>**When** el Manager consulta la proyección<br>**Then** recibe el monto total estimado con la tarifa vigente<br><br>Scenario 2: Datos insuficientes para proyección<br>**Given** el mes cuenta con pocas mediciones registradas<br>**When** el Manager consulta la proyección<br>**Then** recibe el aviso de estimación preliminar y la fecha sugerida de nueva consulta<br><br>Scenario 3: Tarifa sin actualizar<br>**Given** la tarifa eléctrica no se encuentra actualizada<br>**When** el Manager consulta la proyección<br>**Then** recibe la estimación con la última tarifa disponible y el aviso de actualización pendiente | EP04 |
| **US28** | Descarga de reporte de eficiencia energética | Como Manager del Local, desea descargar el reporte de consumo energético, para presentarlo en la revisión de costos con gerencia. | Scenario 1: Descarga exitosa de reporte<br>**Given** existen mediciones en el periodo solicitado<br>**When** el Manager solicita la descarga del reporte<br>**Then** recibe el archivo con el desglose diario por equipo<br><br>Scenario 2: Periodo sin mediciones<br>**Given** no existen mediciones en el periodo solicitado<br>**When** el Manager solicita la descarga<br>**Then** recibe el mensaje de reporte sin datos y la opción de cambiar el periodo<br><br>Scenario 3: Servicio de generación sin respuesta<br>**Given** el servicio de generación no responde<br>**When** el Manager solicita la descarga<br>**Then** recibe el mensaje de intento no procesado y conserva la solicitud como pendiente | EP04 |
| **US29** | Definición de meta mensual de consumo por tienda | Como Manager del Local, desea definir una meta mensual de consumo para la tienda, para recibir avisos antes de superar el presupuesto energético. | Scenario 1: Definición exitosa de meta<br>**Given** el Manager define una meta dentro del rango válido<br>**When** guarda la meta mensual<br>**Then** el sistema aplica el seguimiento con aviso al alcanzar el porcentaje definido<br><br>Scenario 2: Meta fuera de rango válido<br>**Given** el Manager define una meta fuera del rango válido<br>**When** intenta guardar la meta<br>**Then** el sistema rechaza el valor y solicita la corrección<br><br>Scenario 3: Consumo próximo a la meta<br>**Given** el consumo acumulado se acerca a la meta definida<br>**When** el sistema evalúa el avance mensual<br>**Then** envía la advertencia de presupuesto con el avance actual | EP04 |
| **US30** | Descarga de reporte de seguridad para fiscalización | Como Manager del Local, desea descargar el historial de eventos de seguridad eléctrica, para presentar evidencia formal ante inspecciones. | Scenario 1: Descarga exitosa de reporte<br>**Given** existen eventos de seguridad registrados en el periodo<br>**When** el Manager solicita la descarga del reporte<br>**Then** recibe el documento con el registro cronológico de alertas atendidas<br><br>Scenario 2: Periodo sin eventos registrados<br>**Given** no existen eventos en el periodo solicitado<br>**When** el Manager solicita la descarga<br>**Then** recibe el mensaje de reporte sin datos y la opción de cambiar el periodo<br><br>Scenario 3: Servicio de generación sin respuesta<br>**Given** el servicio de generación no responde<br>**When** el Manager solicita la descarga<br>**Then** recibe el mensaje de intento no procesado y conserva la solicitud como pendiente | EP05 |
| **US31** | Registro de lista de verificación semanal de red | Como Manager del Local, desea completar la lista de verificación semanal de la red, para dejar constancia del cumplimiento de estándares de seguridad. | Scenario 1: Registro exitoso de verificación<br>**Given** inicia la semana con verificación pendiente<br>**When** el Manager completa la lista de verificación<br>**Then** el sistema guarda el registro con fecha y responsable<br><br>Scenario 2: Verificación incompleta<br>**Given** la lista cuenta con preguntas sin responder<br>**When** el Manager intenta guardar el registro<br>**Then** el sistema informa las preguntas pendientes y conserva el avance como borrador<br><br>Scenario 3: Conexión a internet interrumpida<br>**Given** la conexión a internet se interrumpe<br>**When** el Manager completa la verificación<br>**Then** el sistema conserva el registro local y lo sincroniza al recuperar la conexión | EP05 |
| **US32** | Registro de constancia de mantenimiento realizado | Como Manager del Local, desea registrar la constancia de mantenimiento emitida por el técnico, para mantener la trazabilidad de reparaciones ante auditorías. | Scenario 1: Registro exitoso de constancia<br>**Given** concluye la reparación de un equipo<br>**When** el Manager registra la constancia del técnico en la ficha del equipo<br>**Then** el sistema actualiza la fecha del último mantenimiento efectuado<br><br>Scenario 2: Constancia con datos inválidos<br>**Given** la constancia presenta datos inválidos<br>**When** el Manager intenta registrarla<br>**Then** el sistema rechaza el registro y solicita la corrección<br><br>Scenario 3: Equipo sin historial previo<br>**Given** el equipo no cuenta con mantenimientos previos<br>**When** el Manager registra la primera constancia<br>**Then** el sistema crea el historial del equipo con la fecha registrada | EP05 |
| **US33** | Consulta de nivel de cumplimiento normativo del local | Como Manager del Local, desea conocer el nivel de cumplimiento normativo del local, para corregir observaciones antes de una inspección. | Scenario 1: Consulta exitosa de cumplimiento<br>**Given** el local cuenta con registros de verificación y mantenimientos<br>**When** el Manager consulta el cumplimiento normativo<br>**Then** recibe el porcentaje global de salud técnica del local<br><br>Scenario 2: Registros insuficientes para cálculo<br>**Given** el local cuenta con pocos registros de verificación<br>**When** el Manager consulta el cumplimiento<br>**Then** recibe el cálculo parcial con la lista de registros faltantes<br><br>Scenario 3: Sensor sin señal<br>**Given** varios sensores no emiten señal<br>**When** el Manager consulta el cumplimiento<br>**Then** recibe el nivel calculado con el aviso de cobertura parcial de monitoreo | EP05 |
| **US34** | Recepción de aviso de vencimiento de mantenimiento | Como Manager del Local, desea recibir avisos antes del vencimiento del mantenimiento de un equipo, para evitar operar con maquinaria sin certificación. | Scenario 1: Aviso exitoso de vencimiento próximo<br>**Given** faltan pocos días para el vencimiento de revisión de un equipo<br>**When** el Manager consulta el panel de tareas<br>**Then** recibe la notificación con equipo y fecha de vencimiento<br><br>Scenario 2: Equipo sin fecha de mantenimiento<br>**Given** un equipo no cuenta con fecha de mantenimiento registrada<br>**When** el sistema evalúa los vencimientos<br>**Then** comunica el aviso de fecha pendiente con la opción de registro<br><br>Scenario 3: Conexión a internet interrumpida<br>**Given** la conexión a internet se interrumpe<br>**When** se acerca un vencimiento<br>**Then** el sistema conserva el aviso local y lo sincroniza al recuperar la conexión | EP05 |
| **US35** | Registro de cuentas para trabajadores | Como Manager del Local, desea registrar cuentas para los operarios de cocina, para permitir su identificación al inicio de turnos. | Scenario 1: Registro exitoso de cuenta<br>**Given** se incorpora un nuevo trabajador al local<br>**When** el Manager registra sus datos laborales<br>**Then** el sistema crea la cuenta con credencial de acceso rápido para tienda<br><br>Scenario 2: Datos inválidos de trabajador<br>**Given** los datos del trabajador presentan errores<br>**When** el Manager intenta registrar la cuenta<br>**Then** el sistema rechaza el registro y solicita la corrección<br><br>Scenario 3: Cuenta duplicada<br>**Given** ya existe una cuenta activa para el mismo trabajador<br>**When** el Manager intenta registrar una nueva cuenta<br>**Then** el sistema informa la duplicidad y conserva la cuenta existente | EP06 |
| **US36** | Selección de canales de notificación preferidos | Como Manager del Local, desea elegir los canales de recepción de alertas, para ajustar la comunicación a su disponibilidad de señal. | Scenario 1: Selección exitosa de canal<br>**Given** el Manager elige un canal disponible como primario<br>**When** guarda su preferencia de notificación<br>**Then** el sistema dirige las alertas críticas al canal elegido<br><br>Scenario 2: Canal primario sin disponibilidad<br>**Given** el canal primario no se encuentra disponible<br>**When** el sistema genera una alerta crítica<br>**Then** envía la alerta por el canal alternativo y registra el cambio<br><br>Scenario 3: Preferencia sin definir<br>**Given** el Manager no define canal preferido<br>**When** el sistema genera una alerta<br>**Then** aplica el canal por defecto y comunica la opción de personalización | EP06 |
| **US37** | Acceso seguro a la plataforma web | Como Manager del Local, desea acceder con credenciales seguras a la plataforma, para proteger la información operativa del local. | Scenario 1: Acceso exitoso con credenciales válidas<br>**Given** el Manager cuenta con credenciales válidas<br>**When** ingresa sus credenciales en el inicio de sesión<br>**Then** el sistema otorga acceso a la gestión del local<br><br>Scenario 2: Credenciales inválidas<br>**Given** las credenciales ingresadas no son válidas<br>**When** el Manager intenta acceder<br>**Then** el sistema rechaza el acceso y registra el intento fallido<br><br>Scenario 3: Cuenta bloqueada por intentos reiterados<br>**Given** la cuenta supera los intentos fallidos permitidos<br>**When** el Manager intenta acceder<br>**Then** el sistema mantiene el bloqueo temporal y comunica la opción de recuperación | EP06 |
| **US38** | Recuperación de acceso mediante correo | Como Manager del Local, desea recuperar el acceso mediante correo electrónico, para restablecer su clave con seguridad. | Scenario 1: Solicitud exitosa de recuperación<br>**Given** el correo se encuentra registrado en la plataforma<br>**When** el Manager solicita la recuperación<br>**Then** recibe el enlace seguro de restablecimiento con vigencia limitada<br><br>Scenario 2: Correo sin registro<br>**Given** el correo no se encuentra registrado<br>**When** el Manager solicita la recuperación<br>**Then** recibe el mensaje de correo sin registro y la opción de contacto con soporte<br><br>Scenario 3: Enlace vencido<br>**Given** el enlace de restablecimiento supera la vigencia permitida<br>**When** el Manager intenta usarlo<br>**Then** el sistema rechaza el enlace y ofrece la generación de uno nuevo | EP06 |
| **US39** | Ordenamiento de equipos según distribución de cocina | Como Manager del Local, desea ordenar la ubicación de los equipos según la distribución real de la cocina, para ubicar con rapidez la máquina en falla. | Scenario 1: Ordenamiento exitoso de equipos<br>**Given** el local cuenta con equipos registrados<br>**When** el Manager registra la ubicación de cada equipo<br>**Then** el sistema conserva el diseño espacial del local<br><br>Scenario 2: Ubicación duplicada<br>**Given** dos equipos comparten la misma ubicación registrada<br>**When** el Manager guarda el diseño<br>**Then** el sistema informa la duplicidad y solicita la corrección<br><br>Scenario 3: Equipo sin ubicación registrada<br>**Given** un equipo no cuenta con ubicación registrada<br>**When** el Manager consulta el diseño espacial<br>**Then** el sistema muestra el equipo en la lista de pendientes de ubicación | EP06 |
| **US40** | Registro de firma de conformidad | Como Manager del Local, desea registrar su firma de conformidad, para validar los reportes descargables de inspección. | Scenario 1: Registro exitoso de firma<br>**Given** la firma cumple el formato permitido<br>**When** el Manager registra su firma<br>**Then** el sistema la asocia a su cuenta para futuros reportes<br><br>Scenario 2: Firma con formato inválido<br>**Given** la firma no cumple el formato permitido<br>**When** el Manager intenta registrarla<br>**Then** el sistema rechaza el archivo y solicita un formato válido<br><br>Scenario 3: Generación de reporte con firma<br>**Given** el Manager cuenta con firma registrada<br>**When** solicita la descarga de un reporte normativo<br>**Then** el sistema incluye la firma al pie del documento generado | EP06 |
| **US41** | Consulta de bitácora de acciones en tienda | Como Manager del Local, desea consultar la bitácora de acciones realizadas en tienda, para verificar quién atendió cada alerta. | Scenario 1: Consulta exitosa por fecha<br>**Given** existen acciones registradas en la fecha consultada<br>**When** el Manager consulta la bitácora con filtro de fecha<br>**Then** recibe el listado con hora, responsable y acción ejecutada<br><br>Scenario 2: Fecha sin acciones registradas<br>**Given** no existen acciones en la fecha consultada<br>**When** el Manager consulta la bitácora<br>**Then** recibe el mensaje de fecha sin registros y la opción de ampliar el rango<br><br>Scenario 3: Conexión a internet interrumpida<br>**Given** la conexión a internet se interrumpe<br>**When** el Manager consulta la bitácora<br>**Then** recibe la última bitácora sincronizada con el aviso de datos no actualizados | EP06 |
| **US42** | Activación de pausa temporal de interacción del panel | Como Trabajador del Local, desea activar la pausa temporal de interacción del panel, para asear el equipo sin generar acciones involuntarias. | Scenario 1: Activación exitosa de pausa<br>**Given** el trabajador inicia el aseo del panel<br>**When** activa la pausa temporal de interacción<br>**Then** el panel conserva la señal de riesgo visible e ignora interacciones durante el periodo definido<br><br>Scenario 2: Alerta crítica durante la pausa<br>**Given** la pausa temporal se encuentra activa<br>**When** el sensor registra una fuga crítica<br>**Then** el sistema interrumpe la pausa y emite el aviso sonoro con la indicación de alejamiento<br><br>Scenario 3: Panel local sin conexión a internet<br>**Given** el panel local pierde conexión a internet<br>**When** el trabajador activa la pausa temporal<br>**Then** el sistema aplica la pausa local y registra el evento para sincronización posterior | EP02 |

---

### Technical Stories

Las historias técnicas se implementan como módulos internos de una única API en ASP.NET Core, siguiendo el estilo de monolito modular definido para ElectroLink. Por ello, cada historia identifica el módulo responsable dentro de esa API y no un microservicio independiente.

| ID | Título | Descripción | Criterios de Aceptación | Relacionado con |
| --- | --- | --- | --- | --- |
| **TS01** | Ingesta de lecturas de sensores en el módulo Electrical Monitoring | Como Developer, desea implementar la ingesta de lecturas de sensores en el módulo Electrical Monitoring del monolito modular, para persistir telemetría con trazabilidad por dispositivo y equipo. | Scenario 1: Ingesta exitosa de lectura válida<br>**Given** el gateway envía una lectura válida con identificación de dispositivo y equipo<br>**When** el módulo Electrical Monitoring recibe la solicitud de ingesta<br>**Then** responde éxito y persiste la medición con marca temporal y origen<br><br>Scenario 2: Carga útil inválida<br>**Given** el gateway envía una lectura con datos inválidos<br>**When** el módulo Electrical Monitoring recibe la solicitud de ingesta<br>**Then** responde error de validación y descarta la medición con registro de causa<br><br>Scenario 3: Lectura duplicada<br>**Given** el módulo Electrical Monitoring recibe una lectura ya persistida con igual identificador<br>**When** evalúa la solicitud recibida<br>**Then** responde éxito sin duplicar el registro y conserva la trazabilidad original | EP03 |
| **TS02** | Distribución de alertas en el módulo Alert Management | Como Developer, desea implementar la distribución de alertas en el módulo Alert Management del monolito modular, para clasificar eventos por severidad y dirigir cada aviso al destino definido. | Scenario 1: Distribución exitosa de alerta crítica<br>**Given** existe un evento clasificado como crítico<br>**When** el módulo Alert Management recibe la solicitud de distribución<br>**Then** responde éxito y dirige el aviso al panel local y al Manager con severidad y equipo<br><br>Scenario 2: Evento con severidad sin clasificar<br>**Given** el evento no cuenta con severidad clasificada<br>**When** el módulo Alert Management recibe la solicitud de distribución<br>**Then** responde error de clasificación y conserva el evento como pendiente de revisión<br><br>Scenario 3: Destino sin disponibilidad<br>**Given** el destino principal no se encuentra disponible<br>**When** el módulo Alert Management distribuye la alerta<br>**Then** responde éxito parcial y redirige al destino alternativo con registro del cambio | EP03 |
| **TS03** | Sincronización del panel tras pérdida de conexión en el módulo Electrical Monitoring | Como Developer, desea implementar la sincronización del panel tras la pérdida de conexión en el módulo Electrical Monitoring del monolito modular, para recuperar mediciones y eventos sin pérdida de información. | Scenario 1: Sincronización exitosa con eventos pendientes<br>**Given** el panel conserva eventos en almacenamiento local tras la interrupción<br>**When** la conexión se restablece y solicita la sincronización<br>**Then** responde éxito y persiste los eventos con marca temporal original<br><br>Scenario 2: Sincronización sin eventos pendientes<br>**Given** el panel no conserva eventos pendientes<br>**When** solicita la sincronización<br>**Then** responde éxito sin cambios y actualiza la hora de última sincronización<br><br>Scenario 3: Almacenamiento local al límite<br>**Given** el almacenamiento local alcanza el límite definido<br>**When** el panel intenta conservar un nuevo evento<br>**Then** prioriza el evento crítico más reciente y registra la rotación aplicada | EP02 |
| **TS04** | Generación de reporte SST en el módulo Analytics | Como Developer, desea implementar la generación del reporte SST en el módulo Analytics del monolito modular, para entregar evidencia inmutable con firma de conformidad. | Scenario 1: Generación exitosa de reporte<br>**Given** existen eventos y firma registrados en el periodo<br>**When** el módulo Analytics recibe la solicitud de generación<br>**Then** responde éxito y entrega el documento con registro cronológico y firma incluida<br><br>Scenario 2: Periodo sin eventos registrados<br>**Given** no existen eventos en el periodo solicitado<br>**When** el módulo Analytics recibe la solicitud<br>**Then** responde éxito con documento sin eventos y mensaje de periodo sin datos<br><br>Scenario 3: Módulo de generación sin respuesta<br>**Given** el módulo de generación no responde dentro del tiempo definido<br>**When** se solicita el reporte<br>**Then** responde error temporal y conserva la solicitud como pendiente de reintento | EP05 |
| **TS05** | Autenticación y autorización con auditoría en el módulo Identity & Access Management | Como Developer, desea implementar la autenticación y autorización con registro de auditoría en el módulo Identity & Access Management del monolito modular, para proteger los recursos y trazabilizar modificaciones críticas. | Scenario 1: Autenticación exitosa<br>**Given** las credenciales recibidas son válidas<br>**When** el módulo Identity & Access Management recibe la solicitud de acceso<br>**Then** responde éxito con credencial temporal de sesión y registra el ingreso<br><br>Scenario 2: Credenciales inválidas<br>**Given** las credenciales recibidas no son válidas<br>**When** el módulo Identity & Access Management recibe la solicitud de acceso<br>**Then** responde error de autenticación y registra el intento fallido<br><br>Scenario 3: Acceso a recurso protegido sin autorización<br>**Given** la sesión no cuenta con permiso para el recurso solicitado<br>**When** el módulo Identity & Access Management recibe la solicitud<br>**Then** responde error de autorización y registra el intento en la bitácora | EP06 |
| **TS06** | Envío de notificaciones mediante proveedor externo desde el módulo Notifications | Como Developer, desea integrar el envío de notificaciones mediante proveedor externo desde el módulo Notifications del monolito modular, para entregar avisos críticos por canales alternativos con confirmación. | Scenario 1: Envío exitoso mediante proveedor<br>**Given** existe una alerta clasificada como crítica<br>**When** el módulo Notifications solicita el envío al proveedor externo<br>**Then** responde éxito y registra la confirmación de entrega por canal<br><br>Scenario 2: Proveedor sin disponibilidad<br>**Given** el proveedor externo no se encuentra disponible<br>**When** el módulo Notifications solicita el envío<br>**Then** responde error temporal y conserva el aviso para reintento con canal alternativo<br><br>Scenario 3: Destinatario sin canal registrado<br>**Given** el destinatario no cuenta con canal registrado<br>**When** el módulo Notifications solicita el envío<br>**Then** responde error de destino y conserva el aviso como pendiente de configuración | EP03 |

---

## 3.3. Impact Mapping

![ImpactMapping](assets/cap3/ImpactMapping.png) 

## 3.4. Product Backlog

Criterio: el backlog se ordena por valor de negocio de mayor a menor y se estima con la serie Fibonacci. La prioridad sigue seguridad operativa primero, continuidad del monitoreo después, cumplimiento normativo luego, eficiencia energética a continuación, acceso y control después y descubrimiento mediante landing al final.

| Puntaje | Significado |
| --- | --- |
| 1 | Esfuerzo mínimo y alcance acotado |
| 2 | Esfuerzo bajo con dependencias escasas |
| 3 | Esfuerzo medio con lógica de negocio incluida |
| 5 | Esfuerzo alto con integración entre módulos |
| 8 | Esfuerzo máximo con procesamiento IoT o cálculo complejo |

| # Orden | ID | Título | Descripción | Story Points Fibonacci |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **US10** | Recepción de aviso sonoro ante fuga crítica | Como Trabajador del Local, desea recibir un aviso sonoro local ante una fuga crítica, para alejarse del equipo con rapidez. | 3 |
| 2 | **US08** | Consulta de nivel de riesgo operativo por equipo | Como Trabajador del Local, desea conocer el nivel de riesgo operativo de cada equipo, para decidir su manipulación con seguridad durante la jornada. | 3 |
| 3 | **US17** | Recepción de alertas automáticas de emergencia | Como Manager del Local, desea recibir alertas automáticas ante sobrevoltajes o fugas de energía, para actuar con rapidez. | 3 |
| 4 | **TS01** | Ingesta de lecturas de sensores en el módulo Electrical Monitoring | Como Developer, desea implementar la ingesta de lecturas de sensores en el módulo Electrical Monitoring del monolito modular, para persistir telemetría con trazabilidad por dispositivo y equipo. | 8 |
| 5 | **TS02** | Distribución de alertas en el módulo Alert Management | Como Developer, desea implementar la distribución de alertas en el módulo Alert Management del monolito modular, para clasificar eventos por severidad y dirigir cada aviso al destino definido. | 5 |
| 6 | **US16** | Consulta de estado de la red eléctrica del local | Como Manager del Local, desea conocer el estado de la red eléctrica del local, para anticipar fallas en horas de alta demanda. | 5 |
| 7 | **US21** | Consulta de estado de conexión de sensores | Como Manager del Local, desea conocer el estado de conexión de cada sensor, para asegurar cobertura total de monitoreo en cocina. | 2 |
| 8 | **TS03** | Sincronización del panel tras pérdida de conexión en el módulo Electrical Monitoring | Como Developer, desea implementar la sincronización del panel tras la pérdida de conexión en el módulo Electrical Monitoring del monolito modular, para recuperar mediciones y eventos sin pérdida de información. | 8 |
| 9 | **US18** | Definición de límites de temperatura y amperaje por equipo | Como Manager del Local, desea definir los límites de temperatura y amperaje por equipo, para adaptar las alertas a cada máquina. | 3 |
| 10 | **US11** | Confirmación de condición segura para limpieza | Como Trabajador del Local, desea confirmar la condición segura del área antes de la limpieza, para realizar el aseo sin riesgo eléctrico. | 2 |
| 11 | **US12** | Consulta de protocolo de apagado seguro | Como Trabajador del Local, desea conocer el protocolo de apagado seguro de un equipo, para actuar con seguridad ante una alerta. | 2 |
| 12 | **US09** | Reporte operativo de anomalía en equipo | Como Trabajador del Local, desea reportar una anomalía percibida en un equipo, para alertar al Manager sin interrumpir la atención. | 2 |
| 13 | **US14** | Consulta de guía de actuación ante incidente eléctrico | Como Trabajador del Local, desea conocer la guía de actuación ante un incidente eléctrico, para apoyar con seguridad a un compañero afectado. | 2 |
| 14 | **US15** | Advertencia por humedad cerca de tableros | Como Trabajador del Local, desea conocer la condición de humedad cerca de tableros, para evitar la operación en superficie riesgosa. | 2 |
| 15 | **US30** | Descarga de reporte de seguridad para fiscalización | Como Manager del Local, desea descargar el historial de eventos de seguridad eléctrica, para presentar evidencia formal ante inspecciones. | 5 |
| 16 | **TS04** | Generación de reporte SST en el módulo Analytics | Como Developer, desea implementar la generación del reporte SST en el módulo Analytics del monolito modular, para entregar evidencia inmutable con firma de conformidad. | 5 |
| 17 | **US33** | Consulta de nivel de cumplimiento normativo del local | Como Manager del Local, desea conocer el nivel de cumplimiento normativo del local, para corregir observaciones antes de una inspección. | 3 |
| 18 | **US31** | Registro de lista de verificación semanal de red | Como Manager del Local, desea completar la lista de verificación semanal de la red, para dejar constancia del cumplimiento de estándares de seguridad. | 3 |
| 19 | **US32** | Registro de constancia de mantenimiento realizado | Como Manager del Local, desea registrar la constancia de mantenimiento emitida por el técnico, para mantener la trazabilidad de reparaciones ante auditorías. | 2 |
| 20 | **US34** | Recepción de aviso de vencimiento de mantenimiento | Como Manager del Local, desea recibir avisos antes del vencimiento del mantenimiento de un equipo, para evitar operar con maquinaria sin certificación. | 2 |
| 21 | **US19** | Consulta de historial de alertas con filtros | Como Manager del Local, desea consultar el historial de alertas con filtros por fecha, severidad y equipo, para analizar patrones de falla recurrentes. | 3 |
| 22 | **US20** | Asignación de alerta a técnico de mantenimiento | Como Manager del Local, desea asignar una alerta a un técnico de mantenimiento, para programar la revisión oportuna del equipo. | 3 |
| 23 | **US22** | Recepción de recomendaciones de mantenimiento predictivo | Como Manager del Local, desea recibir recomendaciones de mantenimiento predictivo, para programar revisiones sin afectar la venta. | 8 |
| 24 | **US13** | Registro de estado de equipos al cierre de turno | Como Trabajador del Local, desea registrar el estado de los equipos al cierre de turno, para dejar constancia al siguiente grupo de trabajo. | 2 |
| 25 | **US23** | Consulta de responsable de turno durante alerta | Como Manager del Local, desea conocer el responsable de turno durante una alerta, para el seguimiento operativo correspondiente. | 2 |
| 26 | **US41** | Consulta de bitácora de acciones en tienda | Como Manager del Local, desea consultar la bitácora de acciones realizadas en tienda, para verificar quién atendió cada alerta. | 3 |
| 27 | **US24** | Consulta de consumo eléctrico por equipo | Como Manager del Local, desea conocer el consumo eléctrico detallado por máquina, para identificar los equipos que elevan la factura mensual. | 8 |
| 28 | **US26** | Detección de consumo fuera de horario comercial | Como Manager del Local, desea conocer consumos registrados fuera del horario comercial, para detectar máquinas encendidas por error. | 3 |
| 29 | **US25** | Comparación de consumo entre periodos | Como Manager del Local, desea comparar el gasto energético entre periodos, para evaluar si las medidas de ahorro generan resultado. | 5 |
| 30 | **US27** | Proyección de costo eléctrico al cierre de mes | Como Manager del Local, desea conocer la proyección del costo eléctrico al cierre del mes, para ajustar el presupuesto operativo del local. | 5 |
| 31 | **US28** | Descarga de reporte de eficiencia energética | Como Manager del Local, desea descargar el reporte de consumo energético, para presentarlo en la revisión de costos con gerencia. | 3 |
| 32 | **US29** | Definición de meta mensual de consumo por tienda | Como Manager del Local, desea definir una meta mensual de consumo para la tienda, para recibir avisos antes de superar el presupuesto energético. | 3 |
| 33 | **US37** | Acceso seguro a la plataforma web | Como Manager del Local, desea acceder con credenciales seguras a la plataforma, para proteger la información operativa del local. | 3 |
| 34 | **TS05** | Autenticación y autorización con auditoría en el módulo Identity & Access Management | Como Developer, desea implementar la autenticación y autorización con registro de auditoría en el módulo Identity & Access Management del monolito modular, para proteger los recursos y trazabilizar modificaciones críticas. | 5 |
| 35 | **US38** | Recuperación de acceso mediante correo | Como Manager del Local, desea recuperar el acceso mediante correo electrónico, para restablecer su clave con seguridad. | 2 |
| 36 | **US35** | Registro de cuentas para trabajadores | Como Manager del Local, desea registrar cuentas para los operarios de cocina, para permitir su identificación al inicio de turnos. | 3 |
| 37 | **TS06** | Envío de notificaciones mediante proveedor externo desde el módulo Notifications | Como Developer, desea integrar el envío de notificaciones mediante proveedor externo desde el módulo Notifications del monolito modular, para entregar avisos críticos por canales alternativos con confirmación. | 3 |
| 38 | **US36** | Selección de canales de notificación preferidos | Como Manager del Local, desea elegir los canales de recepción de alertas, para ajustar la comunicación a su disponibilidad de señal. | 2 |
| 39 | **US39** | Ordenamiento de equipos según distribución de cocina | Como Manager del Local, desea ordenar la ubicación de los equipos según la distribución real de la cocina, para ubicar con rapidez la máquina en falla. | 5 |
| 40 | **US40** | Registro de firma de conformidad | Como Manager del Local, desea registrar su firma de conformidad, para validar los reportes descargables de inspección. | 2 |
| 41 | **US01** | Conocimiento de propuesta de valor y acceso a aplicación web | Como Visitante, desea conocer la propuesta de valor de ElectroLink en la sección principal de la landing page, para acceder a la aplicación web y explorar el monitoreo eléctrico. | 2 |
| 42 | **US04** | Consulta de beneficios de gestión para administración del local | Como Visitante del segmento Manager del Local, desea conocer los beneficios de gestión energética y control de costos, para valorar la suscripción al servicio. | 2 |
| 43 | **US03** | Consulta de beneficios de seguridad para personal operativo | Como Visitante del segmento Trabajador del Local, desea conocer los beneficios de seguridad operativa de ElectroLink, para valorar la protección durante la jornada en cocina. | 2 |
| 44 | **US06** | Consulta de planes y evidencia para cumplimiento normativo | Como Visitante del segmento Manager del Local, desea conocer los planes de suscripción y la evidencia para fiscalización, para evaluar la contratación del servicio. | 2 |
| 45 | **US05** | Comprensión del funcionamiento del ecosistema conectado | Como Visitante, desea comprender el funcionamiento del ecosistema de sensores y analítica, para entender el flujo desde la detección hasta la alerta. | 2 |
| 46 | **US02** | Comprensión de problemática operativa del sector | Como Visitante, desea comprender la problemática de seguridad eléctrica en cadenas de comida rápida, para valorar la necesidad de monitoreo continuo. | 1 |
| 47 | **US07** | Solicitud de demostración y contacto comercial | Como Visitante, desea solicitar una demostración del servicio mediante los datos de contacto, para recibir atención comercial y acceso guiado a la aplicación web. | 2 |
| 48 | **US42** | Activación de pausa temporal de interacción del panel | Como Trabajador del Local, desea activar la pausa temporal de interacción del panel, para asear el equipo sin generar acciones involuntarias. | 1 |

---

# Capítulo IV: Strategic-Level Software Design

## 4.1. Strategic-Level Attribute-Driven Design

En esta sección se presenta el proceso de diseño arquitectónico de ElectroLink abordando la definición de la arquitectura desde una perspectiva estratégica y orientada tanto a los atributos de calidad como al dominio del negocio.

### 4.1.1. Design Purpose

El propósito del proceso de diseño de ElectroLink es definir una arquitectura de software que permita soportar de manera confiable, escalable y mantenible el monitoreo continuo de los componentes eléctricos presentes en establecimientos de cadenas de comida rápida. La solución busca responder a la problemática asociada con la detección tardía de anomalías eléctricas, posibles fugas de corriente, sobrecargas, fallas de funcionamiento y consumos energéticos ineficientes, situaciones que pueden generar interrupciones operativas, riesgos de seguridad y mayores costos de mantenimiento.

Los principales propósitos que orientan el diseño de la solución son:

- **Facilitar el monitoreo continuo del estado eléctrico de los establecimientos:** ElectroLink debe permitir visualizar de manera centralizada las mediciones obtenidas por los dispositivos IoT instalados en los diferentes componentes y equipos eléctricos de cada local. Esto permitirá a los responsables de mantenimiento y operaciones conocer el estado de los activos eléctricos sin necesidad de realizar inspecciones constantes de manera presencial.

- **Detectar oportunamente anomalías y posibles fallas eléctricas:** La solución deberá analizar las mediciones obtenidas por los dispositivos IoT para identificar comportamientos fuera de los rangos esperados, tales como consumos anómalos, sobrecargas, variaciones de voltaje, temperaturas elevadas o posibles fugas de corriente. Ante estas situaciones, el sistema deberá generar alertas que permitan al personal responsable actuar antes de que una anomalía pueda convertirse en una falla crítica.

- **Reducir interrupciones operativas y costos de mantenimiento:** El acceso a información histórica y en tiempo real permitirá identificar tendencias y comportamientos anormales en los equipos eléctricos, facilitando la ejecución de mantenimiento preventivo y reduciendo la dependencia de intervenciones correctivas posteriores a una falla. De esta manera, la solución busca disminuir tiempos de inactividad y costos asociados a reparaciones inesperadas.

- **Optimizar el consumo energético de los establecimientos:** ElectroLink deberá proporcionar información sobre el consumo eléctrico de los equipos y componentes monitoreados, permitiendo identificar patrones de uso ineficientes o consumos fuera de los valores habituales. Esta información podrá ser utilizada por los responsables de operaciones para tomar decisiones orientadas a mejorar la eficiencia energética de los establecimientos.

- **Atender las necesidades de los principales segmentos de usuario:**
    - **Responsables de mantenimiento:** requieren identificar rápidamente anomalías, consultar el historial de mediciones y recibir alertas que permitan priorizar las actividades de mantenimiento.
    - **Responsables de operaciones:** necesitan conocer el estado general de los implementos eléctricos registrados por cada establecimiento y detectar situaciones que puedan afectar la continuidad de las operaciones.
    - **Administradores o responsables de la cadena:** requieren disponer de información consolidada sobre distintos locales para analizar consumo energético, incidencias y desempeño operativo.

- **Asegurar un monitoreo confiable y oportuno:** Debido a que la solución dependerá de dispositivos IoT y comunicación continua con la plataforma, el diseño arquitectónico deberá considerar atributos de calidad relacionados con disponibilidad, confiabilidad, rendimiento, seguridad y escalabilidad. La información crítica deberá ser transmitida y procesada oportunamente, mientras que la plataforma deberá ser capaz de soportar el incremento progresivo de establecimientos, dispositivos y mediciones sin comprometer la operación del sistema.


### 4.1.2. Attribute-Driven Design Inputs

En esta sección se presentan los tres tipos principales de entradas consideradas para el proceso de diseño: la funcionalidad primaria, representada mediante las historias de usuario más relevantes para la operación del sistema; los escenarios de atributos de calidad, que permiten establecer expectativas medibles relacionadas con aspectos como disponibilidad, rendimiento, seguridad, confiabilidad y escalabilidad; y las restricciones, que delimitan las decisiones arquitectónicas debido a condiciones tecnológicas, operativas o de negocio.

Estas entradas servirán posteriormente como base para la identificación y priorización de los drivers arquitectónicos, así como para la definición de las decisiones de diseño que estructurarán la arquitectura de ElectroLink.

#### 4.1.2.1. Primary Functionality (Primary User Stories)
Para el proceso de Attribute-Driven Design (ADD) de ElectroLink se han seleccionado las User Stories que representan las funcionalidades esenciales de la solución y que generan un impacto significativo sobre su arquitectura. La selección considera principalmente aquellas capacidades relacionadas con la adquisición y procesamiento de información proveniente de dispositivos IoT, el monitoreo del estado eléctrico de los equipos, la detección y comunicación de situaciones de riesgo, la configuración de parámetros operativos, el análisis del consumo energético y la protección del acceso a la plataforma.

| Epic / User Story ID | Título | Descripción | Criterios de Aceptación | Relacionado con (Epic ID) |
| :--- | :--- | :--- | :--- | :--- |
| **US08** | Visualización de Semáforo Operativo | Como Trabajador del Local, deseo ver una señalización de colores (Verde/Amarillo/Rojo) en el panel de cocina, para saber de forma inmediata si un equipo es seguro de manipular o trapear a su alrededor. | **Dado** que el trabajador se encuentra en el área de cocina, **cuando** el sensor registra una fuga de corriente o sobrecalentamiento, **entonces** la pantalla muestra el indicador en Rojo y despliega el mensaje "NO TOCAR". | EP02 |
| **US10** | Alarma Sonora de Emergencia | Como Trabajador del Local, deseo escuchar una alerta auditiva local, para evacuar o alejarme de inmediato del equipo de cocina si ocurre una fuga a tierra crítica. | **Dado** que ocurre una fuga de corriente crítica, **cuando** el sensor la detecta en tiempo real, **entonces** el sistema activa la bocina local y parpadea la pantalla en rojo con el instructivo de seguridad. | EP02 |
| **US16** | Dashboard de Red en Tiempo Real | Como Manager del Local, deseo visualizar un Dashboard centralizado con el estado de la red eléctrica, para identificar qué equipos presentan ineficiencias o riesgos antes de una falla en hora pico. | **Dado** que el Manager ingresa a la plataforma web, **cuando** carga la vista principal, **entonces** el sistema despliega el estado de salud técnica, voltaje y temperatura de todos los equipos del local. | EP03 |
| **US17** | Alertas Push y SMS de Emergencia | Como Manager del Local, deseo recibir alertas automáticas por SMS y notificación Push, para tomar acciones inmediatas ante sobrevoltajes o fugas de energía. | **Dado** que se sobrepasa el límite seguro de amperaje en un equipo, **cuando** el sensor registra el evento, **entonces** el sistema envía un mensaje SMS y notificación al teléfono del Manager. | EP03 |
| **US18** | Configuración de Umbrales Térmicos | Como Manager del Local, deseo personalizar los límites tolerables de temperatura y amperaje por equipo, para adaptar las alertas a la maquinaria antigua o nueva. | **Dado** que el Manager edita la ficha de una freidora, **cuando** ingresa los límites máximos permitidos y guarda, **entonces** el sistema actualiza la lógica de disparo de alertas para dicho equipo. | EP03 |
| **US21** | Estado de Conectividad de Sensores | Como Manager del Local, deseo ver un indicador de estado de conexión de cada sensor IoT, para asegurar que toda la cocina esté siendo monitoreada sin puntos ciegos. | **Dado** que un sensor pierde conexión a la red local, **entonces** el Dashboard muestra el icono del equipo en gris e informa "Sensor Desconectado". | EP03 |
| **US24** | Desglose de Consumo por Equipo | Como Manager del Local, deseo consultar el consumo eléctrico en kWh y Soles (PEN) desglosado por máquina, para identificar cuáles elevan la factura mensual. | **Dado** que el Manager entra al módulo de energía, **cuando** selecciona un rango de fechas, **entonces** el sistema muestra una gráfica interactiva con el gasto en PEN por cada equipo de cocina. | EP04 |
| **US26** | Detección de Consumo Anómalo Fuera de Horario | Como Manager del Local, deseo recibir un reporte de consumos registrados durante la madrugada o local cerrado, para detectar máquinas dejadas encendidas por error. | **Dado** que la tienda está fuera de horario comercial, **cuando** un equipo registra un consumo superior al modo de espera (standby), **entonces** el sistema envía una alerta de "Consumo Inusual Fuera de Horario". | EP04 |
| **US30** | Generación de Reporte SST en PDF | Como Manager del Local, deseo descargar un PDF del historial de eventos de seguridad eléctrica, para presentar evidencias formales ante inspecciones de SUNAFIL o INDECI. | **Dado** que se realiza una auditoría oficial, **cuando** el Manager presiona "Exportar Reporte SST", **entonces** el sistema genera un documento PDF con registro cronológico de alertas resueltas. | EP05 |
| **US37** | Autenticación Segura en Plataforma Web | Como Manager del Local, deseo iniciar sesión con correo y contraseña encriptada, para proteger la información financiera y operativa de mi local. | **Dado** que el Manager ingresa sus credenciales válidas en la página de login, **cuando** presiona "Ingresar", **entonces** el sistema le otorga acceso al Dashboard administrativo. | EP06 |

En conjunto, estas funcionalidades influyen directamente en decisiones posteriores relacionadas con los mecanismos de comunicación entre dispositivos, procesamiento de eventos, almacenamiento de telemetría, generación de alertas, gestión de identidad y acceso, así como en la disponibilidad y escalabilidad de la plataforma.

#### 4.1.2.2. Quality Attribute Scenarios

| Atributo | Fuente | Estímulo | Artefacto | Entorno | Respuesta | Medida |
|---|---|---|---|---|---|---|
| **Rendimiento** | Sensor IoT | Se detecta una condición eléctrica crítica, como fuga de corriente, sobrecorriente o temperatura fuera del umbral permitido. | Módulo Electrical Monitoring / módulo Alert Management | Operación normal del establecimiento | El sistema procesa la medición, determina su criticidad y genera la alerta correspondiente para el panel local y el Manager. | La alerta crítica debe generarse en un máximo de **3 segundos** desde la recepción de la medición. |
| **Disponibilidad** | Infraestructura del sistema | Una instancia o módulo encargado del monitoreo deja de estar disponible inesperadamente. | Plataforma de monitoreo de ElectroLink | Operación normal o periodo de alta actividad del local | La plataforma continúa brindando las funciones esenciales de monitoreo mediante mecanismos de recuperación o redundancia. | Restablecer la operación afectada en un máximo de **60 segundos** y mantener una disponibilidad mensual de al menos **99.9 %**. |
| **Confiabilidad** | Red de comunicaciones / dispositivo IoT | Se produce una pérdida temporal de conexión entre un dispositivo IoT y el backend. | Gateway o mecanismo de transmisión de telemetría | Conectividad inestable o interrupción temporal de Internet | Las mediciones son almacenadas temporalmente y transmitidas cuando se recupera la conexión, evitando la pérdida de información relevante. | Recuperar y sincronizar al menos el **99.5 % de las mediciones** generadas durante la interrupción. |
| **Confiabilidad** | Dispositivo IoT | Un sensor deja de enviar información durante su operación. | Módulo IoT Device Management | Operación normal | El sistema identifica la pérdida de comunicación, cambia el estado del sensor a desconectado y comunica la situación al responsable del local. | Detectar e informar la desconexión en un máximo de **30 segundos** desde la última comunicación esperada. |
| **Seguridad** | Usuario no autorizado o atacante externo | Se intenta acceder al Dashboard o a recursos protegidos utilizando credenciales inválidas o inexistentes. | Módulo Identity & Access Management | Plataforma accesible desde Internet | El sistema rechaza el acceso, registra el intento y evita que el usuario acceda a información o funcionalidades protegidas. | El **100 % de los endpoints protegidos** debe requerir autenticación válida y los intentos rechazados deben quedar registrados. |
| **Seguridad** | Manager autenticado | Se intenta modificar los umbrales eléctricos o parámetros de configuración de un equipo. | Módulo Store & Electrical Asset Management | Operación normal | El sistema verifica que el usuario posea los permisos requeridos antes de aplicar el cambio y registra la modificación realizada. | El **100 % de las modificaciones de parámetros críticos** debe validar autorización y generar un registro de auditoría. |
| **Escalabilidad** | Administrador de la cadena | Se incorporan nuevos establecimientos y dispositivos IoT a ElectroLink. | Plataforma IoT y módulo Electrical Monitoring | Crecimiento progresivo de la cadena | La infraestructura incrementa su capacidad de procesamiento sin requerir cambios importantes en la arquitectura ni afectar significativamente los tiempos de respuesta. | La solución debe soportar inicialmente hasta **5 000 dispositivos IoT conectados**, manteniendo los tiempos de procesamiento de alertas críticas dentro del límite establecido. |
| **Modificabilidad** | Equipo de desarrollo | Se requiere incorporar un nuevo tipo de sensor o una nueva variable de monitoreo. | Módulo de integración y procesamiento IoT | Sistema en evolución | La arquitectura permite integrar el nuevo dispositivo o tipo de medición sin modificar significativamente otros módulos del sistema. | La incorporación debe limitar los cambios principalmente al módulo de integración correspondiente y requerir como máximo **2 días-persona de desarrollo**, excluyendo pruebas de hardware. |

#### 4.1.2.3. Constraints

Las restricciones arquitectónicas para el proyecto ElectroLink se han categorizado en técnicas, operativas, de integración y regulatorias, estableciendo los límites dentro de los cuales debe diseñarse y operar la solución:

| ID | Título | Descripción | Aceptación | EPIC | 
|---|---|---|---|---|
| CON-01 | Hardware IoT Predefinido (ESP32) | Los dispositivos físicos de monitoreo (sensores y gateways) deben estar basados estrictamente en microcontroladores ESP32, adaptados para operar bajo las condiciones del entorno. | Escenario 1: Captura de datos en entorno hostilDado que el microcontrolador ESP32 está instalado en un tablero de cocina,Cuando las temperaturas y humedad aumentan por la operación,Entonces el dispositivo debe mantener su conectividad y continuar transmitiendo telemetría. | EP01 y EP02 |
| CON-02 | Arquitectura Monolítica Modular en C# | El backend debe implementarse como una API RESTful utilizando C# / ASP.NET Core y Entity Framework Core, garantizando la separación por módulos de negocio (monolito modular). | Escenario 1: Estructura del proyectoDado que un desarrollador inspecciona el código fuente,Cuando revisa las dependencias y la solución,Entonces se evidencia el uso de C#, ASP.NET Core y una separación interna por Bounded Contexts bien definidos. | Todas |
| CON-03 | Persistencia en PostgreSQL | Toda la información relacional, incluyendo datos de usuarios, credenciales, locales e historiales de mantenimiento, debe persistirse obligatoriamente en PostgreSQL. | Escenario 1: Almacenamiento de transaccionesDado que un manager registra la asignación de un técnico,Cuando el sistema guarda la transacción,Entonces los datos se persisten asegurando atomicidad dentro de la base de datos PostgreSQL. | Todas |
| CON-04 | Frontend Segregado (Angular y Flutter) | El ecosistema cliente debe separar la tecnología: la web administrativa (SPA) se construirá con Typescript/Angular, mientras que la aplicación móvil se desarrollará con Dart/Flutter. | Escenario 1: Uso de dashboard administrativoDado que el manager de tienda abre la plataforma web,Cuando visualiza el consumo eléctrico en tiempo real,Entonces la interfaz reacciona de forma fluida e interactiva usando componentes de Angular.Escenario 2: Notificaciones en campoDado que un técnico o trabajador usa la app móvil,Cuando recibe una alerta de voltaje,Entonces la experiencia nativa es soportada por el framework Flutter. | EP02 y EP03 |
| CON-05 | Infraestructura Cloud en Microsoft Azure | El despliegue de la solución (API backend, frontend SPA y base de datos) debe realizarse exclusivamente sobre la nube de Microsoft Azure, usando Azure App Service. | Escenario 1: Despliegue en producciónDado que se finaliza un sprint y se lanza una nueva versión,Cuando el pipeline de CI/CD publica la API, el frontend y las migraciones de base de datos,Entonces estos se alojan en Azure App Service dentro de la infraestructura de Azure. | Todas | 
| CON-06 | Integraciones de Terceros Obligatorias | La plataforma está restringida a usar Stripe para la facturación SaaS y Firebase Cloud Messaging (FCM) para alertas Push. No se requiere integración de geolocalización, ya que la ubicación que maneja la solución se refiere a la ubicación dentro de la cocina del local. | Escenario 1: Pago de suscripciónDado que una cadena de comida rápida adquiere el plan Premium,Cuando realiza el pago mensual,Entonces el cobro se procesa obligatoriamente a través de los webhooks de Stripe.Escenario 2: Alerta Crítica PushDado que el sistema detecta una fuga de corriente,Cuando dispara la alerta móvil,Entonces la notificación viaja a través de FCM. | EP02 y EP05 |
| CON-07 | Cumplimiento Normativo SST | El sistema debe generar evidencias, bitácoras y reportes inmutables de incidentes que cumplan estrictamente con los estándares legales peruanos (SUNAFIL, OSINERGMIN, INDECI). | Escenario 1: Auditoría de seguridad oficialDado que el local recibe una inspección inopinada de SUNAFIL,Cuando el administrador exporta el reporte de salud técnica,Entonces el PDF generado contiene firmas digitales y un registro inalterable que sustenta el cumplimiento legal del local. | EP04 |

La tabla de restricciones arquitectónicas establece las condiciones que deben cumplirse durante el diseño del proyecto, evitando dudas o decisiones técnicas innecesarias desde el inicio. Estas restricciones tecnológicas, operativas y legales se organizan mediante escenarios BDD (Dado/Cuando/Entonces), lo que permite definir pruebas claras para validar su cumplimiento. Para ElectroLink, esta tabla ayuda a garantizar que la arquitectura funcione correctamente en el entorno de una cocina de comida rápida y cumpla con las normas de seguridad y regulación correspondientes (SUNAFIL/INDECI). De esta manera, se busca que la solución tecnológica sea viable y contribuya a los objetivos del negocio.

### 4.1.3. Architectural Drivers Backlog

| Driver ID | Título de Driver | Descripción | Importancia para Stakeholders | Architecture Technical Complexity |
|---|---|---|---|---|
| **DR-01** | **Rendimiento** | Capacidad de ElectroLink para recibir y procesar continuamente las mediciones generadas por los sensores IoT, detectar condiciones críticas como fugas de corriente, sobrecorriente o sobrecalentamiento y generar las alertas correspondientes en un tiempo máximo de **3 segundos** desde la recepción del evento, garantizando una respuesta oportuna ante situaciones que puedan comprometer la seguridad del establecimiento. | Alta | Alta |
| **DR-02** | **Disponibilidad** | Capacidad de la plataforma para mantener operativas las funciones esenciales de monitoreo eléctrico ante fallos parciales de módulos, dispositivos o infraestructura, buscando una disponibilidad mensual mínima de **99.9 %** y permitiendo recuperar la operación afectada en un máximo de **60 segundos**, sin comprometer las funciones críticas de seguridad. | Alta | Alta |
| **DR-03** | **Confiabilidad** | Capacidad del sistema para mantener un monitoreo consistente incluso ante interrupciones temporales de conectividad, almacenando localmente las mediciones pendientes y sincronizándolas posteriormente con la plataforma. Asimismo, ElectroLink debe detectar sensores desconectados en un máximo de **30 segundos** y recuperar al menos el **99.5 % de las mediciones** generadas durante una pérdida temporal de comunicación. | Alta | Alta |
| **DR-04** | **Escalabilidad** | Capacidad de la arquitectura para soportar el crecimiento progresivo de ElectroLink mediante la incorporación de nuevos establecimientos, equipos eléctricos y dispositivos IoT sin requerir una reestructuración significativa del sistema. La solución deberá poder soportar inicialmente hasta **5 000 dispositivos IoT conectados**, manteniendo los tiempos establecidos para el procesamiento de eventos críticos. | Alta | Alta |
| **DR-05** | **Monitoreo y Detección de Anomalías** | Capacidad funcional para recibir información proveniente de sensores IoT, visualizar en tiempo real el estado eléctrico y térmico de los equipos, evaluar las mediciones respecto a umbrales configurados y detectar condiciones anómalas que puedan representar riesgos de seguridad, fallas operativas o funcionamiento ineficiente. | Alta | Alta |
| **DR-06** | **Operación Local ante Pérdida de Conectividad** | Capacidad de los componentes locales de ElectroLink para conservar funciones esenciales de seguridad cuando se interrumpe la comunicación con los servicios remotos. Las alertas críticas locales no deberán depender exclusivamente de la disponibilidad de Internet, permitiendo advertir al personal del establecimiento y almacenar temporalmente los eventos hasta recuperar la conexión. | Alta | Alta |
| **DR-07** | **Seguridad** | Implementación de mecanismos para proteger la información operativa y la configuración de los equipos mediante autenticación, autorización y comunicación segura. El **100 % de los recursos protegidos** deberá requerir autenticación válida, mientras que toda modificación de parámetros críticos, como umbrales eléctricos y térmicos, deberá verificar los permisos correspondientes y generar registros de auditoría. | Alta | Media |
| **DR-08** | **Interoperabilidad IoT** | Capacidad de ElectroLink para comunicarse con diferentes sensores, dispositivos y componentes IoT utilizados para medir variables como corriente, voltaje, consumo energético y temperatura, empleando interfaces y protocolos definidos que permitan desacoplar los dispositivos físicos de los módulos encargados del procesamiento y análisis de la información. | Alta | Media |
| **DR-09** | **Gestión de Alertas** | Capacidad del sistema para clasificar los eventos detectados según su nivel de severidad y distribuir las alertas hacia los mecanismos correspondientes, incluyendo señalización visual o auditiva local, Dashboard administrativo y canales de notificación remotos para el Manager del establecimiento. | Alta | Media |
| **DR-10** | **Gestión Energética** | Capacidad de la plataforma para almacenar y procesar información histórica sobre el consumo eléctrico de los equipos, permitiendo calcular consumos en kWh, estimar costos, comparar periodos e identificar patrones anómalos como consumo fuera del horario comercial. | Media | Media |
| **DR-11** | **Modificabilidad** | Facilidad con la que la arquitectura permite incorporar nuevos tipos de sensores, variables eléctricas o mecanismos de análisis sin generar modificaciones significativas en componentes no relacionados. La integración de un nuevo tipo de sensor deberá concentrar los cambios principalmente en su módulo de integración y requerir como máximo **2 días-persona de desarrollo**, excluyendo las pruebas asociadas al hardware. | Media | Media |
| **DR-12** | **Persistencia y Trazabilidad** | Capacidad del sistema para conservar mediciones de telemetría, alertas, cambios de configuración y eventos relevantes de los equipos, permitiendo realizar consultas históricas, análisis energético, auditorías y seguimiento de incidentes sin perder la relación entre el dispositivo, equipo y establecimiento que originó la información. | Media | Media |

### 4.1.4. Architectural Design Decisions

A continuación se presenta la evaluación de las decisiones de diseño arquitectónico para ElectroLink, comparando el estilo de Monolito Modular (DDD) frente a una arquitectura basada en Microservicios, evaluándolos según los Drivers Arquitectónicos definidos.

| Driver ID | Título de Driver | Monolito Modular (DDD) Pro | Monolito Modular (DDD) Contra | Microservicios Pro | Microservicios Contra | 
|---|---|---|---|---|---|
|DR01|Rendimiento|Las llamadas entre los módulos de telemetría IoT y el gestor de alertas ocurren en memoria, lo que elimina la latencia de red interna y facilita cumplir el tiempo de respuesta $\le 3$ segundos.|El procesamiento intensivo de datos de los sensores IoT puede competir por recursos de CPU/RAM con otros módulos (ej. consultas al Dashboard administrativo).|Los servicios especializados (ej. Ingesta IoT) pueden optimizarse independientemente, asignando hardware específico para la lectura de telemetría.|El overhead de comunicación por red entre microservicios (ej. Ingesta $\rightarrow$ Alertas $\rightarrow$ Notificación) puede incrementar la latencia en flujos críticos.|
|DR02|Disponibilidad|Despliegue simple y unificado en Azure App Service. Menor cantidad de partes móviles e infraestructura que puedan fallar en la comunicación interna.|Cualquier fallo crítico en un módulo (ej. un bucle infinito procesando datos de sensores) puede tumbar toda la instancia y afectar la operación de todos los locales.|El aislamiento de fallos permite que, si el servicio de reportes SST falla, la detección de fugas de corriente y alertas siga funcionando sin interrupciones.|La alta disponibilidad requiere infraestructura compleja (Service Mesh, Kubernetes) y manejo de tolerancia a fallos entre red (Circuit Breakers).|
|DR04|Escalabilidad|La modularización interna mediante DDD permite escalar horizontalmente replicando la instancia completa para absorber la demanda.|Limitaciones de eficiencia en costos: para escalar la capacidad de 5,000 dispositivos IoT, se debe escalar también el módulo de facturación y usuarios innecesariamente.|Escalabilidad horizontal elástica y granular: el servicio de ingesta IoT puede escalar masivamente por demanda sin afectar o sobredimensionar el resto del sistema.|Costo operativo inicial elevado y alta complejidad de orquestación requerida para mantener la consistencia entre múltiples bases de datos.|
|DR07|Seguridad|Seguridad centralizada con un único flujo de autenticación, gestión de tokens JWT y control de accesos uniforme para las APIs y la configuración de umbrales.|Mayor superficie de impacto: el compromiso o vulneración de un módulo compromete el acceso directo a la base de datos completa (PostgreSQL).|Seguridad aislada por servicio; los datos de facturación (Stripe) están separados de los datos de telemetría, aplicando el principio de menor privilegio.|Requiere una gestión distribuida compleja de tokens de autorización y validación de identidades en cada salto entre servicios.|
|DR11|Modificabilidad|La separación lógica por dominios (DDD) facilita incorporar nuevos tipos de sensores IoT limitando el impacto al módulo correspondiente, lográndolo en $\le 2$ días-persona.|Si no se respeta la disciplina arquitectónica, los límites de los módulos pueden difuminarse, creando un alto acoplamiento (Big Ball of Mud).|Servicios pequeños y totalmente independientes permiten la evolución tecnológica y despliegue aislado de nuevas funcionalidades IoT sin afectar el resto.|Requiere gobernanza fuerte y coordinación exhaustiva para gestionar cambios en contratos de APIs o transacciones distribuidas (Patrón Saga).|


### 4.1.5. Quality Attribute Scenario Refinements

Luego del proceso de **Quality Attribute Workshop**, el equipo revisó los escenarios de atributos de calidad identificados inicialmente y priorizó aquellos con mayor influencia sobre la arquitectura de ElectroLink. La priorización consideró principalmente el impacto de cada escenario sobre la seguridad del personal, la continuidad del monitoreo eléctrico, la capacidad de respuesta ante anomalías y el crecimiento futuro de la solución.

Como resultado, se refinaron los escenarios relacionados con **rendimiento, confiabilidad, disponibilidad, seguridad y escalabilidad**, incorporando mayor detalle acerca de las condiciones en las que ocurren los estímulos, los componentes involucrados, las respuestas esperadas y sus respectivas métricas. Asimismo, se identificaron preguntas e issues arquitectónicos que deberán ser considerados durante el diseño de la solución.

### Scenario Refinement for Scenario 1

| Campo | Descripción |
|---|---|
| **Scenario(s)** | Como Manager del Local, quiero recibir alertas automáticas cuando se detecte una condición eléctrica crítica, para tomar acciones antes de que se produzca una falla o una situación que comprometa la seguridad del personal. |
| **Business Goals** | Reducir el riesgo de accidentes eléctricos y disminuir el impacto operativo de fallas en los equipos mediante la detección y comunicación temprana de condiciones peligrosas. |
| **Relevant Quality Attributes** | Rendimiento, Confiabilidad, Disponibilidad |

| Scenario Components | Descripción |
|---|---|
| **Stimulus** | Un sensor registra una condición crítica, como fuga de corriente, sobrecorriente o temperatura superior al umbral configurado. |
| **Stimulus Source** | Sensor IoT instalado en un equipo eléctrico del establecimiento. |
| **Environment** | Operación normal del local, incluyendo periodos de alta actividad en los que múltiples dispositivos transmiten telemetría simultáneamente. |
| **Artifact (if Known)** | Dispositivo IoT, gateway local, módulo Electrical Monitoring y módulo Alert Management. |
| **Response** | El sistema recibe la medición, identifica que supera un umbral crítico, registra el evento y activa las alertas locales y remotas correspondientes. |
| **Response Measure** | La alerta crítica debe generarse en un máximo de **3 segundos** desde la recepción de la medición. |
| **Questions** | ¿La detección de una situación crítica debe realizarse únicamente en el backend o también localmente? ¿Qué ocurre si varias alertas críticas se producen simultáneamente? |
| **Issues** | La dependencia exclusiva de la plataforma cloud podría incrementar la latencia o impedir la generación de alertas ante una pérdida de conectividad. |

### Scenario Refinement for Scenario 2

| Campo | Descripción |
|---|---|
| **Scenario(s)** | Como trabajador del local, quiero que las alertas críticas continúen funcionando aunque se pierda la conexión a Internet, para mantener las funciones de seguridad dentro del establecimiento. |
| **Business Goals** | Mantener la protección del personal y la capacidad de reacción ante riesgos eléctricos incluso cuando la comunicación con la plataforma central no esté disponible. |
| **Relevant Quality Attributes** | Confiabilidad, Disponibilidad, Tolerancia a fallos |

| Scenario Components | Descripción |
|---|---|
| **Stimulus** | Se interrumpe temporalmente la conexión entre el establecimiento y el backend de ElectroLink. |
| **Stimulus Source** | Red de comunicaciones o proveedor de Internet del establecimiento. |
| **Environment** | Operación normal del local mientras los sensores continúan generando información. |
| **Artifact (if Known)** | Gateway o dispositivo Edge local, sensores IoT y backend central. |
| **Response** | El componente local continúa procesando condiciones críticas, activa las alertas locales y almacena temporalmente las mediciones y eventos pendientes. Cuando se recupera la conexión, sincroniza la información con la plataforma central. |
| **Response Measure** | Las funciones de alerta local deben permanecer disponibles durante la interrupción y al menos el **99.5 % de las mediciones almacenadas** deben sincronizarse luego de restablecerse la comunicación. |
| **Questions** | ¿Cuánto tiempo debe poder almacenar información el dispositivo local? ¿Cómo se resuelven conflictos al sincronizar los datos? |
| **Issues** | Será necesario disponer de almacenamiento local y mecanismos de sincronización para evitar pérdida o duplicación de información. |

### Scenario Refinement for Scenario 3

| Campo | Descripción |
|---|---|
| **Scenario(s)** | Como Manager del Local, quiero que la plataforma permanezca disponible ante fallos parciales, para continuar supervisando el estado eléctrico de los equipos. |
| **Business Goals** | Evitar periodos prolongados sin monitoreo y mantener la continuidad operativa de ElectroLink ante fallos en componentes de software o infraestructura. |
| **Relevant Quality Attributes** | Disponibilidad, Confiabilidad |

| Scenario Components | Descripción |
|---|---|
| **Stimulus** | Uno de los módulos responsables del monitoreo o procesamiento de telemetría deja de responder inesperadamente. |
| **Stimulus Source** | Infraestructura o componente interno de la plataforma. |
| **Environment** | Operación normal o periodo de alta actividad del establecimiento. |
| **Artifact (if Known)** | Módulos backend responsables de telemetría, monitoreo y alertas. |
| **Response** | La plataforma detecta la falla, ejecuta mecanismos de recuperación y mantiene disponibles las funciones esenciales de monitoreo mediante instancias o mecanismos alternativos. |
| **Response Measure** | Mantener una disponibilidad mensual mínima de **99.9 %** y recuperar la operación afectada en un máximo de **60 segundos**. |
| **Questions** | ¿Qué módulos requieren redundancia? ¿Qué componentes pueden degradarse temporalmente sin afectar la seguridad? |
| **Issues** | Incrementar la disponibilidad puede requerir redundancia, health checks, reinicio automático y balanceo de carga, aumentando la complejidad de infraestructura. |

### Scenario Refinement for Scenario 4

| Campo | Descripción |
|---|---|
| **Scenario(s)** | Como Manager del Local, quiero conocer cuando un sensor deja de transmitir información, para evitar zonas o equipos sin monitoreo dentro del establecimiento. |
| **Business Goals** | Reducir los puntos ciegos en el monitoreo eléctrico y permitir que el personal intervenga rápidamente cuando un dispositivo IoT presenta problemas de comunicación. |
| **Relevant Quality Attributes** | Confiabilidad, Disponibilidad |

| Scenario Components | Descripción |
|---|---|
| **Stimulus** | Un dispositivo IoT deja de transmitir sus mensajes o señales periódicas al sistema. |
| **Stimulus Source** | Sensor o dispositivo IoT. |
| **Environment** | Operación normal con los dispositivos registrados como activos. |
| **Artifact (if Known)** | Módulo IoT Device Management y Dashboard administrativo. |
| **Response** | El sistema identifica la ausencia de comunicación, cambia el estado del sensor a desconectado y muestra una alerta al Manager. |
| **Response Measure** | La pérdida de comunicación debe detectarse y comunicarse en un máximo de **30 segundos** desde la última transmisión esperada. |
| **Questions** | ¿Con qué frecuencia debe enviar heartbeat cada dispositivo? ¿Cómo se diferencia una caída de red de una falla física del sensor? |
| **Issues** | Un intervalo demasiado reducido podría aumentar innecesariamente el tráfico de la red, mientras que uno demasiado amplio retrasaría la detección de dispositivos desconectados. |

### Scenario Refinement for Scenario 5

| Campo | Descripción |
|---|---|
| **Scenario(s)** | Como Manager del Local, quiero que únicamente usuarios autorizados puedan acceder y modificar parámetros críticos, para evitar alteraciones que puedan comprometer el monitoreo de los equipos. |
| **Business Goals** | Proteger la información operativa y evitar modificaciones no autorizadas sobre configuraciones relacionadas con la seguridad eléctrica del establecimiento. |
| **Relevant Quality Attributes** | Seguridad, Auditabilidad |

| Scenario Components | Descripción |
|---|---|
| **Stimulus** | Un usuario intenta acceder a un recurso protegido o modificar los umbrales de corriente o temperatura de un equipo. |
| **Stimulus Source** | Usuario autenticado sin permisos suficientes o usuario no autorizado. |
| **Environment** | Plataforma web disponible mediante Internet durante la operación normal. |
| **Artifact (if Known)** | Módulo Identity & Access Management, módulo Store & Electrical Asset Management y registros de auditoría. |
| **Response** | El sistema valida la identidad y permisos del usuario, rechaza las operaciones no autorizadas y registra los intentos o modificaciones realizadas. |
| **Response Measure** | El **100 % de los endpoints protegidos** debe exigir autenticación válida y el **100 % de las modificaciones de parámetros críticos** debe verificar autorización y generar un registro de auditoría. |
| **Questions** | ¿Qué roles tendrán permisos para modificar umbrales? ¿Se requiere autenticación adicional para cambios particularmente sensibles? |
| **Issues** | Será necesario definir adecuadamente roles y permisos para evitar tanto accesos excesivos como restricciones que dificulten la operación. |

### Scenario Refinement for Scenario 6

| Campo | Descripción |
|---|---|
| **Scenario(s)** | Como administrador de una cadena de establecimientos, quiero incorporar progresivamente nuevos locales y dispositivos sin afectar el funcionamiento de los existentes. |
| **Business Goals** | Permitir que ElectroLink pueda ser implementado progresivamente en cadenas de comida rápida y acompañar el crecimiento del número de establecimientos monitoreados. |
| **Relevant Quality Attributes** | Escalabilidad, Rendimiento, Disponibilidad |

| Scenario Components | Descripción |
|---|---|
| **Stimulus** | Se incrementa significativamente la cantidad de establecimientos, equipos y dispositivos IoT conectados simultáneamente. |
| **Stimulus Source** | Crecimiento de la cadena y despliegue de nuevos dispositivos ElectroLink. |
| **Environment** | Plataforma en operación mientras se incorporan nuevos establecimientos y sensores. |
| **Artifact (if Known)** | Infraestructura cloud, módulo Electrical Monitoring, almacenamiento y módulo Alert Management. |
| **Response** | La plataforma incrementa su capacidad para recibir y procesar telemetría sin requerir una reestructuración significativa y mantiene los tiempos definidos para los eventos críticos. |
| **Response Measure** | Soportar inicialmente hasta **5 000 dispositivos IoT conectados**, manteniendo la generación de alertas críticas dentro del límite de **3 segundos**. |
| **Questions** | ¿El escalamiento se realizará horizontal o verticalmente? ¿Qué componente se convertirá primero en cuello de botella: ingesta, procesamiento o almacenamiento? |
| **Issues** | El crecimiento del volumen de telemetría puede requerir procesamiento asíncrono, particionamiento de datos y escalamiento horizontal de la instancia completa del monolito modular. |

## 4.2. Strategic-Level Domain-Driven Design

### 4.2.1. EventStorming
\
![](assets-emergentes/EventStorming/core_domain_events.png)
\
![](assets-emergentes/EventStorming/commands_actors.png)
\
![](assets-emergentes/EventStorming/timeline.png)
\
![](assets-emergentes/EventStorming/legend.png)
\
![](assets-emergentes/EventStorming/EventStorming_IAM.png)
\
![](assets-emergentes/EventStorming/EventStorming_Profiles.png)
\
![](assets-emergentes/EventStorming/EventStorming_Subscriptions.png)
\
![](assets-emergentes/EventStorming/EventStorming_Assets.png)
\ 
![](assets-emergentes/EventStorming/EventStorming_IoT_Management.png)
\
![](assets-emergentes/EventStorming/EventStorming_Monitoring.png)
\
![](assets-emergentes/EventStorming/EventStorming_Alerts.png)
\
![](assets-emergentes/EventStorming/EventStorming_Notiications.png)
\
![](assets-emergentes/EventStorming/EventStorming_Maintenance.png)
\
![](assets-emergentes/EventStorming/EventStorming_Analytics.png)

### 4.2.2. Candidate Context Discovery
A partir de los eventos, comandos, actores, políticas y agregados identificados durante el EventStorming de ElectroLink, se analizaron las responsabilidades del dominio y sus relaciones con el objetivo de identificar agrupaciones funcionales con alta cohesión interna y límites claros de responsabilidad.

Este análisis permitió descubrir diez contextos candidatos que representan las principales capacidades de negocio de la solución. La separación propuesta busca evitar que responsabilidades como monitoreo eléctrico, generación de alertas, distribución de notificaciones y mantenimiento sean tratadas como una única unidad, permitiendo que cada contexto mantenga su propio modelo y lenguaje del dominio.

| Candidate Context | Responsabilidad principal |
| --- | --- |
| **Identity & Access Management** | Gestionar el registro, autenticación, roles y control de acceso de los usuarios de la plataforma. |
| **Profiles & Preferences** | Administrar los perfiles de usuario y sus preferencias, incluyendo la configuración de notificaciones. |
| **Subscriptions & Payments** | Gestionar la creación, activación, renovación y suspensión de suscripciones, así como sus pagos asociados. |
| **Store & Electrical Asset Management** | Administrar los locales, áreas eléctricas y equipos que forman parte de la infraestructura monitoreada. |
| **IoT Device Management** | Gestionar el registro, vinculación con equipos, configuración, conectividad y estado operativo de los dispositivos IoT. |
| **Electrical Monitoring** | Recibir y validar mediciones eléctricas, evaluar el estado de los equipos y detectar umbrales excedidos o anomalías. |
| **Alert Management** | Crear, clasificar y gestionar el ciclo de vida de las alertas generadas automática o manualmente. |
| **Notifications** | Distribuir las alertas a los usuarios mediante los canales de comunicación disponibles y gestionar los reintentos de entrega. |
| **Energy & Maintenance Management** | Registrar y analizar el consumo energético, calcular costos y gestionar las solicitudes y actividades de mantenimiento. |
| **Analytics** | Consolidar información del sistema para generar indicadores, tendencias, resúmenes de consumo y reportes. |

La identificación de estos contextos candidatos establece una primera delimitación del dominio de ElectroLink. Posteriormente, estos límites serán refinados mediante el análisis de los flujos de mensajes entre contextos, los Bounded Context Canvases y el Context Mapping.

\
![](assets-emergentes/CDD/New_CDD.png)

### 4.2.3. Domain Message Flows Modeling

El Domain Message Flow Modeling es una técnica visual utilizada en la metodología de Domain-Driven Design (DDD) para diagramar y documentar cómo los comandos, eventos y mensajes transitan entre los actores y los Bounded Contexts dentro de una arquitectura de software. Su objetivo es mapear las interacciones clave entre los componentes del sistema para entender cómo un suceso específico desencadena una reacción en cadena a través de diferentes partes del dominio.

#### Scenario 1: Detección Automática y Alerta de Fuga a Tierra o Sobrecalentamiento
Cuando un sensor IoT detecta un umbral crítico de temperatura o corriente, el contexto de monitoreo emite un evento de anomalía. Esta alerta acciona inmediatamente el semáforo rojo en la cocina para proteger al operario y envía una notificación de emergencia al teléfono del administrador a través de Firebase, garantizando una respuesta rápida.
![](assets/cap4/domain-diagram-flows-modeling/IoT%20Monitoring%20Command%20Flow.png)

#### Scenario 2: Reporte Rápido Operativo y Asignación Técnica
Un operario reporta rápidamente una falla desde el panel local, generando un evento en el sistema. El contexto de diseño y planificación recibe la alerta, evalúa el inventario de técnicos disponibles y permite al administrador asignar la tarea. Finalmente, se notifica al técnico seleccionado mediante SMS o Push para su intervención.
![](assets/cap4/domain-diagram-flows-modeling/IoT%20Monitoring%20Command%20Flow2.png)

#### Scenario 3:Verificación de Apagado Seguro para Limpieza
Antes de limpiar, el personal solicita verificar el aislamiento de energía. El sistema consulta directamente la telemetría de los sensores IoT para confirmar la ausencia de voltaje o amperaje. Al certificarse la desenergización, la pantalla local cambia a luz verde, indicando que el área es totalmente segura para trapear sin riesgo de electrocución.
![](assets/cap4/domain-diagram-flows-modeling/IoT%20Monitoring%20Command%20Flow3.png)

#### Scenario 4: Sincronización de Telemetría Tras Caída de Conexión
Ante un corte de Internet, el Edge Node local almacena la telemetría para evitar pérdida de datos. Una vez restaurada la conexión, se activa una política que sincroniza masivamente la información retenida hacia la nube de Azure. Esto actualiza los consumos históricos y las métricas del dashboard administrativo de forma transparente.
![](assets/cap4/domain-diagram-flows-modeling/IoT%20Monitoring%20Command%20Flow4.png)

#### Scenario 5: Renovación de Suscripción SaaS del Local
Al cumplirse la fecha de corte, el sistema emite automáticamente un cobro mediante la pasarela Stripe. Tras recibir la confirmación exitosa del pago vía webhook, se genera un evento de dominio que instruye a los módulos de identidad y perfiles a renovar las credenciales, asegurando que el local mantenga su acceso ininterrumpido a la plataforma.
![](assets/cap4/domain-diagram-flows-modeling/IoT%20Monitoring%20Command%20Flow5.png)

#### Scenario 6: Generación de Evidencia Normativa (SST)
El administrador solicita un reporte de cumplimiento para auditorías oficiales como SUNAFIL. El módulo analítico orquesta la recopilación de telemetría de sensores, el historial de reparaciones y la firma digital del usuario. Finalmente, consolida estos datos para generar y entregar un documento PDF inmutable que certifica la seguridad y operatividad del local
![](assets/cap4/domain-diagram-flows-modeling/IoT%20Monitoring%20Command%20Flow6.png)

---

### 4.2.4. Bounded Context Canvases

En esta sección se presentan los bounded contexts identificados para la solución ElectroLink, definidos a partir del análisis del dominio y siguiendo un enfoque de Domain-Driven Design (DDD). Cada contexto delimita responsabilidades claras, lenguaje ubicuo y reglas de negocio específicas, permitiendo una adecuada separación de preocupaciones y escalabilidad del sistema.

### 1. Identity & Access Management

Gestiona el registro, autenticación, autorización, roles y control de acceso de los usuarios dentro de ElectroLink.

---

\

![](assets-emergentes/IAM-Canvas.png)

---

### 2. Profiles & Preferences

Administra los perfiles de usuario y sus preferencias personales, incluyendo la configuración de canales de notificación.

---

\

![Lienzo del contexto Profiles](assets-emergentes/Profiles-canvas.png)

---

### 3. Subscriptions & Payments

Gestiona los planes de suscripción, activaciones, renovaciones, suspensiones y pagos asociados al acceso a ElectroLink.

---

\

![](assets-emergentes/Subscriptions-canvas.png)

---

### 4. Store & Electrical Asset Management

Administra los locales, áreas eléctricas y equipos que forman parte de la infraestructura monitoreada por ElectroLink.

---

\

![](assets-emergentes/Store-Electrical_canvas.png)

---

### 5. IoT Device Management

Gestiona el registro, vinculación, configuración, conectividad y estado operativo de los dispositivos IoT asociados a los equipos eléctricos.

----------

\

![](assets-emergentes/IoT-canvas.png)

---

### 6. Electrical Monitoring

Recibe y valida las mediciones eléctricas, evalúa el estado de los equipos y detecta umbrales excedidos o anomalías.

---

\

![](assets-emergentes/Electrical-canvas.png)

---

### 7. Alert Management

Gestiona la creación, clasificación y ciclo de vida de las alertas generadas por condiciones eléctricas críticas o preventivas.

---

\

![](assets-emergentes/Alert-canvas.png)

---

### 8. Notifications

Distribuye alertas y notificaciones a los usuarios mediante los canales disponibles y administra los reintentos de entrega.

---

\

![](assets-emergentes/Notifications-canvas.png)

---

### 9. Energy & Maintenance Management

Registra y analiza el consumo energético, calcula costos y gestiona solicitudes, programación y ejecución de actividades de mantenimiento.

---

\

![](assets-emergentes/Energy-canvas.png)

---

### 10. Analytics

Consolida información del sistema para generar indicadores, tendencias, resúmenes de consumo y reportes orientados a la toma de decisiones.

---

\

![](assets-emergentes/Analytics-canvas.png)

---


### 4.2.5. Context Mapping
\
El Context Mapping es una técnica esencial en el diseño de ElectroLink que nos permite visualizar las relaciones estructurales y de comunicación entre los ocho Bounded Contexts identificados en el dominio de la gestión eléctrica inteligente. A través de esta técnica, hemos identificado las interacciones, dependencias y posibles puntos de integración entre los contextos, asegurando que el flujo de información desde los sensores hasta la toma de decisiones proactivas sea consistente.
\
En el desarrollo de nuestro proyecto, el proceso se estructuró siguiendo las fases metodológicas del diseño guiado por el dominio:
\
**Identificación de Relaciones:** Se comenzó por definir las interdependencias entre contextos, estableciendo roles de Upstream (U) y Downstream (D). Un ejemplo crítico es la relación entre IoT Monitoring (Upstream) y Service Design (Downstream), donde los eventos de anomalías dictan el comportamiento proactivo del sistema.

**Anticorruption Layer (ACL):** Aplicada en Service Design para proteger el algoritmo de asignación técnica de cambios en los modelos de activos o perfiles.

**Shared Kernel:** Utilizado entre Service Operation y Assets para gestionar el estado compartido de los dispositivos instalados en tiempo real.

**Open Host Service (OHS):** El contexto de IoT Monitoring expone una interfaz estandarizada para el control seguro de relés eléctricos.

**Customer/Supplier:** Establecido entre Profiles e IoT Monitoring, donde los umbrales configurados por el cliente guían la detección de anomalías.

**Conformist:** El BC de Analytics se adhiere a los contratos de datos de telemetría impuestos por la ingesta de dispositivos para garantizar reportes precisos.

A continuación, se presenta el Context Map elegido que resume visualmente estas relaciones y sirve como hoja de ruta para la implementación técnica de la solución:
\
![](assets-emergentes/Context-Mapping-Electrolink.jpg)


## 4.3. Software Architecture

### 4.3.1. Software Architecture System Landscape Diagram

El objetivo del diagrama es mostrar **quién utiliza ElectroLink y con qué sistemas externos se comunica**, manteniendo la solución alineada con su propósito actual: monitorear la infraestructura eléctrica de locales de comida rápida, detectar riesgos, gestionar alertas, controlar el consumo energético y apoyar el mantenimiento preventivo. El documento del curso exige precisamente que el sistema aparezca como un recuadro central rodeado de sus usuarios y sistemas externos. Trabajo Final_1ASI0728_202620

### Elementos del contexto

Los actores principales deben ser:

-   **Trabajador del Local**: consulta el estado de seguridad de los equipos y recibe advertencias operativas.
-   **Manager del Local**: administra el establecimiento, consulta monitoreo, alertas, consumos, mantenimiento y reportes.

Los sistemas externos relevantes son:

-   **Dispositivos IoT / Sensores eléctricos**: proporcionan telemetría de corriente, voltaje, temperatura y consumo.
-   **Stripe**: procesa los pagos de las suscripciones SaaS.
-   **FCM / APNs**: distribuye notificaciones Push.
-   **Servicios de Mensajería**: permiten entregar SMS, correo o WhatsApp.

Stripe y FCM/APNs corresponden además a integraciones establecidas como restricciones del proyecto. La solución no utiliza servicios de geolocalización, puesto que la ubicación que maneja se refiere a la ubicación dentro de la cocina del local.

\
![](assets-emergentes/ElectroLinkSystemContext.png)

### 4.3.2. Software Architecture Container Level Diagrams

En el nivel Container abrimos el sistema ElectroLink para mostrar sus principales unidades ejecutables y de almacenamiento. Aquí debemos respetar una decisión importante del proyecto: el backend es un monolito modular, por lo que los 10 bounded contexts no deben representarse como 10 microservicios o containers distintos. Se implementan como módulos internos de una única API en ASP.NET Core.

\
![](assets-emergentes/ElectroLinkContainerDiagram.png)

### 4.3.3. Software Architecture Deployment Diagrams

El Deployment Diagram representa dónde se ejecutan físicamente los containers definidos para ElectroLink y cómo se distribuyen entre el establecimiento de comida rápida, los dispositivos de usuario y la infraestructura cloud.

Para ElectroLink conviene separar claramente dos entornos: infraestructura local/Edge e infraestructura Cloud. Esta separación es necesaria porque las funciones críticas de seguridad deben continuar operativas incluso cuando se pierde temporalmente la conexión con Internet.

\
![](assets-emergentes/ElectroLinkDeploymentDiagram.png)

# Capítulo V: Tactical-Level Software Design

El presente capítulo desarrolla el diseño táctico de la solución ElectroLink a partir de los Bounded Contexts definidos durante el Strategic-Level Domain-Driven Design. Mientras que el capítulo anterior establece los límites y relaciones entre los diferentes dominios del sistema, en esta etapa se profundiza en la estructura interna de cada contexto, identificando los elementos de software responsables de materializar sus reglas, comportamientos y capacidades.

## 5.1. Bounded Context: Identity & Access Management Bounded Context

Identity & Access Management Bounded Context es responsable de administrar la identidad de los usuarios y controlar su acceso a las funcionalidades protegidas de ElectroLink. Su alcance comprende el registro de cuentas, la autenticación, la asignación de roles y la deshabilitación de usuarios.

Esta delimitación permite separar las responsabilidades relacionadas con seguridad y autorización de aquellas asociadas con la información personal del usuario, las cuales pertenecen al Bounded Context Profiles & Preferences. De esta manera, Identity & Access Management determina quién es el usuario y qué permisos posee, mientras que Profiles & Preferences administra posteriormente la información y configuración asociada a dicho usuario.

El registro se encuentra representado principalmente mediante el aggregate UserAccount, encargado de mantener la identidad y estado de acceso de una cuenta dentro del sistema. Asimismo, el concepto Role representa la autorización asignada a un usuario y permite determinar las operaciones disponibles según sus responsabilidades dentro de ElectroLink.

El evento UserRegistered constituye además un punto de integración con otros contextos. Una vez creada correctamente una cuenta, la política identificada durante el Event Storming establece la creación del perfil inicial del usuario, trasladando dicha responsabilidad hacia Profiles & Preferences. Esto evita que Identity & Access Management incorpore información que no pertenece directamente al control de identidad y acceso.

A partir de los elementos actualmente establecidos en el Event Storming, el modelo inicial del contexto queda delimitado de la siguiente manera:

| Elemento | Tipo | Propósito dentro del Bounded Context |
|---|---|---|
| `UserAccount` | Aggregate | Representa la cuenta de acceso del usuario y controla su estado dentro de ElectroLink. |
| `Role` | Concepto de dominio | Representa el rol asignado al usuario y las responsabilidades de acceso asociadas. |
| `RegisterUser` | Command | Solicita la creación de una nueva cuenta de usuario. |
| `AuthenticateUser` | Command | Solicita validar la identidad de un usuario que intenta ingresar al sistema. |
| `AssignRole` | Command | Solicita asignar un rol determinado a una cuenta registrada. |
| `DisableUser` | Command | Solicita deshabilitar una cuenta para impedir su acceso al sistema. |
| `UserRegistered` | Domain Event | Indica que una nueva cuenta fue registrada correctamente. |
| `UserAuthenticated` | Domain Event | Indica que las credenciales del usuario fueron validadas correctamente. |
| `RoleAssigned` | Domain Event | Indica que un rol fue asignado satisfactoriamente al usuario. |
| `UserDisabled` | Domain Event | Indica que una cuenta dejó de estar habilitada para acceder a ElectroLink. |

### 5.1.1. Domain Layer

La Domain Layer del bounded context Identity & Access Management contiene las clases que representan el núcleo relacionado con la identidad, autenticación, autorización y estado de acceso de los usuarios de ElectroLink. Esta capa concentra las reglas necesarias para registrar cuentas, validar su estado, administrar roles y controlar las credenciales utilizadas por los diferentes tipos de usuario.

El alcance del contexto se mantiene limitado a la identidad y el control de acceso. Por ello, información como preferencias de notificación o datos configurables del perfil no forma parte de esta capa, debido a que dichas responsabilidades pertenecen al bounded context Profiles & Preferences.

#### Aggregate Roots

UserAccount constituye el aggregate root principal del bounded context. Representa una cuenta con capacidad para autenticarse en ElectroLink y controla las reglas que determinan si esta puede utilizarse para acceder al sistema.

El aggregate mantiene la identidad del usuario, sus credenciales, el rol asignado y el estado actual de la cuenta. Asimismo, centraliza las operaciones que modifican estos elementos, evitando que otras capas alteren directamente su estado interno.

Entre sus pricipales responsabilidades se encuentran:

- registrar una neuva cuenta con credenciales válidas;
- verificar si la cuenta se encuentra habilitada para autenticarse;
- asignar o cambiar el rol correspondiente;
- deshabilitar una cuenta cuando esta ya no debe tener acceso;
- actualizar las credenciales cuando corresponda a un proceso válido de recuperación.

A partir de estas responsabilidades, `User Account` considera los siguientes elementos principales:

| Atributo | Tipo propuesto | Propósito |
|---|---|---|
| `userId` | `UserId` | Identificador único de la cuenta. |
| `email` | `Email` | Correo utilizado principalmente por el Manager para autenticarse y recuperar su acceso. |
| `credential` | `Credential` | Representa de manera protegida las credenciales utilizadas para acceder al sistema. |
| `role` | `UserRole` | Determina el rol asignado a la cuenta. |
| `status` | `AccountStatus` | Determina si la cuenta puede acceder actualmente a ElectroLink. |
| `createdAt` | `DateTime` | Fecha de creación de la cuenta. |
| `updatedAt` | `DateTime` | Última modificación relevante de la cuenta. |

#### Role 

El Event Storming identifica explícitamente Role como un aggregate asociado al comando `AssignRole`y al evento `RoleAssigned`. En el diseño táctico se modela mediante UserRole, que representa los roles reconocidos por ElectroLink y permite establecer las capacidades generales asociadas a una cuenta.

Para el alcance actualmente definido por las historias de usuario y los segmentos de ElectroLink, se consideran principalmente:
- `MANAGER`
- `WORKER`

El Manager del Local utiliza la aplicación administrativa y posee responsabilidades como registrar trabajadores, mientras que el Trabajador del Local interactúa principalmente con las capacidades operativas disponibles en el establecimiento.

#### Value Objects

La Domain Layer propone los siguientes Value Objects para encapsular información que posee reglas propias pero que no requiere una identidad independiente.

`UserId` representa el identificador único e inmutable de una cuenta dentro de ElectroLink. Permite distinguir inequívocamente a cada usuario independientemente de que posteriormente modifique otros datos.

Email representa una dirección de correo válida utilizada como identificador de autenticación para las cuentas que emplean acceso mediante correo y contraseña. También permite soportar el proceso de recuperación de contraseña establecido para el Manager en la US31.     

Credential representa la información necesaria para verificar la identidad de un usuario sin exponer directamente su valor sensible. El dominio distingue la existencia de diferentes mecanismos de acceso: la autenticación del Manager mediante correo y contraseña, contemplada en la US30, y el acceso rápido del trabajador mediante el PIN de cuatro dígitos definido en la US28.  

La transformación criptográfica o comparación técnica de estas credenciales no se realiza directamente dentro del Value Object, debido a que dichos mecanismos dependen de servicios de infraestructura.

AccountStatus representa el estado de una cuenta y controla si esta puede utilizarse para autenticación. Para el alcance establecido por el Event Storming se consideran inicialmente los estados:
- `ACTIVE` — la cuenta se encuentra habilitada para acceder a ElectroLink.
- `DISABLED` — la cuenta ha sido deshabilitada y no debe obtener acceso al sistema.

Esta distinción permite materializar dentro del modelo de dominio el comando DisableUser y su correspondiente evento UserDisabled, identificados en el Event Storming.

Password Reset

La historia US31 Recuperación de Contraseña de Administrador establece que el Manager puede solicitar un mecanismo de restauración mediante su correo corporativo y que el enlace seguro posee una vigencia limitada.

Para representar esta regla sin incorporar todavía detalles de correo electrónico o enlaces HTTP dentro del dominio, se propone el Value Object PasswordResetToken, encargado de mantener conceptualmente:

| Atributo | Propósito |
|---|---|
| `tokenId` | Identifica la solicitud de recuperación. |
| `userId` | Indica la cuenta asociada. |
| `expiresAt` | Define el momento en que deja de ser válido. |
| `used` | Indica si ya fue utilizado. |

#### Repository Interfaces 

La Domain Layer define contratos de persistencia sin conocer qué motor de base de datos será utilizado. Esta separación permite mantener el dominio independiente de decisiones tecnológicas, siguiendo el mismo criterio aplicado en el ejemplo proporcionado.

Se propone la interfaz **IUserAccountRepository**, responsable de persistir y recuperar el aggregate `UserAccount`.

Sus operaciones principales son:

```
save(UserAccount)
findById(UserId)
findByEmail(Email)
existsByEmail(Email)
update(UserAccount)
```

`findById()` permite recuperar una cuenta a partir de su identificador.
`findByEmail()` permite localizar la cuenta utilizada durante autenticación o recuperación de acceso.
`existsByEmail()` permite verificar que no se registren cuentas administrativas duplicadas con el mismo correo.
`save()` y `update()` permiten persistir la creación y los cambios válidos realizados sobre el aggregate.

Para los procesos de recuperación se propone adicionalmente IPasswordResetRepository, encargado únicamente del ciclo de vida de las solicitudes de recuperación:

```
save(PasswordResetToken)
findValidByUserId(UserId)
invalidate(PasswordResetToken)

```
#### Domain Services 

Algunas reglas relacionadas con identidad requieren colaborar con mecanismos que no pertenecen directamente a una única entidad. Para ello se definen contratos de dominio que serán implementados posteriormente por la infraestructura.

**ICredentialHashingService** representa el contrato requerido para proteger y comprobar credenciales sensibles. Su objetivo es evitar que `UserAccount` conozca algoritmos específicos de hashing

```
hash(rawCredential)
verify(rawCredential, hashedCredential)
```

**IAuthenticationTokenService** representa la capacidad requerida por el sistema para producir una credencial de acceso después de una autenticación válida. La Domain Layer únicamente establece el contrato; tecnologías concretas como JWT no se fijan en este nivel.

`generateToken(UserAccount)``

**IAccessPolicyService** concreta las validaciones relacionadas con el acceso de una cuenta y su rol cuando dichas reglas requieran evaluar más de un elemento del dominio.

```
canAuthenticate(UserAccount)
canAssignRole(UserAccount, UserRole)
canDisableAccount(UserAccount)
```

#### Reglas principales del dominio

Con base en el Event Storming y las historias de usuario, la Domain Layer debe preservar las siguientes invariantes:

1. Cada `UserAccount` posse un identificador único.
2. Una cuenta debe posser un mecanismo válido de identificación antes de poder autenticarse.
3. Una cuenta deshabilitada no puede obtener acceso a ElectroLink.
4. La asignación de un rol debe corresponder a uno de los roles reocnoces por el dominio.
5. Las credenciales sensibles no se almacenan ni manipulan como texto plano.
6. Una solicitud de recuperación solo puede utilizarse mientras permanezca vigente y no haya sido consumida previamente.
7. La autenticación de un usuario no modifica información correspondiente a `Profiles & Preferences`.
8. La creación de una cuenta puede originar posteriormente la creación de un perfil inicial en otro bounded context, pero dicho perfil no pertenece al aggregate `UserAccount`.

##### Clases de la Domain Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `UserAccount` | Aggregate Root | Representa la cuenta de acceso y controla identidad, rol, credenciales y estado. | Domain |
| `UserRole` | Value Object / Domain Concept | Representa el rol asignado al usuario, como Manager o Worker. | Domain |
| `UserId` | Value Object | Identificador único e inmutable de la cuenta. | Domain |
| `Email` | Value Object | Representa y valida el correo utilizado para autenticación y recuperación. | Domain |
| `Credential` | Value Object | Encapsula la representación protegida de las credenciales de acceso. | Domain |
| `AccountStatus` | Value Object | Representa si una cuenta está activa o deshabilitada. | Domain |
| `PasswordResetToken` | Value Object | Representa una solicitud temporal de recuperación de acceso. | Domain |
| `IUserAccountRepository` | Repository Interface | Contrato para persistir y recuperar cuentas. | Domain |
| `IPasswordResetRepository` | Repository Interface | Contrato para gestionar solicitudes de recuperación. | Domain |
| `ICredentialHashingService` | Domain/Outbound Service | Define las operaciones requeridas para proteger y verificar credenciales. | Domain |
| `IAuthenticationTokenService` | Outbound Service | Define la generación de credenciales de sesión después de una autenticación válida. | Domain |
| `IAccessPolicyService` | Domain Service | Centraliza reglas de autorización y validación de acceso. | Domain |

### 5.1.2. Interface Layer

La Interface Layer del bounded context Identity & Access Management constituye el punto de entrada para las operaciones relacionadas con registro, autenticación, asignación de roles, administración del estado de las cuentas y recuperación de acceso.

Su responsabilidad consiste en recibir las solicitudes provenientes de las aplicaciones de ElectroLink, realizar validaciones básicas sobre la estructura de los datos recibidos y transformarlos en objetos que puedan ser procesados posteriormente por la Application Layer.

Esta capa no implementa reglas relacionadas con la validez de una cuenta, asignación permitida de roles, verificación de credenciales o autorización. Dichas reglas permanecen encapsuladas en la Domain Layer y son coordinadas mediante los casos de uso definidos en la Application Layer.

#### Controllers 

Se proponen tres controllers principales para exponer las capacidades del bounded context.

**UserAccountController** concentra las operaciones relacionadas con la administración de las cuentas de usuario.

Sus responsabilidades incluyen recibir solicitudes para:

- registrar un nueva cuenta;
- obtener información básica sobre una cuenta;
- deshabilitar una cuenta;
- iniciar procesos relacionados con la admnistarción del estado del usuario.

Este controller permite representar desde la capa de presentación los comandos `RegisterUser` y `DisableUser` identificados durante el EventStorming. 

**AuthenticationController** recibe las solicitudes relacionadas con el acceso de los usuarios del sistema.

Su responsabilidad es exponer las operaciones necesarias para: 

- autenticar a un Manager mediante sus credenciales;
- autenticar a un trabajador mediante el mecanismo de acceso definido para el panel local;
- solicitar la recuperación de una contraseña;
- completar el restablecimiento de una credencial cuando el proceso de recuperación sea válido.

El controller no comprueba directamente contraseñas, PIN ni estados de cuenta. Únicamente recibe la información y la envía hacia los casos de uso correspondientes.

*+RoleController** expone las oepraciones ivnculadas con la asignación de roles dentro del sistema.

Su principal responsabilidad es recibir la solicitud de asignación de un rol a una cuenta y transformarla en la intención correspondiente para la Application Layer, representando el comando `AssignRole` definido en el EventStorming.

#### Request DTOs

Los **Request DTOS** representan los datos que la Interface Layer recibe desde las aplicaciones cliente. Su propósito es impedir que los objetos del dominio sean expuestos directamente hacia el exterior.

Se proponen los siguentes objetos de entrada:

**RegisterUserRequest** contiene la información necesaria para solicitar la creación de una cuenta.
```
RegisterUserRequest
- email
- credential
- role
- authenticationType
```

En el caso de cuentas de trabajadores, la información requerida desde la experiencia de usuario puede diferir debido a que la US28 establece un acceso mediante PIN. La generación y las reglas asociadas a dicho PIN no son responsabilidad del DTO, sino del flujo de aplicación correspondiente.

**AuthenticateUserRequest** contiene las credenciales presentadas por un usuario al intentar acceder al sistema.
```
AuthenticateUserRequest
- identifier
- credential
- authenticationType
```

**AssignRoleRequest** representa la solicitud para asignar un rol a una cuenta existente.
```
AssignRoleRequest
- userId
- role
```

**DisableUserRequest** contiene la información necesaria para solicitar la deshabilitación de una cuenta.
```
DisableUserRequest
- userId
```

**RequestPasswordResetRequest** representa el inicio del proceso de recuperación contemplado en US31.
```
RequestPasswordResetRequest
- email
```

**ResetPasswordRequest** contiene la información requerida para completar una recuperación previamente autorizada.
```
ResetPasswordRequest
- resetToken
- newCredential
```
Estos DTOs únicamente validan aspectos estructurales como la presencia de valores obligatorios o un formato de solicitud correcto. La vigencia del token, la validez del usuario o las políticas de modificación de credenciales corresponden al dominio.

#### Response DTOs

La Interface Layer también define objetos de salida destinados a entregar información al cliente sin exponer directamente entidades o Value Objects internos.

**UserAccountResponse** proporciona información básica y segura sobre una cuenta.
```
UserAccountResponse
- userId
- role
- status
```

**AuthenticationResponse** representa el resultado satisfactorio de una operación de autenticación.
```
AuthenticationResponse
- userId
- role
- accessToken
```

El `accessToken` representa de manera abstracta la credencial que permite continuar utilizando recursos protegidos. La tecnología concreta empleada para producirlo se definirá en Infrastructure Layer.

**PasswordResetResponse** comunica el resultado del inicio o finalización del proceso de recuperación sin exponer información sensible.
```
PasswordResetResponse
- accepted
- message
```

#### Assemblers

Para mantener desacoplada la API respecto al modelo interno se utilizan Assemblers, responsables de transformar DTOs en comandos o resultados de aplicación en objetos de respuesta.

Este patrón también se emplea en el ejemplo del ciclo anterior, donde se utilizan ensambladores para evitar que los Controllers trabajen directamente con las entidades del dominio.

**RegisterUserCommandFromRequestAssembler**
Transforma:
```
RegisterUserRequest
        ↓
RegisterUserCommand
```

**AuthenticateUserCommandFromRequestAssembler**
Transforma:
```
AuthenticateUserRequest
        ↓
AuthenticateUserCommand
```

**AssignRoleCommandFromRequestAssembler**
Transforma:
```
AssignRoleRequest
        ↓
AssignRoleCommand
```

**DisableUserCommandFromRequestAssembler**
Transforma:
```
DisableUserRequest
        ↓
DisableUserCommand
```

**RequestPasswordResetCommandFromRequestAssembler** Transforma la solicitud de recuperación en la intención correspondiente de la Application Layer.
**UserAccountResponseFromEntityAssembler** Transforma los datos retornados por el caso de uso en un `UserAccountResponse`, evitando exponer directamente el aggregate `UserAccount`.

#### Flujo de interacción de la capa

La interación general de esta capa puede expresarse de la siguiente manera:
```
Web App / Local Panel
        ↓
Controller
        ↓
Request DTO
        ↓
Assembler
        ↓
Command / Query
        ↓
Application Layer
```

Para lar espuesta se aplica el flujo inverso:
```
Application Layer
        ↓
Resultado
        ↓
Response Assembler
        ↓
Response DTO
        ↓
Web App / Local Panel
```

Por ejemplo, para la autenticación del Manager:
```
Manager
   ↓
AuthenticationController
   ↓
AuthenticateUserRequest
   ↓
AuthenticateUserCommandFromRequestAssembler
   ↓
AuthenticateUserCommand
   ↓
Application Layer
```

#### Validaciones de la Interface Layer
Es importante diferenciar las validaciones estructurales de las reglas del dominio.

La Interface Layer sí puede validar aspectos como:
- campos obligatorios ausentes;
- estructura incorrecta de una solicitud;
- tipos de datos inválidos;
- formato general de los parámetros recibidos;
- solicitudes incompletas.

Sin embargo, no debe decidir:
- si las credenciales son correctas;
- si una cuenta está autorizada para ingresar;
- si una cuenta deshabilitada puede autenticarse;
- si un rol puede ser asignado;
- si un token de recuperación sigue vigente;
- si una contraseña o PIN satisface las reglas del negocio;
- si debe generarse un evento de dominio.

Estas decisiones deben permanecer fuera de la capa de presentación.

#### Clases dde lo Interface Layer
| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `UserAccountController` | Controller | Recibe solicitudes relacionadas con registro y administración del estado de las cuentas. | Interface |
| `AuthenticationController` | Controller | Expone autenticación y recuperación de acceso. | Interface |
| `RoleController` | Controller | Recibe solicitudes relacionadas con asignación de roles. | Interface |
| `RegisterUserRequest` | Request DTO | Datos recibidos para solicitar el registro de una cuenta. | Interface |
| `AuthenticateUserRequest` | Request DTO | Credenciales proporcionadas durante un intento de autenticación. | Interface |
| `AssignRoleRequest` | Request DTO | Datos requeridos para solicitar la asignación de un rol. | Interface |
| `DisableUserRequest` | Request DTO | Identifica la cuenta que se solicita deshabilitar. | Interface |
| `RequestPasswordResetRequest` | Request DTO | Datos requeridos para iniciar una recuperación de acceso. | Interface |
| `ResetPasswordRequest` | Request DTO | Datos utilizados para establecer una nueva credencial después de una recuperación válida. | Interface |
| `UserAccountResponse` | Response DTO | Expone información no sensible de una cuenta. | Interface |
| `AuthenticationResponse` | Response DTO | Representa el resultado de una autenticación satisfactoria. | Interface |
| `PasswordResetResponse` | Response DTO | Representa el resultado del proceso de recuperación. | Interface |
| `RegisterUserCommandFromRequestAssembler` | Assembler | Convierte una solicitud de registro en un command. | Interface |
| `AuthenticateUserCommandFromRequestAssembler` | Assembler | Convierte los datos de autenticación en un command. | Interface |
| `AssignRoleCommandFromRequestAssembler` | Assembler | Convierte una solicitud de asignación de rol en un command. | Interface |
| `DisableUserCommandFromRequestAssembler` | Assembler | Convierte una solicitud de deshabilitación en un command. | Interface |
| `RequestPasswordResetCommandFromRequestAssembler` | Assembler | Transforma la solicitud de recuperación en un command. | Interface |
| `UserAccountResponseFromEntityAssembler` | Assembler | Construye la respuesta pública de una cuenta a partir del resultado interno. | Interface |

### 5.1.3. Application Layer

La Application Layer del bounded context Identity & Access Management coordina los casos de uso relacionados con el registro, autenticación, asignación de roles, deshabilitación de cuentas y recuperación de acceso en ElectroLink.

Su responsabilidad consiste en recibir las intenciones provenientes de la Interface Layer, recuperar o crear los objetos de dominio correspondientes, invocar las reglas definidas en `UserAccount` y los Domain Services, utilizar las abstracciones de persistencia y producir los resultados necesarios para la capa superior.

Esta capa no contiene reglas propias del negocio. Por ejemplo, no determina directamente si una cuenta deshabilitada puede autenticarse ni implementa los algoritmos utilizados para proteger contraseñas. En su lugar, coordina los elementos definidos en la Domain Layer para ejecutar cada flujo.

#### Commands
Los **Commands** representan intenciones de modificar el estado del bounded context.

**RegisterUserCommand**
Representa la solicitud de creación de una nueva cuenta.
```
RegisterUserCommand
- email
- credential
- role
- authenticationType
```

Para una cuenta administrativa se utiliza principalmente correo y credencial. En el caso de trabajadores, el flujo debe considerar el mecanismo de acceso rápido mediante PIN requerido por US28.

**AuthenticateUserCommand**
Representa un intento de autenticación.
```
AuthenticateUserCommand
- identifier
- credential
- authenticationType
```

**AsignRoleCommand**
Representa la intención de asigna un rol a una cuenta existente.
```
AssignRoleCommand
- userId
- role
```

**DisableUserCommand**
Representa la intención de impedar que una cuenta continúe accediento a ElectroLink.
```
DisableUserCommand
- userId
```

#### Command Handlers

Los Command Handlers implementan la coordinación de cada caso de uso. Siguen el mismo patrón observado en el ejemplo entregado: recuperan aggregates, invocan servicios, persisten cambios y coordinan dependencias externas sin incorporar reglas propias del dominio.

**RegisterUserCommandHandler**
`RegisterUserCommandHandler` coordina el registro de una nueva cuenta.
Su flujo general es:
```
RegisterUserCommand
        ↓
Verificar duplicidad
        ↓
Proteger credencial
        ↓
Crear UserAccount
        ↓
Asignar Role
        ↓
Persistir UserAccount
        ↓
UserRegistered
```

El handler utiliza `IUserAccountRepository` para comprobar si ya existe una cuenta asociada al identificador recibido.

Si los datos permiten continuar, utiliza `ICredentialHashingService` para proteger la credencial y crea el aggregate `UserAccount`. Finalmente lo persiste mediante `IUserAccountRepository`.

Después de una creación satisfactoria se produce el evento `UserRegistered`, identificado explícitamente en el EventStorming.

El EventStorming también establece la política “Create initial profile after user registration”, por lo que `UserRegistered` funciona como punto de integración para que Profiles & Preferences pueda crear posteriormente el perfil correspondiente. Identity & Access Management no crea ni administra dicho perfil.

---

**AuthenticateUserCommandHandler**
`AuthenticateUserCommandHandler` coordina el acceso con un usuario.
Su lfujo es:
```
AuthenticateUserCommand
        ↓
Buscar UserAccount
        ↓
Comprobar estado
        ↓
Verificar credencial
        ↓
Autorizar autenticación
        ↓
Generar credencial de acceso
        ↓
UserAuthenticated
```

El handler recupera la cuenta mediante `IUserAccountRepository`.

Posteriormente delega la verificación de la credencial a `ICredentialHashingService` y utiliza las reglas del aggregate o de `IAccessPolicyService` para determinar si la cuenta puede autenticarse.

Si la autenticación es satisfactoria, solicita a `IAuthenticationTokenService` la generación de la credencial de acceso requerida por la sesión.

Finalmente, el proceso genera `UserAuthenticated`.

---

**AssignRoleCommandHandler**
`AssignRoleCommandHandler` coordina la asignación de un rol a una cuenta registrada.
El flujo es:
```
AssignRoleCommand
        ↓
Recuperar UserAccount
        ↓
Validar asignación
        ↓
UserAccount.assignRole()
        ↓
Persistir cambios
        ↓
RoleAssigned
```

El handler recupera el aggregate correspondiente mediante `IUserAccountRepository`.

Posteriormente solicita al dominio validar la asignación mediante `IAccessPolicyService` y ejecuta `assignRole()` sobre `UserAccount`.

Una vez persistido el nuevo estado se produce `RoleAssigned`, manteniendo correspondencia directa con el EventStorming.

---

**DisableUserCommandHandler**
`DisableUserCommandHandler` implementa el caso de uso asociado a la deshabilitación de una cuenta.
```
DisableUserCommand
        ↓
Recuperar UserAccount
        ↓
Validar operación
        ↓
UserAccount.disable()
        ↓
Persistir cambios
        ↓
UserDisabled
```

El handler recupera la cuenta y delega al dominio la validación de la operación.

Cuando la operación es válida ejecuta `disable()` sobre el aggregate y persiste su nuevo estado.

Como resultado se genera el evento `UserDisabled`.

A partir de este momento, posteriores intentos de autenticación deberán ser rechazados por las reglas de dominio asociadas al `AccountStatus`.

---

**RequestPasswordResetCommandHandler**
Este handler coordina el inicio de la recuperación de contraseña requerida por US31.
Su flujo es:

```
RequestPasswordResetCommand
        ↓
Buscar cuenta por Email
        ↓
Crear PasswordResetToken
        ↓
Persistir solicitud
        ↓
Solicitar entrega del mecanismo de recuperación
```

La historia de usuario establece que el Manager puede solicitar la restauración mediante su correo y recibir un enlace seguro con vigencia limitada.

El Application Handler no envía directamente el correo ni implementa el proveedor de mensajería. Únicamente coordina el proceso. La implementación concreta de dicha integración corresponderá a Infrastructure Layer.

---

**ResetPasswordCommandHandler**
`ResetPasswordCommandHandler` coordina la utilización de una solicitud previamente generada.

```
ResetPasswordCommand
        ↓
Recuperar PasswordResetToken
        ↓
Comprobar vigencia
        ↓
Recuperar UserAccount
        ↓
Proteger nueva credencial
        ↓
UserAccount.changeCredential()
        ↓
Persistir cambios
        ↓
Invalidar token
```

La validez del `PasswordResetToken` se comprueba utilizando las reglas definidas en la Domain Layer.

Después de establecer correctamente la nueva credencial, el token queda invalidado para impedir su reutilización.

---

#### Queries
A diferencia de los comandos, las **Queries** permiten consultar información del bounded context sin modificar el estado del dominio.

Para el alcance actual se consideran dos consultas básicas.

**GetUserAccountByIDQuery**
```
GetUserAccountByIdQuery
- userId
```
Permite recuperar información básico de una cuenta registrada.

**GetUserRoleQuery**
```
GetuserRoleIdQuery
- userId
```

Permite conocer el rol actualmente asociado al usuario.

No se incluye una consulta que devuelva credenciales, hashes, PIN ni tokens de recuperación debido a que dicha información no debe exponerse hacia las capas superiores.

---

#### Query Handlers
**GetUserAccountByIdQueryHandler** 
consulta `IUserAccountRepository`, recupera la cuenta mediante su identificador y devuelve únicamente la información necesaria para construir un `UserAccountResponse`.

**GetUserRoleQueryHandler** recupera el usuario y retorna su `UserRole`, permitiendo que otras capacidades determinen la clasificación general de la cuenta sin acceder directamente al modelo persistente.

La separación entre commands y queries mantiene coherencia con el enfoque empleado en el ejemplo del ciclo anterior, donde las operaciones que modifican estado se gestionan mediante Command Handlers y las lecturas se realizan mediante Query Handlers.

---

#### Event Handling
Los eventos indetificados dentro de este bounded context son:
```
UserRegistered
UserAuthenticated
RoleAssigned
UserDisabled
```

En particular, **UserRegistered** tiene relevancia fuera del propio contexto. El Event Storming establece que después del registro debe crearse el perfil inicial del usuario.

El flujo entre contextos queda conceptualmente de esta manera:
```
Identity & Access Management
        ↓
UserRegistered
        ↓
Profiles & Preferences
        ↓
CreateProfile
        ↓
ProfileCreated
```
El IAM únicamente publica la ocurrencia de `UserRegistered`. La reacción que crea el perfil debe pertenecer al bounded context Profiles & Preferences, evitando que IAM asuma una responsabilidad ajena a su dominio.

Por esta razón, dentro de este contexto se propone:

**UserRegisteredEventPublisher**
Responsable de solicitar la publicación del evento generado después de registrar correctamente una cuenta.

La implementación técnica del mecanismo de mensajería no pertenece a Application Layer y será tratada en Infrastructure Layer.

No conviene crear aquí un `CreateProfileEventHandler` porque eso trasladaría a IAM una responsabilidad que en el Event Storming pertenece a otro bounded context.

---

#### Flujo completo de autenticación

La interacción entre las capas para el escenario de US30 se puede representar de esta manera:
```
Manager
   ↓
AuthenticationController
   ↓
AuthenticateUserRequest
   ↓
AuthenticateUserCommand
   ↓
AuthenticateUserCommandHandler
   ↓
IUserAccountRepository
   ↓
UserAccount
   ↓
ICredentialHashingService
   ↓
IAccessPolicyService
   ↓
IAuthenticationTokenService
   ↓
AuthenticationResponse
```

La Application Layer actúa como orquestador del flujo, mientras que:
- Interface recibe y devuelve información.
- Domain decide las reglas.
- Infrastructure implementa persistencia y servicios tecnológicos.

---

#### Clases de la Aplication Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `RegisterUserCommand` | Command | Contiene los datos necesarios para registrar una cuenta. | Application |
| `AuthenticateUserCommand` | Command | Representa un intento de autenticación. | Application |
| `AssignRoleCommand` | Command | Solicita asignar un rol a una cuenta. | Application |
| `DisableUserCommand` | Command | Solicita deshabilitar una cuenta. | Application |
| `RequestPasswordResetCommand` | Command | Inicia la recuperación de contraseña requerida por US31. | Application |
| `ResetPasswordCommand` | Command | Solicita establecer una nueva credencial mediante una recuperación válida. | Application |
| `RegisterUserCommandHandler` | Command Handler | Valida duplicidad, crea y persiste `UserAccount`. | Application |
| `AuthenticateUserCommandHandler` | Command Handler | Coordina la validación de identidad y generación del acceso. | Application |
| `AssignRoleCommandHandler` | Command Handler | Recupera una cuenta, asigna el rol y persiste el cambio. | Application |
| `DisableUserCommandHandler` | Command Handler | Deshabilita una cuenta y persiste el nuevo estado. | Application |
| `RequestPasswordResetCommandHandler` | Command Handler | Coordina el inicio de la recuperación de acceso. | Application |
| `ResetPasswordCommandHandler` | Command Handler | Coordina el establecimiento de una nueva credencial. | Application |
| `GetUserAccountByIdQuery` | Query | Solicita información básica de una cuenta. | Application |
| `GetUserRoleQuery` | Query | Solicita el rol de una cuenta. | Application |
| `GetUserAccountByIdQueryHandler` | Query Handler | Recupera la información de una cuenta sin modificarla. | Application |
| `GetUserRoleQueryHandler` | Query Handler | Recupera el rol asociado a una cuenta. | Application |
| `UserRegisteredEventPublisher` | Event Publisher | Coordina la publicación de `UserRegistered` para otros bounded contexts. | Application |

### 5.1.4. Infrastructure Layer

La Infrastructure Layer del bounded context Identity & Access Management implementa los contratos definidos en la Domain Layer y proporciona los mecanismos técnicos necesarios para persistencia, protección de credenciales, generación de tokens de acceso, recuperación de contraseña y publicación de eventos de integración.

#### Repository Implementations

Las interfaces definidas en Domain Layer se implementan mediante repositorios concretos que utilizan Entity Framework Core para comunicarse con PostgreSQL.

**UserAccountRepository** implementa `IUserAccountRepository` y es responsable de persistir y recuperar el aggregate `UserAccount`.

Entre sus principales operaciones se encuentran:
```
save(UserAccount)
findById(UserId)
findByEmail(Email)
existsByEmail(Email)
update(UserAccount)
```

Su responsabilidad técnica incluye:
- registrar nuevas cuentas;
- consultar usuarios por identificador;
- localizar cuentas mediante correo;
- verificar duplicidad de cuentas;
- actualizar rol, estado y credenciales;
- reconstruir un UserAccount desde la información persistida.

**PasswordResetRepository** implementa `IPasswordResetRepository` y administra la persistencia técnica de las solicitudes de recuperación.
Sus operaciones principales son:
```
save(PasswordResetToken)
findValidByUserId(UserId)
invalidate(PasswordResetToken)
```
---

#### Persistance Context
Para encapsular el acceso a PostgreSQL se propone IdentityDbContext, implementado mediante Entity Framework Core.
Conceptualmente contiene los conjuntos asociados a las entidades persistentes del contexto:

```
IdentityDbContext

DbSet<UserAccountEntity> UserAccounts
DbSet<PasswordResetEntity> PasswordResets
```

El DbContext no representa reglas del dominio. Su función es exclusivamente técnica:
- establecer la conexión con PostgreSQL;
- mapear entidades de persistencia;
- ejecutar consultas;
- gestionar transacciones;
- aplicar configuraciones y constraints;
- persistir modificaciones.

---

#### Persistance Mappers
Para evitar que las entidades del dominio dependan directamente de Entity Framework Core se propone el uso de **Persistence Mappers**.
**UserAccountPersistenceMapper** transforma:
```
UserAccount
   ↕
UserAccountEntity
```

De esta manera, anotaciones, configuraciones de tablas, foreign keys o particularidades de PostgreSQL permanecen fuera del modelo de dominio.
**PasswordResetPersistenceMapper** realiza la misma función para `PasswordResetToken`.

**CredentialHashingService**
`CredentialHashingService` implementa `ICredentialHashingService`.

Su responsabilidad consiste en proteger las credenciales antes de almacenarlas y comparar las credenciales proporcionadas durante una autenticación.

Conceptualmente implementa:

```
hash(rawCredential)
verify(rawCredential, hashedCredential)
```
Este servicio es utilizado por:
- RegisterUserCommandHandler;
- AuthenticateUserCommandHandler;
- ResetPasswordCommandHandler.

---

**AuthenticationTokenService**
`AuthenticationTokenService` implementa `IAuthenticationTokenService`.

Su responsabilidad es generar la credencial de acceso después de que A`uthenticateUserCommandHandler` haya validado correctamente la cuenta.

La documentación estratégica de ElectroLink ya indica que la seguridad centralizada debe utilizar tokens JWT para autenticar y controlar el acceso a las APIs.     

Por ello, la implementación concreta puede denominarse: **JwtTokenService** sus responsabilidades son:

```
generateToken(UserAccount)
validateToken(token)
```

El token puede incorporar información necesaria para autorización, como:
```
userId
role
expiration
```

De modo conceptual:
```
AuthenticateUserCommandHandler
           ↓
IAuthenticationTokenService
           ↓
JwtTokenService
           ↓
JWT
```

Esto permite que el backend mantenga una estrategia de autenticación centralizada y consistente con las decisiones arquitectónicas del proyecto.

---

#### Authentication Middleware

Debido a que el sistema utiliza ASP.NET Core y JWT, se requiere un mecanismo técnico que intercepte las solicitudes dirigidas a recursos protegidos.

Se propone **JwtAuthenticationMiddleware**, encargado de:
- obtener el token enviado por el cliente;
- comprobar que se encuentre presente;
- validar su integridad y vigencia;
- obtener el `userId` y `role`;
- incorporar la identidad autenticada al contexto de la petición;
- rechazar solicitudes que no posean una autenticación válida.

El middleware no decide reglas funcionales propias del negocio. Su responsabilidad es únicamente validar técnicamente la identidad presentada.
El flujo conceptual es:

```
HTTP Request
     ↓
JwtAuthenticationMiddleware
     ↓
Validate JWT
     ↓
Authenticated User Context
     ↓
Controller
```
---

#### Password Recovery Infrastructre

El Manager puede solicitar la recuperación de contraseña mediante su correo y recibir un enlace temporal. El documento especifica además una vigencia de 15 minutos para dicho mecanismo.

Para soportar esta capacidad se propone **PasswordResetService**, responsable de generar técnicamente el token que después será representado por `PasswordResetToken`.

Sus responsabilidades incluyen:

```
generateResetToken()
buildResetLink()
```

La vigencia del token pertenece al modelo definido en la Domain Layer, mientras que la generación segura del valor corresponde a Infrastructure.

También se requiere **EmailService**, cuya responsabilidad consiste en enviar el enlace generado al correo asociado a la cuenta.

Conceptualmente:

```
RequestPasswordResetCommandHandler
             ↓
PasswordResetService
             ↓
PasswordResetRepository
             ↓
EmailService
             ↓
Manager
```
---

#### Event Publisher

El EventStorming establece que, después de `UserRegistered`, debe iniciarse la creación del perfil en Profiles & Preferences.

Para soportar esta interacción se propone **IdentityEventPublisher**, responsable de publicar eventos originados por IAM.

Entre ellos:
```
UserRegistered
RoleAssigned
UserDisabled
```

El evento con mayor relevancia inmediata para la integración es:
`UserRegistered`

porque activa el flujo posterior:
```
Identity & Access Management
           ↓
UserRegistered
           ↓
Profiles & Preferences
           ↓
CreateProfile
```
---
#### Persistence Entities

Para evitar contaminar las entidades de dominio con preocupaciones de infraestructura se utilizan objetos específicos para persistencia.

**UserAccountEntity**
```
UserAccountEntity
- Id
- Email
- CredentialHash
- Role
- Status
- CreatedAt
- UpdatedAt
```

**PasswordRestEntity**
```
PasswordResetEntity
- Id
- UserId
- TokenHash
- ExpiresAt
- Used
- CreatedAt
```
---

#### Configurations

Entity Framework Core requiere configuraciones específicas para traducir correctamente los objetos hacia PostgreSQL.
Se proponen:

**UserAccountEntityConfiguration**

Responsable de definir:
- tabla asociada;
- primary key;
- longitud y obligatoriedad de campos;
- índice único del correo;
- conversión de `UserRole`;
- conversión de `AccountStatus`.

**PasswordResetEntityConfiguration**

Responsable de configurar:
- primary key;
- foreign key hacia la cuenta;
- fecha de expiración;
- estado de utilización;
- constraints requeridos.

Estas clases pertenecen exclusivamente a Infrastructure Layer.

---

#### Flujo completo de registro
El flujo técnico puede visualizarse de la siguiente manera:

```
RegisterUserCommandHandler
          ↓
ICredentialHashingService
          ↓
CredentialHashingService
          ↓
UserAccount
          ↓
IUserAccountRepository
          ↓
UserAccountRepository
          ↓
Entity Framework Core
          ↓
PostgreSQL
          ↓
IdentityEventPublisher
          ↓
UserRegistered
```
La capa de aplicación conoce las interfaces, pero no las clases concretas.

---

#### Flujo completo de autenticación
```
AuthenticateUserCommandHandler
            ↓
IUserAccountRepository
            ↓
UserAccountRepository
            ↓
PostgreSQL
            ↓
ICredentialHashingService
            ↓
CredentialHashingService
            ↓
IAuthenticationTokenService
            ↓
JwtTokenService
            ↓
JWT
```

Posteriormente, cada solicitud protegida utiliza:
```
JWT
 ↓
JwtAuthenticationMiddleware
 ↓
Authenticated User
 ↓
Protected Resource
```
---

#### Clases de la Infrastructure Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `UserAccountRepository` | Repository | Implementa `IUserAccountRepository` mediante Entity Framework Core y PostgreSQL. | Infrastructure |
| `PasswordResetRepository` | Repository | Implementa `IPasswordResetRepository`. | Infrastructure |
| `IdentityDbContext` | Persistence Context | Gestiona la conexión y persistencia del módulo IAM. | Infrastructure |
| `UserAccountEntity` | Persistence Entity | Representación persistente de una cuenta de usuario. | Infrastructure |
| `PasswordResetEntity` | Persistence Entity | Representación persistente de una solicitud de recuperación. | Infrastructure |
| `UserAccountPersistenceMapper` | Mapper | Convierte entre `UserAccount` y `UserAccountEntity`. | Infrastructure |
| `PasswordResetPersistenceMapper` | Mapper | Convierte entre `PasswordResetToken` y su representación persistente. | Infrastructure |
| `CredentialHashingService` | Infrastructure Service | Implementa la protección y verificación de credenciales. | Infrastructure |
| `JwtTokenService` | Infrastructure Service | Implementa generación y validación de JWT. | Infrastructure |
| `JwtAuthenticationMiddleware` | Middleware | Valida el JWT en las solicitudes protegidas. | Infrastructure |
| `PasswordResetService` | Infrastructure Service | Genera técnicamente los tokens y enlaces de recuperación. | Infrastructure |
| `EmailService` | Infrastructure Service | Envía el mecanismo de recuperación al correo del usuario. | Infrastructure |
| `IdentityEventPublisher` | Event Publisher | Publica eventos del bounded context hacia otros módulos. | Infrastructure |
| `UserAccountEntityConfiguration` | Persistence Configuration | Configura el mapping relacional de cuentas. | Infrastructure |
| `PasswordResetEntityConfiguration` | Persistence Configuration | Configura el mapping relacional de recuperación de contraseñas. | Infrastructure |

### 5.1.5. Bounded Context Software Architecture Component Level Diagrams

![](assets-emergentes/C4Diagrams/IAMComponentDiagram.png)

### 5.1.6. Bounded Context Software Architecture Code Level Diagrams

En esta sección se presentan los diagramas a nivel de código correspondientes al bounded context Identity & Access Management. El objetivo es representar con mayor detalle la estructura interna del dominio y la persistencia de los objetos definidos previamente en las capas tácticas. Para ello, se incluyen el diagrama de clases de la Domain Layer y el diagrama de base de datos asociado al contexto.

#### 5.1.6.1. Bounded Context Domain Layer Class Diagrams

![](assets-emergentes/ClassDiagrams/IAM-ClassDiagram.png)

El diagrama de la Domain Layer de Identity & Access Management (ElectroLink) se estructura en:

- Aggregate Root: UserAccount (administra rol, estado y credenciales).
- Value Objects: UserId, Email y Credential (con sus respectivas validaciones).
- Enumeraciones: UserRole, AccountStatus y AuthenticationType.
- Interfaces: Contratos de persistencia, seguridad, tokens y políticas independientes de infraestructura.

#### 5.1.6.2. Bounded Context Database Design Diagram

![](assets-emergentes/DatabaseDiagram/IAM_Database.png)

El diagrama de base de datos de Identity & Access Management (ElectroLink) se estructura en PostgreSQL e incluye:

- user_accounts: Almacena identificadores, roles, estados y credenciales hasheadas, diferenciando el acceso de managers (correo/contraseña) y trabajadores (DNI/PIN).
- password_reset_tokens: Gestiona las solicitudes temporales de recuperación en relación uno a muchos con las cuentas.
- Restricciones: Incorpora primary y foreign keys, restricciones de unicidad, checks e índices.
---

## 5.2. Bounded Context: Profile & Preferences

### 5.2.1. Domain Layer

La Domain Layer del bounded context Profiles & Preferences contiene las clases responsables de administrar la información del perfil del usuario y sus preferencias de comunicación dentro de ElectroLink.

Este contexto se mantiene separado de Identity & Access Management, ya que no administra autenticación, credenciales ni roles. Su responsabilidad se limita a la información asociada al perfil y a las preferencias configuradas por el usuario. La documentación del proyecto define este bounded context como responsable de administrar los perfiles y sus preferencias, incluyendo la configuración de notificaciones.

**Aggregate Root**

UserProfile es el aggregate root principal del bounded context. Representa el perfil asociado a un usuario registrado y concentra la información necesaria para mantener sus datos y preferencias.

Sus principales responsabilidades son:

- crear el perfil asociado a un usuario;
- actualizar la información del perfil;
- mantener las preferencias de notificación;
- asegurar que las preferencias configuradas sean válidas.

El perfil se encuentra relacionado con el usuario mediante su identificador, sin incorporar información propia del bounded context de identidad.

---

**Notifcation Preference**

NotificationPreference representa la configuración de canales de comunicación preferidos por el usuario.

De acuerdo con la historia US29 Configuración de Notificaciones Preferidas, el Manager puede 
seleccionar canales como WhatsApp, SMS o correo electrónico para recibir alertas.     

Este elemento mantiene únicamente la preferencia del usuario. El envío efectivo de mensajes pertenece al bounded context Notifications.

---

**Value Objetcs**

`ProfileId` representa el identificador único del perfil.

`UserId` representa la referencia al usuario propietario del perfil.

`ContactInformation` agrupa la información de contacto necesaria para las preferencias de comunicación.

`NotificationChannel` representa los canales disponibles para el usuario, considerando inicialmente:
```
WHATSAPP
SMS
EMAIL
```

El Event Storming establece además la política “Use default channels when preferences are missing”, por lo que el dominio debe permitir definir un canal predeterminado cuando el usuario aún no haya registrado una preferencia específica.
---

**Repository Interface**

`IUserProfileRepository` define el contrato necesario para persistir y recuperar perfiles sin acoplar el dominio al mecanismo de almacenamiento.

Sus principales operaciones son:
```
save(UserProfile)
findById(ProfileId)
findByUserId(UserId)
update(UserProfile)
existsByUserId(UserId)
```
---

**Domain Service**

*NotificationPreferenceService* concentra las reglas relacionadas con la configuración de preferencias cuando estas no dependen únicamente de una instancia de `UserProfile`.

Sus responsabilidades son:
```
validatePreferences()
resolveDefaultChannel()
updatePreferences()
```

Esto permite representar la policy identificada en el Event Storming sin trasladar dicha decisión a otras capas.

---

**Eventos de Dominio**

Se identificaron los siguientes eventos de dominio:
```
ProfileCreated
ProfileUpdated
NotificationPreferencesUpdated
```

`ProfileCreated` se produce cuando se crea correctamente el perfil asociado a un usuario.

`ProfileUpdated` indica que la información del perfil fue modificada.

`NotificationPreferencesUpdated` indica que las preferencias de comunicación fueron actualizadas satisfactoriamente.

---

**Clases de la Domain Layer**

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `UserProfile` | Aggregate Root | Representa el perfil del usuario y mantiene su información y preferencias. | Domain |
| `NotificationPreference` | Entity / Domain Concept | Representa las preferencias de comunicación configuradas por el usuario. | Domain |
| `ProfileId` | Value Object | Identifica de manera única un perfil. | Domain |
| `UserId` | Value Object | Referencia al usuario propietario del perfil. | Domain |
| `ContactInformation` | Value Object | Agrupa la información de contacto asociada al perfil. | Domain |
| `NotificationChannel` | Enumeration | Define los canales disponibles para notificaciones. | Domain |
| `IUserProfileRepository` | Repository Interface | Define las operaciones de persistencia del perfil. | Domain |
| `NotificationPreferenceService` | Domain Service | Gestiona las reglas relacionadas con preferencias y canales predeterminados. | Domain |

### 5.2.2. Interface Layer

La Interface Layer del bounded context Profiles & Preferences contiene las clases responsables de recibir las solicitudes relacionadas con la consulta y actualización del perfil del usuario, así como con la configuración de sus preferencias de notificación.

Esta capa no contiene reglas de negocio; su función es recibir los datos, transformarlos y delegar el procesamiento hacia la Application Layer.

**Controllers**

UserProfileController gestiona las operaciones relacionadas con el perfil del usuario.
Sus responsabilidades principales son:

- consultar el perfil;
- actualizar la información del perfil;
- obtener las preferencias configuradas.

**NotificationPreferenceController** gestiona las solicitudes relacionadas con la configuración de los canales de notificación.

Su responsabilidad principal es permitir que el usuario consulte y actualice sus preferencias de comunicación, de acuerdo con la US29 Configuración de Notificaciones Preferidas.

---

**Request DTOs**
UpdateProfileRequest contiene la información modificable del perfil:
```
UpdateProfileRequest
- fullName
- contactInformation
```

UpdateNotificationPreferencesRequest contiene los canales seleccionados por el usuario.
```
UpdateNotificationPreferencesRequest
- channels
```

**Response DTOs**
UserProfileResponse representa la información del perfil que puede ser expuesta al usuario.
```
UserProfileResponse
- profileId
- userId
- fullName
- contactInformation
```

NotificationPreferencesResponse representa las preferencias de comunicación registradas.
```
NotificationPreferencesResponse
- channels
```
---

**Assemblers**

Los assemblers transforman los datos recibidos por la Interface Layer en commands o queries de la Application Layer.

Se consideran:
*UpdateProfileCommandFromRequestAssembler*
```
UpdateProfileRequest
        ↓
UpdateProfileCommand
```

*UpdateNotificationPreferencesCommandFromRequestAssembler*
```
UpdateNotificationPreferencesRequest
        ↓
UpdateNotificationPreferencesCommand
```

`UserProfileResponseAssembler` transforma el resultado obtenido desde la Application Layer en UserProfileResponse.

`NotificationPreferencesResponseAssembler` construye la respuesta asociada a las preferencias configuradas.

---

**Clases de la Interface Layer**
| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `UserProfileController` | Controller | Gestiona consultas y actualizaciones del perfil. | Interface |
| `NotificationPreferenceController` | Controller | Gestiona la configuración de preferencias de notificación. | Interface |
| `UpdateProfileRequest` | Request DTO | Contiene los datos requeridos para actualizar el perfil. | Interface |
| `UpdateNotificationPreferencesRequest` | Request DTO | Contiene los canales seleccionados por el usuario. | Interface |
| `UserProfileResponse` | Response DTO | Representa la información del perfil. | Interface |
| `NotificationPreferencesResponse` | Response DTO | Representa las preferencias de comunicación configuradas. | Interface |
| `UpdateProfileCommandFromRequestAssembler` | Assembler | Convierte la solicitud de actualización en un command. | Interface |
| `UpdateNotificationPreferencesCommandFromRequestAssembler` | Assembler | Convierte la configuración recibida en un command. | Interface |
| `UserProfileResponseAssembler` | Assembler | Construye la respuesta del perfil. | Interface |
| `NotificationPreferencesResponseAssembler` | Assembler | Construye la respuesta de preferencias. | Interface |
---

### 5.2.3. Application Layer

La Application Layer del bounded context Profiles & Preferences coordina los casos de uso relacionados con la creación y actualización del perfil del usuario, así como con la configuración de sus preferencias de notificación.

Su función es recibir los comandos provenientes de la Interface Layer, utilizar los objetos del dominio correspondientes y coordinar la persistencia de los cambios.

**Commands**

Los commands principales se derivan directamente del Event Storming actual:

*CreateProfileCommand*
Representa la creación inicial de un perfil asociado a un usuario.
```
CreateProfileCommand
- userId
- fullName
- contactInformation
```

*UpdateProfileCommand*
Representa la actualización de la información del perfil.
```
UpdateProfileCommand
- userId
- fullName
- contactInformation
```

*UpdateNotificationPreferencesCommand*
Representa la modificación de los canales de comunicación preferidos por el usuario.
```
UpdateNotificationPreferencesCommand
- userId
- channels
```

Este último command se relaciona directamente con la US29 Configuración de Notificaciones Preferidas.

---

**Command Handlers**

*CreateProfileCommandHandler* coordina la creación del perfil después de recibir un CreateProfileCommand.
Sus principales responsabilidades son:

- verificar que el usuario no tenga un perfil existente;
- crear el aggregate `UserProfile`;
- asignar valores iniciales;
- persistir el perfil;
- generar `ProfileCreated`.

*UpdateProfileCommandHandler* coordina la modificación de los datos del perfil.
Sus responsabilidades son:

- recuperar el perfil mediante `IUserProfileRepository`;
- aplicar los cambios permitidos;
- persistir el nuevo estado;
- generar `ProfileUpdated`.

*UpdateNotificationPreferencesCommandHandler* coordina la actualización de las preferencias de comunicación.

Sus responsabilidades son:
- recuperar el perfil;
- validar los canales seleccionados;
- aplicar la política de canales predeterminados cuando corresponda;
- actualizar `NotificationPreference`;
- persistir los cambios;
- generar `otificationPreferencesUpdated`.

---

**Queries**

Las consultas permiten recuperar información sin modificar el estado del dominio.

*GetUserProfileQuery*
```
GetUserProfileQuery
- userId
```

Permite obtener la información asociada al perfil de un usuario.

*GetNotificationPreferencesQuery*
```
GetNotificationPreferencesQuery
- userId
```

Permite consultar los canales de notificación configurados.

---

**Query Handlers**

*GetUserProfileQueryHandler* recupera el perfil mediante IUserProfileRepository y retorna la información necesaria para la Interface Layer.

*GetNotificationPreferencesQueryHandler* consulta las preferencias asociadas al perfil y devuelve los canales configurados.

---

**Event Handler**

El EventStorming establece que `UserRegistered`, originado en Identity & Access Management, debe activar la creación inicial del perfil.

Por ello se define:

*UserRegisteredEventHandler*
Este handler recibe `UserRegistered` y genera internamente un `CreateProfileCommand`, manteniendo separadas las responsabilidades entre ambos bounded contexts.

El flujo queda resumido de esta manera:

```
UserRegistered
      ↓
UserRegisteredEventHandler
      ↓
CreateProfileCommand
      ↓
CreateProfileCommandHandler
      ↓
ProfileCreated
```
---

**Clases de la Application Layer**

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `CreateProfileCommand` | Command | Solicita la creación inicial de un perfil. | Application |
| `UpdateProfileCommand` | Command | Solicita la actualización de la información del perfil. | Application |
| `UpdateNotificationPreferencesCommand` | Command | Solicita actualizar los canales preferidos. | Application |
| `CreateProfileCommandHandler` | Command Handler | Crea y persiste el perfil del usuario. | Application |
| `UpdateProfileCommandHandler` | Command Handler | Actualiza los datos del perfil. | Application |
| `UpdateNotificationPreferencesCommandHandler` | Command Handler | Gestiona la modificación de preferencias de comunicación. | Application |
| `GetUserProfileQuery` | Query | Solicita la información de un perfil. | Application |
| `GetNotificationPreferencesQuery` | Query | Solicita las preferencias de notificación. | Application |
| `GetUserProfileQueryHandler` | Query Handler | Recupera la información del perfil. | Application |
| `GetNotificationPreferencesQueryHandler` | Query Handler | Recupera los canales de comunicación configurados. | Application |
| `UserRegisteredEventHandler` | Event Handler | Reacciona a `UserRegistered` y solicita la creación del perfil inicial. | Application |
---

### 5.2.4. Infrastructure Layer

La Infrastructure Layer del bounded context Profiles & Preferences implementa los mecanismos necesarios para persistir perfiles, almacenar preferencias de notificación y gestionar la integración con otros bounded contexts cuando corresponda.

**Repository Implementations**

UserProfileRepository implementa `IUserProfileRepository` y se encarga de almacenar y recuperar el aggregate `UserProfile`.

Sus principales operaciones son:

```
save(UserProfile)
findById(ProfileId)
findByUserId(UserId)
update(UserProfile)
existsByUserId(UserId)
```

*NotificationPreferenceRepository* gestiona la persistencia de las preferencias asociadas al perfil cuando estas se almacenan de forma separada.

```
save(NotificationPreference)
findByUserId(UserId)
update(NotificationPreference)
```
---
**Persistance Context**

Se propone `ProfilesDbContext` como contexto de persistencia del bounded context.

Su responsabilidad es gestionar el acceso a los datos asociados a:
```
UserProfile
NotificationPreference
```

**Persistance Entities**

*UserProfileEntity*

Representa la estructura persistente del perfil.
```
UserProfileEntity
- Id
- UserId
- FullName
- Phone
- Email
- CreatedAt
- UpdatedAt
```

*NotificationPreferenceEntity*

Representa las preferencias configuradas por el usuario.
```
NotificationPreferenceEntity
- Id
- UserId
- PrimaryChannel
- WhatsAppEnabled
- SmsEnabled
- EmailEnabled
- UpdatedAt
```

**Persistance Mappers**

*UserProfilePersistenceMapper* convierte entre `UserProfile` y `UserProfileEntity`.

*NotificationPreferencePersistenceMapper* convierte entre `NotificationPreference` y `NotificationPreferenceEntity`.

Estos mappers permiten mantener separado el modelo de dominio de las estructuras utilizadas para persistencia.

---

**Event Integration**

Este bounded context recibe el evento: `UserRegistered`proveniente de IAM.

La infraestructura debe proporcionar el mecanismo necesario para entregar dicho evento al `UserRegisteredEventHandler`, que posteriormente inicia la creación del perfil.

Asimismo, pueden publicarse los eventos:
```
ProfileCreated
ProfileUpdated
NotificationPreferencesUpdated
```

para que otros bounded contexts conozcan los cambios relevantes sin acceder directamente al modelo interno.

Se propone ProfileEventPublisher como componente encargado de publicar dichos eventos.

---

**Integración con Notifications**

`NotificationPreferencesUpdated` puede ser consumido por el bounded context *Notifications* para mantener actualizada la información necesaria para el envío de alertas.

Esta integración permite que Profiles & Preferences administre únicamente la configuración del usuario, mientras que Notifications conserva la responsabilidad del envío efectivo.

---

**Configurations**

*UserProfileEntityConfiguration* define el mapeo de `UserProfileEntity` hacia la base de datos.

*NotificationPreferenceEntityConfiguration* define el mapeo de las preferencias de comunicación.

Estas configuraciones establecen claves, relaciones, restricciones e índices necesarios para la persistencia.

---

**Clases de la Infrastructure Layer**

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `UserProfileRepository` | Repository | Implementa la persistencia de perfiles. | Infrastructure |
| `NotificationPreferenceRepository` | Repository | Gestiona la persistencia de las preferencias de notificación. | Infrastructure |
| `ProfilesDbContext` | Persistence Context | Administra el acceso a los datos del bounded context. | Infrastructure |
| `UserProfileEntity` | Persistence Entity | Representa la estructura persistente del perfil. | Infrastructure |
| `NotificationPreferenceEntity` | Persistence Entity | Representa las preferencias almacenadas. | Infrastructure |
| `UserProfilePersistenceMapper` | Mapper | Convierte entre el aggregate y su representación persistente. | Infrastructure |
| `NotificationPreferencePersistenceMapper` | Mapper | Convierte entre preferencias de dominio y persistencia. | Infrastructure |
| `ProfileEventPublisher` | Event Publisher | Publica eventos generados por el bounded context. | Infrastructure |
| `UserProfileEntityConfiguration` | Persistence Configuration | Define el mapeo relacional del perfil. | Infrastructure |
| `NotificationPreferenceEntityConfiguration` | Persistence Configuration | Define el mapeo relacional de las preferencias. | Infrastructure |
---

### 5.2.5. Bounded Context Software Architecture Component Level Diagrams

El Component Diagram de Profiles & Preferences representa los componentes responsables de administrar perfiles y preferencias de comunicación. El contexto recibe `UserRegistered` desde Identity & Access Management para crear el perfil inicial y comunica los cambios de preferencias hacia Notifications.

![](assets-emergentes/C4Diagrams/ProfilesPreferencesComponentDiagram.png)

### 5.2.6. Bounded Context Software Architecture Code Level Diagrams

En esta sección se presentan los diagramas de código del bounded context Profiles & Preferences, detallando la estructura del modelo de dominio y su persistencia. De acuerdo con el enunciado, el diagrama de clases debe mostrar clases, interfaces, enumeraciones, atributos, métodos y relaciones con multiplicidad.

#### 5.2.6.1. Bounded COntext Domain Layer Class Diagram

![](assets-emergentes/ClassDiagrams/Profiles-Preferences-Diagram.png)

#### 5.2.6.2. Bounded Context Database Design Diagram

![](assets-emergentes/DatabaseDiagram/Profiles-Preferences-Database.png)
---

## 5.3. Subscriptions & Payments Bounded Context

El bounded context **Subscriptions & Payments** gestiona la creación, activación, renovación y suspensión de suscripciones, junto con los pagos asociados. También controla qué funcionalidades quedan disponibles según el estado de la suscripción. Esta responsabilidad está definida en la documentación actual de ElectroLink. README

En el Event Storming actual aparecen como elementos principales `Subscription`, `Payment`, `RenewSubscription`, `SuspendSubscription`, `SubscriptionCreated`, `SubscriptionRenewed`, `SubscriptionSuspended` y `PaymentCompleted`. Además, la arquitectura establece que **Stripe** debe utilizarse para la facturación SaaS y el procesamiento de pagos de suscripción. README

### 5.3.1. Domain Layer

La **Domain Layer** contiene las reglas relacionadas con el ciclo de vida de las suscripciones y el registro de sus pagos.

### Aggregate Root

**Subscription** es el aggregate root principal. Representa la suscripción asociada a un cliente y mantiene su plan, estado y período de vigencia.

Sus principales responsabilidades son:

-   crear una suscripción;
-   activarla después de un pago válido;
-   renovarla;
-   suspenderla;
-   determinar si se encuentra activa.

### Entity

**Payment** representa un pago asociado a una suscripción.

Mantiene la información necesaria para identificar el pago, su importe, estado y referencia del proveedor externo.

### Value Objects y Enumerations

**SubscriptionId** identifica de manera única una suscripción.

**PaymentId** identifica un pago.

**UserId** representa al usuario responsable de la suscripción.

**Money** representa un importe monetario junto con su moneda.

**SubscriptionStatus** representa el estado actual:

```
PENDING
ACTIVE
SUSPENDED
```

**PaymentStatus** representa el estado de un pago:

```
PENDING
COMPLETED
FAILED
```

**PlanType** representa el plan contratado. La definición exacta de sus valores debe mantenerse consistente con los planes comerciales vigentes del proyecto.

### Repository Interfaces

**ISubscriptionRepository** define las operaciones necesarias para persistir y consultar suscripciones.

```
save(Subscription)
findById(SubscriptionId)
findByUserId(UserId)
update(Subscription)
```

**IPaymentRepository** define las operaciones asociadas a los pagos.

```
save(Payment)
findById(PaymentId)
findBySubscriptionId(SubscriptionId)
update(Payment)
```

### Domain Service

**SubscriptionPolicyService** concentra las reglas que determinan si una suscripción puede activarse, renovarse o suspenderse.

Sus principales operaciones son:

```
canActivate(Subscription)
canRenew(Subscription)
canSuspend(Subscription)
```

### Eventos del dominio

Los eventos principales son:

```
SubscriptionCreated
SubscriptionActivated
SubscriptionRenewed
SubscriptionSuspended
PaymentCompleted
```

`SubscriptionActivated` es especialmente relevante porque permite comunicar a otros bounded contexts que el usuario ya dispone de una suscripción habilitada.

### Clases de la Domain Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `Subscription` | Aggregate Root | Gestiona el ciclo de vida de una suscripción. | Domain |
| `Payment` | Entity | Representa un pago asociado a una suscripción. | Domain |
| `SubscriptionId` | Value Object | Identifica la suscripción. | Domain |
| `PaymentId` | Value Object | Identifica el pago. | Domain |
| `UserId` | Value Object | Identifica al responsable de la suscripción. | Domain |
| `Money` | Value Object | Representa el importe de un pago. | Domain |
| `PlanType` | Enumeration | Define el tipo de plan contratado. | Domain |
| `SubscriptionStatus` | Enumeration | Define el estado de la suscripción. | Domain |
| `PaymentStatus` | Enumeration | Define el estado del pago. | Domain |
| `ISubscriptionRepository` | Repository Interface | Define la persistencia de suscripciones. | Domain |
| `IPaymentRepository` | Repository Interface | Define la persistencia de pagos. | Domain |
| `SubscriptionPolicyService` | Domain Service | Aplica reglas del ciclo de vida de la suscripción. | Domain |


## 5.3.2. Interface Layer

La **Interface Layer** del bounded context **Subscriptions & Payments** recibe las solicitudes relacionadas con la consulta, creación y gestión de suscripciones, así como con el registro de pagos.

Su responsabilidad es exponer las operaciones del contexto y transformar los datos de entrada y salida, sin contener reglas de negocio.

### Controllers

**SubscriptionController** gestiona las operaciones relacionadas con las suscripciones.

Sus principales responsabilidades son:

-   consultar la suscripción actual;
-   consultar los planes disponibles;
-   activar una suscripción;
-   renovar una suscripción;
-   suspender una suscripción.

**PaymentController** gestiona las operaciones relacionadas con pagos y su estado.

Sus principales responsabilidades son:

-   iniciar un pago;
-   consultar el estado de un pago;
-   recibir la confirmación del resultado del pago.

### Request DTOs

**ActivateSubscriptionRequest**

```
ActivateSubscriptionRequest
- userId
- planType
```

**RenewSubscriptionRequest**

```
RenewSubscriptionRequest
- subscriptionId
```

**SuspendSubscriptionRequest**

```
SuspendSubscriptionRequest
- subscriptionId
```

**CreatePaymentRequest**

```
CreatePaymentRequest
- subscriptionId
- amount
- currency
```

### Response DTOs

**SubscriptionResponse**

```
SubscriptionResponse
- subscriptionId
- userId
- planType
- status
- startDate
- endDate
```

**PaymentResponse**

```
PaymentResponse
- paymentId
- subscriptionId
- amount
- currency
- status
```

### Assemblers

Los assemblers convierten los DTOs de entrada en commands y transforman los resultados del dominio en respuestas.

Se consideran:

```
ActivateSubscriptionCommandFromRequestAssembler
RenewSubscriptionCommandFromRequestAssembler
SuspendSubscriptionCommandFromRequestAssembler
CreatePaymentCommandFromRequestAssembler
SubscriptionResponseAssembler
PaymentResponseAssembler
```

### Clases de la Interface Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `SubscriptionController` | Controller | Gestiona consultas y operaciones sobre suscripciones. | Interface |
| `PaymentController` | Controller | Gestiona las solicitudes relacionadas con pagos. | Interface |
| `ActivateSubscriptionRequest` | Request DTO | Contiene los datos necesarios para activar una suscripción. | Interface |
| `RenewSubscriptionRequest` | Request DTO | Contiene la información necesaria para renovar una suscripción. | Interface |
| `SuspendSubscriptionRequest` | Request DTO | Contiene la información para suspender una suscripción. | Interface |
| `CreatePaymentRequest` | Request DTO | Contiene los datos necesarios para registrar un pago. | Interface |
| `SubscriptionResponse` | Response DTO | Representa la información de una suscripción. | Interface |
| `PaymentResponse` | Response DTO | Representa la información de un pago. | Interface |
| `ActivateSubscriptionCommandFromRequestAssembler` | Assembler | Convierte la solicitud de activación en un command. | Interface |
| `RenewSubscriptionCommandFromRequestAssembler` | Assembler | Convierte la solicitud de renovación en un command. | Interface |
| `SuspendSubscriptionCommandFromRequestAssembler` | Assembler | Convierte la solicitud de suspensión en un command. | Interface |
| `CreatePaymentCommandFromRequestAssembler` | Assembler | Convierte la solicitud de pago en un command. | Interface |
| `SubscriptionResponseAssembler` | Assembler | Construye la respuesta de suscripción. | Interface |
| `PaymentResponseAssembler` | Assembler | Construye la respuesta de pago. | Interface |

## 5.3.3. Application Layer

La **Application Layer** del bounded context **Subscriptions & Payments** coordina los casos de uso relacionados con la activación, renovación y suspensión de suscripciones, así como con el procesamiento y actualización del estado de los pagos.

### Commands

**ActivateSubscriptionCommand**

```
ActivateSubscriptionCommand
- userId
- planType
```

**RenewSubscriptionCommand**

```
RenewSubscriptionCommand
- subscriptionId
```

**SuspendSubscriptionCommand**

```
SuspendSubscriptionCommand
- subscriptionId
```

**CreatePaymentCommand**

```
CreatePaymentCommand
- subscriptionId
- amount
- currency
```

**ConfirmPaymentCommand**

```
ConfirmPaymentCommand
- paymentId
- providerReference
```

### Command Handlers

**ActivateSubscriptionCommandHandler** coordina la activación de una suscripción y registra su estado inicial.

**RenewSubscriptionCommandHandler** valida la suscripción existente, actualiza su período de vigencia y genera `SubscriptionRenewed`.

**SuspendSubscriptionCommandHandler** actualiza el estado de la suscripción y genera `SubscriptionSuspended`.

**CreatePaymentCommandHandler** registra un nuevo pago asociado a una suscripción y delega su procesamiento al servicio correspondiente.

**ConfirmPaymentCommandHandler** procesa la confirmación del pago, actualiza el estado de `Payment` y, cuando el pago es válido, permite activar o renovar la suscripción correspondiente.

### Queries

**GetSubscriptionByUserQuery**

```
GetSubscriptionByUserQuery
- userId
```

Permite consultar la suscripción asociada a un usuario.

**GetSubscriptionByIdQuery**

```
GetSubscriptionByIdQuery
- subscriptionId
```

Permite recuperar una suscripción específica.

**GetPaymentByIdQuery**

```
GetPaymentByIdQuery
- paymentId
```

Permite consultar el estado de un pago.

### Query Handlers

**GetSubscriptionByUserQueryHandler** recupera la suscripción asociada al usuario mediante `ISubscriptionRepository`.

**GetSubscriptionByIdQueryHandler** obtiene una suscripción mediante su identificador.

**GetPaymentByIdQueryHandler** recupera la información de un pago mediante `IPaymentRepository`.

### Event Handling

**PaymentCompletedEventHandler** reacciona al evento `PaymentCompleted` y coordina la activación o renovación de la suscripción asociada.

El flujo principal queda resumido así:

```
PaymentCompleted
      ↓
PaymentCompletedEventHandler
      ↓
ActivateSubscriptionCommand
      o
RenewSubscriptionCommand
```

### Clases de la Application Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `ActivateSubscriptionCommand` | Command | Solicita activar una suscripción. | Application |
| `RenewSubscriptionCommand` | Command | Solicita renovar una suscripción. | Application |
| `SuspendSubscriptionCommand` | Command | Solicita suspender una suscripción. | Application |
| `CreatePaymentCommand` | Command | Solicita registrar un pago. | Application |
| `ConfirmPaymentCommand` | Command | Confirma el resultado de un pago. | Application |
| `ActivateSubscriptionCommandHandler` | Command Handler | Coordina la activación de una suscripción. | Application |
| `RenewSubscriptionCommandHandler` | Command Handler | Coordina la renovación de una suscripción. | Application |
| `SuspendSubscriptionCommandHandler` | Command Handler | Coordina la suspensión de una suscripción. | Application |
| `CreatePaymentCommandHandler` | Command Handler | Coordina el registro y procesamiento del pago. | Application |
| `ConfirmPaymentCommandHandler` | Command Handler | Actualiza el pago según la confirmación recibida. | Application |
| `GetSubscriptionByUserQuery` | Query | Consulta la suscripción de un usuario. | Application |
| `GetSubscriptionByIdQuery` | Query | Consulta una suscripción específica. | Application |
| `GetPaymentByIdQuery` | Query | Consulta el estado de un pago. | Application |
| `GetSubscriptionByUserQueryHandler` | Query Handler | Recupera la suscripción asociada al usuario. | Application |
| `GetSubscriptionByIdQueryHandler` | Query Handler | Recupera una suscripción por identificador. | Application |
| `GetPaymentByIdQueryHandler` | Query Handler | Recupera un pago por identificador. | Application |
| `PaymentCompletedEventHandler` | Event Handler | Coordina la activación o renovación después de un pago completado. | Application |

## 5.3.4. Infrastructure Layer

La **Infrastructure Layer** del bounded context **Subscriptions & Payments** implementa la persistencia de suscripciones y pagos, además de la integración con el proveedor externo encargado del procesamiento de pagos.

### Repository Implementations

**SubscriptionRepository** implementa `ISubscriptionRepository` y gestiona la persistencia de las suscripciones.

Sus principales operaciones son:

```
save(Subscription)
findById(SubscriptionId)
findByUserId(UserId)
update(Subscription)
```

**PaymentRepository** implementa `IPaymentRepository` y gestiona el almacenamiento y consulta de los pagos.

```
save(Payment)
findById(PaymentId)
findBySubscriptionId(SubscriptionId)
update(Payment)
```

### Persistence Context

**SubscriptionsDbContext** administra el acceso a los datos del bounded context.

Gestiona principalmente:

```
Subscription
Payment
```

La persistencia se realiza en PostgreSQL, de acuerdo con las restricciones arquitectónicas definidas para ElectroLink. README

### Persistence Entities

**SubscriptionEntity**

```
SubscriptionEntity
- Id
- UserId
- PlanType
- Status
- StartDate
- EndDate
- CreatedAt
- UpdatedAt
```

**PaymentEntity**

```
PaymentEntity
- Id
- SubscriptionId
- Amount
- Currency
- Status
- ProviderReference
- CreatedAt
- UpdatedAt
```

### Persistence Mappers

**SubscriptionPersistenceMapper** transforma entre `Subscription` y `SubscriptionEntity`.

**PaymentPersistenceMapper** transforma entre `Payment` y `PaymentEntity`.

### Payment Integration

La integración con pagos se realiza mediante un servicio que abstrae al proveedor externo.

**IPaymentGateway** define el contrato para iniciar y validar pagos.

```
createPayment()
verifyPayment()
```

**StripePaymentGateway** implementa `IPaymentGateway` y se comunica con Stripe, proveedor establecido por las restricciones del proyecto para la facturación SaaS. README

### Webhook Processing

**StripeWebhookHandler** procesa las confirmaciones enviadas por Stripe y transforma el resultado recibido en comandos o eventos internos.

Sus principales responsabilidades son:

```
processPaymentCompleted()
processPaymentFailed()
```

Cuando un pago es confirmado, se genera `PaymentCompleted`. Si el procesamiento no es exitoso, se registra el estado correspondiente del pago.

### Event Publishing

**SubscriptionEventPublisher** publica los eventos relevantes generados por este bounded context:

```
SubscriptionCreated
SubscriptionActivated
SubscriptionRenewed
SubscriptionSuspended
PaymentCompleted
```

Esto permite que otros bounded contexts reaccionen a cambios en el estado de la suscripción sin acceder directamente a sus datos internos.

### Configurations

**SubscriptionEntityConfiguration** define el mapeo relacional de las suscripciones.

**PaymentEntityConfiguration** define las restricciones y relaciones de los pagos.

### Clases de la Infrastructure Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `SubscriptionRepository` | Repository | Implementa la persistencia de suscripciones. | Infrastructure |
| `PaymentRepository` | Repository | Implementa la persistencia de pagos. | Infrastructure |
| `SubscriptionsDbContext` | Persistence Context | Gestiona los datos del bounded context. | Infrastructure |
| `SubscriptionEntity` | Persistence Entity | Representa una suscripción almacenada. | Infrastructure |
| `PaymentEntity` | Persistence Entity | Representa un pago almacenado. | Infrastructure |
| `SubscriptionPersistenceMapper` | Mapper | Convierte entre dominio y persistencia de suscripciones. | Infrastructure |
| `PaymentPersistenceMapper` | Mapper | Convierte entre dominio y persistencia de pagos. | Infrastructure |
| `IPaymentGateway` | Integration Interface | Define la comunicación con el proveedor de pagos. | Infrastructure |
| `StripePaymentGateway` | External Service Adapter | Implementa la integración con Stripe. | Infrastructure |
| `StripeWebhookHandler` | Webhook Handler | Procesa eventos recibidos desde Stripe. | Infrastructure |
| `SubscriptionEventPublisher` | Event Publisher | Publica eventos del bounded context. | Infrastructure |
| `SubscriptionEntityConfiguration` | Persistence Configuration | Define el mapeo de suscripciones. | Infrastructure |
| `PaymentEntityConfiguration` | Persistence Configuration | Define el mapeo de pagos. | Infrastructure |

### 5.3.5. Bounded Context Software Architecture Component Level Diagrams

El Component Diagram de Subscriptions & Payments representa los componentes encargados de gestionar el ciclo de vida de las suscripciones, registrar pagos e integrar ElectroLink con Stripe para su procesamiento.

![](assets-emergentes/C4Diagrams/SubscriptionsPaymentsComponentDiagram.png)

### 5.3.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.3.6.1 Bounded Context Domain Layer Class Diagram.

![](assets-emergentes/ClassDiagrams/P&PClassDiagram.png)

#### 5.3.6.2 Database Design Diagram

![](assets-emergentes/DatabaseDiagram/P&PDatabase.png)
---

## 5.4. Store & Electrical Asset Management Bounded Context

El bounded context **Store & Electrical Asset Management** administra los locales, las áreas eléctricas y los equipos que forman parte de la infraestructura monitoreada por ElectroLink. Esta delimitación está alineada con la responsabilidad definida en la documentación actual del proyecto. README

En el Event Storming actual aparecen como elementos principales `RegisterStore`, `RegisterEquipment`, `AssignEquipmentToArea`, `Store`, `Area`, `Equipment`, `AreaCreated`, `EquipmentRegistered` y `EquipmentAssignedToArea`.

### 5.4.1. Domain Layer

La **Domain Layer** concentra las reglas relacionadas con la estructura física monitoreada: locales, áreas y equipos eléctricos.

### Aggregate Root

**Store** es el aggregate root principal. Representa un local registrado en ElectroLink y contiene las áreas eléctricas que forman parte de su infraestructura.

Sus principales responsabilidades son:

-   registrar el local;
-   mantener sus áreas;
-   asociar equipos a las áreas correspondientes;
-   controlar que los equipos pertenezcan a una ubicación válida dentro del local.

### Entities

**Area** representa una zona dentro del local donde existen equipos eléctricos monitoreados.

**Equipment** representa un activo eléctrico o equipo de cocina registrado dentro del establecimiento.

La relación principal del modelo es:

```
Store
  └── Area
        └── Equipment
```

### Value Objects y Enumerations

**StoreId** identifica de manera única un local.

**AreaId** identifica un área dentro del local.

**EquipmentId** identifica un equipo registrado.

**EquipmentType** representa la categoría del equipo eléctrico.

**EquipmentStatus** representa su estado operativo, considerando inicialmente:

```
ACTIVE
INACTIVE
OUT_OF_SERVICE
```

### Repository Interfaces

**IStoreRepository** define las operaciones necesarias para persistir y consultar locales.

```
save(Store)
findById(StoreId)
update(Store)
```

**IEquipmentRepository** permite consultar y persistir equipos cuando se requiera acceso directo sobre ellos.

```
save(Equipment)
findById(EquipmentId)
findByAreaId(AreaId)
update(Equipment)
```

### Domain Service

**EquipmentAssignmentService** concentra las reglas asociadas a la asignación de equipos dentro de las áreas del local.

Sus principales operaciones son:

```
canAssignEquipment(Equipment, Area)
assignEquipment(Equipment, Area)
```

### Eventos del dominio

Los principales eventos asociados a este bounded context son:

```
StoreRegistered
AreaCreated
EquipmentRegistered
EquipmentAssignedToArea
```

`EquipmentAssignedToArea` resulta especialmente relevante porque permite que otros bounded contexts, como **IoT Device Management**, conozcan que un equipo ya tiene una ubicación definida dentro de la infraestructura.

### Clases de la Domain Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `Store` | Aggregate Root | Representa un local y organiza su infraestructura eléctrica. | Domain |
| `Area` | Entity | Representa una zona del local. | Domain |
| `Equipment` | Entity | Representa un equipo eléctrico registrado. | Domain |
| `StoreId` | Value Object | Identifica un local. | Domain |
| `AreaId` | Value Object | Identifica un área. | Domain |
| `EquipmentId` | Value Object | Identifica un equipo. | Domain |
| `EquipmentType` | Enumeration | Define la categoría del equipo. | Domain |
| `EquipmentStatus` | Enumeration | Define el estado operativo del equipo. | Domain |
| `IStoreRepository` | Repository Interface | Define la persistencia de locales. | Domain |
| `IEquipmentRepository` | Repository Interface | Define la persistencia y consulta de equipos. | Domain |
| `EquipmentAssignmentService` | Domain Service | Aplica las reglas de asignación de equipos a áreas. | Domain |

## 5.4.2. Interface Layer

La **Interface Layer** del bounded context **Store & Electrical Asset Management** recibe las solicitudes relacionadas con la gestión de locales, áreas y equipos eléctricos. Su función es transformar los datos de entrada y delegar el procesamiento hacia la Application Layer.

### Controllers

**StoreController** gestiona las operaciones relacionadas con los locales.

Sus principales responsabilidades son:

-   registrar un local;
-   consultar la información de un local;
-   actualizar sus datos principales.

**AreaController** gestiona las áreas asociadas a un local.

Sus responsabilidades son:

-   crear áreas;
-   consultar áreas por local;
-   actualizar su información.

**EquipmentController** gestiona los equipos eléctricos registrados.

Sus principales responsabilidades son:

-   registrar equipos;
-   consultar equipos;
-   actualizar su información;
-   asignar equipos a un área.

### Request DTOs

**RegisterStoreRequest**

```
RegisterStoreRequest
- name
- address
```

**CreateAreaRequest**

```
CreateAreaRequest
- storeId
- name
```

**RegisterEquipmentRequest**

```
RegisterEquipmentRequest
- storeId
- name
- equipmentType
```

**AssignEquipmentToAreaRequest**

```
AssignEquipmentToAreaRequest
- equipmentId
- areaId
```

### Response DTOs

**StoreResponse**

```
StoreResponse
- storeId
- name
- address
```

**AreaResponse**

```
AreaResponse
- areaId
- storeId
- name
```

**EquipmentResponse**

```
EquipmentResponse
- equipmentId
- name
- equipmentType
- status
- areaId
```

### Assemblers

Se consideran los siguientes assemblers:

```
RegisterStoreCommandFromRequestAssembler
CreateAreaCommandFromRequestAssembler
RegisterEquipmentCommandFromRequestAssembler
AssignEquipmentToAreaCommandFromRequestAssembler
StoreResponseAssembler
AreaResponseAssembler
EquipmentResponseAssembler
```

Estos componentes convierten las solicitudes recibidas en commands y transforman los resultados obtenidos en respuestas para la interfaz.

### Clases de la Interface Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `StoreController` | Controller | Gestiona las operaciones sobre locales. | Interface |
| `AreaController` | Controller | Gestiona las áreas asociadas a un local. | Interface |
| `EquipmentController` | Controller | Gestiona los equipos eléctricos y su asignación. | Interface |
| `RegisterStoreRequest` | Request DTO | Contiene los datos para registrar un local. | Interface |
| `CreateAreaRequest` | Request DTO | Contiene los datos para crear un área. | Interface |
| `RegisterEquipmentRequest` | Request DTO | Contiene los datos necesarios para registrar un equipo. | Interface |
| `AssignEquipmentToAreaRequest` | Request DTO | Contiene la información necesaria para asignar un equipo a un área. | Interface |
| `StoreResponse` | Response DTO | Representa la información de un local. | Interface |
| `AreaResponse` | Response DTO | Representa la información de un área. | Interface |
| `EquipmentResponse` | Response DTO | Representa la información de un equipo eléctrico. | Interface |
| `RegisterStoreCommandFromRequestAssembler` | Assembler | Convierte la solicitud de registro en un command. | Interface |
| `CreateAreaCommandFromRequestAssembler` | Assembler | Convierte la solicitud de creación de área en un command. | Interface |
| `RegisterEquipmentCommandFromRequestAssembler` | Assembler | Convierte la solicitud de registro de equipo en un command. | Interface |
| `AssignEquipmentToAreaCommandFromRequestAssembler` | Assembler | Convierte la solicitud de asignación en un command. | Interface |
| `StoreResponseAssembler` | Assembler | Construye la respuesta del local. | Interface |
| `AreaResponseAssembler` | Assembler | Construye la respuesta del área. | Interface |
| `EquipmentResponseAssembler` | Assembler | Construye la respuesta del equipo. | Interface |

## 5.4.3. Application Layer

La **Application Layer** del bounded context **Store & Electrical Asset Management** coordina los casos de uso relacionados con el registro de locales, creación de áreas, registro de equipos y asignación de equipos a una ubicación dentro del establecimiento.

### Commands

**RegisterStoreCommand**

```
RegisterStoreCommand
- name
- address
```

**CreateAreaCommand**

```
CreateAreaCommand
- storeId
- name
```

**RegisterEquipmentCommand**

```
RegisterEquipmentCommand
- storeId
- name
- equipmentType
```

**AssignEquipmentToAreaCommand**

```
AssignEquipmentToAreaCommand
- equipmentId
- areaId
```

### Command Handlers

**RegisterStoreCommandHandler** coordina el registro de un nuevo local y genera `StoreRegistered`.

**CreateAreaCommandHandler** crea un área asociada a un local y genera `AreaCreated`.

**RegisterEquipmentCommandHandler** registra un nuevo equipo eléctrico y genera `EquipmentRegistered`.

**AssignEquipmentToAreaCommandHandler** valida la asignación del equipo, actualiza su ubicación dentro del local y genera `EquipmentAssignedToArea`.

### Queries

**GetStoreByIdQuery**

```
GetStoreByIdQuery
- storeId
```

**GetAreasByStoreQuery**

```
GetAreasByStoreQuery
- storeId
```

**GetEquipmentByIdQuery**

```
GetEquipmentByIdQuery
- equipmentId
```

**GetEquipmentByAreaQuery**

```
GetEquipmentByAreaQuery
- areaId
```

### Query Handlers

**GetStoreByIdQueryHandler** recupera la información de un local.

**GetAreasByStoreQueryHandler** consulta las áreas asociadas a un establecimiento.

**GetEquipmentByIdQueryHandler** recupera la información de un equipo específico.

**GetEquipmentByAreaQueryHandler** obtiene los equipos asignados a un área.

### Event Publishing

Los handlers de aplicación coordinan la generación de los eventos:

```
StoreRegistered
AreaCreated
EquipmentRegistered
EquipmentAssignedToArea
```

`EquipmentAssignedToArea` es el evento más relevante para la integración con **IoT Device Management**, ya que indica que el equipo ya cuenta con una ubicación definida dentro del establecimiento.

### Clases de la Application Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `RegisterStoreCommand` | Command | Solicita registrar un local. | Application |
| `CreateAreaCommand` | Command | Solicita crear un área dentro de un local. | Application |
| `RegisterEquipmentCommand` | Command | Solicita registrar un equipo eléctrico. | Application |
| `AssignEquipmentToAreaCommand` | Command | Solicita asignar un equipo a un área. | Application |
| `RegisterStoreCommandHandler` | Command Handler | Coordina el registro de locales. | Application |
| `CreateAreaCommandHandler` | Command Handler | Coordina la creación de áreas. | Application |
| `RegisterEquipmentCommandHandler` | Command Handler | Coordina el registro de equipos. | Application |
| `AssignEquipmentToAreaCommandHandler` | Command Handler | Coordina la asignación de equipos a áreas. | Application |
| `GetStoreByIdQuery` | Query | Consulta un local por su identificador. | Application |
| `GetAreasByStoreQuery` | Query | Consulta las áreas de un local. | Application |
| `GetEquipmentByIdQuery` | Query | Consulta un equipo específico. | Application |
| `GetEquipmentByAreaQuery` | Query | Consulta los equipos de un área. | Application |
| `GetStoreByIdQueryHandler` | Query Handler | Recupera un local. | Application |
| `GetAreasByStoreQueryHandler` | Query Handler | Recupera las áreas asociadas a un local. | Application |
| `GetEquipmentByIdQueryHandler` | Query Handler | Recupera un equipo eléctrico. | Application |
| `GetEquipmentByAreaQueryHandler` | Query Handler | Recupera los equipos asignados a un área. | Application |

## 5.4.4. Infrastructure Layer

La **Infrastructure Layer** del bounded context **Store & Electrical Asset Management** implementa la persistencia de locales, áreas y equipos, además de los mecanismos necesarios para publicar los eventos generados por el contexto.

### Repository Implementations

**StoreRepository** implementa `IStoreRepository` y gestiona la persistencia de los locales y sus áreas.

Sus principales operaciones son:

```
save(Store)
findById(StoreId)
update(Store)
```

**EquipmentRepository** implementa `IEquipmentRepository` y gestiona el almacenamiento y consulta de los equipos registrados.

```
save(Equipment)
findById(EquipmentId)
findByAreaId(AreaId)
update(Equipment)
```

### Persistence Context

**StoreAssetsDbContext** administra el acceso a los datos del bounded context.

Gestiona principalmente:

```
Store
Area
Equipment
```

### Persistence Entities

**StoreEntity**

```
StoreEntity
- Id
- Name
- Address
- CreatedAt
- UpdatedAt
```

**AreaEntity**

```
AreaEntity
- Id
- StoreId
- Name
- CreatedAt
- UpdatedAt
```

**EquipmentEntity**

```
EquipmentEntity
- Id
- StoreId
- AreaId
- Name
- EquipmentType
- Status
- CreatedAt
- UpdatedAt
```

### Persistence Mappers

**StorePersistenceMapper** transforma entre `Store` y `StoreEntity`.

**AreaPersistenceMapper** transforma entre `Area` y `AreaEntity`.

**EquipmentPersistenceMapper** transforma entre `Equipment` y `EquipmentEntity`.

### Event Publishing

**StoreAssetEventPublisher** publica los eventos relevantes generados por el bounded context:

```
StoreRegistered
AreaCreated
EquipmentRegistered
EquipmentAssignedToArea
```

Estos eventos permiten que otros bounded contexts conozcan los cambios relevantes sin acceder directamente a la persistencia interna.

### Configurations

**StoreEntityConfiguration** define el mapeo relacional del local.

**AreaEntityConfiguration** define la relación entre las áreas y su local correspondiente.

**EquipmentEntityConfiguration** define la persistencia de los equipos y su asociación con las áreas.

### Clases de la Infrastructure Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `StoreRepository` | Repository | Implementa la persistencia de locales. | Infrastructure |
| `EquipmentRepository` | Repository | Implementa la persistencia de equipos. | Infrastructure |
| `StoreAssetsDbContext` | Persistence Context | Gestiona los datos del bounded context. | Infrastructure |
| `StoreEntity` | Persistence Entity | Representa un local almacenado. | Infrastructure |
| `AreaEntity` | Persistence Entity | Representa un área almacenada. | Infrastructure |
| `EquipmentEntity` | Persistence Entity | Representa un equipo almacenado. | Infrastructure |
| `StorePersistenceMapper` | Mapper | Convierte entre dominio y persistencia del local. | Infrastructure |
| `AreaPersistenceMapper` | Mapper | Convierte entre dominio y persistencia del área. | Infrastructure |
| `EquipmentPersistenceMapper` | Mapper | Convierte entre dominio y persistencia del equipo. | Infrastructure |
| `StoreAssetEventPublisher` | Event Publisher | Publica los eventos generados por el bounded context. | Infrastructure |
| `StoreEntityConfiguration` | Persistence Configuration | Define el mapeo del local. | Infrastructure |
| `AreaEntityConfiguration` | Persistence Configuration | Define el mapeo de las áreas. | Infrastructure |
| `EquipmentEntityConfiguration` | Persistence Configuration | Define el mapeo de los equipos. | Infrastructure |

### 5.4.5 Bounded Context Software Architecture Component Level Diagrams.

Este diagrama representa los componentes encargados de administrar locales, áreas y equipos eléctricos, además de publicar EquipmentAssignedToArea para su posterior uso por IoT Device Management.

![](assets-emergentes/C4Diagrams/StoreElectricalAssetComponentDiagram.png)

### 5.4.6. Bounded Context Software Architecture Code Level Diagrams

#### 5.4.6.1. Bounded Context Domain Layer Class Diagram 

![](assets-emergentes/ClassDiagrams/StoreElectricalUML.png)

#### 5.4.6.2. Bounded Context Database Design Diagram

![](assets-emergentes/DatabaseDiagram/StoreElectricalDatabase.png)

---

## 5.5. IoT Device Management Bounded Context

El bounded context **IoT Device Management** gestiona el registro, vinculación con equipos, configuración, conectividad y estado operativo de los dispositivos IoT de ElectroLink. README

En el Event Storming actual aparecen como elementos principales `IoTDevice`, `LinkDeviceToEquipment`, `ConfigureDevice`, `DeviceRegistered`, `DeviceLinkedToEquipment`, `DeviceConfigured`, `DeviceConnected` y `DeviceDisconnected`.

### 5.5.1. Domain Layer

La **Domain Layer** concentra las reglas relacionadas con la identidad, configuración, vinculación y estado operativo de los dispositivos IoT.

### Aggregate Root

**IoTDevice** es el aggregate root principal. Representa un dispositivo IoT registrado dentro de ElectroLink.

Sus principales responsabilidades son:

-   registrar el dispositivo;
-   vincularlo con un equipo eléctrico;
-   actualizar su configuración;
-   controlar su estado de conectividad;
-   registrar su última comunicación conocida.

### Value Objects y Enumerations

**DeviceId** identifica de manera única un dispositivo IoT.

**EquipmentId** representa el equipo eléctrico al que se encuentra vinculado.

**DeviceConfiguration** agrupa los parámetros de configuración necesarios para la operación del dispositivo.

**DeviceStatus** representa el estado operativo:

```
REGISTERED
CONFIGURED
CONNECTED
DISCONNECTED
```

**ConnectivityStatus** representa específicamente el estado de comunicación:

```
ONLINE
OFFLINE
```

La detección de dispositivos desconectados es relevante para la confiabilidad del sistema, ya que ElectroLink debe identificar sensores que dejan de transmitir para evitar puntos ciegos de monitoreo. README

### Repository Interface

**IIoTDeviceRepository** define las operaciones necesarias para persistir y consultar dispositivos.

```
save(IoTDevice)
findById(DeviceId)
findByEquipmentId(EquipmentId)
update(IoTDevice)
exists(DeviceId)
```

### Domain Service

**DeviceLinkingService** concentra las reglas relacionadas con la vinculación entre un dispositivo IoT y un equipo eléctrico.

```
canLink(IoTDevice, EquipmentId)
linkToEquipment(IoTDevice, EquipmentId)
```

**DeviceConnectivityService** concentra la evaluación del estado de conectividad del dispositivo.

```
evaluateConnectivity(IoTDevice)
markConnected(IoTDevice)
markDisconnected(IoTDevice)
```

### Eventos del dominio

Los eventos principales identificados son:

```
DeviceRegistered
DeviceLinkedToEquipment
DeviceConfigured
DeviceConnected
DeviceDisconnected
```

`DeviceLinkedToEquipment` mantiene la relación con el bounded context anterior, mientras que `DeviceConnected` permite que los procesos posteriores de monitoreo sepan que el dispositivo se encuentra disponible para transmitir información.

### Clases de la Domain Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `IoTDevice` | Aggregate Root | Representa un dispositivo IoT y su estado operativo. | Domain |
| `DeviceId` | Value Object | Identifica de manera única un dispositivo. | Domain |
| `EquipmentId` | Value Object | Identifica el equipo eléctrico vinculado. | Domain |
| `DeviceConfiguration` | Value Object | Representa la configuración del dispositivo. | Domain |
| `DeviceStatus` | Enumeration | Define el estado general del dispositivo. | Domain |
| `ConnectivityStatus` | Enumeration | Define su estado de conectividad. | Domain |
| `IIoTDeviceRepository` | Repository Interface | Define la persistencia de dispositivos IoT. | Domain |
| `DeviceLinkingService` | Domain Service | Gestiona las reglas de vinculación con equipos. | Domain |
| `DeviceConnectivityService` | Domain Service | Evalúa y actualiza el estado de conectividad. | Domain |

## 5.5.2. Interface Layer

La **Interface Layer** del bounded context **IoT Device Management** recibe las solicitudes relacionadas con el registro, vinculación, configuración y consulta del estado de los dispositivos IoT.

### Controllers

**IoTDeviceController** gestiona las operaciones principales sobre los dispositivos.

Sus responsabilidades son:

-   registrar dispositivos;
-   consultar su información;
-   consultar su estado;
-   actualizar su configuración.

**DeviceLinkController** gestiona la vinculación entre un dispositivo IoT y un equipo eléctrico.

### Request DTOs

**RegisterDeviceRequest**

```
RegisterDeviceRequest
- deviceId
- metadata
```

**LinkDeviceToEquipmentRequest**

```
LinkDeviceToEquipmentRequest
- deviceId
- equipmentId
```

**ConfigureDeviceRequest**

```
ConfigureDeviceRequest
- deviceId
- configuration
```

### Response DTOs

**IoTDeviceResponse**

```
IoTDeviceResponse
- deviceId
- equipmentId
- status
- connectivityStatus
- lastSeenAt
```

**DeviceConfigurationResponse**

```
DeviceConfigurationResponse
- deviceId
- configuration
```

### Assemblers

Se consideran los siguientes assemblers:

```
RegisterDeviceCommandFromRequestAssembler
LinkDeviceToEquipmentCommandFromRequestAssembler
ConfigureDeviceCommandFromRequestAssembler
IoTDeviceResponseAssembler
DeviceConfigurationResponseAssembler
```

Estos componentes convierten las solicitudes recibidas en commands y transforman los resultados obtenidos en respuestas para la interfaz.

### Clases de la Interface Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `IoTDeviceController` | Controller | Gestiona el registro, consulta y configuración de dispositivos. | Interface |
| `DeviceLinkController` | Controller | Gestiona la vinculación entre dispositivos y equipos. | Interface |
| `RegisterDeviceRequest` | Request DTO | Contiene los datos necesarios para registrar un dispositivo. | Interface |
| `LinkDeviceToEquipmentRequest` | Request DTO | Contiene la información para vincular un dispositivo. | Interface |
| `ConfigureDeviceRequest` | Request DTO | Contiene la configuración del dispositivo. | Interface |
| `IoTDeviceResponse` | Response DTO | Representa la información y estado del dispositivo. | Interface |
| `DeviceConfigurationResponse` | Response DTO | Representa la configuración actual del dispositivo. | Interface |
| `RegisterDeviceCommandFromRequestAssembler` | Assembler | Convierte la solicitud de registro en un command. | Interface |
| `LinkDeviceToEquipmentCommandFromRequestAssembler` | Assembler | Convierte la solicitud de vinculación en un command. | Interface |
| `ConfigureDeviceCommandFromRequestAssembler` | Assembler | Convierte la configuración recibida en un command. | Interface |
| `IoTDeviceResponseAssembler` | Assembler | Construye la respuesta del dispositivo. | Interface |
| `DeviceConfigurationResponseAssembler` | Assembler | Construye la respuesta de configuración. | Interface |

## 5.5.3. Application Layer

La **Application Layer** del bounded context **IoT Device Management** coordina los casos de uso relacionados con el registro, vinculación, configuración y actualización del estado de los dispositivos IoT.

### Commands

**RegisterDeviceCommand**

```
RegisterDeviceCommand
- deviceId
- metadata
```

**LinkDeviceToEquipmentCommand**

```
LinkDeviceToEquipmentCommand
- deviceId
- equipmentId
```

**ConfigureDeviceCommand**

```
ConfigureDeviceCommand
- deviceId
- configuration
```

**UpdateDeviceConnectivityCommand**

```
UpdateDeviceConnectivityCommand
- deviceId
- connectivityStatus
- lastSeenAt
```

### Command Handlers

**RegisterDeviceCommandHandler** coordina el registro de un nuevo dispositivo y genera `DeviceRegistered`.

**LinkDeviceToEquipmentCommandHandler** recupera el dispositivo, valida la vinculación con el equipo y genera `DeviceLinkedToEquipment`.

**ConfigureDeviceCommandHandler** actualiza la configuración del dispositivo y genera `DeviceConfigured`.

**UpdateDeviceConnectivityCommandHandler** actualiza el estado de conexión del dispositivo y genera `DeviceConnected`o `DeviceDisconnected`, según corresponda.

### Queries

**GetDeviceByIdQuery**

```
GetDeviceByIdQuery
- deviceId
```

**GetDeviceByEquipmentQuery**

```
GetDeviceByEquipmentQuery
- equipmentId
```

**GetDeviceStatusQuery**

```
GetDeviceStatusQuery
- deviceId
```

### Query Handlers

**GetDeviceByIdQueryHandler** recupera la información de un dispositivo por su identificador.

**GetDeviceByEquipmentQueryHandler** obtiene el dispositivo asociado a un equipo eléctrico.

**GetDeviceStatusQueryHandler** consulta el estado operativo y de conectividad del dispositivo.

### Event Handling

**EquipmentAssignedToAreaEventHandler** recibe el evento `EquipmentAssignedToArea` proveniente de **Store & Electrical Asset Management** y deja disponible el equipo para su posterior vinculación con un dispositivo IoT.

Los principales eventos generados por esta capa son:

```
DeviceRegistered
DeviceLinkedToEquipment
DeviceConfigured
DeviceConnected
DeviceDisconnected
```

### Clases de la Application Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `RegisterDeviceCommand` | Command | Solicita registrar un dispositivo IoT. | Application |
| `LinkDeviceToEquipmentCommand` | Command | Solicita vincular un dispositivo con un equipo. | Application |
| `ConfigureDeviceCommand` | Command | Solicita actualizar la configuración del dispositivo. | Application |
| `UpdateDeviceConnectivityCommand` | Command | Solicita actualizar su estado de conectividad. | Application |
| `RegisterDeviceCommandHandler` | Command Handler | Coordina el registro del dispositivo. | Application |
| `LinkDeviceToEquipmentCommandHandler` | Command Handler | Coordina la vinculación con un equipo. | Application |
| `ConfigureDeviceCommandHandler` | Command Handler | Coordina la configuración del dispositivo. | Application |
| `UpdateDeviceConnectivityCommandHandler` | Command Handler | Actualiza el estado de conexión. | Application |
| `GetDeviceByIdQuery` | Query | Consulta un dispositivo por identificador. | Application |
| `GetDeviceByEquipmentQuery` | Query | Consulta el dispositivo asociado a un equipo. | Application |
| `GetDeviceStatusQuery` | Query | Consulta el estado del dispositivo. | Application |
| `GetDeviceByIdQueryHandler` | Query Handler | Recupera un dispositivo. | Application |
| `GetDeviceByEquipmentQueryHandler` | Query Handler | Recupera el dispositivo vinculado a un equipo. | Application |
| `GetDeviceStatusQueryHandler` | Query Handler | Recupera el estado operativo y de conectividad. | Application |
| `EquipmentAssignedToAreaEventHandler` | Event Handler | Recibe la disponibilidad del equipo desde el contexto de activos. | Application |

## 5.5.4. Infrastructure Layer

La **Infrastructure Layer** del bounded context **IoT Device Management** implementa la persistencia de los dispositivos IoT, su configuración, su relación con equipos eléctricos y los mecanismos necesarios para actualizar su estado de conectividad.

### Repository Implementation

**IoTDeviceRepository** implementa `IIoTDeviceRepository` y gestiona la persistencia de los dispositivos registrados.

Sus principales operaciones son:

```
save(IoTDevice)
findById(DeviceId)
findByEquipmentId(EquipmentId)
update(IoTDevice)
exists(DeviceId)
```

### Persistence Context

**IoTDeviceDbContext** administra el acceso a los datos del bounded context.

Gestiona principalmente:

```
IoTDevice
DeviceConfiguration
```

### Persistence Entities

**IoTDeviceEntity**

```
IoTDeviceEntity
- Id
- EquipmentId
- Status
- ConnectivityStatus
- LastSeenAt
- CreatedAt
- UpdatedAt
```

**DeviceConfigurationEntity**

```
DeviceConfigurationEntity
- Id
- DeviceId
- ConfigurationData
- UpdatedAt
```

### Persistence Mappers

**IoTDevicePersistenceMapper** transforma entre `IoTDevice` y `IoTDeviceEntity`.

**DeviceConfigurationPersistenceMapper** transforma entre `DeviceConfiguration` y `DeviceConfigurationEntity`.

### Connectivity Monitoring

**DeviceConnectivityMonitor** evalúa periódicamente la última comunicación registrada por cada dispositivo y determina si debe considerarse conectado o desconectado.

Cuando detecta un cambio de estado, solicita la actualización correspondiente mediante `UpdateDeviceConnectivityCommand`.

Esto resulta relevante porque ElectroLink debe detectar dispositivos que dejan de transmitir para reducir puntos ciegos en el monitoreo. README

### Device Communication

**DeviceMessageConsumer** recibe los mensajes enviados por los dispositivos IoT y obtiene la información necesaria para identificar al dispositivo y actualizar su actividad.

La interpretación de las mediciones eléctricas no pertenece a este bounded context, sino a **Electrical Monitoring**. Aquí únicamente se mantiene el estado y disponibilidad del dispositivo.

### Event Publishing

**IoTDeviceEventPublisher** publica los eventos relevantes generados por este contexto:

```
DeviceRegistered
DeviceLinkedToEquipment
DeviceConfigured
DeviceConnected
DeviceDisconnected
```

Estos eventos permiten comunicar cambios del dispositivo sin exponer directamente su modelo interno.

### Configurations

**IoTDeviceEntityConfiguration** define el mapeo relacional del dispositivo.

**DeviceConfigurationEntityConfiguration** define la relación entre el dispositivo y su configuración.

### Clases de la Infrastructure Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `IoTDeviceRepository` | Repository | Implementa la persistencia de dispositivos IoT. | Infrastructure |
| `IoTDeviceDbContext` | Persistence Context | Gestiona los datos del bounded context. | Infrastructure |
| `IoTDeviceEntity` | Persistence Entity | Representa un dispositivo almacenado. | Infrastructure |
| `DeviceConfigurationEntity` | Persistence Entity | Representa la configuración persistida. | Infrastructure |
| `IoTDevicePersistenceMapper` | Mapper | Convierte entre dominio y persistencia del dispositivo. | Infrastructure |
| `DeviceConfigurationPersistenceMapper` | Mapper | Convierte entre configuración de dominio y persistencia. | Infrastructure |
| `DeviceConnectivityMonitor` | Infrastructure Service | Evalúa el estado de conectividad de los dispositivos. | Infrastructure |
| `DeviceMessageConsumer` | Message Consumer | Recibe mensajes enviados por los dispositivos IoT. | Infrastructure |
| `IoTDeviceEventPublisher` | Event Publisher | Publica eventos del bounded context. | Infrastructure |
| `IoTDeviceEntityConfiguration` | Persistence Configuration | Define el mapeo del dispositivo. | Infrastructure |
| `DeviceConfigurationEntityConfiguration` | Persistence Configuration | Define el mapeo de su configuración. | Infrastructure |

### 5.5.5 Bounded Context Software Architecture Component Level Diagrams.

El diagrama representa los componentes responsables del registro, configuración, vinculación y seguimiento de conectividad de los dispositivos IoT. El contexto mantiene relación con Store & Electrical Asset Management para identificar los equipos disponibles y con Electrical Monitoring para permitir el procesamiento posterior de la información proveniente de los dispositivos.

![](assets-emergentes/C4Diagrams/IoTDeviceManagementComponentDiagram.png)

#### 5.5.6.1. Bounded Context Domain Layer Class Diagram

![](assets-emergentes/ClassDiagrams/IoTUML.png)

#### 5.5.6.2. Bounded Context Database Design Diagram

![](assets-emergentes/DatabaseDiagram/Database-IoT.png)

## 5.6. Electrical Monitoring Bounded Context

El bounded context **Electrical Monitoring** recibe y valida las mediciones eléctricas provenientes de los dispositivos IoT, evalúa el estado de los equipos y detecta condiciones anómalas o umbrales excedidos. Esta responsabilidad está definida explícitamente en la documentación actual de ElectroLink. README

En el Event Storming actual aparecen como elementos principales `ReceiveMeasurement`, `ValidateMeasurement`, `DetectAnomaly`, `Measurement`, `ElectricalMeasurement`, `ThresholdExceeded` y `AnomalyDetected`.

### 5.6.1. Domain Layer

La **Domain Layer** concentra las reglas relacionadas con las mediciones eléctricas, su validación y la evaluación de condiciones de riesgo.

### Aggregate Root

**ElectricalMonitoring** es el aggregate root principal. Representa el estado de monitoreo asociado a un dispositivo o equipo y coordina la evaluación de las mediciones recibidas.

Sus principales responsabilidades son:

-   registrar mediciones válidas;
-   evaluar las mediciones frente a los umbrales configurados;
-   detectar condiciones anómalas;
-   mantener el estado actual del monitoreo.

### Entity

**ElectricalMeasurement** representa una medición eléctrica recibida desde un dispositivo IoT.

Contiene los valores necesarios para evaluar el comportamiento eléctrico y térmico del equipo.

### Value Objects

**MonitoringId** identifica una instancia de monitoreo.

**DeviceId** identifica el dispositivo que originó la medición.

**EquipmentId** identifica el equipo monitoreado.

**MeasurementValue** representa un valor medido junto con su unidad.

**Threshold** representa los límites configurados utilizados para determinar si una medición se encuentra dentro de los valores permitidos.

**MeasurementTimestamp** representa el instante en que se registró la medición.

La documentación del proyecto contempla variables como corriente, voltaje, temperatura y consumo energético dentro de la telemetría eléctrica. README

### Enumerations

**MeasurementType** identifica el tipo de medición:

```
CURRENT
VOLTAGE
TEMPERATURE
POWER
ENERGY
RESIDUAL_CURRENT
```

**MonitoringStatus** representa el estado calculado del equipo:

```
NORMAL
WARNING
CRITICAL
```

Esta clasificación es coherente con el modelo de semáforo utilizado en ElectroLink para representar estados seguros, preventivos y críticos. README

### Repository Interfaces

**IMonitoringRepository** define las operaciones necesarias para mantener el estado del monitoreo.

```
save(ElectricalMonitoring)
findByEquipmentId(EquipmentId)
update(ElectricalMonitoring)
```

**IMeasurementRepository** define las operaciones de persistencia y consulta de las mediciones.

```
save(ElectricalMeasurement)
findByDeviceId(DeviceId)
findByEquipmentId(EquipmentId)
findLatestByEquipmentId(EquipmentId)
```

### Domain Services

**MeasurementValidationService** valida que las mediciones recibidas sean consistentes antes de ser procesadas.

```
validate(ElectricalMeasurement)
isValidRange(ElectricalMeasurement)
```

**ThresholdEvaluationService** compara una medición con los límites configurados.

```
evaluate(ElectricalMeasurement, Threshold)
isExceeded(ElectricalMeasurement, Threshold)
```

**AnomalyDetectionService** determina si las mediciones representan un comportamiento anómalo del equipo.

```
detectAnomaly(ElectricalMeasurement)
determineMonitoringStatus(ElectricalMeasurement)
```

### Eventos del dominio

Los eventos principales son:

```
MeasurementReceived
MeasurementValidated
ThresholdExceeded
AnomalyDetected
```

`ThresholdExceeded` y `AnomalyDetected` son especialmente importantes, ya que permiten que **Alert Management** genere las alertas correspondientes sin acoplar directamente ambos bounded contexts.

### Clases de la Domain Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `ElectricalMonitoring` | Aggregate Root | Gestiona el estado de monitoreo de un equipo. | Domain |
| `ElectricalMeasurement` | Entity | Representa una medición eléctrica o térmica recibida. | Domain |
| `MonitoringId` | Value Object | Identifica una instancia de monitoreo. | Domain |
| `DeviceId` | Value Object | Identifica el dispositivo de origen. | Domain |
| `EquipmentId` | Value Object | Identifica el equipo monitoreado. | Domain |
| `MeasurementValue` | Value Object | Representa un valor medido y su unidad. | Domain |
| `Threshold` | Value Object | Representa los límites de evaluación. | Domain |
| `MeasurementTimestamp` | Value Object | Representa el instante de la medición. | Domain |
| `MeasurementType` | Enumeration | Define el tipo de medición. | Domain |
| `MonitoringStatus` | Enumeration | Define el estado resultante del monitoreo. | Domain |
| `IMonitoringRepository` | Repository Interface | Define la persistencia del estado de monitoreo. | Domain |
| `IMeasurementRepository` | Repository Interface | Define la persistencia y consulta de mediciones. | Domain |
| `MeasurementValidationService` | Domain Service | Valida las mediciones recibidas. | Domain |
| `ThresholdEvaluationService` | Domain Service | Evalúa las mediciones frente a umbrales. | Domain |
| `AnomalyDetectionService` | Domain Service | Detecta comportamientos anómalos. | Domain |

## 5.6.2. Interface Layer

La **Interface Layer** del bounded context **Electrical Monitoring** recibe las mediciones provenientes de los dispositivos IoT y expone las consultas relacionadas con el estado eléctrico de los equipos.

### Controllers

**ElectricalMonitoringController** gestiona las operaciones de consulta del monitoreo eléctrico.

Sus principales responsabilidades son:

-   consultar el estado actual de un equipo;
-   consultar la última medición registrada;
-   consultar el historial reciente de mediciones.

**MeasurementController** recibe y procesa las mediciones enviadas hacia el bounded context.

Sus responsabilidades son:

-   recibir nuevas mediciones;
-   validar la estructura de la solicitud;
-   delegar el procesamiento hacia la Application Layer.

### Request DTOs

**ReceiveMeasurementRequest**

```
ReceiveMeasurementRequest
- deviceId
- equipmentId
- measurementType
- value
- unit
- timestamp
```

### Response DTOs

**MonitoringStatusResponse**

```
MonitoringStatusResponse
- equipmentId
- monitoringStatus
- lastMeasurementAt
```

**ElectricalMeasurementResponse**

```
ElectricalMeasurementResponse
- deviceId
- equipmentId
- measurementType
- value
- unit
- timestamp
```

**MeasurementHistoryResponse**

```
MeasurementHistoryResponse
- equipmentId
- measurements
```

### Assemblers

Se consideran los siguientes assemblers:

```
ReceiveMeasurementCommandFromRequestAssembler
MonitoringStatusResponseAssembler
ElectricalMeasurementResponseAssembler
MeasurementHistoryResponseAssembler
```

Estos componentes convierten las solicitudes recibidas en commands y transforman los resultados de aplicación en respuestas para los consumidores del bounded context.

### Consumers

Debido a que las mediciones se originan en dispositivos IoT, la capa de interfaz también contempla un componente encargado de recibir dichos mensajes.

**MeasurementConsumer** recibe la información proveniente de los dispositivos y la transforma en una solicitud compatible con el procesamiento de `ReceiveMeasurement`.

La documentación actual de ElectroLink establece que la solución debe recibir continuamente información de sensores IoT y procesar variables como corriente, voltaje y temperatura. README

### Clases de la Interface Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `ElectricalMonitoringController` | Controller | Gestiona las consultas relacionadas con el monitoreo eléctrico. | Interface |
| `MeasurementController` | Controller | Recibe mediciones enviadas al bounded context. | Interface |
| `MeasurementConsumer` | Consumer | Recibe mensajes de medición provenientes de dispositivos IoT. | Interface |
| `ReceiveMeasurementRequest` | Request DTO | Contiene los datos de una medición recibida. | Interface |
| `MonitoringStatusResponse` | Response DTO | Representa el estado actual de monitoreo de un equipo. | Interface |
| `ElectricalMeasurementResponse` | Response DTO | Representa una medición eléctrica procesada. | Interface |
| `MeasurementHistoryResponse` | Response DTO | Representa el historial de mediciones de un equipo. | Interface |
| `ReceiveMeasurementCommandFromRequestAssembler` | Assembler | Convierte una solicitud de medición en un command. | Interface |
| `MonitoringStatusResponseAssembler` | Assembler | Construye la respuesta del estado de monitoreo. | Interface |
| `ElectricalMeasurementResponseAssembler` | Assembler | Construye la respuesta de una medición. | Interface |
| `MeasurementHistoryResponseAssembler` | Assembler | Construye la respuesta del historial de mediciones. | Interface |

## 5.6.3. Application Layer

La **Application Layer** del bounded context **Electrical Monitoring** coordina los casos de uso relacionados con la recepción, validación y evaluación de mediciones eléctricas, además de la detección de umbrales excedidos y anomalías.

### Commands

**ReceiveMeasurementCommand**

```
ReceiveMeasurementCommand
- deviceId
- equipmentId
- measurementType
- value
- unit
- timestamp
```

**ValidateMeasurementCommand**

```
ValidateMeasurementCommand
- measurementId
```

**EvaluateMeasurementCommand**

```
EvaluateMeasurementCommand
- measurementId
- equipmentId
```

### Command Handlers

**ReceiveMeasurementCommandHandler** registra una nueva medición proveniente de un dispositivo IoT y genera `MeasurementReceived`.

**ValidateMeasurementCommandHandler** verifica la consistencia de la medición mediante `MeasurementValidationService`. Si la medición es válida, genera `MeasurementValidated`.

**EvaluateMeasurementCommandHandler** recupera la medición y los umbrales correspondientes al equipo, ejecuta la evaluación y determina el estado de monitoreo.

Durante este proceso puede generar:

```
ThresholdExceeded
AnomalyDetected
```

Estos eventos permiten que **Alert Management** continúe el flujo sin acoplar directamente la lógica de alertas con el procesamiento de mediciones.

### Queries

**GetMonitoringStatusQuery**

```
GetMonitoringStatusQuery
- equipmentId
```

**GetLatestMeasurementQuery**

```
GetLatestMeasurementQuery
- equipmentId
```

**GetMeasurementHistoryQuery**

```
GetMeasurementHistoryQuery
- equipmentId
- from
- to
```

### Query Handlers

**GetMonitoringStatusQueryHandler** recupera el estado actual de monitoreo del equipo.

**GetLatestMeasurementQueryHandler** obtiene la medición más reciente registrada.

**GetMeasurementHistoryQueryHandler** recupera las mediciones almacenadas dentro de un periodo determinado.

### Event Handling

**DeviceConnectedEventHandler** recibe `DeviceConnected` desde **IoT Device Management** y habilita el procesamiento de las mediciones provenientes del dispositivo.

**DeviceDisconnectedEventHandler** recibe `DeviceDisconnected` y actualiza el estado de monitoreo para reflejar que el dispositivo dejó de transmitir.

### Flujo de aplicación

El flujo principal puede resumirse de la siguiente manera:

```
ReceiveMeasurementCommand
        ↓
ReceiveMeasurementCommandHandler
        ↓
MeasurementValidationService
        ↓
MeasurementValidated
        ↓
ThresholdEvaluationService
        ↓
AnomalyDetectionService
        ↓
ThresholdExceeded / AnomalyDetected
```

Este flujo responde a la responsabilidad del contexto de recibir información de sensores, validar las mediciones y detectar condiciones que puedan representar riesgos eléctricos u operativos. README

### Clases de la Application Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `ReceiveMeasurementCommand` | Command | Solicita registrar una nueva medición. | Application |
| `ValidateMeasurementCommand` | Command | Solicita validar una medición registrada. | Application |
| `EvaluateMeasurementCommand` | Command | Solicita evaluar la medición frente a las reglas del dominio. | Application |
| `ReceiveMeasurementCommandHandler` | Command Handler | Coordina la recepción y registro de mediciones. | Application |
| `ValidateMeasurementCommandHandler` | Command Handler | Coordina la validación de mediciones. | Application |
| `EvaluateMeasurementCommandHandler` | Command Handler | Coordina la evaluación de umbrales y anomalías. | Application |
| `GetMonitoringStatusQuery` | Query | Consulta el estado actual de un equipo. | Application |
| `GetLatestMeasurementQuery` | Query | Consulta la medición más reciente. | Application |
| `GetMeasurementHistoryQuery` | Query | Consulta el historial de mediciones. | Application |
| `GetMonitoringStatusQueryHandler` | Query Handler | Recupera el estado actual de monitoreo. | Application |
| `GetLatestMeasurementQueryHandler` | Query Handler | Recupera la última medición registrada. | Application |
| `GetMeasurementHistoryQueryHandler` | Query Handler | Recupera mediciones dentro de un periodo. | Application |
| `DeviceConnectedEventHandler` | Event Handler | Recibe la conexión de un dispositivo IoT. | Application |
| `DeviceDisconnectedEventHandler` | Event Handler | Gestiona la desconexión de un dispositivo IoT. | Application |

## 5.6.4. Infrastructure Layer

La **Infrastructure Layer** del bounded context **Electrical Monitoring** implementa la persistencia de las mediciones y estados de monitoreo, además de los mecanismos necesarios para recibir telemetría y publicar los eventos detectados por el dominio.

### Repository Implementations

**MonitoringRepository** implementa `IMonitoringRepository` y gestiona la persistencia del estado actual de monitoreo de cada equipo.

```
save(ElectricalMonitoring)
findByEquipmentId(EquipmentId)
update(ElectricalMonitoring)
```

**MeasurementRepository** implementa `IMeasurementRepository` y administra el almacenamiento y consulta de las mediciones recibidas.

```
save(ElectricalMeasurement)
findByDeviceId(DeviceId)
findByEquipmentId(EquipmentId)
findLatestByEquipmentId(EquipmentId)
```

### Persistence Context

**ElectricalMonitoringDbContext** administra el acceso a los datos del bounded context.

Gestiona principalmente:

```
ElectricalMonitoring
ElectricalMeasurement
Threshold
```

### Persistence Entities

**ElectricalMonitoringEntity**

```
ElectricalMonitoringEntity
- Id
- EquipmentId
- Status
- LastMeasurementAt
- CreatedAt
- UpdatedAt
```

**ElectricalMeasurementEntity**

```
ElectricalMeasurementEntity
- Id
- DeviceId
- EquipmentId
- MeasurementType
- Value
- Unit
- MeasuredAt
- CreatedAt
```

**ThresholdEntity**

```
ThresholdEntity
- Id
- EquipmentId
- MeasurementType
- WarningLimit
- CriticalLimit
- UpdatedAt
```

### Persistence Mappers

**ElectricalMonitoringPersistenceMapper** transforma entre `ElectricalMonitoring` y `ElectricalMonitoringEntity`.

**ElectricalMeasurementPersistenceMapper** transforma entre `ElectricalMeasurement` y `ElectricalMeasurementEntity`.

**ThresholdPersistenceMapper** transforma entre `Threshold` y `ThresholdEntity`.

### Telemetry Reception

**TelemetryMessageConsumer** recibe los mensajes provenientes de los dispositivos o gateway IoT y los transforma en solicitudes compatibles con `ReceiveMeasurementCommand`.

Su responsabilidad se limita a la recepción y adaptación de la telemetría; las reglas de validación y evaluación permanecen en las capas Application y Domain.

### Threshold Configuration Access

**ThresholdProvider** obtiene los umbrales configurados para cada equipo y tipo de medición, permitiendo que la Application Layer ejecute la evaluación correspondiente.

Esto es relevante porque ElectroLink contempla la configuración de límites de temperatura y amperaje por equipo. README

### Event Publishing

**ElectricalMonitoringEventPublisher** publica los eventos relevantes generados por este bounded context:

```
MeasurementReceived
MeasurementValidated
ThresholdExceeded
AnomalyDetected
```

`ThresholdExceeded` y `AnomalyDetected` son consumidos posteriormente por **Alert Management** para iniciar el ciclo de gestión de alertas.

### Configurations

**ElectricalMonitoringEntityConfiguration** define el mapeo del estado de monitoreo.

**ElectricalMeasurementEntityConfiguration** define el almacenamiento de las mediciones recibidas.

**ThresholdEntityConfiguration** define la persistencia y restricciones asociadas a los umbrales.

### Clases de la Infrastructure Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `MonitoringRepository` | Repository | Implementa la persistencia del estado de monitoreo. | Infrastructure |
| `MeasurementRepository` | Repository | Implementa la persistencia y consulta de mediciones. | Infrastructure |
| `ElectricalMonitoringDbContext` | Persistence Context | Gestiona los datos del bounded context. | Infrastructure |
| `ElectricalMonitoringEntity` | Persistence Entity | Representa el estado de monitoreo almacenado. | Infrastructure |
| `ElectricalMeasurementEntity` | Persistence Entity | Representa una medición persistida. | Infrastructure |
| `ThresholdEntity` | Persistence Entity | Representa los umbrales configurados. | Infrastructure |
| `ElectricalMonitoringPersistenceMapper` | Mapper | Convierte el estado de monitoreo entre dominio y persistencia. | Infrastructure |
| `ElectricalMeasurementPersistenceMapper` | Mapper | Convierte las mediciones entre dominio y persistencia. | Infrastructure |
| `ThresholdPersistenceMapper` | Mapper | Convierte los umbrales entre dominio y persistencia. | Infrastructure |
| `TelemetryMessageConsumer` | Message Consumer | Recibe telemetría proveniente de dispositivos IoT. | Infrastructure |
| `ThresholdProvider` | Infrastructure Service | Recupera los límites configurados por equipo. | Infrastructure |
| `ElectricalMonitoringEventPublisher` | Event Publisher | Publica eventos del bounded context. | Infrastructure |
| `ElectricalMonitoringEntityConfiguration` | Persistence Configuration | Define el mapeo del monitoreo. | Infrastructure |
| `ElectricalMeasurementEntityConfiguration` | Persistence Configuration | Define el mapeo de mediciones. | Infrastructure |
| `ThresholdEntityConfiguration` | Persistence Configuration | Define el mapeo de umbrales. | Infrastructure |

### 5.6.5 Bounded Context Software Architecture Component Level Diagrams.

El diagrama representa el flujo desde la recepción de telemetría hasta la validación y evaluación de las mediciones. Cuando se detecta una condición fuera de los límites establecidos, se publican `ThresholdExceeded`  o `AnomalyDetected`  para **Alert Management**.

![](assets-emergentes/C4Diagrams/ElectricalMonitoringComponentDiagram.png)

#### 5.6.5.1. Bounded Context Domain Layer Class Diagram

![](assets-emergentes/ClassDiagrams/ElectricalUMLDiagram.png)

#### 5.6.5.2. Bounded Context Database Design Diagram

![](assets-emergentes/DatabaseDiagram/ElectricalDatabase.png)

## 5.7. Alert Management Bounded Context

El bounded context **Alert Management** se encarga de crear, clasificar y gestionar el ciclo de vida de las alertas generadas automática o manualmente dentro de ElectroLink. README

En el Event Storming actual aparecen como elementos principales `Alert`, `ManualAlert`, `AlertCreated`, `CriticalAlertCreated`, `NonCriticalAlertCreated`, `AlertAcknowledged` y `AlertResolved`. Además, este contexto recibe `ThresholdExceeded` y `AnomalyDetected`provenientes de **Electrical Monitoring**.

### 5.7.1. Domain Layer

La **Domain Layer** concentra las reglas relacionadas con la creación, clasificación, reconocimiento y resolución de las alertas.

### Aggregate Root

**Alert** es el aggregate root principal del bounded context. Representa una condición de riesgo o situación anómala que requiere seguimiento dentro de ElectroLink.

Sus principales responsabilidades son:

-   crear una alerta;
-   determinar su severidad;
-   asociarla con el equipo afectado;
-   registrar su origen;
-   marcarla como reconocida;
-   resolverla;
-   controlar las transiciones válidas de su estado.

### Value Objects

**AlertId** identifica de manera única una alerta.

**EquipmentId** identifica el equipo relacionado con la alerta.

**AlertDescription** contiene la descripción de la condición detectada.

**AlertTimestamp** representa el momento en que la alerta fue generada.

### Enumerations

**AlertSeverity** representa la clasificación de la alerta:

```
CRITICAL
NON_CRITICAL
```

Una alerta crítica corresponde a una condición que requiere atención inmediata, mientras que una alerta no crítica representa una anomalía preventiva que debe ser supervisada. Esta diferenciación forma parte del lenguaje del proyecto. README

**AlertStatus** representa el estado dentro de su ciclo de vida:

```
OPEN
ACKNOWLEDGED
RESOLVED
```

**AlertSource** permite diferenciar el origen:

```
AUTOMATIC
MANUAL
```

Esto permite que el mismo modelo represente tanto alertas generadas a partir de eventos del monitoreo como reportes creados manualmente.

### Repository Interface

**IAlertRepository** define las operaciones necesarias para persistir y consultar alertas.

```
save(Alert)
findById(AlertId)
findByEquipmentId(EquipmentId)
findByStatus(AlertStatus)
update(Alert)
```

### Domain Services

**AlertClassificationService** determina la severidad que corresponde a una condición detectada.

```
classifyAlert(Alert)
determineSeverity(Alert)
```

**AlertLifecycleService** valida las transiciones del ciclo de vida de una alerta.

```
canAcknowledge(Alert)
acknowledge(Alert)
canResolve(Alert)
resolve(Alert)
```

La clasificación resulta importante porque ElectroLink debe categorizar los eventos detectados según su nivel de severidad antes de distribuirlos hacia los mecanismos correspondientes. README

### Eventos del dominio

Los principales eventos identificados son:

```
AlertCreated
CriticalAlertCreated
NonCriticalAlertCreated
AlertAcknowledged
AlertResolved
```

`CriticalAlertCreated` y `NonCriticalAlertCreated` permiten que otros bounded contexts reaccionen de manera diferente según la severidad.

En particular, estos eventos serán utilizados posteriormente por **Notifications** para distribuir las alertas a los usuarios mediante los canales configurados.

### Integración con Electrical Monitoring

El contexto recibe principalmente:

```
ThresholdExceeded
AnomalyDetected
```

A partir de estos eventos se crea una alerta y se determina su nivel de severidad.

El flujo conceptual es:

```
ThresholdExceeded / AnomalyDetected
              ↓
         Create Alert
              ↓
     Classify Severity
          ↙       ↘
    CRITICAL    NON_CRITICAL
        ↓            ↓
CriticalAlertCreated NonCriticalAlertCreated
```

### Clases de la Domain Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `Alert` | Aggregate Root | Representa una alerta y controla su ciclo de vida. | Domain |
| `AlertId` | Value Object | Identifica de manera única una alerta. | Domain |
| `EquipmentId` | Value Object | Identifica el equipo relacionado con la alerta. | Domain |
| `AlertDescription` | Value Object | Representa la descripción de la condición detectada. | Domain |
| `AlertTimestamp` | Value Object | Representa el instante de creación de la alerta. | Domain |
| `AlertSeverity` | Enumeration | Define la severidad de la alerta. | Domain |
| `AlertStatus` | Enumeration | Define el estado de la alerta. | Domain |
| `AlertSource` | Enumeration | Define si la alerta tiene origen automático o manual. | Domain |
| `IAlertRepository` | Repository Interface | Define la persistencia y consulta de alertas. | Domain |
| `AlertClassificationService` | Domain Service | Determina la severidad de una alerta. | Domain |
| `AlertLifecycleService` | Domain Service | Gestiona las reglas de reconocimiento y resolución. | Domain |

### 5.7.2. Interface Layer

La **Interface Layer** del bounded context **Alert Management** recibe las solicitudes relacionadas con la creación manual, consulta, reconocimiento y resolución de alertas, además de exponer la información necesaria para su seguimiento.

#### Controllers

**AlertController** gestiona las operaciones principales sobre las alertas.

Sus responsabilidades son:

-   consultar alertas;
-   consultar una alerta específica;
-   reconocer una alerta;
-   resolver una alerta;
-   crear alertas manuales cuando corresponda.

#### Request DTOs

**CreateManualAlertRequest**

```
CreateManualAlertRequest
- equipmentId
- description
```

**AcknowledgeAlertRequest**

```
AcknowledgeAlertRequest
- alertId
```

**ResolveAlertRequest**

```
ResolveAlertRequest
- alertId
```

#### Response DTOs

**AlertResponse**

```
AlertResponse
- alertId
- equipmentId
- description
- severity
- status
- source
- createdAt
- acknowledgedAt
- resolvedAt
```

**AlertListResponse**

```
AlertListResponse
- alerts
```

#### Assemblers

Se consideran los siguientes assemblers:

```
CreateManualAlertCommandFromRequestAssembler
AcknowledgeAlertCommandFromRequestAssembler
ResolveAlertCommandFromRequestAssembler
AlertResponseAssembler
AlertListResponseAssembler
```

Estos componentes convierten las solicitudes recibidas en commands y transforman los resultados de aplicación en respuestas para la interfaz.

#### Event Consumers

La capa de interfaz también contempla consumidores para los eventos provenientes de **Electrical Monitoring**.

**ThresholdExceededConsumer** recibe `ThresholdExceeded` y lo transforma en una solicitud de creación de alerta.

**AnomalyDetectedConsumer** recibe `AnomalyDetected` y delega la creación y clasificación de la alerta correspondiente.

#### Clases de la Interface Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `AlertController` | Controller | Gestiona consultas y operaciones sobre alertas. | Interface |
| `ThresholdExceededConsumer` | Consumer | Recibe eventos de umbral excedido. | Interface |
| `AnomalyDetectedConsumer` | Consumer | Recibe eventos de anomalías detectadas. | Interface |
| `CreateManualAlertRequest` | Request DTO | Contiene los datos para registrar una alerta manual. | Interface |
| `AcknowledgeAlertRequest` | Request DTO | Contiene la solicitud para reconocer una alerta. | Interface |
| `ResolveAlertRequest` | Request DTO | Contiene la solicitud para resolver una alerta. | Interface |
| `AlertResponse` | Response DTO | Representa la información completa de una alerta. | Interface |
| `AlertListResponse` | Response DTO | Representa una colección de alertas. | Interface |
| `CreateManualAlertCommandFromRequestAssembler` | Assembler | Convierte una solicitud manual en un command. | Interface |
| `AcknowledgeAlertCommandFromRequestAssembler` | Assembler | Convierte la solicitud de reconocimiento en un command. | Interface |
| `ResolveAlertCommandFromRequestAssembler` | Assembler | Convierte la solicitud de resolución en un command. | Interface |
| `AlertResponseAssembler` | Assembler | Construye la respuesta de una alerta. | Interface |
| `AlertListResponseAssembler` | Assembler | Construye la respuesta de una colección de alertas. | Interface |


### 5.7.3. Application Layer

La **Application Layer** del bounded context **Alert Management** coordina los casos de uso relacionados con la creación, clasificación, reconocimiento, consulta y resolución de alertas.

#### Commands

**CreateAlertCommand**

```
CreateAlertCommand
- equipmentId
- description
- source
```

**CreateManualAlertCommand**

```
CreateManualAlertCommand
- equipmentId
- description
```

**AcknowledgeAlertCommand**

```
AcknowledgeAlertCommand
- alertId
```

**ResolveAlertCommand**

```
ResolveAlertCommand
- alertId
```

#### Command Handlers

**CreateAlertCommandHandler** crea una nueva alerta a partir de un evento proveniente del monitoreo eléctrico, determina su severidad mediante `AlertClassificationService` y genera `AlertCreated`.

Según la clasificación obtenida, también publica:

```
CriticalAlertCreated
NonCriticalAlertCreated
```

**CreateManualAlertCommandHandler** registra una alerta creada manualmente y establece su origen como `MANUAL`.

**AcknowledgeAlertCommandHandler** recupera la alerta, valida la transición mediante `AlertLifecycleService`, actualiza su estado a `ACKNOWLEDGED` y genera `AlertAcknowledged`.

**ResolveAlertCommandHandler** valida que la alerta pueda finalizar su ciclo de vida, actualiza su estado a `RESOLVED` y genera `AlertResolved`.

#### Queries

**GetAlertByIdQuery**

```
GetAlertByIdQuery
- alertId
```

**GetAlertsByEquipmentQuery**

```
GetAlertsByEquipmentQuery
- equipmentId
```

**GetAlertsByStatusQuery**

```
GetAlertsByStatusQuery
- status
```

#### Query Handlers

**GetAlertByIdQueryHandler** recupera una alerta específica.

**GetAlertsByEquipmentQueryHandler** obtiene las alertas relacionadas con un equipo.

**GetAlertsByStatusQueryHandler** recupera las alertas según su estado dentro del ciclo de vida.

#### Event Handlers

**ThresholdExceededEventHandler** recibe `ThresholdExceeded` desde **Electrical Monitoring** y genera un `CreateAlertCommand`.

**AnomalyDetectedEventHandler** recibe `AnomalyDetected` y solicita la creación y clasificación de la alerta correspondiente.

#### Flujo de aplicación

```
ThresholdExceeded / AnomalyDetected
              ↓
      Event Handler
              ↓
      CreateAlertCommand
              ↓
     CreateAlertCommandHandler
              ↓
   AlertClassificationService
          ↙           ↘
     CRITICAL      NON_CRITICAL
         ↓              ↓
CriticalAlertCreated  NonCriticalAlertCreated
```

El bounded context mantiene así separada la detección técnica de anomalías de la gestión del ciclo de vida de las alertas.

#### Clases de la Application Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `CreateAlertCommand` | Command | Solicita crear una alerta automática. | Application |
| `CreateManualAlertCommand` | Command | Solicita crear una alerta manual. | Application |
| `AcknowledgeAlertCommand` | Command | Solicita reconocer una alerta. | Application |
| `ResolveAlertCommand` | Command | Solicita resolver una alerta. | Application |
| `CreateAlertCommandHandler` | Command Handler | Coordina la creación y clasificación de alertas. | Application |
| `CreateManualAlertCommandHandler` | Command Handler | Coordina el registro de alertas manuales. | Application |
| `AcknowledgeAlertCommandHandler` | Command Handler | Coordina el reconocimiento de una alerta. | Application |
| `ResolveAlertCommandHandler` | Command Handler | Coordina la resolución de una alerta. | Application |
| `GetAlertByIdQuery` | Query | Consulta una alerta específica. | Application |
| `GetAlertsByEquipmentQuery` | Query | Consulta alertas asociadas a un equipo. | Application |
| `GetAlertsByStatusQuery` | Query | Consulta alertas según su estado. | Application |
| `GetAlertByIdQueryHandler` | Query Handler | Recupera una alerta por identificador. | Application |
| `GetAlertsByEquipmentQueryHandler` | Query Handler | Recupera alertas de un equipo. | Application |
| `GetAlertsByStatusQueryHandler` | Query Handler | Recupera alertas por estado. | Application |
| `ThresholdExceededEventHandler` | Event Handler | Procesa eventos de umbral excedido. | Application |
| `AnomalyDetectedEventHandler` | Event Handler | Procesa eventos de anomalías detectadas. | Application |

### 5.7.4. Infrastructure Layer

La **Infrastructure Layer** del bounded context **Alert Management** implementa la persistencia de las alertas, la recepción de eventos provenientes de otros contextos y la publicación de eventos relacionados con su ciclo de vida.

#### Repository Implementation

**AlertRepository** implementa `IAlertRepository` y gestiona la persistencia y consulta de las alertas.

Sus principales operaciones son:

```
save(Alert)
findById(AlertId)
findByEquipmentId(EquipmentId)
findByStatus(AlertStatus)
update(Alert)
```

#### Persistence Context

**AlertDbContext** administra el acceso a los datos del bounded context.

Gestiona principalmente:

```
Alert
```

#### Persistence Entity

**AlertEntity**

```
AlertEntity
- Id
- EquipmentId
- Description
- Severity
- Status
- Source
- CreatedAt
- AcknowledgedAt
- ResolvedAt
```

#### Persistence Mapper

**AlertPersistenceMapper** transforma entre el agregado `Alert` y `AlertEntity`.

Su responsabilidad es mantener separada la representación del dominio de la estructura utilizada para persistencia.

#### Event Consumers

**ThresholdExceededEventConsumer** recibe el evento `ThresholdExceeded` proveniente de **Electrical Monitoring** y lo deriva hacia `ThresholdExceededEventHandler`.

**AnomalyDetectedEventConsumer** recibe `AnomalyDetected` y lo deriva hacia `AnomalyDetectedEventHandler`.

Estos consumidores permiten que Alert Management responda a eventos del monitoreo sin depender directamente de la implementación interna de dicho bounded context.

#### Event Publishing

**AlertEventPublisher** publica los eventos generados durante el ciclo de vida de una alerta:

```
AlertCreated
CriticalAlertCreated
NonCriticalAlertCreated
AlertAcknowledged
AlertResolved
```

Los eventos `CriticalAlertCreated` y `NonCriticalAlertCreated` permiten que el bounded context **Notifications** determine qué información debe distribuir a los usuarios según la severidad detectada.

#### Configurations

**AlertEntityConfiguration** define el mapeo relacional de las alertas y sus restricciones de persistencia.

Entre los aspectos principales que configura se encuentran:

```
Primary Key
EquipmentId
Severity
Status
Source
CreatedAt
AcknowledgedAt
ResolvedAt
```

#### Audit Support

Debido a que ElectroLink requiere conservar registros de incidentes y acciones realizadas sobre las alertas, la infraestructura debe mantener las marcas de tiempo asociadas a su creación, reconocimiento y resolución.

Esto permite conservar el historial necesario para posteriores consultas, análisis y generación de evidencias operativas.

#### Clases de la Infrastructure Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `AlertRepository` | Repository | Implementa la persistencia y consulta de alertas. | Infrastructure |
| `AlertDbContext` | Persistence Context | Gestiona los datos del bounded context. | Infrastructure |
| `AlertEntity` | Persistence Entity | Representa una alerta almacenada. | Infrastructure |
| `AlertPersistenceMapper` | Mapper | Convierte entre el agregado de dominio y la entidad de persistencia. | Infrastructure |
| `ThresholdExceededEventConsumer` | Event Consumer | Recibe eventos de umbral excedido. | Infrastructure |
| `AnomalyDetectedEventConsumer` | Event Consumer | Recibe eventos de anomalías detectadas. | Infrastructure |
| `AlertEventPublisher` | Event Publisher | Publica los eventos generados por el bounded context. | Infrastructure |
| `AlertEntityConfiguration` | Persistence Configuration | Define el mapeo y restricciones de persistencia de las alertas. | Infrastructure |

### 5.7.5 Bounded Context Software Architecture Component Level Diagrams

El diagrama representa la recepción de `ThresholdExceeded`  y `AnomalyDetected`, la creación y clasificación de las alertas, su posterior reconocimiento o resolución y la publicación de eventos hacia **Notifications**.

![](assets-emergentes/C4Diagrams/AlertManagementComponentDiagram.png)

### 5.7.6. Bounded Context Software Architecture Code Level Diagrams
#### 5.7.6.1. Bounded Context Domain Layer Class Diagram

![](assets-emergentes/ClassDiagrams/AlertUMLClass.png)

#### 5.7.6.2. Bounded Context Database Design Diagram

![](assets-emergentes/DatabaseDiagram/Alert_Database.png)

## 5.8. Notifications Bounded Context

El bounded context **Notifications** se encarga de distribuir las alertas hacia los usuarios mediante los canales de comunicación disponibles y gestionar los reintentos cuando una entrega falla. README

En el Event Storming actual aparecen como elementos principales `Notification`, `SendNotification`, `RetryNotification`, `NotificationSent`, `NotificationDelivered` y `NotificationFailed`. Además, este contexto recibe `CriticalAlertCreated` y `NonCriticalAlertCreated` desde **Alert Management**.

### 5.8.1. Domain Layer

La **Domain Layer** concentra las reglas relacionadas con la creación, envío, estado de entrega y reintentos de las notificaciones.

### Aggregate Root

**Notification** es el aggregate root principal del bounded context. Representa un mensaje que debe ser enviado a uno o más destinatarios por un canal determinado.

Sus principales responsabilidades son:

-   crear una notificación;
-   definir su canal de envío;
-   registrar su estado;
-   controlar los intentos de entrega;
-   determinar si puede reintentarse;
-   marcarla como enviada, entregada o fallida.

### Value Objects

**NotificationId** identifica de manera única una notificación.

**RecipientId** identifica al usuario destinatario.

**NotificationContent** contiene el mensaje que será enviado.

**DeliveryAttempt** representa el número de intentos realizados.

### Enumerations

**NotificationChannel** representa el canal utilizado:

```
PUSH
SMS
EMAIL
WHATSAPP
```

La documentación del proyecto contempla preferencias configurables por WhatsApp, SMS o correo, además de notificaciones Push para alertas críticas. README

**NotificationStatus** representa el estado de entrega:

```
PENDING
SENT
DELIVERED
FAILED
```

### Repository Interface

**INotificationRepository** define las operaciones necesarias para persistir y consultar notificaciones.

```
save(Notification)
findById(NotificationId)
findPending()
findFailed()
update(Notification)
```

### Domain Services

**NotificationChannelService** determina qué canal debe utilizarse de acuerdo con las preferencias disponibles y la criticidad de la alerta.

```
selectChannel(RecipientId)
validateChannel(NotificationChannel)
```

**NotificationRetryService** controla la lógica de reintentos de entrega.

```
canRetry(Notification)
registerAttempt(Notification)
markFailed(Notification)
```

### Eventos del dominio

Los principales eventos son:

```
NotificationSent
NotificationDelivered
NotificationFailed
```

Estos eventos permiten registrar el resultado de cada intento de entrega y mantener trazabilidad sobre el proceso de comunicación.

### Integración con Alert Management

El contexto recibe principalmente:

```
CriticalAlertCreated
NonCriticalAlertCreated
```

A partir de estos eventos se crea una `Notification` y se selecciona el canal correspondiente.

El flujo principal es:

```
CriticalAlertCreated / NonCriticalAlertCreated
                ↓
        Create Notification
                ↓
          Select Channel
                ↓
        SendNotification
           ↙         ↘
       SUCCESS      FAILURE
          ↓            ↓
NotificationSent   NotificationFailed
                         ↓
                 RetryNotification
```

Para las notificaciones Push, la documentación establece el uso obligatorio de **Firebase Cloud Messaging (FCM/APNs)**. README

### Clases de la Domain Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `Notification` | Aggregate Root | Representa una notificación y controla su entrega. | Domain |
| `NotificationId` | Value Object | Identifica de manera única una notificación. | Domain |
| `RecipientId` | Value Object | Identifica al destinatario de la notificación. | Domain |
| `NotificationContent` | Value Object | Representa el contenido del mensaje. | Domain |
| `DeliveryAttempt` | Value Object | Representa los intentos de entrega realizados. | Domain |
| `NotificationChannel` | Enumeration | Define el canal de envío. | Domain |
| `NotificationStatus` | Enumeration | Define el estado de entrega. | Domain |
| `INotificationRepository` | Repository Interface | Define la persistencia y consulta de notificaciones. | Domain |
| `NotificationChannelService` | Domain Service | Determina el canal de envío aplicable. | Domain |
| `NotificationRetryService` | Domain Service | Gestiona las reglas de reintento. | Domain |

### 5.8.2. Interface Layer

La **Interface Layer** del bounded context **Notifications** recibe las solicitudes relacionadas con la consulta, envío y reintento de notificaciones, además de procesar los eventos provenientes de **Alert Management**.

### Controllers

**NotificationController** gestiona las operaciones principales sobre las notificaciones.

Sus responsabilidades son:

-   consultar una notificación;
-   consultar notificaciones por destinatario;
-   solicitar el reintento de una notificación fallida.

### Event Consumers

**CriticalAlertCreatedConsumer** recibe `CriticalAlertCreated` y transforma el evento en una solicitud de creación y envío de notificación.

**NonCriticalAlertCreatedConsumer** recibe `NonCriticalAlertCreated` y delega la generación de una notificación según las preferencias configuradas.

### Request DTOs

**RetryNotificationRequest**

```
RetryNotificationRequest
- notificationId
```

### Response DTOs

**NotificationResponse**

```
NotificationResponse
- notificationId
- recipientId
- channel
- content
- status
- attempts
- createdAt
- sentAt
- deliveredAt
```

**NotificationListResponse**

```
NotificationListResponse
- notifications
```

### Assemblers

Se consideran los siguientes assemblers:

```
RetryNotificationCommandFromRequestAssembler
NotificationResponseAssembler
NotificationListResponseAssembler
```

Estos componentes convierten las solicitudes recibidas en commands y transforman los resultados obtenidos en respuestas para la interfaz.

### Flujo de entrada por eventos

La principal entrada automática hacia este bounded context ocurre a través de eventos de alertas:

```
CriticalAlertCreated
        ↓
CriticalAlertCreatedConsumer
        ↓
CreateNotificationCommand

NonCriticalAlertCreated
        ↓
NonCriticalAlertCreatedConsumer
        ↓
CreateNotificationCommand
```

La selección del canal no se realiza directamente en esta capa, sino que se delega hacia las capas Application y Domain, donde se consideran las preferencias del usuario.

### Clases de la Interface Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `NotificationController` | Controller | Gestiona consultas y reintentos de notificaciones. | Interface |
| `CriticalAlertCreatedConsumer` | Consumer | Recibe eventos de alertas críticas. | Interface |
| `NonCriticalAlertCreatedConsumer` | Consumer | Recibe eventos de alertas no críticas. | Interface |
| `RetryNotificationRequest` | Request DTO | Contiene la solicitud de reintento de una notificación. | Interface |
| `NotificationResponse` | Response DTO | Representa la información de una notificación. | Interface |
| `NotificationListResponse` | Response DTO | Representa una colección de notificaciones. | Interface |
| `RetryNotificationCommandFromRequestAssembler` | Assembler | Convierte una solicitud de reintento en un command. | Interface |
| `NotificationResponseAssembler` | Assembler | Construye la respuesta de una notificación. | Interface |
| `NotificationListResponseAssembler` | Assembler | Construye la respuesta de una colección de notificaciones. | Interface |

### 5.8.3. Application Layer

La **Application Layer** del bounded context **Notifications** coordina los casos de uso relacionados con la creación, envío, consulta y reintento de notificaciones generadas a partir de las alertas del sistema.

### Commands

**CreateNotificationCommand**

```
CreateNotificationCommand
- alertId
- recipientId
- severity
- content
```

**SendNotificationCommand**

```
SendNotificationCommand
- notificationId
```

**RetryNotificationCommand**

```
RetryNotificationCommand
- notificationId
```

### Command Handlers

**CreateNotificationCommandHandler** crea una nueva notificación a partir de una alerta recibida, determina el canal correspondiente y registra la notificación con estado `PENDING`.

**SendNotificationCommandHandler** coordina el envío de la notificación mediante el canal seleccionado. Según el resultado, actualiza su estado y genera `NotificationSent`, `NotificationDelivered` o `NotificationFailed`.

**RetryNotificationCommandHandler** verifica mediante `NotificationRetryService` si una notificación fallida puede volver a enviarse y, de ser válido, registra un nuevo intento.

### Queries

**GetNotificationByIdQuery**

```
GetNotificationByIdQuery
- notificationId
```

**GetNotificationsByRecipientQuery**

```
GetNotificationsByRecipientQuery
- recipientId
```

**GetFailedNotificationsQuery**

```
GetFailedNotificationsQuery
```

### Query Handlers

**GetNotificationByIdQueryHandler** recupera una notificación específica.

**GetNotificationsByRecipientQueryHandler** obtiene las notificaciones asociadas a un destinatario.

**GetFailedNotificationsQueryHandler** recupera las notificaciones que no pudieron entregarse correctamente.

### Event Handlers

**CriticalAlertCreatedEventHandler** recibe `CriticalAlertCreated` desde **Alert Management** y genera `CreateNotificationCommand` con prioridad crítica.

**NonCriticalAlertCreatedEventHandler** recibe `NonCriticalAlertCreated` y genera una notificación con el tratamiento correspondiente.

### Flujo de aplicación

```
CriticalAlertCreated / NonCriticalAlertCreated
                 ↓
          Event Handler
                 ↓
     CreateNotificationCommand
                 ↓
  CreateNotificationCommandHandler
                 ↓
    NotificationChannelService
                 ↓
       SendNotificationCommand
                 ↓
    SendNotificationCommandHandler
          ↙               ↘
      SUCCESS            FAILURE
         ↓                  ↓
NotificationSent     NotificationFailed
                           ↓
               RetryNotificationCommand
```

La selección del canal considera las preferencias definidas por el usuario en **Profiles & Preferences**, mientras que la entrega Push debe integrarse posteriormente con FCM/APNs según las restricciones del proyecto. README

### Clases de la Application Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `CreateNotificationCommand` | Command | Solicita crear una notificación a partir de una alerta. | Application |
| `SendNotificationCommand` | Command | Solicita enviar una notificación pendiente. | Application |
| `RetryNotificationCommand` | Command | Solicita reintentar una notificación fallida. | Application |
| `CreateNotificationCommandHandler` | Command Handler | Coordina la creación y selección del canal. | Application |
| `SendNotificationCommandHandler` | Command Handler | Coordina el envío y actualización del estado. | Application |
| `RetryNotificationCommandHandler` | Command Handler | Coordina el reintento de entrega. | Application |
| `GetNotificationByIdQuery` | Query | Consulta una notificación específica. | Application |
| `GetNotificationsByRecipientQuery` | Query | Consulta notificaciones por destinatario. | Application |
| `GetFailedNotificationsQuery` | Query | Consulta notificaciones fallidas. | Application |
| `GetNotificationByIdQueryHandler` | Query Handler | Recupera una notificación. | Application |
| `GetNotificationsByRecipientQueryHandler` | Query Handler | Recupera notificaciones del destinatario. | Application |
| `GetFailedNotificationsQueryHandler` | Query Handler | Recupera notificaciones con estado fallido. | Application |
| `CriticalAlertCreatedEventHandler` | Event Handler | Procesa alertas críticas. | Application |
| `NonCriticalAlertCreatedEventHandler` | Event Handler | Procesa alertas no críticas. | Application |

### 5.8.4. Infrastructure Layer

La **Infrastructure Layer** del bounded context **Notifications** implementa la persistencia de las notificaciones, la integración con proveedores externos de mensajería y los mecanismos necesarios para procesar eventos y reintentar entregas fallidas.

### Repository Implementation

**NotificationRepository** implementa `INotificationRepository` y administra la persistencia y consulta de las notificaciones.

```
save(Notification)
findById(NotificationId)
findPending()
findFailed()
update(Notification)
```

### Persistence Context

**NotificationDbContext** administra el acceso a los datos del bounded context.

Gestiona principalmente:

```
Notification
```

### Persistence Entity

**NotificationEntity**

```
NotificationEntity
- Id
- AlertId
- RecipientId
- Channel
- Content
- Status
- Attempts
- CreatedAt
- SentAt
- DeliveredAt
- UpdatedAt
```

### Persistence Mapper

**NotificationPersistenceMapper** transforma entre el agregado `Notification` y `NotificationEntity`.

Su responsabilidad es mantener separada la representación del dominio de la estructura utilizada para persistencia.

### External Notification Providers

La infraestructura implementa adaptadores para los canales utilizados por ElectroLink.

**PushNotificationProvider** gestiona el envío de notificaciones Push mediante **Firebase Cloud Messaging (FCM/APNs)**, integración obligatoria definida por el proyecto. README

**SmsNotificationProvider** gestiona el envío de mensajes SMS.

**EmailNotificationProvider** gestiona el envío de notificaciones por correo electrónico.

**WhatsAppNotificationProvider** gestiona el envío mediante WhatsApp cuando este canal se encuentra configurado para el usuario.

Estos proveedores implementan una interfaz común que permite que la Application Layer solicite el envío sin depender de una implementación específica.

### Notification Provider Interface

**INotificationProvider** define el contrato utilizado por los proveedores externos.

```
send(Notification)
supports(NotificationChannel)
```

### Notification Dispatcher

**NotificationDispatcher** selecciona el proveedor correspondiente según `NotificationChannel` y ejecuta la entrega.

```
dispatch(Notification)
```

De esta forma, la selección técnica del proveedor permanece en infraestructura, mientras que la decisión del canal continúa siendo responsabilidad del dominio y la aplicación.

### Event Consumers

**CriticalAlertCreatedEventConsumer** recibe `CriticalAlertCreated` desde **Alert Management** y lo dirige hacia `CriticalAlertCreatedEventHandler`.

**NonCriticalAlertCreatedEventConsumer** recibe `NonCriticalAlertCreated` y lo dirige hacia `NonCriticalAlertCreatedEventHandler`.

### Retry Processing

**NotificationRetryProcessor** identifica notificaciones con estado `FAILED` que pueden reintentarse y ejecuta nuevamente el proceso de envío.

```
processFailedNotifications()
retry(Notification)
```

Este componente utiliza las reglas definidas por `NotificationRetryService`, evitando que la infraestructura determine por sí misma cuándo un reintento es válido.

### Event Publishing

**NotificationEventPublisher** publica los eventos generados durante el proceso de entrega:

```
NotificationSent
NotificationDelivered
NotificationFailed
```

### Configurations

**NotificationEntityConfiguration** define el mapeo relacional de las notificaciones.

Entre los principales campos configurados se encuentran:

```
Id
AlertId
RecipientId
Channel
Status
Attempts
CreatedAt
SentAt
DeliveredAt
```

### Clases de la Infrastructure Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `NotificationRepository` | Repository | Implementa la persistencia y consulta de notificaciones. | Infrastructure |
| `NotificationDbContext` | Persistence Context | Gestiona los datos del bounded context. | Infrastructure |
| `NotificationEntity` | Persistence Entity | Representa una notificación almacenada. | Infrastructure |
| `NotificationPersistenceMapper` | Mapper | Convierte entre dominio y persistencia. | Infrastructure |
| `INotificationProvider` | Provider Interface | Define el contrato común para los proveedores de envío. | Infrastructure |
| `PushNotificationProvider` | External Provider | Gestiona notificaciones Push mediante FCM/APNs. | Infrastructure |
| `SmsNotificationProvider` | External Provider | Gestiona el envío de SMS. | Infrastructure |
| `EmailNotificationProvider` | External Provider | Gestiona el envío de correos electrónicos. | Infrastructure |
| `WhatsAppNotificationProvider` | External Provider | Gestiona el envío mediante WhatsApp. | Infrastructure |
| `NotificationDispatcher` | Infrastructure Service | Selecciona y ejecuta el proveedor correspondiente. | Infrastructure |
| `CriticalAlertCreatedEventConsumer` | Event Consumer | Recibe eventos de alertas críticas. | Infrastructure |
| `NonCriticalAlertCreatedEventConsumer` | Event Consumer | Recibe eventos de alertas no críticas. | Infrastructure |
| `NotificationRetryProcessor` | Background Processor | Procesa reintentos de notificaciones fallidas. | Infrastructure |
| `NotificationEventPublisher` | Event Publisher | Publica eventos de entrega de notificaciones. | Infrastructure |
| `NotificationEntityConfiguration` | Persistence Configuration | Define el mapeo y restricciones de persistencia. | Infrastructure |

### 5.8.5 Bounded Context Software Architecture Component Level Diagrams.

El diagrama representa el flujo desde los eventos generados por Alert Management hasta la selección del canal, envío de la notificación, persistencia del resultado y posible reintento.

![](assets-emergentes/C4Diagrams/NotificationsComponentDiagram.png)

### 5.8.6. Bounded Context Software Architecture Code Level Diagrams
#### 5.8.6.1. Bounded Context Domain Layer Class Diagram

![](assets-emergentes/ClassDiagrams/Notification_Class.png)

#### 5.8.6.2. Bounded Context Database Design Diagram

![](assets-emergentes/DatabaseDiagram/notifications-database.png)

## 5.9. Energy & Maintenance Management Bounded Context

El bounded context **Energy & Maintenance Management** se encarga de registrar y analizar el consumo energético, calcular costos y gestionar las solicitudes y actividades de mantenimiento asociadas a los equipos eléctricos de ElectroLink. README

En el Event Storming actual aparecen como elementos principales `EnergyConsumption`, `CalculateEnergyCost`, `MaintenanceRequest`, `ScheduleMaintenance`, `CompleteMaintenance`, `EnergyConsumptionRecorded`, `MaintenanceRequested`, `MaintenanceScheduled` y `MaintenanceCompleted`.

### 5.9.1. Domain Layer

La **Domain Layer** concentra las reglas relacionadas con el registro de consumo energético, cálculo de costos y ciclo de vida de las actividades de mantenimiento.

### Aggregate Roots

**EnergyConsumption** representa el consumo energético registrado para un equipo durante un periodo determinado.

Sus principales responsabilidades son:

-   registrar el consumo de un equipo;
-   mantener el periodo asociado;
-   calcular el costo energético;
-   conservar el valor registrado en kWh.

**MaintenanceRequest** representa una solicitud de mantenimiento asociada a un equipo.

Sus responsabilidades son:

-   registrar una solicitud;
-   definir su prioridad;
-   programar una fecha de mantenimiento;
-   actualizar su estado;
-   registrar su finalización.

### Value Objects

**EnergyConsumptionId** identifica un registro de consumo energético.

**MaintenanceRequestId** identifica una solicitud de mantenimiento.

**EquipmentId** identifica el equipo relacionado.

**EnergyValue** representa la cantidad de energía consumida.

```
EnergyValue
- value
- unit
```

Para este contexto la unidad principal utilizada es `kWh`, ya que ElectroLink debe permitir consultar el consumo energético por equipo. README

**EnergyCost** representa el costo calculado a partir del consumo.

```
EnergyCost
- amount
- currency
```

La moneda considerada para la gestión de costos es `PEN`, de acuerdo con los requerimientos del proyecto. README

**ConsumptionPeriod** representa el intervalo asociado al registro energético.

```
ConsumptionPeriod
- startDate
- endDate
```

**MaintenanceDescription** contiene el detalle de la actividad requerida.

**MaintenanceSchedule** representa la fecha programada para realizar el mantenimiento.

### Enumerations

**MaintenanceStatus**

```
REQUESTED
SCHEDULED
COMPLETED
```

**MaintenancePriority**

```
LOW
MEDIUM
HIGH
```

La prioridad permite distinguir actividades preventivas de aquellas que requieren una intervención más próxima.

### Repository Interfaces

**IEnergyConsumptionRepository**

```
save(EnergyConsumption)
findById(EnergyConsumptionId)
findByEquipmentId(EquipmentId)
findByPeriod(ConsumptionPeriod)
```

**IMaintenanceRequestRepository**

```
save(MaintenanceRequest)
findById(MaintenanceRequestId)
findByEquipmentId(EquipmentId)
findByStatus(MaintenanceStatus)
update(MaintenanceRequest)
```

### Domain Services

**EnergyCostCalculationService** calcula el costo asociado al consumo energético.

```
calculateCost(EnergyValue, Decimal tariff) EnergyCost
```

Esta responsabilidad está alineada con la necesidad de mostrar consumo en kWh y su costo asociado en soles. README

**MaintenanceSchedulingService** valida la programación de una actividad de mantenimiento.

```
canSchedule(MaintenanceRequest)
schedule(MaintenanceRequest, MaintenanceSchedule)
```

**MaintenanceCompletionService** controla la finalización de una actividad.

```
canComplete(MaintenanceRequest)
complete(MaintenanceRequest)
```

### Eventos del dominio

Los eventos principales son:

```
EnergyConsumptionRecorded
MaintenanceRequested
MaintenanceScheduled
MaintenanceCompleted
```

Estos eventos permiten comunicar los cambios relevantes del bounded context sin acoplar directamente otros módulos a sus agregados.

### Relación con otros bounded contexts

**Electrical Monitoring** proporciona las mediciones que permiten obtener información de consumo energético.

Por otro lado, una condición preventiva o una recomendación de mantenimiento puede originar una `MaintenanceRequest`. ElectroLink contempla precisamente la programación preventiva de revisiones antes de que una anomalía evolucione hacia una falla mayor. README

El flujo principal puede resumirse así:

```
Electrical Measurements
        ↓
EnergyConsumption
        ↓
EnergyConsumptionRecorded
        ↓
CalculateEnergyCost


NonCritical Condition
        ↓
MaintenanceRequest
        ↓
MaintenanceRequested
        ↓
ScheduleMaintenance
        ↓
MaintenanceScheduled
        ↓
CompleteMaintenance
        ↓
MaintenanceCompleted
```

### Clases de la Domain Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `EnergyConsumption` | Aggregate Root | Representa el consumo energético registrado para un equipo. | Domain |
| `MaintenanceRequest` | Aggregate Root | Representa una solicitud y su ciclo de mantenimiento. | Domain |
| `EnergyConsumptionId` | Value Object | Identifica un registro de consumo. | Domain |
| `MaintenanceRequestId` | Value Object | Identifica una solicitud de mantenimiento. | Domain |
| `EquipmentId` | Value Object | Identifica el equipo relacionado. | Domain |
| `EnergyValue` | Value Object | Representa el consumo energético registrado. | Domain |
| `EnergyCost` | Value Object | Representa el costo asociado al consumo. | Domain |
| `ConsumptionPeriod` | Value Object | Representa el periodo del consumo. | Domain |
| `MaintenanceDescription` | Value Object | Representa el detalle de mantenimiento. | Domain |
| `MaintenanceSchedule` | Value Object | Representa la programación del mantenimiento. | Domain |
| `MaintenanceStatus` | Enumeration | Define el estado de una solicitud. | Domain |
| `MaintenancePriority` | Enumeration | Define la prioridad de mantenimiento. | Domain |
| `IEnergyConsumptionRepository` | Repository Interface | Define la persistencia de consumos energéticos. | Domain |
| `IMaintenanceRequestRepository` | Repository Interface | Define la persistencia de solicitudes de mantenimiento. | Domain |
| `EnergyCostCalculationService` | Domain Service | Calcula el costo asociado al consumo energético. | Domain |
| `MaintenanceSchedulingService` | Domain Service | Gestiona las reglas de programación. | Domain |
| `MaintenanceCompletionService` | Domain Service | Gestiona las reglas de finalización. | Domain |

### 5.9.2. Interface Layer

La **Interface Layer** del bounded context **Energy & Maintenance Management** recibe las solicitudes relacionadas con la consulta del consumo energético, cálculo de costos y gestión de actividades de mantenimiento.

### Controllers

**EnergyController** gestiona las operaciones asociadas al consumo energético.

Sus responsabilidades son:

-   consultar consumos por equipo;
-   consultar consumos por periodo;
-   consultar el costo energético calculado.

**MaintenanceController** gestiona las operaciones relacionadas con mantenimiento.

Sus responsabilidades son:

-   crear solicitudes de mantenimiento;
-   consultar solicitudes;
-   programar actividades;
-   completar mantenimientos.

### Request DTOs

**CreateMaintenanceRequest**

```
CreateMaintenanceRequest
- equipmentId
- description
- priority
```

**ScheduleMaintenanceRequest**

```
ScheduleMaintenanceRequest
- maintenanceRequestId
- scheduledDate
```

**CompleteMaintenanceRequest**

```
CompleteMaintenanceRequest
- maintenanceRequestId
```

### Response DTOs

**EnergyConsumptionResponse**

```
EnergyConsumptionResponse
- consumptionId
- equipmentId
- consumptionKwh
- cost
- currency
- startDate
- endDate
```

**MaintenanceRequestResponse**

```
MaintenanceRequestResponse
- maintenanceRequestId
- equipmentId
- description
- priority
- status
- scheduledDate
- completedAt
```

**MaintenanceListResponse**

```
MaintenanceListResponse
- maintenanceRequests
```

### Assemblers

Se consideran los siguientes assemblers:

```
CreateMaintenanceCommandFromRequestAssembler
ScheduleMaintenanceCommandFromRequestAssembler
CompleteMaintenanceCommandFromRequestAssembler
EnergyConsumptionResponseAssembler
MaintenanceRequestResponseAssembler
MaintenanceListResponseAssembler
```

Estos componentes convierten las solicitudes recibidas en commands y transforman los resultados de aplicación en respuestas para la interfaz.

### Event Consumers

**EnergyMeasurementConsumer** recibe información relacionada con consumo proveniente de **Electrical Monitoring**y la transforma en una solicitud de registro de consumo energético.

**NonCriticalAlertCreatedConsumer** recibe una alerta preventiva proveniente de **Alert Management** y permite iniciar una solicitud de mantenimiento cuando corresponde.

### Flujo de entrada

```
Electrical Monitoring
        ↓
EnergyMeasurementConsumer
        ↓
RecordEnergyConsumptionCommand
```

```
NonCriticalAlertCreated
        ↓
NonCriticalAlertCreatedConsumer
        ↓
CreateMaintenanceRequestCommand
```

La creación de solicitudes de mantenimiento está alineada con la necesidad de programar revisiones preventivas antes de que una condición no crítica evolucione hacia una falla mayor. README

### Clases de la Interface Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `EnergyController` | Controller | Gestiona consultas de consumo y costos energéticos. | Interface |
| `MaintenanceController` | Controller | Gestiona solicitudes y actividades de mantenimiento. | Interface |
| `EnergyMeasurementConsumer` | Consumer | Recibe información de consumo desde Electrical Monitoring. | Interface |
| `NonCriticalAlertCreatedConsumer` | Consumer | Recibe alertas preventivas relacionadas con mantenimiento. | Interface |
| `CreateMaintenanceRequest` | Request DTO | Contiene los datos para crear una solicitud de mantenimiento. | Interface |
| `ScheduleMaintenanceRequest` | Request DTO | Contiene los datos para programar un mantenimiento. | Interface |
| `CompleteMaintenanceRequest` | Request DTO | Contiene la solicitud para completar un mantenimiento. | Interface |
| `EnergyConsumptionResponse` | Response DTO | Representa el consumo y costo energético de un equipo. | Interface |
| `MaintenanceRequestResponse` | Response DTO | Representa una solicitud de mantenimiento. | Interface |
| `MaintenanceListResponse` | Response DTO | Representa una colección de solicitudes. | Interface |
| `CreateMaintenanceCommandFromRequestAssembler` | Assembler | Convierte una solicitud en command. | Interface |
| `ScheduleMaintenanceCommandFromRequestAssembler` | Assembler | Convierte una programación en command. | Interface |
| `CompleteMaintenanceCommandFromRequestAssembler` | Assembler | Convierte una finalización en command. | Interface |
| `EnergyConsumptionResponseAssembler` | Assembler | Construye respuestas de consumo energético. | Interface |
| `MaintenanceRequestResponseAssembler` | Assembler | Construye respuestas de mantenimiento. | Interface |
| `MaintenanceListResponseAssembler` | Assembler | Construye respuestas de colecciones de mantenimiento. | Interface |

### 5.9.3. Application Layer

La **Application Layer** del bounded context **Energy & Maintenance Management** coordina los casos de uso relacionados con el registro y consulta del consumo energético, cálculo de costos y gestión del ciclo de mantenimiento.

### Commands

**RecordEnergyConsumptionCommand**

```
RecordEnergyConsumptionCommand
- equipmentId
- consumptionKwh
- startDate
- endDate
```

**CalculateEnergyCostCommand**

```
CalculateEnergyCostCommand
- energyConsumptionId
- tariff
```

**CreateMaintenanceRequestCommand**

```
CreateMaintenanceRequestCommand
- equipmentId
- description
- priority
```

**ScheduleMaintenanceCommand**

```
ScheduleMaintenanceCommand
- maintenanceRequestId
- scheduledDate
```

**CompleteMaintenanceCommand**

```
CompleteMaintenanceCommand
- maintenanceRequestId
```

### Command Handlers

**RecordEnergyConsumptionCommandHandler** crea un registro de consumo energético asociado a un equipo y genera `EnergyConsumptionRecorded`.

**CalculateEnergyCostCommandHandler** recupera el consumo registrado y utiliza `EnergyCostCalculationService` para calcular su costo en función de la tarifa indicada.

**CreateMaintenanceRequestCommandHandler** crea una nueva solicitud de mantenimiento y genera `MaintenanceRequested`.

**ScheduleMaintenanceCommandHandler** valida la programación mediante `MaintenanceSchedulingService`, actualiza el estado a `SCHEDULED` y genera `MaintenanceScheduled`.

**CompleteMaintenanceCommandHandler** verifica la finalización mediante `MaintenanceCompletionService`, actualiza el estado a `COMPLETED` y genera `MaintenanceCompleted`.

### Queries

**GetEnergyConsumptionByEquipmentQuery**

```
GetEnergyConsumptionByEquipmentQuery
- equipmentId
```

**GetEnergyConsumptionByPeriodQuery**

```
GetEnergyConsumptionByPeriodQuery
- startDate
- endDate
```

**GetMaintenanceRequestByIdQuery**

```
GetMaintenanceRequestByIdQuery
- maintenanceRequestId
```

**GetMaintenanceRequestsByEquipmentQuery**

```
GetMaintenanceRequestsByEquipmentQuery
- equipmentId
```

**GetMaintenanceRequestsByStatusQuery**

```
GetMaintenanceRequestsByStatusQuery
- status
```

### Query Handlers

**GetEnergyConsumptionByEquipmentQueryHandler** recupera los registros energéticos asociados a un equipo.

**GetEnergyConsumptionByPeriodQueryHandler** obtiene los consumos registrados dentro de un periodo determinado.

**GetMaintenanceRequestByIdQueryHandler** recupera una solicitud específica.

**GetMaintenanceRequestsByEquipmentQueryHandler** obtiene las solicitudes asociadas a un equipo.

**GetMaintenanceRequestsByStatusQueryHandler** recupera solicitudes según su estado.

### Event Handlers

**EnergyMeasurementEventHandler** recibe información proveniente de **Electrical Monitoring** y genera `RecordEnergyConsumptionCommand`.

**NonCriticalAlertCreatedEventHandler** recibe `NonCriticalAlertCreated` desde **Alert Management** y puede generar una solicitud de mantenimiento preventivo.

### Flujo de aplicación

```
Electrical Monitoring
        ↓
EnergyMeasurementEventHandler
        ↓
RecordEnergyConsumptionCommand
        ↓
RecordEnergyConsumptionCommandHandler
        ↓
EnergyConsumptionRecorded
        ↓
CalculateEnergyCostCommand
```

```
NonCriticalAlertCreated
        ↓
NonCriticalAlertCreatedEventHandler
        ↓
CreateMaintenanceRequestCommand
        ↓
CreateMaintenanceRequestCommandHandler
        ↓
MaintenanceRequested
        ↓
ScheduleMaintenanceCommand
        ↓
MaintenanceScheduled
        ↓
CompleteMaintenanceCommand
        ↓
MaintenanceCompleted
```

### Clases de la Application Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `RecordEnergyConsumptionCommand` | Command | Solicita registrar consumo energético. | Application |
| `CalculateEnergyCostCommand` | Command | Solicita calcular el costo de un consumo. | Application |
| `CreateMaintenanceRequestCommand` | Command | Solicita crear una actividad de mantenimiento. | Application |
| `ScheduleMaintenanceCommand` | Command | Solicita programar una actividad de mantenimiento. | Application |
| `CompleteMaintenanceCommand` | Command | Solicita finalizar un mantenimiento. | Application |
| `RecordEnergyConsumptionCommandHandler` | Command Handler | Coordina el registro de consumo energético. | Application |
| `CalculateEnergyCostCommandHandler` | Command Handler | Coordina el cálculo del costo energético. | Application |
| `CreateMaintenanceRequestCommandHandler` | Command Handler | Coordina la creación de solicitudes de mantenimiento. | Application |
| `ScheduleMaintenanceCommandHandler` | Command Handler | Coordina la programación del mantenimiento. | Application |
| `CompleteMaintenanceCommandHandler` | Command Handler | Coordina la finalización del mantenimiento. | Application |
| `GetEnergyConsumptionByEquipmentQuery` | Query | Consulta consumos por equipo. | Application |
| `GetEnergyConsumptionByPeriodQuery` | Query | Consulta consumos por periodo. | Application |
| `GetMaintenanceRequestByIdQuery` | Query | Consulta una solicitud específica. | Application |
| `GetMaintenanceRequestsByEquipmentQuery` | Query | Consulta solicitudes por equipo. | Application |
| `GetMaintenanceRequestsByStatusQuery` | Query | Consulta solicitudes por estado. | Application |
| `GetEnergyConsumptionByEquipmentQueryHandler` | Query Handler | Recupera consumos de un equipo. | Application |
| `GetEnergyConsumptionByPeriodQueryHandler` | Query Handler | Recupera consumos por periodo. | Application |
| `GetMaintenanceRequestByIdQueryHandler` | Query Handler | Recupera una solicitud de mantenimiento. | Application |
| `GetMaintenanceRequestsByEquipmentQueryHandler` | Query Handler | Recupera solicitudes por equipo. | Application |
| `GetMaintenanceRequestsByStatusQueryHandler` | Query Handler | Recupera solicitudes por estado. | Application |
| `EnergyMeasurementEventHandler` | Event Handler | Procesa información energética proveniente del monitoreo. | Application |
| `NonCriticalAlertCreatedEventHandler` | Event Handler | Procesa alertas preventivas y puede iniciar mantenimiento. | Application |

### 5.9.4. Infrastructure Layer

La **Infrastructure Layer** del bounded context **Energy & Maintenance Management** implementa la persistencia del consumo energético y de las solicitudes de mantenimiento, además de integrar los mecanismos necesarios para recibir eventos provenientes de otros bounded contexts y publicar los cambios relevantes del dominio.

### Repository Implementations

**EnergyConsumptionRepository** implementa `IEnergyConsumptionRepository` y gestiona la persistencia y consulta de los registros de consumo.

```
save(EnergyConsumption)
findById(EnergyConsumptionId)
findByEquipmentId(EquipmentId)
findByPeriod(ConsumptionPeriod)
```

**MaintenanceRequestRepository** implementa `IMaintenanceRequestRepository` y administra el ciclo persistente de las solicitudes de mantenimiento.

```
save(MaintenanceRequest)
findById(MaintenanceRequestId)
findByEquipmentId(EquipmentId)
findByStatus(MaintenanceStatus)
update(MaintenanceRequest)
```

### Persistence Context

**EnergyMaintenanceDbContext** administra los datos correspondientes a este bounded context.

Gestiona principalmente:

```
EnergyConsumption
MaintenanceRequest
```

### Persistence Entities

**EnergyConsumptionEntity**

```
EnergyConsumptionEntity
- Id
- EquipmentId
- ConsumptionKwh
- EnergyCost
- Currency
- StartDate
- EndDate
- CreatedAt
```

**MaintenanceRequestEntity**

```
MaintenanceRequestEntity
- Id
- EquipmentId
- Description
- Priority
- Status
- ScheduledDate
- CompletedAt
- CreatedAt
- UpdatedAt
```

### Persistence Mappers

**EnergyConsumptionPersistenceMapper** transforma entre `EnergyConsumption` y `EnergyConsumptionEntity`.

**MaintenanceRequestPersistenceMapper** transforma entre `MaintenanceRequest` y `MaintenanceRequestEntity`.

### Event Consumers

**EnergyMeasurementEventConsumer** recibe información proveniente de **Electrical Monitoring** y la dirige hacia `EnergyMeasurementEventHandler`.

**NonCriticalAlertCreatedEventConsumer** recibe `NonCriticalAlertCreated` desde **Alert Management** y lo deriva hacia `NonCriticalAlertCreatedEventHandler`.

De esta manera, el bounded context puede reaccionar tanto a datos de consumo como a condiciones preventivas que requieran mantenimiento.

### Event Publishing

**EnergyMaintenanceEventPublisher** publica los eventos generados dentro del contexto:

```
EnergyConsumptionRecorded
MaintenanceRequested
MaintenanceScheduled
MaintenanceCompleted
```

Estos eventos permiten que otros módulos, como **Analytics** o **Notifications**, reaccionen sin depender directamente de las entidades internas de este bounded context.

### Tariff Access

**EnergyTariffProvider** proporciona la tarifa utilizada para calcular el costo energético.

```
getCurrentTariff()
```

Su responsabilidad se limita a suministrar el valor requerido por `EnergyCostCalculationService`, evitando que la lógica del dominio dependa directamente de la fuente de datos de la tarifa.

### Maintenance Document Storage

**MaintenanceDocumentStorage** gestiona los documentos asociados a mantenimientos realizados, como constancias o comprobantes de servicio.

Esto responde al requerimiento de mantener trazabilidad de reparaciones y evidencias de mantenimiento realizadas sobre los equipos. README

### Configurations

**EnergyConsumptionEntityConfiguration** define el mapeo relacional de los registros energéticos.

**MaintenanceRequestEntityConfiguration** define el mapeo y restricciones de las solicitudes de mantenimiento.

### Clases de la Infrastructure Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `EnergyConsumptionRepository` | Repository | Implementa la persistencia y consulta del consumo energético. | Infrastructure |
| `MaintenanceRequestRepository` | Repository | Implementa la persistencia y consulta de mantenimientos. | Infrastructure |
| `EnergyMaintenanceDbContext` | Persistence Context | Gestiona los datos del bounded context. | Infrastructure |
| `EnergyConsumptionEntity` | Persistence Entity | Representa un registro energético almacenado. | Infrastructure |
| `MaintenanceRequestEntity` | Persistence Entity | Representa una solicitud de mantenimiento persistida. | Infrastructure |
| `EnergyConsumptionPersistenceMapper` | Mapper | Convierte registros energéticos entre dominio y persistencia. | Infrastructure |
| `MaintenanceRequestPersistenceMapper` | Mapper | Convierte solicitudes de mantenimiento entre dominio y persistencia. | Infrastructure |
| `EnergyMeasurementEventConsumer` | Event Consumer | Recibe información energética desde Electrical Monitoring. | Infrastructure |
| `NonCriticalAlertCreatedEventConsumer` | Event Consumer | Recibe alertas preventivas desde Alert Management. | Infrastructure |
| `EnergyMaintenanceEventPublisher` | Event Publisher | Publica eventos del bounded context. | Infrastructure |
| `EnergyTariffProvider` | Infrastructure Service | Proporciona la tarifa utilizada para calcular costos. | Infrastructure |
| `MaintenanceDocumentStorage` | Infrastructure Service | Gestiona documentos asociados a mantenimientos. | Infrastructure |
| `EnergyConsumptionEntityConfiguration` | Persistence Configuration | Define el mapeo de los registros de consumo. | Infrastructure |
| `MaintenanceRequestEntityConfiguration` | Persistence Configuration | Define el mapeo de las solicitudes de mantenimiento. | Infrastructure |

### 5.9.5. Bounded Context Software Architecture Component Level Diagram

El diagrama representa el flujo de registro de consumo energético, cálculo de costos y gestión del ciclo de mantenimiento, incluyendo la recepción de información desde Electrical Monitoring y Alert Management.

![](assets-emergentes/C4Diagrams/EnergyMaintenanceComponentDiagram.png)

### 5.9.6. Bounded Context Software Architecture Code Level Diagram 
#### 5.9.6.1. Bounded Context Domain Layer Class Diagram

![](assets-emergentes/ClassDiagrams/EnergyMaintenanceUMLDiagram.png)

#### 5.9.6.2. Bounded COntext Database Design Diagram

![](assets-emergentes/DatabaseDiagram/energy_maintenance_database.png)

## 5.10. Analytics Bounded Context

El bounded context **Analytics** se encarga de consolidar información proveniente de los demás módulos para generar indicadores, tendencias, resúmenes de consumo y reportes orientados a la toma de decisiones. README

En el Event Storming actual aparecen como elementos principales `Indicator`, `Trend`, `ConsumptionSummary`, `Report`, `GenerateReport` y `ReportGenerated`. Además, este contexto recibe eventos como `EnergyConsumptionRecorded`, `MaintenanceCompleted` y `AlertResolved`, que sirven como insumos para construir información analítica.

### 5.10.1. Domain Layer

La **Domain Layer** concentra las reglas relacionadas con la consolidación de información, cálculo de indicadores, identificación de tendencias y generación lógica de reportes.

### Aggregate Roots

**AnalyticsReport** representa un reporte consolidado generado a partir de información histórica y operativa.

Sus principales responsabilidades son:

-   consolidar información relevante;
-   asociar indicadores y tendencias;
-   incluir resúmenes de consumo;
-   definir el periodo analizado;
-   mantener el estado de generación del reporte.

**ConsumptionSummary** representa un resumen del consumo energético correspondiente a un equipo, local o periodo.

Sus responsabilidades son:

-   consolidar consumo energético;
-   calcular valores acumulados;
-   mantener costos asociados;
-   permitir comparación entre periodos.

### Entities

**Indicator** representa una métrica calculada a partir de los datos consolidados del sistema.

Ejemplos de información que puede representar son consumo energético, número de alertas o mantenimientos realizados.

**Trend** representa la evolución de una métrica durante un periodo determinado y permite identificar variaciones en el comportamiento del sistema.

### Value Objects

**ReportId** identifica de manera única un reporte.

**IndicatorId** identifica un indicador calculado.

**Period** representa el intervalo de análisis.

```
Period
- startDate
- endDate
```

**MetricValue** representa el valor de un indicador.

```
MetricValue
- value
- unit
```

**PercentageVariation** representa la variación entre dos valores o periodos.

```
PercentageVariation
- value
```

### Enumerations

**ReportType**

```
ENERGY
MAINTENANCE
ALERTS
GENERAL
```

**TrendDirection**

```
INCREASING
DECREASING
STABLE
```

Estas categorías permiten representar de manera simple la evolución de las métricas analizadas.

### Repository Interfaces

**IAnalyticsReportRepository**

```
save(AnalyticsReport)
findById(ReportId)
findByPeriod(Period)
```

**IConsumptionSummaryRepository**

```
save(ConsumptionSummary)
findByEquipmentId(EquipmentId)
findByPeriod(Period)
```

### Domain Services

**IndicatorCalculationService** calcula indicadores a partir de los datos consolidados.

```
calculateIndicator()
calculateVariation()
```

**TrendAnalysisService** determina la evolución de una métrica dentro de un periodo.

```
analyzeTrend()
determineDirection()
```

**ReportGenerationService** organiza la información analítica que formará parte de un reporte.

```
generateReport()
buildSummary()
```

La función de Analytics está alineada con la necesidad de ofrecer información histórica y en tiempo real, así como reportes e insights para facilitar la toma de decisiones. README

### Eventos del dominio

El principal evento generado por este bounded context es:

```
ReportGenerated
```

Este evento indica que un reporte analítico ha sido generado correctamente y se encuentra disponible para su consulta o exportación.

### Eventos recibidos

Analytics consolida información a partir de eventos generados en otros bounded contexts:

```
EnergyConsumptionRecorded
MaintenanceCompleted
AlertResolved
```

Estos eventos permiten actualizar progresivamente los datos necesarios para indicadores, tendencias y reportes sin consultar directamente los agregados internos de otros módulos.

### Flujo principal

```
EnergyConsumptionRecorded
MaintenanceCompleted
AlertResolved
        ↓
   Consolidate Data
        ↓
 ┌───────────────┐
 │   Indicator   │
 │     Trend     │
 │ConsumptionSummary│
 └───────────────┘
        ↓
   GenerateReport
        ↓
  AnalyticsReport
        ↓
  ReportGenerated
```

Este flujo permite que el Manager disponga de información consolidada sobre consumo, incidencias y desempeño operativo de los establecimientos. README

### Clases de la Domain Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `AnalyticsReport` | Aggregate Root | Representa un reporte consolidado del sistema. | Domain |
| `ConsumptionSummary` | Aggregate Root | Representa un resumen de consumo energético. | Domain |
| `Indicator` | Entity | Representa una métrica calculada. | Domain |
| `Trend` | Entity | Representa la evolución de una métrica. | Domain |
| `ReportId` | Value Object | Identifica un reporte. | Domain |
| `IndicatorId` | Value Object | Identifica un indicador. | Domain |
| `EquipmentId` | Value Object | Identifica el equipo asociado a un resumen. | Domain |
| `Period` | Value Object | Representa el intervalo analizado. | Domain |
| `MetricValue` | Value Object | Representa el valor de una métrica. | Domain |
| `PercentageVariation` | Value Object | Representa una variación porcentual. | Domain |
| `ReportType` | Enumeration | Define el tipo de reporte. | Domain |
| `TrendDirection` | Enumeration | Define la dirección de una tendencia. | Domain |
| `IAnalyticsReportRepository` | Repository Interface | Define la persistencia de reportes. | Domain |
| `IConsumptionSummaryRepository` | Repository Interface | Define la persistencia de resúmenes de consumo. | Domain |
| `IndicatorCalculationService` | Domain Service | Calcula indicadores y variaciones. | Domain |
| `TrendAnalysisService` | Domain Service | Analiza tendencias. | Domain |
| `ReportGenerationService` | Domain Service | Organiza la información que compone un reporte. | Domain |

### 5.10.2. Interface Layer

La **Interface Layer** del bounded context **Analytics** recibe las solicitudes relacionadas con la consulta de indicadores, tendencias, resúmenes de consumo y generación de reportes.

### Controllers

**AnalyticsController** gestiona las consultas analíticas principales.

Sus responsabilidades son:

-   consultar indicadores;
-   consultar tendencias;
-   consultar resúmenes de consumo;
-   solicitar la generación de reportes.

**ReportController** gestiona las operaciones específicas relacionadas con los reportes analíticos.

### Request DTOs

**GenerateReportRequest**

```
GenerateReportRequest
- reportType
- startDate
- endDate
```

**AnalyticsFilterRequest**

```
AnalyticsFilterRequest
- equipmentId
- startDate
- endDate
```

### Response DTOs

**IndicatorResponse**

```
IndicatorResponse
- indicatorId
- name
- value
- unit
- periodStart
- periodEnd
```

**TrendResponse**

```
TrendResponse
- metric
- direction
- percentageVariation
- startDate
- endDate
```

**ConsumptionSummaryResponse**

```
ConsumptionSummaryResponse
- equipmentId
- totalConsumptionKwh
- totalCost
- currency
- percentageVariation
- startDate
- endDate
```

**AnalyticsReportResponse**

```
AnalyticsReportResponse
- reportId
- reportType
- startDate
- endDate
- generatedAt
```

### Assemblers

Se consideran los siguientes assemblers:

```
GenerateReportCommandFromRequestAssembler
IndicatorResponseAssembler
TrendResponseAssembler
ConsumptionSummaryResponseAssembler
AnalyticsReportResponseAssembler
```

Estos componentes convierten las solicitudes recibidas en commands o queries y transforman los resultados obtenidos en respuestas para la interfaz.

### Event Consumers

La capa de interfaz también recibe información generada por otros bounded contexts.

**EnergyConsumptionRecordedConsumer** recibe `EnergyConsumptionRecorded` desde **Energy & Maintenance Management**.

**MaintenanceCompletedConsumer** recibe `MaintenanceCompleted`.

**AlertResolvedConsumer** recibe `AlertResolved` desde **Alert Management**.

Estos eventos se transforman en solicitudes de actualización de la información analítica.

### Flujo de entrada

```
EnergyConsumptionRecorded
        ↓
EnergyConsumptionRecordedConsumer
        ↓
UpdateConsumptionAnalytics
```

```
MaintenanceCompleted
        ↓
MaintenanceCompletedConsumer
        ↓
UpdateMaintenanceAnalytics
```

```
AlertResolved
        ↓
AlertResolvedConsumer
        ↓
UpdateAlertAnalytics
```

La capa de interfaz no realiza los cálculos de indicadores ni tendencias; únicamente recibe las solicitudes y las delega hacia la **Application Layer**.

### Clases de la Interface Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `AnalyticsController` | Controller | Gestiona consultas de indicadores, tendencias y resúmenes. | Interface |
| `ReportController` | Controller | Gestiona solicitudes relacionadas con reportes. | Interface |
| `EnergyConsumptionRecordedConsumer` | Consumer | Recibe eventos de consumo energético. | Interface |
| `MaintenanceCompletedConsumer` | Consumer | Recibe eventos de mantenimiento completado. | Interface |
| `AlertResolvedConsumer` | Consumer | Recibe eventos de alertas resueltas. | Interface |
| `GenerateReportRequest` | Request DTO | Contiene los parámetros para generar un reporte. | Interface |
| `AnalyticsFilterRequest` | Request DTO | Contiene filtros para consultas analíticas. | Interface |
| `IndicatorResponse` | Response DTO | Representa un indicador calculado. | Interface |
| `TrendResponse` | Response DTO | Representa una tendencia calculada. | Interface |
| `ConsumptionSummaryResponse` | Response DTO | Representa un resumen de consumo. | Interface |
| `AnalyticsReportResponse` | Response DTO | Representa un reporte generado. | Interface |
| `GenerateReportCommandFromRequestAssembler` | Assembler | Convierte una solicitud en command de generación de reporte. | Interface |
| `IndicatorResponseAssembler` | Assembler | Construye respuestas de indicadores. | Interface |
| `TrendResponseAssembler` | Assembler | Construye respuestas de tendencias. | Interface |
| `ConsumptionSummaryResponseAssembler` | Assembler | Construye respuestas de consumo consolidado. | Interface |
| `AnalyticsReportResponseAssembler` | Assembler | Construye respuestas de reportes. | Interface |

### 5.10.3. Application Layer

La **Application Layer** del bounded context **Analytics** coordina los casos de uso relacionados con la consolidación de datos, cálculo de indicadores y tendencias, generación de resúmenes y elaboración de reportes.

### Commands

**UpdateConsumptionAnalyticsCommand**

```
UpdateConsumptionAnalyticsCommand
- equipmentId
- consumptionKwh
- energyCost
- periodStart
- periodEnd
```

**UpdateMaintenanceAnalyticsCommand**

```
UpdateMaintenanceAnalyticsCommand
- maintenanceRequestId
- equipmentId
- completedAt
```

**UpdateAlertAnalyticsCommand**

```
UpdateAlertAnalyticsCommand
- alertId
- equipmentId
- severity
- resolvedAt
```

**GenerateReportCommand**

```
GenerateReportCommand
- reportType
- startDate
- endDate
```

### Command Handlers

**UpdateConsumptionAnalyticsCommandHandler** procesa los datos de consumo recibidos, actualiza el resumen correspondiente y prepara la información necesaria para indicadores y tendencias.

**UpdateMaintenanceAnalyticsCommandHandler** incorpora la información de mantenimientos completados dentro de los datos analíticos.

**UpdateAlertAnalyticsCommandHandler** registra la información de alertas resueltas para su posterior análisis.

**GenerateReportCommandHandler** coordina la generación del reporte utilizando `ReportGenerationService` y genera el evento `ReportGenerated`.

### Queries

**GetIndicatorsQuery**

```
GetIndicatorsQuery
- startDate
- endDate
```

**GetTrendsQuery**

```
GetTrendsQuery
- startDate
- endDate
```

**GetConsumptionSummaryQuery**

```
GetConsumptionSummaryQuery
- equipmentId
- startDate
- endDate
```

**GetReportByIdQuery**

```
GetReportByIdQuery
- reportId
```

### Query Handlers

**GetIndicatorsQueryHandler** obtiene los datos necesarios y utiliza `IndicatorCalculationService` para devolver los indicadores correspondientes al periodo solicitado.

**GetTrendsQueryHandler** utiliza `TrendAnalysisService` para determinar la evolución de las métricas analizadas.

**GetConsumptionSummaryQueryHandler** recupera el resumen de consumo asociado a un equipo y periodo.

**GetReportByIdQueryHandler** obtiene un reporte previamente generado.

### Event Handlers

**EnergyConsumptionRecordedEventHandler** recibe `EnergyConsumptionRecorded` y genera `UpdateConsumptionAnalyticsCommand`.

**MaintenanceCompletedEventHandler** recibe `MaintenanceCompleted` y genera `UpdateMaintenanceAnalyticsCommand`.

**AlertResolvedEventHandler** recibe `AlertResolved` y genera `UpdateAlertAnalyticsCommand`.

### Flujo de aplicación

```
EnergyConsumptionRecorded
        ↓
EnergyConsumptionRecordedEventHandler
        ↓
UpdateConsumptionAnalyticsCommand
        ↓
UpdateConsumptionAnalyticsCommandHandler
        ↓
ConsumptionSummary
        ↓
Indicator / Trend
```

```
MaintenanceCompleted
        ↓
MaintenanceCompletedEventHandler
        ↓
UpdateMaintenanceAnalyticsCommand
        ↓
UpdateMaintenanceAnalyticsCommandHandler
```

```
AlertResolved
        ↓
AlertResolvedEventHandler
        ↓
UpdateAlertAnalyticsCommand
        ↓
UpdateAlertAnalyticsCommandHandler
```

```
GenerateReportCommand
        ↓
GenerateReportCommandHandler
        ↓
ReportGenerationService
        ↓
AnalyticsReport
        ↓
ReportGenerated
```

### Clases de la Application Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `UpdateConsumptionAnalyticsCommand` | Command | Solicita actualizar la información analítica de consumo. | Application |
| `UpdateMaintenanceAnalyticsCommand` | Command | Solicita registrar información analítica de mantenimiento. | Application |
| `UpdateAlertAnalyticsCommand` | Command | Solicita registrar información analítica de alertas. | Application |
| `GenerateReportCommand` | Command | Solicita generar un reporte analítico. | Application |
| `UpdateConsumptionAnalyticsCommandHandler` | Command Handler | Procesa y consolida datos de consumo. | Application |
| `UpdateMaintenanceAnalyticsCommandHandler` | Command Handler | Procesa datos de mantenimientos completados. | Application |
| `UpdateAlertAnalyticsCommandHandler` | Command Handler | Procesa datos de alertas resueltas. | Application |
| `GenerateReportCommandHandler` | Command Handler | Coordina la generación del reporte. | Application |
| `GetIndicatorsQuery` | Query | Consulta indicadores de un periodo. | Application |
| `GetTrendsQuery` | Query | Consulta tendencias analíticas. | Application |
| `GetConsumptionSummaryQuery` | Query | Consulta resúmenes de consumo. | Application |
| `GetReportByIdQuery` | Query | Consulta un reporte específico. | Application |
| `GetIndicatorsQueryHandler` | Query Handler | Recupera y calcula indicadores. | Application |
| `GetTrendsQueryHandler` | Query Handler | Recupera y analiza tendencias. | Application |
| `GetConsumptionSummaryQueryHandler` | Query Handler | Recupera resúmenes de consumo. | Application |
| `GetReportByIdQueryHandler` | Query Handler | Recupera un reporte generado. | Application |
| `EnergyConsumptionRecordedEventHandler` | Event Handler | Procesa eventos de consumo energético. | Application |
| `MaintenanceCompletedEventHandler` | Event Handler | Procesa eventos de mantenimiento completado. | Application |
| `AlertResolvedEventHandler` | Event Handler | Procesa eventos de alertas resueltas. | Application |

### 5.10.4. Infrastructure Layer

La **Infrastructure Layer** del bounded context **Analytics** implementa la persistencia de reportes y resúmenes analíticos, el consumo de eventos provenientes de otros bounded contexts y la generación física de reportes para consulta o exportación.

### Repository Implementations

**AnalyticsReportRepository** implementa `IAnalyticsReportRepository` y administra la persistencia de los reportes generados.

```
save(AnalyticsReport)
findById(ReportId)
findByPeriod(Period)
```

**ConsumptionSummaryRepository** implementa `IConsumptionSummaryRepository` y gestiona los resúmenes consolidados de consumo.

```
save(ConsumptionSummary)
findByEquipmentId(EquipmentId)
findByPeriod(Period)
```

### Persistence Context

**AnalyticsDbContext** administra los datos correspondientes al bounded context.

Gestiona principalmente:

```
AnalyticsReport
ConsumptionSummary
Indicator
Trend
```

### Persistence Entities

**AnalyticsReportEntity**

```
AnalyticsReportEntity
- Id
- ReportType
- PeriodStart
- PeriodEnd
- GeneratedAt
```

**ConsumptionSummaryEntity**

```
ConsumptionSummaryEntity
- Id
- EquipmentId
- TotalConsumptionKwh
- TotalCost
- Currency
- PeriodStart
- PeriodEnd
- PercentageVariation
- UpdatedAt
```

**IndicatorEntity**

```
IndicatorEntity
- Id
- Name
- Value
- Unit
- PeriodStart
- PeriodEnd
```

**TrendEntity**

```
TrendEntity
- Id
- Metric
- Direction
- PercentageVariation
- PeriodStart
- PeriodEnd
```

### Persistence Mappers

**AnalyticsReportPersistenceMapper** transforma entre `AnalyticsReport` y `AnalyticsReportEntity`.

**ConsumptionSummaryPersistenceMapper** transforma entre `ConsumptionSummary` y `ConsumptionSummaryEntity`.

**IndicatorPersistenceMapper** convierte `Indicator` en su representación persistente.

**TrendPersistenceMapper** realiza el mapeo de `Trend`.

### Event Consumers

**EnergyConsumptionRecordedEventConsumer** recibe `EnergyConsumptionRecorded` desde **Energy & Maintenance Management** y lo dirige hacia `EnergyConsumptionRecordedEventHandler`.

**MaintenanceCompletedEventConsumer** recibe `MaintenanceCompleted` y lo deriva hacia `MaintenanceCompletedEventHandler`.

**AlertResolvedEventConsumer** recibe `AlertResolved` desde **Alert Management** y lo dirige hacia `AlertResolvedEventHandler`.

Estos consumers permiten que Analytics se mantenga actualizado a partir de eventos del sistema sin depender directamente de las bases de datos de otros bounded contexts.

### Report Generation

**ReportDocumentGenerator** se encarga de transformar `AnalyticsReport` en un documento descargable.

```
generatePdf(AnalyticsReport)
generateExcel(AnalyticsReport)
```

Esto permite cubrir la necesidad de exportar reportes para análisis interno y revisión operativa. ElectroLink contempla reportes descargables y documentos PDF como parte de sus requerimientos de gestión y auditoría. README

### Report Storage

**ReportStorage** almacena los documentos generados y proporciona su referencia para posteriores consultas.

```
store(ReportDocument)
getByReportId(ReportId)
```

### Event Publishing

**AnalyticsEventPublisher** publica los eventos generados dentro del contexto.

Principalmente:

```
ReportGenerated
```

### Configurations

**AnalyticsReportEntityConfiguration** define el mapeo relacional del reporte.

**ConsumptionSummaryEntityConfiguration** define el mapeo de los resúmenes energéticos.

**IndicatorEntityConfiguration** configura la persistencia de indicadores.

**TrendEntityConfiguration** configura la persistencia de tendencias.

### Clases de la Infrastructure Layer

| Nombre | Tipo | Descripción | Capa |
|---|---|---|---|
| `AnalyticsReportRepository` | Repository | Implementa la persistencia de reportes analíticos. | Infrastructure |
| `ConsumptionSummaryRepository` | Repository | Implementa la persistencia de resúmenes de consumo. | Infrastructure |
| `AnalyticsDbContext` | Persistence Context | Gestiona la información persistente del bounded context. | Infrastructure |
| `AnalyticsReportEntity` | Persistence Entity | Representa un reporte almacenado. | Infrastructure |
| `ConsumptionSummaryEntity` | Persistence Entity | Representa un resumen de consumo consolidado. | Infrastructure |
| `IndicatorEntity` | Persistence Entity | Representa un indicador almacenado. | Infrastructure |
| `TrendEntity` | Persistence Entity | Representa una tendencia almacenada. | Infrastructure |
| `AnalyticsReportPersistenceMapper` | Mapper | Convierte reportes entre dominio y persistencia. | Infrastructure |
| `ConsumptionSummaryPersistenceMapper` | Mapper | Convierte resúmenes de consumo. | Infrastructure |
| `IndicatorPersistenceMapper` | Mapper | Convierte indicadores entre dominio y persistencia. | Infrastructure |
| `TrendPersistenceMapper` | Mapper | Convierte tendencias entre dominio y persistencia. | Infrastructure |
| `EnergyConsumptionRecordedEventConsumer` | Event Consumer | Recibe eventos de consumo energético. | Infrastructure |
| `MaintenanceCompletedEventConsumer` | Event Consumer | Recibe eventos de mantenimiento completado. | Infrastructure |
| `AlertResolvedEventConsumer` | Event Consumer | Recibe eventos de alertas resueltas. | Infrastructure |
| `ReportDocumentGenerator` | Infrastructure Service | Genera documentos PDF y Excel. | Infrastructure |
| `ReportStorage` | Infrastructure Service | Almacena los reportes generados. | Infrastructure |
| `AnalyticsEventPublisher` | Event Publisher | Publica `ReportGenerated`. | Infrastructure |
| `AnalyticsReportEntityConfiguration` | Persistence Configuration | Configura la persistencia de reportes. | Infrastructure |
| `ConsumptionSummaryEntityConfiguration` | Persistence Configuration | Configura la persistencia de resúmenes. | Infrastructure |
| `IndicatorEntityConfiguration` | Persistence Configuration | Configura la persistencia de indicadores. | Infrastructure |
| `TrendEntityConfiguration` | Persistence Configuration | Configura la persistencia de tendencias. | Infrastructure |

### 5.10.5 Bounded Context Software Architecture Component Level Diagrams

El diagrama representa cómo Analytics recibe información desde otros bounded contexts, consolida los datos y genera indicadores, tendencias, resúmenes y reportes.

![](assets-emergentes/C4Diagrams/AnalyticsComponentDiagram.png)

### 5.10.6. Bounded Context Software Architecture Code Level Diagrams
#### 5.10.6.1. Bounded Context Domain Layer Class Diagram 

![](assets-emergentes/ClassDiagrams/Analytics_UML.png)

#### 5.10.6.2. Bounded Context Database Design Diagram

![](assets-emergentes/DatabaseDiagram/Analytcis_Database.png)

# Capítulo VI: Solution UX Design

En este capítulo se presentan los lineamientos de diseño de experiencia de usuario y la arquitectura de información que guiarán la implementación de la solución ElectroLink. Se detallan las pautas de estilo, la estructura de navegación, los flujos de interacción y los prototipos visuales que aseguran una experiencia coherente, intuitiva y alineada con los objetivos del proyecto.

## 6.1. Style Guidelines

El sistema de diseño de ElectroLink adopta una identidad visual basada en la paleta general unificada, orientada a conferir un acabado sobrio, tecnológico y de precisión industrial para entornos críticos de monitoreo IoT y automatización RPA. La paleta es única para los tres productos: landing page, web application y mobile application.

### 6.1.1. General Style Guidelines

**Branding**

El logo de ElectroLink representa el mensaje que nosotros queremos dar con nuestra startup que es una búsqueda de seguridad eléctrica y continuidad operativa en cadenas de comida rápida. El logo se compone de un rayo estilizado integrado a un nodo de conexión, utilizado para referenciar la telemetría en tiempo real de tableros y equipos de cocina. Asimismo, se incorpora el nombre en tipografía geométrica, con esto queremos dar a entender que los locales monitoreados gracias al servicio de ElectroLink serán supervisados con precisión preventiva y respuesta inmediata ante fugas o sobrecargas. Los colores azul principal y cian que hemos elegido para nuestro proyecto transmiten una sensación de estar en un servicio industrial confiable, sobrio y eficaz.

**Variantes del Logo**

#### Logo

<img src="assets/cap6/logo/electrolink-logo.svg" width="200" height="100">

**Typography**

Nuestra tipografía Exo 2 proyecta una imagen de profesionalidad y confianza que se alinea con la misión de ElectroLink. Con su estilo moderno y geométrico, transmite una sensación de tecnología e innovación, mostrando que estamos al día con las últimas herramientas del mundo IoT industrial. Además, su claridad y legibilidad refuerzan la transparencia de nuestro servicio. Utilizaremos Exo 2 en sus variantes más gruesas para títulos, métricas de telemetría y llamadas a la acción, aportando un dinamismo que capta la atención. Para el cuerpo del texto, optaremos por un estilo más ligero, garantizando que toda la información sea fácil de leer, lo que contribuye a una experiencia de usuario que se percibe como limpia, ordenada y fiable. Todo esto se ve reforzado con los colores azul y cian que impulsan y agilizan la lectura dentro de la página web. Todas las visualizaciones numéricas de corriente, tensión y costos en soles configuran `font-feature-settings: "tnum" 1` para evitar oscilaciones cuando los datos IoT varían en tiempo real.

| Jerarquía | Peso | Tamaño / Interlineado |
| :--- | :--- | :--- |
| Hero Display / Alerta Crítica | Exo 2 Bold (700) | 40px (Line-height: 48px) |
| Métrica Principal IoT / KPIs | Exo 2 Bold (700) | 32px (Line-height: 38px, tnum) |
| Heading 1 (Vistas Principales) | Exo 2 Bold (700) | 28px (Line-height: 36px) |
| Heading 2 (Títulos de Tarjeta) | Exo 2 SemiBold (600) | 20px (Line-height: 28px) |
| Controles / Botones / Tabs | Exo 2 Medium (500) | 16px (Line-height: 24px) |
| Cuerpo de Texto (Body) | Exo 2 Regular (400) | 16px (Line-height: 24px) |
| Metadatos, Badges y Leyendas | Exo 2 Regular (400) | 13px (Line-height: 18px) |

**Colors**

La paleta de colores elegida para la web de ElectroLink fue diseñada para transmitir un mensaje dirigido a los consumidores. El azul principal se asocia con la seguridad, la profesionalidad y la fiabilidad, convirtiéndose en el color principal de la marca. El azul oscuro tiene la función de reforzar estados hover y fondos de secciones oscuras. El cian actúa como acento de conectividad IoT y visualización de datos. El azul noche y el fondo claro transmiten sobriedad industrial, limpieza y frescura, con estos colores nuestra página es más ligera a la hora de navegar en ella. El semáforo funcional (verde, ámbar, rojo) refuerza la seguridad eléctrica y la criticidad, mientras que el gris pizarra aporta equilibrio para sensores desconectados.

#### Estilos

![Paleta de colores](assets/cap6/style-guidelines/palette.png)

**Paleta general unificada**
| Color | Código HEX | Uso general |
| :--- | :--- | :--- |
| Azul principal | `#1D4ED8` | Color principal de marca: botones, enlaces, navegación activa, foco, iconos destacados y elementos clave de la landing |
| Azul oscuro | `#1E40AF` | Hover de controles primarios, fondos de secciones oscuras y detalles de marca |
| Cian | `#0891B2` | Conectividad IoT, visualizaciones de datos, ilustraciones técnicas y detalles secundarios |
| Azul noche | `#0B2239` | Hero y footer de la landing, sidebar, top bar y modo oscuro en pantallas operativas |
| Fondo claro | `#F8FAFC` | Fondo general de la web app y la app móvil; secciones claras de la landing |
| Blanco | `#FFFFFF` | Cards, inputs, modales, tablas y contenedores elevados |
| Tinta | `#172033` | Títulos, métricas, texto principal y contenido de alta prioridad |
| Gris pizarra | `#475569` | Descripciones, labels, metadata y texto auxiliar |
| Gris borde | `#CBD5E1` | Bordes, separadores, estados inactivos y estructura visual de formularios |
| Verde seguro | `#15803D` | Operación completada, dispositivo saludable, conexión confirmada y condición eléctrica segura |
| Ámbar alerta | `#B45309` | Mantenimiento requerido, consumo elevado, advertencia operativa o acción pendiente |
| Rojo peligro | `#B91C1C` | Alerta crítica, riesgo eléctrico, fuga detectada y apagado de emergencia |
| Gris offline | `#64748B` | Sensor desconectado, ausencia de telemetría o dispositivo no disponible |

**Aplicación por producto**
| Producto | Predominio visual | Uso de color |
| :--- | :--- | :--- |
| Landing page | Azul noche, azul principal, cian y superficies claras | Hero oscuro, acentos cian en diagramas de la integración IoT y RPA, secciones alternadas claras y oscuras |
| Web application | Fondo claro, blanco, tinta y gris borde | Interfaz clara orientada a dashboards, tablas, formularios, gestión y análisis operativo |
| Mobile application | Fondo claro, blanco, azul principal y estados semánticos | Flujos simples, acciones táctiles claras, tarjetas ligeras y alertas visibles pero no invasivas |

**Reglas de consistencia**
- El azul principal representa la acción principal; no lo reutilices para alertas ni estados de seguridad.
- El cian representa información técnica o conectividad, no una condición segura.
- El verde seguro, el ámbar alerta, el rojo peligro y el gris offline deben aparecer con icono y etiqueta de texto, no dependas solo del color. WCAG indica que el color no debe ser el único medio para comunicar información o estados.
- Reserva el rojo peligro únicamente para riesgo eléctrico real. Para un error normal de formulario o autenticación, muestra una descripción textual y un borde/estado visual no asociado a emergencias.

### 6.1.2. Web, Mobile & Devices Style Guidelines

Respecto al estilo de la estructura de la web, se ha empleado el patrón Persistent Navigation, con una barra lateral (Sidebar) en azul noche mediante la cual el usuario podrá tener acceso a las secciones principales sin perderse en el flujo y con la posibilidad de volver. Con este patrón se puede cumplir la heurística de visibilidad del estado del sistema donde el menú de navegación resaltará la sección activa con barra de 3px en azul principal y fondo azul suave en todo momento.
El patrón de diseño Card Layout es visible en el dashboard y landing, este se encarga de organizar telemetría, consumos y planes en bloques con fondo blanco y borde sutil en gris borde.
En la web de ElectroLink se puede visualizar el uso de la heurística de brindar retroalimentación al usuario mediante badges de estado con icono, texto y barras de progreso RPA que permiten rastrear si un proceso de mantenimiento preventivo está en curso o finalizado. Los acentos cian se reservan para conectividad y datos, no para estados seguros.
En cuanto a los botones, destaca el patrón Primary Call to Action en azul principal con hover en azul oscuro, con el que se permite destacar lo importante mediante un contraste mínimo 4.5:1 y se guía al usuario hacia acciones críticas. En cocina se aplica jerarquía de un solo toque con áreas táctiles amplias y pausa táctil de limpieza de 30 segundos que se interrumpe ante fuga mayor a 30 mA con fondo en rojo peligro y alerta sonora. El rojo peligro se reserva solo para riesgo eléctrico real.

## 6.2. Information Architecture

En esta sección se detallará parte importante de la estructura y etiquetado del aplicativo.

### 6.2.2. Labeling Systems

| Sección | Etiqueta | Descripción |
| :--- | :--- | :--- |
| Menú principal | Monitoreo en tiempo real | Apartado que muestra el estado eléctrico de tableros y equipos por local. Este se mostrará tanto para el Manager del Local como para el Trabajador del Local en vista simplificada |
|  | Alertas | Muestra fugas a tierra, sobrecargas y desviaciones térmicas con severidad y protocolo de acción |
|  | Consumos | Visualiza kWh por máquina, costos en soles y desvíos sobre la meta presupuestada |
|  | Mantenimiento | Contiene órdenes preventivas derivadas por RPA y su estado de atención |
| Perfil | Editar perfil | Botón que permitirá que el usuario pueda cambiar información de su perfil |
| Locales | Agregar local | Permite que un Manager con más de un local los pueda registrar según sus necesidades |
| Equipos | Registrar equipo | El Manager deberá registrar freidoras, hornos y congeladores para asociarles sensores |
|  | Verificar seguridad | Es un apartado diseñado para que el Trabajador pueda verificar si un equipo es apto para contacto o limpieza |
| Historial | Historial de eventos | Contiene información relevante sobre alertas, consumos y mantenimientos ya atendidos |
| Reportes | Reporte SST | Muestra el reporte descargable para fiscalizaciones SUNAFIL, INDECI y OSINERGMIN |
| Configuración | Cambiar contraseña | Se le brinda a ambos tipos de usuario la posibilidad de cambiar las contraseñas que correspondan a la cuenta |
|  | Suscripción | Muestra el plan de suscripción SaaS adquirido por local monitoreado |
|  | Modo limpieza | Permite que el Trabajador pueda activar la pausa táctil de 30 segundos para aseo de pantalla |

### 6.2.3. Searching Systems

ElectroLink cuenta con un sistema de búsqueda que permite al usuario poder encontrar locales, equipos y eventos que sean más críticos para su operación, esto a través de múltiples filtros:

| Filtros | Descripción |
| :--- | :--- |
| Sede / Local | Filtro geográfico que ayuda a encontrar los locales monitoreados en Lima Metropolitana. |
| Equipo | Filtra por freidoras, hornos, congeladores o tableros según el activo registrado. |
| Estado | Filtra por seguro, preventivo, peligro u offline según el semáforo funcional. |
| Severidad | Filtro que muestra eventos críticos o preventivos según prioridad. |
| Rango de fechas | Filtra el historial de telemetría y eventos para auditoría y análisis de consumo. |

### 6.2.4. SEO Tags and Meta Tags

**Landing Page Title:** ElectroLink

**Description:** ElectroLink es una startup que se especializa en el desarrollo de soluciones IoT para monitoreo eléctrico. Con ElectroLink, facilitamos la prevención de accidentes por fugas a tierra y la optimización del consumo energético en cadenas de comida rápida, lo que facilita la conexión entre sensores en cocina y decisiones gerenciales.

**Meta Keywords:** Monitoreo eléctrico IoT, seguridad eléctrica cocina, fuga a tierra, eficiencia energética restaurantes, mantenimiento preventivo.

**Meta Author:** HampCoders

**Meta Description:** Prevenir accidentes laborales y optimizar el consumo energético con telemetría en tiempo real, alertas locales y dashboard multisede.

**Title:** ElectroLink

**Description:** ElectroLink, la plataforma de HampCoders, conecta tableros y equipos de cocina con alertas inmediatas y analítica centralizada, ofreciendo seguridad operativa y cumplimiento normativo con una experiencia moderna, clara y eficiente.

**Meta Author:** HampCoders

### 6.2.5. Navigation Systems

Los sistemas de navegación de ElectroLink han sido diseñados para poder guiar de forma intuitiva a los usuarios a través de la Landing Page y dentro de la aplicación, facilitando la exploración del contenido y el acceso a las distintas funcionalidades que la aplicación ofrece. ElectroLink sigue una estructura lógica clara que permite al usuario encontrar rápidamente lo que necesita mediante menús jerárquicos, enlaces destacados y botones de acción visibles para el usuario.

| Icono | Funcionalidad |
| :--- | :--- |
| <img src="assets/cap6/icons/home.svg"> | Este ícono permite que el usuario pueda dirigirse a la pantalla inicial que brinda información vital sobre el funcionamiento de ElectroLink. |
| <img src="assets/cap6/icons/chart-bar.svg"> | Este ícono, que pertenece al Manager del Local, permite visualizar el estado multisede de tableros y equipos. |
| <img src="assets/cap6/icons/alert-triangle.svg"> | Este ícono permite visualizar fugas, sobrecargas y su protocolo de parada segura. |
| <img src="assets/cap6/icons/search.svg"> | Este ícono permite buscar un equipo y verificar si es apto para contacto o limpieza. |
| <img src="assets/cap6/icons/history.svg"> | Este ícono dirige al usuario al apartado de Historial, donde podrá visualizar eventos y mantenimientos anteriores. |
| <img src="assets/cap6/icons/tool.svg"> | Permite visualizar las órdenes preventivas derivadas por RPA dentro del local. |
| <img src="assets/cap6/icons/report-analytics.svg"> | Permite gestionar y descargar evidencias para fiscalización SST. |
| <img src="assets/cap6/icons/user.svg"> | Permite al usuario visualizar el perfil con el que se ha registrado, brindando información pertinente como nombres, sede, rol, etc. |

## 6.3. Landing Page UI Design

A continuación se mostrarán los diseños realizados en Figma para la creación de la landing page de ElectroLink.

### 6.3.1. Landing Page Wireframe

#### Desktop Web Browser

![Landing Page Wireframe 1](assets/cap6/wireframes/landing/landing-wireframe-1.png)

![Landing Page Wireframe 2](assets/cap6/wireframes/landing/landing-wireframe-2.png)

![Landing Page Wireframe 3](assets/cap6/wireframes/landing/landing-wireframe-3.png)

![Landing Page Wireframe 4](assets/cap6/wireframes/landing/landing-wireframe-4.png)

![Landing Page Wireframe 5](assets/cap6/wireframes/landing/landing-wireframe-5.png)

![Landing Page Wireframe 6](assets/cap6/wireframes/landing/landing-wireframe-6.png)

![Landing Page Wireframe 7](assets/cap6/wireframes/landing/landing-wireframe-7.png)

![Landing Page Wireframe 8](assets/cap6/wireframes/landing/landing-wireframe-8.png)

![Landing Page Wireframe 9](assets/cap6/wireframes/landing/landing-wireframe-9.png)

#### Mobile Web Browser

Los wireframes de la versión Mobile Web Browser adaptan la misma estructura de la landing page a pantallas de menor tamaño, manteniendo los encabezados, secciones de contenido, botones de acción y áreas de navegación. Los call-to-action de la landing redirigen a la aplicación web para la toma de decisión de compra y al sitio de descarga de la aplicación móvil, ya que el Manager del Local utiliza la app móvil para recibir y atender las alertas.

Los wireframes muestran la estructura y disposición de los elementos en la landing page, incluyendo encabezados, secciones de contenido, botones de acción y áreas de navegación. Estos diseños preliminares sirven como guía para el desarrollo visual y funcional, asegurando que la experiencia del usuario sea coherente y efectiva.

**Wireframe móvil: presentación, acciones principales y vista previa.**

![Wireframe de la landing móvil: encabezado, propuesta de valor, acciones y vista previa](assets/cap6/wireframes/landing/landing-wireframe-mobile-hero.png)

**Wireframe móvil: orden de las secciones en una columna.** [Fuente editable](assets/cap6/wireframes/landing/mobile-wireframe-source.html).

![Wireframe de la landing móvil: problema, seguridad, gestión, ecosistema, planes y contacto](assets/cap6/wireframes/landing/landing-wireframe-mobile-content.png)

---

### 6.3.2. Landing Page Mock-up

#### Desktop Web Browser

![Landing Page Mock-up 1](assets/cap6/mockups/landing/landing-mockup-1.png)

![Landing Page Mock-up 2](assets/cap6/mockups/landing/landing-mockup-2.png)

![Landing Page Mock-up 3](assets/cap6/mockups/landing/landing-mockup-3.png)

![Landing Page Mock-up 4](assets/cap6/mockups/landing/landing-mockup-4.png)

![Landing Page Mock-up 5](assets/cap6/mockups/landing/landing-mockup-5.png)

![Landing Page Mock-up 6](assets/cap6/mockups/landing/landing-mockup-6.png)

![Landing Page Mock-up 7](assets/cap6/mockups/landing/landing-mockup-7.png)

![Landing Page Mock-up 8](assets/cap6/mockups/landing/landing-mockup-8.png)

![Landing Page Mock-up 9](assets/cap6/mockups/landing/landing-mockup-9.png)

#### Mobile Web Browser

Los mock-ups de la versión Mobile Web Browser adaptan la interfaz de la landing page a pantallas de menor tamaño, manteniendo la identidad visual con los colores azul principal y cian. Los call-to-action redirigen a la aplicación web, para la toma de decisión de compra, y al sitio de descarga de la aplicación móvil, ya que el Manager del Local utiliza la app móvil para recibir y atender las alertas.

Con la acentuación de los colores azul principal y cian, los mock-ups presentan una interfaz visualmente atractiva y profesional, destacando la información crítica y facilitando la navegación intuitiva para los usuarios. La disposición de los elementos asegura que los usuarios puedan acceder rápidamente a las funcionalidades clave de ElectroLink, mientras que el diseño responsivo garantiza una experiencia consistente en diferentes dispositivos.

Las siguientes capturas documentan la versión móvil de la landing ejecutada localmente a partir del repositorio `project-landing-page` en un navegador de 390 px. Muestran el tratamiento visual de cada sección; cada imagen recoge la primera pantalla visible de esa sección y no sustituye la revisión interactiva del desplazamiento completo.

| Inicio | Problema | Seguridad |
| :---: | :---: | :---: |
| ![Mock-up móvil del inicio de la landing](assets/cap6/mockups/landing/landing-mockup-mobile-hero.png) | ![Mock-up móvil del problema](assets/cap6/mockups/landing/landing-mockup-mobile-problem.png) | ![Mock-up móvil de seguridad del personal](assets/cap6/mockups/landing/landing-mockup-mobile-safety.png) |

| Gestión | Ecosistema IoT | Planes | Contacto |
| :---: | :---: | :---: | :---: |
| ![Mock-up móvil de gestión](assets/cap6/mockups/landing/landing-mockup-mobile-management.png) | ![Mock-up móvil del ecosistema IoT](assets/cap6/mockups/landing/landing-mockup-mobile-ecosystem.png) | ![Mock-up móvil de planes](assets/cap6/mockups/landing/landing-mockup-mobile-pricing.png) | ![Mock-up móvil de contacto](assets/cap6/mockups/landing/landing-mockup-mobile-contact.png) |

---

## 6.4. Applications UX/UI Design

### 6.4.1. Applications Wireframes

**Aplicación movil**</br>

![Wireframes Movil 1](assets/cap6/wireframes/movil1.png)

![Wireframes Movil 2](assets/cap6/wireframes/movil2.png)

![Wireframes Movil 3](assets/cap6/wireframes/movil3.png)

![Wireframes Movil 4](assets/cap6/wireframes/movil4.png)

![Wireframes Movil 5](assets/cap6/wireframes/movil5.png)

![Wireframes Movil 6](assets/cap6/wireframes/movil6.png)

![Wireframes Movil 7](assets/cap6/wireframes/movil7.png)

</br>**Aplicación web**</br>

![Wireframes Web 1](assets/cap6/wireframes/web1.jpeg)

![Wireframes Web 2](assets/cap6/wireframes/web2.jpeg)

![Wireframes Web 3](assets/cap6/wireframes/web3.jpeg)

![Wireframes Web 4](assets/cap6/wireframes/web4.jpeg)

![Wireframes Web 5](assets/cap6/wireframes/web5.jpeg)

![Wireframes Web 6](assets/cap6/wireframes/web6.jpeg)

![Wireframes Web 7](assets/cap6/wireframes/web7.jpeg)

![Wireframes Web 8](assets/cap6/wireframes/web8.jpeg)

![Wireframes Web 9](assets/cap6/wireframes/web9.jpeg)

![Wireframes Web 10](assets/cap6/wireframes/web10.jpeg)

![Wireframes Web 11](assets/cap6/wireframes/web11.jpeg)

![Wireframes Web 12](assets/cap6/wireframes/web12.jpeg)

### 6.4.2. Applications Wireflow Diagrams
**Aplicación movil**</br>
![Wireflow Movil 1](assets/cap6/wireflow/movil1.png)

![Wireflow Movil 2](assets/cap6/wireflow/movil2.png)

![Wireflow Movil 3](assets/cap6/wireflow/movil3.png)

![Wireflow Movil 4](assets/cap6/wireflow/movil4.png)

![Wireflow Movil 5](assets/cap6/wireflow/movil5.png)

</br>**Aplicación web**</br>

![Wireflow Web 5](assets/cap6/wireflow/web5.png)

![Wireflow Web 4](assets/cap6/wireflow/web4.png)

![Wireflow Web 3](assets/cap6/wireflow/web3.png)

![Wireflow Web 2](assets/cap6/wireflow/web2.png)

![Wireflow Web 1](assets/cap6/wireflow/web1.png)

### 6.4.3. Applications Mock-ups

Los mock-ups materializan los recorridos definidos en la [arquitectura de información](#62-information-architecture) y los [lineamientos de estilo](#61-style-guidelines). En la aplicación móvil, el trabajador debe reconocer el estado de un equipo, reportar una anomalía y seguir la atención con el menor número de decisiones posible. En la aplicación web, el Manager necesita pasar del estado de sus locales a la alerta, el equipo y su historial sin perder el contexto de la sede seleccionada.

| Criterio de diseño | Aplicación en los mock-ups | Evidencia que debe comprobarse en la validación |
| :--- | :--- | :--- |
| Jerarquía y retroalimentación | Las alertas y el estado del equipo preceden a métricas secundarias; cada acción debe mostrar su resultado y estado. | Que el usuario identifique una condición crítica y el siguiente paso sin interpretar datos técnicos. |
| Consistencia y Design System | La paleta azul/cian, la tipografía Exo 2, los estados seguro/preventivo/peligro/offline y los componentes de navegación siguen los criterios de la sección 6.1. | Que el mismo estado conserve nombre, color y significado en móvil, web y reportes. |
| Diseño inclusivo | Los estados deben acompañarse de texto e icono, sin depender solo del color; los controles deben tener rótulos legibles y las acciones críticas requieren confirmación. | Contraste, lectura y tamaño de objetivos táctiles en uso real; las evaluaciones heurísticas de la sección 7.3.3 identifican ajustes pendientes. |
| Arquitectura de información | La navegación separa monitoreo, alertas, equipos, consumo, cumplimiento e historial; los filtros por local, equipo, estado y fecha se definen en la sección 6.2. | Que cada perfil encuentre su tarea principal y pueda volver al contexto del local o equipo. |

Estos criterios describen la intención del diseño; las pantallas no constituyen por sí solas evidencia de accesibilidad o de eficacia. Las incidencias observadas en las entrevistas y la evaluación heurística se priorizan para la siguiente iteración.

**Aplicación movil**</br>

![Mock-ups Mobil 1](assets/cap6/mockups/movil/movil1.png)

![Mock-ups Mobil 2](assets/cap6/mockups/movil/movil2.png)

![Mock-ups Mobil 3](assets/cap6/mockups/movil/movil3.png)

![Mock-ups Mobil 4](assets/cap6/mockups/movil/movil4.png)

![Mock-ups Mobil 5](assets/cap6/mockups/movil/movil5.png)

![Mock-ups Mobil 6](assets/cap6/mockups/movil/movil6.png)

![Mock-ups Mobil 7](assets/cap6/mockups/movil/movil7.png)

![Mock-ups Mobil 8](assets/cap6/mockups/movil/movil8.png)

![Mock-ups Mobil 9](assets/cap6/mockups/movil/movil9.png)

![Mock-ups Mobil 10](assets/cap6/mockups/movil/movil10.png)

![Mock-ups Mobil 11](assets/cap6/mockups/movil/movil11.png)

![Mock-ups Mobil 12](assets/cap6/mockups/movil/movil12.png)

![Mock-ups Mobil 13](assets/cap6/mockups/movil/movil13.png)

![Mock-ups Mobil 14](assets/cap6/mockups/movil/movil14.png)

![Mock-ups Mobil 15](assets/cap6/mockups/movil/movil15.png)

![Mock-ups Mobil 16](assets/cap6/mockups/movil/movil16.png)

</br>**Aplicación web**</br>

![Mock-ups Web 1](assets/cap6/mockups/web/web1.png)

![Mock-ups Web 2](assets/cap6/mockups/web/web2.png)

![Mock-ups Web 3](assets/cap6/mockups/web/web3.png)

![Mock-ups Web 4](assets/cap6/mockups/web/web4.png)

![Mock-ups Web 5](assets/cap6/mockups/web/web5.png)

![Mock-ups Web 6](assets/cap6/mockups/web/web6.png)

![Mock-ups Web 7](assets/cap6/mockups/web/web7.png)

![Mock-ups Web 8](assets/cap6/mockups/web/web8.png)

![Mock-ups Web 9](assets/cap6/mockups/web/web9.png)

![Mock-ups Web 10](assets/cap6/mockups/web/web10.png)

![Mock-ups Web 11](assets/cap6/mockups/web/web11.png)

![Mock-ups Web 12](assets/cap6/mockups/web/web12.png)

![Mock-ups Web 13](assets/cap6/mockups/web/web13.png)

![Mock-ups Web 14](assets/cap6/mockups/web/web14.png)

![Mock-ups Web 15](assets/cap6/mockups/web/web15.png)

![Mock-ups Web 16](assets/cap6/mockups/web/web16.png)

![Mock-ups Web 17](assets/cap6/mockups/web/web17.png)

![Mock-ups Web 18](assets/cap6/mockups/web/web18.png)

![Mock-ups Web 19](assets/cap6/mockups/web/web19.png)

![Mock-ups Web 20](assets/cap6/mockups/web/web20.png)

### 6.4.4. Applications User Flow Diagrams

**Aplicación movil**</br>

![Userflow Móvil 1](assets/cap6/userflow/UF-MOVIL-1.png)

![Userflow Móvil 2](assets/cap6/userflow/UF-MOVIL-2.png)

![Userflow Móvil 3](assets/cap6/userflow/UF-MOVIL-3.png)

![Userflow Móvil 4](assets/cap6/userflow/UF-MOVIL-4.png)

![Userflow Móvil 5](assets/cap6/userflow/UF-MOVIL-5.png)

![Userflow Móvil 6](assets/cap6/userflow/UF-MOVIL-6.png)

![Userflow Móvil 7](assets/cap6/userflow/UF-MOVIL-7.png)

![Userflow Móvil 8](assets/cap6/userflow/UF-MOVIL-8.png)

</br>**Aplicación web**</br>

![Userflow Web 1](assets/cap6/userflow/UF-WEB-1.png)

![Userflow Web 1.2](assets/cap6/userflow/UF-WEB-diagram-1.png)

![Userflow Web 2](assets/cap6/userflow/UF-WEB-2.png)

![Userflow Web 2.2](assets/cap6/userflow/UF-WEB-diagram-2.png)

![Userflow Web 3](assets/cap6/userflow/UF-WEB-3.png)

![Userflow Web 3.2](assets/cap6/userflow/UF-WEB-diagram-3.png)

![Userflow Web 4](assets/cap6/userflow/UF-WEB-4.png)

![Userflow Web 4.2](assets/cap6/userflow/UF-WEB-diagram-4.png)

![Userflow Web 5](assets/cap6/userflow/UF-WEB-5.png)

![Userflow Web 5.2](assets/cap6/userflow/UF-WEB-diagram-5.png)

![Userflow Web 6](assets/cap6/userflow/UF-WEB-6.png)

![Userflow Web 6.2](assets/cap6/userflow/UF-WEB-diagram-6.png)
![Userflow Web 7](assets/cap6/userflow/UF-WEB-7.png)

![Userflow Web 7.2](assets/cap6/userflow/UF-WEB-diagram-7.png)

![Userflow Web 8](assets/cap6/userflow/UF-WEB-8.png)

![Userflow Web 8.2](assets/cap6/userflow/UF-WEB-diagram-8.png)

![Userflow Web 9](assets/cap6/userflow/UF-WEB-9.png)

![Userflow Web 9.2](assets/cap6/userflow/UF-WEB-diagram-9.png)

## 6.5. Applications Prototyping

Los prototipos convierten la estructura de la sección 6.2 en tareas navegables. Se adoptaron estos criterios de interacción: visibilidad permanente del local y del equipo consultado; acceso directo al estado y a las alertas desde el inicio; confirmación y retroalimentación tras reportar o atender una incidencia; y rutas de regreso al historial sin perder los filtros. En móvil se prioriza la secuencia estado → reporte → seguimiento para el trabajador; en web, local → alerta/equipo → detalle → historial o reporte para el Manager. Esta separación corresponde a las categorías y sistemas de búsqueda descritos en la arquitectura de información.

Los videos enlazados a continuación muestran los recorridos de cada prototipo. Para que la evidencia sea legible en el informe exportado, cada video debe acompañarse de una captura de su reproducción, distinta de los mock-ups estáticos.

Link de prototipo de aplicación móvil ElectroLink: <https://jovial-cucurucho-2764d3.netlify.app/>

Video: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a816_upc_edu_pe/IQASdKwHS2TnRbgnA3iQDyj2AXXlLHQpoR2aqx-BEgVIXNM?e=igUJu1>

**Captura del video de recorrido móvil:** se observa el semáforo de equipos con una alerta crítica, el umbral y las acciones de protocolo y reporte.

![Captura del video del prototipo móvil en reproducción](assets/cap6/prototyping-mobile-video.png)

Link de prototipo de aplicación web ElectroLink: <https://keen-otter-58a86e.netlify.app/>

Video: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202317450_upc_edu_pe/IQBREkHf5XFaS7AWKWnMD0iHAWcZC1BPTIVgN-dcoEu2QBE?e=CV6ndK>

La captura del video web queda pendiente de incorporar: el enlace actual solicita inicio de sesión y no permite obtener una imagen verificable desde una sesión pública. El responsable del video debe exportar un fotograma o habilitar un enlace de lectura para completar esta evidencia.

# Capítulo VII: Product Implementation, Validation & Deployment

## 7.1. Software Configuration Management

En esta sección se describen los lineamientos de gestión de la configuración del software, incluyendo la configuración del entorno de desarrollo, la gestión del código fuente, las guías de estilo y convenciones, y la configuración del despliegue del software.

### 7.1.1. Software Development Environment Configuration

En esta sección se describen las herramientas, frameworks y entornos de desarrollo utilizados para la implementación de los distintos componentes de ElectroLink, organizados en tablas por componente. Los logos se referencian con placeholders en la carpeta `assets/`.

#### **Landing Page Development**

| Logo | Tecnología | Herramientas y versiones | Configuración del entorno | Ruta de referencia |
|---|---|---|---|---|
| <img src="assets/cap7/logos/astro.png" width="40" alt="Logo"> | Astro | Astro 7 | Proyecto en `landing/`; build estático; estilos con TailwindCSS | [https://astro.build/](https://astro.build/) |
| <img src="assets/cap7/logos/html.png" width="40" alt="Logo"> | HTML | HTML5 | Etiquetas semánticas; indentación de 2 espacios | [https://developer.mozilla.org/es/docs/Web/HTML](https://developer.mozilla.org/es/docs/Web/HTML) |
| <img src="assets/cap7/logos/typescript.png" width="40" alt="Logo"> | TypeScript | TypeScript 7 | Tipado obligatorio; `tsconfig.json` estricto | [https://www.typescriptlang.org/docs/](https://www.typescriptlang.org/docs/) |
| <img src="assets/cap7/logos/tailwindcss.png" width="40" alt="Logo"> | TailwindCSS | TailwindCSS 4.3 | Clases utilitarias; `tailwind.config.mjs` | [https://tailwindcss.com/](https://tailwindcss.com/) |
| <img src="assets/cap7/logos/vscode.png" width="40" alt="Logo"> | Visual Studio Code | VS Code | Resaltado de sintaxis, autocompletado, terminal integrado | [https://code.visualstudio.com/](https://code.visualstudio.com/) |

#### **Frontend Web Applications Development**

| Logo | Tecnología | Herramientas y versiones | Configuración del entorno | Ruta de referencia |
|---|---|---|---|---|
| <img src="assets/cap7/logos/angular.png" width="40" alt="Logo"> | Angular | Angular 22 | `angular.json`; entornos en `src/environments/`; alias por contexto | [https://angular.io/](https://angular.io/) |
| <img src="assets/cap7/logos/html.png" width="40" alt="Logo"> | HTML | HTML5 | Etiquetas semánticas; indentación de 2 espacios | [https://developer.mozilla.org/es/docs/Web/HTML](https://developer.mozilla.org/es/docs/Web/HTML) |
| <img src="assets/cap7/logos/css.png" width="40" alt="Logo"> | CSS | CSS3 | Estilos modulares; variables globales | [https://developer.mozilla.org/es/docs/Web/CSS](https://developer.mozilla.org/es/docs/Web/CSS) |
| <img src="assets/cap7/logos/typescript.png" width="40" alt="Logo"> | TypeScript | TypeScript 7 | `strict` y `strictTemplates`; tipado obligatorio | [https://www.typescriptlang.org/docs/](https://www.typescriptlang.org/docs/) |
| <img src="assets/cap7/logos/intellij.png" width="40" alt="Logo"> | IntelliJ IDEA | IntelliJ IDEA | Resaltado de sintaxis, autocompletado, terminal integrado | [https://www.jetbrains.com/idea/](https://www.jetbrains.com/idea/) |

#### **Backend Development**

| Logo | Tecnología | Herramientas y versiones | Configuración del entorno | Ruta de referencia |
|---|---|---|---|---|
| <img src="assets/cap7/logos/csharp.png" width="40" alt="Logo"> | C# | C# 12 / .NET 11 | Lenguaje principal; sintaxis moderna | [https://learn.microsoft.com/dotnet/csharp/](https://learn.microsoft.com/dotnet/csharp/) |
| <img src="assets/cap7/logos/dotnet.png" width="40" alt="Logo"> | .NET | .NET 11 | Runtime y SDK; configuración en `appsettings.json` por ambiente | [https://dotnet.microsoft.com/](https://dotnet.microsoft.com/) |
| <img src="assets/cap7/logos/visualstudio.png" width="40" alt="Logo"> | Visual Studio | Visual Studio / Rider | Resaltado de sintaxis, autocompletado, terminal integrado | [https://visualstudio.microsoft.com/](https://visualstudio.microsoft.com/) |

#### **Mobile Development (Flutter)**

| Logo | Tecnología | Herramientas y versiones | Configuración del entorno | Ruta de referencia |
|---|---|---|---|---|
| <img src="assets/cap7/logos/flutter.png" width="40" alt="Logo"> | Flutter | Flutter 3 | `flutter pub get`; firma de depuración Android | [https://flutter.dev/](https://flutter.dev/) |
| <img src="assets/cap7/logos/dart.png" width="40" alt="Logo"> | Dart | Dart 3| Type safety; null-safety | [https://dart.dev/](https://dart.dev/) |
| <img src="assets/cap7/logos/androidstudio.png" width="40" alt="Logo"> | Android Studio | Android Studio | Emulador Android; firma de depuración | [https://developer.android.com/studio](https://developer.android.com/studio) |

#### **Embedded Development (C++ / Arduino)**

| Logo | Tecnología | Herramientas y versiones | Configuración del entorno | Ruta de referencia |
|---|---|---|---|---|
| <img src="assets/cap7/logos/cpp.png" width="40" alt="Logo"> | C++ | C++ | Sketch en `embedded/`; configuración de pines en `config.h` | [https://isocpp.org/](https://isocpp.org/) |
| <img src="assets/cap7/logos/arduino.png" width="40" alt="Logo"> | Arduino | Arduino IDE 2 | Librerías `Wire`, `SPI`, `PubSubClient`; baud rate 115200 | [https://www.arduino.cc/](https://www.arduino.cc/) |

#### **Edge API Development (Flask / Python)**

| Logo | Tecnología | Herramientas y versiones | Configuración del entorno | Ruta de referencia |
|---|---|---|---|---|
| <img src="assets/cap7/logos/python.png" width="40" alt="Logo"> | Python | Python 3.11 | Entorno virtual `venv/`; dependencias en `requirements.txt` | [https://www.python.org/](https://www.python.org/) |
| <img src="assets/cap7/logos/flask.png" width="40" alt="Logo"> | Flask | Flask 3 | Variables en `.env` (broker MQTT, endpoint del backend) | [https://flask.palletsprojects.com/](https://flask.palletsprojects.com/) |

#### **Acceptance Tests (Gherkin)**

| Logo | Tecnología | Herramientas y versiones | Configuración del entorno | Ruta de referencia |
|---|---|---|---|---|
| <img src="assets/cap7/logos/gherkin.png" width="40" alt="Logo"> | Gherkin | Gherkin | Archivos `.feature` por historia de usuario | [https://cucumber.io/docs/gherkin/](https://cucumber.io/docs/gherkin/) |
| <img src="assets/cap7/logos/cucumber.png" width="40" alt="Logo"> | Cucumber | Cucumber-JVM / Cucumber-JS | Steps en `stepdefinitions/` | [https://cucumber.io/](https://cucumber.io/) |

#### **Diseño UX/UI de Producto**

| Logo | Tecnología | Herramientas y versiones | Configuración del entorno | Ruta de referencia |
|---|---|---|---|---|
| <img src="assets/cap7/logos/uxpressia.png" width="40" alt="Logo"> | UXPressia | UXPressia | User personas, mapas de empatía y journey maps | [https://uxpressia.com](https://uxpressia.com) |

#### **Control de versiones**

| Logo | Tecnología | Herramientas y versiones | Configuración del entorno | Ruta de referencia |
|---|---|---|---|---|
| <img src="assets/cap7/logos/git.png" width="40" alt="Logo"> | Git | Git 2 | Repositorios en GitHub; flujo de trabajo GitFlow | [https://git-scm.com/](https://git-scm.com/) |
| <img src="assets/cap7/logos/github.png" width="40" alt="Logo"> | GitHub | GitHub | Repositorios; ramas protegidas; pull requests | [https://github.com/](https://github.com/) |


### 7.1.2. Source Code Management

A continuación, se muestran las convenciones para los nombres de las ramas features:

| Tipo de rama | Prefijo | Convención | Ejemplo |
|--------------|---------|------------|---------|
| Feature      | feature/ | snake_case | feature/login-form |
| Bugfix       | bugfix/  | snake_case | bugfix/fix-navbar |
| Hotfix       | hotfix/  | snake_case | hotfix/fix-critical-bug |
| Release      | release/ | semantic_versioning | release/v0.1.0 |

Aquí se encuentran los repositorios de GitHub utilizados para el desarrollo del proyecto ElectroLink:

**Repositorios de GitHub:**

![Captura de los repositorios de GitHub](assets/cap7/software-configuration/repositories-github.png)

Organización de GitHub: https://github.com/Hampcoders-Emergentes

- Landing Page de ElectroLink: https://github.com/Hampcoders-Emergentes/project-landing-page
- Frontend Web Application de ElectroLink: https://github.com/Hampcoders-Emergentes/project-frontend-web
- RESTful Web Services de ElectroLink: https://github.com/Hampcoders-Emergentes/project-backend-api
- Aplicación móvil de ElectroLink: https://github.com/Hampcoders-Emergentes/project-mobile-app
- Pruebas de aceptación de ElectroLink: https://github.com/Hampcoders-Emergentes/project-acceptance-tests
- Edge API de ElectroLink: https://github.com/Hampcoders-Emergentes/project-edge-api-iot
- Aplicación embebida de ElectroLink: https://github.com/Hampcoders-Emergentes/project-iot-device-layer

**Flujo de trabajo GitFlow:** se emplea Git junto con GitHub para mantener un historial de cambios claro, compartir el código con el equipo y llevar un buen manejo de ramas y solicitudes de incorporación. Se utiliza Git Flow como estrategia de ramificación para gestionar el desarrollo de manera organizada, permitiendo trabajar en nuevas funcionalidades, correcciones y lanzamientos de forma paralela sin afectar la rama principal.

#### Estructura de Ramas (Branches)

##### Rama principal (Main branch)
Esta rama será la base del proyecto y contendrá las versiones **estables y definitivas** de la aplicación. Únicamente se integrarán cambios que hayan sido previamente **probados y validados** en ramas de desarrollo o prueba.

##### Rama de desarrollo (Develop branch)
Su propósito es centralizar el trabajo en equipo y mantener el código en constante evolución. Aquí se integran las diferentes funcionalidades antes de pasar a la rama principal.

##### Ramas de funcionalidades (Feature branches)
Cada nueva característica o módulo se desarrollará en una rama independiente. Una vez completada y validada, se fusionará con la rama de desarrollo. Las convenciones para nombrar las ramas de funcionalidad seguirán un patrón descriptivo, por ejemplo, `feature/nombre-de-la-funcionalidad`.

##### Ramas de lanzamiento (Release branches)
Estas ramas se emplearán para preparar **versiones estables** del proyecto que provienen de la rama de desarrollo y que están listas para integrarse en la rama principal.

##### Ramas de corrección (Hotfix branches)
Se crearán para resolver **errores críticos** detectados en la rama principal que afectan de forma significativa a los usuarios.

**Convenciones de Commits:** Para los mensajes de los commits realizados, se utilizará la especificación Conventional Commits basada en Angular Commit Guidelines, siguiendo el estándar de [Conventional Commits](https://www.conventionalcommits.org/) y el versionado [Semantic Versioning](https://semver.org/).

`git commit -m "<type>[optional scope]: <description>"`

### 7.1.3. Source Code Style Guide & Conventions

En esta sección se detallan las convenciones de estilo y buenas prácticas que se deben seguir al momento de escribir código en los lenguajes y frameworks seleccionados para el proyecto.

#### Landing Page (Astro / TailwindCSS / HTML / TypeScript)

**Resumen:** Como principales tecnologías, usamos Astro, Tailwind CSS, HTML y TypeScript. Componentes pequeños y tipados, comunicación clara por props, y estilos utilitarios y organizados.

| **Tecnología** | **Convenciones principales** | **Convenciones para código** |
|---|---|---|
| **Tailwind CSS** | - Usar solo clases utilitarias de Tailwind.<br>- Ordenar clases en bloques: Layout → Box Model → Tipografía → Colores/Fondos → Otros.<br>- Mantener legibilidad en clases largas. | - Usar `@apply` para estilos reutilizables.<br>- Evitar clases condicionales en el HTML.<br>- Usar clases de estado (hover, focus, etc.) en lugar de JavaScript para interacciones simples.<br>- Mantener la estructura de carpetas organizada y coherente.<br>- Reutilizar el máximo de clases de Tailwind. |
| **HTML** | - Usar etiquetas semánticas (`header`, `main`, `section`, etc.).<br>- Indentación de 2 espacios.<br>- Atributos entre comillas dobles `"`.<br>- Orden de atributos: `id`, `class` → accesibilidad (`aria-*`) → funcionales (`src`, `href`, `alt`).<br>- Nombres en kebab-case (`main-section`). | - Mantener el HTML limpio y libre de código comentado.<br>- Usar comentarios para secciones complejas o importantes.<br>- Usar `data-*` atributos para información adicional.<br>- Evitar el uso de inline styles. |
| **TypeScript** | - Variables/funciones en `camelCase`.<br>- Clases/interfaces en `PascalCase`.<br>- Constantes en `UPPER_SNAKE_CASE`.<br>- Tipado obligatorio en variables, parámetros y retornos.<br>- Ordenar imports de externos a internos. | - Usar `readonly` para propiedades que no deben cambiar.<br>- Preferir funciones puras y evitar efectos secundarios.<br>- Usar destructuración para extraer valores de objetos y arrays. |
| **Astro** | - Archivos `.astro` en `PascalCase`.<br>- Orden del archivo: frontmatter → HTML/JSX → estilos `<style>`.<br>- Props siempre tipadas con TypeScript.<br>- Importaciones cortas y claras.<br>- Componentes pequeños y reutilizables. | - Mantener la lógica de los componentes en el archivo `.astro` y evitar la lógica compleja en el frontmatter.<br>- Usar `Astro.fetch` para obtener datos de manera eficiente.<br>- Utilización de props para comunicación entre componentes. |

#### Front-End (Angular / HTML / CSS / TypeScript)

**Resumen:** Como principales tecnologías, usamos Angular, HTML, CSS y TypeScript. Componentes pequeños y tipados, comunicación clara por props/emits, y manejo de estado y APIs mantenible.

| **Tecnología** | **Convención** | **Convenciones para código** |
|----------------|----------------|------------------------------|
| **HTML5** | Uso semántico de etiquetas (`header`, `main`, `section`, `footer`). Atributos en comillas dobles. Indentación de 2 espacios. | - Mantener el HTML limpio y libre de código comentado.<br>- Usar comentarios para secciones complejas o importantes.<br>- Usar `data-*` atributos para información adicional.<br>- Evitar el uso de inline styles. |
| **CSS3** | Estilos modulares y reutilizables. Variables globales para colores/tipografía. Evitar `!important`. | - Usar BEM (Block Element Modifier) para nombrar clases.<br>- Mantener la especificidad baja y evitar selectores complejos.<br>- Utilizar preprocesadores como SASS o LESS si es necesario. |
| **TypeScript** | - Variables/funciones en `camelCase`.<br>- Clases/interfaces en `PascalCase`.<br>- Constantes en `UPPER_SNAKE_CASE`.<br>- Tipado obligatorio en variables, parámetros y retornos.<br>- Ordenar imports de externos a internos. | - Usar `readonly` para propiedades que no deben cambiar.<br>- Preferir funciones puras y evitar efectos secundarios.<br>- Usar destructuración para extraer valores de objetos y arrays. |
| **Angular** | - Componentes en `PascalCase`.<br>- Servicios en `camelCase`.<br>- Módulos en `PascalCase`.<br>- Uso de `@Input` y `@Output` para comunicación entre componentes. | - Mantener los componentes pequeños y enfocados en una sola responsabilidad.<br>- Utilización de nuevas directivas como `@if`, `@for` o `@else` de Angular versión 20.<br>- No utilizar NgModules por nuevas recomendaciones de Angular versión 20. |

#### Back-End (C# / .NET)

**Resumen:** Como principales tecnologías, C# y .NET 11, enfocándose en un código limpio, seguro y mantenible bajo buenas prácticas de arquitectura, nomenclatura, validación, seguridad y pruebas.

| **Tecnología** | **Convención** | **Convenciones para código** |
|----------------|----------------|------------------------------|
| **C#** | Lenguaje principal. Usar sintaxis moderna (C# 12), convenciones de nomenclatura estándar de Microsoft, y programación orientada a objetos junto con patrones modernos (LINQ, records, async/await, etc.). | - Mantener el código limpio y bien estructurado.<br>- Usar comentarios para explicar la lógica compleja.<br>- Seguir las convenciones de nomenclatura de Microsoft. |
| **.NET** | Framework principal para el backend. Uso de **arquitectura en capas** (API, Application, Domain, Infrastructure). Enfoque en modularidad, mantenibilidad y soporte multiplataforma. | - Seguir las mejores prácticas de diseño de API REST.<br>- Utilizar anotaciones de validación para entradas de usuario.<br>- Implementar manejo de errores y excepciones de manera consistente. |
| **NuGet** | Herramienta de gestión y construcción del proyecto. Uso de un `.csproj` bien estructurado para gestionar dependencias, paquetes y perfiles de construcción. | - Mantener una estructura de proyecto coherente y organizada.<br>- Utilizar versiones específicas de dependencias para evitar conflictos.<br>- Documentar la configuración del `.csproj` para facilitar su comprensión. |
| **Entity Framework Core** | Framework de mapeo objeto-relacional. Uso de migraciones y anotaciones para definir entidades, relaciones y consultas. Enfoque en la eficiencia y optimización de acceso a datos. | - Definir entidades claras y bien estructuradas.<br>- Utilizar LINQ para operaciones complejas.<br>- Implementar estrategias de caché para mejorar el rendimiento. |
| **Scalar / OpenAPI** | Generación automática de documentación de la API REST. Versionado claro (`/api/v1`, `/api/v2`) y contratos visibles para clientes externos. | - Incluir ejemplos de solicitudes y respuestas en la documentación.<br>- Mantener la documentación actualizada con los cambios en la API.<br>- Utilizar herramientas de generación de documentación para automatizar el proceso. |

#### Mobile (Flutter / Dart)

| **Tecnología** | **Convención** | **Convenciones para código** |
|----------------|----------------|------------------------------|
| **Dart** | Lenguaje principal. Seguir Effective Dart; nombres de archivos en `snake_case`. | - Preferir `const` constructors.<br>- Widgets pequeños y reutilizables.<br>- Tipado estricto y null-safety. |
| **Flutter** | Framework multiplataforma. Separación por features y capas (presentation, domain, data). | - Mantener los widgets enfocados en una sola responsabilidad.<br>- Uso de `StatelessWidget` cuando sea posible.<br>- Reutilizar componentes compartidos. |

#### Embedded (C++ / Arduino)

| **Tecnología** | **Convención** | **Convenciones para código** |
|----------------|----------------|------------------------------|
| **C++** | Lenguaje principal. Seguir el Arduino Style Guide. | - Constantes en `UPPER_SNAKE_CASE`.<br>- Funciones en `camelCase`.<br>- Configuración de pines centralizada en `config.h`. |
| **Arduino** | Framework embebido. Sketch modular con librerías `Wire`, `SPI`, `PubSubClient`. | - Comentarios en código complejo.<br>- Evitar bloqueos en el loop principal.<br>- Manejo de errores de conexión MQTT. |

#### Edge API (Python / Flask)

| **Tecnología** | **Convención** | **Convenciones para código** |
|----------------|----------------|------------------------------|
| **Python** | Lenguaje principal. Seguir PEP 8. | - Type hints obligatorios.<br>- Docstrings en funciones públicas.<br>- Variables en `snake_case`. |
| **Flask** | Framework ligero para la API de borde. | - Blueprints por recurso.<br>- Manejo consistente de errores.<br>- Variables de entorno para configuración. |

#### Acceptance Tests (Gherkin / Cucumber)

| **Tecnología** | **Convención** | **Convenciones para código** |
|----------------|----------------|------------------------------|
| **Gherkin** | Lenguaje BDD. Un escenario por comportamiento. | - Uso de `Given/When/Then`.<br>- Nombres de archivos `.feature` por historia de usuario. |
| **Cucumber** | Framework de ejecución de escenarios. | - Steps reutilizables.<br>- Mantener escenarios sincronizados con el backlog. |

### 7.1.4. Software Deployment Configuration

En esta sección se documenta el proceso de despliegue de la Landing Page y la Frontend Web Application utilizando GitHub y Vercel como plataforma de hosting. Por otra parte, se despliega el RESTful Web Services utilizando **Railway** como plataforma de infraestructura en la nube.

El siguiente Deployment Diagram del modelo C4 ubica los componentes en los dispositivos del local, la capa Edge y la infraestructura cloud. Complementa los pasos de publicación: una aplicación desplegada no equivale por sí sola a la instalación del hardware o a la puesta en marcha de la pasarela local. El modelo y su justificación arquitectónica se explican en la [sección 4.3.3](#433-software-architecture-deployment-diagrams).

![Deployment Diagram C4 de ElectroLink](assets-emergentes/ElectroLinkDeploymentDiagram.png)

#### **Despliegue de la Landing Page**

Para que nuestra landing page esté disponible para todos nuestros usuarios, la publicamos como un sitio web utilizando la plataforma de GitHub. El proceso se llevó a cabo de la siguiente manera:

**1. Registro en GitHub**
Creamos una cuenta en GitHub para poder gestionar los repositorios del proyecto y almacenar el código de la Landing Page de **ElectroLink**.

**2. Creación del repositorio**
- Hicimos clic en el botón **“New”** para generar un nuevo repositorio.
- Le asignamos el nombre **“project-landing-page”** dentro de nuestra organización **Hampcoders-Emergentes**.

---
**3. Configuración del repositorio**
- Nos aseguramos de que el repositorio tenga visibilidad **pública** para permitir la integración con Vercel.
- Añadimos un archivo `README.md` inicial y configuramos un `.gitignore` adecuado para excluir archivos innecesarios.

---
**4. Carga de los archivos de la landing page**
- Accedimos al repositorio creado.
- Subimos los archivos generados del proyecto (HTML, TailwindCSS, TypeScript, Astro).
- Verificamos que los cambios se hicieran en la rama principal (`main`/`master`).
- Finalmente, confirmamos la acción con **“Commit changes”** para guardar los archivos.

---
**5. Configuración en Vercel**
- Iniciamos sesión en [Vercel](https://vercel.com).
- Seleccionamos la opción **“New Project”** y vinculamos nuestra cuenta de GitHub.
- Importamos el repositorio **project-landing-page**.
- Configuramos el framework en **Astro** (Vercel lo detecta automáticamente en la mayoría de los casos).
- Definimos la rama de despliegue (`main`/`master`).

---
**6. Verificación del sitio web**
En pocos minutos, Vercel genera la URL pública del proyecto. Accedemos a esta dirección desde el navegador para confirmar que el sitio está activo y funcionando correctamente.

---
**7. Actualización del sitio**
- Cuando necesitemos modificar el sitio, solo debemos realizar commits en el repositorio y hacer **push** hacia la rama `main`/`master`.
- Vercel detecta automáticamente los cambios, vuelve a compilar el proyecto y lo despliega en línea.
- Los cambios estarán disponibles en producción en cuestión de segundos.

#### **Despliegue del Frontend Web Applications**

Para que nuestra Frontend Web Application esté disponible para todos nuestros usuarios, la publicamos como un sitio web utilizando la plataforma de GitHub. El proceso se llevó a cabo de la siguiente manera:

**1. Registro en GitHub**
Creamos una cuenta en GitHub para poder gestionar los repositorios del proyecto y almacenar el código de la Frontend Web Application de **ElectroLink**.

**2. Creación del repositorio**
- Hicimos clic en el botón **“New”** para generar un nuevo repositorio.
- Le asignamos el nombre **“project-frontend-web”** dentro de nuestra organización **Hampcoders-Emergentes**.

**3. Configuración del repositorio**
- Nos aseguramos de que el repositorio tenga visibilidad **pública** para permitir la integración con Vercel.
- Añadimos un archivo `README.md` inicial y configuramos un `.gitignore` adecuado para excluir archivos innecesarios.

**4. Carga de los archivos de la Frontend Web Application**
- Accedimos al repositorio creado.
- Subimos los archivos generados del proyecto (HTML, CSS, TypeScript, Angular).
- Verificamos que los cambios se hicieran en la rama principal (`main`/`master`).

**5. Configuración en Vercel**
- Iniciamos sesión en [Vercel](https://vercel.com).
- Seleccionamos la opción **“New Project”** y vinculamos nuestra cuenta de GitHub.
- Importamos el repositorio **project-frontend-web**.
- Configuramos el framework en **Angular** (Vercel lo detecta automáticamente en la mayoría de los casos).
- Definimos la rama de despliegue (`main`/`master`).
- Colocamos todas las variables de entorno necesarias para el correcto funcionamiento de la aplicación.
- Finalmente, hicimos clic en **“Deploy”** para iniciar el proceso de despliegue.

**6. Verificación del sitio web**
En pocos minutos, Vercel genera la URL pública del proyecto. Accedemos a esta dirección desde el navegador para confirmar que el sitio está activo y funcionando correctamente.

#### **Despliegue del RESTful Web Services (Railway)**

Para que nuestro RESTful Web Services esté disponible para todos nuestros usuarios, lo desplegamos utilizando **Railway** como plataforma de infraestructura en la nube. El proceso se llevó a cabo de la siguiente manera:

**1. Registro en GitHub**
Creamos una cuenta en GitHub para poder gestionar los repositorios del proyecto y almacenar el código del RESTful Web Services de **ElectroLink**.
- Creamos un repositorio llamado **project-backend-api** dentro de nuestra organización **Hampcoders-Emergentes**.

**2. Base de datos en Railway**
- Creamos un servicio de base de datos PostgreSQL en Railway para almacenar los datos de la aplicación.
- Configuramos los parámetros de la base de datos, incluyendo tamaño y credenciales de acceso.
- Obtenemos la URL de conexión (DATABASE_URL) para configurarla en el backend.

**3. Build en Railway**
- Conectamos el repositorio de GitHub **project-backend-api** con Railway.
- Railway detecta automáticamente el `Dockerfile` y compila el proyecto de C# y .NET 11.
- Se construye la imagen Docker y se despliega automáticamente.

**4. Configuración de variables de entorno**
- Configuramos las variables de entorno necesarias en Railway (DATABASE_URL, JWT_SECRET, etc.).
- Definimos la configuración de escalado automático para manejar la carga de tráfico.

**5. Verificación del servicio web**
- Accedemos a la URL proporcionada por Railway para confirmar que el servicio web está activo y funcionando correctamente.

#### **Despliegue de la Aplicación Móvil (Flutter)**

- Compilación de APK/AAB para Android y IPA para iOS.
- Firma con keystores/certificados almacenados como secretos del CI.
- Distribución de las builds a los testers/stakeholders mediante **Firebase App Distribution**, enviando las invitaciones por correo electrónico.
- Publicación final en Google Play y App Store.

#### **Despliegue del Edge API (Flask)**

- El Edge API se despliega en un **contenedor de Docker en Railway**.
- La imagen Docker se construye a partir del `Dockerfile` del proyecto Flask y se publica en Railway.
- Variables de entorno configuradas en Railway para el broker MQTT y el endpoint del backend.
- Escalado y monitoreo gestionados por la plataforma.

#### **Despliegue de la Aplicación Embebida (C++ / Arduino)**

- **Aplicación embebida:** desarrollo y compilación del firmware directamente en el navegador con Wokwi (compilador en la nube para Arduino/ESP32), simulación en línea del circuito y el código; flasheo/exportación del firmware (`bin`/`hex`) cuando se requiera desplegar en hardware físico; actualización OTA opcional en producción; configuración de pines y credenciales Wi-Fi en el sketch por dispositivo.

---


## 7.2. Solution Implementation

### 7.2.1. Sprint 1

Durante el primer sprint de implementación se estableció la primera versión de ElectroLink en tres frentes: la landing page de presentación, la aplicación web para el Manager del Local y la primera versión del backend modular que sostiene ambas. El trabajo se concentró en construir la base técnica de cada frente y en representar, sobre la aplicación web, los flujos definidos durante el diseño UX/UI.

En este sprint no se implementó la integración con dispositivos IoT ni la recepción de telemetría proveniente de sensores físicos. Las historias relacionadas con esos componentes quedaron fuera del alcance y se planificarán en iteraciones posteriores.


#### 7.2.1.1. Sprint Planning 1

En esta sección se especifican los aspectos principales del Sprint Planning Meeting del Sprint 1. Se inicia con una introducción y a continuación se coloca el cuadro de resumen del sprint planning meeting.

El objetivo del Sprint 1 fue establecer una primera versión de ElectroLink compuesta por la landing page, la aplicación web del Manager del Local y el backend modular, de modo que los flujos de las historias seleccionadas pudieran demostrarse y sirvieran de base para las iteraciones siguientes. Las historias seleccionadas corresponden a los tres frentes: landing page (EP01), aplicación web (EP03 a EP06) y backend (historias técnicas TS02, TS04, TS05 y TS06) del Capítulo III. La aplicación móvil no forma parte de este sprint: no tiene implementación asociada en el periodo y se planificará en la siguiente iteración.

| Campo | Detalle |
| :--- | :--- |
| **Sprint #** | Sprint 1 |
| **Sprint Planning Background** | |
| Date | 2026-10-01 |
| Time | 07:00 PM |
| Location | Virtual |
| Prepared By | Arostegui Alzamora, César Augusto |
| Attendees (to planning meeting) | Choy Robles, Vanessa May Lang / Valverde Portuguez, Natalia Ximena / Contreras López, Leandro Saúl / Machado Bracamonte, Ivo Marcelo / Arostegui Alzamora, César Augusto |
| Sprint 0 Review Summary | No aplica. Sprint 1 es el primer sprint de implementación del proyecto. |
| Sprint 0 Retrospective Summary | No aplica. La retrospectiva del Sprint 1 se registrará al cierre del sprint. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | Desarrollar la primera versión de ElectroLink: landing page de presentación, aplicación web del Manager del Local con los flujos de acceso, monitoreo, alertas, consumo, cumplimiento y bitácora, y el backend modular que los sostiene. **Métrica de cumplimiento:** las historias seleccionadas navegables en la demo web y landing, con sus endpoints disponibles en el backend. |
| Sprint 1 Velocity | **54 story points** completados. Es la suma de los story points de las 16 historias del sprint (TS02, TS04, TS06, US01, US07, US16, US17, US18, US21, US24, US31, US33, US36, US37, US38, US41), todas con sus tareas en estado Done. Es el primer sprint, por lo que no hay velocidad histórica para comparar. |
| Sum of Story Points | **54 story points** comprometidos en el sprint, según la estimación Fibonacci del Product Backlog. |

Fuera del alcance del sprint: integración con dispositivos IoT, recepción de telemetría real, procesamiento de sensores físicos y comunicación con hardware.

#### 7.2.1.2. Sprint Backlog 1

El Sprint Backlog 1 tiene como objetivo principal llevar a una primera versión demostrable la landing page, la aplicación web y el backend de ElectroLink, cubriendo las historias de usuario de esos tres frentes. Las tareas se controlan en el tablero de Trello del equipo.

| User Story Id | User Story Title | Task Id | Task Title | Description | Estimation (Hours) | Assigned To | Status (To-do / In-Process / To-Review / Done) |
| :---: | :--- | :---: | :--- | :--- | :---: | :--- | :---: |
| US01 | Conocimiento de propuesta de valor y acceso a aplicación web | T01 | Implementar la landing page | Secciones de propuesta de valor, navegación y vínculo hacia la aplicación web. | 16 | Arostegui Alzamora, César Augusto | Done |
| US01 | Conocimiento de propuesta de valor y acceso a aplicación web | T02 | Página Community con video del producto | Páginas /comunidad y /en/community con video, checklist de funcionalidades y llamada a la acción, enlazadas desde cabecera y pie. | 6 | Arostegui Alzamora, César Augusto | Done |
| US07 | Solicitud de demostración y contacto comercial | T03 | Endpoint público de solicitud de demostración | Registro de solicitudes de demo, consulta pública del recibo por id y listado de leads para administración. | 8 | Arostegui Alzamora, César Augusto | Done |
| US37 | Acceso seguro a la plataforma web | T04 | Vista de inicio de sesión y registro en la web | Formularios de acceso y registro con mapeo de los códigos de error del backend. | 8 | Arostegui Alzamora, César Augusto | Done |
| US37 | Acceso seguro a la plataforma web | T05 | Rutas de autenticación y validación JWT | Rutas /api/v1/auth, rotación de refresh tokens, validación de emisor, audiencia y vigencia, y autorización por recurso. | 12 | Arostegui Alzamora, César Augusto | Done |
| US37 | Acceso seguro a la plataforma web | T06 | Control de acceso por propiedad y refresco de claims | Propiedad de recursos en IAM y suscripciones; claims releídos en cada solicitud y token renovado en la cabecera X-Refreshed-Token. | 10 | Contreras López, Leandro Saúl | Done |
| US38 | Recuperación de acceso mediante correo | T07 | Recuperación de contraseña y envío por correo | Token de reinicio con hash SHA-256, vigencia de 15 minutos y uso único; puerto de correo con adaptadores SMTP y de registro. | 10 | Arostegui Alzamora, César Augusto | Done |
| US16, US21 | Estado de la red eléctrica del local y conectividad de sensores | T08 | Vistas de monitoreo en la web | Dashboard, detalle de equipos y estado de conectividad de sensores en la aplicación web. | 10 | Arostegui Alzamora, César Augusto | Done |
| US16, US18 | Estado de la red eléctrica y umbrales por equipo | T09 | Resumen de monitoreo y umbrales en backend | Resumen del dashboard en una sola consulta, riesgo de equipo, estado de red, conectividad de sensores y umbrales configurables por equipo. | 12 | Arostegui Alzamora, César Augusto | Done |
| US17 | Recepción de alertas automáticas de emergencia | T10 | Sincronización de alertas en tiempo real en la web | Cliente SignalR para el hub de alertas con reconexión y respaldo por sondeo; control de secuencia de alertas. | 12 | Arostegui Alzamora, César Augusto | Done |
| US17, TS02 | Recepción de alertas y distribución de alertas | T11 | Distribución, secuencia y reintentos de alertas en backend | Secuencia transaccional de cambios, endpoint delta de alertas, reportes manuales de anomalía con webhooks y reintentos con dead-letter en el outbox. | 14 | Arostegui Alzamora, César Augusto | Done |
| US36, TS06 | Selección de canales de notificación | T12 | Disponibilidad de canales y envío por canales externos | Endpoint de disponibilidad de canales (EMAIL, SMS, DASHBOARD_PUSH, WEBHOOK) y despacho de alertas a canales externos. | 10 | Arostegui Alzamora, César Augusto | Done |
| US36 | Selección de canales de notificación | T13 | Vista de preferencias de notificación | Vista de preferencias de canales de alerta en la aplicación web. | 6 | Arostegui Alzamora, César Augusto | Done |
| US24 | Consulta de consumo eléctrico por equipo | T14 | Vistas de consumo energético en la web | Vistas de energía y mapeo de la API de consumo. | 8 | Arostegui Alzamora, César Augusto | Done |
| US24 | Consulta de consumo eléctrico por equipo | T15 | Consumo en kWh, costos y calidad de datos en backend | Integración de potencia en kWh por equipo y periodo, reportes de costo, pronóstico y eficiencia, y marca de calidad de datos (dataQuality). | 14 | Arostegui Alzamora, César Augusto | Done |
| US31, US33 | Registro de checklist semanal y nivel de cumplimiento | T16 | Checklists, certificados, puntaje y dossier SST en backend | Registro de checklists y certificados, cálculo del puntaje de cumplimiento y dossier SST. | 10 | Arostegui Alzamora, César Augusto | Done |
| US31, US33 | Registro de checklist semanal y nivel de cumplimiento | T17 | Vistas de cumplimiento en la web | Vistas de certificados, checklist, puntaje y firma de conformidad. | 8 | Arostegui Alzamora, César Augusto | Done |
| US41 | Consulta de bitácora de acciones en tienda | T18 | Bitácora de auditoría con filtros | Vista de bitácora en la web y filtros por operador y recurso en backend. | 8 | Arostegui Alzamora, César Augusto | Done |
| TS04 | Generación de reporte SST | T19 | Generación de reportes PDF sin duplicados | Escritor PDF compartido, límite de intervalo configurable y respuesta 409 ante reportes duplicados en curso. | 8 | Arostegui Alzamora, César Augusto | Done |
| — | Sin historia de usuario (restricción general) | G01 | Estructura base del backend | Monolito modular sobre .NET 11, migraciones de EF Core, retiro de EnsureCreated, limpieza de material heredado y primera versión del backend. | 20 | Contreras López, Leandro Saúl | Done |
| — | Sin historia de usuario (restricción general) | G02 | Contratos de API | Errores RFC 7807 con códigos estables, listas paginadas, creación idempotente, límite de tasa, CORS configurable y documentación con Scalar. | 18 | Arostegui Alzamora, César Augusto | Done |
| — | Sin historia de usuario (restricción general) | G03 | Perfiles y usuarios | Creación de personal con cabecera Location y listado paginado de usuarios para administración. | 10 | Arostegui Alzamora, César Augusto | Done |
| — | Sin historia de usuario (restricción general) | G04 | Pruebas y contenedores | Proyecto de pruebas unitarias xUnit y exclusiones del contexto de imagen Docker. | 8 | Arostegui Alzamora, César Augusto | Done |
| — | Sin historia de usuario (restricción general) | G05 | Base de la aplicación web | Ocho contextos acotados con TypeScript estricto, alias, fuentes e iconos, primitivas compartidas, modo lanzador, directorio de tiendas y contratos de integración documentados. | 24 | Arostegui Alzamora, César Augusto | Done |
| — | Sin historia de usuario (restricción general) | G06 | Despliegue del frontend | Contenedor, configuración para Vercel y generación de variables de entorno de runtime. | 4 | Arostegui Alzamora, César Augusto | Done |

Las tareas G01 a G06 no dependen de una historia de usuario específica: son restricciones generales que la primera versión del backend y de la aplicación web requieren para ejecutarse, desplegarse y ser verificadas. Las tareas relacionadas con sensores, telemetría e integración IoT no fueron incluidas en este Sprint Backlog.

#### 7.2.1.3. Development Evidence for Sprint Review

Como resultado del Sprint 1 se obtuvo la landing page, la primera versión de la aplicación web del Manager del Local y la primera versión del backend de ElectroLink. La tabla registra, por repositorio, los commits relacionados con la implementación de las tareas del Sprint Backlog 1, identificados por su Task Id. Se excluyeron los commits de integración IoT y telemetría, los merges sin contenido propio y las plantillas iniciales de los repositorios. Los commits de pruebas se presentan en la sección 7.2.1.4.

| Repository | Branch | Task Id | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :---: | :--- | :--- | :--- | :---: |
| Hampcoders-Emergentes/project-landing-page | develop | T01 | e48d65f | feat: Implement landing page | — | 2026-10-05 |
| Hampcoders-Emergentes/project-landing-page | develop | T01 | 0c07b7b | fix: Simplify data attribute assignment in navigation groups | — | 2026-10-05 |
| Hampcoders-Emergentes/project-landing-page | develop | T01 | 7d856e3 | chore: Remove unused electrolink icon SVG file | — | 2026-10-05 |
| Hampcoders-Emergentes/project-landing-page | develop | T02 | c5f2e1e | feat(community): add Community page with product video | Agrega /comunidad y /en/community con el video del producto, checklist de funcionalidades y llamada a la acción, en ambos idiomas. | 2026-11-14 |
| Hampcoders-Emergentes/project-landing-page | develop | T02 | 97e355e | feat(nav): link Community page from header and footer | — | 2026-11-14 |
| Hampcoders-Emergentes/project-landing-page | develop | T01 | 6089a63 | chore(config): point web app link to deployed frontend | — | 2026-11-14 |
| Hampcoders-Emergentes/project-backend-api | develop | G01 | 42b9fb8 | feat: publish accumulated ElectroLink backend migration | Publica la base acumulada del backend: telemetría y alertas, acceso JWT, inventario, persistencia en PostgreSQL y reportes de migración. | 2026-10-27 |
| Hampcoders-Emergentes/project-backend-api | develop | T06 | a0d99f7 | feat: harden backend ownership and profile access | Refuerza la propiedad de recursos y el acceso a perfiles en IAM, catálogo y suscripciones. | 2026-10-29 |
| Hampcoders-Emergentes/project-backend-api | develop | T05 | 1582e0b | fix: Improve authorization and integrations | Refuerza la autorización por recurso con respuestas 403/404 y pruebas de regresión; mejora la seguridad de integraciones y webhooks idempotentes. | 2026-11-04 |
| Hampcoders-Emergentes/project-backend-api | develop | G01 | a231384 | chore: remove legacy handoff docs, task notes, tests and opencode skills | Retira la suite de pruebas previa y el material de traspaso que la fase 1 reemplaza. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G01 | bcbd093 | refactor(analytics): rename homeowner references to client | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G01 | 44646ad | feat(db): add EF Core migrations and remove EnsureCreated | Migraciones iniciales de AppDbContext y StoreManagementDbContext, aplicadas al iniciar; se eliminan los scripts SQL preliminares. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G01 | 908c5b9 | feat(db): add migration for operations, alert routing, reports and audit | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G01 | 3284913 | feat(store): wire new services and reset database schema setup | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T07 | b1935bb | feat(iam): add audit trail and harden password recovery | Tokens de reinicio guardados como hash SHA-256, vigencia de 15 minutos y de uso único; las decisiones de autorización quedan auditadas por middleware. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T07 | 53d9f32 | feat(shared): add email delivery port with SMTP and logging adapters | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T09 | 37899c8 | feat(store): add equipment risk, grid status and sensor connectivity | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T09 | 77e8016 | feat(store): add dashboard summary, equipment thresholds and realtime alerts | Los equipos gestionan sus umbrales; GET dashboard-summary en un conjunto de consultas; alertas CRITICAL se envían a los grupos del hub tras confirmar la transacción. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T11 | 8236c87 | fix(outbox): retry failed messages with backoff and dead-letter them | Reintenta con backoff exponencial y envía a dead-letter tras 8 intentos; una caída de la base de datos ya no detiene el host. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T15 | 0e1b7fb | feat(analytics): add energy cost, forecast and efficiency reports | Tarifas leídas desde configuración; reportes almacenados durante 24 horas. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T15 | f7ae861 | feat(analytics): replace homeowner analytics with store energy consumption | Integra la potencia medida en kWh por equipo y periodo (huecos mayores a 15 minutos no se integran); expone endpoints JSON y CSV de consumo. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T05 | 406e071 | refactor(iam): move authentication routes to /api/v1/auth | La recuperación de contraseña se unifica en el mismo controlador; el prefijo anterior queda como alias oculto. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T05 | 4c247dd | feat(iam): add refresh token rotation and anti-enumeration password reset | Rotación de refresh tokens con revocación de sesiones ante reúso; access tokens de 20 minutos; forgot-password responde siempre 200. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G02 | 83d7e5b | feat(api): unify error responses as RFC 7807 problem details | Toda respuesta 4xx/5xx usa application/problem+json, incluidos el middleware IAM y los desafíos JWT; se agregan el filtro Idempotency-Key y `PagedResponse<T>`. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G03 | f6acdd1 | feat(iam): let admins read any user and page the user list | GET /users/{id} para el dueño o administradores; GET /users paginado con totales; creación de personal idempotente con Location. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G03 | abce0a1 | feat(profiles): return the created or updated staff member | POST /staff-members responde 201 con StaffMemberResponse y Location; revocar la certificación responde 204. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T06 | 9e92e3e | feat(profiles): mark profile and subscription changes for token refresh | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T06 | 1c22710 | feat(iam): refresh profile claims per request and return new tokens | Los claims de rol y perfil se releen del estado actual; los cambios de perfil y la cancelación devuelven el token en X-Refreshed-Token. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G02 | a65599f | feat(api): page list endpoints and make creation POSTs idempotent | Listas con `PagedResponse<T>` o envolvente jerárquica; creaciones de informes, checklists, certificados y solicitudes con Idempotency-Key. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G02 | bfb6a14 | feat(api): register error handling, string enums and claim refresh | Registra el manejador de problemas, el almacén de idempotencia, la transformación de claims y el conversor de enums; expone cabeceras en CORS y mapea el hub de alertas. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T03 | ce870dc | feat(subscriptions): add public demo request endpoint | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T03 | 41bd5c9 | feat(subscriptions): make demo requests queryable | Consulta pública de recibo por id de solicitud y listado de leads para Admin/SuperAdmin con filtros y paginación. | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T12 | 6ec0fd1 | feat(alerts): dispatch alerts to realtime and external channels | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T11 | 3a1aad5 | feat(alerts): add manual anomaly reports, technician assignment and webhooks | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T16 | 15921c5 | feat(store): add compliance checklists, certificates, score and OHS dossier | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T18 | 9b63191 | feat(iam): filter store audit logs by operator and resource | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T19 | 7c6ed10 | refactor(shared): move PDF writer to shared and make interval limit configurable | — | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | T15 | 40dabf5 | feat(analytics): flag insufficient telemetry in predictions and comparisons | Las comparaciones incluyen dataQuality (SUFFICIENT o INSUFFICIENT_DATA), sampleCount y minimumSamples. | 2026-11-12 |
| Hampcoders-Emergentes/project-backend-api | develop | T11 | 0184732 | feat(alerts): sequence alert changes and expose a delta endpoint | Cada creación o cambio de estado toma la siguiente secuencia en la misma transacción; GET /alerts/changes?afterSequence= devuelve los cambios desde ese cursor. | 2026-11-12 |
| Hampcoders-Emergentes/project-backend-api | develop | T12 | 1e4713c | feat(alerts): expose notification channel readiness | GET /notification-channels informa EMAIL, SMS, DASHBOARD_PUSH y WEBHOOK como DELIVERED o LOG_ONLY, sin hosts ni credenciales. | 2026-11-12 |
| Hampcoders-Emergentes/project-backend-api | develop | T19 | e66505c | feat(reports): reject a duplicate in-flight report with 409 | Una segunda solicitud del mismo informe en generación responde 409 REPORT_IN_PROGRESS. | 2026-11-12 |
| Hampcoders-Emergentes/project-backend-api | develop | G02 | 423db73 | feat(errors): add stable error codes and sanitized problem details | Cada problema incluye errorCode; los errores de campo son listas de códigos (por ejemplo EMAIL_ALREADY_REGISTERED); detail se sanitiza. | 2026-11-12 |
| Hampcoders-Emergentes/project-backend-api | develop | G02 | 6560fe2 | feat(api): add global rate limiting and configurable CORS origins | Límite por usuario o por IP con 429, cabecera Retry-After y errorCode RATE_LIMITED; orígenes adicionales por configuración. | 2026-11-12 |
| Hampcoders-Emergentes/project-backend-api | develop | G02 | 6a9c951 | feat(cors): allow the Vercel frontend origin | — | 2026-11-12 |
| Hampcoders-Emergentes/project-backend-api | develop | G04 | 4225b24 | build(docker): exclude tests, docs, tools and local dev settings from context | El contexto de la imagen omite artefactos de compilación, herramientas, documentación y la configuración local de desarrollo. | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | G05 | d202dcf | feat(web): implement the store-manager web application | Ocho contextos acotados (iam, stores, monitoring, alerts, analytics, compliance, notifications, audit) con capas de dominio, aplicación, infraestructura y presentación; traducciones en y es. | 2026-11-11 |
| Hampcoders-Emergentes/project-frontend-web | develop | G05 | 415d8ef | build: configure strict TypeScript, path aliases and environments | Activa strict y strictTemplates, alias por contexto, archivos de entorno apiOrigin y tokens de diseño globales. | 2026-11-11 |
| Hampcoders-Emergentes/project-frontend-web | develop | G05 | ebda818 | chore(assets): add fonts, icon sprite and favicon | Fuentes Exo 2, sprite de iconos Tabler y favicon SVG propio. | 2026-11-11 |
| Hampcoders-Emergentes/project-frontend-web | develop | G05 | bf3e4f0 | docs: add backend integration contracts and frontend architecture | Guía de integración con el backend, referencia de endpoints y enums, contrato de errores y reglas de arquitectura. | 2026-11-11 |
| Hampcoders-Emergentes/project-frontend-web | develop | T10 | 896f13d | feat(realtime): connect to alerts hub with polling fallback | Cliente SignalR para /hubs/alerts con token en memoria, JoinStore/LeaveStore y reconexión con backoff; el sondeo solo corre si el hub no está conectado. | 2026-11-11 |
| Hampcoders-Emergentes/project-frontend-web | develop | T10 | 0a35042 | build: add @microsoft/signalr dependency | Cliente aprobado para el hub de alertas. | 2026-11-11 |
| Hampcoders-Emergentes/project-frontend-web | develop | T04 | 4f39a29 | feat(iam): add sign-up view and error code mapping | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | T08 | ab706be | feat(monitoring): update dashboard, equipment and connectivity views | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | T10 | a97cee2 | feat(alerts): sync active alerts and enforce alert sequence rules | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | G05 | 1049733 | feat(shared): add data-quality, skeleton, toast and error primitives | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | G05 | 0850552 | docs(api): sync backend integration contracts and error examples | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | T14 | 06e767f | feat(analytics): update energy views and API mapping | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | T17 | 515c4f8 | feat(compliance): update certificates, checklist, score and signature views | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | T13 | 2e05918 | feat(notifications): update preferences view | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | T18 | 050403e | feat(audit): update audit log view | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | G05 | 9f9e228 | feat(shell): add launcher mode without sidebar and grouped navigation | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | G05 | 6166f2b | feat(stores): add onboarding and store card grid to directory | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | G05 | 5bc637b | style(stores): replace repeated inline styles with utility classes | — | 2026-11-12 |
| Hampcoders-Emergentes/project-frontend-web | develop | G06 | 9eea8e8 | build: add container, Vercel and runtime environment generation | — | 2026-11-12 |

Las demostraciones de la primera versión del backend y de la aplicación web se presentan a continuación como evidencia visual complementaria.

##### Primera versión del Backend

\
![Primera versión del Backend](assets-emergentes/back1.jpeg)
\
![Primera versión del Backend](assets-emergentes/back2.jpeg)

##### Demo de la Aplicación Web

La demo de la aplicación web está orientada al Manager del Local y traslada a una interfaz navegable las vistas y recorridos definidos en los mock-ups y wireflows. Permite visualizar el acceso a la plataforma, el estado general del local, la gestión de alertas, la visualización de consumo, el historial y otras funciones contempladas en el diseño.

\
![Demo Aplicación Web](assets-emergentes/front1.jpeg)
\
![Demo Aplicación Web](assets-emergentes/front2.jpeg)
\
![Demo Aplicación Web](assets-emergentes/front3.jpeg)
\
![Demo Aplicación Web](assets-emergentes/front4.jpeg)

Las vistas de monitoreo eléctrico representan el comportamiento esperado de ElectroLink a nivel de interfaz; durante este sprint no se implementó comunicación con dispositivos IoT ni procesamiento de telemetría real.

#### 7.2.1.4. Testing Suite Evidence for Sprint Review

En esta sección se presenta el conjunto de pruebas automatizadas del Sprint 1 para los Web Services relacionados con las historias de usuario planificadas: pruebas unitarias del backend y escenarios de aceptación escritos en Gherkin (BDD). Los escenarios de aceptación cubren las historias de la landing page, la aplicación web y el backend que se seleccionaron en el Sprint Backlog 1.

El estado actual de las pruebas es el siguiente:

- **Pruebas unitarias:** proyecto xUnit `Electrolink.Backend.UnitTests` con 876 pruebas, que cubren las capas Application, ACL y Transform de los contextos acotados del backend.
- **Pruebas de aceptación BDD.** Los archivos `.feature` en Gherkin abarcan US01 a US42. La suite inicial tiene Steps de navegador para siete escenarios de la landing (US01–US07, etiqueta `@smoke`) en `project-acceptance-tests/steps/landing.cjs`. El 3 de diciembre de 2026 pasaron **7 escenarios y 42 Steps** en local. Para US02 se añadió a la landing un caso documentado por [SUNAFIL](https://www.gob.pe/institucion/sunafil/noticias/348010-operaciones-arcos-dorados-cumplio-con-cancelar-la-multa-impuesta-por-sunafil-a-consecuencia-del-accidente-mortal-de-dos-jovenes-trabajadores). Queda pendiente implementar los Steps de los demás escenarios.
- **Pruebas de integración:** no se incluyen en este sprint. El frontend y la landing page no registran pruebas automatizadas en los commits del periodo.

##### Repositorios de control de versiones de Testing

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :---: | :--- | :--- | :---: |
| Hampcoders-Emergentes/project-backend-api | feat/testing | f485295 | test(unit): add unit test project for application, ACL and transform layers | Reemplaza el proyecto de caracterización retirado con 876 pruebas xUnit para Application/Internal, Interfaces/ACL e Interfaces/REST/Transform en todos los contextos acotados. Usa un fake basado en DispatchProxy en lugar de una librería de mocking. | 2026-11-12 |
| Hampcoders-Emergentes/project-backend-api | feat/testing | ccaffe8 | build(tests): point solution at the unit test project | — | 2026-11-12 |
| Hampcoders-Emergentes/project-acceptance-tests | master | 68804ae | feat(acceptance-tests): Add feature files for monitoring, energy management, compliance, and access control | — | 2026-11-14 |

##### Pruebas unitarias

Capturas de la ejecución de las pruebas unitarias del backend (`Electrolink.Backend.UnitTests`).

\
![Resultados de pruebas unitarias del backend](assets/cap7/sprint1/testing-suite-evidence/unit-tests-api-screenshot-1.png)
\
![Carpeta de pruebas unitarias del backend](assets/cap7/sprint1/testing-suite-evidence/unit-tests-api-screenshot-2.png)

##### Pruebas de aceptación BDD

Las capturas siguientes muestran los archivos de escenarios. La [salida de Cucumber de la nueva suite de landing](assets/cap7/sprint1/testing-suite-evidence/landing-smoke-results.txt) registra los resultados reales; las capturas originales por sí solas no representan una ejecución.

\
![Repositorio de pruebas de aceptación BDD](assets/cap7/sprint1/testing-suite-evidence/acceptance-tests-screenshot-1.png)
\
![Primera User Story de pruebas de aceptación BDD](assets/cap7/sprint1/testing-suite-evidence/acceptance-tests-screenshot-2.png)

#### 7.2.1.5. Execution Evidence for Sprint Review

Durante el Sprint 1 el equipo entregó una primera versión demostrable de tres frentes de ElectroLink: la landing page, la aplicación web del Manager del Local y el backend. La aplicación web permite iniciar sesión, consultar el dashboard de monitoreo del local, revisar alertas, consumo energético, cumplimiento SST y la bitácora de auditoría, y la landing page presenta la propuesta de valor y dirige a la aplicación web.

Acceso a la aplicación web desplegada:

- **URL de la aplicación web:** [https://project-frontend-web-gamma.vercel.app/](https://project-frontend-web-gamma.vercel.app/)
- **URL de la landing page:** [https://project-landing-page-btvxs9m9l-legendnts-projects.vercel.app](https://project-landing-page-btvxs9m9l-legendnts-projects.vercel.app)

**Capturas de las principales vistas implementadas**

![Captura 1: Landing page (vista principal)](assets/cap7/sprint1/execution-evidence/landing-page.png)

![Captura 2: Landing page (sección Community)](assets/cap7/sprint1/execution-evidence/landing-community.png)

![Captura 3: Inicio de sesión en la aplicación web](assets/cap7/sprint1/execution-evidence/web-login.png)

![Captura 4: Dashboard de monitoreo del local](assets/cap7/sprint1/execution-evidence/web-dashboard.png)

![Captura 5: Detalle de equipos y conectividad de sensores](assets/cap7/sprint1/execution-evidence/web-equipment-detail.png)

![Captura 6: Alertas en tiempo real](assets/cap7/sprint1/execution-evidence/web-alerts.png)

![Captura 7: Consumo energético por equipo](assets/cap7/sprint1/execution-evidence/web-energy.png)

![Captura 8: Cumplimiento SST (checklist, certificados y puntaje)](assets/cap7/sprint1/execution-evidence/web-compliance.png)

![Captura 9: Bitácora de auditoría con filtros](assets/cap7/sprint1/execution-evidence/web-audit-log.png)

**Video de demostración**: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQCVTxSy3QwyT6rULfyloh23AeC2VBWMO70tcxfV6sF3SM8?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vHKlVB>

#### 7.2.1.6. Services Documentation Evidence for Sprint Review

En este Sprint se logró documentar los Web Services del backend con OpenAPI, publicada mediante Scalar en el despliegue de producción. La documentación incluye la descripción de cada endpoint, sus parámetros, los verbos HTTP soportados y los esquemas de respuesta, lo que permite a los integrantes del equipo y a los consumidores de la API probar las llamadas directamente desde el navegador. Los endpoints implementados en este Sprint se asocian con las tareas T03 (solicitud de demostración), T05 y T07 (autenticación y recuperación de contraseña), y T09 (resumen del dashboard de monitoreo) del Sprint Backlog 1.

- **URL de la documentación desplegada (Scalar):** [https://project-backend-api-production-94da4e71.up.railway.app/scalar/v1](https://project-backend-api-production-94da4e71.up.railway.app/scalar/v1)
- **Repositorio de Web Services:** [https://github.com/Hampcoders-Emergentes/project-backend-api](https://github.com/Hampcoders-Emergentes/project-backend-api)

**Endpoints documentados en el Sprint 1**

| Historia / Tarea | Acción implementada | Verbo HTTP | Endpoint | Parámetros principales |
| :---: | :--- | :---: | :--- | :--- |
| US07 / T03 | Registrar solicitud de demostración | POST | `/api/v1/contact-requests` | Cuerpo JSON con los datos de contacto |
| US07 / T03 | Consultar solicitudes de demostración (administración) | GET | `/api/v1/contact-requests` | `page`, `pageSize`, `status` |
| US07 / T03 | Consultar recibo de una solicitud por id | GET | `/api/v1/contact-requests/{requestId}` | `requestId` (ruta) |
| US37 / T05 | Iniciar sesión | POST | `/api/v1/auth/sign-in` | Cuerpo JSON con credenciales |
| US37 / T05 | Registrar cuenta | POST | `/api/v1/auth/sign-up` | Cuerpo JSON con datos de registro |
| US37 / T05 | Renovar sesión con refresh token | POST | `/api/v1/auth/refresh` | Refresh token |
| US37 / T06 | Refrescar claims de autorización | POST | `/api/v1/auth/refresh-claims` | Token de sesión vigente |
| US38 / T07 | Solicitar restablecimiento de contraseña | POST | `/api/v1/auth/forgot-password` | Cuerpo JSON con correo |
| US38 / T07 | Restablecer contraseña con token | POST | `/api/v1/auth/reset-password` | Token de un solo uso y nueva contraseña |
| US16, US18 / T09 | Obtener resumen del dashboard de monitoreo | GET | `/api/v1/stores/{storeId}/dashboard-summary` | `storeId` (ruta) |

**Sintaxis de llamada, ejemplo y explicación de respuesta por acción**

Para cada acción se detalla el verbo, la sintaxis de la llamada, los parámetros, un ejemplo con datos de muestra y la explicación del response. Estos detalles se completan con la documentación de Scalar.

![Acción: Registrar solicitud de demostración (POST /api/v1/contact-requests)](assets/cap7/sprint1/services-documentation-evidence/post-contact-requests.png)

![Acción: Consultar solicitudes de demostración (GET /api/v1/contact-requests)](assets/cap7/sprint1/services-documentation-evidence/get-contact-requests.png)

![Acción: Iniciar sesión (POST /api/v1/auth/sign-in)](assets/cap7/sprint1/services-documentation-evidence/post-sign-in.png)

![Acción: Restablecer contraseña (POST /api/v1/auth/reset-password)](assets/cap7/sprint1/services-documentation-evidence/post-reset-password.png)

![Acción: Resumen del dashboard de monitoreo (GET /api/v1/stores/{storeId}/dashboard-summary)](assets/cap7/sprint1/services-documentation-evidence/get-dashboard-summary.png)

**Commits relacionados con la documentación de Web Services en este Sprint**

| Repository | Branch | Task Id | Commit Id | Commit Message | Commited on (Date) |
| :--- | :--- | :---: | :---: | :--- | :---: |
| Hampcoders-Emergentes/project-backend-api | develop | G01 | 6aa6bb4 | build: target .NET 11 | 2026-11-11 |
| Hampcoders-Emergentes/project-backend-api | develop | G02 | 5f3d6e7 | feat(api): replace Scalar with Scalar and harden CORS and JWT config | 2026-11-11 |

#### 7.2.1.7. Software Deployment Evidence for Sprint Review

En este Sprint el equipo desplegó los productos digitales de ElectroLink en proveedores cloud, de forma que la landing page, la aplicación web y el backend fueran accesibles desde internet para la revisión del Sprint. Las tareas de despliegue corresponden a G06 (despliegue del frontend) y a la configuración del contenedor y de las variables de entorno del backend (G01 y G02 del Sprint Backlog 1).

Los procesos realizados fueron los siguientes:

1. **Creación de cuentas en los proveedores cloud:** cuenta de GitHub de la organización Hampcoders-Emergentes para el control de versiones, cuenta de Vercel para la landing page y la aplicación web, y cuenta de Railway para el backend.
2. **Configuración de recursos en Vercel:** conexión del repositorio del frontend, configuración de build y generación de variables de entorno de runtime a partir de la configuración del contenedor (G06).
3. **Configuración de recursos en Railway:** creación del servicio del backend a partir del repositorio, configuración de variables de entorno, cadena de conexión a la base de datos y dominio público de la API.
4. **Contenedorización del backend:** construcción de la imagen Docker del backend con exclusiones del contexto de imagen para reducir su tamaño (G04).
5. **Verificación del despliegue:** comprobación de que la landing page, la aplicación web y la documentación Scalar responden en sus URL públicas.

**Productos desplegados**

| Producto | Proveedor cloud | URL de producción | Configuración relevante |
| :--- | :---: | :--- | :--- |
| Landing page | Vercel | [https://project-landing-page-btvxs9m9l-legendnts-projects.vercel.app](https://project-landing-page-btvxs9m9l-legendnts-projects.vercel.app) | - |
| Aplicación web (Manager del Local) | Vercel | [https://project-frontend-web-gamma.vercel.app/](https://project-frontend-web-gamma.vercel.app/) | Variables de entorno de runtime, contenedor y configuración para Vercel |
| Backend (Web Services y documentación Scalar) | Railway | [https://project-backend-api-production-94da4e71.up.railway.app/scalar/v1](https://project-backend-api-production-94da4e71.up.railway.app/scalar/v1) | Imagen Docker, variables de entorno y dominio público |

**Capturas de los pasos de despliegue**

![Captura 1: Cuenta y organización en GitHub](assets/cap7/sprint1/deployment-evidence/github-organization.png)

![Captura 2: Proyecto de la landing page en Vercel (despliegue en producción)](assets/cap7/sprint1/deployment-evidence/vercel-landing.png)

![Captura 3: Proyecto de la aplicación web en Vercel (variables de entorno)](assets/cap7/sprint1/deployment-evidence/vercel-frontend.png)

![Captura 4: Servicio del backend en Railway (despliegue y variables de entorno)](assets/cap7/sprint1/deployment-evidence/railway-backend.png)

#### 7.2.1.8. Team Collaboration Insights for Sprint Review

En esta sección se presentan los analíticos de colaboración del equipo de desarrollo durante el Sprint 1, obtenidos de los repositorios de control de versiones en GitHub.

**Analíticos de colaboración en GitHub**

![Captura: Analíticos de contribución (commits por integrante) del repositorio project-landing-page](assets/cap7/sprint1/team-collaboration-insights/contributors-landing-page.png)

![Captura: Analíticos de contribución (commits por integrante) del repositorio project-backend-api](assets/cap7/sprint1/team-collaboration-insights/contributors-backend-api.png)

![Captura: Analíticos de contribución (commits por integrante) del repositorio project-frontend-web](assets/cap7/sprint1/team-collaboration-insights/contributors-frontend-web.png)


---
## 7.2.2. Sprint 2

En esta sección se registra y explica el avance en términos de producto y trabajo colaborativo para el **Sprint 2** de **ElectroLink**, centrado principalmente en el desarrollo de la aplicación ya funcional tanto en la aplicación móvil (`project-mobile-app`) como en la aplicación web (`project-frontend-web`), abarcando flujos operativos en tienda, telemetría, alertas, notificaciones, sincronización/despliegue y documentación técnica.

---

### 7.2.2.1. Sprint Planning 2

En esta sección se especifican los aspectos principales de la reunión de planificación del **Sprint 2**, iniciando con una introducción y presentando a continuación el cuadro resumen correspondiente.

| Campo | Detalle |
| :--- | :--- |
| **Sprint #** | Sprint 2 |
| **Sprint Planning Background** | |
| **Date** | `2026-11-16` |
| **Time** | `07:00 PM` |
| **Location** | `Virtual` |
| **Prepared By** | `Arostegui Alzamora, César Augusto` |
| **Attendees (to planning meeting)** | Arostegui Alzamora, Cesar Augusto / Choy Robles, Vanessa May Lang / Valverde Portuguez, Natalia Ximena / Contreras López, Leandro Saul / Machado Bracamonte, Ivo Marcelo |
| **Sprint 1 Review Summary** | `Se validaron los avances incrementales del Sprint 1 en el producto de software (landing/acceso inicial, autenticación y bases del monitoreo eléctrico y alertas). Los miembros del equipo destacaron la integración inicial entre componentes y la claridad de los flujos core, mientras que el Product Owner solicitó reforzar la trazabilidad de estados críticos, la precisión en los reportes y la consistencia visual en las vistas operativas.` |
| **Sprint 1 Retrospective Summary** | `El equipo valoró positivamente la coordinación continua, la división de tareas por módulos y el uso de prácticas ágiles para destrabar incidencias técnicas. Como oportunidades de mejora, se identificó la necesidad de afinar la estimación de historias con mayor complejidad técnica/analítica, estandarizar criterios de aceptación antes del desarrollo y mantener actualizada la documentación de avance durante el sprint.` |
| **Sprint Goal & User Stories** | |
| **Sprint 2 Goal** | Consolidar la aplicación funcional de ElectroLink en sus componentes móvil y web, cubriendo los flujos operativos de seguridad y emergencia en tienda, la supervisión de la red eléctrica y conectividad de sensores, la gestión de alertas y notificaciones, el diseño espacial y turnos del local, y la trazabilidad/reportes de cumplimiento. Métrica de cumplimiento: 100 % de las historias de usuario y work-items planificados completados y verificados al cierre del sprint. |
| **Sprint 2 Velocity** | `Por definir según la velocidad real consolidada del Sprint 1 y la capacidad neta del equipo para el Sprint 2 (la tabla del Product Backlog del documento registra 162 Story Points en total entre las 48 historias priorizadas).` |
| **Sum of Story Points** | `Por completar con la selección exacta de historias asignadas al Sprint 2 en el tablero del sprint (el backlog total priorizado suma 162 Story Points across 48 historias).` |

---

### 7.2.2.2. Sprint Backlog 2

El objetivo principal del **Sprint 2** es consolidar la aplicación funcional de **ElectroLink**, conectando los flujos operativos de seguridad y emergencia en tienda, la supervisión de la red eléctrica y conectividad de sensores, la gestión de alertas y notificaciones, el diseño espacial y turnos del local, y la trazabilidad/reportes de cumplimiento.

| Sprint # | User Story Id | User Story Title | Work-Item / Task Id | Work-Item / Task Title | Description | Estimation (Hours) | Assigned To | Status (To-do / In-Process / To-Review / Done) |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| Sprint 2 | US09 | Reporte operativo de anomalía en equipo | T2-01 | Flujo de reporte de anomalías con soporte de fotografía | Permitir reportar anomalías percibidas en equipos con identificación de equipo, manejo de foto y respaldo ante pérdida de conexión o reporte duplicado. | `[8h]` | `Todos` | Done |
| Sprint 2 | US11 | Confirmación de condición segura para limpieza | T2-02 | Verificación y confirmación de condición segura de área/limpieza | Validar estado seguro del área/circuito para limpieza o mostrar aviso de no limpieza / sin verificación cuando corresponda. | `[8h]` | `Todos` | Done |
| Sprint 2 | US12 | Consulta de protocolo de apagado seguro | T2-03 | Consulta y visualización de protocolo de apagado seguro | Exponer y mostrar los pasos de apagado seguro por equipo o guía de emergencia operativa, incluyendo respaldo local. | `[8h]` | `Todos` | Done |
| Sprint 2 | US42 | Activación de pausa temporal de interacción del panel | T2-04 | Control de pausa temporal de interacción del panel | Permitir pausar temporalmente la interacción del panel durante el aseo manteniendo la señal de riesgo e interrumpiendo ante fuga crítica. | `[4h]` | `Todos` | Done |
| Sprint 2 | US16 | Consulta de estado de la red eléctrica del local | T2-05 | Consulta y visualización de estado de red y telemetría | Consultar y mostrar el estado técnico de la red eléctrica, lecturas en vivo e historial con ventanas temporales y aviso sin conexión. | `[20h]` | `Todos` | Done |
| Sprint 2 | US17 | Recepción de alertas automáticas de emergencia | T2-06 | Emisión, panel de emergencia y recepción de alertas críticas | Gestionar alertas automáticas ante condiciones críticas, panel de emergencia con mantener-para-alertar/llamada y respaldo por canal alternativo. | `[12h]` | `Todos` | Done |
| Sprint 2 | US18 | Definición de límites de temperatura y amperaje por equipo | T2-07 | Configuración y validación de umbrales por equipo | Definir y validar límites de temperatura y amperaje por equipo para adaptar la evaluación de alertas y mostrar valores por defecto si faltan. | `[12h]` | `Todos` | Done |
| Sprint 2 | US21 | Consulta de estado de conexión de sensores | T2-08 | Monitoreo de conectividad de sensores y dispositivos | Consultar el estado de conexión de cada sensor/dispositivo, última señal y aviso ante desconexión o pérdida de conexión. | `[8h]` | `Todos` | Done |
| Sprint 2 | US35 | Registro de cuentas para trabajadores | T2-09 | Onboarding de trabajadores y acceso mediante código QR | Soportar registro/incorporación de trabajadores, acceso e onboarding mediante código QR y validación de datos/duplicidad. | `[12h]` | `Todos` | Done |
| Sprint 2 | US36 | Selección de canales de notificación preferidos | T2-10 | Configuración y disponibilidad de canales de notificación | Permitir gestionar canales de notificación, orden de entrega/respaldo y verificación de disponibilidad de canales/rutas. | `[8h]` | `Todos` | Done |
| Sprint 2 | US39 | Ordenamiento de equipos según distribución de cocina | T2-11 | Plano del local en modos en vivo y edición | Permitir organizar y visualizar la distribución espacial de equipos del local y su estado en modos en vivo y edición. | `[20h]` | `Todos` | Done |
| Sprint 2 | US30 | Descarga de reporte de seguridad para fiscalización | T2-12 | Generación y descarga de reporte de seguridad para fiscalización | Consolidar eventos de seguridad del periodo y habilitar la descarga del reporte formal para inspección, manejando periodos sin datos o fallos. | `[20h]` | `Todos` | Done |
| Sprint 2 | TS02 | Distribución de alertas en el módulo Alert Management | T2-13 | Distribución de alertas por severidad y destino en API | Clasificar eventos por severidad y dirigir alertas a destinos definidos con manejo de severidad sin clasificar o destino no disponible. | `[20h]` | `Todos` | Done |
| Sprint 2 | TS03 | Sincronización del panel tras pérdida de conexión en el módulo Electrical Monitoring | T2-14 | Sincronización y retención de eventos tras pérdida de red | Recuperar y sincronizar mediciones/eventos retenidos tras interrupción de conexión conservando marca temporal y controlando límites locales. | `[32h]` | `Todos` | Done |
| Sprint 2 | TS06 | Envío de notificaciones mediante proveedor externo desde el módulo Notifications | T2-15 | Integración de envío de notificaciones con proveedor externo | Despachar notificaciones críticas mediante proveedor externo/canales alternativos con registro de entrega, reintento o aviso de destino faltante. | `[12h]` | `Todos` | Done |

---

### 7.2.2.3. Development Evidence for Sprint Review

Durante el **Sprint 2**, los avances de implementación se concentraron en la aplicación móvil en Flutter (`Hampcoders-Emergentes/project-mobile-app`, rama `main`) y en la aplicación web en Angular (`Hampcoders-Emergentes/project-frontend-web`, rama `master`), construyendo la navegación operativa, el monitoreo/telemetría, el manejo de alertas y notificaciones, el soporte de turnos/invitaciones QR y la integración con servicios/notificaciones.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `4f789a9` | first commit | `[Commit inicial del repositorio móvil]` | `13/11/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `bc88fce` | Implement ElectroLink worker mobile flow | `[Implementación del flujo móvil para trabajador en ElectroLink]` | `30/11/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `a04bac2` | Add worker emergency guide and kitchen card imagery | `[Incorporación de guía de emergencia para trabajador e imágenes de tarjetas de cocina]` | `30/11/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `6fe2eda` | Redesign ElectroLink worker mobile experience | `[Rediseño de la experiencia móvil del trabajador en ElectroLink]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `dee81a2` | docs: Enhance anomaly report functionality and integrate photo handling | `[Mejora del reporte de anomalías e integración de manejo de fotografías]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `b0f7b6e` | Add worker QR onboarding and fix Flutter Web startup | `[Incorporación de onboarding QR para trabajadores y corrección de inicio en Flutter Web]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `9814b5a` | feat: redesign worker sign-in and onboarding | `[Rediseño del inicio de sesión y onboarding del trabajador]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `15edec7` | feat: integrate telemetry and staff and worker navigation | `[Integración de telemetría y navegación para roles staff y worker]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `3767621` | feat: mobile-first navigation and ergonomics refactor | `[Refactorización de navegación mobile-first y ergonomía]` | `03/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `8bc7e80` | feat: complete mobile-first nav refactor (5 destinations, Limpieza in Más) | `[Completado de navegación mobile-first con 5 destinos y Limpieza en Más]` | `03/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `cce5d24` | feat: restore floating glass pill navigation in MobileNavBar | `[Restauración de barra de navegación flotante estilo glass pill en MobileNavBar]` | `03/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `4214ee5` | feat(worker): add emergency panel with hold-to-alert and call buttons | `[Panel de emergencia para trabajador con mantener-para-alertar y botones de llamada]` | `03/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `4214ee5` | refactor(nav): show icon-only items in the worker bottom bar | `[Ajuste de barra inferior del trabajador para mostrar únicamente íconos]` | `03/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `26243f3` | style: apply dart format across codebase | `[Aplicación de formato estándar de Dart en el código base]` | `03/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `a5daefb` | feat(stores): tabulate devices and workers and clarify setup forms | `[Tabulación de dispositivos y trabajadores y mejora de formularios de configuración]` | `30/11/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `1711627` | feat(i18n): add translations for audit, compliance, notifications and floor plan | `[Soporte de internacionalización para auditoría, cumplimiento, notificaciones y plano]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `9424331` | feat(stores): add safety status, layout polling and editor draft | `[Estado de seguridad, polling de layout y borrador de editor en locales]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `0594610` | feat(stores): redesign floor plan with live and edit modes | `[Rediseño del plano del local con modos en vivo y edición]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `6d9e5f6` | Merge pull request #1 from Hampcoders-Emergentes/develop | `[Fusión del pull request #1 desde la rama develop]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `44e3c83` | feat: add worker invite functionality with QR code generation | `[Funcionalidad de invitación de trabajadores con generación de código QR]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `8c906f7` | feat(shifts): add QR code scanning functionality for worker invites | `[Escaneo de código QR en turnos para invitaciones de trabajadores]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `b58d085` | feat(notifications): expose the owner's delivery order as a port | `[Exposición del orden de entrega del propietario como puerto de notificaciones]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `ef90d07` | feat(notifications): show always-on alerts, fallback order and readiness | `[Visualización de alertas siempre activas, orden de respaldo y disponibilidad]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `63c4da6` | feat(notifications): add provider-aware readiness and route test button | `[Verificación de disponibilidad por proveedor y botón de prueba de rutas]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `f7903af` | feat(alerts): add archive and restore functionality for resolved alerts | `[Archivo y restauración de alertas resueltas]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `a87546c` | feat(stores): add fast-food kitchen template and equipment suggestions | `[Plantilla de cocina de comida rápida y sugerencias de equipos]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `32c7928` | refactor(components): Update angular components to have.html, .css and | `[Refactorización de componentes Angular a estructura .html, .css y .ts]` | `01/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `4d720c6` | feat(monitoring): add historical telemetry dashboard with presets and chart | `[Dashboard de telemetría histórica con presets y gráfico]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `cc34a6e` | fix(stores): wipe revealed device key on expiry, dismiss and leave | `[Limpieza de clave de dispositivo revelada al expirar, cerrar o salir]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `42529da` | feat(stores): let managers view a device key again | `[Visualización de clave de dispositivo nuevamente por parte de managers]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `97d5af6` | feat(shared): add adaptive polling for realtime-backed sections | `[Polling adaptativo para secciones respaldadas en tiempo real]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `2e33b7d` | feat(monitoring): stream live readings and alerts into equipment history | `[Transmisión en vivo de lecturas y alertas hacia el historial de equipos]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `18da1fc` | fix(monitoring): draw the history chart at real pixel size | `[Renderizado del gráfico de historial a tamaño real de píxeles]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `02e82ea` | feat(stores): add shift presets, overlap warning and calendar helpers | `[Presets de turnos, advertencia de solapamiento y utilidades de calendario]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `d97c1aa` | feat(stores): add day timeline and month calendar to the shift roster | `[Línea de tiempo diaria y calendario mensual en la programación de turnos]` | `02/12/2026` |
| `Hampcoders-Emergentes/project-frontend-web` | `master` | `152ad1a` | feat(monitoring): add 15 min and 1 h history windows with sparse-data zoom | `[Ventanas de historial de 15 min y 1 h con zoom para datos dispersos]` | `02/12/2026`

---

### 7.2.2.4. Testing Suite Evidence for Sprint Review

En esta sección se detallan las pruebas automatizadas ejecutadas en el **Sprint 2** (pruebas de widgets/UI en Flutter, pruebas de servicios/componentes y escenarios BDD en Gherkin/Steps para validar los flujos de operación, monitoreo, alertas y notificaciones).


#### Relación de Tests Diseñados
* **Pruebas de UI / Widgets (`project-mobile-app`):** Pruebas de widgets para validar la interfaz actual del trabajador (`test: update widget tests to match current worker UI`) y la cobertura del panel de emergencia y la navegación con íconos en la barra inferior del trabajador (`test(worker): cover emergency panel and icon-only navigation`).
* **Unit Tests / Integration Tests:** `[Indicar clases, servicios o componentes probados en backend/web/móvil y comportamientos verificados]`.

#### Integration Tests / Acceptance Tests (BDD — Gherkin y Steps)
```gherkin
Feature: Operación móvil, monitoreo en vivo y gestión de alertas en ElectroLink
  Como colaborador o administrador del local
  Quiero operar desde la aplicación móvil y el panel web con monitoreo, alertas y notificaciones
  Para responder con rapidez y mantener la continuidad del local

  Scenario: Activación de alerta desde el panel de emergencia del trabajador
    Given el trabajador se encuentra autenticado en la aplicación móvil de ElectroLink
    And accede al panel de emergencia en su vista operativa
    When activa la alerta mediante el control de emergencia o realiza una llamada de soporte
    Then el sistema registra o dispara la acción de emergencia correspondiente
    And muestra la confirmación visual al usuario

  Scenario: Monitoreo de telemetría histórica y alertas en tiempo real
    Given existen lecturas y eventos registrados para los equipos del local
    When el usuario consulta el monitoreo o selecciona una ventana de historial (15 min o 1 h)
    Then el sistema actualiza las lecturas y alertas mostradas en la interfaz

En esta sección se detallan las pruebas automatizadas ejecutadas en el **Sprint 2** (pruebas de widgets/UI en Flutter, pruebas de servicios/componentes y escenarios BDD en Gherkin/Steps para validar los flujos de operación, monitoreo, alertas y notificaciones).

* **Testing Repository URL:** `[https://github.com/Hampcoders-Emergentes/project-acceptance-tests.git]`

#### Relación de Tests Diseñados
* **Pruebas de UI / Widgets (`project-mobile-app`):** Pruebas de widgets para validar la interfaz actual del trabajador (`test: update widget tests to match current worker UI`) y la cobertura del panel de emergencia y la navegación con íconos en la barra inferior del trabajador (`test(worker): cover emergency panel and icon-only navigation`).
* **Unit Tests / Integration Tests:** `[Indicar clases, servicios o componentes probados en backend/web/móvil y comportamientos verificados]`.

#### Integration Tests / Acceptance Tests (BDD — Gherkin y Steps)
```gherkin
Feature: Operación móvil, monitoreo en vivo y gestión de alertas en ElectroLink
  Como colaborador o administrador del local
  Quiero operar desde la aplicación móvil y el panel web con monitoreo, alertas y notificaciones
  Para responder con rapidez y mantener la continuidad del local

  Scenario: Activación de alerta desde el panel de emergencia del trabajador
    Given el trabajador se encuentra autenticado en la aplicación móvil de ElectroLink
    And accede al panel de emergencia en su vista operativa
    When activa la alerta mediante el control de emergencia o realiza una llamada de soporte
    Then el sistema registra o dispara la acción de emergencia correspondiente
    And muestra la confirmación visual al usuario

  Scenario: Monitoreo de telemetría histórica y alertas en tiempo real
    Given existen lecturas y eventos registrados para los equipos del local
    When el usuario consulta el monitoreo o selecciona una ventana de historial (15 min o 1 h)
    Then el sistema actualiza las lecturas y alertas mostradas en la interfaz
```

#### Commits de Testing del Sprint 2

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `b889ee2` | test: update widget tests to match current worker UI | `[Actualización de pruebas de widgets para reflejar la interfaz vigente del trabajador]` | `03/12/2026` |
| `Hampcoders-Emergentes/project-mobile-app` | `main` | `5b8a437` | test(worker): cover emergency panel and icon-only navigation | `[Cobertura de pruebas para el panel de emergencia y la barra de navegación con íconos]` | `03/12/2026`

---

### 7.2.2.5. Execution Evidence for Sprint Review

Durante el **Sprint 2** se alcanzó un estado funcional en los flujos principales de la aplicación móvil y web: inicio de sesión y onboarding por QR, navegación para roles de trabajador y staff, panel de emergencia con mantener-para-alertar y llamada, reporte de anomalías con fotografía, flujo de limpieza (`KL-20`), visualización de telemetría en vivo e histórica, plano del local, gestión de turnos/QR y configuración/prueba de canales de notificación.

* **Video Demonstration URL:** `[Enlace al video que ilustra y explica la visualización y navegación logrados en el Sprint 2]`
* **Screenshots de vistas implementadas:**
  * `[Insertar captura de inicio de sesión / onboarding QR y navegación móvil del trabajador/staff]`
  * `[Insertar captura del panel de emergencia, guía de emergencia, reporte de anomalías con foto y limpieza]`
  * `[Insertar captura del dashboard web de monitoreo/telemetría en vivo e histórica y plano del local]`
  * `[Insertar captura de alertas, notificaciones, turnos/roster e invitaciones por QR]`


#### 7.2.1.5. Execution Evidence for Sprint Review

Durante el Sprint 1 el equipo entregó una primera versión demostrable de tres frentes de ElectroLink: la landing page, la aplicación web del Manager del Local y el backend. La aplicación web permite iniciar sesión, consultar el dashboard de monitoreo del local, revisar alertas, consumo energético, cumplimiento SST y la bitácora de auditoría, y la landing page presenta la propuesta de valor y dirige a la aplicación web.

Acceso a la aplicación web desplegada:

- **URL de la aplicación web:** [https://project-frontend-web-gamma.vercel.app/](https://project-frontend-web-gamma.vercel.app/)
- **URL de la landing page:** [https://project-landing-page-btvxs9m9l-legendnts-projects.vercel.app](https://project-landing-page-btvxs9m9l-legendnts-projects.vercel.app)

**Capturas de las principales vistas implementadas**

![Captura 1: Landing page (vista principal)](assets/cap7/sprint1/execution-evidence/landing-page.png)

![Captura 2: Landing page (sección Community)](assets/cap7/sprint1/execution-evidence/landing-community.png)

![Captura 3: Inicio de sesión en la aplicación web](assets/cap7/sprint1/execution-evidence/web-login.png)

![Captura 4: Dashboard de monitoreo del local](assets/cap7/sprint1/execution-evidence/web-dashboard.png)

![Captura 5: Detalle de equipos y conectividad de sensores](assets/cap7/sprint1/execution-evidence/web-equipment-detail.png)

![Captura 6: Alertas en tiempo real](assets/cap7/sprint1/execution-evidence/web-alerts.png)

![Captura 7: Consumo energético por equipo](assets/cap7/sprint1/execution-evidence/web-energy.png)

![Captura 8: Cumplimiento SST (checklist, certificados y puntaje)](assets/cap7/sprint1/execution-evidence/web-compliance.png)

![Captura 9: Bitácora de auditoría con filtros](assets/cap7/sprint1/execution-evidence/web-audit-log.png)

**Video de demostración**: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQCVTxSy3QwyT6rULfyloh23AeC2VBWMO70tcxfV6sF3SM8?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vHKlVB>
---

### 7.2.2.6. Services Documentation Evidence for Sprint Review

Durante el **Sprint 2** se actualizaron y ampliaron las especificaciones de API, integración frontend, eventos en tiempo real (SignalR), canales de notificación/alertas/n8n, esquemas de limpieza (`KL-20`), telemetría y claves de dispositivo.

* **Web Services / App Repository URL:** `https://github.com/Hampcoders-Emergentes/project-mobile-app` / `https://github.com/Hampcoders-Emergentes/project-frontend-web`
* **Deployed / Local Documentation URL:** `[Enlace a documentación desplegada o local / OpenAPI]`
* **Documentation Commit Ids:** `b65358d`, `2b48ec9`, `a992e0d`, `0eeb6f5`, `255e11f`, `63e91f5`, `3c7f8a1`, `8168646`, `ea3b131`, `54c57df`

| Historia / Tarea | Acción implementada | Verbo HTTP | Endpoint | Parámetros principales |
| :---: | :--- | :---: | :--- | :--- |
| US07 / T03 | Registrar solicitud de demostración | POST | `/api/v1/contact-requests` | Cuerpo JSON con los datos de contacto |
| US07 / T03 | Consultar solicitudes de demostración (administración) | GET | `/api/v1/contact-requests` | `page`, `pageSize`, `status` |
| US07 / T03 | Consultar recibo de una solicitud por id | GET | `/api/v1/contact-requests/{requestId}` | `requestId` (ruta) |
| US37 / T05 | Iniciar sesión | POST | `/api/v1/auth/sign-in` | Cuerpo JSON con credenciales |
| US37 / T05 | Registrar cuenta | POST | `/api/v1/auth/sign-up` | Cuerpo JSON con datos de registro |
| US37 / T05 | Renovar sesión con refresh token | POST | `/api/v1/auth/refresh` | Refresh token |
| US37 / T06 | Refrescar claims de autorización | POST | `/api/v1/auth/refresh-claims` | Token de sesión vigente |
| US38 / T07 | Solicitar restablecimiento de contraseña | POST | `/api/v1/auth/forgot-password` | Cuerpo JSON con correo |
| US38 / T07 | Restablecer contraseña con token | POST | `/api/v1/auth/reset-password` | Token de un solo uso y nueva contraseña |
| US16, US18 / T09 | Obtener resumen del dashboard de monitoreo | GET | `/api/v1/stores/{storeId}/dashboard-summary` | `storeId` (ruta) |

Para cada acción se detalla el verbo, la sintaxis de la llamada, los parámetros, un ejemplo con datos de muestra y la explicación del response. Estos detalles se completan con la documentación de Scalar.

![Acción: Registrar solicitud de demostración (POST /api/v1/contact-requests)](assets/cap7/sprint1/services-documentation-evidence/post-contact-requests.png)

![Acción: Consultar solicitudes de demostración (GET /api/v1/contact-requests)](assets/cap7/sprint1/services-documentation-evidence/get-contact-requests.png)

![Acción: Iniciar sesión (POST /api/v1/auth/sign-in)](assets/cap7/sprint1/services-documentation-evidence/post-sign-in.png)

![Acción: Restablecer contraseña (POST /api/v1/auth/reset-password)](assets/cap7/sprint1/services-documentation-evidence/post-reset-password.png)

![Acción: Resumen del dashboard de monitoreo (GET /api/v1/stores/{storeId}/dashboard-summary)](assets/cap7/sprint1/services-documentation-evidence/get-dashboard-summary.png)


---

### 7.2.2.7. Software Deployment Evidence for Sprint Review

En el **Sprint 2** se trabajó en la preparación y automatización del despliegue y distribución de los productos digitales, incluyendo la inicialización de Firebase y el pipeline de App Distribution, el ajuste de disparadores de distribución hacia la rama principal, la fijación de la versión de Flutter y corrección de análisis en CI, así como el perfil de ejecución de producción en Compose


* **Actividades realizadas en el Sprint 2:**
  * Inicialización de Firebase y configuración de pipeline de *App Distribution* (`4495b2c`), restringiendo el disparador de distribución a la rama `main` (`9690b45`).
  * Ajuste de flujos de integración continua fijando la versión de Flutter y resolviendo fallos de análisis estático (`15f9ce6`).
  * Incorporación del perfil `production-watch` en la configuración de Compose (`14a4802`)
  
![Demo Aplicación Web](assets-emergentes/front1.jpeg)
\
![Demo Aplicación Web](assets-emergentes/front2.jpeg)
\
![Demo Aplicación Web](assets-emergentes/front3.jpeg)
\
![Demo Aplicación Web](assets-emergentes/front4.jpeg)

---

### 7.2.2.8. Team Collaboration Insights during Sprint

El desarrollo del **Sprint 2** se llevó a cabo mediante commits incrementales, trabajo coordinado entre las aplicaciones móvil y web, actualización paralela de documentación y ajustes de integración/despliegue, registrando participación de los miembros del equipo en las distintas funcionalidades y productos del sprint


* **GitHub Analytics & Commits Screenshots:** `[Insertar capturas de analíticos de colaboración y commits en GitHub del Sprint 2]`
* **Participación por integrante y productos:**
  * **Legendnt1:** Participó en la aplicación móvil (`test: update widget tests...`, `test(worker): cover emergency panel...`, `refactor(nav): show icon-only items...`, `feat(worker): add emergency panel...`, `cce5d24`, `style: apply dart format...`), en la aplicación web (telemetría en vivo e histórica, plano del local, alertas, notificaciones, turnos/roster, claves de dispositivo, i18n y `production-watch`) y en documentación técnica/API/SignalR/KL-20.
  * **WiDDsito:** Participó en la aplicación móvil (`Implement ElectroLink worker mobile flow`, `Add worker emergency guide and kitchen card imagery`, `Redesign ElectroLink worker mobile experience`, `feat: redesign worker sign-in and onboarding`, `feat: integrate telemetry and staff and worker navigation`, además del commit inicial `first commit`).
  * **Franz2308:** Participó en la aplicación móvil (`docs: Enhance anomaly report functionality and integrate photo handling`, `Add worker QR onboarding and fix Flutter Web startup`, `docs: Update API documentation for notification channels, alert management, and n8n integration`) y en la aplicación web (`docs: Update frontend integration from backend`, `feat: add worker invite functionality with QR code generation`, `Merge branch 'develop'`, `feat(shifts): add QR code scanning functionality for worker invites`, `fix(shifts): center the QR code in the scan dialog`).
  * `[Completar el detalle de participación de los demás miembros del equipo según corresponda en todos los productos del sprint]`.

![Captura: Analíticos de contribución (commits por integrante) del repositorio project-landing-page](assets/cap7/sprint1/team-collaboration-insights/contributors-landing-page.png)

![Captura: Analíticos de contribución (commits por integrante) del repositorio project-backend-api](assets/cap7/sprint1/team-collaboration-insights/contributors-backend-api.png)

![Captura: Analíticos de contribución (commits por integrante) del repositorio project-frontend-web](assets/cap7/sprint1/team-collaboration-insights/contributors-frontend-web.png)

---

## 7.3. Validation Interviews

Las entrevistas de validación contrastan la aplicación web y la aplicación móvil de ElectroLink con las necesidades identificadas en el Capítulo II y con las historias de usuario del Capítulo III. En esta ronda el equipo de desarrollo asume el rol de presentador: muestra al participante cómo funciona el producto, flujo por flujo, y recoge su opinión. El segmento objetivo no opera la aplicación; observa la demostración, pregunta y valida si la propuesta responde a lo que declaró en la elicitación.

### 7.3.1. Diseño de Entrevistas

Las preguntas se organizaron por pantalla y se formularon después de la demostración de cada flujo. Para el segmento 1 se mostró la aplicación móvil y para el segmento 2 la aplicación web. La landing page se mostró primero a los participantes de ambos segmentos.

##### Landing Page
¿Consideras que la información presentada sobre el producto es suficiente?
¿Comprendiste qué problema resuelve ElectroLink y a quién está dirigido?
¿El diseño de la página te transmite confianza para contactar al equipo?
¿Te resultó claro el llamado a la acción para solicitar una demostración?
¿Qué información te gustaría encontrar y no está en la página?

#### Segmento 1: Trabajadores del Local (aplicación móvil)

##### Acceso con PIN
¿Te parece intuitivo el ingreso con un PIN de cuatro dígitos?
¿Queda claro qué hacer si olvidas tu PIN?

##### Semáforo de Seguridad
¿Comprendes qué significa cada color del semáforo?
¿Consideras que el semáforo te ayuda a decidir si puedes limpiar la zona con seguridad?
¿Te resultó clara la advertencia cuando un equipo aparece en rojo?

##### Reporte de Falla
¿Te pareció fácil reportar una falla con fotografía?
¿Consideras que el reporte permite avisar sin dejar la atención al cliente?
¿Sabrías si tu reporte fue enviado correctamente?

##### Alerta Crítica y Apagado Seguro
¿Comprendiste el mensaje de la alerta crítica?
¿Los pasos del protocolo de apagado son claros y fáciles de seguir?
¿Sabes a quién corresponde ejecutar el corte de energía?

##### Historial de Fallas
¿Te parece útil consultar las fallas anteriores de un equipo?
¿La información del historial es suficiente para decidir si un equipo debe repararse o reemplazarse?

##### Cierre de Turno
¿Te pareció claro el cierre de turno y el registro del estado de los equipos?
¿Consideras útil el resumen que recibe el Manager al final del turno?

##### Modo Limpieza
¿Comprendiste cómo se activa el modo limpieza del panel?
¿Consideras que el bloqueo del panel es útil durante el trapeado?

##### Primeros Auxilios
¿Encontrarías la guía de primeros auxilios en una emergencia?
¿Las instrucciones son claras para alguien sin conocimientos técnicos?

#### Segmento 2: Manager del Local (aplicación web)

##### Inicio de Sesión
¿Consideras intuitivo el acceso con correo y contraseña?
¿Queda claro qué hacer si olvidas la contraseña?

##### Dashboard de Red
¿La información del dashboard te permite saber si la red eléctrica está en buen estado?
¿Identificaste con facilidad el equipo que presenta mayor riesgo?
¿Te resultó claro el aviso de un sensor desconectado?

##### Alertas y Asignación
¿La alerta te da información suficiente para actuar?
¿Te pareció fácil asignar la revisión a un técnico?
¿Consideras que el tiempo de respuesta del técnico debería mostrarse en esta pantalla?

##### Consumo Energético
¿Fue fácil comprender el consumo en soles por equipo?
¿Consideras útil la proyección de la factura para tomar decisiones?
¿Los indicadores técnicos como kWh, factor de potencia y demanda se entienden sin explicación?

##### Historial y Umbrales
¿Te pareció fácil filtrar las alertas por severidad y fecha?
¿Consideras seguro el proceso de modificar el umbral de un equipo?
¿Crees que los umbrales pueden configurarse sin apoyo técnico?

##### Cumplimiento Normativo
¿El reporte SST contiene la información que presentarías en una inspección?
¿Consideras útil el porcentaje de salud técnica del local?
¿Qué le añadirías al reporte para usarlo ante SUNAFIL o INDECI?

##### Gestión Multi-local
¿Consideras necesario cambiar de local sin cerrar sesión?
¿Te sería útil una vista comparativa entre sedes?

##### Perfil y Notificaciones
¿Fue fácil configurar los canales de notificación?
¿Consideras claro el cierre de sesión?

### 7.3.2. Registro de Entrevistas

**Cobertura de la validación registrada:** Trabajadores del Local: 3 entrevistas; Manager del Local: 1 entrevista. Para alcanzar el mínimo de 3 por segmento faltan **dos entrevistas adicionales a Managers**, cada una con su enlace, fecha, duración, distrito y análisis. Los distritos de las cuatro entrevistas existentes no constan en las fichas o evidencias revisadas; deben confirmarse con los participantes antes de incorporarlos. No se asigna un distrito por inferencia a partir del centro de trabajo o del enlace del video.


**Segmento #1: Trabajadores del Local (Staff Operativo y de Limpieza)**

- Entrevista: Mark Mori
- Edad: 21 años
- Distrito: no consignado; pendiente de confirmar con el entrevistado.
- Link: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQDpNs0dpihrR7xyKRAaRUXTATFKoQJT5zoxgRltAtOiMVY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=FOXVbY>
- Inicia en: 0:10
- Duración: 7:38
- Entrevistador: Leandro Saul Contreras López

![assets/cap7/interviews/entrevista_1_1](assets/cap7/interviews/entrevista_1_1.png)

**Contexto de la entrevista** Esta entrevista valida la aplicación móvil desde la perspectiva del personal operativo de comida rápida (Mark Mori, 21 años), evaluando la usabilidad del reporte de fallas, el seguimiento del técnico, el historial y el chat, en coherencia con el análisis del segmento Trabajador del Local.

**Aspectos clave mencionados por el entrevistado (Validación de la Aplicación Móvil):**

- **Reporte rápido:** El reporte en un clic con foto resulta fácil de usar en medio del turno, sin dejar de atender.
- **Seguimiento del técnico:** Valora saber si el técnico ya fue asignado y a qué hora llegará.
- **Historial de fallas:** Considera útil el historial para identificar equipos que se malogran repetidamente.
- **Chat directo:** El chat con el técnico agiliza la solución antes de que llegue al local.
- **Seguridad:** Prioriza dejar de usar el equipo y avisar al encargado ante cualquier anomalía.

---

- Entrevista: Anyelina Rivera
- Edad: 21 años
- Distrito: no consignado; pendiente de confirmar con la entrevistada.
- Link: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQDM96DxEoKPSZoIHXILVy76AbFLf2wrL5TwJHn5A8mARR0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Yio0YJ>
- Inicia en: 0:02
- Duración: 10:48
- Entrevistador: Leandro Saul Contreras López

![assets/cap7/interviews/entrevista_2_1](assets/cap7/interviews/entrevista_2_1.png)

**Contexto de la entrevista** Esta entrevista valida la aplicación móvil desde la perspectiva del personal operativo de comida rápida (Anyelina Rivera, 21 años), evaluando el reporte rápido con foto/video, el seguimiento en tiempo real y el chat, en coherencia con el análisis del segmento Trabajador del Local.

**Aspectos clave mencionados por la entrevistada (Validación de la Aplicación Móvil):**

- **Reporte rápido y sencillo:** Seleccionar el equipo, describir brevemente y adjuntar fotos/videos sin que sea engorroso.
- **Seguimiento en tiempo real:** Saber si el técnico ya fue asignado y a qué hora llegará.
- **Historial de fallas:** Para identificar si un equipo se malogra repetidamente y evaluar reemplazo.
- **Chat directo con el técnico:** Para explicar mejor el problema antes de que llegue al local.
- **Seguridad:** Prefiere detener el uso del equipo antes que arriesgarse a una descarga eléctrica.

---

- Entrevista: Akemy Garcia
- Edad: 19 años
- Distrito: no consignado; pendiente de confirmar con la entrevistada.
- Link: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQDM96DxEoKPSZoIHXILVy76AbFLf2wrL5TwJHn5A8mARR0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Yio0YJ>
- Inicia: 0:08
- Duración: 4:21
- Entrevistador: Leandro Saul Contreras López

![assets/cap7/interviews/entrevista_3_1](assets/cap7/interviews/entrevista_3_1.png)

**Contexto de la entrevista** Esta entrevista valida la aplicación móvil desde la perspectiva del personal de atención y operaciones (Akemy Garcia, 19 años, cines), evaluando el reporte rápido, el seguimiento del técnico y el chat, en coherencia con el análisis del segmento Trabajador del Local.

**Aspectos clave mencionados por la entrevistada (Validación de la Aplicación Móvil):**

- **Reporte rápido de la falla:** Para que sea útil en el día a día.
- **Seguimiento del técnico y tiempo estimado de llegada:** Para saber cuándo llegará la ayuda.
- **Chat directo:** Para comunicarse con el técnico.
- **Historial:** Que registre las fallas y las reparaciones previas.
- **Seguridad:** Dejar de usar el equipo y avisar al encargado ante cualquier anomalía.

---

**Segmento #2: Manager del Local (Administrador / Jefe de Tienda)**

* Entrevista: Juan Carrion
* Edad: 30 años
* Distrito: no consignado; pendiente de confirmar con el entrevistado.
* Link: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202317450_upc_edu_pe/IQBLfOuiYFAXQZPw9HL0O7cQATHkdi0Fhix2aBrRg8MbGAc?e=SCqzWo&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6MTIuOX19
* Inicia en: 0:00
* Duración: 5:18
* Entrevistador: Vanessa May Lang Choy Robles

![Evidencia de entrevista - Juan Carrion](assets/cap7/interviews/entrevista1-segmento2.png)

**Contexto de la entrevista** Esta entrevista explora la validación de la aplicación web desde la perspectiva de la gestión administrativa y operativa en el rubro de comida rápida (con Juan Carrión, administrador), evaluando la usabilidad de cada módulo de monitoreo eléctrico, gestión de alertas, cumplimiento normativo y operación multi-local.

**Aspectos clave mencionados por el entrevistado (Validación de la Plataforma Web):**

* **Inicio de Sesión:** El acceso mediante correo y contraseña resulta muy intuitivo para ingresar con rapidez ante una emergencia operativa. Asimismo, el flujo para recuperar la contraseña está claro y visible, aunque destaca la importancia de que el restablecimiento sea inmediato para no frenar la gestión de la tienda.
* **Dashboard de Red:** La información visualizada permite verificar de un vistazo si la red eléctrica se encuentra en buen estado e identificar con facilidad el equipo crítico que presenta mayor riesgo (como cocinas o refrigeración). Además, el aviso de sensor desconectado es claro y se diferencia bien de una falla eléctrica real.
* **Alertas y Asignación:** Las alertas brindan información suficiente para actuar de inmediato y facilitan la asignación de la revisión a un técnico certificado. Sin embargo, considera indispensable que el tiempo de respuesta del técnico (SLA) se muestre directamente en esta pantalla, ya que la atención urgente es crítica en comida rápida.

**Gestión energética, historial y control de seguridad:**

* **Consumo Energético:** Visualizar el gasto directamente en soles por equipo resulta fácil de comprender a nivel administrativo, y la proyección de factura es muy útil para la toma de decisiones presupuestales. No obstante, señala que indicadores técnicos como el factor de potencia requieren una breve explicación o guía visual para entenderse sin conocimiento especializado.
* **Historial y Umbrales:** Filtrar las alertas por severidad y fecha es práctico para realizar evaluaciones preventivas. Respecto a modificar los umbrales de los equipos, considera seguro el proceso siempre que tenga confirmación, pero afirma que no deben configurarse sin apoyo técnico para no comprometer la integridad ni la seguridad del local.

**Cumplimiento normativo y administración multi-sede:**

* **Cumplimiento Normativo:** El reporte SST contiene la información operativa base para una inspección y el porcentaje de salud técnica del local resulta muy útil como indicador rápido. Para presentarlo formalmente ante SUNAFIL o INDECI, sugiere añadir los certificados firmados por el técnico colegiado y las facturas formales de los servicios realizados.
* **Gestión Multi-local:** Considera necesario poder cambiar de local sin tener que cerrar sesión para agilizar la supervisión, así como contar con una vista comparativa entre sedes que permita detectar qué tiendas presentan mayores incidencias o sobrecostos energéticos.
* **Perfil y Notificaciones:** Configurar los canales de notificación es sencillo y clave para recibir avisos críticos al instante. Asimismo, la opción de cierre de sesión está claramente ubicada para mantener la seguridad de la cuenta en equipos compartidos del local.



### 7.3.3. Evaluaciones según heurísticas

#### Evaluación Heurística de Usabilidad y Diseño Inclusivo de TarjePAFI

| Campo | Descripción |
| :--- | :--- |
| **Carrera** | Ingeniería de Software |
| **Curso** | Arquitecturas de Software Emergentes |
| **Sección** | 9056 |
| **Profesor** | Enrique Alejandro Valdivia Verde |
| **Auditor(es)** | Grupo 1 |
| **Cliente(s)** | Grupo 3 |
| **Fecha de la evaluación** | 2026-11-12 |
| **Tipo de evaluación** | Auditoría  de usabilidad y diseño inclusivo sobre la versión demostrada en las entrevistas de validación |

**SITE o APP A EVALUAR:**

 **TarjePAFI** – Landing Page y aplicación web 

**Escala de severidad**

| Nivel | Descripción |
| :---: | :--- |
| **1** | Problema superficial: fácilmente superable, ocurre con poca frecuencia. No requiere atención inmediata. |
| **2** | Problema menor: aparece con algo más de frecuencia o genera leve dificultad. Requiere revisión en próximas versiones. |
| **3** | Problema mayor: ocurre con frecuencia o afecta notablemente la experiencia del usuario. Debe corregirse con prioridad alta. |
| **4** | Problema muy grave: impide el uso normal del sistema. Debe corregirse antes del lanzamiento. |

**Tareas a evaluar**

El alcance de esta evaluación incluye la revisión de la usabilidad y la experiencia de usuario en las siguientes tareas:

1. Conocer la propuesta de valor desde la sección principal (Landing Page).
2. Revisar las funcionalidades y cómo funciona el sistema (Landing Page).
3. Identificar a quién está dirigido TarjePAFI (Landing Page).
4. Consultar las preguntas frecuentes (Landing Page).
5. Enviar una consulta desde el formulario de contacto (Landing Page).
6. Cambiar el idioma y navegar desde un celular (Landing Page).
7. Iniciar sesión (aplicación web).
8. Interpretar el resumen del día en el Dashboard (aplicación web).
9. Buscar una credencial y revisar su detalle e historial (aplicación web).
10. Bloquear, reportar la pérdida o reactivar una tarjeta (aplicación web).
11. Conceder un permiso de acceso por excepción (aplicación web).
12. Ejecutar la verificación de matrículas (aplicación web).
13. Revisar el estado de los lectores y su detalle (aplicación web).
14. Simular la lectura de una tarjeta (aplicación web).
15. Consultar los registros de acceso (aplicación web).
16. Generar y exportar un reporte (aplicación web).
17. Consultar las sesiones del día (aplicación web).
18. Revisar y editar la asistencia de una clase (aplicación web).
19. Consultar el historial de asistencia docente y las reuniones (aplicación web).
20. Cambiar el idioma, revisar el perfil y cerrar sesión (aplicación web).

**Tabla resumen de problemas**

| # | Aplicación | Problema identificado | Escala de severidad | Heurística / Principio violado(a) |
| :---: | :---: | :--- | :---: | :--- |
| 1 | Landing | No existe un botón para ingresar a la plataforma web; el visitante que ya es usuario no tiene cómo llegar a ella. | 3 | **Usability:** Flexibilidad y eficiencia de uso |
| 2 | Landing | La página se abre en inglés aunque el público es peruano, y en español mezcla el trato de "tú" y "usted". | 3 | **Usability:** Correspondencia entre el sistema y el mundo real |
| 3 | Landing | La opción de contacto se repite en cinco lugares y el formulario aparece dos veces, en la página y en una ventana emergente. | 2 | **Usability:** Diseño estético y minimalista |
| 4 | Landing | Los textos usan términos técnicos como "idempotente", "lector IoT" o "Segmentos". | 2 | **Usability:** Correspondencia entre el sistema y el mundo real |
| 5 | Landing | La sección "¿Para quién es TarjePAFI?" solo presenta a administradores y estudiantes; faltan docentes y trabajadores. | 2 | **Information Architecture:** Is it communicative? |
| 6 | Landing | No hay sección de equipo ni testimonios, y el enlace "Redes sociales" lleva a un repositorio de código. | 2 | **Information Architecture:** Is it credible? |
| 7 | Landing | El selector de idioma, las etiquetas de las fotos y el pie de página usan letras muy pequeñas. | 2 | **Inclusive Design:** Accesibilidad visual |
| 8 | Web | La interfaz muestra términos técnicos o en inglés como "heartbeat", "health check", "Degradado", "UID" o "Dashboard". | 3 | **Usability:** Correspondencia entre el sistema y el mundo real |
| 9 | Web | Un mismo estado cambia de color según la pantalla, como "Pendiente", "Mantenimiento" o "Accesos concedidos". | 3 | **Usability:** Consistencia y estándares |
| 10 | Web | Hay demasiados colores de estado: dos azules casi iguales con significados distintos, y "Pendiente" y "Tarde" con el mismo ámbar. | 2 | **Inclusive Design:** Proporciona experiencias comparables |
| 11 | Web | Predominan las letras pequeñas en tablas, menú y tarjetas, y el texto blanco de los botones celestes se lee con dificultad. | 2 | **Inclusive Design:** Accesibilidad visual |
| 12 | Web | Casi todas las pantallas empiezan con una fila de 4 o 5 tarjetas de indicadores que repiten datos y compiten por la atención. | 2 | **Usability:** Diseño estético y minimalista |
| 13 | Web | En "Lectores IoT" el estado se muestra y se filtra tres veces: tarjetas, chips de colores y un filtro desplegable. | 2 | **Information Architecture:** Is it usable? |
| 14 | Web | El botón "Ver historial" del Dashboard lleva al Simulador NFC y no a "Registros de acceso". | 3 | **Information Architecture:** Is it findable? |
| 15 | Web | Se muestran códigos de tarjeta y de lector en lugar de los nombres de personas y espacios. | 2 | **Usability:** Reconocer antes que recordar |
| 16 | Web | El menú lateral tiene secciones de un solo elemento y nombres repetidos, como "Credenciales > Credenciales". | 1 | **Information Architecture:** Is it findable? |
| 17 | Web | Las acciones sobre una tarjeta se repiten en la fila y en el menú, con el botón rojo como el más llamativo. | 2 | **Usability:** Prevención de errores |
| 18 | Web | Un mismo concepto recibe nombres distintos: "Usuario" y "Titular"; "Lecturas" e "Intentos"; "Ver asistencia" y "Abrir". | 2 | **Information Architecture:** Consistencia y lenguaje del usuario |
| 19 | Web | La tarjeta "Próxima sesión" muestra dos estados que se repiten o se contradicen, y la sesión vuelve a aparecer en la tabla. | 2 | **Usability:** Diseño estético y minimalista |

**Descripción de problemas**

**PROBLEMA #1: Sin acceso a la plataforma desde la Landing Page**

- **Severidad:** 3
- **Heurística violada:** Usability – Flexibilidad y eficiencia de uso
- **Descripción:** La cabecera solo ofrece secciones informativas y el botón de contacto. Un administrador o docente que entra a la página para usar el sistema no encuentra un botón de ingreso y debe conocer la dirección de la plataforma por otro medio.
- **Recomendación:** Añadir un botón "Iniciar sesión" visible en la cabecera, diferenciado del botón de contacto, que lleve a la plataforma web.

**PROBLEMA #2: Idioma inicial en inglés y trato inconsistente**

- **Severidad:** 3
- **Heurística violada:** Usability – Correspondencia entre el sistema y el mundo real
- **Descripción:** La página carga en inglés y el visitante debe encontrar el pequeño selector "ES" para leerla en español, aunque el producto se dirige a universidades peruanas. En la versión en español se alternan frases con "tú" ("tu campus") y con "usted" ("Conecte", "Déjenos").
- **Recomendación:** Mostrar el español por defecto y usar un solo tipo de trato en todos los textos.

**PROBLEMA #3: Contacto repetido y formulario duplicado**

- **Severidad:** 2
- **Heurística violada:** Usability – Diseño estético y minimalista
- **Descripción:** El contacto aparece en el menú, en el botón de la cabecera, en la sección principal, en un botón flotante y en el pie de página. Además, existe un formulario idéntico en la sección "Contacto" y en una ventana emergente, y el visitante no sabe cuál usar.
- **Recomendación:** Mantener un solo formulario en la sección de contacto y hacer que todos los botones lleven a ese mismo lugar.

**PROBLEMA #4: Lenguaje técnico en los textos**

- **Severidad:** 2
- **Heurística violada:** Usability – Correspondencia entre el sistema y el mundo real
- **Descripción:** Se usan términos como "lectura idempotente", "lector IoT", "infraestructura de hardware distribuida" y el menú "Segmentos". Un coordinador o un docente que visita la página no entiende estos términos y pierde interés.
- **Recomendación:** Redactar con palabras cotidianas, por ejemplo "lectura sin duplicados", "lector de tarjetas" y "¿Para quién es?".

**PROBLEMA #5: Público incompleto en "¿Para quién es TarjePAFI?"**

- **Severidad:** 2
- **Heurística violada:** Information Architecture – Is it communicative?
- **Descripción:** La sección solo muestra dos perfiles: administradores y estudiantes. Docentes y trabajadores, que también usan la tarjeta para registrar asistencia y jornada, no se ven reflejados.
- **Recomendación:** Agregar tarjetas para docentes y trabajadores con el beneficio principal de cada uno.

**PROBLEMA #6: Pocos elementos de confianza**

- **Severidad:** 2
- **Heurística violada:** Information Architecture – Is it credible?
- **Descripción:** No hay una sección del equipo, testimonios ni casos de uso. El enlace "Redes sociales" del pie de página lleva a un repositorio de código, lo que resta seriedad para un cliente institucional.
- **Recomendación:** Incluir una sección "Equipo" y enlaces a redes sociales reales, o retirar el enlace hasta tenerlas.

**PROBLEMA #7: Letras pequeñas en la Landing Page**

- **Severidad:** 2
- **Heurística violada:** Inclusive Design – Accesibilidad visual
- **Descripción:** El selector de idioma EN/ES, las etiquetas de las fotos, los mensajes de error del formulario y el pie de página tienen letras muy pequeñas. En celular son difíciles de leer y el selector de idioma es difícil de tocar.
- **Recomendación:** Aumentar el tamaño de esos textos y del selector de idioma, en especial en la versión móvil.

**PROBLEMA #8: Términos técnicos y en inglés en la aplicación web**

- **Severidad:** 3
- **Heurística violada:** Usability – Correspondencia entre el sistema y el mundo real
- **Descripción:** Las pantallas muestran "heartbeat", "Ejecutar health check", "Degradado", "UID", "prueba de idempotencia" y el título "Dashboard". El administrador debe adivinar qué significan antes de actuar.
- **Recomendación:** Usar lenguaje cotidiano: "Señal de conexión", "Comprobar conexión", "Funcionamiento parcial", "Código de tarjeta" y "Panel general".

**PROBLEMA #9: Colores distintos para un mismo estado**

- **Severidad:** 3
- **Heurística violada:** Usability – Consistencia y estándares
- **Descripción:** "Pendiente" es ámbar en la lista de asistencia y celeste en su tarjeta de indicador. "Mantenimiento" es gris en la etiqueta y ámbar en la tarjeta de la misma pantalla. "Accesos concedidos" es verde en una vista y celeste en otra. El usuario no puede confiar en el color para reconocer un estado.
- **Recomendación:** Definir una leyenda única de colores por estado y aplicarla igual en todas las pantallas.

**PROBLEMA #10: Exceso de colores de estado**

- **Severidad:** 2
- **Heurística violada:** Inclusive Design – Proporciona experiencias comparables
- **Descripción:** Las etiquetas usan seis tonos, entre ellos dos azules casi iguales que significan cosas distintas ("Programada" y "En curso"). "Pendiente" y "Tarde" comparten el mismo ámbar y no se distinguen al recorrer una lista de 40 estudiantes, menos aún para una persona con daltonismo.
- **Recomendación:** Reducir la paleta a cuatro tonos (correcto, atención, error y neutro) y diferenciar "Pendiente" y "Tarde" con color e ícono.

**PROBLEMA #11: Letras pequeñas y botones poco legibles**

- **Severidad:** 2
- **Heurística violada:** Inclusive Design – Accesibilidad visual
- **Descripción:** Los subtítulos, los encabezados de tabla en mayúsculas, los títulos del menú lateral y los textos de las tarjetas de indicadores son muy pequeños. Además, el texto blanco sobre el celeste de los botones principales tiene poco contraste.
- **Recomendación:** Aumentar el tamaño mínimo del texto informativo y oscurecer el celeste de los botones principales.

**PROBLEMA #12: Tarjetas de indicadores en todas las pantallas**

- **Severidad:** 2
- **Heurística violada:** Usability – Diseño estético y minimalista
- **Descripción:** Dashboard, Credenciales, Lectores IoT, Registros de acceso, Sesión de clase y Reportes empiezan con 4 o 5 tarjetas de colores. Varias repiten datos del Dashboard y empujan hacia abajo la tabla que el usuario viene a buscar.
- **Recomendación:** Dejar las tarjetas en el Dashboard y en los reportes, y usar un resumen breve en una línea en las demás pantallas.

**PROBLEMA #13: Estado de lectores repetido tres veces**

- **Severidad:** 2
- **Heurística violada:** Information Architecture – Is it usable?
- **Descripción:** En "Lectores IoT" el estado aparece en cuatro tarjetas, en una fila de seis chips de colores que filtran y en un filtro desplegable "Estado". Los chips y el desplegable hacen lo mismo y el usuario no sabe cuál usar.
- **Recomendación:** Mantener solo los chips con su conteo y eliminar el filtro desplegable "Estado".

**PROBLEMA #14: "Ver historial" lleva a otra pantalla**

- **Severidad:** 3
- **Heurística violada:** Information Architecture – Is it findable?
- **Descripción:** En el Dashboard, el botón "Ver historial" de "Actividad reciente" abre el Simulador NFC en lugar de "Registros de acceso". El administrador termina en una herramienta de prueba cuando buscaba un listado.
- **Recomendación:** Enlazar el botón a "Registros de acceso" y nombrarlo según su destino.

**PROBLEMA #15: Códigos en lugar de nombres**

- **Severidad:** 2
- **Heurística violada:** Usability – Reconocer antes que recordar
- **Descripción:** La actividad reciente muestra el código de la tarjeta en lugar del nombre de la persona, y los lectores aparecen como "RDR-A-301" antes que con el nombre del espacio. El subtítulo del detalle de una credencial también es su código.
- **Recomendación:** Mostrar primero el nombre de la persona y del espacio, y dejar los códigos como dato secundario.

**PROBLEMA #16: Menú con secciones redundantes**

- **Severidad:** 1
- **Heurística violada:** Information Architecture – Is it findable?
- **Descripción:** Las secciones "General" y "Datos" contienen una sola opción, y la sección "Credenciales" tiene una opción con el mismo nombre. Los títulos de sección agregan texto sin ayudar a orientarse.
- **Recomendación:** Eliminar las secciones de una sola opción y renombrar las que se repiten.

**PROBLEMA #17: Acciones de tarjeta repetidas y sin jerarquía**

- **Severidad:** 2
- **Heurística violada:** Usability – Prevención de errores
- **Descripción:** Cada fila de "Credenciales" muestra "Bloquear" en rojo junto a "Ver detalle" y repite la acción en el menú de tres puntos. En el detalle hay hasta cuatro botones con estilos distintos, y el más llamativo es "Dar de baja", la acción más difícil de revertir.
- **Recomendación:** Dejar en la fila solo "Ver detalle" y agrupar los cambios de estado en un único botón "Cambiar estado".

**PROBLEMA #18: Nombres distintos para lo mismo**

- **Severidad:** 2
- **Heurística violada:** Information Architecture – Consistencia y lenguaje del usuario
- **Descripción:** La persona dueña de la tarjeta se llama "Usuario" en una tabla y "Titular" en otras. Una pasada de tarjeta se llama "Lectura", "Intento" o "Evento" según la pantalla, y en "Mis sesiones" la misma acción dice "Ver asistencia" o "Abrir".
- **Recomendación:** Definir un glosario de la interfaz y usar el mismo término en todas las pantallas.

**PROBLEMA #19: Estados duplicados en "Próxima sesión"**

- **Severidad:** 2
- **Heurística violada:** Usability – Diseño estético y minimalista
- **Descripción:** La tarjeta muestra dos indicadores juntos, como "Marcación abierta" y "Programada", o "En curso" dos veces. Además, la misma sesión vuelve a aparecer en la tabla de sesiones de hoy.
- **Recomendación:** Mostrar un solo estado claro y resaltar la próxima sesión dentro de la tabla en lugar de repetirla.

---

#### Evaluación Heurística de Usabilidad y Diseño Inclusivo de ElectroLink

| Campo | Descripción |
| :--- | :--- |
| **Carrera** | Ingeniería de Software |
| **Curso** | Arquitecturas de Software Emergentes |
| **Sección** | 9056 |
| **Profesor** | Enrique Alejandro Valdivia Verde |
| **Auditor(es)** | Grupo 3 |
| **Cliente(s)** | Grupor 1 |
| **Site / App a Evaluar** | **ElectroLink** – aplicación web y aplicación móvil |
| **Fecha de la evaluación** | 2026-11-07 |
| **Tipo de evaluación** | Auditoría de usabilidad y diseño inclusivo sobre la versión demostrada en las entrevistas de validación |

La evaluación se realizó con tres auditores, de forma independiente y sin la presencia de los participantes. Se revisaron las nueve vistas principales del dashboard web y las ocho pantallas de la aplicación móvil, incluidos los estados de alerta, error, carga y pérdida de conexión. Los hallazgos de ambas aplicaciones se consolidaron en una sola lista por consenso y se calificaron con la escala de severidad de cuatro niveles que se presenta a continuación.

**Escala de severidad**

| Nivel | Descripción |
| :---: | :--- |
| **1** | Problema superficial: fácilmente superable, ocurre con poca frecuencia. No requiere atención inmediata. |
| **2** | Problema menor: aparece con algo más de frecuencia o genera leve dificultad. Requiere revisión en próximas versiones. |
| **3** | Problema mayor: ocurre con frecuencia o afecta notablemente la experiencia del usuario. Debe corregirse con prioridad alta. |
| **4** | Problema muy grave: impide el uso normal del sistema. Debe corregirse antes del lanzamiento. |

**Tareas a evaluar**

El alcance de esta evaluación incluye la revisión de la usabilidad y la experiencia de usuario en las siguientes tareas:

1. Iniciar sesión y recuperar la contraseña (aplicación web).
2. Interpretar el estado de la red en el dashboard (aplicación web).
3. Revisar el estado de conectividad de los sensores (aplicación web).
4. Gestionar una alerta crítica y asignarla a mantenimiento (aplicación web).
5. Consultar el consumo por equipo y la proyección de factura (aplicación web).
6. Comparar periodos y filtrar el historial de alertas (aplicación web).
7. Configurar los umbrales térmicos y eléctricos de un equipo (aplicación web).
8. Descargar el reporte SST y consultar el certificado de salud técnica (aplicación web).
9. Gestionar notificaciones, perfil y cierre de sesión (aplicación web).
10. Iniciar sesión con PIN de cuatro dígitos (aplicación móvil).
11. Interpretar el semáforo de seguridad antes de limpiar (aplicación móvil).
12. Reportar una falla con fotografía (aplicación móvil).
13. Reaccionar ante una alerta crítica y seguir el protocolo de apagado (aplicación móvil).
14. Consultar el historial de fallas de un equipo (aplicación móvil).
15. Cerrar el turno operativo (aplicación móvil).
16. Activar el modo limpieza del panel (aplicación móvil).
17. Consultar la guía de primeros auxilios eléctricos (aplicación móvil).
18. Operar la aplicación con conectividad intermitente (aplicación móvil).

**Tabla resumen de problemas**

| # | Aplicación | Problema identificado | Escala de severidad | Heurística / Principio violado(a) |
| :---: | :---: | :--- | :---: | :--- |
| 1 | Web | Un sensor desconectado solo se advierte dentro de la tarjeta del equipo; no existe un aviso global del estado del monitoreo. | 3 | **Usability:** Visibilidad del estado del sistema |
| 2 | Web | La generación del reporte SST no completa la descarga cuando el rango supera los 30 días y la vista queda en carga indefinida. | 4 | **Usability:** Visibilidad del estado del sistema |
| 3 | Web | El formulario de umbrales acepta valores fuera de rango sin validación ni confirmación del cambio. | 3 | **Usability:** Prevención de errores |
| 4 | Web | Los indicadores kWh, factor de potencia y demanda aparecen sin glosa ni equivalencia práctica. | 2 | **Usability:** Correspondencia entre el sistema y el mundo real |
| 5 | Web | Las severidades usan colores y nombres distintos en el dashboard, el historial y el PDF, que además mezcla inglés y español. | 3 | **Information Architecture:** Consistencia y lenguaje del usuario |
| 6 | Web | No existe un selector de local para el perfil zonal; el supervisor debe cerrar sesión para consultar otra sede. | 3 | **Usability:** Flexibilidad y eficiencia de uso |
| 7 | Web | Los filtros del historial se representan solo con un icono de embudo, sin etiqueta ni resumen de criterios activos. | 2 | **Usability:** Reconocer antes que recordar |
| 8 | Web | Una alerta asignada a un técnico no se puede reasignar ni cancelar desde la interfaz. | 2 | **Usability:** Libertad y control del usuario |
| 9 | Web | El inicio de sesión devuelve un mensaje genérico para credenciales inválidas, cuenta bloqueada y falta de permisos. | 2 | **Usability:** Ayuda para reconocer y recuperarse de errores |
| 10 | Web | El menú lateral usa iconos sin `aria-label` y los badges de alerta presentan un contraste inferior a 3:1. | 3 | **Inclusive Design:** Accesibilidad visual y experiencias comparables |
| 11 | Web | El reporte SST no indica qué incluye, qué periodo cubre ni cómo presentarlo en una inspección. | 2 | **Usability:** Ayuda y documentación |
| 12 | Móvil | La confirmación del reporte es un aviso flotante de dos segundos y desaparece sin dejar estado visible en la pantalla. | 3 | **Usability:** Visibilidad del estado del sistema |
| 13 | Móvil | La alerta crítica se encabeza con "Fuga a tierra – 35 mA", un término que el personal operativo no comprende. | 3 | **Usability:** Correspondencia entre el sistema y el mundo real |
| 14 | Móvil | "Cerrar turno" y "Ayuda / Emergencia" están contiguos y se ejecutan sin confirmación. | 4 | **Usability:** Prevención de errores |
| 15 | Móvil | Un reporte enviado no se puede editar ni anular aunque se haya seleccionado el equipo equivocado. | 2 | **Usability:** Libertad y control del usuario |
| 16 | Móvil | El semáforo lista doce equipos en una sola columna; si el equipo en alerta está al final, el estado crítico queda fuera de pantalla. | 2 | **Usability:** Diseño estético y minimalista |
| 17 | Móvil | El modo limpieza se activa con una pulsación larga de tres segundos, gesto que no se usa en ninguna otra pantalla. | 2 | **Usability:** Consistencia y estándares |
| 18 | Móvil | Varias áreas táctiles miden menos de 44 dp y el texto crítico usa 12 sp, sin modo de alto contraste. | 3 | **Inclusive Design:** Accesibilidad visual y motriz |
| 19 | Móvil | La navegación inferior usa solo iconos, sin etiquetas de texto. | 1 | **Usability:** Reconocer antes que recordar |
| 20 | Móvil | Ante una pérdida de conexión la aplicación muestra "Error de red" sin aclarar que las alertas locales siguen activas. | 3 | **Usability:** Ayuda para reconocer y recuperarse de errores |
| 21 | Móvil | No existe una guía de primer turno ni una opción para recuperar el PIN de acceso. | 2 | **Usability:** Ayuda y documentación |
| 22 | Móvil | La alarma sonora no se puede silenciar una vez que el equipo fue apagado y la alerta atendida. | 3 | **Usability:** Libertad y control del usuario |

**Descripción de problemas**

**PROBLEMA #1: Sensor desconectado sin aviso global**

- **Severidad:** 3
- **Heurística violada:** Usability – Visibilidad del estado del sistema
- **Descripción:** La desconexión de un sensor solo se representa con un icono gris dentro de la tarjeta del equipo afectado. Si el manager no recorre toda la lista, no advierte que una parte de la cocina dejó de estar monitoreada y asume una cobertura total que no existe.
- **Recomendación:** Incorporar un banner permanente en la cabecera del dashboard con el número de sensores desconectados, el equipo afectado y el tiempo transcurrido desde la última lectura, con acceso directo al detalle.

**PROBLEMA #2: Descarga del reporte SST incompleta en rangos largos**

- **Severidad:** 4
- **Heurística violada:** Usability – Visibilidad del estado del sistema
- **Descripción:** Al solicitar el reporte con más de 30 días de historial, la generación no concluye: no aparece barra de progreso, el botón permanece habilitado y la vista queda en carga indefinida. El manager no puede completar la tarea ni sabe si el documento se está generando. Es el único problema que impide por completo el cumplimiento de una tarea del sistema.
- **Recomendación:** Procesar la generación de forma asíncrona con indicador de progreso, deshabilitar el botón durante el proceso, limitar o paginar el rango solicitado, notificar el resultado y ofrecer reintento con mensaje de error explícito.

**PROBLEMA #3: Umbrales sin validación ni confirmación**

- **Severidad:** 3
- **Heurística violada:** Usability – Prevención de errores
- **Descripción:** El formulario de umbrales acepta cero grados, una corriente muy superior a la nominal o un valor vacío, y guarda el cambio sin resumen ni confirmación. Un umbral mal configurado puede anular una alerta de seguridad o generar falsas alarmas en cadena.
- **Recomendación:** Definir rangos válidos por tipo de equipo, mostrar una advertencia cuando el valor se aleje del histórico, exigir confirmación con resumen del cambio y registrar la modificación en la bitácora de auditoría.

**PROBLEMA #4: Indicadores eléctricos sin glosa**

- **Severidad:** 2
- **Heurística violada:** Usability – Correspondencia entre el sistema y el mundo real
- **Descripción:** El módulo de energía muestra kWh, factor de potencia y demanda sin explicación ni equivalencia en soles. Un participante de la validación no supo interpretar el factor de potencia y el manager debe traducir mentalmente el dato técnico para tomar una decisión de negocio.
- **Recomendación:** Añadir ayudas contextuales con una definición breve, la equivalencia económica del indicador y una nota de qué acción se recomienda cuando el valor sale del rango esperado.

**PROBLEMA #5: Severidades inconsistentes entre vistas y documentos**

- **Severidad:** 3
- **Heurística violada:** Information Architecture – Consistencia y lenguaje del usuario
- **Descripción:** El dashboard usa ámbar para las alertas medias, el historial usa naranja y el PDF emplea amarillo. Además, el reporte alterna etiquetas en inglés y español. El manager debe reinterpretar el significado del color y del nombre cada vez que cambia de vista, y el documento que presenta ante la gerencia no coincide con lo que ve en pantalla.
- **Recomendación:** Unificar la paleta, la nomenclatura y los rótulos en todas las vistas y en los documentos exportados, con una leyenda única de severidades y revisión de traducción antes de cada entrega.

**PROBLEMA #6: Ausencia de selector multi-local**

- **Severidad:** 3
- **Heurística violada:** Usability – Flexibilidad y eficiencia de uso
- **Descripción:** El perfil zonal no dispone de un selector de local ni de una vista comparativa. Para consultar otra sede debe cerrar sesión y volver a ingresar, lo que contradice la propuesta de valor multisede descrita en el análisis competitivo y en el mapa de impacto.
- **Recomendación:** Incorporar un selector de local persistente en la cabecera, recordar la última sede consultada y ofrecer una vista comparativa de indicadores entre locales para el perfil zonal.

**PROBLEMA #7: Filtros representados solo por un icono**

- **Severidad:** 2
- **Heurística violada:** Usability – Reconocer antes que recordar
- **Descripción:** En el historial de alertas el único acceso al filtro es un icono de embudo sin etiqueta, y una vez aplicado no se muestra un resumen de los criterios activos. El usuario debe recordar qué filtros dejó configurados y puede interpretar una lista incompleta como el historial completo.
- **Recomendación:** Mostrar los filtros como controles con texto visible, chips con los criterios aplicados, un contador de resultados y la opción de limpiar todos los filtros.

**PROBLEMA #8: Alerta asignada sin reasignación ni cancelación**

- **Severidad:** 2
- **Heurística violada:** Usability – Libertad y control del usuario
- **Descripción:** Una vez que la alerta se asigna a un técnico, no existe forma de reasignarla ni de cancelar la asignación desde la interfaz. Si el técnico no está disponible, el manager pierde el control del caso y debe recurrir a un canal externo.
- **Recomendación:** Permitir reasignar y cancelar la asignación con un motivo obligatorio, registrar la acción en la bitácora y notificar al técnico afectado.

**PROBLEMA #9: Mensajes de error genéricos en el inicio de sesión**

- **Severidad:** 2
- **Heurística violada:** Usability – Ayuda para reconocer y recuperarse de errores
- **Descripción:** Credenciales inválidas, cuenta bloqueada y usuario sin permisos producen el mismo mensaje "Ocurrió un error". El usuario no sabe si debe corregir la contraseña, esperar un desbloqueo o solicitar acceso, y termina repitiendo el intento.
- **Recomendación:** Diferenciar cada caso con un mensaje específico, indicar la acción siguiente y ofrecer el enlace de recuperación de contraseña o de contacto con el administrador según corresponda.

**PROBLEMA #10: Iconos sin etiquetas accesibles y contraste insuficiente**

- **Severidad:** 3
- **Heurística violada:** Inclusive Design – Accesibilidad visual y experiencias comparables
- **Descripción:** Los iconos del menú lateral no exponen `aria-label` ni `title`, el elemento activo no declara `aria-current` y los badges de alerta tienen un contraste inferior a 3:1 sobre el fondo. Un usuario con lector de pantalla no identifica las secciones y un usuario con baja visión no distingue el estado de las alertas.
- **Recomendación:** Añadir `aria-label` descriptivo a cada icono, `aria-current="page"` al elemento activo, foco visible en toda la navegación y ajustar la paleta hasta alcanzar un contraste mínimo de 4.5:1 en texto y 3:1 en componentes.

**PROBLEMA #11: Reporte SST sin alcance ni instrucciones**

- **Severidad:** 2
- **Heurística violada:** Usability – Ayuda y documentación
- **Descripción:** El PDF descargable no indica qué eventos incluye, qué periodo cubre, quién lo emite ni cómo debe presentarse ante una inspección. El manager debe explicar el documento por su cuenta y el auditor externo no puede interpretarlo sin acompañamiento.
- **Recomendación:** Añadir una portada con alcance, periodo, local y responsable, una leyenda de severidades y una nota breve sobre el uso del documento en inspecciones de SUNAFIL e INDECI.

**PROBLEMA #12: Confirmación del reporte sin estado persistente**

- **Severidad:** 3
- **Heurística violada:** Usability – Visibilidad del estado del sistema
- **Descripción:** Al enviar un reporte aparece un aviso flotante durante dos segundos y la pantalla vuelve al semáforo sin ninguna marca en la tarjeta del equipo. El trabajador no puede confirmar que el aviso quedó registrado y tiende a repetirlo o a volver al aviso verbal.
- **Recomendación:** Mostrar un estado persistente "Reportado, en espera de atención" en la tarjeta del equipo, una bandeja "Mis reportes" con el historial propio y una marca de tiempo de la última actualización.

**PROBLEMA #13: Lenguaje técnico en la alerta crítica**

- **Severidad:** 3
- **Heurística violada:** Usability – Correspondencia entre el sistema y el mundo real
- **Descripción:** La pantalla de peligro se encabeza con "Fuga a tierra detectada, 35 mA". El personal de cocina y limpieza no interpreta la unidad ni el concepto, y en una emergencia necesita una instrucción, no una medición. Una participante declaró que no sabía si el valor era grave.
- **Recomendación:** Encabezar con "PELIGRO: NO TOQUES ESTE EQUIPO", acompañar con un pictograma y un color de fondo dominante, y desplazar el detalle eléctrico a una segunda línea o a una vista técnica para el manager.

**PROBLEMA #14: Acciones críticas contiguas y sin confirmación**

- **Severidad:** 4
- **Heurística violada:** Usability – Prevención de errores
- **Descripción:** Los botones "Cerrar turno" y "Ayuda / Emergencia" comparten el borde inferior de la pantalla y se ejecutan al primer toque. Una participante activó ambos por error durante la demostración, y en un turno real el cierre accidental dejaría el registro incompleto o dispararía una falsa emergencia.
- **Recomendación:** Separar físicamente las acciones destructivas, exigir confirmación en dos pasos para el cierre de turno y mantener la acción de emergencia en una zona fija, diferenciada por color y forma, fuera del flujo operativo.

**PROBLEMA #15: Reporte enviado sin posibilidad de corrección**

- **Severidad:** 2
- **Heurística violada:** Usability – Libertad y control del usuario
- **Descripción:** Si el trabajador selecciona el equipo equivocado o adjunta la foto incorrecta, no puede editar ni anular el reporte. El error queda registrado y el manager recibe una asignación sobre una máquina que no presenta la falla.
- **Recomendación:** Permitir editar o anular el reporte durante los primeros cinco minutos, con confirmación y registro de la corrección en la bitácora.

**PROBLEMA #16: Estado crítico fuera de pantalla en el semáforo**

- **Severidad:** 2
- **Heurística violada:** Usability – Diseño estético y minimalista
- **Descripción:** El semáforo presenta los doce equipos en una lista vertical. Si el equipo en rojo está al final, el trabajador debe desplazarse para descubrir el peligro, justo cuando la alerta exige una reacción inmediata.
- **Recomendación:** Ordenar los equipos por severidad, fijar el equipo en alerta en la parte superior y mostrar solo el estado y el nombre, sin métricas técnicas.

**PROBLEMA #17: Modo limpieza con gesto no descubrible**

- **Severidad:** 2
- **Heurística violada:** Usability – Consistencia y estándares
- **Descripción:** El bloqueo del panel se activa con una pulsación larga de tres segundos, interacción que no aparece en ninguna otra pantalla de la aplicación. Dos de tres participantes no la descubrieron y uno intentó tocar el botón sin éxito.
- **Recomendación:** Reemplazar el gesto por un botón explícito con cuenta regresiva visible, confirmación al finalizar y una etiqueta que explique para qué sirve.

**PROBLEMA #18: Accesibilidad táctil y visual insuficiente**

- **Severidad:** 3
- **Heurística violada:** Inclusive Design – Accesibilidad visual y motriz
- **Descripción:** Varios controles miden menos de 44 dp y el texto de la alerta usa 12 sp. En una cocina con manos húmedas, guantes o grasa el toque falla, y con iluminación intensa el texto pequeño pierde legibilidad. El usuario debe repetir la acción o acercarse al dispositivo.
- **Recomendación:** Elevar las áreas táctiles a 48 dp como mínimo, la tipografía crítica a 16 sp, ofrecer un modo de alto contraste y validar la interfaz con guantes y manos húmedas.

**PROBLEMA #19: Navegación inferior solo con iconos**

- **Severidad:** 1
- **Heurística violada:** Usability – Reconocer antes que recordar
- **Descripción:** La barra inferior no incluye etiquetas de texto y el usuario debe probar cada icono para conocer su función, lo que añade fricción en el primer uso.
- **Recomendación:** Añadir etiquetas breves bajo cada icono y mantener el estado activo resaltado.

**PROBLEMA #20: Mensaje de error sin contexto de continuidad**

- **Severidad:** 3
- **Heurística violada:** Usability – Ayuda para reconocer y recuperarse de errores
- **Descripción:** Cuando se pierde la conexión, la aplicación muestra "Error de red" y bloquea la vista sin explicar que las alertas locales siguen operativas ni que el reporte quedará en cola. El trabajador interpreta que el sistema completo dejó de funcionar y pierde confianza en la protección.
- **Recomendación:** Informar el estado sin conexión, aclarar que las alertas de cocina continúan activas, indicar cuántos reportes están pendientes de envío y confirmar la sincronización al recuperar la red.

**PROBLEMA #21: Ausencia de guía inicial y recuperación de PIN**

- **Severidad:** 2
- **Heurística violada:** Usability – Ayuda y documentación
- **Descripción:** No existe un tutorial de primer turno ni una opción para recuperar el PIN de acceso. El trabajador nuevo depende de que un compañero le explique la aplicación, y quien olvida su código queda bloqueado sin ruta de solución.
- **Recomendación:** Incorporar un tutorial de tres pasos en el primer inicio, ayuda contextual en el semáforo y la recuperación de PIN mediante el manager o un código enviado al correo registrado.

**PROBLEMA #22: Alarma sonora no silenciable tras atender la alerta**

- **Severidad:** 3
- **Heurística violada:** Usability – Libertad y control del usuario
- **Descripción:** Una vez que el equipo fue apagado y la alerta atendida, la alarma continúa sonando hasta que el sistema recibe la confirmación del backend. Si la conectividad es inestable, el sonido permanece en la cocina y el personal no tiene forma de silenciarlo, lo que lleva a ignorar futuras alarmas.
- **Recomendación:** Añadir una acción "Alerta atendida" que silencie la alarma local de inmediato, registre la confirmación y la sincronice cuando se recupere la conexión, manteniendo visible el estado de peligro hasta la verificación.

## 7.4. Video About-the-Product

**Duración:** 1 min 52 s en la versión publicada en YouTube. El video presenta el riesgo eléctrico y de continuidad operativa en cocinas de comida rápida, introduce ElectroLink como propuesta de monitoreo con sensores IoT y software, muestra el semáforo de seguridad para el trabajador y el dashboard de consumo, alertas, técnicos e informes para el Manager, y termina invitando a solicitar una demostración. Las cifras de ahorro y tiempo de respuesta mencionadas son objetivos de la propuesta; todavía requieren medición en un piloto.

**Testimonio relacionado con el problema:** en la [entrevista a Juan Carrión](#732-registro-de-entrevistas), administrador de local, se recoge que una avería crítica en cocina o refrigeración puede causar pérdidas de ventas y paralizar la operación, y que encontrar un técnico disponible de inmediato y certificado es difícil. Esta es una **síntesis de la entrevista**, no una cita textual ni una intervención incluida en el video. Si el hito exige que el entrevistado aparezca o hable en el propio video, aún debe editarse el material audiovisual con su autorización.

![Captura de pantalla del video About-the-Product](assets/cap7/video-about-the-product.png)

Link del video About-the-Product en OneDrive: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQCZZbvT-J-FSpPizhInd8O9AWAKa7EnJPTWXL8rHnijqy4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=52aVOA>

Link del video About-the-Product en YouTube: [https://youtu.be/WRk7asmM5is](https://youtu.be/WRk7asmM5is)

# Conclusiones

## Conclusiones y recomendaciones

El [Problem Statement](#1221-lean-ux-problem-statements) identifica la supervisión reactiva, el riesgo para el personal y el costo de las fallas eléctricas. Las [assumptions](#1222-lean-ux-assumptions) proponen que el monitoreo por equipo, las alertas comprensibles y los reportes pueden mejorar esa situación. Las entrevistas de la sección 7.3 y los prototipos aportan evidencia de necesidad y usabilidad; **no prueban todavía** una reducción de accidentes, de consumo o de paradas operativas.

| Hipótesis y criterio de éxito definidos en 1.2.2.3 | Papel de la tecnología emergente y conclusión sustentada | Siguiente comprobación |
| :--- | :--- | :--- |
| **H1: prevención y seguridad.** Reducir 80 % las incidencias y aumentar 40 % los mantenimientos preventivos en seis meses. | Los sensores IoT propuestos permiten medir condiciones eléctricas por equipo; el procesamiento local/Edge y la señalización en tienda buscan mantener la alerta disponible incluso ante una pérdida de Internet. Las entrevistas respaldan la necesidad de una señal clara, pero el efecto en incidentes sigue sin medirse. | Piloto en uno o dos locales; registrar incidencias, falsos positivos, tiempo desde medición hasta alerta y órdenes preventivas frente a una línea base. |
| **H2: eficiencia energética.** Reducir 12 % la factura en 70 % de los locales durante el primer trimestre. | La telemetría por equipo y la analítica web permiten identificar consumos anómalos y comparar periodos. El prototipo muestra el recorrido de consulta, pero no hay mediciones de ahorro atribuibles a ElectroLink. | Comparar consumo y facturación antes y después del piloto, controlando horario, equipos y volumen de operación. |
| **H3: continuidad y adopción.** Reducir 50 % las paradas no programadas y alcanzar 85 % de renovación. | La combinación de alerta local y gestión remota pretende acortar la respuesta y conservar trazabilidad cuando la conectividad vuelve. La arquitectura C4 documenta esa separación; la disponibilidad real aún requiere prueba de campo. | Medir paradas, tiempo de respuesta y recuperación de telemetría en pruebas con y sin conexión; evaluar renovación cuando exista un periodo contractual real. |
| **H4: evidencia para SST.** Lograr que 90 % de administradores descarguen y presenten reportes. | El historial y los reportes digitales pueden reunir eventos, fechas y equipos en una consulta auditable. Las entrevistas de validación muestran interés por estas funciones, pero no acreditan su uso en una fiscalización. | Verificar integridad de los reportes con un especialista SST y medir descargas y uso efectivo en inspecciones. |

El procesamiento cercano a los sensores tiene sustento técnico en el modelo de computación distribuida para IoT de [NIST SP 500-325](https://csrc.nist.gov/pubs/sp/500/325/final), que describe los problemas de latencia de una arquitectura exclusivamente cloud y el análisis próximo al origen de los datos. En ElectroLink esto justifica diseñar una respuesta local para alertas críticas; **no demuestra que el prototipo actual alcance el límite de tres segundos** planteado en los atributos de calidad. Esa meta, la confiabilidad de los sensores en calor, grasa y humedad y la recuperación de datos deben verificarse con instrumentación real.

Las entrevistas de validación ya realizadas orientan las mejoras de navegación, terminología, contraste y legibilidad registradas en la sección 7.3.3. La siguiente iteración debe corregir esos hallazgos y volver a probar las tareas afectadas; no corresponde presentar la validación inicial como trabajo aún no iniciado. Antes de ampliar el despliegue, el equipo debe revisar umbrales y protocolo de apagado con un especialista eléctrico y documentar los resultados del piloto frente a los criterios de éxito anteriores.

## Video About-the-Team

La publicación de la primera versión está pendiente. El guion contempla presentar el problema que aborda ElectroLink, identificar a cada integrante por nombre, apellidos y carrera, y describir sus contribuciones al proyecto. La [lámina del equipo](#lámina-del-equipo-para-el-final-project-keynote) reúne los datos confirmados para la grabación. Cuando se publique, se incorporarán el enlace, la duración y una captura del reproductor.

# Bibliografía

Collyns, D. (2019, 17 de diciembre). Every McDonald's in Peru closes amid protests at death of two workers. *The Guardian*. https://www.theguardian.com/global-development/2019/dec/18/every-mcdonalds-peru-closes-amid-protests-at-death-of-two-workers

Deutsche Welle. (2019, 22 de diciembre). *Perú: máquina de bebidas causó muerte de empleados en McDonald’s*. https://www.dw.com/es/per%C3%BA-m%C3%A1quina-de-bebidas-caus%C3%B3-muerte-de-empleados-en-mcdonalds/a-51771494

Fowks, J. (2019, 18 de diciembre). La muerte de dos empleados de McDonald’s indigna a Perú. *El País*. https://elpais.com/internacional/2019/12/18/america/1576627016_774946.html

Jiangsu Acrel Electrical Manufacturing Co., Ltd. (2024, 10 de octubre). *IOT power online management cloud platform*. https://www.acrel.qa/solution/iot-power-online-management-cloud-platform

Ley 29783. (2011). *Ley de seguridad y salud en el trabajo*. Congreso de la República del Perú. https://www.gob.pe/institucion/congreso-de-la-republica/normas-legales/462576-29783

MachineQ. (s. f.). *Foodservice: IoT-enabled power monitoring*. https://www.machineq.com/foodservices-solutions/power-monitoring

National Institute of Standards and Technology. (2018). *Fog Computing Conceptual Model* (NIST SP 500-325). https://doi.org/10.6028/NIST.SP.500-325

Organismo Supervisor de la Inversión en Energía y Minería. (s. f.). *Organismo Supervisor de la Inversión en Energía y Minería*. Recuperado el 20 de septiembre de 2026, de https://www.osinergmin.gob.pe/SitePages/default.aspx

Powerhouse Dynamics. (s. f.). *Open Kitchen: Optimize operations for multi-site food service and retail facilities*. https://powerhousedynamics.com/

Resolución de Consejo Directivo 228-2009-OS-CD. (2009). *Procedimiento para la supervisión de las instalaciones de distribución eléctrica por seguridad pública*. Organismo Supervisor de la Inversión en Energía y Minería. https://www.osinergmin.gob.pe/seccion/centro_documental/PlantillaMarcoLegalBusqueda/Osinergmin-228-2009-OS-CD.pdf

Superintendencia Nacional de Fiscalización Laboral. (2024, 2 de junio). *Más de 2,800 inspecciones de accidentes de trabajo realizó la Sunafil entre el 2023 y 2024*. Plataforma del Estado Peruano. https://www.gob.pe/institucion/sunafil/noticias/964567-mas-de-2-800-inspecciones-de-accidentes-de-trabajo-realizo-la-sunafil-entre-el-2023-y-2024

Tamayo, J., Vásquez, A., & García, R. (2013, febrero). *La protección del consumidor en el sector eléctrico peruano: una perspectiva preventiva* (Documento de Trabajo N.º 26). Organismo Supervisor de la Inversión en Energía y Minería. https://revistas.indecopi.gob.pe/index.php/rcpi/article/view/106

# Anexos

## Lámina del equipo para el Final Project Keynote

La lámina incluye el nombre y los apellidos de cada integrante junto con su carrera, Ingeniería de Software. Se puede insertar como imagen vectorial en la presentación del trabajo final.

![Lámina del equipo HampCoders con los cinco integrantes y sus carreras](assets/general/final-project-keynote-equipo.svg)

## Términos y Condiciones y Política de Privacidad

Se incorporan los [Términos y Condiciones](docs/legal/TERMINOS-Y-CONDICIONES.md) y la [Política de Privacidad](docs/legal/POLITICA-DE-PRIVACIDAD.md) como **propuestas documentadas para el producto**. Los términos delimitan cuentas, uso seguro de alertas, disponibilidad y alcance contractual. La política describe categorías de datos, finalidades, destinatarios y derechos de las personas conforme a la Ley N.º 29733 y su reglamento vigente. Ambos textos identifican los datos legales y operativos que el equipo debe confirmar antes de publicarlos; su inclusión en el informe no equivale a que ya estén visibles en la landing o las aplicaciones.

- Link del la organización del equipo: [https://github.com/Hampcoders-Emergentes](https://github.com/Hampcoders-Emergentes)

- Link del repositorio del reporte: [https://github.com/Hampcoders-Emergentes/project-documento](https://github.com/Hampcoders-Emergentes/project-documento)

- Link de la carpeta de OneDrive: <https://upcedupe-my.sharepoint.com/:f:/g/personal/u202114548_upc_edu_pe/IgA4hH36P5pgSYS2dliiBXpTAQwy_m72jpCcivmkVy_gEvc?e=ng0PdU>

- Link del video de exposición de la entrega TB1: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQAgfZvBGriXQYK-cVEkAiJaAZU3dnjm4p9MaKorcmwxG6M?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=in1M8u>

- Link del video de exposición de la entrega TP: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202114548_upc_edu_pe/IQANlVVNyZ0oS4iG1EMcddE6ARcv8EUSligrH-EQ79K26cE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=uaiunr>

-Link del video de exposición de la entrega TB2: <>


## Servicios desplegados en el Sprint 1

Servicios en producción al cierre del Sprint 1, con su proveedor cloud y su URL pública.

| Servicio | Proveedor cloud | URL pública | Descripción |
| :--- | :---: | :--- | :--- |
| Landing page | Vercel | [https://project-landing-page-btvxs9m9l-legendnts-projects.vercel.app](https://project-landing-page-btvxs9m9l-legendnts-projects.vercel.app) | Presentación de ElectroLink y acceso a la aplicación web. |
| Aplicación web (Manager del Local) | Vercel | [https://project-frontend-web-gamma.vercel.app/](https://project-frontend-web-gamma.vercel.app/) | Aplicación web para el Manager del Local (acceso, monitoreo, alertas, consumo, cumplimiento y bitácora). |
| Backend (Web Services) | Railway | [https://project-backend-api-production-94da4e71.up.railway.app](https://project-backend-api-production-94da4e71.up.railway.app) | API REST del backend modular de ElectroLink. |
| Documentación de Web Services (Scalar) | Railway | [https://project-backend-api-production-94da4e71.up.railway.app/scalar/v1](https://project-backend-api-production-94da4e71.up.railway.app/scalar/v1) | Documentación interactiva de los endpoints con Scalar. |
| Especificación OpenAPI | Railway | [https://project-backend-api-production-94da4e71.up.railway.app/openapi/v1.json](https://project-backend-api-production-94da4e71.up.railway.app/openapi/v1.json) | Especificación OpenAPI (JSON) de la API que consume Scalar. |
