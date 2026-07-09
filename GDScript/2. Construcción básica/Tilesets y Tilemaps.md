## 1. Conceptos: TileSet vs TileMapLayer

Son dos cosas distintas que trabajan juntas:

- **TileSet**: es el _recurso_ que contiene la "paleta" de tiles disponibles — qué imágenes existen, cómo están recortadas, qué colisión tiene cada una, qué capas de física usan, etc. No se ve en la escena por sí mismo; es como el catálogo.
- **TileMapLayer**: es el _nodo_ que usa un TileSet para pintar el nivel. Es donde realmente colocas los tiles en el mundo.

> [!warning] `TileMap` está obsoleto desde Godot 4.3 En versiones antiguas existía un único nodo `TileMap` que contenía varias capas internamente. Desde Godot 4.3, ese nodo está deprecado en favor de `TileMapLayer`: ahora **cada capa es su propio nodo independiente** en el árbol de escena. Si sigues un tutorial viejo que hable de "TileMap" con una propiedad "Layers" en el inspector, está desactualizado: hoy en día se crea un `TileMapLayer` por cada capa que necesites (suelo, paredes, decoración...).

## 2. Paso a paso: importar un spritesheet y crear el TileSet

1. Arrastra tu imagen (spritesheet con las plataformas/tiles) a la carpeta `assets/sprites/tiles/` del panel **FileSystem**.
2. En la escena, añade un nodo **TileMapLayer** (botón "+" → busca `TileMapLayer`).
3. Con el `TileMapLayer` seleccionado, ve al panel **Inspector** → busca la propiedad **Tile Set** → despliega el desplegable → **New TileSet**.
4. Haz clic en el recurso TileSet recién creado para abrirlo. Se abrirá el panel **TileSet** en la parte inferior del editor.
5. En el panel TileSet, en la sección de la izquierda (Tile Sources), pulsa el botón **+** → **Atlas** → selecciona tu imagen del spritesheet.
6. Godot te preguntará el tamaño de cada tile (por ejemplo 16×16 o 32×32 píxeles) y **cortará automáticamente** la imagen en tiles individuales según esa medida.

> [!tip] Si tu spritesheet tiene márgenes o espaciado entre tiles Si las imágenes no están pegadas entre sí (tienen separación o bordes), selecciona la fuente del atlas y en el Inspector central ajusta **Margins** (borde exterior) y **Separation** (espacio entre tiles) para que Godot corte correctamente cada pieza.

## 3. Pintar el nivel con el TileMapLayer

1. Selecciona el nodo `TileMapLayer` en el árbol de escena.
2. En el panel inferior aparecerá la pestaña **TileMap**, con la paleta de tiles a la izquierda.
3. Elige un tile de la paleta y haz clic sobre el viewport 2D para colocarlo en la cuadrícula.
4. Usa las herramientas de la barra superior del panel: lápiz (pintar individual), rectángulo (rellenar un área) y bote de pintura (relleno por conexión), para acelerar el trabajo en áreas grandes.
5. Repite el proceso creando **un `TileMapLayer` distinto por cada capa lógica** que necesites: por ejemplo `Suelo`, `Paredes`, `Decoracion`. Esto te permite ocultar, bloquear o dar colisión a una capa sin afectar a las demás.

## 4. ¿Qué son las Physics Layers y para qué sirven?

Una **Physics Layer** dentro del TileSet es lo que le dice al motor de física "estos tiles son sólidos y pertenecen a este grupo de colisión". Sin una physics layer configurada, tus tiles son puramente visuales: el jugador los atravesará como si no existieran.

El sistema de capas de física en Godot funciona con dos conceptos complementarios en cualquier cuerpo físico (incluyendo tiles):

- **Collision Layer** ("capa de colisión"): a qué grupo(s) pertenece este objeto — "qué soy yo".
- **Collision Mask** ("máscara de colisión"): con qué grupo(s) puede chocar este objeto — "con qué detecto yo".

