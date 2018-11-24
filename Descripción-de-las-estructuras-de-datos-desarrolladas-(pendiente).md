# Grafo (no dirigido)

Dado a la complejidad e interpelaciones que un sistema de ubicación puede tener, las localidades y relaciones entre estas se implementan con un grafo. Para su desarrollo se utiliza de la librería Graphstream v1.3. El grafo se genera con 30 nodos con sus respectivos pesos de arista (tiempo) de manera aleatoria mediante el método generateMap(). Este se instancia y maneja en el servidor. De esta manera, para el manejo eficiente de rutas, optimización y cálculo de ETA se aprovechan las propiedades de esta estructura de datos y de algoritmos como Floyd-Warshall.

# Lista Simple

Se implementa una LinkedList<T>. Esta estructura de datos ya se encuentra implementada en la librería de java 'util'. Se aprovecha de su propiedad para albergar distintos tipos de datos (generics) para almacenar nodos tipo NodoMapa. Este último posee como atributos: número de nodo (iD), duración respecto a nodo anterior en ruta, boolean para indicar parada para recoger estudiante y boolean para indicar si el carro debe efectuar la animación de dar vuelta. La LinkedList<NodoMapa> es compartida entre servidor-cliente (en formato JSON) para el análisis de rutas, optimización y graficación.