# Agente Autónomo: Aterrizaje Lunar con Deep Q-Networks (DQN)
## De la Física Clásica a la Inteligencia Artificial

Como físico, mi primer instinto para aterrizar una nave espacial sería plantear un sistema de ecuaciones diferenciales, calcular la gravedad, la inercia y diseñar un controlador PID para estabilizar el descenso.

**Pero este proyecto hace algo más interesante.**

En lugar de programar las leyes de la física, he construido un **Agente Autónomo** que no sabe nada sobre la gravedad o los motores al nacer. Utilizando **Deep Reinforcement Learning (Aprendizaje por Refuerzo Profundo)**, el agente aprende a "intuir" la dinámica del sistema a través de prueba y error, interactuando con su entorno hasta dominar la maniobra de aterrizaje.

## El Desafío: El Entorno Lunar

El entorno simula la física de un módulo de descenso sobre la superficie lunar.
* **El Objetivo:** Aterrizar suavemente entre las banderas amarillas (coordenadas 0,0).
* **El Estado ($S$):** El agente recibe 8 variables físicas: coordenadas $(x,y)$, velocidades $(v_x, v_y)$, ángulo, velocidad angular y contacto con el suelo.
* **Las Acciones ($A$):** 4 acciones discretas: No hacer nada, Motor Izquierdo, Motor Principal, Motor Derecho.

El problema es complejo porque el combustible es limitado y la inercia hace que corregir un error tome tiempo (latencia dinámica).

## La Solución: Deep Q-Network (DQN)

He implementado un algoritmo **DQN (Deep Q-Network)** desde cero utilizando TensorFlow.

### ¿Cómo funciona?
El agente intenta aproximar la **Ecuación de Bellman**, que le dice cuál es el "valor" a largo plazo de tomar una acción hoy.
$$Q(s,a) = R + \gamma \max_{a'} Q(s', a')$$

Para lograr estabilidad en el aprendizaje (algo difícil en RL), he implementado dos técnicas clave de ingeniería:
1.  **Experience Replay (Memoria de Experiencia):** El agente guarda sus recuerdos en un buffer y entrena con lotes aleatorios. Esto rompe la correlación temporal de los datos (evita que el agente se "obsesione" con lo que acaba de pasar).
2.  **Target Network (Red Objetivo):** Uso dos redes neuronales idénticas. Una aprende rápido ("Q-Network") y la otra se actualiza lentamente ("Target Network"). Esto evita que el objetivo matemático se mueva demasiado rápido mientras intentamos alcanzarlo (estabilidad numérica).

## Resultados de Entrenamiento

* **Fase 1 (Ignorancia):** Al principio, el agente se estrella constantemente (recompensas negativas).
* **Fase 2 (Aprendizaje):** Alrededor del episodio 200, empieza a entender que mantener la nave vertical otorga puntos.
* **Fase 3 (Maestría):** El agente logra consistentemente puntuaciones >200, aterrizando suavemente y apagando los motores en el momento exacto.



