
## 1. ¿Qué es un shader?

Un shader es un pequeño programa que le dice a la tarjeta gráfica **cómo dibujar** algo, píxel a píxel (o vértice a vértice), en vez de limitarse a mostrar la textura tal cual. Con un shader puedes cambiar colores, aplicar transparencias, distorsionar, animar efectos visuales, etc., sin tener que editar la imagen original.

En Godot, un shader se aplica a través de un recurso llamado **`ShaderMaterial`**: el `ShaderMaterial` es el "contenedor" que se asigna a un nodo (por ejemplo, a un `Sprite2D` o `AnimatedSprite2D`), y dentro de ese `ShaderMaterial` va el propio código del shader.

> [!tip] Tipos de shader Godot tiene distintos tipos de shader según qué vayas a dibujar: `spatial` (para 3D), `canvas_item` (para todo lo 2D: sprites, controles de UI, etc.) y `particles`. Para este efecto, al trabajar en 2D con un `AnimatedSprite2D`, se usa **`canvas_item`**.

## 2. Paso a paso: crear el `ShaderMaterial` desde el Inspector

Partiendo de la variable exportada:

gdscript

```gdscript
@export var material_rojo: ShaderMaterial
```

Como esta línea está en el script que tiene asignado el `CharacterBody2D` (el personaje), el campo **Material Rojo** aparecerá en el **Inspector del propio nodo `CharacterBody2D`**, aunque el material se vaya a aplicar visualmente sobre el sprite (`animacion`), como se ve más abajo.

1. Selecciona el nodo `Personaje` (`CharacterBody2D`) en el árbol de escena.
2. En el **Inspector**, busca el campo **Material Rojo** (el nombre que Godot genera automáticamente a partir de `material_rojo`).
3. Haz clic en el desplegable de ese campo → **New ShaderMaterial**.
4. Haz clic en el recurso `ShaderMaterial` recién creado para abrirlo y ver sus propiedades.
5. Dentro de él, busca la propiedad **Shader** → despliega el desplegable → **New Shader**.
6. Godot te pedirá elegir el tipo de shader. Confirma como shader normal (`canvas_item` es el que corresponde automáticamente a nodos 2D como este).
7. Haz clic en el recurso Shader recién creado para abrir el **editor de shaders**, que aparece en un panel similar al editor de scripts.

## 3. Escribir el shader básico

Dentro del editor de shaders, escribe algo como esto:

glsl

```glsl
shader_type canvas_item;

void fragment() {
    vec4 color_textura = texture(TEXTURE, UV);
    COLOR = vec4(1.0, 0.0, 0.0, color_textura.a);
}
```

### Explicación línea a línea

- `shader_type canvas_item;` — obligatoria como primera línea; le dice a Godot que este shader es para elementos 2D (`CanvasItem`), no para 3D ni partículas.
- `void fragment()` — es una función especial que Godot ejecuta **una vez por cada píxel** que se va a dibujar del sprite. Aquí es donde decides el color final de ese píxel.
- `texture(TEXTURE, UV)` — obtiene el color original del sprite en ese píxel concreto. `TEXTURE` es una variable incorporada que representa la textura del sprite (la imagen del personaje), y `UV` son las coordenadas de ese píxel dentro de la textura (de 0 a 1).
- `color_textura.a` — el **canal alfa** (transparencia) del píxel original. Guardarlo y reutilizarlo es importante: si no lo haces, las partes transparentes del sprite (el fondo recortado alrededor del personaje) dejarían de ser transparentes y se verían como un cuadrado rojo sólido.
- `COLOR = vec4(1.0, 0.0, 0.0, color_textura.a);` — `COLOR` es la variable de salida: el color final que se dibuja en pantalla para ese píxel. `vec4(r, g, b, a)` son los cuatro componentes: rojo al máximo (`1.0`), verde y azul a cero, y la transparencia (`a`) igual a la original, para conservar la silueta exacta del sprite.

> [!tip] Resultado visual Este shader convierte toda la silueta visible del sprite en rojo puro, sin alterar su forma ni su transparencia — el efecto clásico de "flash rojo" al recibir daño que se ve en muchísimos juegos 2D.

## 4. Aplicar el material al recibir daño

Con el `ShaderMaterial` ya creado y asignado en el Inspector, el script solo necesita asignarlo al `material` del sprite en el momento adecuado — en este caso, cuando el `Area2D` de los pinchos detecta al personaje (visto en [[Controles basicos de personaje 2D]]):

gdscript

```gdscript
@export var material_rojo: ShaderMaterial

func _on_area_2d_body_entered(body: Node2D) -> void:
    animacion.material = material_rojo
```

- `animacion` es la referencia al `AnimatedSprite2D`, ya vista en apuntes anteriores.
- `material` es una propiedad que tiene cualquier `CanvasItem` (de donde hereda `AnimatedSprite2D`): el material que se usa para dibujarlo. Asignarle `material_rojo` hace que, a partir de ese instante, el sprite se dibuje usando el shader en vez de su apariencia normal.

## 5. Importante: quitar el material después de un tiempo

Si solo asignas el material y nunca lo retiras, el personaje se quedará **rojo para siempre**, ya que nada en el código actual revierte el cambio. Para que el efecto sea temporal (como se pretende: "rojo unos segundos"), hay que **volver a poner el material a `null`** pasado ese tiempo, para que el sprite recupere su apariencia por defecto (sin ningún shader aplicado).

gdscript

```gdscript
@export var material_rojo: ShaderMaterial

func _on_area_2d_body_entered(body: Node2D) -> void:
    animacion.material = material_rojo
    await get_tree().create_timer(1.0).timeout
    animacion.material = null
```

- `get_tree().create_timer(1.0)` crea un temporizador de un solo uso que dura 1 segundo, sin necesidad de añadir un nodo `Timer` a la escena.
- `await ... .timeout` pausa la ejecución de esta función hasta que ese temporizador termine (concepto ya visto en [[Señales (signals)]]: `await` esperando a una señal).
- `animacion.material = null` quita el material asignado. Al quedar sin ningún `ShaderMaterial`, el `AnimatedSprite2D` vuelve a dibujarse con su comportamiento por defecto (su textura normal, sin ninguna alteración de color).

> [!warning] Por qué no basta con "esperar a que pase" `material` es una propiedad que se queda como la dejes hasta que algo la cambie explícitamente; Godot no la revierte solo porque haya pasado un rato. Si se te olvida el `animacion.material = null`, el personaje se quedará rojo de forma permanente la primera vez que toque un pincho, incluso aunque ya no esté recibiendo daño.

## 6. Resumen de conceptos

|Concepto|Para qué sirve|
|---|---|
|`ShaderMaterial`|Recurso que contiene un shader y se asigna a un nodo `CanvasItem`|
|`shader_type canvas_item`|Indica que el shader es para elementos 2D|
|`fragment()`|Función que calcula el color de cada píxel dibujado|
|`TEXTURE`, `UV`|Variables incorporadas: textura original y coordenadas del píxel|
|`COLOR`|Variable de salida: color final que se dibuja|
|`nodo.material = recurso`|Aplica un `ShaderMaterial` a un nodo en tiempo de ejecución|
|`nodo.material = null`|Quita el material aplicado, devolviendo la apariencia por defecto|
|`get_tree().create_timer(segundos)` + `await`|Esperar un tiempo determinado sin bloquear el resto del juego|