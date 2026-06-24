# Medidas DAX del modelo

Total de medidas: **61**. Organizadas en tres tablas de medidas: `MEDIDAS (T)`, `Med Articulos (T)` y `ANALITICA (T)`.

> Nombres de tablas/columnas conservados por ser términos genéricos de negocio (productividad, ventas, horas...). Cualquier referencia a cliente, sistema o ruta se sustituye por marcadores.


## Tabla de medidas: `MEDIDAS (T)`

### Prod Total(M)

```dax
Prod Total(M) = DIVIDE(SUM(productividad[Venta Neta]),SUM(productividad[horas]))
```

### TM Total(M)

```dax
TM Total(M) = DIVIDE(SUM(productividad[Venta Neta]),SUM(productividad[tickets]))
```

### ProdT Total(M)

```dax
ProdT Total(M) = DIVIDE(SUM(productividad[tickets]),SUM(productividad[horas]))
```

### %Alm Total(M)

```dax
%Alm Total(M) = DIVIDE(SUM(productividad[€ Almuerzo]),SUM(productividad[Venta Neta]))
```

### %Des Total(M)

```dax
%Des Total(M) = DIVIDE(SUM(productividad[€ Desayuno]),SUM(productividad[Venta Neta]))
```

### %Mer Total(M)

```dax
%Mer Total(M) = DIVIDE(SUM(productividad[€ Merienda]),SUM(productividad[Venta Neta]))
```

### %Cen Total(M)

```dax
%Cen Total(M) = DIVIDE(SUM(productividad[€ Cena]),SUM(productividad[Venta Neta]))
```

### VMD (M)

```dax
VMD (M) = DIVIDE(SUM(productividad[Venta Neta]),SUM(productividad[contar dias]))
```

### %Event Total(M)

```dax
%Event Total(M) = DIVIDE(SUM(productividad[€ Eventos]),SUM(productividad[Venta Neta]))
```

### VDSemana(M)

```dax
VDSemana(M) = // (medida vacía / placeholder)
```

### TM Des(M)

```dax
TM Des(M) = DIVIDE(SUM(productividad[€ Desayuno]),SUM(productividad[T  Desayuno]))
```

### TM Alm (M)

```dax
TM Alm (M) = DIVIDE(SUM(productividad[€ Almuerzo]),SUM(productividad[T Almuerzo]))
```

### TM Mer(M)

```dax
TM Mer(M) = DIVIDE(SUM(productividad[€ Merienda]),SUM(productividad[T Merienda]))
```

### TM Cen(M)

```dax
TM Cen(M) = DIVIDE(SUM(productividad[€ Cena]),SUM(productividad[T Cena]))
```

### Prod AA (M)

```dax
Prod AA (M) = DIVIDE(SUM(productividad[VD AA]),SUM(productividad[H AA]))
```

### TM AA(M)

```dax
TM AA(M) = DIVIDE(SUM(productividad[VD AA]),SUM(productividad[TD AA]))
```

### VMA

```dax
VMA = 
VAR _VMA =CALCULATE(SUM(productividad[Venta Neta]),DATEADD(Calendario1[fecha],-1,MONTH))
RETURN
_VMA
```

### HMA

```dax
HMA = CALCULATE(SUM(productividad[horas]),DATEADD(Calendario1[fecha],-1,MONTH))
```

### Prod MA

```dax
Prod MA = DIVIDE(CALCULATE(SUM(productividad[Venta Neta]),DATEADD(Calendario1[fecha],-1,MONTH)),CALCULATE(SUM(productividad[horas]),DATEADD(Calendario1[fecha],-1,MONTH)))
```

### Ranalitico AA2

```dax
Ranalitico AA2 = CALCULATE(SUM(AnaliticaHis[Importe]),DATEADD(Calendario1[fecha],-1,YEAR))
```

### Ranalitico% AA2

```dax
Ranalitico% AA2 = DIVIDE(CALCULATE(SUM(AnaliticaHis[Importe]),DATEADD(Calendario1[fecha],-1,YEAR)),CALCULATE(SUM(AnaliticaHis[Facturación]),DATEADD(Calendario1[fecha],-1,YEAR)))
```

### RProgre

```dax
RProgre = 
VAR _MaxMes= MAX(Calendario1[mes])
VAR _Messelect= SELECTEDVALUE(AnaliticaHis[Mes])
VAR _MaxAnual= MAX(Meses[Mes])
VAR _AcumRAnal= CALCULATE(CALCULATE(SUM(AnaliticaHis[Importe]),FILTER(ALLSELECTED(Calendario1),Calendario1[mes]<=_MaxMes)),FILTER(ALL(Calendario1),Calendario1[Año]=SUM(AnaliticaHis[Año])))
RETURN
IF(_MaxAnual = 12, _AcumRAnal, IF( _MaxMes <= _Messelect, _AcumRAnal ))
```

