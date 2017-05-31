### Pre-requisitos
* mono
* python
  
  
  

### Ejecución
Es necesario seguir los siguientes pasos para ejecutar las dos partes del proyecto desde una máquina Linux
* toVoxels: Situarse en la carpeta toVoxels/src y ejecutar "python main.py"
* toNBT: Situarse en la carpeta toNBT/EINA y ejecutar primero "xbuild EINA.csproj" y luego "mono bin/*.exe"


Una vez se han ejecutado las dos parte se habrá generado el mundo en Minecraft en la carpeta toNBT/EINA/resources/EINA-MAP. Si se copia esa carpeta a la carpeta en la que se guardan los mundos en un cliente de Minecraft(Minecraft/run/saves) ya estará disponible para su uso.