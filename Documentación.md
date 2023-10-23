# Diseño de la aplicación (el método de modelado a discreción del desarrollador o desarrolladora).

En el proyecto, inicialmente me enfoqué en explorar el proceso de simplificación de gramática. Durante esta etapa, tomé la decisión de utilizar una estructura de datos basada en sets (conjuntos) para facilitar la organización y el almacenamiento de los datos. Opté por utilizar sets para representar las producciones de las gramáticas en Python, aprovechando sus características de no repetición, no orden y las operaciones de conjunto integradas que ofrecen. Además, decidí utilizar tuplas exclusivamente para las distintas reglas de cada producción, debido a su inmutabilidad y eficiencia.

Este enfoque de modelado se acopla al método de modelado de datos, ya que se centra en la estructura y organización de los datos utilizados en la aplicación.

A pesar de que este enfoque de modelado me permitió programar de manera relativamente sencilla, debo reconocer que no resultó eficiente en términos de rendimiento. No me enfoqué tanto en optimizar los algoritmos, ya que intenté seguir de manera análoga los procesos manuales. Conforme avanzaba el proyecto, me di cuenta de que esta falta de optimización afectaba el rendimiento.


# Discusión (obstáculos encontrados, recomendaciones, etc.).

Dentro de las mayores dificultades de la simplificación de la gramática se halló, la transformación final a CNF, dado que los procesos de definición de términos inútiles y que no producen se torna compleja desde un punto de vista de programación dado que se debe alcanzar en profundidad las transitividades dentro de las gramáticas que pueden determinar la producción o no de un término. 

Aunque fue un paso previo, cabe destacar que generar las posibles combinaciones al remover los terminales epsilon también fue un reto, ya que se necesitó hacer uso de librerías como itertools y combinatoria.

Como proyecto educativo y exploratorio considero que haberme enfocado en el modelado de datos fue una buena decisión, sin embargo, considero que para proyectos de distinta índole pero con el mismo objetivo es recomendable enfocarse en el modelado de procesos para obtener un mejor rendimiento. Así como el buscar información de algoritmos previamente desarrollados.


# Ejemplos y pruebas realizadas.

Se realizaron pruebas 
