Apuntes sobre los conceptos necesarios para programar un control de personaje 2D genérico (gravedad, salto, movimiento lateral y animación), independientemente del juego concreto en el que se use.

## 1. `delta`: por qué el juego debe ir igual en cualquier ordenador

`delta` es el tiempo, en segundos, transcurrido desde el fotograma anterior. Es el mismo concepto que `Time.deltaTime` en Unity.

Los ordenadores no dibujan todos los fotogramas a la misma velocidad: un PC potente puede llegar a 144 FPS, uno modesto puede quedarse en 30. Si mueves o aceleras algo una cantidad fija en cada fotograma **sin** tener esto en cuenta, el juego iría más rápido en el ordenador más potente y más lento en el más flojo — el mismo personaje llegaría a sitios distintos en el mismo tiempo real según el hardware.

Multiplicando cualquier cambio de posición o velocidad por `delta`, ese cambio queda expresado en "cantidad por segundo real", y el resultado final es el mismo sin importar los FPS:


```gdscript
velocity += get_gravity() * delta
```

Aquí, `get_gravity()` es una aceleración (cuánto debería aumentar la velocidad **cada segundo**). Que se puede cambiar en los ajustes del proyecto, en el apartado 2D. Multiplicarla por `delta` la convierte en "cuánto debe aumentar la velocidad en este fotograma concreto", que es justo lo que hace falta para sumarla correctamente a `velocity` que es una propiedad de los nodos de godot como CharacterBody2D.

## 2. `velocity`: la propiedad central del movimiento

`velocity` es una propiedad que trae ya integrada `CharacterBody2D`. Es de tipo `Vector2`, una estructura que guarda **dos valores a la vez**: `velocity.x` (velocidad horizontal) y `velocity.y` (velocidad vertical). Toda la lógica de movimiento de un personaje 2D gira en torno a modificar estos dos valores; quien realmente mueve al personaje usando ese dato es `move_and_slide()` (punto 6).

## 3. `_process(delta)` vs `_physics_process(delta)`

Godot separa la actualización por fotograma en dos funciones incorporadas distintas, con propósitos diferentes:

|Función|Frecuencia|Para qué se usa|
|---|---|---|
|`_process(delta)`|Variable, ligada a los FPS reales de renderizado|Lógica puramente visual: UI, contadores en pantalla, cosas que no interactúan con física|
|`_physics_process(delta)`|Fija (normalmente 60 veces/segundo), sincronizada con el motor de física|Movimiento, gravedad, salto, colisiones — todo lo que use `velocity` o `move_and_slide()`|

> [!warning] Por qué el movimiento va en `_physics_process`, no en `_process` El motor de física de Godot avanza a un ritmo fijo, independiente de los FPS de dibujado. Si mueves al personaje dentro de `_process()`, el movimiento quedaría desincronizado con las comprobaciones de colisión y física, provocando temblores o comportamiento inconsistente. Por eso `_physics_process()` existe como función separada: garantiza que el movimiento se calcule exactamente al mismo ritmo que la física.

Cuando no necesitas hacer nada en `_process()`, puede quedar vacía usando `pass` — una instrucción que le dice a Godot "esta función no hace nada, y está bien que esté vacía" (GDScript no permite dejar una función completamente en blanco).

Ambas son funciones, así que se declaran como tal:

```gdscript
func _physics_process(delta):
	pass

func _process(delta):
	pass
```
## 4. Referencias a otros nodos con `@export`


```gdscript
@export var animacion: AnimatedSprite2D
```

Para que el script de movimiento pueda cambiar animaciones, necesita una referencia al nodo `AnimatedSprite2D` del personaje. `@export` hace que ese campo aparezca en el **Inspector** de Godot, para que arrastres ahí el nodo correspondiente a mano, en vez de tener que escribir su ruta en código. El tipo indicado (`AnimatedSprite2D`) asegura que solo puedas arrastrar un nodo de ese tipo concreto. (El `AnimatedSprite2D` es el hijo del  `CharacterBody2D`)

## 5. Gravedad, salto y movimiento lateral

### Gravedad


```gdscript
velocity += get_gravity() * delta
```

