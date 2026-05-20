# Referencia: Diagrama de Flujo — Mermaid

## Propósito
Muestra CÓMO ocurre un proceso paso a paso, incluyendo decisiones y bifurcaciones.
Responde: ¿cuál es la secuencia de pasos? ¿qué pasa en cada decisión?

## Tipos de grafo Mermaid para flujos

| Tipo | Cuándo usar |
|---|---|
| `flowchart TD` | Flujo top-down (más común) |
| `flowchart LR` | Flujo left-right (procesos horizontales largos) |

## Elementos Mermaid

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

## Swimlanes en Mermaid

Mermaid no tiene swimlanes nativos en flowchart.
Usa `subgraph` para agrupar responsabilidades por actor:

```mermaid
flowchart TD
  subgraph Cajero
    A[Paso 1]
    B[Paso 2]
  end
  subgraph Sistema
    C[Paso 3]
  end
  A --> C --> B
```

## Reglas de diseño

- Usa `flowchart TD` por defecto — cambia a `LR` solo si hay más de 6 pasos en secuencia lineal
- Cada nodo de proceso debe ser verbo + objeto: "Validar credenciales", "Registrar transacción"
- Las decisiones deben tener exactamente dos salidas etiquetadas: `|Sí|` y `|No|`
- Usa `subgraph` para separar responsabilidades cuando hay más de un actor
- Cierra siempre los `subgraph` con `end`
- Los IDs de nodos deben ser cortos y sin espacios: `valCred`, `regTx`, `errAuth`
- Máximo 15 nodos por diagrama — divide si hay más

## Colores y estilos Mermaid

```mermaid
flowchart TD
  A[Paso] --> B{¿Decisión?}
  B -->|Sí| C[Resultado positivo]
  B -->|No| D[Resultado negativo]

  style A fill:#E6F1FB,stroke:#185FA5,color:#0C447C
  style B fill:#FAEEDA,stroke:#633806,color:#412402
  style C fill:#E1F5EE,stroke:#0F6E56,color:#085041
  style D fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
```

Colores estándar del skill:
- Proceso normal: `fill:#E6F1FB,stroke:#185FA5,color:#0C447C`
- Decisión: `fill:#FAEEDA,stroke:#633806,color:#412402`
- Éxito / OK: `fill:#E1F5EE,stroke:#0F6E56,color:#085041`
- Error / Fallo: `fill:#FCEBEB,stroke:#A32D2D,color:#791F1F`
- Inicio / Fin: `fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A`

## Plantilla base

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

## Ejemplo completo — Flujo de pago POS

```mermaid
flowchart TD
  INI([Cajero inicia pago])
  FIN_OK([Pago completado])
  FIN_ERR([Pago rechazado])

  subgraph Cajero
    INI --> SEL[Selecciona medio de pago]
    SEL --> DEC_MEDIO{¿Medio de pago?}
  end

  subgraph Pago en efectivo
    DEC_MEDIO -->|Efectivo| MONTO[Ingresa monto recibido]
    MONTO --> DEC_SBS{¿Supera umbral SBS?}
    DEC_SBS -->|Sí| ORIGEN[/Registra origen del dinero/]
    DEC_SBS -->|No| VUELTO
    ORIGEN --> VUELTO[Calcula vuelto]
    VUELTO --> REG_EFE[(Registra en caja)]
    REG_EFE --> FIN_OK
  end

  subgraph Pago con tarjeta
    DEC_MEDIO -->|Tarjeta| BANCO[[Autorizar con banco]]
    BANCO --> DEC_BANCO{¿Banco aprueba?}
    DEC_BANCO -->|Sí| REG_TAR[(Registra transacción)]
    DEC_BANCO -->|No| FIN_ERR
    REG_TAR --> FIN_OK
  end

  style INI fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  style FIN_OK fill:#E1F5EE,stroke:#0F6E56,color:#085041
  style FIN_ERR fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
  style DEC_MEDIO fill:#FAEEDA,stroke:#633806,color:#412402
  style DEC_SBS fill:#FAEEDA,stroke:#633806,color:#412402
  style DEC_BANCO fill:#FAEEDA,stroke:#633806,color:#412402
```

## Errores comunes a evitar

- NO uses espacios en los IDs de nodos: `mi nodo` → `miNodo`
- NO dejes decisiones con una sola salida
- NO anides `subgraph` dentro de `subgraph` — Mermaid no lo soporta bien
- NO uses caracteres especiales en etiquetas sin comillas: `{¿Condición?}` es válido, `{condición: ¿ok?}` no
