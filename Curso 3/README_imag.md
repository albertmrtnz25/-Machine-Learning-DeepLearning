# Image Compression using K-Means Clustering

## Sobre el Proyecto

En este proyecto exploramos el **Aprendizaje No Supervisado** para resolver un problema práctico de ingeniería: la compresión de imágenes.

El objetivo es reducir el tamaño de una imagen no mediante algoritmos clásicos (como JPEG), sino mediante **Clustering**. La idea es sencilla pero potente: si una imagen tiene miles de tonos de azul muy parecidos (cielo), ¿podemos sustituirlos todos por un único "azul promedio" sin que el ojo humano note demasiado la diferencia?

Este proceso se conoce técnicamente como **Cuantización Vectorial**, y es el mismo principio matemático que se usa hoy en día para comprimir grandes Modelos de Lenguaje (LLMs) para que funcionen en dispositivos móviles.

## Cómo funciona 

Imagina cada píxel de una imagen no como un punto en una pantalla, sino como un vector en un espacio tridimensional de color $(R, G, B)$.

1.  **Mapeo:** Proyectamos todos los píxeles de la imagen en este espacio 3D.
2.  **K-Means:** Utilizamos el algoritmo para encontrar $K=16$ centroides. Estos centroides son los puntos que minimizan la "inercia" (la suma de distancias cuadradas) de todos los píxeles a su centroide más cercano.
3.  **Reconstrucción:** Sustituimos cada píxel original por su centroide asignado.

## Resultados Visuales

Al reducir la paleta de **16.7 millones de colores posibles** a solo **16 colores**, logramos una reducción teórica de memoria de **6x**, manteniendo la estructura y la semántica de la imagen intactas.

### Visualización del Espacio Latente
En la siguiente gráfica 3D, los puntos pequeños son los píxeles originales y los cuadrados grandes son los 16 colores que el algoritmo "eligió" automáticamente para representar toda la imagen.
