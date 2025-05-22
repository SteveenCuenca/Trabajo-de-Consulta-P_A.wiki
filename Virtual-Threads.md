# Hilos Virtuales en Java
## ¿Qué son los hilos virtuales en java?
Los virtual threads son hilos ligeros gestionados por la JVM, no por el sistema operativo. Se introdujeron con el Project Loom y permiten crear miles o millones de hilos concurrentes sin consumir tantos recursos como los hilos tradicionales.
## Diferencias entre _Carrier Thread_ y _Virtual Thread_
``` Java
Carrier Thread

° Hilos nativos del sistema operativo

```

``` Java
Virtual Thread

° Hilos gestionados por la maquina virtual de java (JVM) que corren sobree carriers

```

### Ventajas de los _Virtual Threads_
* Amplia Escalabilidad
* Bajo consumo de recursos
* Fácil de usar
* Ideal para servidores y tareas concurrentes

### Desventajas de los _Virtual Threads_
* Requiere Java 21+
* Algunas Bibliotecas nativas aún no son compatibles
* Debuggin más complejo

## ¿Cómo se crean los _Virtual Threads_?
* Creación simple:
``` Java
Thread.startVirtualThread(() -> {
    System.out.println("Hola desde un hilo virtual");
});

```
* Creación con ejecutor:
``` Java 
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> {
        // tarea concurrente
        return null;
    });
}
```

## Casos comunes de su uso.
* Aplicaciones web y servidores con muchas conexiones simultáneas.
* Sistema de mensajeria y chat.
* Servicios que hacen muchas llamadas a APIs o bases de datos. 
* Procesos paralelos que requieren eficiencia y simplicidad.

## Opinión personal.
Los hilos virtuales son una solución muy eficiente y moderna para cuando se quieren hacer soluciones que necesiten concurrencia, pues nos permiten manejar un sin fin de hilos y sin la preocupación del uso excesivo de recursos y así mismo en aplicaciones que hacen uso de inmensas conexiones.






