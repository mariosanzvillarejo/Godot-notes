
## 1. ¿Qué es una escena principal de niveles?

Cuando un juego tiene varios niveles, no conviene meterlos todos en una única escena gigante. En su lugar, cada nivel se guarda como una escena independiente (un PackedScene), y se crea una escena principal (por ejemplo, `Main.tscn`) cuyo único trabajo es saber qué nivel toca cargar, instanciarlo dentro de sí misma y eliminarlo cuando ya no se necesita.

Esto permite, entre otras cosas, reiniciar un nivel sin tocar los demás, o pasar de un nivel a otro simplemente cambiando un número.

> [!tip] PackedScene Un PackedScene es un recurso que representa una escena completa "empaquetada": no está en el árbol de la escena todavía, pero se puede instanciar (crear una copia activa de ella) en cualquier momento con `.instantiate()`.

## 2. Declarar el array de niveles

En el script de la escena principal (nodo raíz de tipo Node2D):


```gdscript
extends Node2D

@export var niveles: Array[PackedScene]
var _nivel_actual: int = 1
var _nivel_instanciado: Node
```

- `@export var niveles: Array[PackedScene]` — un array tipado que solo acepta PackedScene. Al ser `@export`, aparecerá en el Inspector del nodo, donde se pueden arrastrar directamente los archivos `.tscn` de cada nivel (nivel 1 en la posición 0, nivel 2 en la posición 1, etc.).
- `_nivel_actual: int = 1` — guarda en qué nivel está el jugador ahora mismo. Empieza en 1 porque así se corresponde con el número de nivel "humano" (nivel 1, nivel 2...), no con el índice del array (que empieza en 0).
- `_nivel_instanciado: Node` — guarda la referencia al nodo del nivel que está actualmente en el árbol de la escena, para poder eliminarlo más adelante.

## 3. Crear el nivel al iniciar el juego


```gdscript
func _ready() -> void:
	crear_nivel(_nivel_actual)
```

- `_ready()` se ejecuta automáticamente en cuanto la escena principal entra al árbol. Aquí simplemente se le pide que cree el nivel actual, sin más lógica añadida.

## 4. La función crear_nivel()


```gdscript
func crear_nivel(numero_nivel: int):
	_nivel_instanciado = niveles[numero_nivel - 1].instantiate()
	add_child(_nivel_instanciado)
	var personajes_array := get_tree().get_nodes_in_group("personajes")
	if not personajes_array[0].personaje_muerto.is_connected(reiniciar_nivel):
		personajes_array[0].personaje_muerto.connect(reiniciar_nivel)
```

- `niveles[numero_nivel - 1]` — como el array empieza en el índice 0 pero `_nivel_actual` empieza en 1, hay que restar 1 para acceder a la posición correcta del array.
- `.instantiate()` — convierte el PackedScene (la escena "guardada") en un nodo real, activo, listo para añadirse al árbol.
- `add_child(_nivel_instanciado)` — añade ese nodo instanciado como hijo de la escena principal, con lo que pasa a formar parte del árbol de la escena y se muestra en el juego.
- `get_tree().get_nodes_in_group("personajes")` — devuelve un array con todos los nodos que pertenecen al grupo `"personajes"` (visto más abajo, en el punto 6). Como el nivel recién instanciado contiene al personaje, y este se añade a ese grupo en su propio script, aparecerá aquí justo después de instanciar el nivel.
- `personajes_array[0]` — se coge el primer (y normalmente único) personaje encontrado en el grupo.
- `personaje_muerto` — una señal personalizada definida en el script del personaje (ver punto 6), que se emite cuando el personaje muere.
- `is_connected(reiniciar_nivel)` — comprueba si esa señal ya está conectada a la función `reiniciar_nivel` antes de conectarla. Es necesario porque, si el nivel se recrea varias veces, sin esta comprobación se acabaría conectando la misma señal repetidamente, y la función `reiniciar_nivel` se ejecutaría varias veces seguidas cada vez que el personaje muriera.
- `.connect(reiniciar_nivel)` — si todavía no estaba conectada, conecta la señal `personaje_muerto` a la función `reiniciar_nivel`, de forma que, en cuanto el personaje muera, se reinicie el nivel automáticamente.

