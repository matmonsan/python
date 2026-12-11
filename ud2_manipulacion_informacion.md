---
title: "UD2: Manipulación de información"
description: "<strong>Módulo:</strong> Programación y Automatización en Sistemas Informáticos y en Red <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
[⌂ Volver al inicio](index.md)

## Índice

1. [Introducción y objetivos](#1-introducción-y-objetivos)
2. [Entrada y salida](#2-entrada-y-salida)
   - [Actividades 2](#actividades-2)
3. [Ficheros](#3-ficheros)
   - [Actividades 3](#actividades-3)
4. [Controladores de eventos](#4-controladores-de-eventos)
   - [Actividades 4](#actividades-4)
5. [Expresiones regulares](#5-expresiones-regulares)
   - [Actividades 5](#actividades-5)
6. [Documentación y recursos](#6-documentación-y-recursos)

---

## 1. Introducción y objetivos

[⬆ Volver al índice](#índice)

En la unidad 1 se trabajaron las estructuras (`@dataclass`), los arrays, las cadenas, las listas y el resto de colecciones de Python, además de `input()`, `print()` y el uso de `with open(...)` como ejemplo de `finally`. Esta unidad no repite esos contenidos: se centra en la entrada y salida, los ficheros, los controladores de eventos y las expresiones regulares.

| Ya visto en la UD1 | Qué se añade en la UD2 |
| --- | --- |
| `print()`, `input()` y `:.2f` | Parámetros de `print()`, especificaciones de formato completas, argumentos de línea de órdenes y flujos estándar. |
| `open()` dentro de `try`/`finally` y `with` | Modos de acceso, lectura y escritura completas, rutas con `pathlib`, ficheros CSV y JSON. |
| Funciones como bloques reutilizables | Funciones como valores: *callbacks* y controladores de eventos. |
| Métodos básicos de `str` | Expresiones regulares con el módulo `re`. |

### Objetivos de aprendizaje

Al terminar la unidad serás capaz de:

- Presentar información con formato y recibir datos desde la línea de órdenes.
- Abrir, leer, escribir y cerrar ficheros eligiendo el modo de acceso adecuado.
- Guardar y recuperar datos estructurados en CSV y JSON.
- Asociar funciones a eventos y escribir controladores de eventos.
- Validar y extraer información de un texto con expresiones regulares.

---

## 2. Entrada y salida

[⬆ Volver al índice](#índice)

Casi todos los programas siguen el mismo esquema: reciben datos (entrada), hacen algo con ellos y muestran un resultado (salida). En la UD1 ya usaste las dos herramientas básicas:

- `input()` para pedir un dato al usuario por teclado.
- `print()` para mostrar un resultado en la pantalla.

En este apartado aprenderás a sacar más partido a `print()`, a mostrar los resultados bien ordenados y a dar datos a un programa sin usar `input()`.

### 2.1 Más opciones de `print()`

Hasta ahora has usado `print()` así:

```python
print("Hola", "Ada")
```

```text
Hola Ada
```

Fíjate en dos cosas que `print()` hace sin que se lo pidas:

1. Pone un espacio entre cada valor (entre `"Hola"` y `"Ada"`).
2. Al terminar, salta a la línea siguiente.

Las dos cosas se pueden cambiar con dos parámetros: `sep` y `end`. Se escriben dentro de los paréntesis, después de los valores, con la forma `nombre=valor`.

#### `sep`: qué se pone entre los valores

`sep` (de separador) indica qué texto se coloca entre un valor y el siguiente. Si no lo escribes, vale `" "` (un espacio).

```python
print("192", "168", "1", "10")
print("192", "168", "1", "10", sep=".")
print("ana", "luis", "berta", sep=", ")
print("a", "b", "c", sep="")
```

```text
192 168 1 10
192.168.1.10
ana, luis, berta
abc
```

En la última línea, `sep=""` (una cadena vacía) hace que los valores salgan pegados.

#### `end`: qué se pone al final

`end` indica qué texto se escribe al terminar. Si no lo escribes, vale `"\n"`, que es el salto de línea. Si lo cambias, el siguiente `print()` continúa en la misma línea:

```python
print("Cargando", end="")
print("...", end="")
print(" hecho")
```

```text
Cargando... hecho
```

Es útil, por ejemplo, para mostrar varios valores de un bucle en una sola línea:

```python
for numero in range(1, 6):
    print(numero, end=" ")
print()   # un print() vacío solo salta de línea
```

```text
1 2 3 4 5
```

#### Resumen

| Parámetro | Valor si no lo escribes | Para qué sirve |
| --- | --- | --- |
| `sep` | `" "` (un espacio) | Texto que se pone entre los valores. |
| `end` | `"\n"` (salto de línea) | Texto que se pone al final. |

### 2.2 Mostrar los datos con formato

En la UD1 viste las cadenas formateadas (las que empiezan por `f`) y el formato `:.2f` para mostrar dos decimales:

```python
precio = 12.5
print(f"Precio: {precio:.2f} €")
```

```text
Precio: 12.50 €
```

Lo que va después de los dos puntos `:` dentro de las llaves se llama especificación de formato. Le dice a Python cómo mostrar el valor, sin cambiar el valor guardado en la variable. Además de los decimales, permite controlar la anchura, la alineación y otras cosas. Las vemos una a una.

En los ejemplos se ponen corchetes `[` `]` alrededor del valor solo para que se vea dónde empiezan y acaban los espacios.

#### Anchura

Un número después de los dos puntos indica cuántos caracteres debe ocupar como mínimo el valor. Si el valor es más corto, se rellena con espacios:

```python
print(f"[{'pan':10}]")
print(f"[{25:10}]")
```

```text
[pan       ]
[        25]
```

`'pan'` ocupa 3 caracteres y se le añaden 7 espacios hasta llegar a 10. Si no se indica la alineación, Python usa una por defecto según el tipo de dato:

| Tipo de dato | Alineación por defecto |
| --- | --- |
| Texto (`str`) | Izquierda |
| Números (`int`, `float`) | Derecha |

#### Alineación

Antes de la anchura se puede poner un símbolo para elegir dónde se coloca el valor:

| Símbolo | Alineación | Ejemplo | Resultado |
| --- | --- | --- | --- |
| `<` | Izquierda | `f"[{'pan':<10}]"` | `[pan       ]` |
| `>` | Derecha | `f"[{'pan':>10}]"` | `[       pan]` |
| `^` | Centro | `f"[{'pan':^10}]"` | `[   pan    ]` |

Una forma de recordarlo: el símbolo apunta hacia el lado al que se pega el texto.

#### Relleno

Por defecto el hueco se rellena con espacios. Para usar otro carácter, se escribe justo antes del símbolo de alineación:

```python
print(f"{'MENÚ':*^20}")
print(f"{'Total':.<15}{'25 €':.>10}")
```

```text
********MENÚ********
Total................25 €
```

#### Decimales y anchura juntos

Se pueden combinar: primero la anchura y después los decimales. `:8.2f` significa "ocupa 8 caracteres y muestra 2 decimales":

```python
print(f"[{3.14159:8.2f}]")
print(f"[{120.5:8.2f}]")
```

```text
[    3.14]
[  120.50]
```

Así los números quedan alineados por la coma decimal, uno debajo de otro.

#### Ceros a la izquierda

Si la anchura empieza por `0`, el hueco se rellena con ceros. La `d` indica que es un número entero:

```python
print(f"{7:03d}")
print(f"Fichero_{42:05d}.log")
```

```text
007
Fichero_00042.log
```

#### Separador de miles y porcentaje

```python
print(f"{1234567:,}")      # una coma cada tres cifras
print(f"{0.256:.1%}")      # multiplica por 100 y añade %
```

```text
1,234,567
25.6%
```

#### Binario, octal y hexadecimal

Muy útil en redes y sistemas. `b` muestra el número en binario, `o` en octal y `x` en hexadecimal:

```python
print(f"{255:b}")     # binario
print(f"{255:o}")     # octal
print(f"{255:x}")     # hexadecimal
print(f"{10:08b}")    # binario con 8 cifras, rellenando con ceros
```

```text
11111111
377
ff
00001010
```

#### Resumen de formatos

| Formato | Qué hace | Ejemplo | Resultado |
| --- | --- | --- | --- |
| `:10` | Ocupa al menos 10 caracteres | `f"{'pan':10}"` | `pan` y 7 espacios |
| `:<10` `:>10` `:^10` | Alinea a la izquierda, derecha o centro | `f"{'pan':>10}"` | 7 espacios y `pan` |
| `:*^10` | Centra rellenando con `*` | `f"{'pan':*^10}"` | `***pan****` |
| `:.2f` | Dos decimales | `f"{3.14159:.2f}"` | `3.14` |
| `:8.2f` | 8 caracteres y dos decimales | `f"{3.14159:8.2f}"` | 4 espacios y `3.14` |
| `:03d` | Entero con ceros a la izquierda | `f"{7:03d}"` | `007` |
| `:,` | Separador de miles | `f"{1234567:,}"` | `1,234,567` |
| `:.1%` | Porcentaje con un decimal | `f"{0.256:.1%}"` | `25.6%` |
| `:b` `:o` `:x` | Binario, octal, hexadecimal | `f"{255:x}"` | `ff` |

#### Ejemplo: una tabla bien alineada

Con estos formatos se pueden mostrar datos en columnas. Cada columna usa siempre la misma anchura, tanto en la cabecera como en las filas:

```python
print(f"{'Servicio':<10}{'Puerto':>8}")
print("-" * 18)
print(f"{'ssh':<10}{22:>8}")
print(f"{'http':<10}{80:>8}")
print(f"{'https':<10}{443:>8}")
```

```text
Servicio    Puerto
------------------
ssh             22
http            80
https          443
```

La primera columna mide 10 caracteres y está alineada a la izquierda (los textos se leen mejor así). La segunda mide 8 y está alineada a la derecha (los números se comparan mejor así). `"-" * 18` repite el guion 18 veces, que es la suma de las dos anchuras.

### 2.3 Dar datos a un programa al ejecutarlo

Hasta ahora, cuando un programa necesitaba un dato, lo pedía con `input()` y esperaba a que el usuario lo escribiera. Hay otra forma: escribir los datos en la terminal a la vez que se lanza el programa. Se llaman argumentos de la línea de órdenes y los usan casi todas las órdenes del sistema. Por ejemplo, en `ping 8.8.8.8`, el texto `8.8.8.8` es un argumento de la orden `ping`.

Esto es muy práctico en administración de sistemas, porque un programa que no hace preguntas se puede ejecutar de forma automática, por ejemplo cada noche.

#### Cómo ejecutar un programa con argumentos

Abre la terminal de Visual Studio Code (menú Terminal > Nuevo terminal), colócate en la carpeta del programa y escribe `python`, el nombre del fichero y, separados por espacios, los argumentos:

```text
python saludo.py Ada 3
```

Aquí `Ada` y `3` son los dos argumentos. En Linux puede que tengas que escribir `python3` en lugar de `python`.

#### Leer los argumentos: `sys.argv`

Dentro del programa, los argumentos están en una lista llamada `sys.argv`. Para usarla hay que importar el módulo `sys` al principio. Este programa solo muestra lo que contiene la lista:

```python
# ver_argumentos.py
import sys

print(sys.argv)
```

```text
python ver_argumentos.py Ada 3
['ver_argumentos.py', 'Ada', '3']
```

Fíjate en tres cosas:

1. La posición `0` no es un argumento: es el nombre del programa. El primer argumento está en `sys.argv[1]`, el segundo en `sys.argv[2]`, etc.
2. Todos los argumentos son cadenas, igual que lo que devuelve `input()`. El `3` llega como `'3'` y, para usarlo como número, hay que convertirlo con `int()`.
3. `len(sys.argv)` dice cuántos elementos hay. Como el nombre del programa también cuenta, con dos argumentos vale `3`.

#### Un ejemplo completo

```python
# saludo.py
import sys

nombre = sys.argv[1]
veces = int(sys.argv[2])

for _ in range(veces):
    print(f"Hola, {nombre}")
```

```text
python saludo.py Ada 3
Hola, Ada
Hola, Ada
Hola, Ada
```

#### Comprobar que se han escrito los argumentos

Si se ejecuta `python saludo.py` sin argumentos, `sys.argv` solo contiene `['saludo.py']` y `sys.argv[1]` provoca un `IndexError`. Lo correcto es comprobar antes cuántos argumentos hay y, si faltan, explicar cómo se usa el programa y terminar:

```python
# saludo.py
import sys

if len(sys.argv) != 3:
    print("Uso: python saludo.py NOMBRE VECES")
    sys.exit(1)

nombre = sys.argv[1]
veces = int(sys.argv[2])

for _ in range(veces):
    print(f"Hola, {nombre}")
```

```text
python saludo.py
Uso: python saludo.py NOMBRE VECES
```

`sys.exit()` termina el programa en ese momento, sin ejecutar nada más. El número entre paréntesis es el código de salida, un aviso que el programa deja al sistema operativo al terminar:

| Código | Significado |
| --- | --- |
| `0` | Todo ha ido bien. Es el valor que se usa si el programa termina normalmente. |
| Otro número (normalmente `1`) | Ha habido un error. |

El usuario no ve este número, pero sí lo leen los scripts y las tareas programadas que lanzan el programa, para saber si ha funcionado.

### 2.4 Mensajes de error: `sys.stderr`

Un programa puede escribir en dos sitios distintos, aunque los dos se vean en la terminal:

| Nombre | Para qué se usa | Cómo se escribe |
| --- | --- | --- |
| Salida estándar | Los resultados normales del programa. | `print("...")` |
| Salida de errores | Los mensajes de error y los avisos. | `print("...", file=sys.stderr)` |

Mientras solo mires la pantalla no notarás la diferencia. Se nota al guardar la salida de un programa en un fichero con `>`:

```text
python saludo.py Ada 2 > resultado.txt
```

El símbolo `>` hace que lo que el programa escribe con `print()` vaya al fichero `resultado.txt` en vez de a la pantalla. Lo que se escribe en `sys.stderr` no se guarda en el fichero: sigue apareciendo en la pantalla. Así el fichero contiene solo resultados y los errores no pasan desapercibidos.

Por eso, el mensaje de uso del ejemplo anterior queda mejor así:

```python
if len(sys.argv) != 3:
    print("Uso: python saludo.py NOMBRE VECES", file=sys.stderr)
    sys.exit(1)
```

Regla práctica: los resultados, con `print()` normal; los errores, con `file=sys.stderr`.

### 2.5 Encadenar programas con una tubería

En la terminal, el símbolo <code>&#124;</code> (tubería) conecta dos órdenes: lo que escribe la primera se convierte en la entrada de la segunda. Por ejemplo, en Linux, <code>ls &#124; sort</code> lista los ficheros y se los pasa a `sort`, que los ordena.

Un programa de Python también puede recibir datos por una tubería. Para leerlos se recorre `sys.stdin` (la entrada estándar) con un `for`, que entrega una línea en cada vuelta:

```python
# mayusculas.py
import sys

for linea in sys.stdin:
    linea = linea.rstrip("\n")   # quita el salto de línea del final
    print(linea.upper())
```

```text
echo hola mundo | python mayusculas.py
HOLA MUNDO
```

`echo hola mundo` escribe `hola mundo`, la tubería se lo pasa a `mayusculas.py` y este lo muestra en mayúsculas. Cada línea leída termina en un salto de línea (`"\n"`); `rstrip("\n")` lo quita para que `print()` no deje una línea en blanco de más.

Si ejecutas `python mayusculas.py` sin tubería, el programa espera a que escribas líneas con el teclado. Para indicar que has terminado pulsa `Ctrl+D` en Linux o `Ctrl+Z` seguido de Intro en Windows.

### Actividades 2

#### Actividad 1: tabla de multiplicar en una línea

Pide un número y muestra su tabla de multiplicar del 1 al 10 en una sola línea, separando los resultados con una barra vertical (<code>&#124;</code>) entre espacios. Usa `end` en `print()`.

```text
Número: 3
3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 | 30 |
```

#### Actividad 2: ticket alineado

Muestra un ticket de compra con tres productos. Cada fila tiene el producto (15 caracteres, alineado a la izquierda), las unidades (5 caracteres, a la derecha) y el importe (10 caracteres, a la derecha, con dos decimales). Termina con una línea de guiones y el total.

```text
Producto           Uds    Importe
---------------------------------
Pan                  2       1.70
Leche                6       7.20
Huevos               1       2.50
---------------------------------
TOTAL                       11.40
```

#### Actividad 3: conversor de bases

Escribe `bases.py`, que reciba un número entero como argumento y lo muestre en decimal, binario (con 8 cifras), octal y hexadecimal.

```text
python bases.py 200
Decimal:      200
Binario:      11001000
Octal:        310
Hexadecimal:  c8
```

Si no se escribe el argumento, muestra el mensaje de uso en `sys.stderr` y termina con `sys.exit(1)`.

#### Actividad 4: máscara de red

Escribe `mascara.py`, que reciba como argumento un prefijo de red entre `0` y `32` y muestre la máscara en binario y en decimal.

```text
python mascara.py 24
Binario: 11111111.11111111.11111111.00000000
Decimal: 255.255.255.0
```

Pistas:

1. Construye una cadena de 32 caracteres con tantos `"1"` como indique el prefijo y el resto `"0"`: `"1" * prefijo + "0" * (32 - prefijo)`.
2. Córtala en cuatro trozos de 8 caracteres con rebanadas: `[0:8]`, `[8:16]`, `[16:24]` y `[24:32]`.
3. `int(trozo, 2)` convierte un trozo binario a decimal.
4. Usa `sep="."` en `print()` para unir los cuatro octetos.

---

## 3. Ficheros

[⬆ Volver al índice](#índice)

Las variables desaparecen al terminar el programa. Un fichero guarda la información en disco para recuperarla después o compartirla con otros programas. Trabajar con un fichero siempre sigue tres pasos: abrir, leer o escribir y cerrar.

### 3.1 Apertura y cierre de ficheros

`open()` abre un fichero y devuelve un objeto con el que se trabaja. Al terminar hay que cerrarlo con `close()` para liberar el recurso y asegurar que los datos pendientes se escriben en disco.

```python
fichero = open("notas.txt", "w", encoding="utf-8")
fichero.write("Primera línea\n")
fichero.close()
```

Si se produce una excepción antes de `close()`, el fichero queda abierto. Por eso se usa casi siempre la sentencia `with` (ya vista en la UD1), que lo cierra automáticamente al salir del bloque, incluso si hay errores:

```python
with open("notas.txt", "w", encoding="utf-8") as fichero:
    fichero.write("Primera línea\n")

print(fichero.closed)  # True: se cerró al salir del bloque
```

Conviene indicar siempre `encoding="utf-8"`. Si se omite, Python usa la codificación por defecto del sistema, que en Windows puede ser distinta y estropear las tildes y la ñ.

Se pueden abrir varios ficheros en el mismo `with`:

```python
with open("origen.txt", encoding="utf-8") as origen, open("copia.txt", "w", encoding="utf-8") as destino:
    destino.write(origen.read())
```

### 3.2 Modos de acceso

El segundo argumento de `open()` indica el modo de acceso:

| Modo | Nombre | Si el fichero no existe | Si existe | Posición inicial |
| --- | --- | --- | --- | --- |
| `"r"` | Lectura (por defecto) | `FileNotFoundError` | Se lee | Principio |
| `"w"` | Escritura | Lo crea | Lo vacía | Principio |
| `"a"` | Añadir (*append*) | Lo crea | Conserva el contenido | Final |
| `"x"` | Creación exclusiva | Lo crea | `FileExistsError` | Principio |
| `"r+"` | Lectura y escritura | `FileNotFoundError` | Conserva el contenido | Principio |
| `"w+"` | Escritura y lectura | Lo crea | Lo vacía | Principio |
| `"a+"` | Añadir y lectura | Lo crea | Conserva el contenido | Final |

A cualquiera de ellos se le puede añadir:

- `"t"`: modo texto (por defecto). Se leen y escriben cadenas `str`.
- `"b"`: modo binario. Se leen y escriben `bytes`; se usa para imágenes, ejecutables o ficheros comprimidos. En modo binario no se indica `encoding`.

```python
# Añadir una línea a un registro sin borrar lo anterior
with open("registro.log", "a", encoding="utf-8") as log:
    log.write("Copia de seguridad completada\n")

# Evitar sobrescribir un informe existente
try:
    with open("informe.txt", "x", encoding="utf-8") as informe:
        informe.write("Informe nuevo\n")
except FileExistsError:
    print("El informe ya existe; no se sobrescribe")
```

> **Cuidado:** el modo `"w"` borra el contenido del fichero en el momento de abrirlo, aunque no se llegue a escribir nada.

### 3.3 Escritura de información

| Método | Qué hace |
| --- | --- |
| `write(texto)` | Escribe la cadena y devuelve el número de caracteres escritos. No añade salto de línea. |
| `writelines(lineas)` | Escribe cada cadena de una secuencia. Tampoco añade saltos de línea. |
| `print(..., file=f)` | Escribe con las mismas reglas de `print()`, incluido el salto de línea final. |

```python
usuarios = ["ada", "alan", "grace"]

with open("usuarios.txt", "w", encoding="utf-8") as f:
    for usuario in usuarios:
        f.write(usuario + "\n")

with open("usuarios2.txt", "w", encoding="utf-8") as f:
    f.writelines(f"{usuario}\n" for usuario in usuarios)

with open("usuarios3.txt", "w", encoding="utf-8") as f:
    for usuario in usuarios:
        print(usuario, file=f)
```

Los tres ficheros quedan iguales. `write()` solo acepta cadenas: para guardar un número hay que convertirlo antes (`f.write(str(42))`).

### 3.4 Lectura de información

| Forma | Devuelve | Cuándo usarla |
| --- | --- | --- |
| `f.read()` | Todo el contenido en una cadena | Ficheros pequeños. |
| `f.read(n)` | Los siguientes `n` caracteres | Leer por bloques. |
| `f.readline()` | La siguiente línea, con su `"\n"`; `""` al final | Leer una cabecera o línea a línea con control. |
| `f.readlines()` | Lista con todas las líneas | Ficheros pequeños que se quieren indexar. |
| `for linea in f:` | Una línea en cada vuelta | Forma recomendada: no carga todo el fichero en memoria. |

```python
with open("usuarios.txt", encoding="utf-8") as f:
    for numero, linea in enumerate(f, start=1):
        usuario = linea.rstrip("\n")
        print(f"{numero}: {usuario}")
```

Cada línea leída conserva el salto de línea final. `rstrip("\n")` lo elimina; `strip()` elimina además los espacios.

Para saltar líneas vacías y comentarios, algo habitual en ficheros de configuración:

```python
with open("hosts.txt", encoding="utf-8") as f:
    for linea in f:
        linea = linea.strip()
        if not linea or linea.startswith("#"):
            continue
        print("Host:", linea)
```

### 3.5 Posición dentro del fichero

El objeto fichero recuerda por dónde va leyendo o escribiendo:

- `f.tell()` devuelve la posición actual.
- `f.seek(posicion)` se desplaza a esa posición; `f.seek(0)` vuelve al principio.

```python
with open("usuarios.txt", "r+", encoding="utf-8") as f:
    contenido = f.read()   # tras leer, la posición está al final
    f.write("linus\n")     # se añade al final
    f.seek(0)              # vuelve al principio
    print(f.read())
```

### 3.6 Rutas con `pathlib`

El módulo [`pathlib`](https://docs.python.org/es/3/library/pathlib.html) representa rutas como objetos y funciona igual en Windows y Linux. El operador `/` une partes de una ruta.

```python
from pathlib import Path

carpeta = Path("datos")
carpeta.mkdir(exist_ok=True)          # crea la carpeta si no existe

ruta = carpeta / "config.txt"
ruta.write_text("modo=prueba\n", encoding="utf-8")

print(ruta.exists())        # True
print(ruta.name)            # config.txt
print(ruta.stem)            # config
print(ruta.suffix)          # .txt
print(ruta.parent)          # datos
print(ruta.stat().st_size)  # tamaño en bytes
print(ruta.read_text(encoding="utf-8"))

for fichero in carpeta.glob("*.txt"):   # ficheros .txt de la carpeta
    print(fichero)
```

`read_text()` y `write_text()` abren, leen o escriben y cierran en una sola llamada. Un objeto `Path` también se puede pasar a `open()`.

| Operación | `pathlib` |
| --- | --- |
| Carpeta actual | `Path.cwd()` |
| Carpeta personal | `Path.home()` |
| ¿Es fichero? / ¿Es carpeta? | `ruta.is_file()` / `ruta.is_dir()` |
| Recorrer recursivamente | `ruta.rglob("*.log")` |
| Borrar un fichero | `ruta.unlink()` |
| Renombrar | `ruta.rename("nuevo.txt")` |

### 3.7 Ficheros CSV

Un fichero CSV guarda una tabla en texto: una fila por línea y los campos separados por comas (o por `;`, habitual en hojas de cálculo en español). Aunque parezca fácil separarlo con `split(",")`, un campo puede contener comas entre comillas; el módulo [`csv`](https://docs.python.org/es/3/library/csv.html) resuelve esos casos.

```python
import csv

equipos = [
    {"nombre": "srv-web", "ip": "192.168.1.10", "ram_gb": 16},
    {"nombre": "srv-bd", "ip": "192.168.1.11", "ram_gb": 32},
]

with open("equipos.csv", "w", encoding="utf-8", newline="") as f:
    escritor = csv.DictWriter(f, fieldnames=["nombre", "ip", "ram_gb"])
    escritor.writeheader()
    escritor.writerows(equipos)

with open("equipos.csv", encoding="utf-8", newline="") as f:
    for fila in csv.DictReader(f):
        print(fila["nombre"], fila["ip"], int(fila["ram_gb"]))
```

- `newline=""` evita que aparezcan líneas en blanco de más en Windows.
- `DictReader` usa la primera fila como cabecera y devuelve cada fila como diccionario.
- Todos los valores leídos son cadenas: hay que convertirlos (`int(fila["ram_gb"])`).
- Para trabajar con listas en lugar de diccionarios existen `csv.reader` y `csv.writer`.
- Para otro separador: `csv.reader(f, delimiter=";")`.

### 3.8 Ficheros JSON

JSON es el formato de texto más usado para intercambiar datos entre programas y servicios web. Se parece mucho a los diccionarios y listas de Python:

| JSON | Python |
| --- | --- |
| objeto `{}` | `dict` |
| array `[]` | `list` |
| cadena | `str` |
| número | `int` / `float` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

```python
import json

config = {
    "servidor": "srv-web",
    "puertos": [80, 443],
    "mantenimiento": False,
    "responsable": None,
}

with open("config.json", "w", encoding="utf-8") as f:
    json.dump(config, f, indent=4, ensure_ascii=False)

with open("config.json", encoding="utf-8") as f:
    leida = json.load(f)

print(leida["puertos"][1])  # 443
```

| Función | Trabaja con |
| --- | --- |
| `json.dump(datos, fichero)` / `json.load(fichero)` | Ficheros |
| `json.dumps(datos)` / `json.loads(texto)` | Cadenas |

`indent=4` hace el fichero legible y `ensure_ascii=False` conserva las tildes. Si el contenido no es JSON válido, `json.load()` lanza `json.JSONDecodeError`.

### 3.9 Errores habituales con ficheros

| Excepción | Causa |
| --- | --- |
| `FileNotFoundError` | Abrir en modo `"r"` un fichero que no existe, o una ruta con una carpeta inexistente. |
| `FileExistsError` | Modo `"x"` con un fichero que ya existe. |
| `PermissionError` | Sin permisos sobre el fichero, o es una carpeta. |
| `IsADirectoryError` | Se intenta abrir una carpeta como fichero (Linux). |
| `UnicodeDecodeError` | La codificación indicada no coincide con la del fichero. |
| `io.UnsupportedOperation` | Escribir en un fichero abierto para lectura, o al revés. |

Todas, salvo la de codificación, derivan de `OSError`, de modo que `except OSError` las captura juntas.

```python
def leer_lineas(ruta):
    """Devuelve las líneas del fichero sin saltos de línea, o una lista vacía si no se puede leer."""
    try:
        with open(ruta, encoding="utf-8") as f:
            return [linea.rstrip("\n") for linea in f]
    except FileNotFoundError:
        print(f"No existe {ruta}", file=sys.stderr)
    except PermissionError:
        print(f"Sin permiso para leer {ruta}", file=sys.stderr)
    return []
```

### Actividades 3

#### Actividad 1: diario

Escribe un programa que pida frases en bucle hasta que se introduzca una línea vacía y las añada al fichero `diario.txt` precedidas de un número de entrada. Al volver a ejecutarlo, las entradas anteriores deben conservarse y la numeración debe continuar donde se quedó.

#### Actividad 2: `wc` en Python

Escribe `contar.py`, que reciba el nombre de un fichero como argumento y muestre su número de líneas, de palabras y de caracteres, como la orden `wc` de Linux. Si el fichero no existe, muestra un error en `sys.stderr` y termina con código `1`.

#### Actividad 3: limpieza de configuración

Un fichero `servidor.conf` contiene líneas `clave=valor`, comentarios que empiezan por `#` y líneas vacías. Lee el fichero, construye un diccionario con las claves y valores (sin espacios sobrantes) y guárdalo en `servidor.json` con sangría de 4 espacios.

#### Actividad 4: inventario en CSV

Crea un menú que permita añadir un equipo (nombre, IP, sistema operativo) a `inventario.csv`, listar todos los equipos en una tabla alineada y buscar por sistema operativo. Si el fichero no existe al listar, informa de que el inventario está vacío. La cabecera solo debe escribirse cuando el fichero se crea.

#### Actividad 5: tamaño de una carpeta

Usando `pathlib`, recorre recursivamente una carpeta indicada como argumento y muestra los cinco ficheros más grandes con su tamaño en KB (dos decimales) y el tamaño total de la carpeta.

---

## 4. Controladores de eventos

[⬆ Volver al índice](#índice)

Hasta ahora los programas seguían un orden fijo: el código decide qué se ejecuta y cuándo. En la programación dirigida por eventos, el programa espera a que ocurra algo (pulsar un botón, recibir una señal, llegar una línea a un fichero, pasar un tiempo) y entonces ejecuta la función asociada.

| Concepto | Significado |
| --- | --- |
| Evento | Algo que sucede y que el programa puede detectar: un clic, una tecla, un mensaje, un error. |
| Controlador de eventos (*event handler*) | Función que se ejecuta como respuesta a un evento. |
| Registrar un controlador | Asociar la función al evento, normalmente pasándola como argumento. |
| Bucle de eventos | Bucle que espera eventos y llama a sus controladores. |

### 4.1 Las funciones son valores

La base de los controladores de eventos es que, en Python, una función es un objeto más: se puede guardar en una variable, en una lista o en un diccionario, y pasar como argumento. La clave está en no poner paréntesis: `saludar` es la función; `saludar()` es el resultado de llamarla.

```python
def saludar(nombre):
    return f"Hola, {nombre}"


accion = saludar          # se guarda la función, no se llama
print(accion("Ada"))      # Hola, Ada


def aplicar(funcion, valor):
    return funcion(valor)


print(aplicar(saludar, "Alan"))  # Hola, Alan
print(aplicar(len, "Alan"))      # 4
```

Una función que se pasa a otra para que esta la llame más tarde se llama *callback*.

### 4.2 Funciones `lambda`

Una `lambda` es una función anónima de una sola expresión. Es útil para *callbacks* cortos:

```python
doble = lambda x: x * 2
print(doble(5))  # 10

nombres = ["ana", "Luis", "berta"]
print(sorted(nombres, key=lambda n: n.lower()))  # ['ana', 'berta', 'Luis']
```

Si la función necesita más de una línea o un nombre que explique lo que hace, es mejor definirla con `def`.

### 4.3 Despachador de órdenes con un diccionario

Un diccionario que asocia cada evento con su controlador evita largas cadenas de `if ... elif`. Es la forma habitual de implementar menús y órdenes:

```python
def listar():
    print("Listando servicios...")


def reiniciar():
    print("Reiniciando servicio...")


def ayuda():
    print("Órdenes:", ", ".join(controladores))


controladores = {
    "listar": listar,
    "reiniciar": reiniciar,
    "ayuda": ayuda,
}

while True:
    orden = input("> ").strip().lower()
    if orden == "salir":
        break
    controlador = controladores.get(orden)
    if controlador is None:
        print("Orden desconocida. Escribe 'ayuda'.")
    else:
        controlador()
```

Añadir una orden nueva solo requiere escribir su función y una entrada en el diccionario.

### 4.4 Un sistema de eventos propio

Muchos programas permiten que varias partes reaccionen a un mismo evento. El patrón consiste en guardar, para cada evento, una lista de controladores registrados y llamarlos todos cuando el evento se emite:

```python
class GestorEventos:
    def __init__(self):
        self._controladores = {}

    def registrar(self, evento, controlador):
        self._controladores.setdefault(evento, []).append(controlador)

    def emitir(self, evento, **datos):
        for controlador in self._controladores.get(evento, []):
            controlador(**datos)


def avisar_consola(usuario):
    print(f"[consola] Inicio de sesión fallido: {usuario}")


def guardar_log(usuario):
    with open("seguridad.log", "a", encoding="utf-8") as f:
        f.write(f"login_fallido {usuario}\n")


eventos = GestorEventos()
eventos.registrar("login_fallido", avisar_consola)
eventos.registrar("login_fallido", guardar_log)

eventos.emitir("login_fallido", usuario="root")
```

`**datos` recoge los argumentos con nombre en un diccionario y los vuelve a pasar a cada controlador. El código que emite el evento no necesita saber quién lo atiende.

### 4.5 Eventos en una interfaz gráfica con `tkinter`

En una interfaz gráfica todo son eventos. [`tkinter`](https://docs.python.org/es/3/library/tkinter.html) viene incluido con Python y permite registrar controladores de dos formas:

- `command=funcion` en botones y otros controles.
- `widget.bind("<evento>", funcion)` para teclas, clics y otros eventos. En este caso el controlador recibe un objeto `event` con información (tecla pulsada, coordenadas...).

```python
import tkinter as tk


def al_pulsar_boton():
    nombre = entrada.get().strip()
    etiqueta.config(text=f"Hola, {nombre}" if nombre else "Escribe un nombre")


def al_pulsar_tecla(event):
    if event.keysym == "Return":
        al_pulsar_boton()


ventana = tk.Tk()
ventana.title("Eventos")

entrada = tk.Entry(ventana, width=30)
entrada.pack(padx=10, pady=5)
entrada.bind("<Key>", al_pulsar_tecla)

boton = tk.Button(ventana, text="Saludar", command=al_pulsar_boton)
boton.pack(pady=5)

etiqueta = tk.Label(ventana, text="")
etiqueta.pack(pady=5)

ventana.mainloop()   # bucle de eventos: espera y despacha eventos hasta cerrar la ventana
```

| Evento de `bind` | Cuándo ocurre |
| --- | --- |
| `<Button-1>` | Clic con el botón izquierdo. |
| `<Double-Button-1>` | Doble clic. |
| `<Key>` | Cualquier tecla. |
| `<Return>` | Tecla Intro. |
| `<Motion>` | Movimiento del ratón. |
| `<FocusIn>` / `<FocusOut>` | El control gana o pierde el foco. |

`ventana.after(milisegundos, funcion)` programa un evento de tiempo: llama a la función pasado ese tiempo, sin bloquear la ventana.

> **Error frecuente:** escribir `command=al_pulsar_boton()` llama a la función una sola vez al crear el botón y registra su resultado (`None`). Se pasa la función, sin paréntesis. Si hay que pasar argumentos, se usa una `lambda`: `command=lambda: borrar(3)`.

### 4.6 Eventos del sistema: señales e interrupciones

El sistema operativo también genera eventos. Pulsar `Ctrl+C` envía una interrupción que Python convierte en la excepción `KeyboardInterrupt`; capturarla permite terminar ordenadamente:

```python
import time

try:
    while True:
        print("Vigilando...")
        time.sleep(2)
except KeyboardInterrupt:
    print("\nDetenido por el usuario. Cerrando ficheros...")
```

En Linux, el módulo [`signal`](https://docs.python.org/es/3/library/signal.html) permite registrar controladores para otras señales, como `SIGTERM`, que envía `kill` o `systemctl stop`:

```python
import signal
import sys


def al_terminar(numero_senal, marco):
    print("Recibida SIGTERM, guardando estado")
    sys.exit(0)


signal.signal(signal.SIGTERM, al_terminar)
```

### Actividades 4

#### Actividad 1: calculadora con despachador

Crea una calculadora de consola que lea líneas como `suma 4 5` o `div 10 2`. Guarda en un diccionario las operaciones `suma`, `resta`, `mult` y `div`, asociando cada nombre a una función (puedes usar `lambda`). Gestiona las órdenes desconocidas, el número incorrecto de operandos y la división entre cero.

#### Actividad 2: ordenar con `key`

Dada una lista de tuplas `(usuario, cuota_mb, ultimo_acceso)`, muéstrala ordenada por cuota de mayor a menor y después por nombre de usuario sin distinguir mayúsculas. Usa `sorted()` con `key` y `reverse`.

#### Actividad 3: alertas de temperatura

Usando la clase `GestorEventos`, simula un sensor que genera 20 temperaturas aleatorias (`random.uniform(15, 45)`). Cuando una temperatura supere 35 °C, emite el evento `"alerta"`. Registra dos controladores: uno que muestre el aviso en pantalla y otro que lo añada a `alertas.log` con la hora (`datetime.now()`).

#### Actividad 4: contador de clics

Con `tkinter`, crea una ventana con una etiqueta que muestre un contador y tres botones: +1, −1 y Reiniciar. Añade también que la tecla `r` reinicie el contador mediante `bind`.

---

## 5. Expresiones regulares

[⬆ Volver al índice](#índice)

Una expresión regular (*regex*) es un patrón que describe un conjunto de cadenas. Permite responder preguntas que con `find()` o `split()` serían muy laboriosas: ¿es esto una IP válida?, ¿qué direcciones de correo aparecen en este texto?, ¿cuántas veces aparece un error 404 en el log? En administración de sistemas se usan constantemente: `grep`, `sed`, `awk`, la configuración de cortafuegos o de servidores web.

En Python se usan con el módulo [`re`](https://docs.python.org/es/3/library/re.html).

### 5.1 Primeros pasos

```python
import re

texto = "Contacta con soporte@empresa.com o con admin@empresa.com"
print(re.findall(r"\w+@\w+\.com", texto))
# ['soporte@empresa.com', 'admin@empresa.com']
```

Los patrones se escriben como cadenas crudas (`r"..."`), en las que la barra invertida no tiene significado especial para Python. Así `r"\d"` llega tal cual al módulo `re`.

### 5.2 Sintaxis de los patrones

Caracteres y clases

| Patrón | Coincide con |
| --- | --- |
| `abc` | El texto literal `abc`. |
| `.` | Cualquier carácter excepto el salto de línea. |
| `\d` | Un dígito (`[0-9]`). |
| `\D` | Cualquier carácter que no sea dígito. |
| `\w` | Letra, dígito o `_`. |
| `\W` | Lo contrario de `\w`. |
| `\s` | Espacio, tabulador o salto de línea. |
| `\S` | Cualquier carácter que no sea espacio. |
| `[aeiou]` | Uno de los caracteres indicados. |
| `[a-z]`, `[0-9A-F]` | Un carácter dentro del rango. |
| `[^0-9]` | Cualquier carácter que no esté en la lista. |
| `\.`, `\*`, `\\` | El carácter literal (se escapa con `\`). |

Cuantificadores: indican cuántas veces se repite lo anterior.

| Patrón | Repeticiones |
| --- | --- |
| `*` | 0 o más. |
| `+` | 1 o más. |
| `?` | 0 o 1 (opcional). |
| `{n}` | Exactamente `n`. |
| `{n,m}` | Entre `n` y `m`. |
| `{n,}` | `n` o más. |

Anclas y alternativas

| Patrón | Significado |
| --- | --- |
| `^` | Principio de la cadena (o de línea, con `re.MULTILINE`). |
| `$` | Final de la cadena (o de línea). |
| `\b` | Límite de palabra. |
| <code>a&#124;b</code> | `a` o `b`. |
| `( )` | Agrupa y captura lo que coincide. |
| `(?P<nombre> )` | Grupo con nombre. |
| `(?: )` | Agrupa sin capturar. |

Ejemplos:

| Patrón | Qué describe | Coincide | No coincide |
| --- | --- | --- | --- |
| `^\d{5}$` | Código postal | `23008` | `2300`, `23008a` |
| `^\d{8}[A-Z]$` | DNI (formato) | `12345678Z` | `1234567Z` |
| `^[a-z][a-z0-9_]{2,15}$` | Nombre de usuario Linux | `ada_01` | `1ada`, `Ad` |
| `^\d{1,3}(\.\d{1,3}){3}$` | Formato de IPv4 | `10.0.0.1` | `10.0.1` |
| `^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$` | Dirección MAC | `00:1A:2b:3C:4d:5E` | `00-1A-2B-3C-4D-5E` |
| <code>\.(log&#124;txt)$</code> | Termina en `.log` o `.txt` | `error.log` | `log.csv` |

### 5.3 Funciones del módulo `re`

| Función | Qué hace | Devuelve |
| --- | --- | --- |
| `re.search(p, t)` | Busca la primera coincidencia en cualquier parte | Objeto `Match` o `None` |
| `re.match(p, t)` | Busca solo al principio de la cadena | `Match` o `None` |
| `re.fullmatch(p, t)` | Exige que toda la cadena coincida | `Match` o `None` |
| `re.findall(p, t)` | Todas las coincidencias | Lista de cadenas (o de tuplas si hay grupos) |
| `re.finditer(p, t)` | Todas las coincidencias, una a una | Iterador de `Match` |
| `re.sub(p, r, t)` | Sustituye las coincidencias por `r` | Cadena nueva |
| `re.split(p, t)` | Divide por las coincidencias | Lista |
| `re.compile(p)` | Prepara el patrón para reutilizarlo | Objeto patrón |

```python
import re

# Validar: fullmatch comprueba la cadena completa
def es_codigo_postal(texto):
    return re.fullmatch(r"\d{5}", texto) is not None

print(es_codigo_postal("23008"))   # True
print(es_codigo_postal("23008x"))  # False

# Buscar
m = re.search(r"\d+ ms", "Respuesta de 10.0.0.1: tiempo 23 ms")
if m:
    print(m.group())   # 23 ms
    print(m.start(), m.end())

# Sustituir: ocultar números de tarjeta salvo los 4 últimos
print(re.sub(r"\d{12}(\d{4})", r"************\1", "Tarjeta 1234567812345678"))
# Tarjeta ************5678

# Dividir por varios separadores
print(re.split(r"[;,\s]+", "ana, luis;berta  carlos"))
# ['ana', 'luis', 'berta', 'carlos']
```

Un objeto `Match` es verdadero, y `None` es falso; por eso se puede comprobar directamente con `if m:`.

### 5.4 Grupos: extraer partes

Los paréntesis capturan partes de la coincidencia, que se recuperan con `group(n)` (o por nombre con `group("nombre")`). `group(0)` es la coincidencia completa.

```python
import re

linea = '192.168.1.25 - - [10/Dec/2026:13:55:36 +0100] "GET /admin HTTP/1.1" 403 512'

patron = re.compile(
    r'(?P<ip>\d{1,3}(?:\.\d{1,3}){3}) .*? "(?P<metodo>[A-Z]+) (?P<ruta>\S+) [^"]*" (?P<estado>\d{3})'
)

m = patron.search(linea)
if m:
    print(m.group("ip"))       # 192.168.1.25
    print(m.group("ruta"))     # /admin
    print(m.group("estado"))   # 403
    print(m.groupdict())       # diccionario con todos los grupos con nombre
```

Con grupos, `findall()` devuelve tuplas:

```python
texto = "web=10.0.0.5 bd=10.0.0.6 dns=10.0.0.53"
print(re.findall(r"(\w+)=([\d.]+)", texto))
# [('web', '10.0.0.5'), ('bd', '10.0.0.6'), ('dns', '10.0.0.53')]
print(dict(re.findall(r"(\w+)=([\d.]+)", texto)))
# {'web': '10.0.0.5', 'bd': '10.0.0.6', 'dns': '10.0.0.53'}
```

### 5.5 Indicadores (*flags*)

| Indicador | Efecto |
| --- | --- |
| `re.IGNORECASE` (`re.I`) | No distingue mayúsculas y minúsculas. |
| `re.MULTILINE` (`re.M`) | `^` y `$` se aplican a cada línea. |
| `re.DOTALL` (`re.S`) | `.` también coincide con el salto de línea. |
| `re.VERBOSE` (`re.X`) | Permite espacios y comentarios dentro del patrón. |

```python
log = """INFO arranque
error disco lleno
WARNING memoria
ERROR red caída"""

print(re.findall(r"^error .*$", log, re.IGNORECASE | re.MULTILINE))
# ['error disco lleno', 'ERROR red caída']
```

### 5.6 Cuantificadores codiciosos y perezosos

`*` y `+` son codiciosos: abarcan todo lo posible. Añadiéndoles `?` se vuelven perezosos y abarcan lo mínimo.

```python
html = "<b>negrita</b> y <i>cursiva</i>"
print(re.findall(r"<.*>", html))    # ['<b>negrita</b> y <i>cursiva</i>']
print(re.findall(r"<.*?>", html))   # ['<b>', '</b>', '<i>', '</i>']
```

### 5.7 Buenas prácticas

- Usa siempre cadenas crudas `r"..."`.
- Para validar usa `fullmatch()` (o `^...$`): `search(r"\d{5}", "123456")` encuentra coincidencia aunque no sea un código postal.
- Una regex comprueba el formato, no el significado: `^\d{1,3}(\.\d{1,3}){3}$` acepta `999.1.1.1`. Para validar del todo una IP usa el módulo `ipaddress` o comprueba los rangos después.
- Si una tarea se resuelve con `in`, `startswith()` o `split()`, no hace falta una regex.
- Prueba los patrones antes de usarlos, por ejemplo en [regex101.com](https://regex101.com) con el modo Python.

### Actividades 5

#### Actividad 1: validador de formularios

Escribe funciones que validen con `re.fullmatch()`: un código postal español, un teléfono móvil español (9 dígitos que empiezan por 6 o 7), un correo electrónico sencillo y una matrícula de coche actual (`1234 BCD`, sin vocales). Pruébalas con casos válidos y no válidos.

#### Actividad 2: DNI completo

Valida el formato del DNI con una expresión regular y, si es correcto, comprueba que la letra corresponde al número (`"TRWAGMYFPDXBNJZSQVHLCKE"[numero % 23]`).

#### Actividad 3: extractor de direcciones

Lee un fichero de texto y extrae, sin repetir, todas las direcciones IPv4 y todas las direcciones de correo que contiene. Comprueba después cada IP con `ipaddress.ip_address()` y descarta las no válidas.

#### Actividad 4: anonimizar un registro

Lee un fichero de log y genera una copia en la que las IP aparezcan como `X.X.X.<último octeto>` y los correos como `***@dominio`. Usa `re.sub()` con grupos.

---

## 6. Documentación y recursos

[⬆ Volver al índice](#índice)

Documentación oficial de Python en español para cada apartado:

| Apartado | Documentación |
| --- | --- |
| 2. Entrada y salida | [Entrada y salida (tutorial)](https://docs.python.org/es/3/tutorial/inputoutput.html), [Especificación de formato](https://docs.python.org/es/3/library/string.html#format-specification-mini-language), [`sys`](https://docs.python.org/es/3/library/sys.html), [`argparse`](https://docs.python.org/es/3/library/argparse.html) |
| 3. Ficheros | [Leyendo y escribiendo archivos](https://docs.python.org/es/3/tutorial/inputoutput.html#reading-and-writing-files), [`open()`](https://docs.python.org/es/3/library/functions.html#open), [`pathlib`](https://docs.python.org/es/3/library/pathlib.html), [`csv`](https://docs.python.org/es/3/library/csv.html), [`json`](https://docs.python.org/es/3/library/json.html) |
| 4. Controladores de eventos | [Expresiones lambda](https://docs.python.org/es/3/tutorial/controlflow.html#lambda-expressions), [`tkinter`](https://docs.python.org/es/3/library/tkinter.html), [`signal`](https://docs.python.org/es/3/library/signal.html) |
| 5. Expresiones regulares | [`re`](https://docs.python.org/es/3/library/re.html), [Guía de expresiones regulares](https://docs.python.org/es/3/howto/regex.html), [regex101](https://regex101.com) |
