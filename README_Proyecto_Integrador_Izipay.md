# Proyecto Integrador: Detección de fraude en transacciones — IEEE-CIS | Izipay

Proyecto de analítica y aprendizaje automático orientado al análisis y detección de transacciones potencialmente fraudulentas, utilizando el conjunto de datos **IEEE-CIS Fraud Detection**. El trabajo integra análisis exploratorio, preparación de datos, modelado predictivo, evaluación económica e interpretabilidad.

## Objetivo

Desarrollar y comparar enfoques de detección de fraude que permitan identificar transacciones de mayor riesgo y analizar sus implicancias operativas y económicas para un contexto de adquirencia/pagos como Izipay.

## Contenido del repositorio

| Ruta / archivo | Descripción |
|---|---|
| `01_Preprocesamiento.ipynb` | Integración de transacciones e identidad, análisis exploratorio, revisión de calidad, tratamiento de variables faltantes y redundantes, separación de variables y generación de artefactos. |
| `02_Modelado.ipynb` | Optimización de hiperparámetros con Optuna, entrenamiento y comparación de XGBoost e Isolation Forest, ablación de señales, calibración de umbrales, evaluación predictiva y económica, bootstrap y persistencia de modelos. |
| `03_Interpretabilidad y análisis operativo.ipynb` | Interpretabilidad SHAP para una muestra reproducible de validación, evaluación de calibración mediante Brier Score y curvas de ganancias acumuladas y Lift. Consume los artefactos del Notebook 2; no vuelve a entrenar los modelos. |
| `04_Interpretabilidad SHAP complementaria.ipynb` | Análisis SHAP complementario: importancia agrupada por variable original, dirección de contribuciones, dependencia, familias de variables y explicaciones locales. No reentrena ni reemplaza la evaluación principal. |
| `Informe_Integrador_Izipay.docx` | Informe del proyecto integrador. |
| `00_Datasets/` | Ubicación local del ZIP original del conjunto IEEE-CIS. El dataset no se versiona en GitHub. |
| `artifacts_preprocesamiento/` | Datos procesados, metadatos, tablas y gráficos generados por el Notebook 1. |
| `artifacts_modelado/` | Modelos persistidos, predicciones, métricas, umbrales, tablas y gráficos de evaluación generados por los notebooks posteriores. |

## Flujo de ejecución

Ejecutar los notebooks en este orden:

1. **Notebook 1 — Preprocesamiento:** carga el dataset original, integra `train_transaction.csv` con `train_identity.csv` mediante `TransactionID`, realiza el análisis exploratorio y guarda los artefactos en `artifacts_preprocesamiento/`.
2. **Notebook 2 — Modelado:** lee los artefactos del Notebook 1, realiza la optimización y evaluación de los modelos, y guarda los modelos y resultados en `artifacts_modelado/`.
3. **Notebook 3 — Interpretabilidad y análisis operativo:** utiliza los modelos y resultados persistidos para SHAP, calibración, Brier Score, ganancias y Lift.
4. **Notebook 4 — SHAP complementario (opcional):** amplía el análisis de interpretabilidad. Puede ejecutarse después del Notebook 2 y utiliza los artefactos ya generados.

Los notebooks localizan automáticamente la raíz del proyecto y construyen las rutas con `pathlib`. Se recomienda abrir la carpeta raíz `PROYECTO_IZIPAY_VERSION_FINAL` en VS Code y ejecutar cada notebook desde el inicio.

## Datos

El proyecto utiliza los archivos originales del conjunto **IEEE-CIS Fraud Detection**:

- `train_transaction.csv`
- `train_identity.csv`

Coloca el archivo descargado `ieee-fraud-detection.zip` dentro de `00_Datasets/`, sin necesidad de descomprimirlo manualmente si se mantiene el flujo previsto en el Notebook 1.

**El dataset no está incluido en este repositorio de GitHub.** Debe obtenerse por separado desde la fuente correspondiente y utilizarse respetando sus condiciones de acceso y uso. No se deben subir el ZIP ni los CSV al repositorio.

## Entorno y dependencias

Entorno de trabajo utilizado: **Python 3.9.12**, VS Code y Jupyter Notebook.

Bibliotecas utilizadas en los notebooks:

- `numpy`
- `pandas`
- `scikit-learn`
- `xgboost`
- `optuna`
- `matplotlib`
- `seaborn`
- `joblib`
- `psutil`
- `ipython`

Instalación orientativa en el entorno de Python seleccionado para Jupyter:

```bash
python -m pip install numpy pandas scikit-learn xgboost optuna matplotlib seaborn joblib psutil ipython
```

Si se desea utilizar almacenamiento Parquet, instalar también un motor compatible, por ejemplo:

```bash
python -m pip install pyarrow
```

