## Descripción Liberia

**POSIX** viene de **P**ortable **O**perating **S**ystem **I**nterface (for Uni**x**).

Es un estándar orientado a facilitar la creación de aplicaciones confiables y portables.

La libreria en la cual esta inluido es: **pthread**, incluida en **Linux** y **MAC OS**


## Instalación

Para hacer uso de esta libreria incluir en la cabecera del código:
```
#include <pthread.h>
```
y asegurese que en su archivo make contenga:
```
all:
    g++ blur-effect.c -o blur-effect `pkg-config --cflags --libs opencv` -pthread
```
para poder crearlo.


## Uso

La creación de un hilo se realiza con el código:
```
int pthread_create(pthread_t * restrict tidp,
                   const pthread_attr_t * restrict attr,
                   void * ( * start_routine ) (void *),
                   void * restrict arg);
```
Donde:
**tidp**: salida, puntero a id del hilo.

**attr**: entrada, para definir atributos del hilo, null para default.

**start_routine**: entrada, función con que corre el hilo.

**arg**: entrada, argumento de la función del hilo.

la función debe retornar un * void, el cual es interpretado como el estatus de término por pthread_join.


La terminación de un hilo:

Si un hilo invoca a **exit**, **_Exit** o **_exit**, todo el proceso terminará. 
```
void pthread_exit (void * rval_ptr);
```
**rval_ptr** queda disponible para otros hilos al llamar pthread_join

**rval_ptr** debe existir después del término del hilo.


Un hilo puede terminar de tres maneras sin terminar el proceso:

1. ```int pthread_join(pthread_t tid, void ** rval_ptr);```

El hilo llamante se bloquea hasta el término del hilo indicado.

Si el hilo en cuestión es cancelado, **rval_prt** toma el valor **PTHREAD_CANCELED**

Si no estamos interesados en el valor retornado, poner NULL.

2. ```int pthread_cancel(pthread_t tid);```

Retorno 0 es OK, !=0 => error.

Equivale a si el hilo indicado llamara **pthread_exit(PTHREAD_CANCELED);** sin embargo, un hilo puede ignorar este requerimiento o controlar cómo se cancela.

**pthread_cancel** sólo hace un requerimiento, pero no lo fuerza.

3. ```int pthread_setcacelstate(int state, int * oldstate);```

Permite cambiar el estado del hilo a **PTHREAD_CANCEL_ENABLE (default)** o **PTHREAD_CANCEL_DISABLE**, en este estado el hilo ignora llamados a pthread_cancel.


## Ejecución del código

Para compilar el código desde la terminal ejecutamos:
```$ make```

Despues de lo cual se nos crea el archivo: **blur-effect**, el cual es el ejecutable de nuestra aplicación.

Para ejecutar el programa desde la terminal escribimos:

```$ ./blur-effect [ruta de la imagen] [número de kernel] [número de hilos]```

**Nota** no olvidar que se deben tener permisos de ejecución sobre el archivo **blur-efect**, como podemos ver [aquí](https://blog.desdelinux.net/permisos-basicos-en-gnulinux-con-chmod/)


## Aspectos Importantes

En el código [presentado](https://github.com/oacastillol/BoxBlur/tree/master/posixThread), para la creación de los hilos se usa una estructura, para facilitar el paso de argumentos, y un arreglo para facilitar la creación y terminación de los mismos.

Como vemos en la linea 229, creamos los hilos mediante el comando:

```pthread_create(&threads[t],NULL,blurCalculate,(void *)&thread_data_array[t]);```

El cual se encuentra dentro de un ciclo que recorre el arreglo en el cual se alojaran.

En la linea 238, terminamos los hilos mediante el comando:

```pthread_join(threads[t],NULL);```

El cual se encuentra dentro de un ciclo que facilita esta tarea.

Para mayor información sobre los hilos posix, puede leer el articulo: [POSIX Threads, Hilos o Hebras](http://profesores.elo.utfsm.cl/~agv/elo330/2s07/lectures/POSIX_Threads.html)