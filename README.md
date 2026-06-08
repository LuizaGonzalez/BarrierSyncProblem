# BarrierSyncProblem

The main program uses N threads that perform the same task at different speeds.
The goal is to execute all N threads and, once they have finished,
calculate the average of their execution times.

### **Initial State**

![img.png](imagenes/EstadoInicial.png)

When running the program without synchronization, the printed message is:
**"El tiempo promedio de la ejecución fue de: 0"**

This result is **incorrect**. The value is 0 because the main thread
(**_main_**) does not wait for the threads to finish: it calls **_getResultado()_**
immediately after launching them, when the **_resultado_** field of each
**_HiloProc_** has not been updated yet (its initial value is 0).

This happens because the code has no synchronization mechanism that forces
the main thread to wait, such as a **CyclicBarrier** that waits for all
threads to finish before continuing, or the **join** method.

## Applied Solution — Barrier Synchronization

**_CyclicBarrier(numHilos + 1)_** was used, including the main thread as a
participant. Each **_HiloProc_** calls **_barrier.await()_** when it finishes its
task, and the **_main_** also calls **_barrier.await()_** after launching the threads.
This causes the main thread to sleep until **all** threads have finished,
guaranteeing that **_resultado_** already contains the real execution time of
each thread before calculating the average.

## **Evidence**
![img.png](imagenes/imgCorrectoFuncionamiento.png)

---

# BarrierSyncProblem
El programa principal hace uso de N hilos que realizan una misma
tarea a una velocidad diferente. El objetivo del programa es ejecutar los N hilos, y una vez
hayan terminado, se promedia el tiempo de ejecución de todos éstos.

### **Estado inicial**

![img.png](imagenes/EstadoInicial.png)
Al ejecutar el programa sin sincronización, el mensaje impreso es:
**"El tiempo promedio de la ejecución fue de: 0"**

Este resultado es **incorrecto**. El valor es 0 porque el hilo principal
(**_main_**) no espera a que los hilos terminen: llama a **_getResultado()_**
inmediatamente después de lanzarlos, cuando el campo **_resultado_** de cada
**_HiloProc_** aún no ha sido actualizado (su valor inicial es 0).

Este resultado se da porque en  el codigo no tenemos mecanismos de sincronización que obligue al hilo principal a esperar 
como la **barrera ciclica** que espera que acaben todos los hilos e imprima el mensaje o el metodo **join**.

## Solución aplicada — Sincronización por barrera

Se utilizó **_CyclicBarrier(numHilos + 1)_**, incluyendo al hilo principal como
participante. Cada **_HiloProc_** llama a **_barrier.await()_** al terminar su tarea,
y el **_main_** también llama a **_barrier.await()_** después de lanzar los hilos.
Esto hace que el main se duerma hasta que **todos** los hilos hayan terminado,
garantizando que **_resultado_** ya contiene el tiempo real de ejecución de cada
uno antes de calcular el promedio.

## **Evidencias Fotográficas**
![img.png](imagenes/imgCorrectoFuncionamiento.png)
