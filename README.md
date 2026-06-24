# Andalucia-Cafeterias-Productivity

Dashboard de **Power BI** para el control de productividad de una cadena de cafeterías multicentro: ventas, horas trabajadas, tickets, ticket medio, productividad por hora, analítica de resultados frente a presupuesto y comparativas interanuales.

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
