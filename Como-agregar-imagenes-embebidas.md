Para agregar imágenes embebidas en los plugins o en los archivos se utiliza el sistema de Qt que permite agregar cualquier tipo de archivo dentro del ejecutable.
Para acceder a este conjunto de archivo se utiliza la ruta especial `:/archivo.svg`, indicando que el archivo estará incluido en el sistema, desde la raiz. El sistema lo leerá como un archivo normal, pero este no podrá ser modificado.

## Agregar archivo al programa principal
Para agregar un nuevo archivo al sistema principal y hacerlo accesible a todos los plugins inclusive tendremos que agregarlo en el archivo `src/gestotux.rc`.

Al abrir el archivo se mostrará el editor y se buscará el archivo desde la ruta relativa a la carpeta `src`.
Para acceder a ese archivo se utilizará la ruta como explicada en la introducción.

## Utilizandolo en nuestros plugins
Para ello se creó una estructura dentro cada plugin para poder tener un formato estandar. 
Cada plugin tiene asociado un archivo Rc, que contiene la lista de archivos que se cargarán al iniciar el plugin y serán añadidos al sistema.