### RProgreAA

```dax
RProgreAA = 
VAR _MaxMes= MAX(Calendario1[mes])
VAR _Messelect= SELECTEDVALUE(AnaliticaHis[Mes])
VAR _MaxAnual= MAX(Meses[Mes])
VAR _AcumRAnal= CALCULATE(CALCULATE(CALCULATE(SUM(AnaliticaHis[Importe]),DATEADD(Calendario1[fecha],-1,YEAR)) ,FILTER(ALLSELECTED(Calendario1),Calendario1[mes]<=_MaxMes)),FILTER(ALL(Calendario1),Calendario1[Año]=SUM(AnaliticaHis[Año])))
RETURN
IF(_MaxAnual = 12, _AcumRAnal, IF( _MaxMes <= _Messelect, _AcumRAnal ))
```

### Hora AA

```dax
Hora AA = CALCULATE(SUM(Recursos_humanos[Horas Trabajadas]),DATEADD(Calendario1[fecha],-1,YEAR))
```

### Hora MA

```dax
Hora MA = CALCULATE(SUM(Recursos_humanos[Horas Trabajadas]),DATEADD(Calendario1[fecha],-1,MONTH))
```

### Dia Traba MA

```dax
Dia Traba MA = CALCULATE(COUNT(Recursos_humanos[dia]),DATEADD(Calendario1[fecha],-1,MONTH))
```

### Dia Traba AA

```dax
Dia Traba AA = CALCULATE(COUNT(Recursos_humanos[dia]),DATEADD(Calendario1[fecha],-1,YEAR))
```

### %Menu Total(M)

```dax
%Menu Total(M) = DIVIDE(SUM(productividad[€ Menu]),SUM(productividad[Venta Neta]))
```

### €Menu Uni

```dax
€Menu Uni = DIVIDE(SUM(productividad[€ Menu]),SUM(productividad[Nº Menus]))
```

### Menu Dia

```dax
Menu Dia = DIVIDE(SUM(productividad[Nº Menus]),SUM(productividad[contar dias]))
```

### % Tarjeta (M)

```dax
% Tarjeta (M) = DIVIDE(SUM(productividad[V Tarjeta]),SUM(productividad[Venta Neta]))
```

### VMD Tot

```dax
VMD Tot = 
VAR _VMDT =SUM(productividad[Venta Neta])
RETURN
_VMDT
```

### Dif VAA

```dax
Dif VAA = ([VMD Tot]- [VAA])
```

### VAA

```dax
VAA = 
VAR _VAA =CALCULATE(SUM(productividad[Venta Neta]),DATEADD(Calendario1[fecha],-1,YEAR))
RETURN
_VAA
```

### % Dif VAA

```dax
% Dif VAA = ([VMD Tot]- [VAA])/([VMD Tot])
```

### VAA2

```dax
VAA2 = 
VAR _VAA2 =CALCULATE(SUM(productividad[Venta Neta]),DATEADD(Calendario1[fecha],-2,YEAR))
RETURN
_VAA2
```

### VAA3

```dax
VAA3 = 
VAR _VAA3 =CALCULATE(SUM(productividad[Venta Neta]),DATEADD(Calendario1[fecha],-3,YEAR))
RETURN
_VAA3
```

### Tickets (Art)

```dax
Tickets (Art) = DISTINCTCOUNT(Dispositorio[NFacturas])
```

### FRC

```dax
FRC = DIVIDE(SUM(Dispositorio[Cantidad]),SUM(productividad[tickets]))
```

### V al Dia

```dax
V al Dia = DIVIDE(SUM(Dispositorio[Ventas Netas]),SUM(productividad[contar dias]))
```

### Menu AA

```dax
Menu AA = CALCULATE(SUM(productividad[Nº Menus]),DATEADD(Calendario1[fecha],-1,YEAR))
```

### Menu Dia AA

```dax
Menu Dia AA = DIVIDE(CALCULATE(SUM(productividad[Nº Menus]),DATEADD(Calendario1[fecha],-1,YEAR)),CALCULATE(SUM(productividad[contar dias]),DATEADD(Calendario1[fecha],-1,YEAR)))

```

### HORAAA2

```dax
HORAAA2 = 
VAR _HORAAA2 =CALCULATE(SUM(productividad[horas]),DATEADD(Calendario1[fecha],-2,YEAR))
RETURN
_HORAAA2
```

