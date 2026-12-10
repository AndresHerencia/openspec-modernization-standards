# Versionado y releases

El paquete de estándares utiliza Versionado Semántico de forma independiente de las versiones de AMF y OpenSpec CLI.

- **MAJOR:** cambio incompatible en una regla normativa, estructura de artefactos, flujo del schema o contrato con los consumidores.
- **MINOR:** incorporación compatible de reglas o capacidades.
- **PATCH:** corrección compatible, aclaración o ajuste editorial/de templates que no cambia el contrato del estándar.

Cada release estable incluye un tag inmutable `vX.Y.Z`, paquete de schema distribuible, checksum SHA-256, entrada en el registro de cambios, compatibilidad probada con OpenSpec CLI y evidencia satisfactoria del schema/piloto.

El piloto técnico APP-000 de MF-12 fue validado con OpenSpec CLI 2.3.0, su evidencia está registrada en el Portfolio de Modernización y la revisión/aceptación humana formal se completó el 2026-12-09. El change aceptado fue archivado y publicado en el Portfolio. Estos pasos satisfacen los gates del piloto APP-000 y de aceptación humana; por sí solos no autorizan una release estable.

Antes de publicar una release estable, completar la preparación y revisión restantes: verificar el paquete distribuible y su checksum, el registro de cambios, los metadatos de la release y la evidencia de compatibilidad con las versiones de CLI soportadas. Las aplicaciones consumen una versión exacta y el Portfolio registra esa versión; ninguna aplicación debe seguir una referencia flotante.

El campo `version: 1` de `schema.yaml` corresponde a la versión del formato de definición de schema de OpenSpec, no al SemVer de este paquete.