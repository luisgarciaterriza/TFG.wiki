# Problemas encontrados con soluciones dadas
## Repetición de salvar a la última víctima:
Se encontró un error que surgía cuando el robot salvaba a la víctimas y era que al salvar a la última reaparecía a la anterior y volvía a rehacer el camino para salvar la última víctima a una velocidad menor.
###**Solución**:
El problema residía en una regla del subordinado que se ejecutaba al final llamada _"Movimiento hacia una nueva victima tras conseguir salvar a la victima mas prioritaria"_ que producía el error, la solución fue simplemente comentar la regla ya que no se llamaba en ningún otro sitio.
