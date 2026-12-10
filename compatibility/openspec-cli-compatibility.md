# Compatibilidad con OpenSpec CLI

Las declaraciones de compatibilidad se basan en evidencia de ejecuciones registradas. La validación estructural, las comprobaciones del flujo de artefactos y la aceptación humana son resultados independientes.

## Piloto APP-000

| Paquete de estándares | OpenSpec CLI | Resolución del schema local del proyecto | Evidencia del flujo de artefactos | Validación estricta del change | Estado |
|---|---:|---|---|---|---|
| Borrador actual (piloto APP-000) | 2.3.0 | CORRECTA | CORRECTA: instrucciones de proposal, design y tasks resueltas; artefactos presentes; specs omitido explícitamente para este change de tooling | CORRECTA: valid=true, cero fallos, código de salida 0 | Piloto técnico validado; aceptación humana completada el 2026-12-09 |

La evidencia está registrada en el Portfolio de Modernización:

`applications/APP-000-hello-world-java/openspec/changes/archive/2026-12-09-amf-standard-validation/tasks.md`

La evidencia registrada confirma:

- Versión de OpenSpec CLI 2.3.0.
- La configuración del proyecto selecciona `amf-modernization`; está presente `skip_specs: true` a nivel del change.
- El estado de OpenSpec informa proposal, design y tasks como completados, y specs como omitido.
- Las instrucciones de los artefactos se resuelven contra `amf-modernization`; tasks conserva sus dependencias declaradas respecto de specs y design, y la dependencia de specs queda satisfecha mediante el estado de omisión soportado.
- `openspec show` informa cero diferencias y el change no contiene un directorio specs.
- La validación estricta del change informa `valid`, cero fallos y código de salida 0; el aviso informativo de omisión de specs es esperado.
- El change recibió aprobación humana formal el 2026-12-09 y se archivó mediante OpenSpec; el registro archivado está publicado en el Portfolio de Modernización.

Esta evidencia valida el schema local del proyecto APP-000 y el flujo del change registrado. No afirma que se haya realizado una prueba independiente de generación/actualización en un entorno limpio ni constituye aprobación para publicar una versión estable.

## Protocolo de validación para futuras versiones de CLI o del schema

1. Registrar la versión exacta de CLI y el entorno.
2. Ejecutar `openspec schema validate amf-modernization`.
3. Ejecutar `openspec schema which amf-modernization` y confirmar la resolución a nivel del proyecto.
4. Crear un change controlado y generar los artefactos aplicables.
5. Actualizar un artefacto existente y verificar las instrucciones del schema.
6. Ejecutar la validación nativa del change e inspeccionar los artefactos.
7. Registrar la salida de los comandos, las limitaciones y el resultado en el sistema de registro de la aplicación.

La validación del schema demuestra únicamente validez estructural. No demuestra calidad semántica, corrección funcional ni aprobación humana.