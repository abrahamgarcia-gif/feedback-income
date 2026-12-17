# Fase 1 — Conexión y mapa de Income

Corte: 17 de diciembre de 2026. Se verificaron los tres MCP con consultas de lectura. No se usaron sustitutos ni otras fuentes. Las credenciales de este entorno permiten leer los tres MCP; esto aún no verifica el acceso desde una automatización.

## Feedback Tool

Income es un equipo de Contabilidad: `team_id=5eb10187-c471-4140-8bbf-c97f41a1b75a`. Combinar ese UUID con el valor exacto de `country` y `since`/`until` en `get_top_clusters` para filtrar los casos de clusters activos por fecha de recepción. `get_activity_summary` aplica `team_id` al ranking, no a `total_new_cases_in_period`: Colombia devuelve 19.283 casos con Income, con Expenses y sin filtro de equipo. Tampoco se pueden atribuir los pendientes sin cluster a Income con los filtros de feedback individual.

Los 30 días cerrados analizados son del **17 de noviembre al 16 de diciembre de 2026**, ambos inclusive. El MCP permite consultar ventanas de fechas, pero no expone fechas mínimas ni una política de retención. Se verificaron registros confirmados del 30 de diciembre de 2024 y del 16 de diciembre de 2026; son fechas observadas, no límites del histórico.

| Fuente | Tipo | Entradas totales | Confirmadas |
|---|---|---:|---:|
| `hubspot` | API | 1.176.995 | 203.528 |
| `feedbackUnificadoForm` | API | 4.188 | 3.845 |
| `feedback_last_500.csv` | Hoja | 2.721 | 2.721 |
| `Visitatón` | API | 630 | 590 |

Estos son los totales acumulados por fuente de `list_sources`, para todos los equipos. `get_team_summary` devuelve 30 equipos: Income, Expenses, Nómina, Synchronization, Items, POS, Reports, Accounting Process, Contador, Payments, Conversion, Contacts, Activation, Regulation, Ecosistema, Identity, Banks, Ledger, Integrations, Reactivation, Agente IA, Mobile, Loyalty, MCP, E-Providers, Contabilidad, Engagement, Payroll, Platform IA y Transversal.

## Países observados y correspondencias

«Casos Income» es la suma de `case_count` de los clusters activos devueltos por `get_top_clusters` con `limit=50`. **≥** indica que la consulta alcanzó el límite y que el valor no es un total. Límites de 100 o más fallaron en las pruebas; la herramienta no ofrece cursor. Un 0 significa que no hubo coincidencias en ese ranking, no ausencia de usuarios ni de feedback. Los conteos no son empresas únicas. La última columna numérica es un control de actividad de *todos* los equipos, no una estimación de Income.

