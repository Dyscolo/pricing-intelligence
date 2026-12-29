# Métricas y Tablas Parquet para Power BI

Todas las tablas se exportan como archivos `.parquet` individuales en `E:\My Drive\Airbnb_Pricing\data\curated\`.

---

## Tablas finales

| Archivo Parquet | Granularidad | Uso en Power BI |
| :--- | :--- | :--- |
| `listings_pricing.parquet` | 1 fila por `listing_id` (`28,074` filas) | Tabla principal: KPIs de tarifa, ocupación, RevPAN, cuadrantes de precio, mix por alcaldía/operador y capacidad × noches mínimas. |
| `calendario_mensual.parquet` | `year_month` × `alcaldia` × `room_type` × `tipo_dia` | Presión de disponibilidad futura entre semana (dom–jue) vs. fin de semana (vie–sáb) agregada desde 11.1M registros diarios. |
| `demanda_mensual.parquet` | `year_month` × `alcaldia` × `room_type` | Curva real de demanda histórica (meses completos oct-2024 a ago-2026) y mezcla de reseñas en inglés vs. español. |
| `fricciones_resenas.parquet` | `alcaldia` × `room_type` × `segmento_pricing` × `tema_friccion` | Tasa de mención de 4 temas de queja (*Precio/Valor, Limpieza, Ruido, Comunicación*) en los últimos 12 meses cruzados por segmento de precio. |

*(En el proyecto Power BI `powerbi/airbnb_pricing.pbip` ya están creadas las tablas puente `dim_alcaldia` y `dim_room_type`, los parámetros What-If y todas las medidas en USD + visuales HTML Content Secured en `_Medidas.tmdl`).*

---

## Definiciones principales

* **Moneda y tipo de cambio:** Todas las métricas monetarias se expresan en **USD** convirtiendo los precios originales en MXN con el tipo de cambio de referencia **Banxico FIX promedio de septiembre 2026 (`1 USD = 17.26 MXN`)**, conservando también las columnas originales en MXN.
* **Tarifa Mediana (ADR):** Mediana de `price_usd` por noche.
* **Ocupación Estimada (`occupancy_rate`):** `est_occ_nights_l365d / 365` (tope metodológico de 255 noches/año de Inside Airbnb).
* **RevPAN Estimado (`revpan_usd`):** `est_revenue_l365d_usd / 365`. Combina precio y ocupación en un solo indicador por noche disponible.
* **Precio por Huésped (`price_per_guest_usd`):** `price_usd / accommodates`.
* **Segmentos Precio vs. Ocupación (`segmento_pricing`):**
  * `1. Margen para subir tarifa`: tarifa menor a la mediana local y ocupación igual o mayor a la mediana local.
  * `2. Buen desempeño`: tarifa y ocupación iguales o mayores a la mediana local.
  * `3. Revisar tarifa / valor`: tarifa mayor o igual a la mediana local, pero ocupación menor.
  * `4. Baja tracción`: tarifa y ocupación por debajo de la mediana local.
  * `5. Sin demanda reciente`: anuncios con precio publicado pero 0 noches estimadas en el último año.
* **Potencial gradual (`potencial_ingreso_mxn`):** Calculado solo para el segmento `1. Margen para subir tarifa`, cerrando el 50 % de la brecha hacia la mediana de su zona (ajustable con un parámetro en Power BI).