> [!warning] Por qué comprobar is_connected() Cada vez que se llama a `crear_nivel()` se instancia un personaje nuevo, con su propia señal `personaje_muerto`. Si no se comprobara `is_connected()`, no habría problema técnico en la conexión en sí (es un personaje distinto cada vez), pero sí lo hay si `reiniciar_nivel` llega a conectarse más de una vez a la misma instancia por error de lógica; por eso la comprobación es una buena práctica defensiva antes de conectar señales dinámicamente.

## 5. Eliminar y reiniciar el nivel


```gdscript
func eliminar_nivel():
	_nivel_instanciado.queue_free()

func reiniciar_nivel():
	eliminar_nivel()
	crear_nivel.call_deferred(_nivel_actual)
```

- `eliminar_nivel()` — llama a `queue_free()` sobre el nivel instanciado. Esto no borra el nodo al instante, sino que le pide a Godot que lo elimine de forma segura al final del frame actual, una vez que ha terminado de procesar todo lo demás.
- `reiniciar_nivel()` — es la función conectada a la señal `personaje_muerto`. Primero elimina el nivel actual y, a continuación, vuelve a crear el mismo nivel (`_nivel_actual` no cambia, así que se recarga el mismo).
- `crear_nivel.call_deferred(_nivel_actual)` — en vez de llamar directamente a `crear_nivel(_nivel_actual)`, se usa `call_deferred()` para posponer esa llamada hasta el final del frame actual. Esto es imprescindible aquí: como `eliminar_nivel()` acaba de pedir borrar el nivel con `queue_free()` (que también actúa al final del frame), si se creara el nuevo nivel de forma inmediata, se estaría intentando trabajar con nodos que están a punto de desaparecer, lo que puede provocar errores o comportamientos inesperados. `call_deferred()` garantiza que la creación del nuevo nivel ocurra después de que la eliminación del anterior se haya completado.

> [!tip]  queue_free() vs call_deferred() Ambos posponen una acción al final del frame, pero `queue_free()` siempre se comporta así por defecto (nunca elimina un nodo en mitad del frame), mientras que `call_deferred()` se usa para forzar ese mismo comportamiento en cualquier otra función, aquí `crear_nivel()`, y así sincronizar el orden en que ocurren las cosas.

## 6. El personaje: grupo y señal de muerte

En el script del personaje (asociado a un CharacterBody2D), hace falta añadirlo al grupo `"personajes"` y emitir la señal cuando muere:


```gdscript
add_to_group("personajes")

func _on_area_2d_body_entered(body: Node2D) -> void:
	personaje_muerto.emit()
```

- `add_to_group("personajes")` — normalmente colocado en `_ready()`, mete a este nodo dentro del grupo `"personajes"`, lo que permite localizarlo desde cualquier otro script con `get_tree().get_nodes_in_group("personajes")`, sin necesidad de guardar una referencia directa a él.
- `_on_area_2d_body_entered(body: Node2D)` — función conectada a la señal `body_entered` de un Area2D (por ejemplo, la zona de peligro o los pinchos), que se dispara cuando algo entra en esa zona.
- `personaje_muerto.emit()` — emite la señal `personaje_muerto` (debe estar declarada previamente en el script con `signal personaje_muerto`). Esta señal es la que la escena principal escucha para saber cuándo debe reiniciar el nivel.

## 7. Resumen de conceptos

|Concepto|Para qué sirve|
|---|---|
|`Array[PackedScene]` exportado|Permite arrastrar las escenas de nivel desde el Inspector, en orden|
|`.instantiate()`|Convierte un PackedScene en un nodo real, listo para añadir al árbol|
|`add_child()`|Añade un nodo instanciado como hijo, metiéndolo en el árbol de la escena|
|`get_tree().get_nodes_in_group()`|Busca todos los nodos que pertenecen a un grupo, sin guardar referencias manuales|
|`is_connected()`|Evita conectar la misma señal más de una vez por error|
|`queue_free()`|Elimina un nodo de forma segura al final del frame actual|
|`call_deferred()`|Pospone la llamada a una función hasta el final del frame, para sincronizarla con otras acciones diferidas|
|`signal` + `.emit()`|Permite que un nodo avise a otros de que ha ocurrido algo, sin que estos tengan que estar comprobándolo constantemente|