`get_gravity()` devuelve la gravedad configurada globalmente en `Project Settings → Physics → 2D → Default Gravity`, como un `Vector2`. Usar esta función (en vez de escribir un número a mano) permite ajustar la gravedad de todo el proyecto desde un único sitio, y que todos los personajes que la usen se actualicen automáticamente. Se **suma** (`+=`) a la velocidad actual para que la caída se acelere progresivamente, como una caída real, en vez de mantenerse a velocidad constante.

### Salto

```gdscript
if Input.is_action_just_pressed("ui_accept") and is_on_floor():
    velocity.y += _velocidad_salto
```

- `Input.is_action_just_pressed(...)` comprueba si una acción de entrada (configurada en `Project Settings → Input Map`) se acaba de pulsar **en este fotograma**, no si se mantiene pulsada.
- `is_on_floor()` es una función incorporada de `CharacterBody2D` que devuelve `true` si el personaje está tocando el suelo. Combinarla con el salto evita saltos en el aire.
- El valor de salto es **negativo** porque en Godot el eje Y crece hacia abajo: un valor negativo en `velocity.y` mueve al personaje hacia arriba.

### Movimiento lateral

```gdscript
# Variables
var _velocidad:float = 100.0
var _velocidad_salto:float = -350.0
```

```gdscript
if Input.is_action_pressed("ui_right"):
    velocity.x = _velocidad
    animacion.flip_h = true
elif Input.is_action_pressed("ui_left"):
    velocity.x = -_velocidad
    animacion.flip_h = false
else:
    velocity.x = 0
```

- `Input.is_action_pressed(...)` (sin "just") comprueba si la tecla se mantiene pulsada en ese fotograma.
- `flip_h` es una propiedad de `AnimatedSprite2D` que invierte el sprite en el eje X, para reutilizar la misma animación de "correr" mirando a la izquierda o a la derecha sin dibujar dos versiones distintas.
- El `else` final detiene el movimiento en seco en cuanto se sueltan ambas teclas.

> [!tip] Alternativa más limpia: `Input.get_axis()` En vez de tres bloques `if/elif/else` para izquierda/derecha, Godot ofrece `Input.get_axis("ui_left", "ui_right")`, que devuelve directamente `-1`, `0` o `1` según lo que esté pulsado. Simplifica el código a una sola línea: `velocity.x = Input.get_axis("ui_left", "ui_right") * _velocidad`. Es una mejora habitual una vez entiendes bien la lógica manual con `if`.

## 6. `move_and_slide()`

Es la función que **aplica realmente** el movimiento usando el valor actual de `velocity`, gestionando además las colisiones con el entorno: si el personaje choca contra una pared o el suelo, ajusta el movimiento para que **deslice** a lo largo de la superficie en vez de atravesarla o quedar bloqueado en seco. Sin llamarla, cambiar `velocity` no movería al personaje — `velocity` solo guarda el dato, `move_and_slide()` es quien lo ejecuta. Debe llamarse siempre dentro de `_physics_process()`, nunca en `_process()`.

## 7. Animación según el estado del personaje

```gdscript
# Referencia a otros nodos
@export var animacion: AnimatedSprite2D
```

Necesitamos una referencia al animador del personaje, esta línea de código creará una nueva variable en el inspector del `CharacterBody2D`, una que habrá que rellenar con el tipo de dato especificado, aunque se puede optar por colocar `Node` para no restringir el tipo de dato

```gdscript
if !is_on_floor():
    animacion.play("saltar")
elif velocity.x != 0:
    animacion.play("correr")
else:
    animacion.play("idle")
```

Es una pequeña "máquina de estados" evaluada por prioridad, de arriba abajo:

1. Si no está en el suelo → animación de salto (tiene prioridad sobre cualquier otra cosa).
2. Si está en el suelo pero se mueve lateralmente → animación de correr.
3. Si no se cumple ninguna de las anteriores → animación de reposo (`idle`).

`animacion.play("nombre")` cambia la animación activa del `AnimatedSprite2D` a la indicada, usando los nombres definidos en el panel **SpriteFrames**.

> [!tip] `is_on_floor()`: Es una función integrada de godot que detecta si el personaje está tocando el suelo automáticamente

