# Problemas encontrados con soluciones dadas
## Repetición de salvar a la última víctima:
Se encontró un error que surgía cuando el robot salvaba a la víctimas y era que al salvar a la última reaparecía a la anterior y volvía a rehacer el camino para salvar la última víctima a una velocidad menor.
###**Solución**:
El problema residía en una regla del subordinado que se ejecutaba al final llamada _"Movimiento hacia una nueva victima tras conseguir salvar a la victima mas prioritaria"_ que producía el error, la solución fue simplemente comentar la regla ya que no se llamaba en ningún otro sitio.
## Error al exportar el fichero .jar:
Se encontró un error que ocurre cuando se intenta exportar un archivo .jar previamente creado, el error que ocurre es:  
**Class files on classpath not found or not accessible for: 'TFG/src/icaro/aplicaciones/agentes/agenteAplicacionAgteControladorSimuladorRosaceReactivo/comportamiento/AccionesSemanticasAgenteAplicacionAgteControladorSimuladorRosaceOld.java'**
###**Solución**:
Para solucionarlo hay que eliminar las clases que dice que da error, esto es porque son clases que no se usan y se usan en el classpath, en este caso habría que borrar _AccionesSemanticasAgenteAplicacionAgteControladorSimuladorRosaceOld.java_.
## Bloqueo en la ejecución de reglas:
El problema surgía cuando a un robot se le asignaban más de 2 víctimas, su hilo de reglas se bloqueaba por lo que no se le asignaría ninguna víctima más ni recibiría la orden de para cuando se le envía, es decir, no consumiría ninguna regla más porque el hilo se bloquearía.
###**Solución**:
La solución ha sido la creación de un hilo en la tarea _GeneraryEncolarObjetivoActualizarFocoNC_ cuando ejecuta _itfcompMov.moverAdestino(victima.getName(), victima.getCoordinateVictim(), velocidadCruceroPordefecto);_ con lo que pasaría a ser: 
**Thread t = new Thread(){			
 	public void run(){ 
        itfcompMov.moverAdestino(victima.getName(), victima.getCoordinateVictim(), velocidadCruceroPordefecto); 
	}
};  
t.start();**
