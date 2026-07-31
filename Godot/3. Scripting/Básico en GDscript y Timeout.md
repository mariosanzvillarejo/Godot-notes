# Apuntes básicos: explicación del script de ejemplo

Este script mezcla varios conceptos fundamentales de GDScript. Vamos línea por línea.

## 1. Variables con tipo


```gdscript
var velocidad: int = 10
var dinero: float = 2.5
var saludo: String = "Hello World"
var verdadero: bool = false
var fruta1: int = 12
var fruta2: int = 1
```

- `var` declara una variable.
- `: int`, `: float`, `: String`, `: bool` son **anotaciones de tipo**. Le dicen al editor (y a Godot) qué tipo de dato va a guardar esa variable, de forma explícita.
- `int` → número entero (`10`, `12`, `1`, sin decimales).
- `float` → número decimal (`2.5`).
- `String` → texto, siempre entre comillas (`"Hello World"`).
- `bool` → valor de verdad, solo puede ser `true` o `false`.

> [!tip] ¿Por qué tipar las variables? Con el tipo indicado, el editor te avisa si intentas meter un dato equivocado (por ejemplo, `velocidad: int = "hola"` daría error al instante) y te da autocompletado más preciso. Es una buena costumbre desde el principio.

Estas variables están declaradas **fuera de cualquier función**, a nivel de todo el script. Eso las convierte en **variables de instancia**: cualquier función dentro de este mismo script puede leerlas y modificarlas sin necesidad de pasarlas como parámetro (como se ve en `funcion()`, que usa `velocidad` y `verdadero` directamente).

## 2. Variable sin tipo


```gdscript
var sin_tipo = 23
```

Aquí no se indica el tipo con `:`. Godot lo **infiere** automáticamente a partir del valor asignado (en este caso, sabe que es un `int` porque `23` es un entero), pero no queda escrito explícitamente en el código. Es tipado dinámico: funciona igual, pero es menos legible y el editor tiene menos información de antemano.

> [!tip] Alternativa recomendada Si quieres que Godot infiera el tipo pero quede constancia en el código, existe una tercera forma: `var sin_tipo := 23` (con `:=`). Es equivalente a tipar explícitamente `int`, pero sin tener que escribir el nombre del tipo tú mismo.

## 3. `func _ready():`


```gdscript
func _ready():
    funcion()
    print(sumar_fruta(fruta1, fruta2))
```

`_ready()` es una **función incorporada** (built-in) de Godot. No la llamas tú manualmente: el motor la ejecuta automáticamente **una vez**, cuando el nodo y todos sus hijos ya están completamente listos en el árbol de escena. Es el lugar típico donde arrancar la lógica inicial de un script.

Dentro de `_ready()`, este script hace dos cosas:

1. **Llama a `funcion()`**: ejecuta el código definido más abajo en esa función.
2. **Llama a `sumar_fruta(fruta1, fruta2)` y muestra el resultado con `print()`**: primero se ejecuta `sumar_fruta`, que devuelve un valor, y ese valor devuelto es lo que `print()` termina mostrando por consola.

> [!tip] Orden de ejecución Aunque `funcion()` esté escrita en el código _antes_ que `sumar_fruta()`, dentro de `_ready()` se ejecuta primero lo que estrictamente esté en la primera línea (`funcion()`), y después la segunda línea (`print(sumar_fruta(...))`). El orden en que se **llaman** las funciones desde `_ready()` es el que manda, no el orden en que están **declaradas** en el archivo.

## 4. `print()`

`print()` es una función incorporada de GDScript que muestra un valor en la consola de salida (panel "Output" en Godot). Se usa muchísimo para depurar y comprobar que el código hace lo que esperas.

## 5. `func funcion():` — declarar una función propia


```gdscript
func funcion():
    print(velocidad)

    if verdadero:
        print("Verdadero")
        verdadero == false
    else:
        print("falso")
        verdadero == true
```

`func nombre():` declara una función tuya, distinta de las incorporadas como `_ready()`. Esta no lleva parámetros ni tipo de retorno indicado, así que no espera ningún dato de entrada y no devuelve nada explícitamente (equivale a `-> void`).