### ProdTIC AA (M)

```dax
ProdTIC AA (M) = DIVIDE(SUM(productividad[TD AA]),SUM(productividad[H AA]))
```

### Prom T min (M)

```dax
Prom T min (M) = CALCULATE(
    AVERAGE(productividad[Tmin]),
    productividad[Tmin] <> 0
)
```

### T al Dia

```dax
T al Dia = DIVIDE(DISTINCTCOUNT(Dispositorio[NFacturas]),SUM(productividad[contar dias]))
```


## Tabla de medidas: `Med Articulos (T)`

### Dif Art MA

```dax
Dif Art MA = DIVIDE(SUM(Dispositorio[Cantidad])-(CALCULATE(SUM(Dispositorio[Cantidad]),DATEADD(Calendario1[fecha],-1,MONTH))),CALCULATE(SUM(Dispositorio[Cantidad]),DATEADD(Calendario1[fecha],-1,MONTH)),0)
```

### Dif Prom Art AA

```dax
Dif Prom Art AA = CALCULATE(SUM(Dispositorio[Cantidad]),ALL(Calendario1[Año]))
```

### Art al Dia

```dax
Art al Dia = DIVIDE(SUM(Dispositorio[Ventas Netas]),SUM(productividad[contar dias]))
```

### V al Dia AA

```dax
V al Dia AA = DIVIDE(CALCULATE(SUM(Dispositorio[Ventas Netas]),DATEADD(Calendario1[fecha],-1,YEAR)),CALCULATE(SUM(productividad[contar dias]),DATEADD(Calendario1[fecha],-1,YEAR)))
```

### V al Dia MA

```dax
V al Dia MA = DIVIDE(CALCULATE(SUM(Dispositorio[Ventas Netas]),DATEADD(Calendario1[fecha],-1,MONTH)),CALCULATE(SUM(productividad[contar dias]),DATEADD(Calendario1[fecha],-1,MONTH)))
```

### Cad al Dia AA

```dax
Cad al Dia AA = DIVIDE(CALCULATE(SUM(Dispositorio[Ventas Netas]),DATEADD(Calendario1[fecha],-1,YEAR)),CALCULATE(SUM(productividad[contar dias]),DATEADD(Calendario1[fecha],-1,YEAR)))
```

### Cda Articulos AA

```dax
Cda Articulos AA = CALCULATE(SUM(Dispositorio[Ventas Netas]),DATEADD(Calendario1[fecha],-1,YEAR))
```

### V Articulos AA

```dax
V Articulos AA = CALCULATE(SUM(Dispositorio[Ventas Netas]),DATEADD(Calendario1[fecha],-1,YEAR))
```

### T alDia AA

```dax
T alDia AA = DIVIDE(CALCULATE(DISTINCTCOUNT(Dispositorio[NFacturas])),DATEADD(Calendario1[fecha],-1,YEAR),CALCULATE(SUM(productividad[contar dias]),DATEADD(Calendario1[fecha],-1,YEAR)))
```


## Tabla de medidas: `ANALITICA (T)`

### Analitico

```dax
Analitico = CALCULATE(SUM(AnaliticaHis[Importe]),DATEADD(Calendario1[fecha],0,YEAR))
```

### Analitico%

```dax
Analitico% = DIVIDE(CALCULATE(SUM(AnaliticaHis[Importe]),DATEADD(Calendario1[fecha],0,YEAR)),CALCULATE(SUM(AnaliticaHis[Facturación]),DATEADD(Calendario1[fecha],0,YEAR)))
```

### Ranalitico AA

```dax
Ranalitico AA = CALCULATE(SUM(AnaliticaHis[Importe]),DATEADD(Calendario1[fecha],-1,YEAR))
```

### Ranalitico% AA

```dax
Ranalitico% AA = DIVIDE(CALCULATE(SUM(AnaliticaHis[Importe]),DATEADD(Calendario1[fecha],-1,YEAR)),CALCULATE(SUM(AnaliticaHis[Facturación]),DATEADD(Calendario1[fecha],-1,YEAR)))
```

### Presupuesto

```dax
Presupuesto = CALCULATE(SUM(Presupuestos[Importe]),DATEADD(Calendario1[fecha],0,YEAR))
```

### Presupuesto%

```dax
Presupuesto% = DIVIDE(CALCULATE(SUM(Presupuestos[Importe]),DATEADD(Calendario1[fecha],0,YEAR)),CALCULATE(SUM(Presupuestos[Facturación]),DATEADD(Calendario1[fecha],0,YEAR)))
```