> [!tip] Analogía simple Imagina emisoras de radio. La **Layer** es la frecuencia en la que tú emites. La **Mask** son las frecuencias que tú escuchas. Dos objetos solo interactúan si al menos uno de ellos tiene en su Mask la Layer del otro.

### Ejemplo práctico

- El jugador (`CharacterBody2D`) tiene **Layer = 1** ("Jugador") y **Mask = 2** (detecta la capa "Mundo").
- Los tiles de plataforma tienen su physics layer en **Layer = 2** ("Mundo").
- Resultado: el jugador choca con las plataformas porque su Mask incluye la Layer del suelo. Si un enemigo tuviera Layer = 3 y el jugador no tuviera esa capa en su Mask, el jugador lo atravesaría (útil para enemigos "fantasma", por ejemplo).

## 5. Paso a paso: crear y usar una Physics Layer en el TileSet

1. Con el recurso **TileSet** seleccionado (haz clic en él desde el Inspector del `TileMapLayer`, o ábrelo desde el panel TileSet), busca en el Inspector la sección **Physics Layers**.
2. Pulsa **Add Element** para añadir una nueva capa de física.
3. Despliega esa nueva Physics Layer y configura su **Layer** y **Mask** igual que harías con cualquier `CollisionShape2D` (marca las casillas correspondientes a los números de capa que quieras usar).
4. Vuelve al panel TileSet (parte inferior), y entra en el modo **Select** (segunda herramienta de la barra superior).
5. Selecciona el/los tile(s) a los que quieras añadir colisión.
6. En el panel de propiedades del tile (a la derecha), busca la sección **Physics Layer 0** (o el número de la capa que creaste) → **Polygons** → dibuja el contorno de colisión sobre la miniatura del tile (para un tile rectangular simple, puedes generar automáticamente un rectángulo completo).
7. Repite para cada tile que deba ser sólido. Los tiles decorativos (sin colisión deseada) se dejan sin polígono.

> [!tip] La colisión se define una vez, no por cada copia No necesitas repetir este proceso cada vez que pintas el mismo tile en el nivel. La colisión se define **una sola vez en el TileSet**, y automáticamente **todas las copias** de ese tile que pintes en el `TileMapLayer` heredan esa colisión.

## 6. El TileMapLayer y su propia colisión

Además de la colisión definida por tile dentro del TileSet, el propio nodo `TileMapLayer` tiene sus propiedades de **Collision Layer** y **Collision Mask** en el Inspector (sección Physics del nodo), que determinan con qué capas del resto del juego interactúa esa capa de tiles en concreto. Debes asegurarte de que:

- La physics layer definida dentro del TileSet (paso anterior) esté activada.
- El `TileMapLayer` tenga esa misma capa habilitada en sus propiedades de nodo, para que efectivamente participe en la física del juego.

## 7. Terrenos (Terrain Sets) — mención rápida

Godot también permite configurar **Terrain Sets**, un sistema de autotiling que conecta automáticamente bordes y esquinas (por ejemplo, hierba que se conecta con tierra de forma automática según los tiles vecinos). Es una función más avanzada; para empezar, es recomendable dominar primero la pintura manual y la colisión básica antes de meterte con terrenos automáticos.

## 8. Buenas prácticas

- Usa un `TileMapLayer` por cada tipo de elemento lógico del nivel (suelo con colisión, decoración sin colisión, fondo).
- Nombra cada capa con claridad en el árbol de escena (`Suelo`, `Paredes`, `Decoracion`) en vez de dejar el nombre por defecto.
- No le des colisión a tiles puramente decorativos; ahorra cálculo de física innecesario.
- Empieza con un tamaño de tile estándar (16×16 o 32×32) y mantenlo consistente en todo el proyecto para evitar problemas de alineación.
## Ver archivo indexado:

[[Construcción de niveles, escenas reutilizables, z-index y escena principal (Extra)]] 

Para información sobre como construir usando esto