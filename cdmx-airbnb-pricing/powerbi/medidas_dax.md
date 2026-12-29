# Guía de Implementación Power BI + Catálogo DAX (en USD)

> **Nota:** El proyecto completo y listo para abrir en Power BI Desktop vive en `powerbi/airbnb_pricing.pbip` (incluye el modelo semántico TMDL, dimensiones puente, parámetros What-If y la carpeta `06. Visuales HTML` con las 15 medidas dinámicas de `HTML Content Secured` en `airbnb_pricing.SemanticModel/definition/tables/_Medidas.tmdl`). Este archivo sirve como referencia rápida del catálogo analítico base.

Guía práctica para conectar los 4 archivos `.parquet` sincronizados en `E:\My Drive\Airbnb_Pricing\data\curated\`, aplicar el tema editorial y construir las 2 vistas ejecutivas sobre el lienzo diseñado en Figma.

---

## 1. Configuración inicial en Power BI Desktop

1. **Importar los 4 archivos Parquet** (`Inicio → Obtener datos → Más → Parquet`):
   * `E:\My Drive\Airbnb_Pricing\data\curated\listings_pricing.parquet`
   * `E:\My Drive\Airbnb_Pricing\data\curated\calendario_mensual.parquet`
   * `E:\My Drive\Airbnb_Pricing\data\curated\demanda_mensual.parquet`
   * `E:\My Drive\Airbnb_Pricing\data\curated\fricciones_resenas.parquet`
2. **Importar el tema visual:** `Ver → Temas → Buscar temas` y selecciona `powerbi/theme_cdmx_pricing.json`.
3. **Tamaño de página:** En ambas vistas configura `Configuración del lienzo → Personalizado → 1440 × 810 px` (proporción 16:9).
4. **Fondo desde Figma:** Exporta en Figma los frames `Canvas BI — Vista 1` y `Canvas BI — Vista 2` como **SVG** (o **PNG 2×**), y cárgalos en `Fondo del lienzo → Examinar` con **Ajuste de imagen: Ajustar** y **Transparencia: 0 %**.
   *(El `Theme.json` ya trae fondo transparente en los visuales para que floten limpiamente dentro de las tarjetas del lienzo).*

---

## 2. Tablas puente rápidas (para filtros compartidos entre las 4 tablas)

En `Modelado → Nueva tabla`, crea estas dos dimensiones ligeras para que los slicers de **Alcaldía** y **Tipo de Alojamiento** filtren simultáneamente las 4 tablas Parquet:

```dax
dim_alcaldia =
DISTINCT(
    UNION(
        SELECTCOLUMNS(listings_pricing, "Alcaldia", listings_pricing[neighbourhood_cleansed]),
        SELECTCOLUMNS(calendario_mensual, "Alcaldia", calendario_mensual[neighbourhood_cleansed]),
        SELECTCOLUMNS(demanda_mensual, "Alcaldia", demanda_mensual[neighbourhood_cleansed]),
        SELECTCOLUMNS(fricciones_resenas, "Alcaldia", fricciones_resenas[neighbourhood_cleansed])
    )
)
```

```dax
dim_room_type =
DISTINCT(
    SELECTCOLUMNS(listings_pricing, "Room Type", listings_pricing[room_type])
)
```

**Relaciones (`1 → *`, dirección única):**
* `dim_alcaldia[Alcaldia]` → `neighbourhood_cleansed` en las 4 tablas Parquet.
* `dim_room_type[Room Type]` → `room_type` en las 4 tablas Parquet.

---

## 3. Parámetros What-If (Simulador interactivo de Pricing)

En `Modelado → Parámetro nuevo → Intervalo numérico`, crea dos parámetros sencillos:
1. **`Param Cierre Brecha`**: Mín `0`, Máx `1`, Incremento `0.10`, Predeterminado `0.50` *(formato Porcentaje `0 %`)*.
2. **`Param Ajuste Ocupacion`**: Mín `-0.25`, Máx `0`, Incremento `0.05`, Predeterminado `0.00` *(formato Porcentaje `0 %`; permite probar qué pasa si al subir tarifa cae la ocupación −5 %, −10 %, etc.)*.

---

## 4. Medidas DAX (Conversión a USD integrada)

Crea una tabla vacía llamada `_Medidas` (`Inicio → Especificar datos`) y organiza estas medidas dentro:

### 4.1 Tipo de cambio de referencia
```dax
Tipo Cambio MXN_USD = 17.26
-- Referencia oficial: Banxico FIX promedio septiembre 2026 (mes del corte 2026-09-23)
```

### 4.2 KPIs Principales — Vista 1 (Pricing y Mix)
```dax
Anuncios Activos =
COUNTROWS(listings_pricing)
```

```dax
Anuncios Con Demanda =
CALCULATE(
    COUNTROWS(listings_pricing),
    listings_pricing[has_demand_l365d] = 1
)
```

```dax
Tarifa Mediana USD =
DIVIDE(
    MEDIAN(listings_pricing[price_mxn]),
    [Tipo Cambio MXN_USD]
)
-- Formato: $#,##0
```

```dax
Tarifa Promedio USD =
DIVIDE(
    AVERAGE(listings_pricing[price_mxn]),
    [Tipo Cambio MXN_USD]
)
-- Formato: $#,##0
```

```dax
Sesgo Promedio vs Mediana % =
DIVIDE(
    [Tarifa Promedio USD] - [Tarifa Mediana USD],
    [Tarifa Mediana USD]
)
-- Formato: +0.0%;-0.0%;0.0%
```

```dax
Precio x Huesped Mediano USD =
DIVIDE(
    MEDIAN(listings_pricing[price_per_guest_mxn]),
    [Tipo Cambio MXN_USD]
)
-- Formato: $#,##0
```

```dax
Ocupacion Promedio % =
AVERAGE(listings_pricing[occupancy_rate])
-- Formato: 0.0%
```

```dax
Ocupacion Mediana % =
MEDIAN(listings_pricing[occupancy_rate])
-- Formato: 0.0%
```

```dax
RevPAN Mediano USD =
DIVIDE(
    MEDIAN(listings_pricing[revpan_mxn]),
    [Tipo Cambio MXN_USD]
)
-- Formato: $#,##0.0
```

```dax
Ingreso Anual Est USD =
DIVIDE(
    SUM(listings_pricing[est_revenue_l365d_mxn]),
    [Tipo Cambio MXN_USD]
)
-- Formato: $#,##0,,"M"  (o $#,##0.0,,"M")
```

### 4.3 Participaciones (Pareto Oferta vs. Ingreso) y Simulador de Tarifa
```dax
% Oferta =
DIVIDE(
    [Anuncios Activos],
    CALCULATE([Anuncios Activos], ALLSELECTED(dim_alcaldia), ALLSELECTED(listings_pricing[segmento_pricing]))
)
-- Formato: 0.0%
```

```dax
% Ingreso =
DIVIDE(
    [Ingreso Anual Est USD],
    CALCULATE([Ingreso Anual Est USD], ALLSELECTED(dim_alcaldia), ALLSELECTED(listings_pricing[segmento_pricing]))
)
-- Formato: 0.0%
```

```dax
Potencial Gradual Base USD =
DIVIDE(
    SUM(listings_pricing[potencial_ingreso_mxn]),
    [Tipo Cambio MXN_USD]
)
-- Escenario base 50% cierre de brecha = $14.1M USD
```

```dax
Potencial Simulado USD =
VAR FactorBrecha = SELECTEDVALUE('Param Cierre Brecha'[Param Cierre Brecha], 0.50)
VAR FactorOcc = 1 + SELECTEDVALUE('Param Ajuste Ocupacion'[Param Ajuste Ocupacion], 0.00)
VAR PotencialMXN =
    SUMX(
        FILTER(
            listings_pricing,
            listings_pricing[segmento_pricing] = "1. Margen para subir tarifa"
        ),
        VAR BrechaPrecio = MAX(0, listings_pricing[mediana_zona_mxn] - listings_pricing[price_mxn])
        VAR PrecioNuevo = listings_pricing[price_mxn] + (BrechaPrecio * FactorBrecha)
        VAR NochesNuevas = listings_pricing[est_occ_nights_l365d] * FactorOcc
        VAR IngresoActual = listings_pricing[price_mxn] * listings_pricing[est_occ_nights_l365d]
        VAR IngresoNuevo = PrecioNuevo * NochesNuevas
        RETURN IngresoNuevo - IngresoActual
    )
