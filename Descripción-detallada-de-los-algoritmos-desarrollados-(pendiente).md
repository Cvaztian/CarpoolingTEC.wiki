# GestorRuta (identificación ruta óptima)
 * rutaOptima(Graph graph, LinkedList< NodoMapa > ruta): Para la identificación de la ruta más corta entre dos puntos, se proceden a analizar 3 casos según la ruta que recibe. Esta última debe contener mínimo 2 elementos: el primer elemento correspondiente al punto de partida, y el segundo elemento correspondiente al punto de destino:
   1) Lista con menos de 2 elementos: El algoritmo identifica que la ruta enviada es incompleta, por lo tanto retorna nulo.
   2) Lista con dos elementos: Se recurre a la función rutaOptimaAux(Graph graph, int origen, int destino). Donde int origen corresponde al ID del primer elemento de la ruta enviada por el cliente e int destino al segundo elemento de la ruta. El algoritmo rutaOptimaAux retorna una lista tipo LinkedList< NodoMapa >, la cual contiene en orden los nodos por los que debe pasar el driver.
   3) Lista con más de dos elementos: Este es el caso cuando el conductor debe hacer una o más paradas antes de su destino final. Primeramente calcula la ruta más optima entre origen y destino (sin considerar paradas). Se procede a verificar que todos los elementos se encuentren dentro de la ruta optima. Según el resultado, se subdivide en dos casos (por eficiencia):
      * Caso 1: Cuando todas las paradas se encuentran dentro de la ruta optima calculada inicialmente. Simplemente retorna la ruta optima.
      * Caso 2: Se identifican la cantidad de vecinos por los que debe pasar. Con esta variable, se inicia un cliclo iterativo el cual consiste en lo siguiente:
          * Se obtiene una ruta optima desde el origen al nodo destino para cada parada que hará el conductor.
          * Se calcula el tiempo total que tarda en completarse cada ruta y se identifica la ruta que toma menos tiempo.
          * Esta ruta se añade a la rutaOptimaFinal, la cual es la ruta final que retorna el algoritmo.
          * Se cambia la variable origen por el último nodo de la ruta seleccionada en el paso anterior.
          * Este origen se elimina de la lista que contiene las paradas.
          * Se disminuye la variable cantidad de vecinos en una unidad.
        Este ciclo se repite hasta que la cantidad de vecinos sea 0. Y finalmente retorna el camino más corto pasando por los vecinos hasta la universidad (destino final)

