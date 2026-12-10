# Registro de cambios

El repositorio se encuentra en estado borrador; todavía no se ha publicado una versión estable.

## Sin publicar

- Línea base inicial del repositorio a partir del diseño MF-11 aprobado.
- Schema inicial `amf-modernization` derivado de OpenSpec `spec-driven`.
- Línea base del catálogo normativo de MF-10 v0.2 (41 reglas).
- Guías de adopción, versionado, migración y compatibilidad.

### Validación del piloto APP-000 — MF-12 (2026-12-10)

- APP-000 completó el flujo piloto con OpenSpec CLI 2.3.0 y el schema local `amf-modernization`: propuesta, diseño, tareas, aplicación, validación y archive.
- El change de modernización Java 21 fue archivado en el Portfolio y MF-12 recibió aceptación humana; el issue correspondiente quedó cerrado.
- Se verificó la identidad de contenido del schema y de los cuatro templates locales de APP-000 frente a la revisión consultada de este repositorio (commit `00c51bb69140229aa8fb7eae55dc4af4f29bd593`). Los SHA de blob se registran en la evidencia E2E de MF-12 del Portfolio.
- Esta comparación acredita igualdad de contenido con la revisión consultada, no la procedencia histórica exacta de la copia ni la invocación individual de cada template por OpenSpec.
- La prueba confirmó el carácter obligatorio de `design.md`, con profundidad proporcional, y el uso de `skip_specs: true` cuando no hay cambios funcionales o de contrato.

### Pendiente para una release estable

- Reproducir la validación del schema desde este repositorio y documentar compatibilidad soportada con OpenSpec CLI.
- Completar empaquetado distribuible, checksum, metadatos y publicación.
- Revisar y aprobar explícitamente la primera versión estable.

La aceptación del piloto APP-000 no equivale a la publicación ni aprobación de una release estable.