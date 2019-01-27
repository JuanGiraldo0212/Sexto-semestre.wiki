## Modelo OSI:
Es un modelo de referencia para la interconexion de sistemas abiertos OSI (Open systems interconnection), este idenfica las capas involucradas en el sistema, las funciones y responsabilidades de cada capa y las relaciones existentes entre ellas.


Acceso de las aplicaciones a los servicios de comunicacion
* Nivel de aplicacion (Inicia o acepta una peticion)
* Nivel de presentacion (Agrega informacion de formato y codificacion al paquete)
* Nivel de sesion (Agrega informacion de flujo de trafico para saber cuando se envia el paquete)
* Nivel de transporte (Agrega informacion de control de errores, y crea los paquetes)
* Nivel de red (Agrega al paquete informacion de direccion y secuencia)


Medio fisico de la red y las tareas relacionadas
* Nivel de enlace (Agrega informacion de comprobacion de errores y prepara los datos para la conexion fisica)
* Nivel fisico (Envia los paquetes como una secuencia de bit)

Cada nivel proporciona algun servicio o accion que prepara a los datos para entregarlos, los niveles estan separados entre si por interfaces, todas las peticiones pasan de un nivel a otro a travez de una interfaz.

### Nivel fisico:
Se encarga de establecer el circuito fisico para que la informacion pueda moverse a travez de el. Manipula BITS.
Especifica las caracteristicas fisicas, electricas, funcionales y procedimentales para establecer, mantener y desconectar el enlace fisico.

### Nivel de enlace:
Se encarga de proporcionar una transmision libre de errores y de realizar el acceso al medio de comunicaciones. Manipula TRAMAS. Este nivel es responsable de proporcionar las transferencia sin errores de tramas desde un equipo a otro mediante el nivel fisico. Otras funciones adicionales son, retransmision y otras formas de correccion de errores de transmision y supervision de la conexion fisica. En este nivel se habla de direcciones MAC.

### Nivel de red:
 Es responsable del direccionamiento de los mensajes y la conversion de las direcciones y nombres logicos a direcciones fisicas. Determina el enrutamiento desde el equipo origen al destino. Determina que trayectoria deben seguir los datos con base en las condiciones de la red y la prioridad del servicio. Maneja DATAGRAMAS. Aqui se habla de direcciones logicas para identificar a cada equipo en la red.

### Nivel de transporte:
Su principal responsabilidad es establecer, controlar y liberar las conexiones de transporte, las cuales son conexiones de extremo a extremo entre los sistemas de comunicaciones. Maneja los PAQUETES o SEGMENTOS.
Se encarga de proporcionar un canal de comunicaciones libre y sin errores, tambien enpaqueta y reempaqueta los paquetes mas pequeños en unos mas grandes.

### Nivel de sesion:
Establece y termina la relacion de comunicacion en una forma ordenada, aspecto que se denomina servicio de administracion de la sesion. Actua como interfaz entre el usuario y la red, coloca puntos de control en el flujo de datos y controla el dialogo entre los procesos de comunicacion.

### Nivel de presentacion:
Es el traductor de red, convierte la informacion del nivel de aplicacion a un formato intermedio y viceversa. Aqui se efectua la compresion de datos para reducir el numero de bits que necesitan transmitirse. 

### Nivel de aplicacion:
El usuario lo utiliza para su interaccion con el software y hardware subyacente en la red. 