# Versiones observadas de Income

Mapa de búsqueda basado en la [Fase 1](fase-1-conexion.md#países-observados-y-correspondencias). «Feedback Tool» es el valor exacto para `country`. Wiki indica el punto de partida, no certifica que todo esté desplegado.

| Clave | Feedback Tool | Wiki Alegra | Linear | Estado |
|---|---|---|---|---|
| `DOM` | República Dominicana | Income Republica Dominicana | `INCDPE` / `DOM` | **Mis versiones** |
| `PER` | Perú | Income Peru; PER — Guías de remisión | `INCDPE` / `PER` | **Mis versiones** |
| `ESP` | España | Income España; ESP - Documentos Verifactu | `INCDPE` / `ESP` | **Mis versiones** |
| `ARG` | Argentina | ARG — Activación de FE; TMD-AC- INCOME-CRI-ARG-INT | `AINCOM4` / `ARG` | Observada |
| `CHIL` | Chile | Creación de factura de venta - Chile (QA) | etiqueta `CHIL` | Cobertura por confirmar |
| `COL` | Colombia | Income-COL | `AINCOCO` / `COL` | Observada |
| `CRI` | Costa Rica | CRI — Activación de FE; TMD-AC- INCOME-CRI-ARG-INT | `AINCOM4` / `CRI` | Observada |
| `USA` | Estados Unidos | USA y VEN (versión genérica; contactos) | `AINCOM4` / `USA`, etiqueta observada | Cobertura por confirmar |
| `KEN` | Kenia | KEN - Catálogo de cuentas (no Income) | Sin equivalencia confirmada | Cobertura por confirmar |
| `MEX` | México | MEX — Activación de FE | `AINCOM3` / `MEX` | Observada |
| `PAN` | Panamá | PAN — Activación de FE | `AINCOM3` / `PAN` | Observada |
| `VEN` | Venezuela | VEN - Alegra Venezuela Beta | etiqueta `VEN` | Cobertura por confirmar |

- Rutas complementarias: `AINCOME`, `AINCOM5`, etiqueta transversal `ALL`. Busca también por palabras dentro del equipo sin exigir etiqueta. `INT` es una pista de búsqueda, no un país en Feedback Tool.
- Consulta `Otro` como valor explícito, sin equivalencia confirmada con `OTHERS`. «Sin país» no tiene filtro específico; no da puntos de transversalidad.
- Reporta cada nombre nuevo de `list_countries` y añade una fila `por_confirmar` en el registro del destino con Wiki/Linear pendientes. En modo local, inicializa `diagnostico-local/versiones.md` desde este mapa si no existe; luego conserva las filas nuevas en esa copia. En el repositorio privado, actualiza este archivo junto a la corrida. Añade por nombre exacto de Feedback Tool; no renombres ni retires valores por omisiones temporales. No sumes una versión nueva a «mis versiones» sin confirmación.
