---
name: uml-diagrams
description: Genera diagramas profesionales en PlantUML y Mermaid para cuatro tipos: casos de uso (PlantUML), flujo (Mermaid), secuencia (Mermaid) y arquitectura (Mermaid). Úsalo siempre que el usuario pida cualquier diagrama, mencione actores/casos de uso, flujos de proceso, interacciones entre sistemas, arquitectura de software, o palabras clave como "diagrama", "flujo", "secuencia", "caso de uso", "arquitectura", "interacción", "proceso", "componentes". También aplica cuando el usuario describe un sistema o proceso y quiere visualizarlo. No esperes que el usuario diga "PlantUML" o "Mermaid" explícitamente — si quiere ver algo en forma de diagrama, este skill es el indicado.
---

# UML Diagrams Skill

Genera diagramas profesionales en PlantUML y Mermaid según el tipo solicitado.
Lee el archivo de referencia del tipo detectado ANTES de generar cualquier código.

## Selección del tipo y herramienta

| El usuario menciona… | Tipo | Herramienta | Referencia |
|---|---|---|---|
| actores, roles, qué puede hacer el usuario | **Casos de uso** | PlantUML | `references/use-case.md` |
| pasos, proceso, decisiones, qué pasa cuando… | **Flujo** | Mermaid | `references/flow.md` |
| llamadas entre sistemas, mensajes, API, orden | **Secuencia** | Mermaid | `references/sequence.md` |
| arquitectura, componentes, infraestructura, stack | **Arquitectura** | Mermaid | `references/architecture.md` |

Si el usuario no especifica el tipo, pregunta con esta lista antes de generar.
Si el contexto es claro (ej. "cómo el cajero paga"), infiere el tipo sin preguntar.

## Proceso obligatorio

1. **Lee** el archivo de referencia del tipo detectado
2. **Extrae** actores, componentes o pasos del texto del usuario
3. **Genera** el código siguiendo las reglas del archivo de referencia
4. **Presenta** el código en bloque con la etiqueta correcta: ` ```plantuml ` o ` ```mermaid `
5. **Explica** brevemente las relaciones o decisiones clave
6. **Ofrece** ajustes: agregar nodos, cambiar relaciones, dividir en subsistemas

## Reglas globales

- Casos de uso → siempre PlantUML
- Flujo, Secuencia, Arquitectura → siempre Mermaid
- Máximo 12 elementos por diagrama — divide si hay más
- Nombres en español si el usuario escribe en español
- Nunca inventes elementos que el usuario no mencionó
- Siempre incluye el bloque de código completo y válido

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
- [Actores / Participantes / Componentes]: [lista]
- [Casos / Pasos / Mensajes / Nodos]: [lista]
- Relaciones clave: [explicación breve]

**Cómo renderizar Mermaid:**
GitHub, Notion, GitLab, VS Code (extensión Mermaid), o [mermaid.live](https://mermaid.live)

**Cómo renderizar PlantUML:**
[plantuml.com](https://www.plantuml.com/plantuml/uml) o extensión PlantUML en VS Code

## Archivos de referencia

- `references/use-case.md`    — PlantUML: casos de uso, actores, include/extend
- `references/flow.md`        — Mermaid: flujo de proceso, decisiones, swimlanes
- `references/sequence.md`    — Mermaid: secuencia de mensajes entre sistemas
- `references/architecture.md`— Mermaid: arquitectura de software e infraestructura
