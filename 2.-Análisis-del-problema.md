# Juegos de Nikoli
- **Juego** definido por una **grilla** de tamaño fijo, un **escenario** inicial y **reglas** que no varian en el tiempo
- **Escenario** con valores de celdas iniciales y grupos
- **Grilla** compuesta de **grupos** y **celdas**
- **Grupos** compuestos por celdas con contornos variados (bloques de N x M, columnas, filas, formas irregulares) que pueden poseer o no un valor de referencia
- **Celdas** que contienen un valor (número, línea, color)
- **Reglas** integradas por **condiciones** que se aplican a una **selección** de celdas (grilla, grupos, celdas filtradas por algún valor, etc). Las mismas pueden implicar que un jugador perdió, no perdió ni gano, o gano.
- **Game Loop** en el cual el jugador ingresa un valor asociado a una celda precedido por un chequeo de las reglas del juego

# Requerimientos adicionales
- Almacenamiento en forma de pila de los **movimientos** realizados por el usuario, para permitir la funcionalidad de **undo** (deshacer)
- Configuración a través de un archivo json

# Consideraciones
De los items enumerados surgen distintas problemáticas a considerar a la hora de plantear la arquitectura del motor a desarrollar:

1. Actualización de una celda a partir del ingreso de un valor por parte del usuario
2. Representación de grupos estáticos y dinámicos
 1. Estáticos, que se definen a la hora de definir el juego y/o el escenario
 2. Dinámicos, que se crean a partir de la interacción con el usuario
3. Extensión de las reglas que se les puede aplicar a los distintos juegos
4. Parseo, mappeo y construcción a partir de un archivo json de configuración
5. Encapsulamiento del estado del juego en cada movimiento
