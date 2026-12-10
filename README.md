# Estándares OpenSpec para la Modernización de Aplicaciones

Schemas de OpenSpec y estándares de ingeniería versionados para la modernización de aplicaciones.

> **Estado: borrador.** El piloto técnico APP-000 fue validado con OpenSpec CLI 2.3.0, revisado y aceptado formalmente el 2026-12-09, y archivado en el Portfolio de Modernización. Este repositorio seguirá en estado borrador hasta que se publique una primera versión estable de los estándares, después de su revisión y aprobación específicas.

## Alcance

Este repositorio es la fuente maestra del schema `amf-modernization`, las reglas normativas para los artefactos OpenSpec, la información de compatibilidad y las guías de adopción y publicación.

No contiene agentes, skills, prompts ni código de instalación de AMF; tampoco incluye código fuente de aplicaciones ni cambios OpenSpec específicos de proyectos.

## Responsabilidades

| Activo | Responsabilidad |
|---|---|
| OpenSpec | Ciclo de vida de los cambios, flujo de artefactos y validación basada en schemas |
| Este repositorio | Copia maestra de los estándares de modernización y schemas versionados |
| AMF | Agentes y skills reutilizables, adopción guiada y futura automatización de distribución |
| Repositorio de cada aplicación | Schema efectivo fijado bajo `openspec/schemas/amf-modernization/` y configuración del proyecto |
| Portfolio de Modernización | Registro de la versión exacta de estándares adoptada por cada aplicación |

OpenSpec sigue siendo la única fuente de verdad para cada cambio. No se deben crear planes paralelos, documentos duplicados de Definition of Done ni listas de verificación de evidencias independientes.

## Estructura

- `schemas/amf-modernization/`: schema y templates distribuibles.
- `standards/`: catálogo de reglas normativas.
- `compatibility/`: compatibilidad de OpenSpec CLI validada mediante pruebas.
- `docs/`: adopción, versionado y migración.
- `.github/workflows/`: automatización de validación del repositorio (se incorporará cuando el piloto permita establecer los comandos de validación soportados).

## Línea base

- Fuente normativa: catálogo MF-10 v0.2 (41 reglas: 8 transversales, 8 para proposal, 9 para specs, 8 para design y 8 para tasks).
- Flujo: derivado de OpenSpec `spec-driven`; conserva los IDs, rutas, dependencias y ciclo de vida de los artefactos.
- Piloto: APP-000 (Hello World Java).
- Versión de OpenSpec CLI utilizada en el piloto: 2.3.0. La reproducción de compatibilidad a nivel del repositorio está pendiente.
- No se ha publicado una versión estable.

## Validación

Desde un repositorio de aplicación con OpenSpec CLI instalado:

```bash
openspec schema validate amf-modernization
openspec schema which amf-modernization
```

La validación estructural no demuestra calidad semántica ni aprobación humana; estos aspectos se evalúan mediante revisión y el piloto APP-000.

Consulta las guías de [adopción](docs/adoption.md), [versionado](docs/versioning.md), [migración](docs/migration-guide.md), [compatibilidad](compatibility/openspec-cli-compatibility.md) y el [catálogo de reglas](standards/rule-catalog.md).