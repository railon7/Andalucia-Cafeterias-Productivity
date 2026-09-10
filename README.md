[![Español](https://img.shields.io/badge/Idioma-Español-blue)](#es) [![English](https://img.shields.io/badge/Language-English-green)](#en)

<a id="es"></a>
# Andalucia-Cafeterias-Productivity

Dashboard de **Power BI** para el control de productividad de una cadena de cafeterías multicentro: ventas, horas trabajadas, tickets, ticket medio, productividad por hora, analítica de resultados frente a presupuesto y comparativas interanuales.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-F2C811?logoColor=black) ![Power Query M](https://img.shields.io/badge/Power%20Query-M-217346?logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white) ![Access](https://img.shields.io/badge/Access-A4373A?logo=microsoftaccess&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

> Versión **genérica y sin datos sensibles** de un proyecto real. Se han sustituido nombres de empresa, usuarios, rutas, URLs y sistemas internos por marcadores (`Cliente A`, `tu_usuario`, `<RUTA_FUENTE>`, `TPV_A`/`TPV_B`). El `.pbix` original con datos reales **no** forma parte del repositorio.

<p align="center">
  <img src="img/dashboard-productividad.png" alt="Vista de productividad multicentro" width="820">
</p>

> 🔒 **Capturas saneadas:** en todas las imágenes se han ocultado el logo de la empresa, los nombres de los centros y todas las cifras (pixeladas o difuminadas). Muestran la estructura y el diseño del informe, no datos reales.

## Qué resuelve

Una cadena de cafeterías necesitaba unificar, en un único panel diario, datos que vivían dispersos en exportaciones de varios TPV (puntos de venta), hojas de Excel y una base Access. El objetivo: que dirección pudiera ver cada mañana cómo va cada centro frente al día/mes/año anterior y frente al presupuesto, sin montar informes a mano.

## Características

- **10 páginas de informe**: Global, Diario, Comparativa, Horas, Analítica, Tickets, Tramo Horario, Familias, Familias Anual, Eventos y Menú.
- **Modelo en estrella** con 19 tablas (2 dimensiones núcleo: calendario y centros).
- **61 medidas DAX**: productividad (€/hora), ticket medio, % por franja de servicio (desayuno/almuerzo/merienda/cena), ventas año anterior (`DATEADD`), presupuesto vs. real, acumulados progresivos.
- **ETL en Power Query (M)**: ingestión desde Excel y Access, *joins* catálogo↔TPV, normalización de columnas y consolidación de fuentes con `Table.Combine`.
- Visuales personalizados (calendario, filtro de texto) y navegación por páginas.

## Capturas

**Diario de venta y productividad** — KPIs del día, venta neta y productividad por centro, % de venta por servicio.

![Diario de ventas y KPIs](img/dashboard-diario.png)

**Comparativa de venta anual** — venta, horas y ticket medio por mes, con año anterior y dos años antes.

![Comparativa anual](img/dashboard-comparativa.png)

**Otras vistas** (difuminadas): control de horas / tramos horarios y diario operativo.

<p align="center">
  <img src="img/dashboard-horas.png" alt="Vista de horas y tramos horarios" width="420">
  <img src="img/dashboard-operativo.png" alt="Vista de diario operativo" width="420">
</p>

## Requisitos

- Power BI Desktop (versión reciente).
- Acceso a las fuentes de datos (en el original, ficheros en almacenamiento en la nube; en esta versión, los CSV de `ejemplos/`).

## Uso

1. Clona el repositorio.
2. Revisa el modelo en [`docs/modelo-datos.md`](docs/modelo-datos.md), las medidas en [`docs/medidas-dax.md`](docs/medidas-dax.md) y el ETL en [`docs/powerquery-m.md`](docs/powerquery-m.md).
3. Para reproducirlo, crea un modelo nuevo en Power BI Desktop y carga los CSV de [`ejemplos/`](ejemplos/) (datos ficticios que respetan el esquema real).
4. Reconstruye relaciones y medidas siguiendo [`docs/SOP-uso.md`](docs/SOP-uso.md).

## Estructura

```
Andalucia-Cafeterias-Productivity/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── SOP-uso.md          # cómo reproducir / mantener el informe
│   ├── aprendizaje.md      # problemas encontrados y soluciones
│   ├── modelo-datos.md     # tablas y relaciones
│   ├── medidas-dax.md      # las 61 medidas DAX
│   └── powerquery-m.md     # consultas de transformación (M)
├── img/                    # capturas saneadas del dashboard (PNG)
└── ejemplos/
    ├── productividad.example.csv
    ├── centros.example.csv
    ├── calendario.example.csv
    ├── analitica.example.csv
    └── presupuestos.example.csv
```

## Problemas resueltos (aprendizaje)

- **Fuentes heterogéneas (Excel + Access + varios TPV)** → unificadas en una tabla de hechos común con `Table.NestedJoin` + `Table.Combine`. Detalle en [`docs/aprendizaje.md`](docs/aprendizaje.md).
- **Comparativas interanuales** → resueltas con un patrón único basado en una tabla de calendario marcada como tabla de fechas y `DATEADD`.
- **Mezcla de tipos en columnas numéricas** (importes que llegaban como texto) → tipado explícito en Power Query antes de cargar.
- **Tablas de fecha automáticas** que inflaban el modelo → documentado cómo desactivarlas.

## Licencia

MIT — ver [`LICENSE`](LICENSE).

---

<a id="en"></a>
# Andalucia-Cafeterias-Productivity

**Power BI** dashboard for productivity monitoring of a multi-location coffee shop chain: sales, hours worked, tickets, average ticket value, productivity per hour, results analytics vs. budget, and year-over-year comparisons.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-F2C811?logoColor=black) ![Power Query M](https://img.shields.io/badge/Power%20Query-M-217346?logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white) ![Access](https://img.shields.io/badge/Access-A4373A?logo=microsoftaccess&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

> **Generic and anonymized version** of a real project. Company names, users, paths, URLs, and internal systems have been replaced with placeholders (`Client A`, `your_user`, `<SOURCE_PATH>`, `POS_A`/`POS_B`). The original `.pbix` file with real data is **not** included in the repository.

<p align="center">
  <img src="img/dashboard-productividad.png" alt="Multi-location productivity view" width="820">
</p>

> 🔒 **Sanitized screenshots:** in all images, company logo, location names, and all figures have been hidden (pixelated or blurred). They show the structure and design of the report, not real data.

## What it solves

A coffee shop chain needed to consolidate data scattered across multiple POS (point of sale) exports, Excel sheets, and an Access database into a single daily dashboard. The goal: for management to see every morning how each location is performing against the previous day/month/year and against budget, without manually building reports.

## Features

- **10 report pages**: Overall, Daily, Comparison, Hours, Analytics, Tickets, Time Slot, Product Families, Annual Families, Events, and Menu.
- **Star schema model** with 19 tables (2 core dimensions: calendar and locations).
- **61 DAX measures**: productivity (€/hour), average ticket value, % by service time slot (breakfast/lunch/snack/dinner), prior year sales (`DATEADD`), budget vs. actual, running totals.
- **Power Query (M) ETL**: ingestion from Excel and Access, catalog↔POS joins, column normalization, and source consolidation with `Table.Combine`.
- Custom visuals (calendar, text filter) and page navigation.

## Screenshots

**Daily sales and productivity** — KPIs for the day, net sales and productivity by location, % sales by service.

![Daily sales and KPIs](img/dashboard-diario.png)

**Annual sales comparison** — sales, hours, and average ticket by month, with prior year and two years prior.

![Annual comparison](img/dashboard-comparativa.png)

**Other views** (blurred): hours control / time slots and operational daily.

<p align="center">
  <img src="img/dashboard-horas.png" alt="Hours and time slots view" width="420">
  <img src="img/dashboard-operativo.png" alt="Operational daily view" width="420">
</p>

## Requirements

- Power BI Desktop (recent version).
- Access to data sources (in the original, files in cloud storage; in this version, CSVs from `examples/`).

## Usage

1. Clone the repository.
2. Review the model in [`docs/modelo-datos.md`](docs/modelo-datos.md), the measures in [`docs/medidas-dax.md`](docs/medidas-dax.md), and the ETL in [`docs/powerquery-m.md`](docs/powerquery-m.md).
3. To reproduce it, create a new model in Power BI Desktop and load the CSVs from [`examples/`](examples/) (fictional data that respects the real schema).
4. Reconstruct relationships and measures following [`docs/SOP-uso.md`](docs/SOP-uso.md).

## Structure

```
Andalucia-Cafeterias-Productivity/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── SOP-uso.md          # how to reproduce / maintain the report
│   ├── aprendizaje.md      # problems encountered and solutions
│   ├── modelo-datos.md     # tables and relationships
│   ├── medidas-dax.md      # the 61 DAX measures
│   └── powerquery-m.md     # transformation queries (M)
├── img/                    # sanitized dashboard screenshots (PNG)
└── examples/
    ├── productividad.example.csv
    ├── centros.example.csv
    ├── calendario.example.csv
    ├── analitica.example.csv
    └── presupuestos.example.csv
```

## Problems solved (lessons learned)

- **Heterogeneous sources (Excel + Access + multiple POS)** → unified in a single fact table with `Table.NestedJoin` + `Table.Combine`. Details in [`docs/aprendizaje.md`](docs/aprendizaje.md).
- **Year-over-year comparisons** → solved with a single pattern based on a calendar table marked as a date table and `DATEADD`.
- **Type mixing in numeric columns** (amounts arriving as text) → explicit typing in Power Query before loading.
- **Automatic date tables** inflating the model → documented how to disable them.

## License

MIT — see [`LICENSE`](LICENSE).
