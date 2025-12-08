#  Detección de Fraude Bancario: XGBoost & Datos Desbalanceados

## Sobre el Proyecto

En el mundo real, los problemas "limpios" no existen. Este proyecto aborda uno de los desafíos más comunes y difíciles en la industria financiera: **la detección de fraude en tarjetas de crédito**.

El reto principal aquí no es la complejidad del modelo, sino la naturaleza de los datos: **el desbalance extremo**. En un dataset de 100,000 transacciones, menos del **0.5%** son fraudes.

Si entrenamos un modelo convencional, obtendríamos una exactitud (Accuracy) del 99.5% simplemente diciendo que "nada es fraude". Ese modelo sería estadísticamente correcto, pero inútil para el banco. Este proyecto construye una solución robusta que prioriza encontrar a los criminales sin bloquear demasiadas tarjetas legítimas.

## El Enfoque (Física vs Datos)
Como físico, veo este problema de forma similar a la búsqueda de una partícula exótica en un colisionador: tenemos un enorme "ruido de fondo" (transacciones normales) y una pequeñísima "señal" (fraude).

Para resolverlo, he utilizado **XGBoost (Extreme Gradient Boosting)** en lugar de Redes Neuronales Profundas, ya que para datos tabulares (filas y columnas) los ensamblajes de árboles suelen ofrecer mejor rendimiento y explicabilidad.

### Tecnologías Clave:
* **XGBoost:** El algoritmo estado del arte para datos estructurados.
* **Weighted Training:** Uso del hiperparámetro `scale_pos_weight` para penalizar más los errores en la clase minoritaria (fraude).
* **Métricas Reales:** Abandono de la "Accuracy" en favor de **F1-Score**, **Precision** y **Recall**.

## Resultados y Análisis

### 1. La Trampa de la Exactitud
Un modelo base nos daba 99.5% de exactitud, pero capturaba 0 fraudes.
Nuestro modelo XGBoost ajustado logra un equilibrio mucho más efectivo.

### 2. Matriz de Confusión

* **Recall (Sensibilidad):** El modelo es capaz de detectar la gran mayoría de los fraudes reales.
* **Precision:** Mantenemos un nivel bajo de falsos positivos (clientes molestos porque se les bloqueó la tarjeta erróneamente).

### 3. Importancia de las Variables
Al contrario que una Red Neuronal, XGBoost nos permite ver qué variables delatan el fraude (por ejemplo, transacciones de alto valor o en horarios extraños).

---
**Autor:** Alberto Martínez  
*Físico & Ingeniero de Machine Learning en formación.*