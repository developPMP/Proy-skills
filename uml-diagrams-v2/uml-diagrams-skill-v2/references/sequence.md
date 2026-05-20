# Referencia: Diagrama de Secuencia — Mermaid

## Propósito
Muestra el ORDEN de mensajes entre participantes a lo largo del tiempo.
Responde: ¿quién llama a quién? ¿en qué orden? ¿qué datos se intercambian?

## Elementos Mermaid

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
| Nota | `Note over A,B: texto` / `Note right of A: texto` | Aclaración |
| Separador | `rect rgb(color)` / `end` | Agrupa mensajes con fondo de color |

## Reglas de diseño

- Declara todos los participantes al inicio en orden de aparición de izquierda a derecha
- Usa `activate` / `deactivate` para todos los servicios que procesan
- Usa `alt` para éxito vs error — es el patrón más frecuente en APIs
- Los mensajes deben incluir el dato clave: `POST /pagos {monto, moneda}`
- Las respuestas exitosas llevan código HTTP: `200 OK {codigoAuth}`
- Las respuestas de error también: `401 Unauthorized`
- Usa `rect` con color para agrupar fases visualmente
- Máximo 7 participantes y 25 mensajes por diagrama

## Colores para rect (separadores de fase)

```
rect rgb(230, 241, 251)   ← azul claro — fase de autenticación
rect rgb(225, 245, 238)   ← verde claro — fase de procesamiento
rect rgb(250, 238, 218)   ← ámbar claro — fase de validación
rect rgb(252, 235, 235)   ← rojo claro  — manejo de errores
```

## Plantilla base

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

## Ejemplo completo — Autenticación y pago POS

```mermaid
sequenceDiagram
  actor C as Cajero
  participant APP as App Kotlin\n(Terminal POS)
  participant APIM as APIM\n(Azure)
  participant QRK as Quarkus\n(AKS)
  participant AD as AD\non-premise
  participant BANK as Banco\nAutorizador
  participant DB as PostgreSQL

  rect rgb(230, 241, 251)
    Note over C,AD: Fase 1 — Autenticación

    C->>APP: usuario + password
    activate APP
    APP->>APIM: POST /auth/token\n{username, password}
    activate APIM
    APIM->>QRK: rutea a auth-service
    activate QRK
    QRK->>AD: LDAP Bind ldaps://ad:636
    activate AD

    alt credenciales válidas
      AD-->>QRK: grupos AD [GRP_CAJEROS]
      deactivate AD
      QRK-->>APIM: JWT {roles:[cajero]}
      deactivate QRK
      APIM-->>APP: 200 OK + JWT
      deactivate APIM
      APP-->>C: pantalla selector de rol
    else credenciales inválidas
      AD-->>QRK: LDAP error
      deactivate AD
      QRK-->>APIM: 401 Unauthorized
      deactivate QRK
      APIM-->>APP: 401
      deactivate APIM
      APP-->>C: Credenciales incorrectas
    end

    deactivate APP
  end

  rect rgb(225, 245, 238)
    Note over C,DB: Fase 2 — Procesamiento de Pago

    C->>APP: Pago tarjeta S/. 250.00
    activate APP
    APP->>APIM: POST /pagos/autorizar\nBearer JWT\n{monto:250, moneda:PEN}
    activate APIM
    APIM->>QRK: valida JWT + rutea
    activate QRK

    Note over QRK: @RolesAllowed("cajero")

    QRK->>BANK: POST /autorizar\n{tarjeta, monto}
    activate BANK

    alt banco aprueba
      BANK-->>QRK: 200 {codigoAuth:AUTH-789}
      deactivate BANK
      QRK->>DB: INSERT movimiento_caja
      activate DB
      DB-->>QRK: OK
      deactivate DB
      QRK-->>APIM: 200 {auth:AUTH-789, estado:APROBADO}
      deactivate QRK
      APIM-->>APP: 200 OK
      deactivate APIM
      APP-->>C: Pago aprobado AUTH-789
    else banco rechaza
      BANK-->>QRK: 422 FONDOS_INSUFICIENTES
      deactivate BANK
      QRK-->>APIM: 422
      deactivate QRK
      APIM-->>APP: 422
      deactivate APIM
      APP-->>C: Pago rechazado
    end

    deactivate APP
  end
```

## Errores comunes a evitar

- NO uses `->` para respuestas — usa `-->>` (doble guion + flecha) para distinguir request de response
- NO omitas `activate` / `deactivate` en servicios que procesan
- NO uses saltos de línea dentro del texto de un mensaje sin `\n`
- NO crees participantes que nunca reciben ni envían mensajes
- NO pongas más de 25 mensajes — divide en fases separadas si es necesario
- Los alias de participantes NO pueden tener espacios: usa `APP`, `QRK`, `AD`
