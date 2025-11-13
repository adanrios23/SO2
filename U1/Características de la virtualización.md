### **Por qué es importante un sistema operativo?**

1. El sistema operativo es fundamental porque permite que un dispositivo electrónico funcione correctamente. Actúa como un enlace entre el hardware y el usuario, facilitando su interacción.
    

### **¿Cómo funciona un sistema operativo?**

2. Su función principal es servir de intermediario entre el usuario y el equipo. Proporciona una interfaz visual o de comandos que permite manejar el sistema de forma intuitiva.
    

### **¿Qué componentes conoces?**

3. Entre sus componentes se encuentran el _kernel_, el explorador de archivos, las interfaces gráficas (GUI) y las interfaces de línea de comandos (CLI), dependiendo de si el sistema se maneja de forma visual o mediante texto.
    

### **¿Qué sistemas operativos conoces?**

4. Algunos ejemplos son Windows, macOS, ChromeOS, Android y diversas distribuciones de Linux como Debian, Ubuntu o Linux Mint.
    

### **¿Qué diferencias hay entre los sistemas operativos que conoces?**

5. La principal diferencia radica en su arquitectura. Por ejemplo, Windows utiliza principalmente arquitectura AMD, mientras que macOS está diseñado para arquitectura ARM.
    

---

## **Supercomputadoras más rápidas**

> La supercomputadora **Abacus**, instalada en el CINVESTAV de México, utiliza una versión de **Linux** como sistema operativo, al igual que la mayoría de las supercomputadoras más potentes del mundo.

---

### **Información adicional sobre México**

#### **Miztli**

- **Ubicación:** Universidad Nacional Autónoma de México (UNAM)
    
- **Institución:** Dirección General de Cómputo y de Tecnologías de Información y Comunicación (DGTIC)
    
- **Descripción:** Es la supercomputadora nacional que impulsa proyectos científicos en biomedicina, física, química y ciencias sociales.
    
- **Especificaciones:**
    
    - **Capacidad de cómputo:** 118 TFLOPS
        
    - **Nodos:** 332 HP Proliant
        
    - **Cores:** 5312
        
    - **Memoria RAM:** 23 TB
        
    - **Almacenamiento:** 750 TB
        

#### **Xiuhcóatl**

- **Ubicación:** Unidad Zacatenco del CINVESTAV, Ciudad de México
    
- **Institución:** Coordinación General de Servicios de Tecnologías de la Información y las Comunicaciones (CGSTIC), CINVESTAV
    
- **Descripción:** Supercomputadora híbrida que combina CPUs Intel y AMD con GPUs NVIDIA. Su nombre significa “serpiente de fuego” en náhuatl. Forma parte del Laboratorio Nacional de Cómputo de Alto Rendimiento (LANCAD).
    
- **Especificaciones:**
    
    - **Capacidad de cómputo:** 448 TFLOPS (Rpeak)
        
    - **Procesadores:** 5996 CPUs
        
    - **RAM:** 23.28 TB
        
    - **Almacenamiento:** 103 TB + 70 TB SSD (/home) + 39 TB SSD (/scratch)
        
    - **Arquitectura:** Híbrida, con GPUs NVIDIA K40, K80, A100 y coprocesadores Xeon Phi
      
      ## **Características de la virtualización**

- **Portabilidad:**  
    Permite que un software se ejecute en distintos equipos y sistemas operativos sin requerir cambios significativos.
    
- **Escalabilidad:**  
    Es la capacidad de un sistema o tecnología para ajustarse al aumento de la carga de trabajo o la demanda, manteniendo un rendimiento estable y eficiente.
    
- **Flexibilidad de entornos:**  
    Facilita la adaptación del sistema a diferentes configuraciones o requisitos de hardware.
    
- **Snapshots y clonación:**  
    Son copias instantáneas del estado de un sistema. Se crean de manera rápida y eficiente, y resultan útiles para la protección de datos, restauración de sistemas y pruebas de software.
    

---

## **Características de los sistemas operativos distribuidos**

- **Transparencia:**  
    Oculta al usuario y al programador la complejidad del sistema distribuido, dando la impresión de que se trabaja con un solo equipo.
    
- **Recursos compartidos:**  
    Los distintos componentes se comunican a través de una red y comparten recursos como hardware, software y datos.
    
