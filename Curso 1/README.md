#  Predicción de Enfermedades Cardíacas con Machine Learning

Este proyecto implementa un modelo de **Regresión Logística** para predecir la probabilidad de que un paciente sufra una enfermedad cardíaca basándose en métricas de salud estándar.

##  Descripción del Proyecto
El objetivo es construir una herramienta de diagnóstico asistido capaz de clasificar pacientes en riesgo. Se utiliza el dataset "Heart Disease" (UCI), un estándar en la industria para problemas de clasificación binaria en el sector salud.

El proyecto demuestra el flujo de trabajo típico de un Data Scientist:
1.  Ingesta y manipulación de datos con **Pandas**.
2.  Preprocesamiento y división de datos (Train/Test Split).
3.  Entrenamiento de modelo supervisado con **Scikit-Learn**.
4.  Evaluación de métricas de rendimiento.

## Resultados
El modelo base de Regresión Logística alcanzó los siguientes resultados en el conjunto de prueba (datos no vistos previamente por el modelo):

* **Precisión (Accuracy):** 79.51%..

Esto indica una capacidad predictiva sólida considerando que se está utilizando un modelo lineal sin ingeniería de características compleja.

## Estructura del Repositorio
* `Heart_Disease_Prediction.ipynb`: Notebook principal con todo el código documentado.
* `heart.csv`: Dataset utilizado (Fuente original: Kaggle/UCI Repository).
---
*Proyecto realizado como parte de la especialización en Machine Learning.*