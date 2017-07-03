### Pre-requisitos
Para ejecutar la aplicación es necesario utilizar python2.7+

La aplicación utiliza las siguientes dependencias
* utm
* osmapi
* laspy
  
Estas dependencias pueden instalarse con pip:

    pip install -r requirements.txt

### Instalación

Para que la aplicación pueda ser utilizada como una librería, es necesario instalarla previamente mediante:

    python setup.py build

Y después:

    python setup.py install



### Ejecución

El programa puede ejecutarse también como un script que recibe como parámetros, la dirección en la que se encuentra el fichero .las con el que se generará el mundo y la dirección del fichero de salida de la aplicación. Como parametros opcionales, es posible añadir la dirección en la que se encuentra un fichero binvox junto con las coordenadas dentro del mapa para situarlo.

    python main.py area.las out.txt [edificion.binvox 50 50 5]