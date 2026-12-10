# Guía de adopción

Incorpora localmente el schema seleccionado en cada repositorio de aplicación para que el estándar efectivo sea explícito, revisable y reproducible.

1. Seleccionar una release exacta y publicada de los estándares.
2. Descargar el paquete del schema y verificar el checksum SHA-256 publicado.
3. Copiar el contenido del paquete en `openspec/schemas/amf-modernization/`.
4. Configurar `openspec/config.yaml` de la siguiente manera:

```yaml
schema: amf-modernization
```

5. Confirmar el schema y la configuración junto con la aplicación.
6. Registrar la release exacta de los estándares en la ficha de la aplicación en el Portfolio.

Nunca depender de `main`, `latest` ni de referencias flotantes.

## Responsabilidades

- Las instrucciones del schema contienen reglas normativas, condiciones y restricciones. Todo cambio de modernización requiere `proposal.md` y `design.md`; la profundidad del diseño es proporcional a la complejidad y debe indicar explícitamente cuando no se identifica un impacto arquitectónico relevante.
- Los templates proporcionan estructura e indicaciones de autoría; no duplican el catálogo completo de reglas.
- La validación de OpenSpec comprueba las restricciones estructurales soportadas por la herramienta. Utilizar `skip_specs: true` únicamente cuando no existan cambios de comportamiento o contratos que requieran especificación; esto omite el artefacto specs, pero no elimina las dependencias declaradas de tasks respecto de specs y design.
- La revisión humana evalúa semántica, arquitectura, riesgo, excepciones y puntos de aprobación.
- La evidencia permanece en su sistema de registro (commit, PR, CI, informe de pruebas o sistema de despliegue); referenciarla cuando sea útil en lugar de copiarla en los artefactos.

Verificar localmente con `openspec schema validate amf-modernization` y `openspec schema which amf-modernization`. El schema a nivel de proyecto debe resolverse desde `openspec/schemas/`.