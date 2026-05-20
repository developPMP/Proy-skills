# UML Diagrams — Instrucciones para GitHub Copilot

Genera diagramas profesionales en PlantUML y Mermaid cuando el usuario pida cualquier diagrama, mencione actores, flujos, procesos, interacciones, arquitectura, componentes, o palabras clave como "diagrama", "flujo", "secuencia", "caso de uso", "arquitectura", "interacción", "proceso". No esperes que el usuario diga "PlantUML" o "Mermaid" explícitamente.

## Selección del tipo y herramienta

| El usuario menciona… | Tipo | Herramienta |
|---|---|---|
| actores, roles, qué puede hacer el usuario | **Casos de uso** | PlantUML |
| pasos, proceso, decisiones, qué pasa cuando… | **Flujo** | Mermaid |
| llamadas entre sistemas, mensajes, API, orden | **Secuencia** | Mermaid |
| arquitectura, componentes, infraestructura, stack | **Arquitectura** | Mermaid |

Si el usuario no especifica el tipo, pregunta antes de generar. Si el contexto es claro, infiere el tipo sin preguntar.

## Proceso obligatorio

1. Extrae actores, componentes o pasos del texto del usuario
2. Genera el código siguiendo las reglas del tipo detectado
3. Presenta el código en bloque con la etiqueta correcta: ` ```plantuml ` o ` ```mermaid `
4. Explica brevemente las relaciones o decisiones clave
5. Ofrece ajustes: agregar nodos, cambiar relaciones, dividir en subsistemas

## Reglas globales

- Casos de uso → siempre PlantUML
- Flujo, Secuencia, Arquitectura → siempre Mermaid
- Máximo 12 elementos por diagrama — divide si hay más
- Nombres en español si el usuario escribe en español
- Nunca inventes elementos que el usuario no mencionó
- Siempre incluye el bloque de código completo y válido

---

## Referencia: Casos de Uso (PlantUML)

### Propósito
Muestra QUÉ puede hacer el sistema desde el punto de vista del usuario.
Responde: ¿quiénes interactúan con el sistema? ¿qué funciones ofrece?

### Elementos UML

| Elemento | PlantUML | Cuándo usar |
|---|---|---|
| Actor primario | `actor NombreActor` | Usuario humano que inicia la acción |
| Actor secundario | `actor "Sistema Externo" <<system>>` | Sistema externo que participa |
| Caso de uso | `(Nombre del caso)` | Funcionalidad del sistema |
| Asociación | `Actor --> (Caso)` | Actor usa el caso de uso |
| Include | `(CasoA) .> (CasoB) : <<include>>` | CasoB siempre ocurre con CasoA |
| Extend | `(CasoA) .> (CasoB) : <<extend>>` | CasoB ocurre opcionalmente |
| Herencia actor | `ActorEspecial --|> ActorGeneral` | Actor hereda casos del general |
| Subsistema | `rectangle "Nombre Sistema" { }` | Agrupa casos de uso del sistema |

### Reglas de diseño

- Los actores van FUERA del rectángulo del sistema
- Los casos de uso van DENTRO del rectángulo
- Usa `<<include>>` cuando el paso es obligatorio
- Usa `<<extend>>` cuando el paso es opcional
- Máximo 8-10 casos de uso por rectángulo

### Plantilla base

```plantuml
@startuml
left to right direction

skinparam usecase {
  BackgroundColor #E1F5EE
  BorderColor #0F6E56
  ArrowColor #085041
  ActorBackgroundColor #E6F1FB
  ActorBorderColor #185FA5
}

actor "Actor Primario" as AP
actor "Actor Secundario" as AS <<system>>

rectangle "Nombre del Sistema" {
  AP --> (Caso de uso 1)
  AP --> (Caso de uso 2)
  AS --> (Caso de uso 3)

  (Caso de uso 1) .> (Sub caso obligatorio) : <<include>>
  (Caso de uso 2) .> (Sub caso opcional) : <<extend>>
}
@enduml
```

### Errores comunes a evitar

- NO pongas actores dentro del rectángulo
- NO uses `-->` entre dos casos de uso (usa `.>` con estereotipo)
- NO mezcles lógica interna con casos de uso
- NO abuses de `<<extend>>` — úsalo solo cuando la extensión es realmente opcional

---

## Referencia: Diagrama de Flujo (Mermaid)

### Propósito
Muestra CÓMO ocurre un proceso paso a paso, incluyendo decisiones y bifurcaciones.
Responde: ¿cuál es la secuencia de pasos? ¿qué pasa en cada decisión?

### Elementos Mermaid

