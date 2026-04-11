Trabajar con xArm-Python-SDK me hizo entender que una buena API es precisamente una capa de abstracción que oculta la comunicación TCP/IP y el controlador interno, exponiéndote solo los comandos necesarios para tu tarea.

El comando más importante que usé fue `set_position()`, al que simplemente le indicas a dónde quieres que vaya el efector final en coordenadas X, Y, Z y con qué orientación. El robot se encarga del resto: calcular los ángulos de cada articulación, planear la trayectoria y ejecutar el movimiento. Esto se conoce como cinemática inversa, y el hecho de que la librería la resuelva de forma transparente me parece una de las cosas más poderosas del SDK.

También entendí la importancia de la secuencia de inicialización. No basta con conectarse al robot; es necesario habilitarlo, asignarle un modo de operación y definir su estado antes de enviar cualquier movimiento. En particular, el *Modo 0* (control por posición cartesiana) fue la elección correcta para esta práctica porque nos permite trabajar directamente en el espacio físico del dibujo, sin tener que pensar en ángulos articulares.

Sin embargo, la práctica también me mostró las limitaciones del control en lazo abierto: el ajuste manual de altura antes de cada color evidencia que el robot no tiene retroalimentación del entorno. En un sistema más sofisticado, sensores de fuerza en el efector resolverían esto automáticamente.

En general, siento que esta práctica me dio una comprensión mucho más concreta
de lo que significa programar un robot colaborativo: no es solo mover un brazo,
sino entender el sistema de coordenadas, la comunicación, los modos de operación
y las limitaciones físicas del hardware.

---

La definición de digital twin vista en clase, compuesta por entidades físicas, virtuales y sus interacciones, fue más entendible después de hacer la práctica. Antes de ejecutar nuestro código en el robot real, habría sido muy útil poder probarlo en el entorno simulado del software UFactory Studio que replica el comportamiento cinemático del Lite 6 virtualmente. Por ejemplo, si lo hubieramos usado desde el inicio, podríamos haber validado que todas las trayectorias del G-code se mantienen dentro del espacio de trabajo del robot, sin generar colisiones ni movimientos inesperados.  Esto habría ahorrado tiempo de ajuste y reducido el riesgo de dañar el robot o el efector.

En una línea de ensamblaje industrial, este enfoque se vuelve indispensable: simular virtualmente la secuencia de tareas, los movimientos del cobot y las zonas compartidas con el operario humano permite optimizar el proceso antes de cualquier implementación física. Para esta práctica habría bastado un digital twin básico, pero en entornos más complejos lo ideal sería un cognitive digital twin capaz de anticipar problemas y adaptarse a situaciones nuevas de forma autónoma.

---

En conclusión, esta práctica me dejó con una idea más clara de sobre como trabajar con un cobot, sobre qué es un gemelo digital y su utilidad para desarrollar cualquier proceso robótico de forma segura y eficiente. Además, pude aprender sobre la API para trabajar con el Lite 6 de forma dinámica.