
# World()

Constructor de la clase. Inicializa los valores para que pueda ser utilizada.

# read(src)

src es la dirección en la que se encuentra el fichero .las. Lee el fichero y lo utiliza para construir el mundo. Solo es posible aplicarlo a un único fichero, si se vuelve a utilizar, se utilizara sólo el segundo fichero.


# useOpenStreetMap()

Descarga los datos de open street map para la zona del fichero .las. Utiliza los datos de open street map para mejorar el resultado. Puede tardar unos minutos en realizarse.

# useOpenStreetMapFromFile(src)

Utiliza los datos de open street map en formato .osm de src para mejorar el resultado. Puede tardar unos minutos en realizarse.

# useHeuristics()

Realiza una serie de heuristicas para mejorar el resultado final.

# addBuilding(src, x, y, z)

src es la dirección en la que se encuentra un fichero .binvox. Sitúa el modelo binvox en las coordenadas x, y, z respecto al mapa.

# addSign(x, y)

Sitúa una señal en las coordenadas respecto al mapa.


# createWalls()

Genera paredes entre bloques que estén a diferente altura.

# exportWorld(dest)

Genera un fichero de salida en dest.

## Cada linea de dicho fichero sigue el siguiente formato:
    x y z t

Donde:

**x:** coordenada x de dicho bloque.

**y:** coordenada y de dicho bloque.

**z:** coordenada z de dicho bloque.

**t:** tipo de bloque [0-19].

# changeBrightness(red, green, blue)

red, green y blue son listas que contienen un valor en formato rgb para cada uno de sus indices. 
Modifica los valores de red, green y blue para aumentar la luminosidad.

# splitFile(src, dest, x1, y1, x2, y2)

src es la dirección en la que se encuentra un fichero .las. Crea un nuevo fichero .las entre (x1,y1) y (x2,y2) en coordenadas UTM. El nuevo fichero se guarda en dest.
