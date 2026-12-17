# Fase 2 — Método de diagnóstico de Income

Este archivo documenta el método usado en la prueba de 30 días. El ranking, las comprobaciones y el índice de evidencia están en `diagnostico-local/` en el checkout de trabajo. Esa carpeta queda fuera de Git porque contiene hallazgos de fuentes internas y el repositorio remoto es público. No se guardan textos originales ni datos identificativos de clientes.

## Comparación por versión

1. Consultar los clusters activos de Income por país y fecha de recepción. Para la prueba se comparan dos ventanas consecutivas de 30 días cerrados: 2026-11-17 a 2026-12-16 y 2026-10-18 a 2026-11-16, inclusivas.
2. Ordenar por casos en la ventana actual. Mostrar hasta diez filas por país. Comparar por identificador estable de cluster y por país, no por posición ni por el texto de la etiqueta.
3. Si un cluster no aparece en el ranking anterior, consultar sus detalles en esa ventana. Solo un conteo explícito de cero permite marcarlo como nuevo en la comparación; no implica que nunca se hubiera reportado. Diferenciar casos, empresas y fuentes: no son recuentos intercambiables. Si la fuente se verificó en una muestra, indicarlo.
4. Mantener las doce entradas por país, incluidas las que no tienen clusters visibles. Separar el valor `Otro` y los casos sin país. No usar el total global del resumen como total de Income.

## Cruce transversal

La coincidencia del identificador en dos o más países permite afirmar que el mismo cluster está presente en todos ellos. Sus conteos observados pueden sumarse por país como un mínimo documentado, pero esto no confirma que se trate de la misma causa. Etiquetas parecidas con identificadores distintos requieren revisar el comportamiento esperado y el flujo: no se fusionan por texto ni se suman automáticamente. Mantener separada la intervención compartida (por ejemplo, manejo de errores) de los cambios en reglas fiscales de cada país.

## Validación de la prueba

Validar tres señales por versión con volumen suficiente, o todas las disponibles cuando haya menos de tres. Revisar los ejemplos antes de interpretar el título de un cluster: un mismo incidente puede aparecer en varios clusters y una etiqueta puede ser incorrecta para un caso local. Leer la documentación pertinente en la Wiki y contrastar el alcance con issues o proyectos de Linear. Citar título y enlace de la Wiki, e identificador o enlace de Linear; distinguir trabajos abiertos, completados y solo relacionados. Una prueba de QA, un proyecto planificado o una mención en otra versión no demuestran disponibilidad.

Separar las cuatro clasificaciones de producto — descubrimiento, mejora, oportunidad y bug — de la **confianza en la clasificación**. Si falta evidencia, mantenerla provisional en vez de presentar la ausencia de coincidencias como prueba de que una funcionalidad no existe.

La prueba no implementa comandos ni programa corridas. La construcción empieza solo después de confirmar el diagnóstico y resolver los supuestos pendientes.
