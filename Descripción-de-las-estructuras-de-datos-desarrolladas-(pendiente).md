# Grafo (no dirigido):

Las ubicaciones del mapa se implementan utilizando un grafo. Este a su vez se compone de nodos tipo NodoMapa, el cual posee como atributos: número de nodo (iD), duración respecto a nodo anterior en ruta, boolean para indicar parada para recoger estudiante y boolean para indicar si el carro debe efectuar la animación de dar vuelta. El grafo se genera con 30 nodos con sus respectivos pesos de arista (tiempo) de manera aleatoria mediante el método generateMap(). 

# Lista Simple:

Se implementa una LinkedList<NodoMapa>. Esta estructura de datos ya se encuentra implementada en la librería de java 'util'. 