# Consultas Power Query (M)

Total de consultas (queries): **19**.

Patrón general: extracción desde Excel/Access en almacenamiento en la nube (`Web.Contents`), tipado de columnas, *joins* catálogo↔TPV y consolidación con `Table.Combine`.

> URLs, tenant, usuario y nombres de sistemas (TPV_A/TPV_B) sustituidos por marcadores.


## `Centros_reunidos`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    Centros_reunidos_Table = Origen{[Item="Centros_reunidos",Kind="Table"]}[Data]
in
    Centros_reunidos_Table
```


## `concepto_resultados`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    concepto_resultados_Table = Origen{[Item="concepto_resultados",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(concepto_resultados_Table,{{"Concepto", type text}, {"id_concepto", Int64.Type}})
in
    #"Tipo cambiado"
```


## `productividad`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    productividad_Table = Origen{[Item="productividad",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(productividad_Table,{{"Centro", Int64.Type}, {"dia", Int64.Type}, {"mes", Int64.Type}, {"año", Int64.Type}, {"Base", type number}, {"Tickets TPV_B", Int64.Type}, {"€ Desayuno", type any}, {"T  Desayuno", type any}, {"€ Almuerzo", type any}, {"T Almuerzo", type any}, {"€ Merienda", type any}, {"T Merienda", type any}, {"€ Cena", type any}, {"T Cena", type any}, {"Nº Eventos", Int64.Type}, {"€ Eventos", Int64.Type}, {"T Menu", type any}, {"Nº Menus", Int64.Type}, {"€ Menu", Int64.Type}, {"V Tarjeta", type any}, {"T Tarjeta", type any}, {"T Personal", type any}, {"€ Personal", type any}, {"Venta Neta", type number}, {"tickets", Int64.Type}, {"Venta Repuesta", type any}, {"Correcion Ticket", type any}, {"GOPick", type any}, {"Venta Repuesta Historico", type any}, {"Horas Repuestas Historico", type any}, {"Correcion Ticket Historico", type any}, {"GOPick  Historico", type any}, {"TM", type number}, {"fecha", type date}, {"n semana", Int64.Type}, {"dia semana", Int64.Type}, {"horas", Int64.Type}, {"Trabajadores", Int64.Type}, {"Horas Ett", Int64.Type}, {"Horas Ett Evento", Int64.Type}, {"Trabajadores ETT", Int64.Type}, {"productividad", Int64.Type}, {"contar dias", Int64.Type}, {"% Evento", Int64.Type}, {"% Venta menu", Int64.Type}, {"% Go", Int64.Type}, {"Base Sin Evento2", Int64.Type}, {"Trimestre", Int64.Type}, {"Tipo dia", Int64.Type}})
in
    #"Tipo cambiado"
```


## `Recursos_humanos`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    Recursos_humanos_Table = Origen{[Item="Recursos_humanos",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(Recursos_humanos_Table,{{"Terminal", Int64.Type}, {"año", Int64.Type}, {"mes", Int64.Type}, {"dia", Int64.Type}, {"Trabajador", type text}, {"Horas Trabajadas", type number}, {"EXTRA", type any}, {"Descripcion Operacion", type any}, {"Horas contactuales", Int64.Type}, {"Tipo Mo", type text}, {"Nº Trabajadores", Int64.Type}, {"Jornada Media", type number}, {"Fecha", Int64.Type}, {"mes2", Int64.Type}, {"N semana", Int64.Type}, {"Dia Semana", Int64.Type}, {"Código Empleado", Int64.Type}, {"Código Centro", Int64.Type}, {"Trabajadores", type number}})
in
    #"Tipo cambiado"
```


## `trabajadores`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    trabajadores_Table = Origen{[Item="trabajadores",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(trabajadores_Table,{{"Código Empleado", Int64.Type}, {"Nombre Completo", type text}, {"NIF", type text}, {"NASS", type any}, {"Código Centro", Int64.Type}, {"Nombre del Centro", type text}, {"Terminal", type any}, {"Posición/Puesto de trabajo", type any}, {"Código Contrato", type any}, {"Nombre Sesame", type any}, {"Fecha de alta en compañía", type any}, {"Fecha Fin Contrato", type any}, {"Fecha de baja en compañía", type any}, {"% de retención", type any}})
in
    #"Tipo cambiado"