## 8. Otras propiedades útiles de `CharacterBody2D` para controles genéricos

- **`slide_on_ceiling`**: controla si el personaje desliza al chocar contra un techo en vez de detenerse en seco. Suele interesar activarlo (`true`) para que el salto se sienta más natural al golpear un techo inclinado o una esquina.
- **`floor_max_angle`**: el ángulo máximo de una superficie para que Godot la siga considerando "suelo" (y por tanto, permita saltar sobre ella). Útil para rampas.
- **`up_direction`**: qué dirección considera el motor como "arriba" a efectos de `is_on_floor()`. Por defecto es `Vector2.UP`, pero se puede cambiar para juegos con gravedad distinta a la vertical estándar.

## 9. Algo que suele faltar en un control básico: variables tipadas y exportadas para ajustar sin tocar código

El script usa `_velocidad` y `_velocidad_salto` como variables fijas en el código. Una mejora habitual para un control genérico y reutilizable es convertirlas en `@export`, para poder ajustar la sensación del personaje (más rápido, salto más alto) directamente desde el Inspector, sin reabrir el script cada vez:


```gdscript
@export var velocidad: float = 100.0
@export var velocidad_salto: float = -350.0
```

## 10. `Area2D`: detectar sin chocar (trigger)

### ¿Qué es y qué lo diferencia de un `CollisionShape2D` normal?

`Area2D` es un nodo que define una **zona del espacio 2D**, no un cuerpo físico sólido. Se parece a `CharacterBody2D` o `StaticBody2D` en que necesita una forma de colisión para funcionar, pero con una diferencia clave: **no bloquea el movimiento de nada**. Cualquier cuerpo que entre en esa zona simplemente la atraviesa como si no estuviera, pero `Area2D` **se entera** de que ha entrado (y de cuándo sale), y avisa mediante señales.

Es, en otras palabras, lo que en otros motores (como Unity) se llama un **trigger**: un volumen que detecta pero no colisiona físicamente.

### ¿Qué necesita para funcionar?

Igual que cualquier cuerpo físico, un `Area2D` por sí solo no tiene forma; necesita un nodo hijo **`CollisionShape2D`** (con su `Shape` configurado: rectángulo, círculo, cápsula...) que defina el área exacta que va a vigilar. Sin ese hijo, el `Area2D` no detecta nada porque no tiene ninguna forma que comprobar.

```
Pincho (Area2D)
└── CollisionShape2D   ← define la forma de la zona peligrosa
```

En el caso de Gate Seeker, esta funcionalidad la integramos directamente dentro de los sprites del suelo.
### ¿Para qué se usa normalmente?

Cualquier situación donde necesites saber "¿algo ha entrado aquí?" sin que ese algo choque físicamente contra nada:

- **Pinchos / zonas de daño**: detectan cuándo el personaje entra y le hacen daño o lo matan, pero no actúan como una pared sólida.
- **Monedas / objetos recolectables**: detectan cuándo el personaje pasa por encima y se recogen, desapareciendo del nivel.
- **Zonas de disparo de eventos**: activar una cinemática, abrir una puerta, cambiar de nivel, etc., al entrar en una zona concreta.

### Layers y Mask en un `Area2D`

El mismo sistema de Layers/Mask que se usa en `CharacterBody2D` o en los tiles se aplica aquí, pero con un matiz importante para el caso de un trigger:

- **Layer**: a qué grupo pertenece esta área (por ejemplo, "Peligro" para un pincho).
- **Mask**: qué capas puede **detectar**. Aquí es donde está el punto clave que mencionas: como un `Area2D` **no tiene física real** (no empuja ni bloquea nada), generalmente su Mask debe apuntar a la capa de **aquello con lo que no te interesa que exista colisión física, pero sí detección** — normalmente la capa del jugador. No hace falta (ni tiene sentido) que un `Area2D` tenga en su Mask la capa del "Mundo/Plataformas", porque no va a chocar contra el suelo ni las paredes; solo le interesa detectar al personaje (o a lo que sea relevante, como proyectiles).

