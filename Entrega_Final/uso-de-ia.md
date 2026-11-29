# Uso de inteligencia artificial

Declaración del grupo sobre el uso de IA en AutoCar (front y API).

## Qué herramienta

**Claude Code**, el asistente de programación de Anthropic (modelo Claude Opus), en la terminal. Lo usamos del 29/10 al 25/11 en los dos repositorios. Los commits en los que participó llevan la línea `Co-Authored-By: Claude`.

## Para qué

- **Escribir código a partir de lo que decidíamos nosotros.** Las reglas del negocio (precio de la inspección, comisión, checklist de 10 ítems, perfiles del comprador, fórmula de "para vos", afiliación) las definimos el grupo con las devoluciones del docente. La herramienta proponía la implementación y nosotros la revisábamos, la probábamos en dev y la pasábamos a main.
- **Buscar errores.** Leer logs de Render, respuestas de la API y fallas de las pruebas para encontrar la causa.
- **Pruebas.** Casos de PHPUnit, pruebas del front (`npm test`) y de Playwright.
- **Documentación.** Ordenar y redactar READMEs, documentos de cada entrega y comentarios, a partir de lo implementado.

No usamos librerías ni frameworks generados ni traídos por la herramienta: las reglas de la cátedra (HTML, CSS, JS y PHP propios, servicios externos por su API) se mantienen.

## En qué partes del código

| Parte | Dónde | Cómo se usó |
|---|---|---|
| Metabuscador y recolectores | back `recolectores/`, `src/MetaBusqueda/`, `src/Comparador/` | Recolectores de cada sitio, comparador y carga en Firestore |
| Inspecciones | back `src/Inspecciones/`, front `front/pages/talleres/`, `front/pages/operaciones/` | Estados, informe y firma, presupuestos, fallas típicas |
| Pagos | back `src/Pagos/` | Integración con Mercado Pago por su API (curl) |
| Estadísticas y parámetros | back `src/Admin/`, `src/Estadisticas/`, `src/Parametros/`, front `front/pages/admin/` | Métricas, embudo, gráficos y pantalla de parámetros |
| Base de datos | back `database/` | Migraciones idempotentes y `schema.sql` |
| Pruebas | back `tests/`, front `tests/` | Unitarias, de integración y de punta a punta |
| Documentación | READMEs, `docs/`, `Entrega_*/` | Redacción y puesta al día |

## Qué hicimos nosotros

Decidir qué se hace y por qué, revisar cada cambio antes de mergearlo, probarlo en el entorno dev y defenderlo en las presentaciones. Si algo no lo entendíamos, no lo subíamos.
