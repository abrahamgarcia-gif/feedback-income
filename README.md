# Feedback Loop de Income

Agente de Cursor para revisar feedback de Income en todos los países observables de Alegra. Marca República Dominicana, Perú y España como **mis versiones**; informa `Otro` y los casos sin país por separado. La configuración no crea por sí sola una automatización.

## Cómo usarlo

1. Conecta en Cursor **Feedbackloop**, **Wiki Alegra** y **Linear**. Los tres se usan solo en lectura. Feedbackloop es la única fuente de casos; la Wiki aporta evidencia de disponibilidad y Linear aporta seguimiento. Consulta el [inventario de conexión](fase-1-conexion.md) y el [mapa de versiones](versiones.md).
2. Ejecuta `/feedback-diario` para los cambios del día observado frente a una base comparable; por defecto, observa ayer. Ejecuta `/feedback-semanal` para el ranking de los últimos siete días cerrados frente a los siete anteriores. Los comandos calculan las fechas en `America/Mexico_City`. Para pasar fechas manualmente: `/feedback-diario 2026-12-16` o `/feedback-semanal 2026-12-10 a 2026-12-16`.
3. En una ejecución manual, abre `diagnostico-local/reportes/` y `diagnostico-local/historico/`. En una automatización aprobada, los resultados y el histórico van únicamente al repositorio privado confirmado. Este repositorio público contiene instrucciones y formato, no salidas reales.

## Cómo leer el resultado

- **Diario:** hasta seis cambios, transversales primero. Incluye deltas de al menos tres casos, transversales nuevas verificadas y bloqueos graves. `sin update` no significa que falló una fuente.
- **Semanal:** lee la acción, el responsable, el tamaño y la recomendación de roadmap. La tendencia pesa más que el volumen; gravedad, empresas afectadas y transversalidad aportan evidencia adicional. Los bugs van en estabilidad; si el flujo ya existe, la acción va a ayuda, contenido, soporte o guía en producto.
- **Cobertura:** se agrupan países con menos de diez casos observados, salvo mis versiones y bloqueos graves. Un ranking recortado no da un total país; una cifra nula no es cero. Un cluster compartido permite investigar una solución común, pero no prueba una causa raíz común. Lee el [método del diagnóstico](fase-2-diagnostico.md) para interpretar conteos y fuentes.

## Archivos

- `.cursor/agents/`: lector de Feedbackloop y validador de Wiki + Linear.
- `.cursor/rules/feedback-income.mdc`: fuentes permitidas, clasificación y priorización.
- `.cursor/commands/`: instrucciones para ejecutar el diario y el semanal.
- [`historico/`](historico/README.md): formato JSON con una fecha lógica por archivo y una entrada por tipo de corrida.
- [`reportes/`](reportes/README.md): nombres, ubicación y condiciones de publicación.

La escritura programada requiere confirmar repositorio privado, rama de salida y permisos de la identidad que ejecute la automatización. La prueba con datos reales y la configuración del horario son fases posteriores; ninguna se activa automáticamente.
