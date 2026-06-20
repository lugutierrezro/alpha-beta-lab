# Documentación y Explicación del Código

A continuación describo, desde mi punto de vista, cómo he organizado y programado las diferentes clases y funciones que componen este laboratorio de Inteligencia Artificial enfocado en los algoritmos Minimax y Poda Alfa-Beta.

## 1. Estructura de Resultados

Para mantener organizado el retorno de los algoritmos y poder rastrear no solo el valor, sino también cuántos nodos tuve que evaluar (y podar), creé dos clases principales usando `dataclass` que actúan como estructuras de datos:

### `SearchResult` (en `src/minimax.py`)
Creé esta clase para almacenar los resultados del algoritmo clásico de Minimax. 
- **Lo que hace:** Me permite agrupar y devolver de forma limpia el `value` (el mejor puntaje obtenido) y `nodes_evaluated` (el contador de cuántos nodos o estados revisé en el árbol).
- **Por qué la uso:** Porque si solo devuelvo un número (el puntaje), me resultaría imposible comparar la eficiencia del algoritmo frente a Alfa-Beta. Necesitaba que Minimax me "contara" su trabajo.

### `AlphaBetaResult` (en `src/alpha_beta.py`)
Es la evolución natural de `SearchResult` que diseñé para el algoritmo de Poda Alfa-Beta.
- **Lo que hace:** Además de devolver `value` y `nodes_evaluated`, le agregué la propiedad `branches_pruned`. 
- **Por qué la uso:** Su propósito es registrar y demostrar de forma empírica cuántas ramas del árbol evité explorar al encontrar atajos, probando así que este algoritmo es más óptimo.

---

## 2. Tipos de Datos y Utilidades

### `GameTree` (en `src/game_tree.py`)
No es una clase propiamente dicha, sino un *Alias de Tipo* (`TypeAlias`).
- **Lo que hace:** Lo definí para indicar que mi árbol de juego es una estructura recursiva: puede ser un nodo final (un número entero `int` que representa el puntaje) o una lista de otros nodos `list["GameTree"]`.
- **Por qué la uso:** Facilita mucho leer las firmas de las funciones y que mi IDE entienda qué tipo de dato estoy manipulando al navegar por las ramas.

### `is_leaf` (en `src/minimax.py`)
- **Lo que hace:** Es una función de utilidad muy sencilla que comprueba si un nodo es de tipo entero (`int`).
- **Por qué la uso:** La utilizo como mi **condición de parada** en la recursividad. Si llego a un número, significa que llegué a una hoja del árbol y ya no puedo seguir bajando, por lo que devuelvo el valor.

---

## 3. Implementación de Algoritmos

### `minimax` (en `src/minimax.py`)
- **Lo que hace:** Es mi implementación recursiva del algoritmo Minimax puro. Explora minuciosamente **todo** el árbol, calculando el máximo o mínimo dependiendo de si es el turno del jugador maximizador (`maximizing_player = True`) o del minimizador. Al final, junta el número de nodos evaluados en cada rama hija y devuelve un `SearchResult`.

### `alpha_beta` (en `src/alpha_beta.py`)
- **Lo que hace:** Es la versión optimizada de Minimax. Utilizo dos parámetros extra, `alpha` y `beta`, que actúan como mis "límites" de tolerancia. Mientras navego recursivamente, actualizo estos valores. Si en algún momento descubro que `beta <= alpha`, sé matemáticamente que el jugador rival nunca elegiría ese camino y aplico un `break` en mi bucle `for`, interrumpiendo la búsqueda en esa rama para ahorrar cálculos (aumentando `branches_pruned`).

---

## 4. Archivos de Apoyo

### Árboles de prueba (`src/game_tree.py`)
Dentro de este archivo definí tres árboles fijos en listas anidadas para poner a prueba mi código:
1. `sample_tree()`: Un árbol muy pequeñito para comprobar que la lógica básica de alternar turnos funcione bien.
2. `medium_tree()`: Un árbol un poco más grande donde fuerzo a que ambos algoritmos demuestren que llegan al mismo resultado.
3. `ordered_tree_for_pruning()`: El árbol más importante, ya que lo diseñé ordenando estratégicamente los números para obligar a Alfa-Beta a demostrar su mayor fortaleza: podar múltiples ramas y hacer un número significativamente menor de evaluaciones comparado con Minimax.

### Ejecución y Comparación (`src/main.py`)
- **La función `compare_algorithms`:** Es mi punto de entrada que toma cualquier árbol de los descritos arriba, se lo lanza tanto a Minimax como a Alfa-Beta, y luego imprime en consola una tabla cara a cara con sus resultados para que el docente pueda ver el desempeño y las podas que mi código logró hacer.
