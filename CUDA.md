## Descripción Liberia


## Instalación

Para hacer uso de esta libreria incluir en la cabecera del código:
```
#include <pthread.h>
```
y asegurese que en su archivo make contenga:
```
all:
    nvcc blur-effect.cu -o blur-effect `pkg-config opencv --cflags --libs` 
```
para poder crearlo.


## Uso

Para compilar el código desde la terminal ejecutamos:
```$ make```

Despues de lo cual se nos crea el archivo: **blur-effect**, el cual es el ejecutable de nuestra aplicación.

Para ejecutar el programa desde la terminal escribimos:

```$ ./blur-effect [ruta de la imagen] [número de kernel] [número de hilos]```

**Nota** no olvidar que se deben tener permisos de ejecución sobre el archivo **blur-efect**, como podemos ver [aquí](https://blog.desdelinux.net/permisos-basicos-en-gnulinux-con-chmod/)


## Aspectos Importantes