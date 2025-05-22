**Modelo de Virtual Threads en Java**

![image](https://github.com/user-attachments/assets/1c85562b-bcbc-4f1f-9d70-b4f299ba64e6)

A medida que las aplicaciones requieren manejar miles o millones de tareas concurrentes, este enfoque presenta limitaciones importantes en términos de escalabilidad y consumo de recursos. En este contexto, surge el modelo de virtual threads, con el objetivo de revolucionar la forma en que Java maneja la concurrencia.

**¿Qué es un hilo virtual?**

Un hilo virtual es una instancia de java.lang.Thread, igual que un hilo tradicional (de plataforma), pero no está atado permanentemente a un hilo del sistema operativo sino que son hilos ligeros gestionados por la máquina virtual de Java (JVM). Cuando un hilo virtual realiza una operación de E/S bloqueante, Java lo suspende y el hilo del sistema operativo que lo ejecutaba puede usarse para otro hilo virtual. permitiendo que una pequeña cantidad de hilos del sistema operativo gestione una gran cantidad de hilos virtuales.

**Ejemplos básico de Virtual Thread**

![image](https://github.com/user-attachments/assets/433cbbdd-4d89-475c-a6ec-b147e1ee4cf6)

**Carrier Threads vs Virtual Threads**

Los carrier threads son hilos del sistema operativo, mientras que los virtual threads se ejecutan sobre estos hilos físicos, pero son gestionados de forma cooperativa por la JVM. Esto significa que los virtual threads pueden ser suspendidos y reanudados sin bloquear un hilo físico, lo que incrementa significativamente la eficiencia.

