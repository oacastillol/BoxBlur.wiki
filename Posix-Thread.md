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

Primero debemos crear los hilos con el código:
```
int pthread_create(pthread_t * restrict tidp,
                   const pthread_attr_t * restrict attr,
                   void * ( * start_routine ) (void *),
                   void * restrict arg);
```

## Ejecución del código


## Aspectos Importantes