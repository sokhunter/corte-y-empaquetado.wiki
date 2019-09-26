# 1. INTRODUCCIÓN
 Una de los más claros problemas que tienen las industrias es sobre los cortes y empaquetamiento, esto se puede apreciar claramente en las industrias textiles. Este es un sector industrial dedicada a la producción de fibras y productos relacionados con la confección de ropa.

Estas industrias cortan día a día telas para confeccionar las distintas demandas de sus clientes, es por eso que se requiere optimizar dichos cortes para que no exista un desperdicio de tela para una mayor producción, asimismo al momento de empaquetar se necesita agruparlas de maneras adecuadas para no desperdiciar dichos cortes.

# 2. OBJETIVOS

* Desarrollar soluciones completas al problema de corte y empaquetado en 2D.
* Utilizar estrategias que implementen total o parcialmente el espacio de búsqueda (fuerza bruta, backtraking)
* Analizar la complejidad de la solución propuesta

# 3. MARCO TEÓRICO
Para la resolución del problema de corte y empaquetamiento rectangular bidimencional se utilizará tres estrategias: Fuerza bruta, Backtracking y Segment tree

## ESPACIO DE BÚSQUEDA
El espacio de búsqueda de un problema se representa mediante un árbol cuya raíz es su estado inicial, el cual adquiere profundidad al generar los diversos caminos hacia posibles soluciones.

## FUERZA BRUTA
Búsqueda por fuerza bruta, búsqueda combinatoria, búsqueda exhaustiva o simplemente fuerza bruta es una técnica de resolución de problemas que consiste en obtener todos los posibles candidatos para la solución de un problema con el fin de verificar si alguno de los candidatos satisface la solución al mismo. De esta forma se recorre todo el espacio de búsqueda y se asegura encontrar una solución, siempre que exista.

## BACKTRACKING
Backtracking es una estrategia para encontrar soluciones a problemas con restricciones. Esta estrategia consiste descartar caminos del espacio de búsqueda según las restricciones impuestas en el problema. De esta forma no es necesario recorrer todo el espacio de búsqueda optimizando el tiempo de ejecución

## MÁSCARA DE BITS
La máscara en informática es el conjunto de datos que, junto con una operación permiten extraer ciertos datos almacenados en el conjunto. El tipo de máscara más frecuente es la llamada máscara de bits (bitmask). Mediante la máscara de bits se puede obtener todas las posibles combinaciones según el estado (si, no) de un conjunto de elementos.

# 4. COMPLEJIDAD
Para el desarrollo de la solución al problema de empaquetado 2D (reducir el desperdicio) se siguieron los siguientes pasos:
### 1. Generar una máscara de bits para todos todas las piezas.
Donde:
0: no rotado
1: rotado 90°

mask: (i = 0; i < 2^n; i ++)
Para n = 3
mask:           0   1   2   3   4   5   6   7
mask_binario:  000 001 010 011 100 101 110 111  : 2^n
De esta forma si la cantidad de piezas es n se generará una máscara de 2^n posibles subconjuntos diferentes

### 2. Para cada posible combinación de rotaciones generar una combinación de orden de piezas
order: 123 -> 132 -> 213 -> 231 -> 312 -> 321 : n!
De esta manera se generarán n! posibilidades para cada subconjunto generado

### 3. Para cada posible solución generada en el paso 2 se determinará el desperdicio que genera, para ello se recorrerá la totalidad de plancha acomodando las piezas hacia la parte inferior izquierda priorizando el movimiento horizontal sobre el vertical, lo cual se recorrerá todo el largo y ancho de la plancha.
Para cada posición generada se verificará si es una posición válida, para lo cual se probará para cada pieza colocada si existe una colision.
De esta manera se generará una complejidad de O((h+w)*n^2)

### 4. Finalmente la complejidad obtenida es:
## (2^n)*n!*((h+w)*n^2)

# 5. CONCLUSIONES
Los tiempos asintóticos presentados se corresponden a servidores estandarizados con software y hardware potente
Para el desarrollo del mismo algoritmo ejecutado en una computadora estándar el tiempo es proporcional a 15 veces el tiempo ideal.