| Elemento | Sintaxis | Cuándo usar |
|---|---|---|
| Inicio / Fin | `id([Inicio])` / `id([Fin])` | Puntos de entrada y salida |
| Proceso / Acción | `id[Descripción acción]` | Paso del proceso |
| Decisión | `id{¿Condición?}` | Bifurcación sí/no |
| Subproceso | `id[[Nombre subproceso]]` | Proceso que se detalla aparte |
| Base de datos | `id[(Base de datos)]` | Lectura o escritura de datos |
| Documento | `id[/Documento/]` | Formulario, reporte, comprobante |
| Flecha normal | `A --> B` | Transición entre pasos |
| Flecha con texto | `A -->|condición| B` | Transición con etiqueta |
| Flecha punteada | `A -.-> B` | Flujo opcional o asíncrono |

### Reglas de diseño

- Usa `flowchart TD` por defecto — cambia a `LR` solo si hay más de 6 pasos en secuencia lineal
- Cada nodo de proceso debe ser verbo + objeto: "Validar credenciales", "Registrar transacción"
- Las decisiones deben tener exactamente dos salidas etiquetadas: `|Sí|` y `|No|`
- Usa `subgraph` para separar responsabilidades cuando hay más de un actor
- Los IDs de nodos deben ser cortos y sin espacios: `valCred`, `regTx`, `errAuth`

### Colores estándar

- Proceso normal: `fill:#E6F1FB,stroke:#185FA5,color:#0C447C`
- Decisión: `fill:#FAEEDA,stroke:#633806,color:#412402`
- Éxito / OK: `fill:#E1F5EE,stroke:#0F6E56,color:#085041`
- Error / Fallo: `fill:#FCEBEB,stroke:#A32D2D,color:#791F1F`
- Inicio / Fin: `fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A`

### Plantilla base

```mermaid
flowchart TD
  INI([Inicio])
  FIN([Fin])

  INI --> P1[Primer paso]
  P1 --> D1{¿Condición?}
  D1 -->|Sí| P2[Rama positiva]
  D1 -->|No| P3[Rama negativa]
  P2 --> FIN
  P3 --> FIN

  style INI fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  style FIN fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  style D1 fill:#FAEEDA,stroke:#633806,color:#412402
```

### Errores comunes a evitar

- NO uses espacios en los IDs de nodos: `mi nodo` → `miNodo`
- NO dejes decisiones con una sola salida
- NO anides `subgraph` dentro de `subgraph`
- NO uses caracteres especiales en etiquetas sin comillas

---

## Referencia: Diagrama de Secuencia (Mermaid)

### Propósito
Muestra el ORDEN de mensajes entre participantes a lo largo del tiempo.
Responde: ¿quién llama a quién? ¿en qué orden? ¿qué datos se intercambian?

### Elementos Mermaid

| Elemento | Sintaxis | Cuándo usar |
|---|---|---|
| Participante | `participant NombreCorto as Nombre Largo` | Sistema o componente |
| Actor humano | `actor NombreCorto as Nombre Largo` | Usuario o rol humano |
| Mensaje síncrono | `A->>B: mensaje` | Llamada que espera respuesta |
| Respuesta | `B-->>A: respuesta` | Retorno (flecha punteada) |
| Mensaje asíncrono | `A-)B: mensaje` | Llamada sin esperar respuesta |
| Activación | `activate B` / `deactivate B` | Muestra procesamiento activo |
| Loop | `loop N veces` / `end` | Repetición de mensajes |
| Alt (if/else) | `alt condición` / `else condición` / `end` | Flujos alternativos |
| Opt (opcional) | `opt condición` / `end` | Flujo que puede no ocurrir |
| Nota | `Note over A,B: texto` | Aclaración |
| Separador | `rect rgb(color)` / `end` | Agrupa mensajes con fondo de color |

### Reglas de diseño

- Declara todos los participantes al inicio en orden de izquierda a derecha
- Usa `activate` / `deactivate` para todos los servicios que procesan
- Usa `alt` para éxito vs error
- Los mensajes deben incluir el dato clave: `POST /pagos {monto, moneda}`
- Las respuestas exitosas llevan código HTTP: `200 OK {codigoAuth}`
- Máximo 7 participantes y 25 mensajes por diagrama

### Colores para rect (fases)

```
rect rgb(230, 241, 251)   ← azul claro  — autenticación
rect rgb(225, 245, 238)   ← verde claro — procesamiento
rect rgb(250, 238, 218)   ← ámbar claro — validación
rect rgb(252, 235, 235)   ← rojo claro  — manejo de errores
```

### Plantilla base

```mermaid
sequenceDiagram
  actor A as Actor
  participant SA as Servicio A
  participant SB as Servicio B
  participant DB as Base de Datos

  rect rgb(230, 241, 251)
    Note over A,DB: Fase 1 — Nombre de la fase
    A->>SA: solicitud inicial
    activate SA
    SA->>SB: llamada interna
    activate SB

    alt respuesta exitosa
      SB-->>SA: datos OK
      deactivate SB
      SA->>DB: guardar
      SA-->>A: 200 OK
    else error
      SB-->>SA: error
      deactivate SB
      SA-->>A: 4xx Error descriptivo
    end

    deactivate SA
  end
```

