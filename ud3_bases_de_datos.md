---
title: "UD3: Gestión de bases de datos"
description: "<strong>Módulo:</strong> Programación y Automatización en Sistemas Informáticos y en Red <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
[⌂ Volver al inicio](index.md)

## Índice

1. [Introducción](#1-introducción)
2. [Conexión con la base de datos](#2-conexión-con-la-base-de-datos)
3. [Crear tablas](#3-crear-tablas)
4. [Altas, bajas y modificaciones](#4-altas-bajas-y-modificaciones)
5. [Recuperar información](#5-recuperar-información)
6. [Uso de parámetros](#6-uso-de-parámetros)
7. [Objetos y bases de datos](#7-objetos-y-bases-de-datos)
8. [Seguridad](#8-seguridad)
9. [Otros gestores: MySQL y MariaDB](#9-otros-gestores-mysql-y-mariadb)
10. [Actividades](#10-actividades)

---

## 1. Introducción

[⬆ Volver al índice](#índice)

Una base de datos relacional guarda la información en tablas. Cada fila es un registro y cada columna, un campo. Para trabajar con ella se usa el lenguaje SQL.

| id | nombre | ip | ram_gb |
| --- | --- | --- | --- |
| 1 | srv-web | 192.168.1.10 | 16 |
| 2 | srv-bd | 192.168.1.11 | 32 |

En esta unidad se usa SQLite, porque viene incluido en Python con el módulo `sqlite3`: no hay que instalar nada y la base de datos es un único fichero (`inventario.db`).

Las cuatro órdenes SQL que vamos a usar:

| Operación | SQL |
| --- | --- |
| Alta (insertar) | `INSERT INTO equipos (nombre, ip) VALUES ('srv-web', '192.168.1.10')` |
| Consulta | `SELECT nombre, ip FROM equipos WHERE ram_gb >= 16` |
| Modificación | `UPDATE equipos SET ram_gb = 32 WHERE id = 1` |
| Baja (borrar) | `DELETE FROM equipos WHERE id = 1` |

---

## 2. Conexión con la base de datos

[⬆ Volver al índice](#índice)

Para trabajar con una base de datos desde Python se usan siempre los mismos componentes de acceso a datos:

| Componente | Qué es |
| --- | --- |
| Conexión (`Connection`) | El enlace con la base de datos. Se abre al principio y se cierra al final. |
| Cursor (`Cursor`) | El objeto que envía las órdenes SQL y recoge los resultados. |
| Resultado | Las filas que devuelve una consulta, como tuplas. |

Los pasos son siempre los mismos:

1. Abrir la conexión.
2. Crear un cursor.
3. Ejecutar órdenes SQL.
4. Confirmar los cambios (`commit`).
5. Cerrar la conexión.

```python
import sqlite3

conexion = sqlite3.connect("inventario.db")   # si no existe, crea el fichero
cursor = conexion.cursor()

cursor.execute("SELECT sqlite_version()")
print(cursor.fetchone())                       # ('3.45.1',)

conexion.close()
```

Igual que con los ficheros, conviene asegurarse de que la conexión se cierra aunque haya errores:

```python
import sqlite3

conexion = sqlite3.connect("inventario.db")
try:
    cursor = conexion.cursor()
    # ... trabajar con la base de datos ...
    conexion.commit()
finally:
    conexion.close()
```

---

## 3. Crear tablas

[⬆ Volver al índice](#índice)

```python
import sqlite3

conexion = sqlite3.connect("inventario.db")
cursor = conexion.cursor()

cursor.execute("""
    CREATE TABLE IF NOT EXISTS equipos (
        id      INTEGER PRIMARY KEY AUTOINCREMENT,
        nombre  TEXT NOT NULL UNIQUE,
        ip      TEXT NOT NULL,
        ram_gb  INTEGER
    )
""")

conexion.commit()
conexion.close()
```

- `IF NOT EXISTS` evita un error si la tabla ya existe.
- `PRIMARY KEY AUTOINCREMENT`: el `id` se asigna solo.
- `NOT NULL`: el campo es obligatorio. `UNIQUE`: no se puede repetir.

Tipos de datos principales de SQLite: `INTEGER`, `REAL`, `TEXT` y `BLOB` (datos binarios).

---

## 4. Altas, bajas y modificaciones

[⬆ Volver al índice](#índice)

Las órdenes que cambian datos (`INSERT`, `UPDATE`, `DELETE`) no se guardan hasta llamar a `conexion.commit()`. Si algo falla, `conexion.rollback()` deshace los cambios pendientes.

### 4.1 Altas: `INSERT`

```python
cursor.execute(
    "INSERT INTO equipos (nombre, ip, ram_gb) VALUES (?, ?, ?)",
    ("srv-web", "192.168.1.10", 16),
)
print(cursor.lastrowid)   # id asignado al nuevo registro

# Varias filas de una vez
equipos = [
    ("srv-bd", "192.168.1.11", 32),
    ("pc-aula1", "192.168.1.50", 8),
]
cursor.executemany("INSERT INTO equipos (nombre, ip, ram_gb) VALUES (?, ?, ?)", equipos)

conexion.commit()
```

Los `?` se explican en el [apartado 6](#6-uso-de-parámetros).

### 4.2 Modificaciones: `UPDATE`

```python
cursor.execute("UPDATE equipos SET ram_gb = ? WHERE nombre = ?", (64, "srv-bd"))
print(cursor.rowcount)   # número de filas modificadas
conexion.commit()
```

### 4.3 Bajas: `DELETE`

```python
cursor.execute("DELETE FROM equipos WHERE nombre = ?", ("pc-aula1",))
conexion.commit()
```

> **Cuidado:** un `UPDATE` o `DELETE` sin `WHERE` afecta a todas las filas de la tabla.

### 4.4 Errores al modificar

Si se incumple una restricción (por ejemplo, repetir un `nombre` que es `UNIQUE`), se lanza `sqlite3.IntegrityError`:

```python
try:
    cursor.execute("INSERT INTO equipos (nombre, ip) VALUES (?, ?)", ("srv-web", "10.0.0.1"))
    conexion.commit()
except sqlite3.IntegrityError:
    conexion.rollback()
    print("Ya existe un equipo con ese nombre")
```

---

## 5. Recuperar información

[⬆ Volver al índice](#índice)

Tras ejecutar un `SELECT`, los resultados se recogen con el cursor:

| Método | Devuelve |
| --- | --- |
| `fetchone()` | La siguiente fila (una tupla), o `None` si no quedan. |
| `fetchall()` | Una lista con todas las filas. |
| `fetchmany(n)` | Una lista con las siguientes `n` filas. |
| `for fila in cursor:` | Una fila en cada vuelta. |

### 5.1 Selección de registros

```python
cursor.execute("SELECT id, nombre, ip, ram_gb FROM equipos")
for id_, nombre, ip, ram in cursor.fetchall():
    print(f"{id_:>3} {nombre:<10} {ip:<15} {ram} GB")

# Filtrar y ordenar
cursor.execute("SELECT nombre FROM equipos WHERE ram_gb >= ? ORDER BY nombre", (16,))
print(cursor.fetchall())   # [('srv-bd',), ('srv-web',)]

# Un solo registro
cursor.execute("SELECT ip FROM equipos WHERE nombre = ?", ("srv-web",))
fila = cursor.fetchone()
if fila is None:
    print("No encontrado")
else:
    print(fila[0])
```

Cada fila es una tupla, aunque solo tenga un campo: `('srv-bd',)`.

### 5.2 Consultas de resumen

```python
cursor.execute("SELECT COUNT(*), AVG(ram_gb), MAX(ram_gb) FROM equipos")
total, media, maximo = cursor.fetchone()
print(f"{total} equipos, media {media:.1f} GB, máximo {maximo} GB")
```

Funciones habituales: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.

### 5.3 Acceder por nombre de columna

Si se activa `sqlite3.Row`, cada fila se puede consultar por el nombre de la columna:

```python
conexion.row_factory = sqlite3.Row
cursor = conexion.cursor()
cursor.execute("SELECT * FROM equipos")
for fila in cursor:
    print(fila["nombre"], fila["ip"])
```

---

## 6. Uso de parámetros

[⬆ Volver al índice](#índice)

Cuando una consulta lleva datos que vienen del usuario, nunca se pegan dentro del texto SQL. Se escribe un `?` en su lugar y los valores se pasan aparte, en una tupla:

```python
nombre = input("Nombre del equipo: ")

# BIEN: consulta con parámetros
cursor.execute("SELECT * FROM equipos WHERE nombre = ?", (nombre,))

# MAL: nunca construyas la consulta con f-strings o +
# cursor.execute(f"SELECT * FROM equipos WHERE nombre = '{nombre}'")
```

Ventajas de los parámetros:

- Seguridad: evitan la inyección SQL (ver [apartado 8](#8-seguridad)).
- Las comillas y caracteres especiales del dato no rompen la consulta (`O'Brien`).
- Python convierte los tipos automáticamente.

Recuerda que un único parámetro también va en una tupla: `(nombre,)`, con coma.

También se pueden usar parámetros con nombre:

```python
cursor.execute(
    "UPDATE equipos SET ip = :ip WHERE nombre = :nombre",
    {"ip": "10.0.0.5", "nombre": "srv-web"},
)
```

---

## 7. Objetos y bases de datos

[⬆ Volver al índice](#índice)

En un programa trabajamos con objetos; en la base de datos, con filas. Lo habitual es convertir cada fila en un objeto al leerla y cada objeto en una fila al guardarlo. Además, se agrupan todas las operaciones con la base de datos en una clase, para que el resto del programa no tenga que escribir SQL.

```python
import sqlite3
from dataclasses import dataclass


@dataclass
class Equipo:
    nombre: str
    ip: str
    ram_gb: int
    id: int | None = None


class InventarioBD:
    """Agrupa todas las operaciones con la tabla de equipos."""

    def __init__(self, ruta):
        self.conexion = sqlite3.connect(ruta)
        self.conexion.execute("""
            CREATE TABLE IF NOT EXISTS equipos (
                id     INTEGER PRIMARY KEY AUTOINCREMENT,
                nombre TEXT NOT NULL UNIQUE,
                ip     TEXT NOT NULL,
                ram_gb INTEGER
            )
        """)

    def anadir(self, equipo):
        cursor = self.conexion.execute(
            "INSERT INTO equipos (nombre, ip, ram_gb) VALUES (?, ?, ?)",
            (equipo.nombre, equipo.ip, equipo.ram_gb),
        )
        self.conexion.commit()
        equipo.id = cursor.lastrowid

    def listar(self):
        cursor = self.conexion.execute("SELECT nombre, ip, ram_gb, id FROM equipos ORDER BY nombre")
        return [Equipo(*fila) for fila in cursor]

    def buscar(self, nombre):
        cursor = self.conexion.execute(
            "SELECT nombre, ip, ram_gb, id FROM equipos WHERE nombre = ?", (nombre,)
        )
        fila = cursor.fetchone()
        return Equipo(*fila) if fila else None

    def borrar(self, nombre):
        cursor = self.conexion.execute("DELETE FROM equipos WHERE nombre = ?", (nombre,))
        self.conexion.commit()
        return cursor.rowcount > 0

    def cerrar(self):
        self.conexion.close()


bd = InventarioBD("inventario.db")
bd.anadir(Equipo("srv-mail", "192.168.1.12", 8))
for equipo in bd.listar():
    print(equipo)
bd.cerrar()
```

`conexion.execute(...)` es un atajo: crea el cursor, ejecuta y lo devuelve en un solo paso.

---

## 8. Seguridad

[⬆ Volver al índice](#índice)

### 8.1 Inyección SQL

Es uno de los ataques más comunes. Ocurre cuando el programa mete el texto del usuario directamente dentro de la consulta:

```python
usuario = input("Usuario: ")
clave = input("Contraseña: ")

# MAL: vulnerable
consulta = f"SELECT * FROM usuarios WHERE nombre = '{usuario}' AND clave = '{clave}'"
```

Si alguien escribe como usuario `admin' --`, la consulta queda así:

```sql
SELECT * FROM usuarios WHERE nombre = 'admin' --' AND clave = ''
```

`--` empieza un comentario en SQL, así que la comprobación de la contraseña desaparece y entra como `admin` sin conocerla.

Solución: usar siempre parámetros. Con `?`, el dato se trata como un valor, nunca como parte de la orden SQL.

```python
cursor.execute("SELECT * FROM usuarios WHERE nombre = ? AND clave = ?", (usuario, clave))
```

### 8.2 No guardar contraseñas en claro

Si alguien roba la base de datos, no debe poder leer las contraseñas. Se guarda un hash con sal (un valor aleatorio distinto para cada usuario) y, al iniciar sesión, se calcula el hash de lo que escribe el usuario y se compara.

```python
import hashlib
import secrets


def calcular_hash(clave, sal):
    return hashlib.pbkdf2_hmac("sha256", clave.encode(), sal, 100_000).hex()


# Al registrar al usuario
sal = secrets.token_bytes(16)
hash_guardado = calcular_hash("MiClave123", sal)
# se guardan en la base de datos sal.hex() y hash_guardado

# Al iniciar sesión
intento = calcular_hash("MiClave123", sal)
print(secrets.compare_digest(intento, hash_guardado))   # True
```

### 8.3 Otras buenas prácticas

| Práctica | Por qué |
| --- | --- |
| No escribir usuarios ni contraseñas de la BD en el código | El código se comparte y se sube a repositorios. Usa variables de entorno (`os.environ["DB_PASS"]`) o un fichero de configuración fuera del repositorio. |
| Mínimo privilegio | El usuario con el que se conecta el programa solo debe tener los permisos que necesita (por ejemplo, sin permiso para borrar tablas). |
| Permisos del fichero `.db` | En SQLite, cualquiera que pueda leer el fichero puede leer todos los datos. |
| Copias de seguridad | Una baja o un `UPDATE` sin `WHERE` no se puede deshacer después del `commit`. |
| No mostrar errores internos al usuario | Un mensaje de error de la BD puede revelar nombres de tablas y columnas. |
| Validar los datos | Comprobar formatos (IP, correo...) antes de guardarlos. |

---

## 9. Otros gestores: MySQL y MariaDB

[⬆ Volver al índice](#índice)

Los programas de Python usan casi la misma forma de trabajar con cualquier gestor de bases de datos. Para MySQL o MariaDB se instala un conector (`pip install mysql-connector-python`) y lo que cambia es, sobre todo, la conexión y el símbolo de los parámetros (`%s` en lugar de `?`):

```python
import os
import mysql.connector

conexion = mysql.connector.connect(
    host="localhost",
    user="inventario_app",
    password=os.environ["DB_PASS"],
    database="inventario",
)
cursor = conexion.cursor()
cursor.execute("SELECT nombre, ip FROM equipos WHERE ram_gb >= %s", (16,))
print(cursor.fetchall())
conexion.close()
```

---

## 10. Actividades

[⬆ Volver al índice](#índice)

#### Actividad 1: primera tabla

Crea la base de datos `biblioteca.db` con una tabla `libros` (`id`, `titulo`, `autor`, `anio`). Inserta cinco libros con `executemany` y muéstralos ordenados por año.

#### Actividad 2: consultas

Sobre la tabla anterior, muestra: el número total de libros, los libros de un autor que pida el programa (con parámetros) y el libro más antiguo.

#### Actividad 3: gestor de inventario

Crea un menú con las opciones 1. Añadir equipo, 2. Listar, 3. Buscar por nombre, 4. Cambiar IP, 5. Borrar, 6. Salir, usando la tabla `equipos`. Avisa si el equipo que se busca, modifica o borra no existe, y gestiona el `IntegrityError` al añadir un nombre repetido.

#### Actividad 4: probar la inyección SQL

Crea una tabla `usuarios` (`nombre`, `clave`) con un usuario `admin`. Programa un inicio de sesión vulnerable (con f-string) y comprueba que puedes entrar escribiendo `admin' --`. Después corrígelo con parámetros y comprueba que ya no funciona.

#### Actividad 5: registro seguro

Amplía la actividad anterior para que las contraseñas se guarden como hash con sal (columnas `sal` y `hash`). Crea las opciones de registrar usuario e iniciar sesión.

#### Actividad 6: de CSV a base de datos

Lee el fichero `inventario.csv` de la UD2 e inserta todos los equipos en la tabla `equipos`. Después exporta a `equipos.json` los equipos con 16 GB de RAM o más.

---

Documentación: [`sqlite3`](https://docs.python.org/es/3/library/sqlite3.html), [`hashlib`](https://docs.python.org/es/3/library/hashlib.html), [`secrets`](https://docs.python.org/es/3/library/secrets.html).
