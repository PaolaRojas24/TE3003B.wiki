<p align="center"> <img src="https://github.com/PaolaRojas24/TE3003B/blob/main/Images/tec_logo" width="400"/> </p>
<p align="center"> Materia: Integración de robótica y sistemas inteligentes </p>
<p align="center"> Módulo 1: Tecnologías emergentes </p>
<p align="center"> Profesor: Emmanuel Torres Rios </p>
<p align="center"> Alumno: Paola Rojas Domínguez </p>
<p align="center"> Matrícula: A01737136 </p>

<h1>Introducción</h1>

<h1>Diseño de experimento</h1>

<h2> El robot Lite 6 </h2>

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

<h2> Asignación de IP </h2>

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

<h2> Modos de control del xArm-Python-SDK </h2>

El control del robot se realiza mediante la librería oficial **xArm-Python-SDK** de UFACTORY. Esta librería permite comandar el robot a través de distintos modos de operación. Los más relevantes son:

| Modo | Descripción |
|---|---|
| **Modo 0** | Control por posición: el robot se mueve a coordenadas cartesianas absolutas |
| **Modo 1** | Control por velocidad en espacio articular |
| **Modo 2** | Control por velocidad en espacio cartesiano |

Para esta práctica se utiliza el **Modo 0**, ya que permite especificar directamente la posición X, Y, Z del efector final junto con su orientación (roll, pitch, yaw), lo cual es ideal para seguir trayectorias predefinidas extraídas de un archivo G-code.

<h2> Sistema de coordenadas y espacio de trabajo </h2>

El Lite 6 opera en un **sistema de coordenadas cartesiano**, donde el origen se encuentra en la base del robot. Las coordenadas X e Y definen el plano horizontal de trabajo, mientras que Z controla la altura del efector. La orientación del efector se define con los ángulos de Euler: roll, pitch y yaw.

Para el dibujo en papel, se define un **punto base** en el código que representa la esquina de referencia del área de dibujo dentro del espacio de trabajo del robot. Todas las coordenadas provenientes del G-code se traducen a este sistema de referencia restándolas al punto base, lo que permite mapear el plano del dibujo al espacio físico real sin necesidad de reprogramar el origen del robot.

<h2> G-code </h2>

El G-code es un lenguaje estándar de la industria CNC para describir trayectorias de mecanizado. En lugar de programar manualmente cada punto del dibujo, Inkscape genera automáticamente cientos o miles de coordenadas X-Y que describen el contorno de la figura. Esto hace que el proceso sea escalable a cualquier imagen y elimina la necesidad de calcular las trayectorias a mano. La librería `re` de Python se encarga de parsear estos archivos en tiempo de ejecución y convertir cada línea en un comando de movimiento para el robot.

<h1>Resultados</h1>
<h2>Generación del G-code con Inkscape</h2>

Para obtener las trayectorias que el robot sigue al dibujar, se utilizó el software Inkscape junto con la extensión Gcodetools. El proceso se describe a continuación.

<h3> 1. Importación y ajuste de la imagen de referencia </h3>

Se importó la imagen original de la flor a Inkscape, ajustando tanto el tamaño de la imagen como el del documento al área de dibujo deseada.

<p align="center"> <img src="https://github.com/PaolaRojas24/TE3003B/blob/main/Images/flor.jpg.jpeg" width="400"/> </p>
<p align="center"><em> Figura # Imagen de referencia utilizada como base para el dibujo. </em></p>

<h3> 2. Vectorización por colores </h3>

Se utilizó la herramienta *Vectorizar mapa de bits*, configurada en modo *Varias pasadas → Colores → 4 pasadas*. Esto genera 3 trazos vectoriales independientes, uno por cada color de la imagen, que serán la base para producir un archivo G-code distinto por capa.

<h3> 3. Generación del G-code </h3>

Los siguientes pasos se ejecutaron de forma independiente para cada trazo de color:

- *Gcodetools → Biblioteca de herramientas:* se ajustó el diámetro de la herramienta a 5.0 mm, correspondiente al grosor del marcador utilizado.
- *Gcodetools → Puntos de orientación → Modo 2 puntos:* se definieron los puntos de referencia del sistema de coordenadas, permitiendo que el G-code generado se alinee correctamente con la posición del robot.
- *Gcodetools → Trayecto a G-code:* se exportó el trazo como archivo `.ngc`.

Al finalizar este proceso se obtuvieron tres archivos: `flor1_0001.ngc`, `flor2_0001.ngc` y `flor3_0001.ngc`, cada uno correspondiente a un color del dibujo.

<h2>Programa de Python</h2>
El programa titulado <a href="https://github.com/PaolaRojas24/TE3003B/blob/main/flor_gcode.py">flor_gcode.py</a> permite al robot Lite 6 dibujar una figura bidimensional de una Flor de Fuego utilizando tres colores diferentes (verde, naranja y amarillo), interpretando trayectorias definidas en archivos G-code.

A continuación se explica el funcionamiento del código por secciones.

<h3> 1. Importación de librerías y conexión con el robot <h3>

