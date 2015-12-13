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

### Mejora en el movimiento de los agentes subordinados

### Mejora del calculo en el coste de salvar a la víctima

### Reasignación de una víctima que no fue rescatada
Se añadió la funcionalidad de almacenar las víctimas a las que los robots no saben llegar para comprobar una vez han llegado a otra víctima si saben llegar desde esa posición, y si es así, que las añadan sus objetivos y vayan a salvarla. Para permitir esta funcionalidad se añadió la tarea _ComprobarVictimasNoAsignadas_ que se ejecutará cuando el robot llegue a una víctima y comprobará si puede llegar a alguna de las víctimas que no se pudo asignar. Este buffer de víctimas no asignadas se rellena cuando en la tarea _MandarPropuestaAlMejorParaQueRealiceObjetivo_ se comprueba que las evaluaciones de todos los subordinados son de no poder llegar a dicha víctima por lo que actualiza los hechos para que salte la regla que añadirá la víctima al buffer.

### Panel de control para parar agentes subordinados
El último cambio añadido consiste en la introducción de un panel en la pantalla de escenario que permite romper los robot subordinados, al hacerlo el robot se parará y las víctimas que tuviera añadidas se reasignarán a los demás subordinados que no estén rotos. Para permitir esta funcionalidad se ha necesitado añadir ciertos camios en varias clases, aunque el más importante se encuentra en VisorEscenarioRosace3. En el visor se ha añadido un panel con tantos botones como robots haya y se les añadió un _Listener_ para poder registrar el pulsar el robot y enviar un mensaje a las reglas del subordinado para que realice la tarea de parar al robot llamada _TareaRomperRobot_.