> [!tip] Resumen práctico Configura la Mask del `Area2D` marcando únicamente la(s) capa(s) de los cuerpos que quieres detectar (normalmente "Jugador"), y no te preocupes por las capas del entorno físico: el `Area2D` las ignora igualmente, ya que nunca colisiona de verdad con nada. Se le puede comparar con un trigger en unity

## 11. Conectar la señal de un `Area2D` con el script del personaje

Cuando algo entra en un `Area2D`, este emite señales como `body_entered` (cuando entra un cuerpo físico, como `CharacterBody2D` o `StaticBody2D`) o `area_entered` (cuando entra otro `Area2D`). Hay dos formas de conectar esa señal a una función:

### Forma 1: desde el editor (rápida, visual)

1. Selecciona el nodo `Area2D` en el árbol de escena.
2. Ve al panel **Node** (normalmente al lado del Inspector) → pestaña **Signals**.
3. Busca la señal `body_entered(body: Node2D)` en la lista.
4. Haz **doble clic** sobre ella (o clic derecho → Connect...).
5. En el diálogo que aparece, elige el nodo al que se conectará (normalmente el nodo raíz del script, `Personaje`), y pulsa **Connect**.
6. Godot genera automáticamente en el script una función vacía llamada `_on_area_2d_body_entered(body: Node2D)`, siguiendo la convención `_on_<nodo>_<señal>` ya vista en [[Señales (signals)]], lista para que rellenes su contenido.

### Forma 2: por código (la que usa el script que planteas)

En vez de conectar desde el editor, se puede hacer exactamente lo mismo escribiendo la conexión a mano en `_ready()`. Para ello, primero necesitas una referencia al nodo `Area2D`, exactamente igual que se hizo con `animacion`:


```gdscript
@export var area2d: Area2D
```

Y luego, dentro de `_ready()`, conectas manualmente la señal a una función tuya:


```gdscript
func _ready():
    area2d.body_entered.connect(_on_area_2d_body_entered)
```

- `area2d.body_entered` accede a la señal `body_entered` de ese nodo concreto.
- `.connect(_on_area_2d_body_entered)` la conecta a la función indicada — se pasa el **nombre de la función sin paréntesis**, porque no la estás llamando ahora mismo, solo le estás diciendo a Godot "ejecuta esta función cuando la señal se dispare".

Después, defines la función que reacciona a la señal, con la misma firma que exige `body_entered` (recibe el cuerpo que ha entrado):


```gdscript
func _on_area_2d_body_entered(body: Node2D) -> void:
    print("muerto")
```

> [!tip] ¿Cuál de las dos formas usar? Ambas conectan exactamente la misma señal a la misma función; el resultado final es idéntico. La diferencia es solo **dónde queda documentada la conexión**: conectar desde el editor es más rápido para prototipar, pero la conexión queda "oculta" (hay que abrir la pestaña Signals del nodo para saber que existe). Conectarla por código en `_ready()`, como hace este script, dependencia queda completamente visible con solo leer el script, lo cual es preferible en proyectos que piensas mantener o que otra persona (o tú mismo, dentro de unos meses) tendrá que leer.

> [!warning] `body` vs `area` `body_entered` se dispara cuando entra un **cuerpo físico** (`CharacterBody2D`, `StaticBody2D`, `RigidBody2D`). Si lo que quieres detectar es la entrada de **otro `Area2D`** (por ejemplo, el hitbox de un arma contra el hitbox de un enemigo), la señal correspondiente es `area_entered`, con su propia función `_on_area_2d_area_entered(area: Area2D)`. No se pueden mezclar: un `Area2D` configurado para detectar cuerpos no disparará `body_entered` si lo que entra es otro `Area2D`, y viceversa.

## 12. `Muerte`: Truco para la muerte

```gdscript
var _muerto: bool = false

func _physics_process(delta): # Explicar la diferencia entre esta y _process
	if _muerto:
		return
		
func _on_area_2d_body_entered(body: Node2D) -> void:
	animacion.material = material_rojo
	_muerto = true
	animacion.stop()
```

Paramos las animaciones, y cuando muerto sea verdadero, al poner la condición dentro del `_physics_process(delta)` al ser verdadero no seguirá ejecutando la función y todo se detendrá