# Referencia: Diagrama de Casos de Uso

## Propósito
Muestra QUÉ puede hacer el sistema desde el punto de vista del usuario.
Responde: ¿quiénes interactúan con el sistema? ¿qué funciones ofrece?

## Elementos UML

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

## Reglas de diseño

- Los actores van FUERA del rectángulo del sistema
- Los casos de uso van DENTRO del rectángulo
- Usa `<<include>>` cuando el paso es obligatorio (ej. "Validar token" siempre ocurre al "Procesar pago")
- Usa `<<extend>>` cuando el paso es opcional (ej. "Imprimir comprobante" puede no ocurrir)
- Herencia de actores cuando un rol hereda funciones de otro (ej. Supervisor hereda de Cajero)
- Máximo 8-10 casos de uso por rectángulo — divide si hay más

## skinparam recomendado

```plantuml
skinparam usecase {
  BackgroundColor #E1F5EE
  BorderColor #0F6E56
  ArrowColor #085041
  ActorBackgroundColor #E6F1FB
  ActorBorderColor #185FA5
}
skinparam rectangle {
  BackgroundColor #FAFAFA
  BorderColor #888780
}
```

## Plantilla base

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

## Ejemplo completo — Sistema POS bancario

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

actor Cajero as C
actor Supervisor as S
actor "Banco Autorizador" as B <<system>>
actor "AD on-premise" as AD <<system>>

S --|> C

rectangle "Sistema POS - Pagos" {

  C --> (Iniciar sesión)
  C --> (Abrir caja)
  C --> (Procesar pago)
  C --> (Pagar servicio)
  C --> (Cerrar caja)

  S --> (Anular venta)
  S --> (Supervisar caja)
  S --> (Aprobar operación especial)

  (Iniciar sesión) .> (Validar credenciales AD) : <<include>>
  (Iniciar sesión) .> (Seleccionar rol) : <<extend>>

  (Procesar pago) .> (Registrar transacción) : <<include>>
  (Procesar pago) .> (Autorizar tarjeta) : <<extend>>
  (Procesar pago) .> (Declarar origen dinero) : <<extend>>
  (Procesar pago) .> (Imprimir comprobante) : <<extend>>

  (Pagar servicio) .> (Registrar transacción) : <<include>>

  (Anular venta) .> (Registrar transacción) : <<include>>
  (Anular venta) .> (Aprobar operación especial) : <<include>>

  (Autorizar tarjeta) --> B
  (Validar credenciales AD) --> AD
}
@enduml
```

## Errores comunes a evitar

- NO pongas actores dentro del rectángulo
- NO uses `-->` entre dos casos de uso (usa `.>` con estereotipo)
- NO mezcles lógica interna con casos de uso (los casos deben ser visibles para el usuario)
- NO abuses de `<<extend>>` — úsalo solo cuando la extensión es realmente opcional
