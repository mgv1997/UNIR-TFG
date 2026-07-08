# Credit Scoring mediante modelos interpretables y restricciones monotónicas

Repositorio del Trabajo de Fin de Grado (TFG) del Grado en Ciencia de Datos de la Universidad Internacional de La Rioja (UNIR).

## Descripción

Este proyecto estudia un problema de credit scoring mediante la comparación de tres enfoques de modelización:
- Regresión Logística Penalizada
- XGBoost
- XGBoost con restricciones monotónicas

El objetivo es evaluar si la incorporación de restricciones monotónicas permite mantener un rendimiento predictivo competitivo mejorando al mismo tiempo la interpretabilidad, la coherencia económica y la gobernanza del modelo.

---

## Contenido del repositorio

- Código completo del proceso de preparación de datos.
- Ingeniería de variables.
- Entrenamiento y optimización de modelos.
- Evaluación experimental.
- Calibración de probabilidades.
- Explicabilidad mediante SHAP.
- Análisis contrafactual.
- Material necesario para reproducir los experimentos.

---

## Dataset

El conjunto de datos utilizado corresponde a **Loan Data 2015 (Lending Club)**.

Fuente original:

https://www.kaggle.com/datasets/somyaagarwal69/loan-data-2015

Autor del dataset en Kaggle:
- Somya Agarwal

Este repositorio no reclama la propiedad del conjunto de datos. La versión empleada en este trabajo ha sido posteriormente preprocesada para adaptarla al problema de investigación desarrollado en el TFG.

Entre otras tareas, se realizan:
- Definición de la variable objetivo.
- Eliminación de observaciones censuradas.
- Eliminación de variables con *target leakage*.
- Eliminación de variables endógenas.
- Eliminación de variables no desplegables.
- Ingeniería de variables.
- Tratamiento de valores ausentes.
- Winsorización de variables continuas.
- Selección de variables.
- Preparación final del conjunto de entrenamiento y prueba.