El Notebook 1 contempla guardar el conjunto procesado en Parquet cuando el motor está disponible y utilizar Pickle como alternativa. Utiliza el mismo entorno/kernel para ejecutar los notebooks consecutivos.

## Metodología de modelado

Se comparan cuatro configuraciones:

- **XGBoost completo:** benchmark que utiliza el conjunto amplio de predictores disponibles después del preprocesamiento.
- **XGBoost estricto sin IF:** utiliza el grupo de variables asignado a XGBoost, sin señales de Isolation Forest.
- **Isolation Forest (IF):** detector no supervisado de anomalías, entrenado sin utilizar la etiqueta de fraude.
- **XGBoost estricto + IF:** incorpora al grupo estricto de XGBoost dos señales generadas por Isolation Forest: `IF_anomaly_score` e `IF_anomaly_label`.

La integración IF → XGBoost es una **arquitectura híbrida a nivel de variables (feature-level)**: las señales del detector de anomalías se incorporan como predictores del clasificador. No es un ensamble por votación (*Voting*) ni un *Stacking* de predicciones.

Optuna optimiza por separado las variantes de XGBoost, utilizando PR-AUC (Average Precision) como objetivo. Se ejecutan 10 pruebas (*trials*) por modelo. Isolation Forest se entrena y evalúa por separado. Para el entrenamiento de XGBoost híbrido, las señales IF de entrenamiento se generan *out-of-fold* para evitar utilizar predicciones in-sample.

La evaluación reserva una partición final independiente. La calibración de umbrales se realiza con una partición separada del conjunto de desarrollo; la validación final no se utiliza para optimizar hiperparámetros ni seleccionar umbrales.

## Resultados de referencia

En la evaluación final documentada para este proyecto, XGBoost completo obtuvo:

- **PR-AUC:** 0.7369
- **ROC-AUC:** 0.9525
- **Recall:** 0.7917 (umbral diagnóstico de 0.50)
- **Brier Score:** 0.040158

También se evaluaron las variantes estrictas de XGBoost y el detector Isolation Forest independiente. La comparación económica se realizó con umbrales calibrados y una política de acciones operativas; los resultados completos, costos y análisis de estabilidad deben consultarse en el informe y en los archivos exportados por el Notebook 2.

Estos resultados corresponden a la validación del experimento documentado y no deben interpretarse como una garantía de desempeño en producción. Cualquier reejecución, cambio de datos, entorno o partición puede producir resultados distintos.

## Artefactos y reproducibilidad

- `artifacts_preprocesamiento/metadata.json` registra metadatos y listas de variables utilizadas.
- `artifacts_preprocesamiento/` contiene el conjunto procesado y resultados de EDA.
- `artifacts_modelado/modelos_finales/` contiene el paquete de modelos, resultados de validación y metadatos.
- `artifacts_modelado/analisis_complementario/` contiene salidas de SHAP, calibración, Brier Score, ganancias y Lift.
- `artifacts_modelado/analisis_complementario_shap/` contiene los resultados del análisis SHAP complementario.

Los análisis SHAP utilizan muestras reproducibles para hacer viable la interpretación. Sus rankings e importancias son descriptivos y no demuestran causalidad.

## Consideraciones para GitHub

El dataset original y algunos artefactos derivados pueden superar el límite de tamaño de archivos individuales de GitHub. Mantén fuera del control de versiones los ZIP/CSV originales y los archivos procesados de gran tamaño que puedan exceder ese límite. Por ejemplo, si `df_modeling.pkl` se genera localmente y supera 100 MB, añade esta regla a `.gitignore`:

```gitignore
00_Datasets/*.zip
00_Datasets/*.csv
artifacts_preprocesamiento/*.pkl
artifacts_preprocesamiento/*.parquet
```

En ese caso, cada persona que clone el repositorio deberá descargar el dataset por separado y ejecutar el Notebook 1 para regenerar los artefactos de preprocesamiento antes de ejecutar el Notebook 2. Conserva los modelos y resultados pequeños que sí se deseen compartir, siempre que no contengan datos sensibles ni archivos excesivamente grandes.

## Limitaciones

- El conjunto de datos corresponde al contexto y periodo de IEEE-CIS; los patrones no necesariamente representan el comportamiento actual de todas las operaciones de Izipay.
- Las asociaciones descriptivas y las explicaciones SHAP no implican causalidad.
- Isolation Forest produce puntuaciones de anomalía, no probabilidades calibradas de fraude; por ello, no se interpreta su score como equivalente directo a una probabilidad.
- Los costos y umbrales utilizados responden a los supuestos económicos documentados en el informe. Deben revisarse antes de una aplicación operativa real.
- El proyecto es un ejercicio académico/analítico y no constituye por sí solo un sistema de decisión productivo.

## Autoría y contexto académico

Proyecto Integrador — Detección de Fraude Financiero con IEEE-CIS Fraud Detection, con evaluación analítica y económica aplicada al contexto de Izipay.
