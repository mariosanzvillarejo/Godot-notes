## 1. Estructura general del nodo Personaje

Un personaje jugable típico en Godot 2D se compone de:

```
Personaje (CharacterBody2D)
├── AnimatedSprite2D   ← representación visual y animaciones
└── CollisionShape2D   ← forma física para detectar colisiones
```

Vamos a construirlo paso a paso, de fuera hacia dentro.

## 2. ¿Por qué `CharacterBody2D` como nodo base?

Godot ofrece varios tipos de cuerpo físico en 2D, cada uno pensado para un propósito distinto:

| Nodo              | Para qué sirve                                                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `CharacterBody2D` | Cuerpos que **tú controlas por código** con movimiento propio (jugador, enemigos que patrullan). No reacciona a fuerzas físicas automáticamente. |
| `RigidBody2D`     | Cuerpos gobernados por la **simulación física** del motor (gravedad, impulsos, rebotes) — ideal para objetos como cajas o proyectiles físicos.   |
| `StaticBody2D`    | Cuerpos que **no se mueven nunca** (suelo, paredes, plataformas fijas).                                                                          |
| `Area2D`          | No es un cuerpo físico sólido; **detecta** cuándo algo entra o sale de una zona, sin bloquear el movimiento (monedas, zonas de daño, triggers).  |
|                   |                                                                                                                                                  |

> [!tip] Por qué el jugador casi siempre es `CharacterBody2D` Un personaje jugable necesita movimiento preciso y predecible controlado por input (saltar exactamente cuando pulsas la tecla, moverse a una velocidad exacta), no el comportamiento "realista pero impredecible" de la simulación física de un `RigidBody2D`. `CharacterBody2D` te da métodos como `move_and_slide()` que gestionan colisiones con el entorno mientras mantienes tú el control total de la velocidad.

## 3. Paso a paso: crear la base del personaje

1. **Scene → New Scene**.
2. En "Elegir tipo de nodo raíz", busca y selecciona **CharacterBody2D**.
3. Renombra el nodo raíz a algo descriptivo, por ejemplo `Personaje`.
4. Guarda la escena: **Scene → Save Scene As...** → `scenes/personaje/personaje.tscn`.

## 4. Añadir el sprite y las animaciones con `AnimatedSprite2D`

### ¿Por qué `AnimatedSprite2D` y no `Sprite2D`?

- `Sprite2D` muestra **una sola imagen estática** (o un frame fijo de un spritesheet).
- `AnimatedSprite2D` está diseñado específicamente para reproducir **secuencias de animación** (correr, saltar, atacar) usando un recurso `SpriteFrames` que agrupa varias animaciones con sus fotogramas.

### Pasos para configurarlo

1. Con el nodo `Personaje` seleccionado, añade un hijo: botón **+** → busca **AnimatedSprite2D** → Crear.
2. Selecciona el nuevo nodo `AnimatedSprite2D`. En el Inspector, busca la propiedad **Sprite Frames** → despliega → **New SpriteFrames**.
3. Haz clic en el recurso SpriteFrames para abrir el panel de animación (aparece abajo, junto al panel de TileSet si lo usaste antes).
4. En el panel **SpriteFrames**, verás por defecto una animación llamada `default`. Puedes renombrarla o crear nuevas con el botón **+** de la lista de animaciones (por ejemplo `idle`, `correr`, `saltar`).
5. Con una animación seleccionada, arrastra los fotogramas (las imágenes individuales de esa animación) desde el panel FileSystem al área de fotogramas del panel SpriteFrames. Si tienes un spritesheet en vez de imágenes sueltas, usa el botón **"Add frames from a Sprite Sheet"** para recortarlo automáticamente en fotogramas.
6. Ajusta la propiedad **Speed (FPS)** de cada animación para controlar la velocidad de reproducción.
7. Marca **Loop** si quieres que la animación se repita en bucle (por ejemplo `correr`), y desmárcalo para animaciones que ocurren una sola vez (por ejemplo `saltar` o `atacar`).

