● Processos Disk Nodes: se encargan de almacenar los archivos del usuario (bytes) y metadatos (database) asociados. El espacio de almacenamiento de los Disk Node esfijo e igual para todos. Estos procesos utilizan los siguientes parámetros de
configuración:

○ IP/Port: Para comunicación con el Controller Node.

○ Path: Ruta donde se guardarán los datos.

● Los Disk Node representan un disco en la estructura RAID y cada uno utiliza un esquema Media Structure que almacena la siguiente información:

○ Libros. Son archivos que almacenan texto. Debe definir los tipos que van a utilizar.

○ Metadata. Son los datos asociados a los archivos como el nombre, fecha de creación y propietario.

● Controller Node: Este componente se encarga de gestionar el almacenamiento y lectura de los libros en el RAID. Las funciones específicas son:

o Distribuir los fragmentos de los libros y los metadatos en el RAID. Esto implica que tanto los libros como los metadatos tienen que estar segmentados.

o Calcular la paridad de los bloques en el RAID para soportar la tolerancia a fallos, y utilizarla para obtener los libros aun cuando se pierda algún disco del RAID porque sale de operación.

o Controller Node indexa las ubicaciones de los libros.

o Obtener los libros y metadatos del RAID.

o Este componente mantiene el registro y las direcciones de los nodos activos.

o La información del controlador se almacena en una base de datos.

El sistema es escalable y es capaz de contar con n nodos. La comunicación entre ControllerNode (server) y saSEARCH (cliente) debe hacerse mediante mensajes comprimidos utilizando el algoritmo de Huffman (investigue sobre este algoritmo). La comunicación entre todos los elementos se realiza utilizando sockets UDP. saSEARCH es una aplicación cliente que se conecta a Controller Node para buscar los libros y metadatos en el RAID. Esta aplicación requiere ingresar las palabras del argumento de búsqueda y debe retornar la lista libros que coincidan con las palabras ingresadas usando
como base los metadatos. Adicionalmente, de acuerdo con el resultado de la búsqueda debe mostrar el listado de los libros y desplegar su contenido cuando alguno de estos es seleccionado.

Mostrar el contenido de los archivos requiere utilizar la paridad para desplegar el libro,
aunque alguno de los discos del RAID falle.

Es importante indicar que no pueden utilizar bibliotecas ni frameworks. Todo debe ser
programado por ustedes.