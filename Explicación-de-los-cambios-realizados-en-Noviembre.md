# Cambios de Noviembre
### Añadido los obstáculos en la creación del escenario y lógica asociada
La idea de este objetivo consistía en permitir al usuario introducir obstáculos en el escenario, el obstáculo sería una línea por donde el robot no podría pasar y se bloquearía al chocar con esta.

A la hora de implementar se hizo siguiendo la estructura ya hecha que usa ficheros XML, en este dichero se definiría el punto inicial y final de cada obstáculo pudiendo introducir tantos como se quiera. Para la implementación se necesito crear las siguientes clases:
* LineaObstaculo -> la clase principal del obstáculo, le representa en el programa teniendo de argumentos la coordenada inicial y la final y un método para comprobar si una coordenada está en el obstáculo, es decir, si esta chocaría.

* JPanelObstaculo -> esta clase se necesito crear para sobreescribir el método de _paint()_, en este se necesitaba concretamente el método _drawLine()_ para dibujar los obstáculos.

* MensajeBloqueoObstaculo -> clase que extiende de _MensajeSimple_, se creó para que fuera el mensaje que se envíe a las reglas cuando el robot choca contra un obstáculo. _**(Esta clase ya no se usa por el cambio en el movimiento)**_.

* EnviarMensajeAlJefePorBloqueoPorObstaculo -> esta clase que extiende de _TareaSincrona_ que pertenece al agente subordinado y sirve únicamente para enviar un _MensajeObstaculo_ al agente asignador.

Además de la creación de nuevas clases, se necesitó la creación de reglas para tratar los nuevos hechos introducidos por la lógica de los obstáculos:
* Tratamiento de bloqueo por obstáculo -> regla que pertenece al subordinado y que ejecuta la tarea de _EnviarMensajeAlJefePorBloqueoPorObstaculo_.

### Algoritmo de resolución de bloqueo de obstáculo
Cuando el robot se encuentra un obstáculo en la posición siguiente en su ruta, se para y se lanza este algoritmo. Este algoritmo es una vuelta atrás con heurística. El algoritmo funciona píxel por píxel, teniendo en cuenta por lo tanto las 8 posiciones que hay alrededor(8 píxeles/nodos). Elegirá primero el píxel que tenga mejor heurística siendo ésta la distancia a la coordenada objetivo. Esta parte de los nodos está implementado como una cola de prioridad que ordena de menor a mayor(menor más prometedor). 

El algoritmo se parará en cuanto encuentre la primera solución ya que la complejidad es exponencial y devolverá la solución como una lista de coordenadas. 

### Mejora en el movimiento de los agentes subordinados

Para la mejora del movimiento hicimos muy pocos cambios. El problema principal era que un robot iba siempre a por todas las víctimas él sólo, de modo que los demás robots estaban ociosos. Esto ocurría porque el robot asignador pedía evaluaciones de la siguiente víctima, y el robot que estaba en movimiento no contestaba hasta que llegaba a la víctima previamente asignada(al estar ya ese robot cerca de las victimas siempre obtenía la mejor evaluación y, por tanto, se hacía cargo de salvar a todas las víctimas). Esto se solucionó con dos cambios:

* Cambiando los valores de timeout para la espera de evaluaciones: redujimos estos valores de modo que si no contestaba en un tiempo reducido(entre 100ms y 1500ms) se asignaría la tarea al robot que mejor evaluación tenía por el momento.

* Robot envía evaluación en movimiento: hicimos modificaciones en el código para que el robot sea capaz de calcular la evaluación de rescatar a otra víctima mientras se está moviendo y teniendo en cuenta lo que tardará en salvar a las víctimas que ya tiene asignadas.



### Mejora del cálculo en el coste de salvar a la víctima

Al revisar cómo se realizaba el cálculo de la evaluación de rescatar una victima nos dimos cuenta de que no era eficiente ya que no tenía en cuenta las víctimas ya asignadas a ese robot ni tampoco los obstáculos que pudiera haber en el camino, así que decidimos cambiar el método de evaluación por el algoritmo de resolución de bloqueo de obstáculo. El algoritmo calcula cuántos pasos hay que dar para llegar a la víctima y si no encuentra solución es porque no ha encontrado un camino en un número de pasos asumible. Así, si no encuentra solución devolverá **Integer.MAX_VALUE** denotando que no ha encontrado forma de llegar.

Con este avance se cambió la forma de mandar el robot a la víctima: en vez de mandarlo a ciegas hasta que encuentre un obstáculo o la víctima, ahora solo se manda a un robot si es capaz de llegar a la víctima.

### Re-asignación de una víctima que no fue rescatada
Se añadió la funcionalidad de almacenar las víctimas a las que los robots no saben llegar para comprobar una vez han llegado a otra víctima si saben llegar desde esa posición, y si es así, que las añadan sus objetivos y vayan a salvarla. Para permitir esta funcionalidad se añadió la tarea _ComprobarVictimasNoAsignadas_ que se ejecutará cuando el robot llegue a una víctima y comprobará si puede llegar a alguna de las víctimas que no se pudo asignar. Este buffer de víctimas no asignadas se rellena cuando en la tarea _MandarPropuestaAlMejorParaQueRealiceObjetivo_ se comprueba que las evaluaciones de todos los subordinados son de no poder llegar a dicha víctima por lo que actualiza los hechos para que salte la regla que añadirá la víctima al buffer.

### Panel de control para parar agentes subordinados
El último cambio añadido consiste en la introducción de un panel en la pantalla de escenario que permite romper los robot subordinados, al hacerlo el robot se parará y las víctimas que tuviera añadidas se reasignarán a los demás subordinados que no estén rotos. Para permitir esta funcionalidad se ha necesitado añadir ciertos camios en varias clases, aunque el más importante se encuentra en VisorEscenarioRosace3. En el visor se ha añadido un panel con tantos botones como robots haya y se les añadió un _Listener_ para poder registrar el pulsar el robot y enviar un mensaje a las reglas del subordinado para que realice la tarea de parar al robot llamada _TareaRomperRobot_.