```


## `DiaSemana`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    DiaSemana_Table = Origen{[Item="DiaSemana",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(DiaSemana_Table,{{"ID_DIASEMANA", Int64.Type}, {"Dia Semana", type text}})
in
    #"Tipo cambiado"
```


## `MesesNombrePBI`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    MesesNombrePBI_Table = Origen{[Item="MesesNombrePBI",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(MesesNombrePBI_Table,{{"Nombre Mes", type text}, {"Mes", Int64.Type}})
in
    #"Tipo cambiado"
```


## `resultados_centros (2)`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    resultados_centros_Table = Origen{[Item="resultados_centros",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(resultados_centros_Table,{{"Tipo", Int64.Type}, {"Año", Int64.Type}, {"Mes", Int64.Type}, {"Terminal", Int64.Type}, {"centro", type text}, {"Concepto", type text}, {"Importe", type number}, {"id_concepto", Int64.Type}})
in
    #"Tipo cambiado"
```


## `Calendario1`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    Calendario_Table = Origen{[Item="Calendario",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(Calendario_Table,{{"Año", Int64.Type}, {"Mes", Int64.Type}, {"Dia", Int64.Type}, {"fecha", type date}, {"n semana", Int64.Type}, {"dia semana", Int64.Type}, {"Observacion", type any}, {"Festivo", type any}})
in
    #"Tipo cambiado"
```


## `Meses`

```m
let
    Origen = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("i45WMlTSUXLNSy3KV4rViVYyAvLcUpOKYHxjIN83sagKwjMB8hyTijJzwDxTsFwlRMoMyPEqzcuE8MzBvBwozwKkLT2/uATCtQRyg1MLSjJTc4EWgYUMDYBi/sklpXABkLP88suQ1YDc5pKZDBOKBQA=", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [Mes = _t, NomMes = _t]),
    #"Tipo cambiado" = Table.TransformColumnTypes(Origen,{{"Mes", Int64.Type}, {"NomMes", type text}})
in
    #"Tipo cambiado"
```


## `Ventas`

```m
let
    Origen = Access.Database(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), [CreateNavigationProperties=true]),
    _Ventas = Origen{[Schema="",Item="Ventas"]}[Data],
    #"Columnas quitadas" = Table.RemoveColumns(_Ventas,{"ComB", "IvaInclu", "Cam", "ComC", "Esp", "Person", "Orden", "Lote", "Env", "Reeq", "ReeqPor"}),
    #"Fecha insertada" = Table.AddColumn(#"Columnas quitadas", "Fecha.1", each DateTime.Date([Fecha]), type date),
    #"Hora insertada" = Table.AddColumn(#"Fecha insertada", "Hora", each DateTime.Time([Fecha]), type time)
in
    #"Hora insertada"
```


## `Base`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    Base_Sheet = Origen{[Item="Base",Kind="Sheet"]}[Data],
    #"Encabezados promovidos" = Table.PromoteHeaders(Base_Sheet, [PromoteAllScalars=true]),
    #"Tipo cambiado" = Table.TransformColumnTypes(#"Encabezados promovidos",{{"Descripción", type text}, {"Cód. Barras", Int64.Type}, {"Referencia", type text}, {"Código Artículo", type any}, {"Família", type any}, {"Fecha", type datetime}, {"Hora", type time}, {"Area de Negocio Factura", type text}, {"Número Factura", Int64.Type}, {"Código", Int64.Type}, {"Cliente", type any}, {"Forma de Pago", type text}, {"N Factura", type any}, {"Uds.", Int64.Type}, {"IMPORTE", type number}, {"Base", type number}, {"dia", Int64.Type}, {"mes", Int64.Type}, {"año", Int64.Type}, {"tiempo", Int64.Type}, {"tickets", type number}})
in
    #"Tipo cambiado"
```


## `ArticulosGenerales`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    ArticulosGenerales_Table = Origen{[Item="ArticulosGenerales",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(ArticulosGenerales_Table,{{"Id_Art", type any}, {"Familia", type text}, {"SubFam", type text}, {"Formato", type text}, {"Descripcion", type text}, {"Desc TPV_B", type text}, {"Desc Token", type any}, {"Desc Glop", type any}, {"Coste", type number}, {"Iva", Int64.Type}, {"PvpB", type any}, {"PvpM", type any}, {"PvpT", type any}, {"Fultcom", type any}, {"LUGAR", type any}, {"Ivamed", type any}, {"PvpB2", type any}, {"PvpM2", type any}, {"PvpT2", type any}, {"Art TPV_B", Int64.Type}, {"Art Token", type any}, {"Art Glop", type any}, {"Medida", Int64.Type}})
in
    #"Tipo cambiado"
