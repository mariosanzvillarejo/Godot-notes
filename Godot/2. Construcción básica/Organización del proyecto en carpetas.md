## 1. ¿Por qué importa la organización desde el principio?

En Godot, todos los archivos del proyecto viven bajo `res://` (la raíz del proyecto). Un proyecto sin estructura se convierte rápido en una carpeta caótica donde no encuentras nada, sobre todo cuando el juego crece y tienes decenas de escenas, sprites, sonidos y scripts. Definir la estructura al principio evita tener que reorganizar todo a mitad de proyecto (lo cual además puede romper referencias a recursos).

> [!tip] No hay una única estructura "oficial" A diferencia de frameworks como Laravel o Angular, Godot no impone una estructura de carpetas. Lo que sigue es la convención más extendida en la comunidad y la recomendada en la documentación y por desarrolladores experimentados: separar por **tipo de contenido** en la raíz, y por **escena/feature** dentro de cada tipo.

## 2. Estructura recomendada

```
res://
├── assets/
│   ├── sprites/
│   │   ├── personaje/
│   │   ├── enemigos/
│   │   └── tiles/
│   ├── audio/
│   │   ├── musica/
│   │   └── sfx/
│   ├── fonts/
│   └── shaders/
├── scenes/
│   ├── personaje/
│   │   ├── personaje.tscn
│   │   └── personaje.gd
│   ├── enemigos/
│   │   ├── goblin/
│   │   │   ├── goblin.tscn
│   │   │   └── goblin.gd
│   │   └── esqueleto/
│   ├── niveles/
│   │   ├── nivel_01/
│   │   └── nivel_02/
│   ├── ui/
│   │   ├── menu_principal/
│   │   └── hud/
│   └── main.tscn
├── autoloads/
│   ├── game_manager.gd
│   └── audio_manager.gd
├── resources/
│   └── (archivos .tres: items, stats, etc.)
└── addons/
    └── (plugins de terceros)
```

## 3. Explicación de cada carpeta

### `assets/`

Todo el contenido "en bruto" que no es lógica de juego: imágenes, sonidos, fuentes, shaders. Se organiza por **tipo de asset**, no por escena, porque muchas veces un mismo sprite o sonido se reutiliza en varias escenas.

- `sprites/`: imágenes, spritesheets, texturas.
- `audio/`: separa `musica/` (pistas largas, ambiente) de `sfx/` (efectos cortos: saltos, disparos, golpes).
- `fonts/`: tipografías usadas en la UI.
- `shaders/`: archivos `.gdshader` si usas shaders personalizados.

### `scenes/`

El corazón del proyecto. Aquí es donde se recomienda un patrón muy importante: **una carpeta por cada escena/entidad**, y dentro de esa carpeta, el archivo `.tscn` junto a su script `.gd` correspondiente.

```
scenes/enemigos/goblin/
├── goblin.tscn
└── goblin.gd
```

> [!tip] Por qué agrupar `.tscn` y `.gd` juntos Mantener la escena y su script en la misma carpeta (en vez de tener una carpeta "scripts" separada de una carpeta "scenes") hace que todo lo relacionado con esa entidad esté junto. Si mañana borras al Goblin del juego, borras una sola carpeta y no dejas archivos huérfanos repartidos por el proyecto.

Dentro de `scenes/` se recomienda subdividir por tipo de contenido:

- `personaje/`: el jugador (normalmente solo hay uno, o pocas variantes).
- `enemigos/`: una subcarpeta por cada tipo de enemigo.
- `niveles/`: una subcarpeta por cada nivel/mundo del juego.
- `ui/`: menús, HUD, pantallas de pausa, etc.

### `autoloads/`

Scripts que se registran como **Autoload/Singleton** en Project Settings (gestores globales: puntuación, estado del juego, audio global). Se separan del resto porque no son "una entidad más", sino infraestructura que vive durante toda la partida.

### `resources/`

Archivos `.tres` (recursos personalizados de Godot, como `Resource` con `class_name` para definir ítems, estadísticas, configuraciones de habilidades, etc.) que no son ni escenas ni scripts sueltos, sino datos reutilizables.

### `addons/`

