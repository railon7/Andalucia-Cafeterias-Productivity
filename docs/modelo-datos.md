# Modelo de datos

## Tablas

Modelo en esquema de estrella. Dimensiones núcleo: `Calendario1` (tabla de fechas) y `Centros_reunidos` (locales/terminales). Hechos: `productividad`, `Dispositorio`, `AnaliticaHis`, `Presupuestos`, `Recursos_humanos`.

| Tabla | Nº columnas | Rol |
|---|---|---|
| `AnaliticaHis` | 20 | Hechos — analítica de resultados (real) |
| `ArticulosGenerales` | 23 | Dimensión — catálogo de artículos |
| `Base` | 23 | Auxiliar / staging |
| `Calendario1` | 10 | Dimensión — calendario |
| `Centros_reunidos` | 24 | Dimensión — centros/terminales |
| `Comb TPV_A` | 17 | Auxiliar / staging |
| `Comb TPV_B` | 16 | Auxiliar / staging |
| `DiaSemana` | 2 | Auxiliar / staging |
| `Dispositorio` | 21 | Hechos — líneas de artículos vendidos |
| `FamiliasGeneral` | 4 | Dimensión — familias de producto |
| `Meses` | 2 | Auxiliar / staging |
| `MesesNombrePBI` | 2 | Auxiliar / staging |
| `Presupuestos` | 20 | Hechos — presupuesto por concepto |
| `Recursos_humanos` | 21 | Hechos — horas trabajadas |
| `Ventas` | 20 | Auxiliar / staging |
| `concepto_resultados` | 3 | Dimensión — conceptos de resultados |
| `productividad` | 67 | Hechos — ventas/horas/tickets diarios por centro |
| `resultados_centros (2)` | 20 | Auxiliar / staging |
| `trabajadores` | 15 | Dimensión — empleados |

## Relaciones

| Desde | Columna | Hacia | Columna | Cardinalidad | Filtro |
|---|---|---|---|---|---|
| `productividad` | Centro | `Centros_reunidos` | Terminal | M:M | Single |
| `productividad` | fecha | `Calendario1` | fecha | M:1 | Single |
| `Recursos_humanos` | Fecha | `Calendario1` | fecha | M:1 | Single |
| `Recursos_humanos` | Terminal | `Centros_reunidos` | Terminal | M:M | Single |
| `trabajadores` | Código Empleado | `Recursos_humanos` | Código Empleado | M:M | Both |
| `ArticulosGenerales` | Familia | `FamiliasGeneral` | Familia | M:M | Both |
| `Dispositorio` | Fecha | `Calendario1` | fecha | M:1 | Single |
| `Dispositorio` | Terminal | `Centros_reunidos` | Terminal | M:1 | Single |
| `Dispositorio` | Id_Art | `ArticulosGenerales` | Id_Art | M:M | Both |
| `AnaliticaHis` | id_concepto | `concepto_resultados` | id_concepto | M:1 | Single |
| `Presupuestos` | id_concepto | `concepto_resultados` | id_concepto | M:1 | Single |
| `AnaliticaHis` | Terminal | `Centros_reunidos` | Terminal | M:1 | Single |
| `Presupuestos` | Terminal | `Centros_reunidos` | Terminal | M:1 | Single |
| `Presupuestos` | Fecha | `Calendario1` | fecha | M:1 | Single |
| `AnaliticaHis` | Fecha | `Calendario1` | fecha | M:1 | Single |