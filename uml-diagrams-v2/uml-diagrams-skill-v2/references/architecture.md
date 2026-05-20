# Referencia: Diagrama de Arquitectura — Mermaid

## Propósito
Muestra la estructura de componentes, capas e infraestructura de un sistema.
Responde: ¿qué componentes existen? ¿cómo se comunican? ¿en qué capa vive cada uno?

## Tipos Mermaid para arquitectura

| Tipo Mermaid | Cuándo usar |
|---|---|
| `graph TD` | Arquitectura por capas (top-down) — el más común |
| `graph LR` | Arquitectura horizontal (pipeline, flujo de datos) |
| `C4Context` | Diagrama C4 nivel contexto (sistema + actores externos) |
| `C4Container` | Diagrama C4 nivel contenedor (apps, servicios, DBs) |
| `graph TD` con subgraph | Arquitectura con zonas de red o dominios |

**Recomendación:** usa `graph TD` con `subgraph` para la mayoría de casos.
Usa C4 solo cuando el usuario lo pida explícitamente.

## Elementos Mermaid para arquitectura

| Elemento | Sintaxis | Representa |
|---|---|---|
| Servicio / App | `id[Nombre]` | Microservicio, aplicación |
| Base de datos | `id[(Nombre)]` | PostgreSQL, Oracle, Redis |
| Actor externo | `id([Nombre])` | Usuario, sistema externo |
| Componente cloud | `id{{Nombre}}` | APIM, Azure Function, CDN |
| Decisión / Gateway | `id{Nombre}` | Load balancer, API Gateway |
| Zona / Región | `subgraph Nombre` / `end` | Red, namespace, cloud region |
| Flecha normal | `A --> B` | Comunicación estándar |
| Flecha con protocolo | `A -->|HTTPS| B` | Con etiqueta del protocolo |
| Flecha punteada | `A -.->|async| B` | Comunicación asíncrona |
| Flecha bidireccional | `A <--> B` | Comunicación bidireccional |

## Zonas de arquitectura comunes

```mermaid
graph TD
  subgraph Internet
  end
  subgraph Azure
    subgraph VNet
      subgraph AKS
      end
    end
  end
  subgraph OnPremise["On-premise"]
  end
```

## Colores por tipo de componente

```
%% Aplicar con classDef + class
classDef frontend  fill:#E6F1FB,stroke:#185FA5,color:#0C447C
classDef backend   fill:#E1F5EE,stroke:#0F6E56,color:#085041
classDef database  fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
classDef gateway   fill:#FAEEDA,stroke:#633806,color:#412402
classDef external  fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
classDef queue     fill:#EEEDFE,stroke:#534AB7,color:#26215C
classDef monitor   fill:#EAF3DE,stroke:#3B6D11,color:#173404
```

Aplicar: `class NombreNodo tipo`

## Plantilla base — arquitectura por capas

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

## Ejemplo completo — Arquitectura sistema POS bancario

```mermaid
graph TD

  subgraph OnPrem["On-premise — Red Interna"]
    TERM([Terminal POS\nKotlin CMP])
    AD[(AD\non-premise)]
    ORA[(Oracle 19c\non-premise)]
    MQ[IBM MQ\nMainframe]
  end

  subgraph Azure["Azure Cloud"]

    subgraph Gateway["API Layer"]
      APIM{{Azure APIM}}
      ENTRA[Entra ID]
    end

    subgraph AKS["AKS — Namespace: pagos"]
      QRK_PAY[Quarkus\npayment-processing]
      QRK_AUTH[Quarkus\nauth-service]
      QRK_FRAUD[Quarkus\nfraud-detection]
    end

    subgraph Datos["Capa de Datos"]
      PG[(PostgreSQL\nAzure)]
      KV[Azure\nKey Vault]
    end

    subgraph Observabilidad["Observabilidad"]
      PROM[Prometheus]
      GRAF[Grafana]
      PUSH[Pushgateway]
    end

  end

  TERM -->|HTTPS + JWT| APIM
  APIM -->|valida JWT| ENTRA
  ENTRA -.->|Entra Connect sync| AD
  APIM -->|HTTP| QRK_PAY
  APIM -->|HTTP| QRK_AUTH
  APIM -->|HTTP| QRK_FRAUD

  QRK_AUTH -->|LDAPS| AD
  QRK_PAY --> PG
  QRK_FRAUD --> PG
  QRK_PAY -->|IBM MQ| MQ
  QRK_PAY -.->|ExpressRoute| ORA

  QRK_PAY & QRK_AUTH & QRK_FRAUD -->|métricas| PUSH
  TERM -->|métricas| PUSH
  PUSH --> PROM
  PROM --> GRAF

  KV -.->|secrets| QRK_PAY
  KV -.->|secrets| QRK_AUTH

  classDef terminal  fill:#E6F1FB,stroke:#185FA5,color:#0C447C
  classDef gateway   fill:#FAEEDA,stroke:#633806,color:#412402
  classDef backend   fill:#E1F5EE,stroke:#0F6E56,color:#085041
  classDef database  fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
  classDef external  fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
  classDef monitor   fill:#EAF3DE,stroke:#3B6D11,color:#173404
  classDef security  fill:#EEEDFE,stroke:#534AB7,color:#26215C

  class TERM terminal
  class APIM,ENTRA gateway
  class QRK_PAY,QRK_AUTH,QRK_FRAUD backend
  class PG,ORA,AD,MQ database
  class PUSH,PROM,GRAF monitor
  class KV security
```

## Diagrama C4 — Nivel Contexto (cuando el usuario lo pide)

```mermaid
C4Context
  title Sistema de Pagos — Diagrama C4 Contexto

  Person(cajero, "Cajero", "Opera el terminal POS")
  Person(supervisor, "Supervisor", "Supervisa operaciones")

  System(pos, "Sistema POS", "Procesa pagos, servicios y efectivo en sucursales")

  System_Ext(banco, "Banco Autorizador", "Autoriza pagos con tarjeta")
  System_Ext(sbs, "SBS / UIF", "Recibe reportes de cumplimiento")
  System_Ext(mainframe, "Mainframe Core Banking", "Sistema bancario central")

  Rel(cajero, pos, "Usa", "HTTPS")
  Rel(supervisor, pos, "Supervisa", "HTTPS")
  Rel(pos, banco, "Autoriza pagos", "HTTPS")
  Rel(pos, sbs, "Envía reportes ROS/ROE", "HTTPS")
  Rel(pos, mainframe, "Registra transacciones", "IBM MQ")
```

## Cuándo usar cada tipo

```
graph TD con subgraph  → arquitectura técnica detallada
                          infraestructura, redes, protocolos

C4Context              → visión ejecutiva / de negocio
                          actores y sistemas sin detalle técnico

C4Container            → servicios, apps y bases de datos
                          sin detalle de código interno

graph LR               → pipeline de datos o CI/CD
                          flujo horizontal de izquierda a derecha
```

## Errores comunes a evitar

- NO uses espacios en IDs de nodos: `QRK PAY` → `QRK_PAY`
- NO pongas más de 4 niveles de `subgraph` anidados
- NO olvides `classDef` al principio y `class` al final para aplicar colores
- NO mezcles C4 con `graph` en el mismo diagrama
- NO uses `>` o `<` dentro de etiquetas de nodos sin escaparlos
- Siempre etiqueta las flechas más importantes con el protocolo: `-->|HTTPS|`
