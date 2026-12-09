# Proyecto Izipay — Detección de fraude con Machine Learning

## 1. Descripción

Proyecto académico de detección de transacciones fraudulentas basado en el conjunto **IEEE-CIS Fraud Detection** de Kaggle. Se comparan tres configuraciones de XGBoost:

1. **XGBoost completo**.
2. **XGBoost estricto sin Isolation Forest (IF)**.
3. **XGBoost estricto + Isolation Forest (IF)**.

El trabajo incluye análisis exploratorio, preprocesamiento, modelamiento, evaluación, interpretabilidad, calibración probabilística y simulación económica de políticas de decisión de tres acciones: aprobar, enviar a OTP o bloquear.

> **Alcance:** la aplicación a Izipay es un caso de uso académico. Los costos, tipo de cambio y reglas de decisión son supuestos de simulación; no son parámetros operativos verificados de Izipay.

## 2. Dataset

- Fuente: Kaggle, competencia [IEEE-CIS Fraud Detection](https://www.kaggle.com/competitions/ieee-fraud-detection).
- Archivo incluido: `00_Datasets/ieee-fraud-detection.zip`.
- El archivo comprimido contiene `train_transaction.csv`, `train_identity.csv`, `test_transaction.csv`, `test_identity.csv` y `sample_submission.csv`.
- La evaluación del proyecto se realiza sobre el conjunto etiquetado de entrenamiento de la competencia, con particiones internas de desarrollo, calibración y validación.

El dataset etiquetado utilizado contiene 590,540 transacciones y 20,663 fraudes (prevalencia aproximada de 3.50%). El conjunto de prueba oficial de Kaggle no tiene etiquetas públicas para calcular métricas supervisadas.

## 3. Estructura del proyecto

```text
PROYECTO_IZIPAY_VERSION_FINAL/
├── 00_Datasets/
│   └── ieee-fraud-detection.zip
├── 01_Preprocesamiento.ipynb
├── 02_Modelado.ipynb
├── 03_Interpretabilidad_y_analisis_operativo.ipynb
├── 04_Interpretabilidad_SHAP_complementariaO.ipynb
├── 05_Calibracion_Probabilistica.ipynb
├── 06_Evaluacion_Economica_Calibrada.ipynb
├── 07_Sensibilidad_Economica_y_Restricciones_OTP.ipynb
├── artifacts_preprocesamiento/
│   ├── df_modeling.pkl
│   ├── metadata.json
│   ├── graficos_eda/
│   └── tablas_eda/
└── artifacts_modelado/
    ├── modelos_finales/
    ├── analisis_complementario/
    ├── analisis_complementario_shap/
    ├── calibracion_probabilistica/
    ├── evaluacion_economica_calibrada/
    └── sensibilidad_restricciones/
```

El ZIP de entrega conserva también algunas versiones anteriores de notebooks como respaldo. Para reproducir los resultados finales, utiliza los notebooks señalados en la estructura anterior. No ejecutes en paralelo las versiones antiguas y modificadas: algunas escriben en las mismas carpetas de artefactos.

## 4. Entorno e instalación

Entorno de referencia de los notebooks complementarios: Python 3.9.12. Los notebooks originales no registran un inventario completo y verificable de versiones de todos los paquetes utilizados. Por ello, `requirements.txt` declara rangos compatibles, no un lockfile exacto.

Se recomienda crear un entorno virtual limpio con Python 3.9.x:

```bash
python -m venv .venv
```

Activación en Windows:

```powershell
.venv\Scripts\activate
```

Activación en macOS/Linux:

```bash
source .venv/bin/activate
```

Instalación:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Inicio de Jupyter:

```bash
jupyter lab
```

**Importante sobre reproducibilidad:** los artefactos `.joblib` y `.pkl` pueden depender de las versiones de scikit-learn, XGBoost, pandas y NumPy con las que fueron generados. Los rangos de `requirements.txt` no garantizan por sí solos compatibilidad binaria con artefactos ya serializados. Para reproducir exactamente los resultados, se debe conservar el entorno original o registrar sus versiones mediante `pip freeze` en el equipo donde se ejecutó el proyecto.

## 5. Orden de ejecución

Para reconstruir el experimento desde los datos:

| Orden | Notebook | Función |
|---:|---|---|
| 1 | `01_Preprocesamiento.ipynb` | Carga, integración, EDA, limpieza, selección de variables y particiones. |
| 2 | `02_Modelado.ipynb` | Entrenamiento, ajuste de hiperparámetros, evaluación y persistencia de modelos. |
| 3 | `03_Interpretabilidad_y_analisis_operativo.ipynb` | Métricas complementarias, calibración descriptiva, ganancia y lift. |
| 4 | `04_Interpretabilidad_SHAP_complementaria_.ipynb` | Explicabilidad global, por clase y análisis de casos. |
| 5 | `05_Calibracion_Probabilistica.ipynb` | Ajuste de Platt e Isotonic con calibración y exportación de probabilidades raw/calibradas. |
| 6 | `06_Evaluacion_Economica_Calibrada.ipynb` | Optimización de umbrales en calibración y evaluación económica en validación. |
| 7 | `07_Sensibilidad_Economica_y_Restricciones_OTP.ipynb` | Sensibilidad de costos y restricciones operativas. |

Los notebooks 3 y 4 consumen artefactos generados por el notebook 2. Los notebooks 5–7 también consumen artefactos persistidos y, por tanto, pueden ejecutarse de forma independiente si esos artefactos existen y son compatibles con el entorno.

No es necesario volver a entrenar modelos para ejecutar los notebooks 5, 6 y 7 si los artefactos de modelamiento ya están disponibles.

## 6. Protocolo experimental

La partición aleatoria estratificada utilizada en el experimento es:

- Entrenamiento efectivo: 56.25% del total.
- Calibración: 18.75%.
- Validación final: 25%.

Los conjuntos son disjuntos y mantienen aproximadamente la prevalencia de fraude del dataset. La validación final no se utiliza para ajustar los modelos base ni los calibradores. Los umbrales económicos se seleccionan con calibración y se aplican sin cambios a validación.

**Limitación:** no se realizó validación temporal en la versión final del proyecto. Por tanto, los resultados estiman desempeño sobre una partición aleatoria estratificada y no demuestran generalización a periodos futuros.

## 7. Resultados principales

En la validación aleatoria final, los resultados de discriminación de los modelos base fueron:

| Modelo | Average Precision (AP) | ROC-AUC |
|---|---:|---:|
| XGBoost completo | 0.7340 | 0.9521 |
| XGBoost estricto sin IF | 0.6649 | 0.9363 |
| XGBoost estricto + IF | 0.6640 | 0.9354 |

La calibración post-hoc mejora Brier Score y Brier Skill Score frente a las probabilidades raw. La calibración no implica necesariamente menor costo económico: las decisiones dependen también de los umbrales y de la función de costos.

La evaluación económica y la sensibilidad deben interpretarse como simulaciones condicionadas a los supuestos documentados en el código. No representan ahorros reales o proyectados oficialmente para Izipay.

## 8. Artefactos importantes

- Modelos y evaluación: `artifacts_modelado/modelos_finales/`.
- Métricas y resultados EDA: `artifacts_preprocesamiento/tablas_eda/`.
- Figuras EDA: `artifacts_preprocesamiento/graficos_eda/`.
- SHAP: `artifacts_modelado/analisis_complementario_shap/`.
- Calibración: `artifacts_modelado/calibracion_probabilistica/`.
- Evaluación económica: `artifacts_modelado/evaluacion_economica_calibrada/`.
- Sensibilidad y restricciones: `artifacts_modelado/sensibilidad_restricciones/`.

Los CSV generados por los notebooks 5–7 son la fuente primaria para las tablas de calibración, costos y sensibilidad de la versión final. No mezclar con CSV antiguos generados por el notebook 2.

## 9. Consideraciones y limitaciones

1. El dataset es público y anonimizado; las variables no representan necesariamente los campos disponibles en los sistemas reales de Izipay.
2. La prevalencia de fraude y los resultados dependen del dataset y de la partición experimental.
3. El costo económico depende de supuestos de MDR, revisión, churn, OTP, multas, alertas, contracargos y tipo de cambio.
4. La variable `TransactionAmt` se utiliza en el cálculo de contracargos según la implementación del proyecto. La moneda debe tratarse conforme a la documentación del dataset; no atribuirla a Izipay.
5. Las restricciones de OTP y falsos bloqueos evaluadas son escenarios ilustrativos, no límites operativos confirmados.
6. Los umbrales se optimizan mediante una búsqueda discreta/aproximada; no se garantiza el óptimo global continuo.
7. No se realizó validación temporal.
8. La evaluación no equivale a una prueba en producción ni sustituye un piloto con datos, costos, capacidad y reglas reales del negocio.

## 10. Referencias y atribución

- IEEE-CIS Fraud Detection. Kaggle competition dataset: https://www.kaggle.com/competitions/ieee-fraud-detection
- Documentación de las bibliotecas empleadas: pandas, NumPy, scikit-learn, XGBoost, Optuna, Matplotlib, Seaborn y Joblib.

---

**Uso académico.** Este repositorio documenta un experimento de modelamiento y evaluación de políticas de detección de fraude. Cualquier aplicación real requiere validación con datos, costos, restricciones operativas, controles de riesgo y requisitos regulatorios propios de la organización.
