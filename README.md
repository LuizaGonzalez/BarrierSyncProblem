# BarrierSyncProblem
El programa principal hace uso de N hilos que realizan una misma
tarea a una velocidad diferente. El objetivo del programa es ejecutar los N hilos, y una vez
hayan terminado, se promedia el tiempo de ejecución de todos éstos.

### **Estado inicial**

![img.png](imagenes/EstadoInicial.png)
Al ejecutar el programa se obtiene que se ejecuta primero el hilo del Main, haciendo que se imprima el mensaje
**"El tiempo promedio de la ejecucion fue de:0"** como no tuvo que procesar ningun trabajo su tiempo es acorde a 0.
Esto no es correcto, debido a que, el main deberia ejecutar sus hilos internos y esperar a que todo termine para
finalmente poder dar un resultado acorde a al tiempo que se tardo en ejecutar los Threads.
Este resultado se da porque en  el codigo no tenemos un mecanismos de sincronización con una **barrera ciclica** que
espera que accaben todos los hilos e imprima el mensaje.

## **Evidencias Fotográficas**
![img.png](imgCorrectoFuncionamiento.png)
