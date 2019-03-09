# La capa de red
La capa de red se encarga de llevar los paquetes todo el camino, desde el origen hasta el destino. Para llegar al destino tal vez sea necesario realizar muchos saltos en el camino por enrutadores intermedios. La capa de red es la capa más baja que maneja la transmisión de extremo a extremo. La capa de red debe conocer la topología de la red y elegir las rutas apropiadas incluso para redes más grandes. También debe tener cuidado al escoger las rutas para no sobrecargar algunas de las líneas de comunicación y los enrutadores, y dejar inactivos a otros.
## Aspectos de diseño de la capa de red
### Conmutacion de paquetes y envio
Un host que desea enviar un paquete lo transmite al enrutador más cercano, ya sea en su propia LAN o a través de un enlace punto a punto que va al ISP. El paquete se almacena ahí hasta que haya llegado por completo y el enlace haya terminado su procesamiento mediante la comprobación de la suma de verificación. Después se reenvía al siguiente enrutador de la ruta hasta que llega al host de destino, en donde se entrega. Este mecanismo se denomina conmutación de almacenamiento y envío.
### Servicios proporcionados a la capa de transporte
Hay que diseñar los servicios de manera cuidadosa, con los siguientes objetivos
en mente:
1. Los servicios deben ser independientes de la tecnología del enrutador.
2. La capa de transporte debe estar aislada de la cantidad, tipo y topología de los enrutadores presentes.
3. Las direcciones de red disponibles para la capa de transporte deben usar un plan de numeración
uniforme, incluso a través de redes LAN y WAN.

La discusión se centra en determinar si la capa de red debe proporcionar un servicio orientado a conexión o un servicio sin conexión.
Un bando (representado por la comunidad de Internet) declara que la tarea de los enrutadores es mover paquetes de un lado a otro, y nada más.
El otro bando (representado por las compañías telefónicas) argumenta que la red debe proporcionar un servicio confiable, orientado a conexión.
Sin embargo, desde los días de la ARPANET y la Internet
en sus inicios, la popularidad de las capas de red sin conexión ha aumentado en forma considerable. Ahora el protocolo IP es un símbolo constante de éxito.
## Tunelizacion
La tunelización se utiliza mucho para conectar hosts y redes aisladas mediante el uso de otras redes. La red que resulta se denomina red superpuesta (overlay), ya que realmente está superpuesta sobre la red base. Implementar un protocolo de red con una nueva característica es un motivo común. La desventaja de la tunelización es que no se puede llegar a ninguno
de los hosts en la red que se tuneliza debido a que los paquetes no pueden escapar a mitad del túnel. Sin embargo, esta limitación de los túneles se convierte en una ventaja gracias a las redes VPN. Una VPN es simplemente una red superpuesta
que se utiliza para proporcionar una medida de seguridad.
## Enrutamiento entre redes
