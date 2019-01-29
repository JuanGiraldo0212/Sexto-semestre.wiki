## Modelo OSI:
Es un modelo de referencia para la interconexion de sistemas abiertos OSI (Open systems interconnection), este idenfica las capas involucradas en el sistema, las funciones y responsabilidades de cada capa y las relaciones existentes entre ellas.


Acceso de las aplicaciones a los servicios de comunicacion
* Nivel de aplicacion (Inicia o acepta una peticion) 
* Nivel de presentacion (Agrega informacion de formato y codificacion al paquete)
* Nivel de sesion (Agrega informacion de flujo de trafico para saber cuando se envia el paquete)
* Nivel de transporte (Agrega informacion de control de errores, y crea los paquetes) Segmentos, puertos
* Nivel de red (Agrega al paquete informacion de direccion y secuencia) Datagramas/Paquetes Dir IP-4,6 32bits 128bits


Medio fisico de la red y las tareas relacionadas
* Nivel de enlace (Agrega informacion de comprobacion de errores y prepara los datos para la conexion fisica) Tramas/Frames Dir MAC 48 bits
* Nivel fisico (Envia los paquetes como una secuencia de bit) Bits 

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


## Pila de protocolos TCP/IP:
* Es un grupo de protocolos, que pueden utilizarse para comunicarse a travez de cualquier grupo de redes interconectadas y funciona para redes LAN y WAN.
* Significa Transmition Control Protocol/Internet Protocol.
* Es una norma independiente de la plataforma que permite conectar diferentes computadores, con distintos sistemas operativos y diferentes redes.
* Soluciona el problema de como pueden intercambiar datos dos sistemas conectados a la misma intranet, pero pertenecientes a diferentes redes fisicas.

Dentro de la arquitectura TCP/IP pueden identificarse ciertos niveles:
* Nivel de enlace (Interfaz con el nivel fisico)
* Nivel de red (Manejo y enrutamiento de DATAGRAMAS)
* Nivel de transporte (Permite el transporte confiable o no confiable de datos)
* Nivel de aplicacion (Provee los servicios de red)

### Nivel de enlace:
Se encuentra conformado por la tarjeta de red correspondiente en el computador y el software necesario para hacer el enlaze con el sistema operativo.

### Nivel de red:
Se encarga del movimiento de los paquetes a travez de la red. Los principales protocolos de esta capa son, IP, ICMP, IGMP.

* El protocolo IP es no orientado a conexion, responsable de proveer las funciones que permiten liberar un paquete desde una fuente a un destino, sobre un sistema interconectado de redes. Ip no garantiza la entrega de los datos; siempre hace su mayor esfuerzo por entregarlos al receptor, pero en el camino los paquetes pueden perderse.
* El protocolo ICMP es un protocolo de soporte que utiliza IP para transmitir informacion de control y de errores acerca de las transmisiones de paquetes IP.

### Nivel de transporte:
Proporciona un flujo de datos entre dos equipos, para el nivel superior. Asegura la confiabilidad de los datos y entre dos equipos TCP/IP. Los dos protocolos que conforma este nivel son, TCP y UDP.

* El protocolo TPC provee comunicaciones confiables, orientadas a conexion. Se establece una sesion antes de que los dispositivos puedan empezar a intercambiar datos. TCP utiliza flujo de bytes, estos flujos se dividen en segmentos TCP y son transmitidos utilizando el protocolo IP. TCP asigna un numero de secuencia a estos segmentos para lograr confiabilidad. TCP utiliza puertos logicos para indetificar aplicaciones.
* El protocolo UDP provee comunicaciones no orientadas a conexion y no garantiza la entrega de los paquetes, se utiliza un sobre para enviar la informacion y poder distingir entre multiples procesos.

### Nivel de aplicacion:
En este nivel se ejecuta el procesamiento final sobre los datos segun la operacion que se desee realizar sobre ellos. Los protocolos utilizados en este nivel son, SMTP, FTP, SNMP, Telnet.

* El protocolo Telnet permite convertir la maquina del usuario en una terminal de la maquina remota.
* El protocolo FTP define los procedimientos para la transferencia de archivos entre dos maquinas, tambien aisla el usuario de las variaciones en los sistemas de almacenamiento de archivos y por ultimo transfiere datos de forma confiable y eficiente.

## Direcciones IP:
Se utiliza la direccion IP para identificar a cada uno de los dispositivos que se encuentran en una red y tambien suministra informacion necesaria para la localizacion del equipo dentro de la misma. Despues de tener las IP se tiene que 
definir el procedimiento de enrutamiento

### Direccionamiento en internet:
Una direccion IP debe identificar a un dispositivo unico y debe de tener un formato uniforme. En la version 4 del protocolo IP la direccion esta formada por 32 bits organizados en octetos.
