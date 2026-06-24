# Aprendizaje — Problemas encontrados y soluciones

La sección más valiosa del proyecto: decisiones técnicas y baches reales resueltos.

## 1. Fuentes de datos heterogéneas y dispersas

**Problema:** los datos venían de sistemas distintos — exportaciones de dos TPV (uno en Excel, otro en una base Access `.mdb`), un catálogo de artículos en Excel y hojas de analítica/presupuesto.

**Solución:** se normalizó cada fuente en Power Query y se unificaron las líneas de venta con `Table.NestedJoin` (catálogo ↔ exportación de cada TPV) y luego `Table.Combine` para apilar ambos TPV en una única tabla de hechos (`Dispositorio`). Así las medidas funcionan igual sea cual sea el origen.

**Reutilizable:** patrón "normalizar → unir por catálogo → combinar" para cualquier consolidación multi-origen.

## 2. Comparativas interanuales e intermensuales

**Problema:** dirección quería ver cada KPI frente al mismo periodo del año/mes anterior (ventas, horas, tickets, menús...).

**Solución:** una única tabla de calendario marcada como *tabla de fechas*, y un patrón repetido con `CALCULATE(..., DATEADD(Calendario1[fecha], -1, YEAR))` (y `-1 MONTH`). Se evitó duplicar lógica creando medidas base (`VMD Tot`, `VAA`) y derivando el resto (`Dif VAA`, `% Dif VAA`).

**Reutilizable:** *time intelligence* con tabla de fechas central + medidas base reutilizadas por las derivadas.

## 3. Columnas numéricas que llegaban como texto

**Problema:** importes y tiempos (`€ Desayuno`, `T Almuerzo`...) llegaban con tipo `any`/texto, rompiendo agregaciones y `DIVIDE`.

**Solución:** tipado explícito (`Table.TransformColumnTypes`) en el primer paso de cada consulta y uso de `DIVIDE` (que gestiona el divisor 0) en lugar de `/`.

**Reutilizable:** tipar siempre en origen; preferir `DIVIDE` frente al operador de división.

## 4. Acumulados progresivos (YTD) con filtro de mes

**Problema:** mostrar el acumulado del año hasta el mes seleccionado, comparable con el año anterior.

**Solución:** medidas `RProgre` / `RProgreAA` con `VAR` + `CALCULATE` anidados y `FILTER(ALLSELECTED(...))` sobre el calendario, capturando el `MAX` del mes en contexto.

**Reutilizable:** plantilla de acumulado hasta-fecha respetando la selección del usuario.

## 5. El modelo crecía sin control (tablas de fecha automáticas)

**Problema:** Power BI crea una `LocalDateTable`/`DateTableTemplate` oculta por cada columna de fecha, hinchando el archivo.

**Solución:** desactivar `Opciones → Carga de datos → Auto fecha/hora` y usar exclusivamente la tabla `Calendario1`.

**Reutilizable:** desactivar auto fecha/hora en todos los modelos serios.

## 6. Saneamiento para publicar

**Problema:** el `.pbix` contenía nombre de empresa, usuario, tenant y URLs internas embebidas en las consultas M y en metadatos.

**Solución:** sustitución por marcadores (`Cliente A`, `tu_usuario`, `<RUTA_FUENTE>`, `TPV_A`/`TPV_B`), `.gitignore` que excluye `*.pbix`/`*.xlsx`/`*.mdb`, y verificación con búsqueda de texto antes del commit.

**Reutilizable:** checklist de saneamiento + `git grep` previo al primer commit.