Dentro de `funcion()`:

- `print(velocidad)` muestra el valor de la variable de instancia `velocidad` (10), a la que se accede directamente porque está declarada a nivel de todo el script.
- Después viene una estructura condicional `if / else`.

### La estructura `if / else`


```gdscript
if verdadero:
    print("Verdadero")
    verdadero == false
else:
    print("falso")
    verdadero == true
```

- `if verdadero:` comprueba si la variable `verdadero` es `true`. Como se declaró como `var verdadero: bool = false`, la condición es falsa, así que **no** entra en el bloque del `if`, y en su lugar ejecuta el bloque del `else`.
- La identación (los espacios/tabulaciones) es lo que en GDScript define qué líneas pertenecen a cada bloque. No hay llaves `{}` como en otros lenguajes: el bloque `if` es todo lo indentado justo debajo de la línea `if`, y lo mismo para `else`.

> [!warning] Bug importante: `==` no es lo mismo que `=` Las líneas `verdadero == false` y `verdadero == true` **no cambian el valor** de la variable. `==` es el operador de **comparación** ("¿es igual a...?"), no de asignación. Esa línea simplemente calcula si `verdadero` es igual a `false` (o a `true`) y **descarta el resultado**, sin guardarlo en ningún sitio, porque no hay ningún `if` ni variable que recoja ese resultado.
> 
> Para **asignar** un nuevo valor a la variable, se necesita un solo signo igual:
> 
> gdscript
> 
> ```gdscript
> verdadero = false
> verdadero = true
> ```
> 
> Tal como está escrito ahora, cada vez que llames a `funcion()`, `verdadero` seguirá siendo siempre `false`, y por tanto siempre entrará por el `else` e imprimirá `"falso"`.

## 6. `func sumar_fruta(f1, f2) -> int:` — función con parámetros y retorno


```gdscript
func sumar_fruta(f1, f2) -> int:
    var fruta_total: int = f1 + f2
    return fruta_total
```

- `f1` y `f2` son **parámetros**: valores que la función recibe desde fuera cuando se la llama (en este caso, se le pasan `fruta1` y `fruta2` desde `_ready()`).
- `-> int` indica el **tipo de retorno**: esta función siempre devuelve un número entero.
- Dentro de la función se declara `fruta_total`, una **variable local**: solo existe mientras se ejecuta `sumar_fruta()`, y desaparece al terminar. No es accesible desde ninguna otra función del script (a diferencia de `velocidad` o `verdadero`, que sí son de instancia).
- `return fruta_total` termina la función y "devuelve" ese valor a quien la haya llamado. Por eso, en `_ready()`, `print(sumar_fruta(fruta1, fruta2))` puede mostrar directamente el resultado: `sumar_fruta(12, 1)` devuelve `13`, y eso es lo que se imprime.

> [!tip] Parámetros sin tipar A diferencia de las variables del principio del script, `f1` y `f2` no llevan anotación de tipo (`f1: int`). Funciona igual, pero sería más seguro escribir `func sumar_fruta(f1: int, f2: int) -> int:` para que el editor avise si algún día se llama a la función con algo que no sea un número.

## 7. Resumen de conceptos usados en este script

|Concepto|Dónde aparece|
|---|---|
|Variables tipadas|`velocidad`, `dinero`, `saludo`, `verdadero`, `fruta1`, `fruta2`|
|Variable sin tipo (inferida)|`sin_tipo`|
|Función incorporada (built-in)|`_ready()`|
|Función propia sin parámetros ni retorno|`funcion()`|
|Función propia con parámetros y retorno|`sumar_fruta(f1, f2) -> int`|
|Estructura condicional|`if / else`|
|Variable local vs de instancia|`fruta_total` (local) vs `velocidad` (instancia)|
|`print()` para depurar|Varias líneas|
|Operador de comparación vs asignación|`==` (bug) vs `=` (correcto)|

## Ver también

- [[1. Variables y Tipos]]
- [[2. Funciones]]
- [[5. Ciclo de vida de los nodos]]]

## (Extra) Temporizador


```gdscript
await get_tree().create_timer(0.5).timeout
```
