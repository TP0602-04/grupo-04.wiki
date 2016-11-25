# General
A continuación las clases mas relevantes que definen la arquitectura del motor

![](https://drive.google.com/uc?id=0BxQxAbNFdCVnQ3JCSnhjak1NTjQ)

## Collectors

![](https://drive.google.com/uc?id=0BxQxAbNFdCVnakZmUW1KNUx3c28)

De **ICollector** se desprenderán las siguientes clases:
- **AllCollector**: devuelve todas las celdas del board
- **BlockCollector**: devuelve grupos de N x N celdas, siendo N configurable. Por ejemplo, si N = 3 y el tablero es de 9 x 9 entoces devolverá 9 grupos de 9 celdas cada uno:
 + 1er grupo [(0, 0), (0, 1), (0, 2), (1, 0), (1, 1), (1, 2), (2, 0), (2, 1), (2, 2)]
 + 2do grupo [(3, 0), (3, 1), (3, 2), (4, 0), (4, 1), (4, 2), (5, 0), (5, 1), (5, 2)]
 + ...
- **GridCollector**: dependiendo de como se configure devolverá grupos de celdas que representan
 + Filas o
 + Columnas
- **ValuedCollector**: devuelve todas las celdas que contengan un set de valores recibidos por parametro

De **ICustomCollector** se desprenderán:
- **CustomCollector**: devolverá una lista de _referencias_. Entendiéndose por _referencias_ a grupos definidos a la hora de crear el escenario del juego, cada cual con un set de valores asociados. Por ejemplo, en el caso del _Country Road_ devolverá las diferentes zonas (grupos de celdas) junto con el valor que determina la cantidad de veces que el jugador deberá pasar por dicha zona mientras la recorre
- **CustomValuedCollector**: al collector anterior le agrega un filtro, devolviendo solo aquellas celdas que tienen alguno de los valores seteados a la hora de crearlo

## Conditions

![](https://drive.google.com/uc?id=0BxQxAbNFdCVnZFZleEdBQmZtNEE)

Implementan a **ICondition**
- **FilledCondition**: chequea que todas las celdas recibidas por parámetro tengan un valor asignado (distinto de _NULL_)
- **GreaterThanCondition**: chequea que todas las celdas que tienen algún valor distinto de _NULL_ sean estrictamente mayores a un valor seteado a la hora de la instanciación
- **LesserThanCondition**: idem a la anterior, solo que chequea por menor en vez de mayor
- **LesserThanSlotSize**: chequea que el valor de una celda no supere la cantidad de celdas recibidas por parámetro
- **MinMatchAtValueDistance**: chequea que la distancia entre dos celdas del mismo valor que comparten ya sea la misma columna o fila sea mayor o igual a dicho valor
- **NoBranchedOffCondition**: valida que no hayan ramificaciones, es decir, que todas las celdas que tienen algún valor de los seteados a la hora de crearse, tengan por lo menos 2 "vecinos" dentro de la lista de celdas recibidas por parámetro
- **NoLoopCondition**: valida que NO haya ningún loop
- **SingleLoopCondition**: valida que se haya formado por lo menos un loop y que es ese loop no tenga loops internos. Aclaración: llamaremos _single loop_ a un loop que tiene TODOS sus nodos con dos aristas. En nuestro caso tanto los nodos como los aristas son representados con celdas y por ende todas las celdas deberán tener cuanto mucho 2 vecinos. Esta condición falla cuando, o bien no existe ningún loop o bien el mismo tiene loops internos (bifuracaciones dentro del loop). Si se tiene un _single loop_ con ramificaciones que no forman un loop interno, la condición devolverá: "válido"
- **SlotsOfSizeCondition**: chequea que hayan _slots_ (grupos de celdas aisladas) de un tamaño igual al seteado durante la instanciación
- **UniqueCondition**: chequea que no haya celdas con valores repetidos

Finalmente de **ICustomCondition** tendremos:
- **CountWithinRangeCondition**: valida que la cantidad de celdas recibidas esté dentro de un rango recibido junto con las celdas. Notar que dicho rango puede (o no) variar en cada chequeo
- **EqualsMultiplyCondition**: multiplica el valor de todas las celdas recibidas y al resultado lo compara contra un valor esperado también dinámico y recibido juntos con las celdas por parámetro
- **EqualsSumCondition**: idem a la anterior, solo que suma en vez de multiplicar