El programa comienza importando las librerías necesarias. La más importante es `XArmAPI`, que pertenece al SDK oficial de UFACTORY y permite comunicarse con el robot a través de su dirección IP mediante una conexión de red local.

```python
import os
import sys
import time
import re

sys.path.append(os.path.join(os.path.dirname(__file__), '../../..'))

from xarm.wrapper import XArmAPI

# Configuración de IP
if len(sys.argv) >= 2:
    ip = sys.argv[1]
else:
    try:
        from configparser import ConfigParser
        parser = ConfigParser()
        parser.read('../robot.conf')
        ip = parser.get('xArm', 'ip')
    except:
        ip = input('Please input the xArm ip address:')
        if not ip:
            print('input error, exit')
            sys.exit(1)
```

Una vez establecida la conexión, se habilita el movimiento, se configura el modo 0 (control de posición) y se establece el estado operativo del robot. Esto es indispensable antes de enviar cualquier comando de movimiento.

<h3> 2. Definición de coordenadas base y posición inicial </h3>

Se definen las coordenadas del punto de referencia sobre el papel. Todos los movimientos del dibujo son relativos a este origen.

```python
base_x = 150
base_y = 320
base_z = 140

arm.set_position(x=base_x, y=base_y, z=base_z+50, roll=180, pitch=0, yaw=0, speed=100, wait=True)
```

El valor `z=base_z+50` eleva el robot 50 mm sobre el papel como posición de seguridad antes de comenzar a dibujar. La orientación `roll=180` mantiene el efector final perpendicular a la superficie.

<h3> 3. Ajuste manual de altura y cambio de color </h3>

Antes de cada color, el programa entra en un bucle interactivo que permite al operador bajar el robot incrementalmente presionando "a" en el teclado, hasta que el marcador toca el papel con la presión adecuada. Al presionar "q" se confirma la altura y comienza el dibujo.

```python
altura = 1
while x != "q":
    if x == "a": 
        arm.set_position(x=base_x, y=base_y, z=base_z - altura,
                         roll=180, pitch=0, yaw=0, speed=100, wait=True)
        altura = altura + 1
    x = input()
```

Este mecanismo se repite tres veces, una por cada color, lo que le da al operador
la oportunidad de **cambiar físicamente el marcador** entre cada etapa del dibujo.

<h3> 4. Lectura del G-code y ejecución del dibujo </h3>

El núcleo del programa es la lectura de archivos `.ngc` (formato G-code) que contienen las trayectorias de cada capa del dibujo. Para cada línea del archivo se extraen las coordenadas X e Y usando expresiones regulares, y se envían como comandos de posición al robot.

```python
with open('flor1_0001.ngc') as gcode:
    for line in gcode:
        line = line.strip()
        coord = re.findall(r'[XY].?\d+.\d+', line)

        if coord:
            xx = coord[0].split('X')[1]
            yy = coord[1].split('Y')[1]

            arm.set_position(x=base_x - float(xx),
                             y=base_y - float(yy),
                             z=base_z - altura,
                             roll=180, pitch=0, yaw=0,
                             speed=100, wait=True)
```

Las coordenadas se **restan** al punto base (`base_x - xx`) para transformar el sistema de coordenadas del G-code al sistema de referencia del robot. Este proceso se ejecuta de forma idéntica para los tres archivos: `flor1_0001.ngc` (verde), `flor2_0001.ngc` (naranja) y `flor3_0001.ngc` (amarillo).

<h3> 5. Finalización y retorno a home </h3>

Una vez completadas las tres capas, el robot regresa a su posición de home de forma segura y se desconecta.

```python
print("--- %s seconds ---" % (time.time() - start_time))
arm.set_position(x=base_x, y=base_y, z=base_z+50, roll=180, pitch=0, yaw=0, speed=100, wait=True)
print(arm.get_position(), arm.get_position(is_radian=True))
arm.set_position(x=base_x+50, y=base_y, z=base_z+50, roll=180, pitch=0, yaw=0, speed=100, wait=True)
print(arm.get_position(), arm.get_position(is_radian=True))
arm.set_position(x=base_x-50, y=base_y, z=base_z+50, roll=180, pitch=0, yaw=0, speed=100, wait=True)
print(arm.get_position(), arm.get_position(is_radian=True))

# Regresar a home
arm.move_gohome(wait=True)
arm.disconnect()
```

<h2>Evidencias</h2>

A continuación se muestra la imagen generada por el robot sobre papel:

<p align="center"> <img src="https://github.com/PaolaRojas24/TE3003B/blob/main/Images/Resultado.jpeg" width="400"/> </p>

<p align="center"><em> Figura #. Dibujo bidimensional de una Flor de Fuego trazado con tres colores (verde, naranja y amarillo) usando el robot Lite 6. </em></p>

El siguiente video muestra la ejecución completa del código, incluyendo el proceso de ajuste de altura y el cambio de marcadores entre cada color:

[Ver video en YouTube](https://youtu.be/VLPoG_BDEv0)
<h1>Conclusiones</h1>
<h1>Referencias</h1>