```


## `FamiliasGeneral`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    FamiliasGeneral_Table = Origen{[Item="FamiliasGeneral",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(FamiliasGeneral_Table,{{"Familia", type text}, {"SubFam", type text}, {"Lugar", type any}, {"id_familia", type any}})
in
    #"Tipo cambiado"
```


## `Comb TPV_A`

```m
let
    Origen = Table.NestedJoin(ArticulosGenerales, {"Art Token"}, Base, {"Cód. Barras"}, "Base", JoinKind.RightOuter),
    #"Se expandió Base" = Table.ExpandTableColumn(Origen, "Base", {"Fecha", "Hora", "Número Factura", "Código", "Cliente", "Forma de Pago", "N Factura", "Uds.", "IMPORTE", "Base", "dia", "mes", "año", "tiempo", "tickets", "Terminal"}, {"Base.Fecha", "Base.Hora", "Base.Número Factura", "Base.Código", "Base.Cliente", "Base.Forma de Pago", "Base.N Factura", "Base.Uds.", "Base.IMPORTE", "Base.Base", "Base.dia", "Base.mes", "Base.año", "Base.tiempo", "Base.tickets", "Base.Terminal"}),
    #"Columnas quitadas" = Table.RemoveColumns(#"Se expandió Base",{"Desc Glop", "Iva", "PvpB", "PvpM", "PvpT", "Fultcom", "Ivamed", "PvpB2", "PvpM2", "PvpT2", "Art TPV_B", "Art Glop", "Base.Código", "Base.N Factura", "Base.IMPORTE", "Base.dia", "Base.mes", "Base.año", "Familia", "SubFam", "Formato", "LUGAR"}),
    #"Tipo cambiado" = Table.TransformColumnTypes(#"Columnas quitadas",{{"Base.Terminal", Int64.Type}, {"Base.Cliente", type text}})
in
    #"Tipo cambiado"
```


## `Comb TPV_B`

```m
let
    Origen = Table.NestedJoin(ArticulosGenerales, {"Desc TPV_B"}, Ventas, {"Descripción"}, "Ventas", JoinKind.RightOuter),
    #"Se expandió Ventas" = Table.ExpandTableColumn(Origen, "Ventas", {"Nventa", "Fpago", "Mesa", "Cdad", "Parcial", "Terminal", "Cliente", "Fecha.1", "Hora"}, {"Ventas.Nventa", "Ventas.Fpago", "Ventas.Mesa", "Ventas.Cdad", "Ventas.Parcial", "Ventas.Terminal", "Ventas.Cliente", "Ventas.Fecha.1", "Ventas.Hora"}),
    #"Columnas quitadas" = Table.RemoveColumns(#"Se expandió Ventas",{"Iva", "PvpB", "PvpM", "PvpT", "Fultcom", "Ivamed", "PvpB2", "PvpM2", "PvpT2", "Art Token", "Art Glop", "Medida", "Familia", "SubFam", "Formato", "LUGAR"}),
    #"Tipo cambiado" = Table.TransformColumnTypes(#"Columnas quitadas",{{"Ventas.Terminal", Int64.Type}})
in
    #"Tipo cambiado"
```


## `Dispositorio`

