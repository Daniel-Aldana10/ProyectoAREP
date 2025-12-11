# Incidentes ML Bogotá

## Visión General del Proyecto

Este repositorio contiene un **Notebook Jupyter** (`incidentes-ml.ipynb`) que muestra un flujo de trabajo completo de aprendizaje automático para analizar y predecir incidentes en Bogotá, Colombia. El notebook cubre la ingestión de datos, limpieza, análisis exploratorio (EDA), clustering no supervisado y un modelo supervisado de regresión logística para predecir incidentes críticos.

---

## Tabla de Contenidos
- [Fuente de Datos](#fuente-de-datos)
- [Preparación de Datos y Ingeniería de Características](#preparación-de-datos-y-ingeniería-de-características)
- [Análisis Exploratorio de Datos (EDA)](#análisis-exploratorio-de-datos-eda)
- [Clustering K‑Means](#clustering-k‑means)
- [Modelado Predictivo](#modelado-predictivo)
- [Resultados y Conclusiones](#resultados-y-conclusiones)
- [Dependencias](#dependencias)
- [Uso](#uso)
- [Licencia](#licencia)

---

## Fuente de Datos

- **Ubicación:** bucket de Amazon S3 `incidentes-ml`
- **Prefijo:** `combined/final_dataset/`
- **Formato:** archivos Parquet
- **Alternativa:** Si el acceso a S3 falla, se genera un DataFrame sintético para que el notebook pueda ejecutarse localmente.

---

## Preparación de Datos y Ingeniería de Características

1. **Separación de Columnas** – El conjunto de datos original almacena varios campos en una única columna separada por punto y coma. La función auxiliar `split_combined_columns` expande esta columna en columnas individuales.
2. **Renombrado** – Las columnas se renombran a nombres descriptivos: `NUMERO_INCIDENTE`, `FECHA_INICIO`, `CODIGO_LOCALIDAD`, `LOCALIDAD`, `EDAD`, `UNIDAD_EDAD`, `GENERO`, `TIPO_INCIDENTE`, `PRIORIDAD` y `FECHA_RECEPCION`.
3. **Características Temporales** – A partir de `FECHA_INICIO` se derivan: `ANIO`, `MES`, `DIA`, `HORA`, `DIA_SEMANA`.
4. **Filtro Geográfico** – El análisis se limita a incidentes que ocurrieron en **Bogotá**.
5. **Características Ingenierizadas Adicionales** (usadas en el modelo mejorado):
   - `HORA_CAT` – Categorías de hora agrupadas.
   - `ES_FINDE` – Indicador booleano de si el incidente ocurrió en fin de semana.
   - `HORA_PICO` – Indicador de horas pico (8‑10 AM, 5‑7 PM).
   - `ES_MADRUGADA` – Indicador de incidentes en madrugada (0‑6 AM).

---

## Análisis Exploratorio de Datos (EDA)

El notebook visualiza:
- Los 10 tipos de incidentes más frecuentes.
- Distribución de incidentes por localidad.
- Tipo de incidente más común por localidad.
- Patrones temporales (año, mes, día de la semana, hora del día).
- Tendencias generales de incidentes en el período **01‑10‑2025** a **01‑11‑2025**.

---

## Clustering K‑Means

- **Objetivo:** Identificar agrupaciones naturales de incidentes.
- **Características:** `LOCALIDAD`, `TIPO_INCIDENTE`, `PRIORIDAD`, `HORA`, `DIA_SEMANA`, `GENERO` (codificadas con label‑encoding).
- **Método del Codo:** Se probaron `k = 2, 3, 4, 5`; el codo sugiere **k = 3**.
- **Características de los Clusters:**
  - **Cluster 0 (≈38 %):** Incidentes en la tarde (~18:00) principalmente en Kennedy, prioridad alta “HERIDO – HERIDOS ACCIDENTALES”.
  - **Cluster 1 (≈31 %):** Incidentes en la mañana (~09:00) principalmente en Suba, mismo tipo y prioridad.
  - **Cluster 2 (≈31 %):** Incidentes en la madrugada temprana (~08:00) principalmente en Kennedy, mismo tipo y prioridad.

---

## Modelado Predictivo

### Objetivo
Predecir si un incidente es **crítico** (`PRIORIDAD = 'Critica'`).

### Variable Objetivo
`ES_CRITICO` – variable binaria (1 si es crítico, 0 en caso contrario).

### Modelos
| Modelo | Características | Exactitud | Precisión | Recall | F1‑Score | ROC‑AUC |
|--------|-----------------|-----------|-----------|--------|----------|---------|
| **Regresión Logística Inicial** | `HORA`, `CLUSTER_KMEANS` | 45.3 % | 28.7 % | 61.0 % | 0.39 | – |
| **Regresión Logística Mejorada** | `HORA`, `DIA_SEMANA_COD`, `LOCALIDAD_COD`, `TIPO_INCIDENTE_COD`, `CLUSTER_KMEANS`, `HORA_CAT`, `ES_FINDE`, `HORA_PICO`, `ES_MADRUGADA` | 56.0 % | 32.1 % | 47.4 % | 0.38 | 0.535 |

### Importancia de Características (Modelo Mejorado – Top 5)
1. `HORA_PICO` – aumenta la probabilidad de incidente crítico.
2. `ES_MADRUGADA` – aumenta la probabilidad.
3. `HORA` – aumenta la probabilidad.
4. `ES_FINDE` – aumenta la probabilidad.
5. `HORA_CAT` – disminuye la probabilidad.

---

## Resultados y Conclusiones
- **Clustering** revela tres patrones temporales‑geográficos distintos, todos dominados por el mismo tipo de incidente de alta prioridad.
- **Modelado predictivo** muestra un desempeño modesto; la incorporación de características temporales y categóricas mejora la exactitud de ~45 % a ~56 % y alcanza un ROC‑AUC de 0.535.
- El modelo puede exportarse con `joblib` y usarse mediante la función auxiliar `predict_critical_incident` para inferencias en tiempo real.

---

## Dependencias
```text
boto3
pandas
numpy
scikit-learn
matplotlib
seaborn
joblib
```

---

## Uso
1. Abra `incidentes-ml.ipynb` en Jupyter.
2. Asegúrese de tener acceso al bucket S3 o use la alternativa sintética.
3. Ejecute todas las celdas secuencialmente para reproducir el análisis, clustering y entrenamiento del modelo.
4. Para predecir nuevos incidentes, utilice la función `predict_critical_incident` después de cargar el modelo y el escalador guardados.

---

## Licencia
Este proyecto se proporciona con fines educativos. Siéntase libre de adaptarlo y ampliarlo para sus propios análisis.