| País en Feedback Tool | Casos Income | Actividad global por país | Wiki Alegra: punto de partida | Linear: equipo / etiqueta |
|---|---:|---:|---|---|
| República Dominicana — **mis versiones** | ≥503 | 6.385 | [Income Republica Dominicana](https://wiki.alegra.com/doc/income-republica-dominicana-D0aSw6z8rj) | `INCDPE` / `DOM` |
| Perú — **mis versiones** | ≥99 | 579 | [Income Peru](https://wiki.alegra.com/doc/income-peru-BHEOr7PXds), [PER — Guías de remisión](https://wiki.alegra.com/doc/per-guias-de-remision-EBWjmDuo60) | `INCDPE` / `PER` |
| España — **mis versiones** | ≥78 | 259 | [Income España](https://wiki.alegra.com/doc/income-espana-Ia3u46iCiM), [ESP - Documentos Verifactu](https://wiki.alegra.com/doc/esp-documentos-verifactu-HOiA0pFw9v) | `INCDPE` / `ESP` |
| Argentina | ≥72 | 389 | [ARG — Activación de FE](https://wiki.alegra.com/doc/arg-activacion-de-fe-LU9rauy5eS) | `AINCOM4` / `ARG` |
| Chile | 0 | 1 | [Creación de factura de venta - Chile](https://wiki.alegra.com/doc/creacion-de-factura-de-venta-chile-oPguNgFSEg), prueba de QA | `CHIL`; sin equipo dedicado confirmado |
| Colombia | ≥856 | 19.283 | [Income-COL](https://wiki.alegra.com/doc/income-col-5aPCK3WIcH) | `AINCOCO` / `COL` |
| Costa Rica | ≥151 | 1.835 | [CRI — Activación de FE](https://wiki.alegra.com/doc/cri-activacion-de-fe-mj2uwAOkpe) | `AINCOM4` / `CRI` |
| Estados Unidos | 0 | 19 | [USA y VEN (versión genérica)](https://wiki.alegra.com/doc/usa-y-ven-version-generica-knHVC93h6o) documenta contactos, no cobertura completa de Income | `USA`; uso comprobado en [AINCOM4-1552](https://linear.app/alegra/issue/AINCOM4-1552/220381-error-al-editar-nota-de-credito-para-aplicar-devolucion-de) |
| Kenia | 0 | 0 | [KEN - Catálogo de cuentas](https://wiki.alegra.com/doc/ken-catalogo-de-cuentas-8OVNyO5E9V) es evidencia de la versión, no de cobertura de Income | Sin etiqueta ni equipo específico confirmado |
| México | ≥180 | 2.353 | [MEX — Activación de FE](https://wiki.alegra.com/doc/mex-activacion-de-fe-KYrnvGL26L) | `AINCOM3` / `MEX` |
| Panamá | ≥105 | 565 | [PAN — Activación de FE](https://wiki.alegra.com/doc/pan-activacion-de-fe-tdNB6MllqF) | `AINCOM3` / `PAN` |
| Venezuela | 3 | 21 | [VEN - Alegra Venezuela Beta 🇻🇪](https://wiki.alegra.com/doc/ven-alegra-venezuela-beta-mfsx1xaGbo) | `VEN`; sin equipo dedicado confirmado |
| Otro — categoría, no país | 34 | 114 | Sin equivalencia confirmada con `INT` | Sin equivalencia confirmada con `OTHERS` |

El resumen global indica 34.517 casos de todos los equipos; 2.714 no quedan cubiertos al sumar los 13 valores devueltos por `list_countries`. Mantener esa diferencia sin asignar a Income ni a una versión.

### Wiki Alegra

Las colecciones accesibles fueron [Alegraland](https://wiki.alegra.com/collection/alegraland-OFRUVQlPQ5), [RevOps](https://wiki.alegra.com/collection/revops-VbyhGe7jyn) y [Personal](https://wiki.alegra.com/collection/personal-jyXe5jMtvC). Se verificó cobertura de producto en Alegraland: [TMD Income: Todo lo que Necesitas Saber (Y Más)](https://wiki.alegra.com/doc/tmd-income-todo-lo-que-necesitas-saber-y-mas-8B3okCwYFV) como mapa del dominio, [Ingresos (Income)](https://wiki.alegra.com/doc/ingresos-income-UQsQnFsBKG) para reglas de negocio y especificaciones, [Income FAQs](https://wiki.alegra.com/doc/income-faqs-OkPIP2uZ5f) y [Centro de Ayuda](https://wiki.alegra.com/doc/centro-de-ayuda-OY0hC1gHDo) como puntos de entrada para ayuda. En RevOps los resultados comprobados fueron comerciales; en Personal no hubo resultados para `Income`.

### Linear

Income no corresponde a una sola clave: `AINCOME` (`tmd-ac-income`) es general; `AINCOM5` (`tmd-ac-income-other docs`) cubre otros documentos; `AINCOCO` corresponde a Colombia, `AINCOM3` a Panamá y México, `INCDPE` a República Dominicana, Perú y España, y `AINCOM4` a Costa Rica, Argentina e internacional. Las etiquetas disponibles en el catálogo consultado incluyen `DOM`, `PER`, `ESP`, `PAN`, `MEX`, `COL`, `CRI`, `ARG`, `CHIL`, `USA`, `VEN`, `ALL` y `OTHERS`. Una etiqueta disponible no demuestra que haya issues para ese país.

Los proyectos también llevan prefijos de país en el nombre, incluso sin etiqueta; ejemplos: [Mejoras DOM](https://linear.app/alegra/project/mejoras-dom-a0478fda95e1), [Mejoras PER](https://linear.app/alegra/project/mejoras-per-9677744ee666), [ESP: Personalización de PDF - FV](https://linear.app/alegra/project/esp-personalizacion-de-pdf-fv-f1d9a94afa16) y el compartido [Sucursales | API pública (DOM-PER-ESP)](https://linear.app/alegra/project/sucursales-api-publica-dom-per-esp-d9fc0ec3f955). Se encontró [NSM Income (I-320)](https://linear.app/alegra/initiative/nsm-income-3b3153d537ac), sin etiqueta de versión. Las iniciativas no se verificaron como catálogo completo de países.

### Diferencias que requieren confirmación

- Feedback Tool lista países de origen, no ediciones oficiales. La Wiki confirma ocho países en el mapa principal de Income; Chile, Estados Unidos, Kenia y Venezuela tienen evidencia distinta (QA, contactos, catálogo contable o beta). Linear solo confirmó etiquetas para tres de esos cuatro y no confirmó un equipo dedicado para ellos.
- El mapa general de la Wiki agrupa Colombia con Costa Rica y Argentina con otros. Para enrutamiento, Linear separa Colombia y agrupa Costa Rica con Argentina e internacional, lo que coincide con la página [TMD-AC- INCOME-CRI-ARG-INT](https://wiki.alegra.com/doc/tmd-ac-income-cri-arg-int-qTgxcGqnV5).
- [INT](https://wiki.alegra.com/doc/int-a7H5uQ0dxi) no aparece como valor en Feedback Tool. No hay evidencia para sumar `Otro`, casos sin país, `INT` ni `OTHERS` como una sola versión.

Propuesta para el diagnóstico: mantener los 12 países observables, marcar los cuatro con cobertura de versión no confirmada y reportar `Otro` y los casos sin país por separado. Conservar `INT` como ruta de búsqueda, no como una serie métrica sin mapeo validado.

## Herramientas expuestas

El inventario incluye las herramientas de escritura para identificar lo que ofrece cada conector; **no se usan**.

- **Feedbackloop:** `get_activity_summary`, `get_cluster_details`, `get_recent_feedback`, `get_team_summary`, `get_top_clusters`, `list_countries`, `list_sources`, `mcp_auth`, `search_clusters`, `search_feedback`.
- **Wiki Alegra:** `create_attachment`, `create_collection`, `create_comment`, `create_document`, `delete_collection`, `delete_comment`, `delete_document`, `fetch`, `get_document_changes`, `list_collection_documents`, `list_collections`, `list_comments`, `list_documents`, `list_templates`, `list_users`, `mcp_auth`, `move_document`, `restore_document`, `update_collection`, `update_comment`, `update_document`.
- **Linear — lecturas y autenticación:** `extract_images`, `get_agent_skill`, `get_attachment`, `get_diff`, `get_diff_threads`, `get_document`, `get_initiative`, `get_issue`, `get_issue_status`, `get_milestone`, `get_notifications`, `get_project`, `get_release`, `get_release_note`, `get_status_updates`, `get_team`, `get_template`, `get_triage_responsibility`, `get_user`, `get_workspace`, `list_agent_skills`, `list_comments`, `list_custom_views`, `list_customer_needs`, `list_customers`, `list_cycles`, `list_diffs`, `list_documents`, `list_home_resources`, `list_initiative_labels`, `list_initiatives`, `list_issue_labels`, `list_issue_statuses`, `list_issues`, `list_milestones`, `list_project_labels`, `list_projects`, `list_release_notes`, `list_release_pipelines`, `list_releases`, `list_review_criteria`, `list_teams`, `list_templates`, `list_users`, `mcp_auth`, `search_documentation`, `whoami`.
- **Linear — escritura y otras acciones no utilizadas:** `create_attachment`, `create_attachment_from_upload`, `create_initiative_label`, `create_issue_label`, `delete_attachment`, `delete_comment`, `delete_customer`, `delete_customer_need`, `delete_diff_comment`, `delete_home_resource`, `delete_review_criterion`, `delete_status_update`, `mark_notification`, `merge_diff`, `prepare_attachment_upload`, `prepare_file_upload`, `request_linear_review`, `resolve_diff_thread`, `restore_initiative_label`, `restore_issue_label`, `restore_project_label`, `retire_initiative_label`, `retire_issue_label`, `retire_project_label`, `save_comment`, `save_customer`, `save_customer_need`, `save_diff_comment`, `save_document`, `save_home_pin`, `save_home_section`, `save_initiative`, `save_initiative_label`, `save_issue`, `save_issue_label`, `save_milestone`, `save_project`, `save_project_label`, `save_release`, `save_release_note`, `save_review_criterion`, `save_status_update`, `share_document`, `share_issue`, `submit_diff_review`, `unshare_issue`, `update_diff`, `update_diff_finding`.
