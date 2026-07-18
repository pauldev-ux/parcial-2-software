# Arquitectura del Sistema de Gestión de Trámites

Documentación de arquitectura en notación **C4** (Contexto → Contenedores → Componentes)
y diagramas **UML** del núcleo del sistema: el motor de workflow que interpreta el
diagrama de actividades dibujado en el diseñador visual.

Todos los diagramas están en sintaxis [Mermaid](https://mermaid.js.org/), que se
renderiza automáticamente en GitHub, GitLab, VS Code (extensión "Markdown Preview
Mermaid Support") y la mayoría de visores de Markdown modernos.

---

## 1. Nivel 1 — Diagrama de Contexto (C4)

Quiénes usan el sistema y con qué sistemas externos interactúa.

```mermaid
C4Context
    title Diagrama de Contexto — Sistema de Gestión de Trámites

    Person(cliente, "Cliente / Solicitante", "Inicia trámites, sube documentos y hace seguimiento")
    Person(funcionario, "Funcionario", "Atiende actividades asignadas a su departamento")
    Person(admin, "Administrador", "Diseña políticas de negocio y supervisa KPIs")

    System(sistema, "Sistema de Gestión de Trámites", "Diseña, ejecuta y monitorea procesos de negocio (BPM) con IA")

    System_Ext(gcs, "Google Cloud Storage", "Almacenamiento real de documentos adjuntos")
    System_Ext(groq, "Groq Cloud (LLM + Whisper)", "Asistente conversacional, sugerencia de formularios y transcripción de voz")
    System_Ext(firebase, "Firebase Cloud Messaging", "Notificaciones push a los usuarios")

    Rel(cliente, sistema, "Inicia trámites, sube documentos, consulta estado", "HTTPS")
    Rel(funcionario, sistema, "Atiende actividades, completa formularios", "HTTPS/WebSocket")
    Rel(admin, sistema, "Diseña diagramas de políticas, ve analítica", "HTTPS/WebSocket")

    Rel(sistema, gcs, "Sube/descarga archivos", "HTTPS")
    Rel(sistema, groq, "Consulta IA de texto/voz", "HTTPS")
    Rel(sistema, firebase, "Envía notificaciones", "HTTPS")
```

---

## 2. Nivel 2 — Diagrama de Contenedores (C4)

Los tres servicios desplegables de forma independiente y cómo se comunican.

```mermaid
C4Container
    title Diagrama de Contenedores

    Person(usuario, "Usuario", "Cliente, Funcionario o Administrador")

    Container_Boundary(app, "Sistema de Gestión de Trámites") {
        Container(spa, "Frontend Angular", "Angular 21, TypeScript", "SPA: diseñador de diagramas, monitor, analítica, gestión documental")
        Container(api, "Backend API", "Java 17, Spring Boot", "REST + WebSocket (STOMP). Motor de workflow, seguridad JWT, gestión documental")
        Container(ia, "Microservicio IA", "Python, FastAPI", "Asistente, sugerencia de formularios, TensorFlow local, reportes")
        ContainerDb(mongo, "MongoDB", "Base de datos documental", "Políticas, trámites, actividades, documentos, usuarios")
    }

    System_Ext(gcs, "Google Cloud Storage", "Archivos")
    System_Ext(groq, "Groq Cloud", "LLM + Whisper")

    Rel(usuario, spa, "Usa", "HTTPS")
    Rel(spa, api, "Llama", "REST JSON / WebSocket STOMP")
    Rel(spa, ia, "Llama", "REST JSON")
    Rel(api, mongo, "Lee/escribe", "MongoDB Driver")
    Rel(api, gcs, "Sube/descarga documentos", "HTTPS")
    Rel(ia, groq, "Consulta LLM y Whisper", "HTTPS")
    Rel(ia, api, "Recibe datos ya calculados para analítica/reportes", "REST JSON (sin BD propia)")
```

**Notas de arquitectura reales (no idealizadas):**
- El microservicio de IA **no tiene conexión propia a MongoDB**: recibe los datos ya armados por el backend Java vía HTTP. Esto es una limitación conocida, no un diseño intencional de aislamiento.
- El almacenamiento de archivos es **Google Cloud Storage**, no Amazon S3.
- La actualización en tiempo real del monitor y la colaboración del diseñador de políticas usan **STOMP sobre WebSocket** (`/ws`), con broker simple en memoria (no un broker externo tipo RabbitMQ).

---

## 3. Nivel 3 — Componentes del Backend (C4)

Los componentes internos de `tramites-backend-`, con foco en el motor de workflow
(el cambio más importante frente a la versión anterior del sistema).

```mermaid
C4Component
    title Componentes del Backend — tramites-backend-

    Container_Boundary(api, "Backend API (Spring Boot)") {
        Component(politicaCtrl, "PoliticaNegocioController", "REST Controller", "CRUD de políticas y su diagrama")
        Component(tramiteCtrl, "TramiteController", "REST Controller", "Inicio y seguimiento de trámites")
        Component(actividadCtrl, "ActividadController", "REST Controller", "Iniciar/completar actividades, formularios")
        Component(monitorCtrl, "MonitorController", "REST Controller", "Bandeja: pendientes/en proceso/urgentes/finalizadas")
        Component(analiticaCtrl, "AnaliticaController", "REST Controller", "KPIs y cuellos de botella")
        Component(documentoCtrl, "DocumentoController", "REST Controller", "Gestión documental: subir, versionar, auditar")
        Component(colabCtrl, "ColaboracionController", "STOMP Controller", "Edición colaborativa del diagrama en tiempo real")

        Component(tramiteSvc, "TramiteService", "Service", "Arranca el flujo delegando en WorkflowEngine")
        Component(actividadSvc, "ActividadService", "Service", "Completa actividades y delega el avance en WorkflowEngine")
        Component(engine, "WorkflowEngine", "Service", "★ Interpreta el grafo (nodos+conexiones) del diagrama: secuencia, decisión, fork/join, iteración")
        Component(analiticaSvc, "AnaliticaService", "Service", "Detección real de cuellos de botella por actividad/departamento")
        Component(documentoSvc, "DocumentoService", "Service", "Versionado y auditoría documental")
        Component(gcsSvc, "GCSService", "Service", "Adaptador de almacenamiento (Google Cloud Storage)")

        ComponentDb(repos, "Repositories", "Spring Data MongoDB", "PoliticaNegocio, Tramite, Actividad, Documento, Usuario")
    }

    Rel(politicaCtrl, tramiteSvc, "usa")
    Rel(tramiteCtrl, tramiteSvc, "usa")
    Rel(actividadCtrl, actividadSvc, "usa")
    Rel(monitorCtrl, repos, "consulta")
    Rel(analiticaCtrl, analiticaSvc, "usa")
    Rel(documentoCtrl, documentoSvc, "usa")
    Rel(documentoSvc, gcsSvc, "usa")

    Rel(tramiteSvc, engine, "iniciarFlujo(tramite, politica, datos)")
    Rel(actividadSvc, engine, "avanzar(actividadCompletada, politica, tramite)")
    Rel(engine, repos, "crea actividades / lee historial de nodo")
    Rel(colabCtrl, repos, "guarda diagramJson")
```

---

## 4. UML — Diagrama de Clases del Motor de Workflow

Modelo real de `WorkflowEngine` y las clases con las que colabora. `NodoDto` /
`ConexionDto` son la forma tipada en la que el motor interpreta el JSON que arma el
diseñador visual (`PoliticaNegocio.diagramJson`); no se persisten aparte, se
deserializan en tiempo de ejecución.

```mermaid
classDiagram
    class PoliticaNegocio {
        +String id
        +String nombre
        +String diagramJson
        +List~PasoWorkflow~ pasos
        +boolean activa
    }

    class Tramite {
        +String id
        +String politicaId
        +EstadoTramite estado
        +List~String~ actividadesIds
        +List~EntradaHistorialTramite~ historial
    }

    class Actividad {
        +String id
        +String tramiteId
        +String nodoId
        +int iteracion
        +String prioridad
        +LocalDateTime fechaLimite
        +EstadoActividad estado
        +Map~String,Object~ datosFormulario
    }

    class WorkflowEngine {
        -ActividadRepository actividadRepository
        -SimpMessagingTemplate messagingTemplate
        +tieneDiagramaValido(PoliticaNegocio) boolean
        +iniciarFlujo(Tramite, PoliticaNegocio, datos, usuario) ResultadoAvance
        +avanzar(Actividad, PoliticaNegocio, Tramite) ResultadoAvance
        -resolverYActivar(nodoId, diagrama, tramite, resultado, contexto) void
        -elegirRamaDecision(diagrama, nodoDecision, contexto) String
        -crearActividadDeNodo(nodo, diagrama, tramite, datos) Actividad
    }

    class NodoDto {
        +String id
        +String type
        +String label
        +String lane
        +String prioridad
        +List~String~ opciones
    }

    class ConexionDto {
        +String from
        +String to
        +String condicion
    }

    class DiagramaDto {
        +List~LaneDto~ lanes
        +List~NodoDto~ nodes
        +List~ConexionDto~ connections
    }

    class ResultadoAvance {
        +List~Actividad~ creadas
        +EstadoTramite estadoFinal
    }

    class ActividadService {
        +completar(actividadId, comentario, autorId) Actividad
        -avanzarConMotor(actividad, politica, tramite, autorId) void
    }

    class TramiteService {
        +iniciar(titulo, descripcion, politicaId, usuario, datos) Tramite
        +agregarHistorial(tramite, tipo, autorId, descripcion) void
    }

    WorkflowEngine ..> DiagramaDto : parsea diagramJson
    DiagramaDto "1" *-- "*" NodoDto
    DiagramaDto "1" *-- "*" ConexionDto
    WorkflowEngine ..> ResultadoAvance : produce
    WorkflowEngine --> Actividad : crea
    ActividadService --> WorkflowEngine : delega avance
    TramiteService --> WorkflowEngine : delega inicio
    Actividad "1" --> "0..1" PoliticaNegocio : nodoId referencia a un nodo del diagrama de
    Tramite "1" *-- "*" Actividad
```

---

## 5. UML — Diagrama de Actividades: resolución de un nodo del flujo

Este es el algoritmo real de `WorkflowEngine.resolverYActivar(...)`: cómo decide
qué hacer según el tipo de nodo alcanzado (secuencial, condicional, paralelo o
iterativo). Es, literalmente, el diagrama de actividades UML que describe al
motor que ejecuta los diagramas de actividades de los usuarios.

```mermaid
flowchart TD
    A([Actividad completada]) --> B{Tipo del<br/>siguiente nodo}

    B -->|ACTIVIDAD| C[Crear nueva Actividad<br/>nodoId + iteración + prioridad/SLA]
    C --> C1[Notificar por WebSocket<br/>al departamento]
    C1 --> Z([Fin de esta rama])

    B -->|DECISION| D[Evaluar condición de cada<br/>conexión saliente contra el<br/>formulario recién enviado]
    D --> D1{¿Alguna condición<br/>coincide?}
    D1 -->|Sí| D2[Seguir por esa rama]
    D1 -->|No| D3[Seguir por la rama<br/>por defecto sin condición]
    D2 --> B
    D3 --> B

    B -->|FORK| E[Activar TODAS las<br/>ramas salientes en paralelo]
    E --> E1[resolverYActivar en cada<br/>rama, recursivamente]
    E1 --> Z

    B -->|JOIN| F{¿Todas las ramas<br/>predecesoras están<br/>completadas?}
    F -->|No| F1[Esperar — no crear nada<br/>todavía; se reintenta cuando<br/>la próxima rama complete]
    F1 --> Z
    F -->|Sí| F2[Continuar por la<br/>conexión de salida del join]
    F2 --> B

    B -->|nodo ya visitado<br/>= REINGRESO| G[Nueva instancia de Actividad<br/>iteracion = anteriores + 1<br/>= bucle / corrección]
    G --> C1

    B -->|FIN| H{Label del nodo<br/>contiene 'rechaz'?}
    H -->|Sí| H1[Trámite → RECHAZADO]
    H -->|No| H2[Trámite → COMPLETADO]
    H1 --> Z
    H2 --> Z
```

---

## 6. UML — Diagrama de Secuencia: completar una actividad

Cómo interactúan frontend, backend y el motor de workflow al completar una
actividad, incluyendo la notificación en tiempo real por WebSocket que
actualiza el monitor automáticamente.

```mermaid
sequenceDiagram
    actor F as Funcionario
    participant UI as Angular (monitor.component)
    participant API as ActividadController
    participant SVC as ActividadService
    participant ENG as WorkflowEngine
    participant DB as MongoDB
    participant WS as WebSocket (STOMP)

    F->>UI: Completa el formulario y confirma
    UI->>API: PATCH /api/actividades/{id}/formulario
    API->>SVC: completar(id, comentario, autorId)
    SVC->>DB: Guarda datosFormulario + estado COMPLETADO
    SVC->>ENG: avanzar(actividad, politica, tramite)
    ENG->>DB: Lee diagramJson de la política
    ENG->>ENG: resolverYActivar(...) recorre el grafo
    ENG->>DB: Crea la(s) siguiente(s) Actividad(es)
    ENG-->>SVC: ResultadoAvance { creadas, estadoFinal }
    SVC->>DB: Actualiza Tramite (estado, historial)
    SVC->>WS: convertAndSend(/topic/tramites/{id})
    WS-->>UI: Notifica cambio (otros usuarios conectados)
    UI->>UI: Recarga el monitor automáticamente
    API-->>UI: 200 OK
```

---

## 7. Decisiones de arquitectura y limitaciones conocidas

Documentadas explícitamente para la defensa — evita que parezcan omisiones no
detectadas:

| Decisión | Razón | Limitación conocida |
|---|---|---|
| Almacenamiento en Google Cloud Storage | Ya integrado y funcional desde el inicio del proyecto | No es Amazon S3; migrar requeriría credenciales y bucket de AWS |
| Motor de workflow parsea `diagramJson` en cada avance (no lo tipa en Mongo) | Cambio incremental: no rompe políticas ya guardadas | Cada avance re-parsea el JSON completo; aceptable para el volumen actual, no óptimo a gran escala |
| Edición colaborativa por WebSocket sin locks | Ya existía un canal STOMP funcional para el diagrama | Es "last write wins": dos ediciones simultáneas del mismo nodo pueden perderse una a la otra |
| Microservicio de IA sin base de datos propia | Se construyó como servicio sin estado, recibiendo datos ya armados | No puede hacer analítica histórica propia; depende de lo que el backend Java le envíe |
| IA conversacional/voz depende de Groq (nube) | Costo/tiempo de entrenar modelos propios de NLP para el alcance del curso | Sin internet, el asistente de texto/voz no funciona; sólo los modelos TensorFlow de `tramites-ia` (tiempo, anomalía, éxito) son locales |