RETURN
DIVIDE(PotencialMXN, [Tipo Cambio MXN_USD])
-- Formato: +$#,##0.0,,"M";-$#,##0.0,,"M"
```

```dax
% Upside Sobre Ingreso =
DIVIDE([Potencial Simulado USD], [Ingreso Anual Est USD])
-- Formato: +0.0%;-0.0%;0.0%
```

### 4.4 Estacionalidad Real y Fricciones — Vista 2
```dax
Resenas Mensuales (Meses Completos) =
-- Excluye 2024-09 y 2026-09 (meses parciales por fecha de corte 25-sep-2026) respetando el eje mensual
CALCULATE(
    SUM(demanda_mensual[resenas]),
    KEEPFILTERS(demanda_mensual[year_month] >= "2024-10"),
    KEEPFILTERS(demanda_mensual[year_month] <= "2026-08")
)
-- Formato: #,##0
```

```dax
% Resenas Ingles =
CALCULATE(
    DIVIDE(
        SUM(demanda_mensual[resenas_en]),
        SUM(demanda_mensual[resenas])
    ),
    KEEPFILTERS(demanda_mensual[year_month] >= "2024-10"),
    KEEPFILTERS(demanda_mensual[year_month] <= "2026-08")
)
-- Formato: 0.0%
```

```dax
% Resenas Ingles L12M =
CALCULATE(
    DIVIDE(
        SUM(demanda_mensual[resenas_en]),
        SUM(demanda_mensual[resenas])
    ),
    KEEPFILTERS(demanda_mensual[year_month] >= "2025-09"),
    KEEPFILTERS(demanda_mensual[year_month] <= "2026-08")
)
-- Formato: 0.0%
```

```dax
Resenas L12M Fricciones =
-- Evita cuadruplicar el denominador al agregar los 4 temas de la tabla larga
SUMX(
    SUMMARIZE(
        fricciones_resenas,
        fricciones_resenas[neighbourhood_cleansed],
        fricciones_resenas[room_type],
        fricciones_resenas[segmento_pricing],
        "_resenas", MAX(fricciones_resenas[resenas_l12m])
    ),
    [_resenas]
)
```

```dax
Tasa Friccion % =
DIVIDE(
    SUM(fricciones_resenas[menciones]),
    [Resenas L12M Fricciones]
)
-- Formato: 0.00%
```

### 4.5 Presión de Disponibilidad Futura (Calendario — 11.1M filas)
```dax
Tasa Bloqueo Futuro % =
DIVIDE(
    SUM(calendario_mensual[dias_no_disponibles]),
    SUM(calendario_mensual[dias_totales])
)
-- Formato: 0.0%
```

```dax
Bloqueo Fin de Semana % =
CALCULATE(
    [Tasa Bloqueo Futuro %],
    calendario_mensual[es_fin_semana] = 1
)
```

```dax
Bloqueo Entre Semana % =
CALCULATE(
    [Tasa Bloqueo Futuro %],
    calendario_mensual[es_fin_semana] = 0
)
```

### 4.6 Formato condicional semántico (sincronizado con Figma)
Úsalo en `Barras / Puntos → Color → fx → Valor de campo`:

```dax
Color Segmento Pricing =
SWITCH(
    SELECTEDVALUE(listings_pricing[segmento_pricing]),
    "1. Margen para subir tarifa", "#0F766E",
    "2. Buen desempeño",           "#1E3A5F",
    "3. Revisar tarifa / valor",   "#DC4C5E",
    "4. Baja tracción",            "#D97706",
    "5. Sin demanda reciente",     "#94A3B8",
    "#64748B"
)
```

---

## 5. Mapa rápido de visuales sobre el lienzo de Figma

| Vista | Contenedor | Visual en Power BI | Campos clave |
| :--- | :--- | :--- | :--- |
| **Vista 1** | 4 KPIs superiores | Tarjeta nueva (*Card (new)*) | `[Tarifa Mediana USD]`, `[RevPAN Mediano USD]`, `[Ingreso Anual Est USD]`, `[Potencial Simulado USD]` + subtítulo con comparativo |
| **Vista 1** | Panel central izq. | Dispersión o Barras horizontales por segmento | Eje X: `[Tarifa Mediana USD]` · Eje Y: `[Ocupacion Mediana %]` · Tamaño: `[Ingreso Anual Est USD]` · Leyenda/Color: `[Color Segmento Pricing]` |
| **Vista 1** | Panel central der. | Tabla visual con barras de datos o Barras agrupadas (Top 8 Alcaldías) | `dim_alcaldia[Alcaldia]` · `[% Oferta]` · `[% Ingreso]` · `[Ocupacion Promedio %]` · `[RevPAN Mediano USD]` |
| **Vista 1** | Panel inferior izq. | Matriz con formato condicional de color (Heatmap) | Filas: `rango_capacidad` · Columnas: `rango_noches_min` · Valor: `[RevPAN Mediano USD]` |
| **Vista 1** | Panel inferior der. | Barras horizontales | Eje Y: `perfil_anfitrion` · Valor: `[RevPAN Mediano USD]` (etiqueta secundaria: `[Ocupacion Promedio %]`) |
| **Vista 2** | Panel superior completo | Gráfico de columnas y líneas | Eje X: `demanda_mensual[year_month]` · Columnas: `[Resenas Mensuales (Meses Completos)]` · Línea: `[% Resenas Ingles]` |
| **Vista 2** | Panel inferior izq. | Matriz o Barras agrupadas | Filas: `segmento_pricing` (excluir `5. Sin demanda`) · Columnas: `tema_friccion` · Valor: `[Tasa Friccion %]` |
| **Vista 2** | Panel inferior der. | Gráfico de líneas | Eje X: `calendario_mensual[year_month]` · Leyenda: `tipo_dia` · Valor: `[Tasa Bloqueo Futuro %]` |
