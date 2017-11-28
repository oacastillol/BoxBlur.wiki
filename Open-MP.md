## Descripción Liberia

Open Multi-Processing.

Es una API que se usa para paralelismo basado en hilos múltiples en entornos de memoria compartida.

No garantiza una manera eficiente de uso de recursos, pero es fácil.


## Instalación

Para hacer uso de esta libreria incluir en la cabecera del código:
```
#include <omp.h>
```
y asegurese que en su archivo make contenga:
```
all:
    g++ -fopenmp blur-effect.c -o blur-effect `pkg-config --cflags --libs opencv` 
```
para poder crearlo.


## Uso

Para la creación de los hilos usamos el código:
```
omp_set_num_threads([número de hilos a crear]);
```

Para su utilización usamos la linea de código:
```
#pragma omp parallel
{
   Lineas de código a paralelizar
}
```


## Ejecución del código

Para compilar el código desde la terminal ejecutamos:
```$ make```

Despues de lo cual se nos crea el archivo: **blur-effect**, el cual es el ejecutable de nuestra aplicación.

Para ejecutar el programa desde la terminal escribimos:

```$ ./blur-effect [ruta de la imagen] [número de kernel] [número de hilos]```

**Nota** no olvidar que se deben tener permisos de ejecución sobre el archivo **blur-efect**, como podemos ver [aquí](https://blog.desdelinux.net/permisos-basicos-en-gnulinux-con-chmod/)


## Aspectos Importantes
En el código [presentado](https://github.com/oacastillol/BoxBlur/tree/master/openmp) encontramos que:

En la linea 222 creamos los hilos, mediante el comando:
```
omp_set_num_threads(nThread);
```

En la linea 228, ejecutamos nuestro segmento paralelizado, mediante el código:
```
#pragma omp parallel
{
   int tm = omp_get_thread_num();
   blurCalculate((void *)&thread_data_array[tm]);
}
```

Para mayor información de los hilos Open MP puede ver la presentación [Algo de OPENMP](http://www.dc.uba.ar/materias/scmp/2014/cuat2/OpenMP)