# Neural Recommender System (Two-Tower Architecture)

## De las Matrices a los Vectores

Los sistemas de recomendación tradicionales (como el filtrado colaborativo basado en matrices) tienen problemas cuando los datos son dispersos. En este proyecto, aplico un enfoque moderno basado en **Deep Learning**.

El concepto central es tratar a los usuarios y a las películas no como simples filas en una tabla, sino como **entidades en un espacio vectorial**.

## Arquitectura: The Two-Tower Model

El modelo consta de dos redes neuronales separadas ("Torres") que aprenden a traducir IDs a vectores densos (**Embeddings**):

1.  **User Tower:** Aprende el "gusto" del usuario.
2.  **Item Tower:** Aprende las "características latentes" de la película.

La magia ocurre cuando calculamos el **Producto Punto (Dot Product)** entre estos dos vectores.
* **Físicamente:** Es como medir la resonancia o la alineación entre el vector del usuario y el de la película. Si apuntan en la misma dirección, la afinidad es alta.
* **Conexión con LLMs:** Este mecanismo de "Similitud Vectorial" es exactamente el mismo principio que permite a los Modelos de Lenguaje (como GPT) entender que "Rey" y "Reina" están relacionados.

## Detalles Técnicos
* **Dataset:** MovieLens Small (descargado y procesado dinámicamente).
* **Embeddings:** Vectores de 50 dimensiones entrenados desde cero.
* **Bias Layers:** Incorporación de sesgos aprendibles para corregir desviaciones de usuarios (muy críticos/muy generosos) y películas (muy populares/impopulares).
* **Loss Function:** Binary Crossentropy sobre ratings normalizados.

##  Resultados
El modelo logra converger rápidamente, aprendiendo a recomendar películas del mismo género o temática que las favoritas del usuario, sin que le hayamos dicho explícitamente qué género es cada película. El sistema infiere las categorías implícitamente a través de los patrones de interacción.