> [!tip] `AnimatedSprite2D` vs `AnimationPlayer` `AnimatedSprite2D` es ideal para animaciones **frame-by-frame clásicas** tipo sprite 2D (rápido de montar, pensado exactamente para esto). `AnimationPlayer` es una herramienta más general y potente que puede animar **cualquier propiedad de cualquier nodo** (posición, escala, transparencia, incluso parámetros de shader), útil para efectos más complejos o cinemáticas. Para animaciones de sprite estándar de un personaje 2D, `AnimatedSprite2D` suele ser la opción más simple y directa.

## 5. Añadir colisión con `CollisionShape2D`

Un `CharacterBody2D` por sí solo no tiene forma física: necesita un hijo `CollisionShape2D` que le indique al motor de física qué área ocupa su cuerpo.

### Pasos

1. Con el nodo `Personaje` seleccionado, añade un hijo: botón **+** → busca **CollisionShape2D** → Crear.
2. Selecciona el nuevo `CollisionShape2D`. En el Inspector, busca la propiedad **Shape** → despliega el desplegable → elige el tipo de forma:
    - **RectangleShape2D**: rectángulo, buena opción por defecto para personajes con sprites cuadrados/rectangulares.
    - **CapsuleShape2D**: cápsula (rectángulo con extremos redondeados), muy usada para personajes humanoides porque desliza mejor por esquinas y bordes que un rectángulo puro.
    - **CircleShape2D**: círculo, útil para personajes u objetos redondos.
3. Con la forma creada, aparecerán unos "tiradores" (handles) en el viewport 2D sobre el propio sprite: arrástralos para ajustar el tamaño de la colisión hasta que cubra el cuerpo visible del personaje.
4. Alinea la posición del `CollisionShape2D` (arrastrándolo en el viewport, o ajustando su `Position` en el Inspector) para que coincida con el sprite.

> [!tip] No hagas la colisión exactamente igual al sprite Es buena práctica dejar la forma de colisión ligeramente **más pequeña** que el dibujo del sprite (sobre todo en los bordes), para evitar que el personaje se quede "enganchado" en esquinas de plataformas o paredes por un par de píxeles de más.

## 6. Configurar con qué colisiona el personaje (Layers y Mask)

Igual que con los tiles, el `CharacterBody2D` tiene sus propias propiedades de **Collision Layer** (a qué grupo pertenece el personaje) y **Collision Mask** (con qué grupos puede chocar).

### Pasos

1. Selecciona el nodo raíz `Personaje` (`CharacterBody2D`), no el `CollisionShape2D`.
2. En el Inspector, busca la sección **CharacterBody2D → Collision** (o **Node2D → Collision**, según la versión).
3. Verás dos rejillas de casillas numeradas del 1 al 32: una para **Layer** y otra para **Mask**.
4. En **Layer**, marca la casilla que represente "Jugador" (por ejemplo, la capa 1). Esto es simplemente decirle al motor "yo soy de este tipo".
5. En **Mask**, marca las casillas de todo aquello con lo que el personaje deba chocar: por ejemplo la capa "Mundo/Plataformas" (donde configuraste la physics layer de tus tiles) y la capa "Enemigos" si quieres que el jugador choque físicamente con ellos.

> [!tip] Nombrar las capas para no perderte con números En **Project Settings → General → Layer Names → 2D Physics**, puedes poner nombres descriptivos a cada número de capa (por ejemplo, la capa 1 pasa a llamarse "Jugador", la 2 "Mundo", la 3 "Enemigos"). Así, en el Inspector de cada nodo verás los nombres en vez de solo números, mucho más fácil de mantener a medida que el proyecto crece.

## 7. Resumen del árbol final

```
Personaje (CharacterBody2D)
│   Layer: Jugador
│   Mask: Mundo, Enemigos
│
├── AnimatedSprite2D
│       Sprite Frames: (idle, correr, saltar...)
│
└── CollisionShape2D
        Shape: CapsuleShape2D (ajustada al sprite)
```

Con esto tienes la base visual y física del personaje lista en el editor. El siguiente paso natural (que no cubre esta nota) sería el script de movimiento, que usaría `move_and_slide()` sobre este `CharacterBody2D` y cambiaría la animación activa del `AnimatedSprite2D` según el estado (`idle`, `correr`, `saltar`).

## Ver también

- [[5. Ciclo de vida de los nodos]]
- [[Tilesets y Tilemaps]]
- [[Construcción de niveles, escenas reutilizables, z-index y escena principal (Extra)]]
