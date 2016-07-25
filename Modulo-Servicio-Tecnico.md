Nuestro modulo debe encargarse de brindar interfaces a otros modulos para generar reportes y respaldar la informacion, tambien debemos encargarnos de activar el plan de contingencia a la hora de un fallo de luz, y apagar la mitas de las cajas.


### Funciones del modulo para otros modulos

- `void init_TI()` : Esta funcion sirve para inicializar los hilos y variables internas de nuestro modulo.
- `void join_TI()` : Esta funcion hace la espera de todos los hilos de nuestro modulo.
- `void encender_servicio_tecnico()´ : Usada para encender este modulo.
- `void apagar_servicio_tecnico()´ : Usada para apagar este modulo.
- `void reporteDiario(void *)` : Funcion para generar y respaldar un reporte diario.
- `void reporteSemanal(void *)` : Funcion para generar y respaldar un reporte semanal.


### Funciones internal del modulo

- `static void * servicioTecnico(void *)` : Funcion principal de nuestro modulo, usada en nuestro hilo.
- `static int nosVolvimosLocos()` : Funcion usada para simular la ida de luz, teniendo un chance de 5% de que se vaya la luz cada vez que es llamada, y retorna el estado actual de la luz (o servicio electrico).
- `static int llamarACorpoelec()` : Funcion usada para simular la vuelta del servicio electrico, teniendo un chance de 80% de que llegue la luz, tambien retorna el estaco actual del servicio electrico.