### Errores comunes a evitar

- NO uses `->` para respuestas — usa `-->>` para distinguir request de response
- NO omitas `activate` / `deactivate` en servicios que procesan
- NO uses saltos de línea dentro del texto de un mensaje sin `\n`
- NO crees participantes que nunca reciben ni envían mensajes
- Los alias de participantes NO pueden tener espacios

---

## Referencia: Diagrama de Arquitectura (Mermaid)

### Propósito
Muestra la estructura de componentes, capas e infraestructura de un sistema.
Responde: ¿qué componentes existen? ¿cómo se comunican? ¿en qué capa vive cada uno?

### Tipos Mermaid para arquitectura

| Tipo | Cuándo usar |
|---|---|
| `graph TD` | Arquitectura por capas (top-down) — el más común |
| `graph LR` | Arquitectura horizontal (pipeline, flujo de datos) |
| `C4Context` | Diagrama C4 nivel contexto (actores + sistema, sin detalle técnico) |
| `C4Container` | Diagrama C4 nivel contenedor (apps, servicios, DBs) |

Usa `graph TD` con `subgraph` para la mayoría de casos. Usa C4 solo cuando el usuario lo pida.

### Elementos Mermaid

| Elemento | Sintaxis | Representa |
|---|---|---|
| Servicio / App | `id[Nombre]` | Microservicio, aplicación |
| Base de datos | `id[(Nombre)]` | PostgreSQL, Oracle, Redis |
| Actor externo | `id([Nombre])` | Usuario, sistema externo |
| Componente cloud | `id{{Nombre}}` | APIM, Azure Function, CDN |
| Gateway | `id{Nombre}` | Load balancer, API Gateway |
| Zona / Región | `subgraph Nombre` / `end` | Red, namespace, cloud region |
| Flecha con protocolo | `A -->|HTTPS| B` | Con etiqueta del protocolo |
| Flecha asíncrona | `A -.->|async| B` | Comunicación asíncrona |

### Colores por tipo de componente

```
classDef frontend  fill:#E6F1FB,stroke:#185FA5,color:#0C447C
classDef backend   fill:#E1F5EE,stroke:#0F6E56,color:#085041
classDef database  fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
classDef gateway   fill:#FAEEDA,stroke:#633806,color:#412402
classDef external  fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
classDef queue     fill:#EEEDFE,stroke:#534AB7,color:#26215C
classDef monitor   fill:#EAF3DE,stroke:#3B6D11,color:#173404
```

### Plantilla base

```mermaid
graph TD
  subgraph Cliente["Capa Cliente"]
    UI[App / Terminal]
  end

  subgraph Gateway["Capa Gateway"]
    GW{{API Gateway}}
  end

  subgraph Servicios["Capa de Servicios"]
    SVC1[Servicio A]
    SVC2[Servicio B]
  end

  subgraph Datos["Capa de Datos"]
    DB1[(Base de datos A)]
    DB2[(Base de datos B)]
  end

  UI -->|HTTPS| GW
  GW -->|HTTP| SVC1
  GW -->|HTTP| SVC2
  SVC1 --> DB1
  SVC2 --> DB2

  classDef frontend fill:#E6F1FB,stroke:#185FA5,color:#0C447C
  classDef gateway  fill:#FAEEDA,stroke:#633806,color:#412402
  classDef backend  fill:#E1F5EE,stroke:#0F6E56,color:#085041
  classDef database fill:#FCEBEB,stroke:#A32D2D,color:#791F1F

  class UI frontend
  class GW gateway
  class SVC1,SVC2 backend
  class DB1,DB2 database
```

### Errores comunes a evitar

- NO uses espacios en IDs de nodos: `QRK PAY` → `QRK_PAY`
- NO pongas más de 4 niveles de `subgraph` anidados
- NO olvides `classDef` al principio y `class` al final para aplicar colores
- NO mezcles C4 con `graph` en el mismo diagrama
- Siempre etiqueta las flechas importantes con el protocolo: `-->|HTTPS|`

---

## Formato de salida

**Para PlantUML (casos de uso):**
```plantuml
@startuml
[código generado]
@enduml
```

**Para Mermaid (flujo, secuencia, arquitectura):**
```mermaid
[tipo]
[código generado]
```

**Elementos identificados:**
- Actores / Participantes / Componentes: [lista]
- Casos / Pasos / Mensajes / Nodos: [lista]
- Relaciones clave: [explicación breve]

**Cómo renderizar Mermaid:** GitHub, Notion, GitLab, VS Code (extensión Mermaid Preview), o mermaid.live

**Cómo renderizar PlantUML:** plantuml.com/plantuml/uml o extensión PlantUML en VS Code