Carpeta reservada automáticamente por Godot para plugins/extensiones que instales (por ejemplo, Dialogic, GUT para tests, etc.). No hace falta crearla a mano; aparece sola al instalar un addon.

## 4. Buenas prácticas adicionales

- **Nombres en minúsculas y snake_case** para archivos y carpetas (`goblin.tscn`, no `Goblin.tscn`), evita problemas de mayúsculas/minúsculas al exportar a plataformas sensibles a esto (como Linux).
- Evita carpetas genéricas tipo "Otros" o "Varios": si algo no encaja en ningún sitio, es señal de que falta pensar mejor la categoría.
- Un proyecto pequeño no necesita todas estas carpetas desde el primer minuto; empieza simple (`assets/`, `scenes/`) y añade subcarpetas según el proyecto crece.
- Evita mover archivos usando el explorador de tu sistema operativo (fuera de Godot). Muévelos **desde el panel FileSystem del editor**, porque Godot actualiza automáticamente las referencias (`.tscn`, `.tres`) que apuntan a esos archivos. Si los mueves por fuera, esas referencias se rompen.

## 5. Guía de estilo oficial (nombres de archivos y nodos)

La documentación oficial de Godot recomienda una convención de nombres consistente en todo el proyecto:

| Elemento                    | Convención                                  | Ejemplo                                   |
| --------------------------- | ------------------------------------------- | ----------------------------------------- |
| Carpetas y archivos         | `snake_case`                                | `player_scene.tscn`, `assets/sprites/`    |
| Nodos en el árbol de escena | `PascalCase`                                | `Player`, `HealthBar`, `MainCamera`       |
| Clases (`class_name`)       | `PascalCase`                                | `class_name Enemy`                        |
| Variables y funciones       | `snake_case`                                | `var health_points`, `func take_damage()` |
| Constantes                  | `CONSTANT_CASE` (mayúsculas con guion bajo) | `const MAX_SPEED = 300`                   |
| Señales                     | `snake_case`, en pasado o como evento       | `signal health_depleted`                  |

> [!tip] Por qué separar `snake_case` para archivos de `PascalCase` para nodos Mantener los **archivos** en minúsculas evita problemas al exportar a sistemas operativos sensibles a mayúsculas (ver punto 7). Mantener los **nodos** en `PascalCase` dentro del árbol de escena sigue la misma convención que las clases integradas de Godot (`Node2D`, `CharacterBody2D`), haciendo que tu propio código se sienta consistente con el motor.

## 6. Ignorar carpetas específicas (`.gdignore`)

Si tienes una carpeta que **no** quieres que Godot escanee ni importe como parte del proyecto (por ejemplo, archivos fuente de diseño en PSD, carpetas de assets sin procesar, o una carpeta de documentación), puedes crear dentro de ella un archivo vacío llamado exactamente `.gdignore`.

### Pasos

1. En el panel **FileSystem**, entra en la carpeta que quieras excluir.
2. Crea un archivo nuevo llamado `.gdignore` (sin extensión adicional, el punto inicial es parte del nombre).
3. Puede estar completamente vacío; su sola presencia en la carpeta le indica a Godot que ignore ese directorio y todo su contenido al escanear el proyecto.

> [!warning] Diferencia con `.gitignore` `.gdignore` es exclusivo de Godot y afecta a qué escanea e importa el **editor**. `.gitignore` es de Git y afecta a qué sube tu **control de versiones**. Son archivos distintos con propósitos distintos; puedes necesitar ambos en la misma carpeta si quieres excluirla tanto del editor como del repositorio.

## 7. Sensibilidad a mayúsculas/minúsculas (case sensitivity)

Windows y macOS (por defecto) no distinguen mayúsculas de minúsculas en los nombres de archivo, pero **Linux sí**. Esto significa que un proyecto que funciona perfectamente en Windows puede romperse al exportarlo a Linux si, por ejemplo, en el código escribes `preload("res://Assets/Sprite.png")` pero el archivo real se llama `sprite.png`.

> [!warning] Prevención Usa siempre minúsculas consistentes en nombres de archivo y en las rutas que escribas en el código, para evitar este tipo de errores que solo aparecen al exportar a una plataforma distinta a la que usas para desarrollar.