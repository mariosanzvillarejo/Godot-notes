## 1. El problema: repetir elementos en cada nivel

Cuando haces varios niveles de un juego, es muy común que compartan elementos: los mismos bordes de pantalla, el mismo fondo, el mismo HUD, la misma cámara con los mismos límites. Si copias y pegas esos nodos dentro de cada escena de nivel, tienes un problema: si luego quieres cambiar el diseño del borde de pantalla, tienes que editarlo **en todos los niveles uno por uno**.

La solución de Godot para esto es la **instanciación de escenas**: creas el elemento repetido **una sola vez** como su propia escena independiente, y luego la "instancias" (la insertas como si fuera un nodo más) dentro de cada nivel que la necesite. Si luego editas la escena original, **todas sus instancias se actualizan automáticamente**.

> [!tip] Analogía Es como una plantilla de PowerPoint: si cambias el logo en la plantilla, se actualiza en todas las diapositivas que la usan. Cada instancia sigue pudiendo tener detalles propios (una diapositiva puede tener texto distinto), pero la base compartida se mantiene sincronizada.

## 2. Paso a paso: crear una escena reutilizable (ejemplo: bordes de pantalla)

1. Ve a **Scene → New Scene**.
2. Elige el tipo de nodo raíz adecuado (por ejemplo `Node2D` si son solo bordes visuales/de colisión, o `StaticBody2D` si necesitan colisión propia).
3. Construye dentro los nodos necesarios (por ejemplo varios `StaticBody2D` con `CollisionShape2D`, o `Sprite2D` decorativos).
4. Guarda la escena con **Scene → Save Scene As...**, en una carpeta clara, por ejemplo `scenes/comunes/bordes_pantalla/bordes_pantalla.tscn`.
5. Repite el mismo proceso para otros elementos repetidos: fondo (`fondo.tscn`), HUD (`hud.tscn`), etc.

## 3. Paso a paso: instanciar esa escena dentro de un nivel

1. Abre la escena del nivel (por ejemplo `nivel_01.tscn`).
2. Selecciona el nodo padre donde quieras insertarla (normalmente la raíz del nivel).
3. Pulsa el icono de **Instanciar escena hija** (una cadena/eslabón, al lado del botón "+" de añadir nodo) en el panel de árbol de escena.
4. Navega hasta `bordes_pantalla.tscn` y selecciónala.
5. La escena aparece como un nodo dentro del nivel, con un icono especial que indica que es una **instancia** (no un nodo creado desde cero ahí).
6. Repite este proceso en cada nivel que necesite esos mismos bordes.

> [!warning] Editar una instancia vs editar el original Puedes ajustar propiedades puntuales de una instancia concreta (por ejemplo, mover su posición dentro de ese nivel en particular) sin que afecte a las demás instancias. Pero si añades o quitas **nodos** dentro de la instancia, se recomienda hacerlo editando la escena original (`bordes_pantalla.tscn`), para que el cambio se propague a todos los niveles que la usan.

## 4. Z-Index: qué es y cómo se usa

El **Z-Index** controla el **orden de dibujado** entre nodos 2D: qué se dibuja por delante y qué por detrás, independientemente del orden en que aparezcan en el árbol de escena.

- Por defecto, todos los nodos `CanvasItem` (de donde heredan `Node2D`, `Sprite2D`, etc.) tienen `z_index = 0`.
- Un `z_index` **más alto** se dibuja **por delante** de uno más bajo.
- Puede ser negativo, para forzar algo detrás de todo lo demás (por ejemplo, un fondo).

### Cómo se configura

1. Selecciona el nodo cuyo orden de dibujado quieres cambiar.
2. En el **Inspector**, busca la sección **CanvasItem → Ordering**.
3. Ajusta el campo **Z Index** (por ejemplo, `-10` para un fondo, `10` para elementos que deban ir siempre delante como el HUD).

> [!tip] Z-Index vs orden en el árbol de nodos Sin tocar `z_index`, Godot dibuja los nodos en el orden en que aparecen en el árbol de escena (de arriba hacia abajo = de detrás hacia delante). El `z_index` te permite **saltarte** ese orden cuando lo necesitas, sin tener que reorganizar la jerarquía de nodos solo por temas visuales.

> [!warning] `z_as_relative` Por defecto, el `z_index` de un nodo hijo se suma al de su padre (`z_as_relative = true`). Si quieres que el z-index de un nodo sea absoluto, independientemente de dónde esté anidado, desactiva esa propiedad en el Inspector.

## 5. Establecer la escena principal del proyecto

Un proyecto puede tener muchas escenas (niveles, menús, etc.), pero solo una se ejecuta al pulsar "Play" en el juego completo (no la escena actual que estés editando). Esa es la **escena principal**.

### Cómo configurarla, paso a paso

1. Ve al menú **Project → Project Settings...**
2. En la ventana que se abre, ve a la pestaña **General**.
3. En la barra lateral izquierda, entra en la categoría **Application → Run**.
4. Busca la propiedad **Main Scene**.
5. Haz clic en el icono de carpeta a la derecha del campo y selecciona el archivo `.tscn` que quieras usar como punto de entrada (por ejemplo `scenes/main.tscn` o tu menú principal).

> [!tip] Diferencia entre "Play" (F5) y "Play Scene actual" (F6) El botón de reproducción principal (F5) siempre ejecuta la **Main Scene** configurada, sin importar qué escena tengas abierta en el editor. El botón de "reproducir escena actual" (F6) ejecuta únicamente la escena que tienes activa en ese momento, ideal para probar un nivel o un enemigo de forma aislada sin pasar por el menú principal cada vez.

## 6. Patrón recomendado de estructura para niveles

```
scenes/
├── comunes/
│   ├── bordes_pantalla/bordes_pantalla.tscn
│   ├── fondo/fondo.tscn
│   └── hud/hud.tscn
├── niveles/
│   ├── nivel_01/nivel_01.tscn   ← instancia bordes_pantalla, fondo y hud
│   └── nivel_02/nivel_02.tscn   ← instancia las mismas escenas comunes
└── main.tscn   ← configurado como Main Scene en Project Settings
```

Cada nivel instancia las piezas comunes en vez de duplicarlas, y `main.tscn` actúa como punto de entrada del juego (normalmente cargando el menú o el primer nivel).

## 7. Buenas prácticas

- Cualquier elemento que se repita en 2 o más niveles es candidato a convertirse en su propia escena instanciable.
- Usa `z_index` con moderación: solo cuando el orden natural del árbol de nodos no sea suficiente (por ejemplo, para forzar que el HUD esté siempre por encima de todo).
- Revisa siempre que la **Main Scene** esté configurada antes de exportar el juego; de lo contrario, al ejecutar el juego fuera del editor no sabrá qué escena cargar primero.

## Ver también

- [[Organizacion de proyecto y estructura de carpetas]]
- [[Tilesets y Tilemaps]]