- **Escalabilidad:**  
    El sistema puede ampliarse fácilmente mediante la adición de nuevos nodos o servidores, lo que lo hace adecuado para entornos con cargas de trabajo variables.


    ## **Transparencia**

- **Acceso transparente:**  
    Los usuarios y las aplicaciones pueden utilizar recursos (como archivos o dispositivos) sin preocuparse por su ubicación física, ya que el sistema los gestiona de forma unificada.
    
- **Ubicación transparente:**  
    Los usuarios no necesitan conocer dónde se encuentran los recursos físicamente, ya que el sistema los presenta como si estuvieran todos en un mismo sitio.
    
- **Migración transparente:**  
    Los procesos o datos pueden trasladarse entre distintos nodos sin que los usuarios o las aplicaciones perciban el cambio.
    

---

## **Características de los sistemas operativos distribuidos**

- **Recursos compartidos:**  
    Los recursos del sistema pueden ser utilizados por los distintos nodos, incluyendo archivos, dispositivos de entrada y salida, y capacidad de procesamiento. Esto permite distribuir la carga de trabajo y aprovechar los recursos de forma más eficiente.
    
- **Escalabilidad:**  
    Un sistema operativo distribuido puede ampliarse fácilmente añadiendo nuevos nodos, lo que le permite soportar mayores cargas de trabajo sin afectar su rendimiento. Es ideal para entornos de rápido crecimiento, como los servidores en la nube.
    
- **Tolerancia a fallos:**  
    Estos sistemas están diseñados para continuar funcionando incluso si un nodo falla. Las tareas se redistribuyen automáticamente a otros nodos, garantizando la continuidad del servicio. Esta característica es esencial en aplicaciones críticas o servicios en línea.
    
- **Concurrencia:**  
    Permiten la ejecución simultánea de múltiples procesos en diferentes nodos, lo que incrementa el rendimiento general. El sistema operativo gestiona la sincronización y comunicación entre los procesos para mantener la coherencia y la integridad de los datos.
    
- **Comunicación y coordinación:**  
    Los nodos deben intercambiar información y coordinar sus tareas a través de protocolos de comunicación, como _RPC (Remote Procedure Call)_ o el envío de mensajes. Esto asegura que las tareas se realicen de manera eficiente y sin uso excesivo de recursos.
    
- **RAID:**
    
    - **RAID 0:** Utiliza varios discos para crear un solo volumen, mejorando la velocidad.
        
    - **RAID 1:** Crea copias idénticas de los datos (espejos) para mayor seguridad.
        
    - **RAID 5:** Combina rendimiento y redundancia mediante el uso de paridad distribuida.
        

---

## **Ejemplos de sistemas operativos distribuidos**

- **Google File System (GFS)**
    
- **Apache Hadoop**
    
- **HDFS (Hadoop Distributed File System)**
    
- **PelicanHPC**
    

---

## **Tarea: Diferencias entre virtualización y sistemas operativos distribuidos**

|**Aspecto**|**Virtualización**|**Sistemas Operativos Distribuidos**|
|---|---|---|
|**Objetivo**|Permite ejecutar múltiples sistemas operativos o entornos virtuales en una sola máquina física, simulando hardware mediante máquinas virtuales.|Coordina y administra múltiples computadoras conectadas en red como si formaran un solo sistema.|
|**Nivel de abstracción**|Se enfoca en simular el hardware para que cada máquina virtual disponga de su propio sistema operativo.|Abstrae y gestiona los recursos distribuidos entre varias máquinas físicas.|
|**Gestión de recursos**|Los recursos se asignan de forma aislada a cada máquina virtual, lo que permite que funcionen de manera independiente.|Los recursos se comparten y coordinan entre los distintos nodos de la red.|
|**Transparencia**|No ofrece transparencia al usuario, ya que cada máquina virtual es independiente.|Busca ofrecer alta transparencia, de modo que el usuario no perciba la existencia de múltiples equipos.|
|**Escalabilidad**|Limitada por la capacidad del hardware físico de la máquina anfitriona.|Altamente escalable, ya que se pueden agregar más nodos a la red para incrementar la capacidad del sistema.|
|**Uso típico**|Común en servidores, entornos de desarrollo, pruebas de software y contenedores.|Utilizado en aplicaciones que requieren alto rendimiento, como big data, computación científica y sistemas en la nube.|