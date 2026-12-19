# Datathon — Modalidad Sencilla: Predicción de ventas del artículo 3960

Proyecto end-to-end en **Modalidad Sencilla** para el caso práctico de **Panadería Salvador**, centrado en la carga local, el análisis exploratorio (EDA), el entrenamiento y validación de un modelo predictivo para el **artículo `3960`** y su propuesta de puesta en producción.

---

## 1. Estructura del repositorio

```text
Datathon/
├── data/                        # Datos base locales (ignorado en Git)
│   ├── pedidos.csv
│   └── ventas_diarias.csv
├── dataExtra/                   # Fuentes complementarias locales (ignorado en Git)
│   ├── ArticulosPanaderia.csv
│   ├── Calendario.csv
│   └── CantidadPedida.csv
├── models/
│   └── modelo_3960.joblib       # Artefacto del modelo seleccionado para inferencia
├── notebooks/
│   ├── 01_carga_y_eda.ipynb     # Carga local, auditoría de calidad y visualizaciones
│   └── 02_modelo_3960.ipynb     # Features, corte temporal, comparativa y producción
├── outputs/                     # Salidas intermedias y gráficos (CSVs ignorados en Git)
│   ├── ventas_3960_eda.csv
│   ├── 01_serie_3960.png
│   ├── 02_estacionalidad_3960.png
│   └── 03_precio_vs_cantidad_3960.png
├── .env                         # Variables locales (ignorado en Git)
├── .gitignore
├── README.md
└── requirements.txt
```

---

## 2. Entorno e instalación

El proyecto se ha desarrollado y probado en **Python 3.12** (entorno `datathon`).

```bash
# 1. Crear y activar entorno (ejemplo con conda/miniconda)
conda create -n datathon python=3.12 -y
conda activate datathon

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Abrir VS Code o Jupyter en la raíz del proyecto
jupyter lab
```

---

## 3. Bloque 1 — Carga de datos y EDA (`01_carga_y_eda.ipynb`)

* **Fuente principal:** lectura en local de `data/ventas_diarias.csv` (1.000 filas, 10 columnas, rango `2021-05-02` a `2023-05-17`, 15 artículos únicos y 40 precios únicos) y apoyo de calendario desde `dataExtra/Calendario.csv` (con *fallback* a `Calendario.xlsx` si existiera).
* **Gestión de clima (*fallback* offline):** se contempla caché local (`data/clima_cache.csv`) y captura controlada de excepciones ante `meteostat` (en este entorno `datathon`, el cambio de API de `meteostat` provocó `ImportError`, por lo que el EDA se ejecutó en modo *offline/local* sin bloquear el flujo).
* **Auditoría de calidad:**
  * Conversión de `fechaVenta` a `datetime` sin valores inválidos (`NaT = 0`).
  * `0` duplicados exactos y `0` duplicados por clave `(articulo, fechaVenta)`.
  * Nulos concentrados en `festivo` (923/1.000 = 92,3 %), interpretados como días no festivos.
  * Cambio de precios a lo largo del tiempo verificado por artículo.
* **Hallazgos del artículo `3960`:**
  * 69 observaciones entre `2021-05-09` y `2023-05-16` (media `241.04`, mediana `240.0`, mínimo `117.0`, máximo `399.0`, IQR `90.00`, `0` *outliers* por regla `1.5 * IQR`).
  * 669 días sin fila en un calendario diario continuo (extracto disperso; **no se imputan ventas reales**).
  * Estacionalidad clara de fin de semana (sábados y domingos por encima de días laborables).
  * Decisión sobre variables: se excluye `importe` para evitar *data leakage* respecto a `cantidad`, y `precio` se trata con cautela (4 tramos sin caída lineal evidente).
* **Entregable del bloque:** `outputs/ventas_3960_eda.csv` y gráficos `01_serie_3960.png`, `02_estacionalidad_3960.png` y `03_precio_vs_cantidad_3960.png`.

---

## 4. Bloque 2 — Modelo predictivo para el artículo `3960` (`02_modelo_3960.ipynb`)

* **Variables de entrada:**
  * Calendario: `dia_semana_num`, `mes`, `es_finde_int`, `es_festivo_int`.
  * Precio de referencia: `precio`.
  * Retardos sobre secuencia observada: `lag_1`, `lag_2`, `lag_3`, `rolling_mean_3`.
* **Partición:** corte temporal (últimas 14 observaciones como `test`), evitando *split* aleatorio para respetar el orden cronológico.
* **Comparativa de modelos en `test`:**

| Modelo | MAE | RMSE | Observación |
| :--- | :---: | :---: | :--- |
| Baseline (`lag_1`) | 62.57 | 78.98 | Referencia mínima |
| SVR Pipeline (`StandardScaler` + `SVR`) | 62.68 | 73.10 | Reduce RMSE, no mejora MAE |
| **RandomForestRegressor** | **53.13** | **60.41** | **Seleccionado** (`-15.09 %` MAE y `-23.51 %` RMSE vs. baseline) |

* **Justificación:** `RandomForestRegressor` (`n_estimators=200`, `max_depth=5`, `random_state=42`) captura mejor las interacciones no lineales entre calendario, tramos de precio y retardos en un extracto corto, y se exporta en `models/modelo_3960.joblib`.

---

## 5. Bloque 3 — Puesta en producción e integración

* **Inferencia local verificada:** al final de `02_modelo_3960.ipynb` se carga `models/modelo_3960.joblib` y se ejecuta una predicción de ejemplo con el mismo esquema de columnas que en entrenamiento.
* **Operación en panadería:**
  * **Proceso diario programado (recomendado):** *job* previo al turno de horneado que lee las últimas ventas del artículo `3960`, calcula variables de calendario y *lags*, y genera la previsión del día.
  * **Servicio bajo demanda (opcional):** exponer el mismo `.joblib` tras un endpoint (p. ej., FastAPI) o registrarlo en un servidor MLflow local para consultas JSON.
* **Flujo de integración:** `TPV / ERP` → `tabla limpia` → `inferencia (modelo_3960.joblib)` → `tabla/CSV de predicciones` → `BI / sugerencia de producción`.
* **Limitaciones y siguientes pasos:** reentrenar con el histórico completo (no solo el extracto de 69 filas), incorporar caché meteorológica alineada por fecha y monitorizar `MAE`/`RMSE` frente a ventas reales.

---

## 6. Reproducibilidad y controles antes de entregar

* Guardar ambos notebooks (`01_carga_y_eda.ipynb` y `02_modelo_3960.ipynb`) con sus salidas ejecutadas.
* Verificar que `.gitignore` excluye `data/`, `dataExtra/`, `outputs/*.csv`, `mlruns/` y `.env`.
* Confirmar que no quedan credenciales de RDS (ni contraseñas en claro) en notebooks o scripts.