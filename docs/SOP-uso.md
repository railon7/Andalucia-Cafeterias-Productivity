# SOP — Uso y mantenimiento del informe

Procedimiento para reproducir el modelo desde cero y para mantenerlo en producción.

## A. Reproducir el informe con los datos de ejemplo

1. Abre **Power BI Desktop** y crea un archivo nuevo.
2. `Obtener datos` → `Texto/CSV` y carga, uno a uno, los ficheros de `ejemplos/`:
   - `centros.example.csv` (dimensión de centros/terminales)
   - `calendario.example.csv` (dimensión de fechas)
   - `productividad.example.csv` (hechos diarios)
   - `analitica.example.csv` y `presupuestos.example.csv` (resultados real vs. presupuesto)
3. En **Vista de modelo**, marca `calendario` como *tabla de fechas* (columna `fecha`).
4. Crea las relaciones (ver `modelo-datos.md`):
   - `productividad[Centro]` → `centros[Terminal]`
   - `productividad[fecha]` → `calendario[fecha]`
   - `analitica[Terminal]` / `presupuestos[Terminal]` → `centros[Terminal]`
   - `analitica[Fecha]` / `presupuestos[Fecha]` → `calendario[fecha]`
5. Crea una tabla vacía de medidas (`MEDIDAS (T)`) y pega las medidas de `medidas-dax.md`.
6. Construye los visuales por página (ver lista en el README).

## B. Conectar a fuentes reales (entorno de producción)

1. En Power Query, sustituye el marcador `<RUTA_FUENTE>/archivo.xlsx` por la ruta/URL real de tu organización.
2. Configura las credenciales de la fuente (organizacional / OAuth para nube; ODBC/ACE para Access).
3. Si usas Access (`.mdb`/`.accdb`), instala el *Microsoft Access Database Engine* (driver ACE) en la máquina que refresca.
4. `Cerrar y aplicar`.

## C. Refresco y publicación

1. Refresca el modelo (`Inicio` → `Actualizar`).
2. Publica en el servicio de Power BI en el área de trabajo correspondiente.
3. Si refrescas en la nube, configura un **gateway** para las fuentes locales (Access) y programa el refresco.

## D. Buenas prácticas de mantenimiento

- Mantén nombres de columnas estables en las fuentes: el ETL depende de ellos.
- Tras cambios de esquema en origen, revisa los pasos de *tipado* y *expansión de columnas* en Power Query.
- Documenta cada medida nueva en `medidas-dax.md`.
- Antes de compartir el `.pbix`, recuerda que **contiene datos**: no lo subas a repositorios públicos.
