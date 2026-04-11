<h1> Arquitectura del sistema </h1>

El sistema de dibujo está compuesto por tres elementos principales que trabajan en conjunto: una computadora con el script de Python, el controlador integrado del robot Lite 6 y el brazo robótico físico. La computadora se conecta directamente al controlador mediante un cable Ethernet, sin necesidad de un router o switch intermediario. El flujo completo del experimento es el siguiente:

```
Imagen de referencia → Inkscape (vectorización) → Archivos G-code (.ngc) → Script Python → xArm-SDK → Ethernet → Lite 6 → Dibujo en papel
```
<h1> G-code </h1>

El G-code es un lenguaje estándar de la industria CNC para describir trayectorias de mecanizado. En lugar de programar manualmente cada punto del dibujo, Inkscape genera automáticamente cientos o miles de coordenadas X-Y que describen el contorno de la figura. Esto hace que el proceso sea escalable a cualquier imagen y elimina la necesidad de calcular las trayectorias a mano. La librería `re` de Python se encarga de parsear estos archivos en tiempo de ejecución y convertir cada línea en un comando de movimiento para el robot.

Un archivo `.ngc` generado por Inkscape tiene una estructura como la siguiente:


```ngc
G21
G90
G1 Z5.000000 F100.0(move to safe z)
G1 X45.230000 Y12.870000 F400.0
G1 Z-2.000000 F100.0
G1 X46.100000 Y13.420000 F400.0
G1 X47.350000 Y14.100000 F400.0
```

Cada línea representa una instrucción de movimiento. `G1` indica movimiento lineal controlado, `X` e `Y` son las coordenadas del punto destino en milímetros, `Z` controla la profundidad (si la herramienta está en contacto o elevada), y `F` es la velocidad de avance. El script de Python recorre este archivo línea por línea, extrae únicamente los valores de `X` e `Y` usando expresiones regulares, y los convierte en comandos `set_position()` para el robot.

<h1> El robot Lite 6 </h1>

El xArm Lite 6 es un brazo robótico de 6 grados de libertad fabricado por UFACTORY, orientado a aplicaciones educativas y de escritorio. Sus características más relevantes para esta práctica se resumen en la siguiente tabla:

| Parámetro | Valor |
|---|---|
| Grados de libertad | 6 |
| Alcance máximo | 440 mm |
| Carga útil | 0.6 kg |
| Repetibilidad | ±0.1 mm |
| Velocidad máxima | 180°/s |
| Comunicación | Ethernet (TCP/IP) |

<h2> El efector final </h2>

A diferencia de una herramienta de maquinado CNC donde la profundidad de corte se controla con precisión milimétrica, un marcador sobre papel requiere un contacto suave y consistente. Esto introduce dos fuentes de variación que no pueden resolverse únicamente con el código:

- **Planitud del papel:** una hoja sobre una superficie no es perfectamente plana, por lo que la altura Z necesaria para hacer contacto varía ligeramente a lo largo del área de dibujo.
- **Longitud del marcador:** cada marcador tiene una longitud ligeramente diferente, y el desgaste de la punta durante el dibujo también modifica la presión de contacto.

Por estas razones, el programa incluye un ajuste manual de altura antes de cada color: el operario baja el robot incrementalmente hasta encontrar la altura exacta en la que el marcador toca el papel con la presión adecuada. Este proceso se repite para cada uno de los tres colores, ya que cada marcador puede tener una longitud diferente.

Para esta práctica, el efector final del robot es un plumón de color sujeto mediante al extremo del brazo con un porta-plumón impreso en impresora 3D.

<h2> Sistema de coordenadas y espacio de trabajo </h2>

El Lite 6 opera en un sistema de coordenadas cartesiano, donde el origen se encuentra en la base del robot. Las coordenadas X e Y definen el plano horizontal de trabajo, mientras que Z controla la altura del efector. La orientación del efector se define con los ángulos de Euler: roll, pitch y yaw.

Para el dibujo en papel, se define un punto base en el código que representa la esquina de referencia del área de dibujo dentro del espacio de trabajo del robot. Todas las coordenadas provenientes del G-code se traducen a este sistema de referencia restándolas al punto base, lo que permite mapear el plano del dibujo al espacio físico real sin necesidad de reprogramar el origen del robot.

<h1> Asignación de IP </h1>

Al conectar la computadora directamente al robot por Ethernet, ambos dispositivos deben estar en la misma subred para poder comunicarse. El robot Lite 6 utilizado tiene la dirección IP `172.23.254.167`, por lo que la computadora se configuró manualmente con una IP estática en el mismo rango, `172.23.254.12`, con máscara de subred `255.255.255.0`, Gateway y DNS de `172.23.254.1`.

Esta configuración se realiza en los ajustes de red del sistema operativo, asignando los valores manualmente. Una vez establecida la conexión, es posible verificarla haciendo `ping` a la IP del robot desde la terminal antes de ejecutar el script.

En el código de Python, la IP del robot se puede pasar como argumento al ejecutar el programa, o bien leerla desde un archivo de configuración `robot.conf`:

```python
if len(sys.argv) >= 2:
    ip = sys.argv[1]
else:
    parser.read('../robot.conf')
    ip = parser.get('xArm', 'ip')
```

<h1> Modos de control del xArm-Python-SDK </h1>

El control del robot se realiza mediante la librería oficial xArm-Python-SDK de UFACTORY. Esta librería permite comandar el robot a través de distintos modos de operación. Los más relevantes son:

| Modo | Descripción |
|---|---|
| **Modo 0** | Control por posición: el robot se mueve a coordenadas cartesianas absolutas |
| **Modo 1** | Control por velocidad en espacio articular |
| **Modo 2** | Control por velocidad en espacio cartesiano |

Para esta práctica se utiliza el *Modo 0*, ya que permite especificar directamente la posición X, Y, Z del efector final junto con su orientación (roll, pitch, yaw), lo cual es ideal para seguir trayectorias predefinidas extraídas de un archivo G-code.