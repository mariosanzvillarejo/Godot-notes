## 1. ¿Qué es el Input Map?

El **Input Map** es el sistema de Godot que traduce teclas, botones de mando o clics de ratón concretos en **nombres de acción abstractos** (por ejemplo, `"mover_derecha"`), para que tu código no tenga que preguntar "¿se ha pulsado la tecla D?" sino "¿se ha activado la acción mover_derecha?". Esto tiene una ventaja enorme: si un jugador quiere remapear sus controles, o si quieres soportar teclado y mando a la vez, solo tocas el Input Map, sin tocar el código de movimiento.

De hecho, ya usaste este sistema en los apuntes anteriores sin crearlo tú mismo: `"ui_accept"`, `"ui_right"`, `"ui_left"` son acciones que **Godot trae predefinidas** por defecto para prototipar rápido.

## 2. Paso a paso: añadir una acción propia desde el editor

1. Ve al menú **Project → Project Settings...**
2. En la ventana que se abre, ve a la pestaña **Input Map** (en la parte superior, junto a "General").
3. En el campo de texto de arriba ("Add New Action"), escribe el nombre de tu acción, por ejemplo `mover_derecha`, y pulsa **Add** (o Enter).
4. La acción aparece en la lista, sin ningún evento asociado todavía. Pulsa el icono **+** a la derecha de esa acción para añadirle un evento (una tecla, botón de mando o botón de ratón).
5. Se abre una ventana pidiendo que pulses la tecla/botón que quieras asignar (por ejemplo, la tecla `D`). Pulsa la tecla deseada y confirma con **OK**.
6. Puedes repetir el paso 4 para añadir **varios** eventos a la misma acción (por ejemplo, tanto `D` como la flecha derecha del teclado, o un botón de mando), de forma que cualquiera de ellos dispare la misma acción.

> [!tip] Convención de nombres para tus propias acciones Se recomienda crear tus propias acciones con nombres descriptivos de tu juego (`mover_derecha`, `mover_izquierda`, `saltar`, `interactuar`) en vez de depender siempre de las acciones `ui_*` predefinidas, que están pensadas originalmente para menús e interfaces, no para el gameplay. Así evitas además que un cambio futuro en un menú afecte sin querer al movimiento del personaje.

## 3. Usar la acción en código

Una vez creada, se usa exactamente igual que las acciones `ui_*` que ya conoces:


```gdscript
if Input.is_action_pressed("mover_derecha"):
    velocity.x = _velocidad
```

- `Input.is_action_pressed("nombre")`: `true` mientras la tecla/botón se mantiene pulsado.
- `Input.is_action_just_pressed("nombre")`: `true` solo en el fotograma exacto en que se pulsó.
- `Input.is_action_just_released("nombre")`: `true` solo en el fotograma exacto en que se soltó.

## 4. El problema: mismas teclas (WASD), distinto comportamiento según el nivel

Planteas un caso muy habitual: en un nivel, WASD mueve al **personaje**; en otro nivel (por ejemplo una sección de exploración libre de cámara), las mismas teclas WASD deben mover la **cámara**, no al personaje. Las acciones del Input Map (`mover_derecha`, etc.) siguen siendo las mismas — lo que cambia es **quién reacciona** a ellas.

### Opción recomendada: una variable de "modo" que decide qué hacer con el input

Esta es la solución más simple, más robusta y la que se usa habitualmente en proyectos reales: **no tocas el Input Map en absoluto**. En su lugar, guardas en algún sitio accesible (el propio personaje, o mejor, un Autoload como `GameManager`) una variable que indique el modo actual, y decides en el código de cada nodo si debe "escuchar" ese input o ignorarlo.


```gdscript
# personaje.gd
enum Modo { CONTROLAR_PERSONAJE, CONTROLAR_CAMARA }

@export var modo_actual: Modo = Modo.CONTROLAR_PERSONAJE

func _physics_process(delta):
    if modo_actual != Modo.CONTROLAR_PERSONAJE:
        return  # el personaje ignora el input mientras no le toque

    if Input.is_action_pressed("mover_derecha"):
        velocity.x = _velocidad
    elif Input.is_action_pressed("mover_izquierda"):
        velocity.x = -_velocidad
    else:
        velocity.x = 0

    move_and_slide()
```


