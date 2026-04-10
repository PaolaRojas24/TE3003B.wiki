<h1> El robot Lite 6 </h1>

El **xArm Lite 6** es un brazo robótico de 6 grados de libertad fabricado por UFACTORY, orientado a aplicaciones educativas y de escritorio. Sus características más relevantes para esta práctica se resumen en la siguiente tabla:

| Parámetro | Valor |
|---|---|
| Grados de libertad | 6 |
| Alcance máximo | 440 mm |
| Carga útil | 0.6 kg |
| Repetibilidad | ±0.1 mm |
| Velocidad máxima | 180°/s |
| Comunicación | Ethernet (TCP/IP) |

Para esta práctica, el efector final es un **marcador comercial de punta de 5 mm sujeto al extremo del brazo, lo que convierte al robot en esencia en un plóter de dibujo sobre papel.

<h1> Asignación de IP </h1>

Al conectar la computadora directamente al robot por Ethernet, ambos dispositivos deben estar en la misma subred para poder comunicarse. El robot Lite 6 tiene por defecto la dirección IP `192.168.1.111`, por lo que la computadora debe configurarse manualmente con una IP estática en el mismo rango, por ejemplo `192.168.1.100`, con máscara de subred `255.255.255.0`.

Esta configuración se realiza en los ajustes de red del sistema operativo, desactivando la asignación automática (DHCP) en el adaptador Ethernet y asignando los valores manualmente. Una vez establecida la conexión, es posible verificarla haciendo `ping` a la IP del robot desde la terminal antes de ejecutar el script.

En el código de Python, la IP del robot se puede pasar como argumento al ejecutar el programa, o bien leerla desde un archivo de configuración `robot.conf`:

```python
if len(sys.argv) >= 2:
    ip = sys.argv[1]
else:
    parser.read('../robot.conf')
    ip = parser.get('xArm', 'ip')
```

<h1> Modos de control del xArm-Python-SDK </h1>

El control del robot se realiza mediante la librería oficial **xArm-Python-SDK** de UFACTORY. Esta librería permite comandar el robot a través de distintos modos de operación. Los más relevantes son:

| Modo | Descripción |
|---|---|
| **Modo 0** | Control por posición: el robot se mueve a coordenadas cartesianas absolutas |
| **Modo 1** | Control por velocidad en espacio articular |
| **Modo 2** | Control por velocidad en espacio cartesiano |

Para esta práctica se utiliza el **Modo 0**, ya que permite especificar directamente la posición X, Y, Z del efector final junto con su orientación (roll, pitch, yaw), lo cual es ideal para seguir trayectorias predefinidas extraídas de un archivo G-code.

<h1> Sistema de coordenadas y espacio de trabajo </h1>

El Lite 6 opera en un **sistema de coordenadas cartesiano**, donde el origen se encuentra en la base del robot. Las coordenadas X e Y definen el plano horizontal de trabajo, mientras que Z controla la altura del efector. La orientación del efector se define con los ángulos de Euler: roll, pitch y yaw.

Para el dibujo en papel, se define un **punto base** en el código que representa la esquina de referencia del área de dibujo dentro del espacio de trabajo del robot. Todas las coordenadas provenientes del G-code se traducen a este sistema de referencia restándolas al punto base, lo que permite mapear el plano del dibujo al espacio físico real sin necesidad de reprogramar el origen del robot.

<h1> G-code </h1>

El G-code es un lenguaje estándar de la industria CNC para describir trayectorias de mecanizado. En lugar de programar manualmente cada punto del dibujo, Inkscape genera automáticamente cientos o miles de coordenadas X-Y que describen el contorno de la figura. Esto hace que el proceso sea escalable a cualquier imagen y elimina la necesidad de calcular las trayectorias a mano. La librería `re` de Python se encarga de parsear estos archivos en tiempo de ejecución y convertir cada línea en un comando de movimiento para el robot.