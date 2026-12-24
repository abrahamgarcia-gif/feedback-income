# Reportes de Income

- `diario-YYYY-MM-DD.md`: una pantalla de cambios, primero transversales, luego **mis versiones** y luego el resto. Indica los dos días observados y los huecos de cobertura. `sin update` significa que el análisis completo no encontró cambios relevantes.
- `semanal-YYYY-MM-DD.md`: ventanas, transversales, ranking por versión, estabilidad y cobertura. Lee la acción y su recomendación de roadmap; consulta la evidencia enlazada antes de convertirla en trabajo.
- `YYYY-MM-DD` es la fecha lógica en Ciudad de México. Cada reporte se corresponde con la entrada `daily` o `weekly` del [histórico](../historico/README.md), con las mismas ventanas y modalidad.

## Destino y publicación

Las ejecuciones manuales y pruebas escriben en `diagnostico-local/reportes/` y `diagnostico-local/historico/`. No publican resultados. Un clon público, un destino no coincidente o una visibilidad desconocida siempre se quedan en ese modo.

Solo una **automatización autorizada** puede guardar en `reportes/` y `historico/` del repositorio personal privado confirmado. Comprueba el propietario/nombre y el remoto de escritura contra la configuración de la automatización y verifica en GitHub que la visibilidad siga siendo `PRIVATE`. Comprueba la rama de salidas aprobada; si no está configurada o no coincide, no publiques. No uses `origin` a ciegas si pertenece al código público. No cambies visibilidad ni transfieras resultados de manera implícita.

En una corrida autorizada, prepara reporte e histórico en el checkout privado, más `versiones.md` solo si cambió el mapa. Valida ventanas, formato y privacidad, y prepara exclusivamente las rutas autorizadas. Haz un solo commit y sube a la rama aprobada. Si otro proceso se adelantó, conserva ambos tipos de corrida y vuelve a verificar sobre la última versión; no fuerces el push. Un fallo sin resultados fiables no reemplaza un reporte completo. Los MCP de feedback, Wiki y Linear permanecen en solo lectura.