```m
let
    Origen = Table.Combine({#"Comb TPV_A", #"Comb TPV_B"}),
    #"Columnas combinadas" = Table.CombineColumns(Table.TransformColumnTypes(Origen, {{"Base.Terminal", type text}, {"Ventas.Terminal", type text}}, "es-ES"),{"Base.Terminal", "Ventas.Terminal"},Combiner.CombineTextByDelimiter("", QuoteStyle.None),"Terminal"),
    #"Columnas combinadas1" = Table.CombineColumns(Table.TransformColumnTypes(#"Columnas combinadas", {{"Base.Fecha", type text}, {"Ventas.Fecha.1", type text}}, "es-ES"),{"Base.Fecha", "Ventas.Fecha.1"},Combiner.CombineTextByDelimiter(" ", QuoteStyle.None),"Fecha"),
    #"Columnas combinadas2" = Table.CombineColumns(Table.TransformColumnTypes(#"Columnas combinadas1", {{"Base.Hora", type text}, {"Ventas.Hora", type text}}, "es-ES"),{"Base.Hora", "Ventas.Hora"},Combiner.CombineTextByDelimiter(" ", QuoteStyle.None),"Hora Minutos"),
    #"Columnas combinadas3" = Table.CombineColumns(Table.TransformColumnTypes(#"Columnas combinadas2", {{"Ventas.Nventa", type text}, {"Base.Número Factura", type text}}, "es-ES"),{"Ventas.Nventa", "Base.Número Factura"},Combiner.CombineTextByDelimiter("", QuoteStyle.None),"NFacturas"),
    #"Columnas combinadas4" = Table.CombineColumns(Table.TransformColumnTypes(#"Columnas combinadas3", {{"Base.Uds.", type text}, {"Ventas.Cdad", type text}}, "es-ES"),{"Base.Uds.", "Ventas.Cdad"},Combiner.CombineTextByDelimiter(" ", QuoteStyle.None),"Cantidad"),
    #"Columnas combinadas5" = Table.CombineColumns(Table.TransformColumnTypes(#"Columnas combinadas4", {{"Base.Base", type text}, {"Ventas.Parcial", type text}}, "es-ES"),{"Base.Base", "Ventas.Parcial"},Combiner.CombineTextByDelimiter(" ", QuoteStyle.None),"Ventas Netas"),
    #"Columnas combinadas6" = Table.CombineColumns(Table.TransformColumnTypes(#"Columnas combinadas5", {{"Ventas.Fpago", type text}}, "es-ES"),{"Base.Forma de Pago", "Ventas.Fpago"},Combiner.CombineTextByDelimiter(" ", QuoteStyle.None),"Forma Pago"),
    #"Columnas combinadas7" = Table.CombineColumns(#"Columnas combinadas6",{"Base.Cliente", "Ventas.Cliente"},Combiner.CombineTextByDelimiter(" ", QuoteStyle.None),"Cliente"),
    #"Tipo cambiado" = Table.TransformColumnTypes(#"Columnas combinadas7",{{"NFacturas", Int64.Type}, {"Terminal", type number}, {"Cantidad", type number}, {"Ventas Netas", type number}, {"Hora Minutos", type time}, {"Fecha", type datetime}, {"Art Token", Int64.Type}, {"Id_Art", Int64.Type}, {"Desc Token", type text}})
in
    #"Tipo cambiado"
```


## `AnaliticaHis`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    AnaliticaHis_Table = Origen{[Item="AnaliticaHis",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(AnaliticaHis_Table,{{"Tipo", Int64.Type}, {"Año", Int64.Type}, {"Mes", Int64.Type}, {"Terminal", Int64.Type}, {"centro", type text}, {"Concepto", type text}, {"Importado", type number}, {"Columna1", type any}, {"RICAVI", type number}, {"Margen Directo", type number}, {"KPI", type number}, {"Importe", type number}, {"id_concepto", Int64.Type}, {"% Concepto", type number}, {"Imp AA", Int64.Type}, {"% Imp AA", Int64.Type}, {"Imp Bud", Int64.Type}, {"% Imp Bud", Int64.Type}, {"Fecha", type date}, {"Facturación", type number}})
in
    #"Tipo cambiado"
```


## `Presupuestos`

```m
let
    Origen = Excel.Workbook(Web.Contents("<RUTA_FUENTE>/archivo.xlsx"), null, true),
    Presupuestos_Table = Origen{[Item="Presupuestos",Kind="Table"]}[Data],
    #"Tipo cambiado" = Table.TransformColumnTypes(Presupuestos_Table,{{"Tipo", Int64.Type}, {"Año", Int64.Type}, {"Mes", Int64.Type}, {"Terminal", Int64.Type}, {"centro", type text}, {"Concepto", type text}, {"Importado", type number}, {"Columna1", type any}, {"RICAVI", type number}, {"Margen Directo", type number}, {"KPI", type number}, {"Importe", type number}, {"id_concepto", Int64.Type}, {"% Concepto", type number}, {"Imp AA", Int64.Type}, {"% Imp AA", Int64.Type}, {"Imp Bud", Int64.Type}, {"% Imp Bud", Int64.Type}, {"Fecha", type date}, {"Facturación", type number}})
in
    #"Tipo cambiado"
```
