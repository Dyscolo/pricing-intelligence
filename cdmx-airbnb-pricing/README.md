# CDMX Pricing Intelligence — Mercado de Renta Corta

Producto analítico y tablero ejecutivo sobre el mercado de alojamiento temporal en la **Ciudad de México (CDMX)** con datos abiertos de [Inside Airbnb](https://insideairbnb.com/get-the-data/) (corte **septiembre 2026**).

El proyecto combina procesamiento a escala en **PySpark** (**28,074** propiedades limpias, **11.1M** de registros diarios de calendario y **1.79M** de reseñas históricas), modelado semántico en **Power BI (PBIP / TMDL / PBIR)**, sistema de diseño editorial en **Figma** y visuales dinámicos en **`HTML Content Secured` (DAX + SVG)**.

> **Vista previa del tablero (Power BI Desktop):**
> Agrega tus capturas finales en `assets/` (`vista1_pricing.png` y `vista2_demanda.png`) y descomenta las líneas siguientes al subir a GitHub:
> <!-- ![Vista 1 — Pricing y Mix](assets/vista1_pricing.png) -->
> <!-- ![Vista 2 — Demanda y Experiencia](assets/vista2_demanda.png) -->

---

## Hallazgos clave (cifras en USD)

Todas las cifras monetarias se expresan en **dólares estadounidenses (USD)** convirtiendo MXN en DAX al tipo de cambio de referencia **Banxico FIX promedio de septiembre 2026 (`17.26 MXN/USD`)**.

| Indicador | Resultado CDMX | Lectura comercial |
| :--- | :---: | :--- |
| **Anuncios activos limpios** | `28,074` | `22,355` con demanda observada (`79.6%`); `5,719` (`20.4%`) sin demanda reciente |
| **Tarifa Mediana (ADR)** | **$87 USD** | Promedio **$112 USD** (**+29.4%** sesgo por inventario premium; por eso se usa mediana) |
| **RevPAN Mediano / Ocupación** | **$13.0 USD** / `24.6%` | Combina tarifa y ocupación en un solo indicador por noche disponible |
| **Ingreso anual estimado** | **$263.0M USD** | **77.0%** concentrado en **Cuauhtémoc** (`58.4%`) y **Miguel Hidalgo** (`18.6%`) |
| **Oportunidad gradual de tarifa** | **+$14.1M USD** (`+5.4%`) | `6,215` anuncios (`22.1%`) con **52.6% ocupación** cobrando **$63 USD** (cerrando 50% de la brecha local) |
| **Estacionalidad real (L12M)** | `488.8k` reseñas | Mes pico **Ago 2026** (`52,150` reseñas, **+60% YoY**); inglés sube a **33%–35%** en Ene–Feb |
| **Fricción operativa (L12M)** | **Limpieza & Ruido** | **19×** más menciones que quejas de precio (`0.05%–0.10%`); Baja tracción tiene **+74%** más quejas de limpieza que Líderes |

### 4 decisiones accionables que destapan los datos

1. **Ajuste gradual antes que descuentos masivos:** el segmento *Margen para subir tarifa* (`22.1%` de la oferta) opera a `52.6%` de ocupación cobrando `$63 USD` frente a `$125 USD` del segmento líder. El tablero incluye un **simulador What-If** para evaluar el cierre de brecha (`0%–100%`) sensibilizando posibles caídas de ocupación (`0%` a `-25%`).
2. **Nicho desatendido fuera del corredor Roma–Condesa–Polanco:** **Venustiano Carranza** (`33.8%` occ., `$16.7 USD` RevPAN) e **Iztacalco** (`31.9%` occ., `$16.8 USD` RevPAN) lideran la ocupación de la ciudad y casi igualan el RevPAN de Miguel Hidalgo (`$17.2 USD`) con apenas `5.7%` de la oferta combinada.
3. **La fricción de noches mínimas destruye RevPAN:** pasar el mínimo de `1–2` noches a `3–6` noches recorta el RevPAN entre **−47% y −64%** en todas las capacidades (`7+ huéspedes`: `$44.3` → `$16.3 USD`).
4. **La baja tracción es operativa, no de precio:** en reseñas L12M, los anuncios de *Baja tracción* acumulan `1.62%` de quejas de limpieza (vs. `0.93%` en *Buen desempeño*), mientras el precio apenas representa `0.05%–0.10%`. En zonas céntricas como Cuauhtémoc, el **ruido** se dispara a `1.45%–1.69%` y la demanda en inglés alcanza **47.3%** en temporada alta.

---

## Arquitectura del proyecto

```text
Inside Airbnb (CDMX)
  ├── listings.csv.gz   (30,468 anuncios)     ─┐
  ├── calendar.csv.gz   (11.1M días futuros)  ─┼─► PySpark (VS Code + Colab) ─► 4 Parquet (Google Drive)
  └── reviews.csv.gz    (1.79M reseñas)       ─┘                                      │
                                                                                      ▼
                                                   Figma (Tokens + Canvas SVG) ─► Power BI (PBIP / TMDL / PBIR)
                                                                                  └── HTML Content Secured (DAX + SVG)
```

### Estructura del repositorio

```text
cdmx-airbnb-pricing/
├── notebooks/
│   ├── 01_pricing_y_calendario_cdmx.ipynb   # Limpieza, pricing, mix y calendario futuro (PySpark)
│   └── 02_demanda_y_resenas_cdmx.ipynb      # Estacionalidad (meses completos) y fricciones en reseñas
├── powerbi/
│   ├── airbnb_pricing.pbip                  # Proyecto Power BI completo (PBIR + TMDL)
│   ├── airbnb_pricing.SemanticModel/        # Tablas Parquet, dimensiones puente, What-If y _Medidas.tmdl
│   ├── airbnb_pricing.Report/               # Páginas, tema JSON, fondos SVG y visuales HTML Content Secured
│   ├── theme_cdmx_pricing.json              # Tema editorial ligero reutilizable
│   ├── modelo_semantico_cdmx.tmdl           # Script TMDL base del modelo semántico
│   └── medidas_dax.md                       # Documentación de medidas DAX en USD
├── docs/
│   └── metricas_y_tablas.md                 # Diccionario de métricas y tablas Parquet
├── assets/
│   ├── canvas_vista1_pricing.svg            # Lienzo 1440×810 exportado desde Figma (Vista 1)
│   ├── canvas_vista2_demanda.svg            # Lienzo 1440×810 exportado desde Figma (Vista 2)
│   └── preview_dashboard_cdmx.html          # Prototipo interactivo HTML de referencia
├── requirements.txt
└── README.md
```

---

## Decisiones metodológicas clave

* **Ocupación e ingreso estimado:** Inside Airbnb estima noches ocupadas de los últimos 365 días a partir del volumen de reseñas con un tope de **255 noches/año (~70%)**. Todas las cifras de ingreso y RevPAN son estimaciones direccionales.
* **Limpieza y control de sesgo:** se excluyen tarifas `< 150 MXN` y superiores al **percentil 99 (`P99`) de cada `room_type`** para quitar errores de captura sin borrar inventario de lujo legítimo.
* **Referencia local:** cada propiedad se compara contra la mediana de su `(alcaldía, room_type)` sobre anuncios con demanda observada (si el grupo tiene `< 20` anuncios, se usa la mediana de CDMX para ese `room_type`).
* **Meses completos en demanda:** la serie histórica de reseñas se acota de **octubre 2024 a agosto 2026** excluyendo `2024-09` y `2026-09` por ser meses parciales respecto a la fecha de corte (`25-sep-2026`).
* **Hallazgo de calidad en calendario (`calendar.csv.gz`):** en el corte de septiembre 2026 Inside Airbnb no incluyó tarifas diarias variables en el archivo de calendario, por lo que el módulo de calendario se enfocó en **presión de disponibilidad futura** (`Vie–Sáb` vs. `Dom–Jue`, mostrando **+24.9 pp** de mayor bloqueo en fin de semana al inicio del horizonte).
* **Visualización certificada en Power BI:** los paneles editoriales usan el visual certificado **`HTML Content Secured`** con HTML/SVG generado 100% en DAX (sin recursos externos ni scripts), manteniendo filtros nativos, parámetros What-If y compatibilidad con exportación.

---

## Cómo reproducirlo

1. **Procesamiento (PySpark):** abre los notebooks en VS Code con el Kernel de Google Colab (o en Colab) y ejecuta `01_pricing_y_calendario_cdmx.ipynb` seguido de `02_demanda_y_resenas_cdmx.ipynb`. Los 4 `.parquet` se guardan en `data/curated/`.
2. **Tablero (Power BI Desktop):** abre `powerbi/airbnb_pricing.pbip`, actualiza la ruta de origen de los 4 Parquet si los guardaste en otra carpeta local y recarga el modelo.
