# Conmutacion de la capa de enlace de datos
Varias rededes LAN se pueden interconectar mediante puentes (Switches), estos operan en la capa de enlace de datos por lo que examinan las direcciones de esta capa para reenviar tramas. Pueden manejar paquetes IP al igual que otros tipos de paquetes, en contraste a los enrutadores que solo funcionan con protocolos para los cuales fueron diseñados. Los puentes pueden ser usados para unir varias LAN fisicas en una sola LAN virtual y tambien para volver una LAN fisca varias LAN vituales.
## Uso de los puentes
Hay varios escenarios donde los puentes son utiles:
* Interconectar diferentes LAN#  de departamentos con difenrentes necesidades entre si.
* Interconectar diferentes LAN en diferentes edificios para ahorrar dinero.
* Dividir una gran LAN en diferentes LAN individuales con servicios especificos.
* Unir dos redes LAN en una sola para poder mantener la capacidad de ambas.

Se pueden crear puentes transparentes. Mediante dos algoritmos, uno de aprendizaje hacia atras para dentener el tafico que se envia a donde no es necesario y un algoritmo de arbol de expansion para romper los ciclos ques se pueden formar cuando los switches se conectan entre si de manera no intencional.
## Puentes de aprendizaje
Pueden haber puentes para redes LAN multiderivacion o para redes LAN con cables punto a punto. 
Cada puente opera en un modo promiscuo osea que acepta cada una de las tramas que transmiten las estaciones conectadas a cada uno de sus puertos. El puente debe de decidir si va a reenviar o a desechar cada trama, esta decision se basa en la direccion de destino. Se puede implementar una tabla hash dentro del puente para representar este esquema, ya que al iniciar la tabla esta esta vacia se tiene que implementar un algoritmo de inundacion que se encarga de que el puente aprenda donde estan los destino. El algoritmo de inundacion se basa en el aprendisaje hacia atras.
El procedimiento de enrutamiento para una trama entrante depende del puerto por el que llegue y de la direccion a la cual este destinada, este procedimiento es:
1. Si el puerto para la dirección de destino es el mismo que el puerto de origen, se desecha la trama.
2. Si el puerto para la dirección y el puerto de origen son diferentes, se reenvía la trama por el puerto
de destino. 
3. Si se desconoce el puerto de destino, se recurre a la inundación y envía la trama por todos los
puertos excepto el de origen.
## Puentes con arbol de expansion
Para incrementar la confiabilidad, se pueden usar enlaces redundantes entre puentes, sin embargo, esta redundancia introduce algunos problemas adicionales, porque crea ciclos en la topología. La solución a este problema es que los puentes se comuniquen entre sí y cubran la topología existente con un árbol de expansión que llegue a todos los puentes.
Para construir el árbol de expansión, los puentes ejecutan un algoritmo distribuido, los puentes primero tienen que escoger una conexión que sea la raíz del árbol de expansión, los puentes seleccionan la conexión con el menor identificador para que sea la raíz, a continuación se construye un árbol con las rutas más cortas de la raíz a cada uno de los puentes.
## Repetidores, hubs, puentes, switches, enrutadores y puertas de enlace
### Repetidores
En la parte inferior (en la capa física) se encuentran los repetidores, estos no distinguen entre tramas, paquetes o encabezados. Ellos comprenden los símbolos que codifican bits como voltios.
### Hubs
Un hub tiene varias líneas de entrada que unen de manera eléctrica. Las tramas que llegan a cualquiera de las líneas se envían por todas las demás. Si dos tramas llegan al mismo tiempo colisionarán, al igual que en un cable coaxial. Todas las líneas que convergen en un hub deben operar a la misma velocidad. A diferencia de los repetidores, los hubs (por lo general) no amplifican las señales entrantes y están diseñados para múltiples líneas de entrada, aunque las diferencias son ligeras.
### Puentes y Switches
Estos se encuentran en la capa de enlace de datos. Un puente conecta dos o más redes LAN. Al igual que un hub, un puente moderno cuenta con múltiples puertos. A diferencia de un hub, cada puerto está aislado para ser su propio domino de colisión; si el puerto tiene una línea punto a punto full-dúplex, no se necesita el algoritmo CSMA/CD. Cuando llega una trama, el puente extrae la dirección de destino del encabezado y la busca en una tabla para averiguar a dónde debe enviar la trama. Los puentes ofrecen un desempeño muy superior al de los hubs, además el aislamiento entre los puertos del puente también significa que las líneas de entrada pueden operar a distintas velocidades, e incluso tal vez con distintos tipos de redes.
### Enrutadores
Cuando un paquete llega a un enrutador, se quita el encabezado y el terminador de la trama, y se pasa el campo de carga útil de la trama (sombreado en la figura 4-45) al software de enrutamiento. Este software usa el encabezado del paquete para elegir una línea de salida.
### Puertas de enlace
Una capa más arriba tenemos las puertas de enlace de transporte. Estos dispositivos conectan dos computadoras que utilizan diferentes protocolos de transporte orientados a conexión. La puerta de enlace de transporte puede copiar los paquetes de una conexión a la otra y darles
el formato que necesiten. Las puertas de enlace de aplicación entienden el formato y contenido de los datos; y pueden
traducir los mensajes de un formato a otro.