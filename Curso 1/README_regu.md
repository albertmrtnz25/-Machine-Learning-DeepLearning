#  Regularización: Matemáticas e Intuición Detrás del Overfitting

Este repositorio contiene una implementación técnica desde cero (from scratch) de la **Regularización L2 (Ridge)** aplicada a la Regresión Lineal y Logística. 

El objetivo es demostrar matemáticamente cómo penalizar la complejidad del modelo evita el **sobreajuste (overfitting)** en datasets con alta varianza.

## Objetivo del Proyecto

En Machine Learning, un modelo con demasiada libertad (ej. polinomios de alto grado) tiende a memorizar el ruido de los datos de entrenamiento, fallando al generalizar. 

Este proyecto explora la solución matemática: modificar la función de coste para **penalizar los pesos grandes**.

## Fundamentos Matemáticos Implementados

En este notebook, no utilizamos `scikit-learn`. En su lugar, implementamos las ecuaciones vectoriales utilizando **NumPy** para entender el funcionamiento interno.

### 1. Función de Coste Regularizada
Añadimos el término de penalización ($\lambda$) a la función de coste estándar. Para la regresión lineal, la ecuación implementada es:

$$J(\mathbf{w},b) = \frac{1}{2m} \sum\limits_{i = 0}^{m-1} (f_{\mathbf{w},b}(\mathbf{x}^{(i)}) - y^{(i)})^2  + \frac{\lambda}{2m}  \sum_{j=0}^{n-1} w_j^2$$

### 2. Gradiente con "Weight Decay"
Durante el descenso de gradiente, la derivada del término de regularización introduce un efecto de decaimiento en los pesos:

$$\frac{\partial J}{\partial w_j} = \text{Error} + \frac{\lambda}{m} w_j$$

Esto obliga al algoritmo a mantener los valores de los parámetros $\mathbf{w}$ pequeños, resultando en fronteras de decisión más suaves y generalizables.

## Experimento Interactivo

El notebook incluye un módulo interactivo (`matplotlib widgets`) que permite visualizar en tiempo real el trade-off entre **Bias y Varianza**:

* **Grado del Polinomio:** Permite aumentar la complejidad del modelo.
* **Parámetro Lambda ($\lambda$):**
    * `Lambda ≈ 0`: **Overfitting** (La curva se ajusta al ruido).
    * `Lambda Alto`: **Underfitting** (La curva es demasiado simple).
    * `Lambda Óptimo`: El modelo captura la tendencia real de los datos..


*Este proyecto es parte de un portafolio de especialización en Fundamentos Matemáticos del Machine Learning.*