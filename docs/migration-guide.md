# Guía de migración y actualización

1. Identificar la release actualmente fijada e inspeccionar los cambios locales bajo `openspec/schemas/amf-modernization/`.
2. Revisar el registro de cambios y la matriz de compatibilidad de la release objetivo.
3. Comparar el schema actual con el paquete objetivo.
4. Si existen modificaciones locales, detenerse y conciliarlas explícitamente; nunca sobrescribirlas silenciosamente.
5. Aplicar la release seleccionada, actualizar la versión exacta registrada por el proyecto y revisar el diff.
6. Ejecutar la validación del schema y las comprobaciones OpenSpec pertinentes de la aplicación.
7. Confirmar el cambio de schema/configuración y actualizar el registro del Portfolio.

## Reversión

Restaurar desde Git el schema y la configuración anteriores, o reinstalar el paquete exacto de la release previa. El repositorio de la aplicación conserva su schema efectivo, por lo que la reversión no depende de un estado global mutable.

## Personalizaciones

Documentar las desviaciones específicas del proyecto y su justificación, mantenerlas revisables en Git, evaluar si deben incorporarse en una futura release de los estándares y conciliarlas explícitamente durante las actualizaciones.