```gdscript
# camara.gd
@export var personaje: Node2D  # referencia al script del personaje, para leer su modo

func _process(delta):
    if personaje.modo_actual != personaje.Modo.CONTROLAR_CAMARA:
        return  # la cámara ignora el input mientras no le toque

    if Input.is_action_pressed("mover_derecha"):
        position.x += 200 * delta
    elif Input.is_action_pressed("mover_izquierda"):
        position.x -= 200 * delta
```

Para cambiar de modo (por ejemplo, al entrar en una zona concreta del nivel), simplemente cambias la variable desde cualquier otro script:


```gdscript
personaje.modo_actual = personaje.Modo.CONTROLAR_CAMARA
```

> [!tip] Por qué esta es la forma recomendada Es explícita (se ve claramente en el código qué controla qué en cada momento), no depende de manipular el estado global del Input Map, y es fácil de depurar con un simple `print(modo_actual)`. Además, escala bien: si mañana añades un tercer modo (por ejemplo, un vehículo), solo añades un valor más al `enum`.

## 5. Opción alternativa: desactivar la acción a nivel de Input Map por código

Si de verdad necesitas que una acción **deje de dispararse en absoluto** para todo el juego (no solo que un nodo la ignore), Godot permite manipular el Input Map en tiempo de ejecución con el singleton `InputMap`.


```gdscript
# Guardamos los eventos de la acción antes de borrarlos, para poder restaurarlos luego
var _eventos_guardados: Array = []

func desactivar_accion(nombre_accion: String) -> void:
    _eventos_guardados = InputMap.action_get_events(nombre_accion)
    InputMap.action_erase_events(nombre_accion)

func reactivar_accion(nombre_accion: String) -> void:
    for evento in _eventos_guardados:
        InputMap.action_add_event(nombre_accion, evento)
```

- `InputMap.action_get_events("nombre")` devuelve la lista de eventos (teclas, botones) asignados a esa acción, para poder guardarlos antes de borrar nada.
- `InputMap.action_erase_events("nombre")` elimina **todos** los eventos asociados a esa acción, dejándola sin ninguna tecla que la dispare — a efectos prácticos, "desactivada".
- `InputMap.action_add_event("nombre", evento)` vuelve a añadir un evento concreto a la acción, para reactivarla.

> [!warning] Por qué esta opción es más delicada Manipular el Input Map afecta a **todo el juego por igual**: si desactivas `"mover_derecha"`, ningún nodo podrá usarla mientras esté desactivada, no solo el personaje. Además, existe un problema conocido de Godot: si borras los eventos de una acción **en el mismo fotograma** en que esa tecla se acaba de pulsar, `Input.is_action_pressed()` puede devolver `true` de forma inesperada justo ese fotograma. Por eso, para el caso que planteas (misma tecla, distinto nodo receptor), la Opción 1 (variable de modo) es más segura y la que se recomienda en la práctica; reserva esta opción para casos donde de verdad quieras bloquear una acción por completo (por ejemplo, desactivar el "pausar" mientras se reproduce una cinemática).

## 6. Resumen de conceptos

|Concepto|Para qué sirve|
|---|---|
|Input Map (Project Settings)|Traducir teclas/botones físicos en nombres de acción abstractos|
|`Input.is_action_pressed()`|Saber si una acción se mantiene pulsada|
|`Input.is_action_just_pressed()`|Saber si una acción se acaba de pulsar en este fotograma|
|Variable de "modo" (`enum`)|Decidir en código quién reacciona al input, sin tocar el Input Map|
|`InputMap.action_erase_events()` / `action_add_event()`|Desactivar/reactivar una acción para todo el juego a la vez|

## Ver también

- [[CharacterBody2D. Personaje de plataformas script de movimiento]]