## Descripción Liberia

CUDA es una arquitectura de cálculo paralelo de NVIDIA que aprovecha la gran potencia de la GPU para proporcionar un incremento extraordinario del rendimiento del sistema.


## Instalación

**CUDA** debe ser instalado en el equipo y solo es compatible con tarjetas gráficas de la marca **Nvidia**, para su instalación nos basamos en la [guía de instalación](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) realizada por nvidia. 

**Nota** En la instalación de este paquete se debe tener en cuenta la versión, pues no todas las tarjetas son soportadas por la ultima versión.

Para hacer uso de esta libreria incluir en la cabecera del código:
```
#include <cuda_runtime.h>
```
y asegurese que en su archivo make contenga:
```
all:
    nvcc blur-effect.cu -o blur-effect `pkg-config opencv --cflags --libs` 
```
para poder crearlo.


## Uso

El archivo de código fuente debe tener la extensión **.cu**.

El compilador para los archivos CUDA es el **nvcc**

la función que se va a ejecutar en la tarjeta debe iniciar con la palabra reservada ```__global__ ```

Mediante el código ```[nombre función]<<<[número de bloques],[número de hilos]>>>```, se hace el llamado a la función que se va  aparalelizar.

Para reservar memoria en el dispositivo GPU, se ussa el comando:
```
cudaMalloc();
```

Para liberar la memoria del GPU usamos el comando: 
```
cudaFree();
```

Para copiar los datos almacenados desde la memoria a la GPU (y viceversa) se usa el comando:
```
cudaMemcpy()
```


## Ejecución del código

Para compilar el código desde la terminal ejecutamos:
```$ make```

Despues de lo cual se nos crea el archivo: **blur-effect**, el cual es el ejecutable de nuestra aplicación.

Para ejecutar el programa desde la terminal escribimos:

```$ ./blur-effect [ruta de la imagen] [número de kernel] [número de hilos]```

**Nota** no olvidar que se deben tener permisos de ejecución sobre el archivo **blur-efect**, como podemos ver [aquí](https://blog.desdelinux.net/permisos-basicos-en-gnulinux-con-chmod/)


## Aspectos Importantes

En el código [presentado](https://github.com/oacastillol/BoxBlur/tree/master/cuda), podemos observar.

En la linea 17, creamos la función a paralelizar por GPU mediante el código:

```__global__ void blurCalculate(unsigned char *dataIn,unsigned char *dataOut,int filas,int columnas,int pasoFila,int tamaElement,int kernel,int r,int c)```


En la linea 155, llamamos la función mediante el comando:

```blurCalculate<<<blocks,nThread>>>(dataInDev,dataOutDev,filas,columnas,pasoFila,tamaElement,kernel,stepCut.r,stepCut.c);```

La reserva de memoria en la GPU la realizamos en las lineas 147, 148, con el código:
```
cudaMalloc((void**)&dataInDev,sizeTotal);
cudaMalloc((void**)&dataOutDev,sizeTotal);
```

La copia de la imagen desde memoria a la GPU se realiza en la linea 154, mediante el comando:
```
cudaMemcpy(dataInDev,dataIn,sizeTotal,cudaMemcpyHostToDevice);
```

La copia de la imagen procesada desde la GPU hacia la memoria se realiza en la línea 156, mediante el comando:
```
cudaMemcpy(dataOut,dataOutDev,sizeTotal,cudaMemcpyDeviceToHost);
``` 

La liberación de memoria de la GPU la realizamos en las lineas 159, 160, con el código:
```
cudaFree(dataInDev);
cudaFree(dataOutDev);
```

Para mayor información sobre los hilos posix, puede leer el articulo: [POSIX Threads, Hilos o Hebras](http://profesores.elo.utfsm.cl/~agv/elo330/2s07/lectures/POSIX_Threads.html)