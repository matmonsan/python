---
title: "UD1.2: Introducción a la programación en Python. Retos."
description: "<strong>Módulo:</strong> Programación y Automatización en Sistemas Informáticos y en Red <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
[⌂ Volver al inicio](index.md)

# Retos

Ejercicios complementarios para practicar lo visto en cada apartado.

## Índice

Los retos de cada tema están clasificados por dificultad: baja, media y alta.

1. [Variables y operaciones](#1-variables-y-operaciones)
   - [Dificultad baja](#variables-y-operaciones-dificultad-baja)
   - [Dificultad media](#variables-y-operaciones-dificultad-media)
   - [Dificultad alta](#variables-y-operaciones-dificultad-alta)
2. [Condicionales](#2-condicionales)
   - [Dificultad baja](#condicionales-dificultad-baja)
   - [Dificultad media](#condicionales-dificultad-media)
   - [Dificultad alta](#condicionales-dificultad-alta)
3. [Bucles](#3-bucles)
   - [Dificultad baja](#bucles-dificultad-baja)
   - [Dificultad media](#bucles-dificultad-media)
   - [Dificultad alta](#bucles-dificultad-alta)
4. [Colecciones](#4-colecciones)
   - [Dificultad baja](#colecciones-dificultad-baja)
   - [Dificultad media](#colecciones-dificultad-media)
   - [Dificultad alta](#colecciones-dificultad-alta)
5. [Funciones](#5-funciones)
   - [Dificultad baja](#funciones-dificultad-baja)
   - [Dificultad media](#funciones-dificultad-media)
   - [Dificultad alta](#funciones-dificultad-alta)
6. [Ficheros](#6-ficheros)
   - [Dificultad media](#ficheros-dificultad-media)
7. [Repaso](#7-repaso)
   - [Dificultad baja](#repaso-dificultad-baja)
   - [Dificultad media](#repaso-dificultad-media)
   - [Dificultad alta](#repaso-dificultad-alta)
   - [Simulacro de examen](#repaso-simulacro-de-examen)

---

## 1. Variables y operaciones

[⬆ Volver al índice](#índice)

Retos para practicar la entrada y salida de datos, las variables y las
operaciones aritméticas (incluidas la división entera `//` y el resto `%`).

---

### Variables y operaciones: dificultad baja

[⬆ Volver al índice](#índice)

#### Media de dos números

Escriba un programa que pida dos números y escriba su media aritmética.

```text
CÁLCULO DE LA MEDIA DE DOS NÚMEROS
Escriba un número: 100
Escriba otro número: 5
La media aritmética de 100.0 y 5.0 es 52.5
```

```text
CÁLCULO DE LA MEDIA DE DOS NÚMEROS
Escriba un número: 5.5
Escriba otro número: 8
La media aritmética de 5.5 y 8.0 es 6.75
```

#### Índice de masa corporal

Escriba un programa que pida el peso (en kilogramos) y la altura (en metros) de
una persona y calcule su índice de masa corporal (IMC) con un decimal.

```text
CÁLCULO DEL ÍNDICE DE MASA CORPORAL (IMC)
¿Cuánto pesa? 78
¿Cuánto mide en metros? 1.73
Su imc es 26.1
Un imc muy alto indica obesidad. Los valores normales de imc están entre 20 y 25,
pero esos límites dependen de la edad, del sexo, de la constitución física, etc.
```

> **Nota:** `imc = peso / altura ** 2`. Para redondear se puede usar
> `round(imc, 1)`.

#### Pies y pulgadas

##### Apartado 1

Escriba un programa que pida una distancia en pulgadas y la escriba en
centímetros.

```text
CONVERTIDOR DE PULGADAS A CENTÍMETROS
Escriba una cantidad de pulgadas: 9
9 pulgadas son 22.86 cm
```

##### Apartado 2

Escriba un programa que pida una distancia en pies y la escriba en centímetros.

```text
CONVERTIDOR DE PIES A CENTÍMETROS
Escriba una cantidad de pies: 4
4 pies son 121.92 cm
```

##### Apartado 3

Escriba un programa que pida una distancia en pies y pulgadas y la escriba en
centímetros.

```text
CONVERTIDOR DE PIES Y PULGADAS A CENTÍMETROS
Escriba una cantidad de pies: 4
Escriba una cantidad de pulgadas: 9
4 pies y 9 pulgadas son 144.78 cm
```

> **Nota:** Un pie son 12 pulgadas y una pulgada son 2,54 cm.

#### Celsius a Fahrenheit

Escriba un programa que pida una temperatura en grados Celsius y la escriba en
grados Fahrenheit.

```text
CONVERTIDOR DE GRADOS CELSIUS A GRADOS FAHRENHEIT
Escriba una temperatura en grados Celsius: 36.5
36.5 ºC son 97.7 ºF
```

> **Nota:** `F = 1.8 * C + 32`

#### Fahrenheit a Celsius

Escriba un programa que pida una temperatura en grados Fahrenheit y la escriba
en grados Celsius.

```text
CONVERTIDOR DE GRADOS FAHRENHEIT A GRADOS CELSIUS
Escriba una temperatura en grados Fahrenheit: 451
451.0 ºF son 232.8 ºC
```

> **Nota:** `C = (F - 32) / 1.8`

#### Segundos a minutos

Escriba un programa que pida una cantidad de segundos y escriba cuántos minutos
y segundos son.

```text
CONVERTIDOR DE SEGUNDOS A MINUTOS
Escriba una cantidad de segundos: 1234
1234 segundos son 20 minutos y 34 segundos
```

```text
CONVERTIDOR DE SEGUNDOS A MINUTOS
Escriba una cantidad de segundos: 120
120 segundos son 2 minutos y 0 segundos
```

> **Nota:** Use la división entera (`//`) y el resto (`%`).

---

### Variables y operaciones: dificultad media

[⬆ Volver al índice](#índice)

#### Segundos a horas y minutos

Escriba un programa que pida una cantidad de segundos y escriba cuántas horas,
minutos y segundos son.

```text
CONVERTIDOR DE SEGUNDOS A HORAS Y MINUTOS
Escriba una cantidad de segundos: 12345
12345 segundos son 3 horas, 25 minutos y 45 segundos
```

#### Gruesas y docenas

Escriba un programa que pida una cantidad entera y escriba cuántas gruesas,
docenas y unidades son. Una gruesa son doce docenas.

```text
CONVERTIDOR A GRUESAS Y DOCENAS
Escriba una cantidad (entera): 12345
12345 unidades son 85 gruesas, 8 docenas y 9 unidades
```

#### Kens y shakus

Escriba un programa que convierta centímetros a kens y shakus (unidades
japonesas). Un ken son 6 shakus y un shaku mide 30,3 cm. Si el número no es
positivo, el programa debe avisar. Los shakus se escriben con dos decimales.

```text
CONVERTIDOR DE CENTÍMETROS A KENS Y SHAKUS
Escriba la cantidad de centímetros: -5
Por favor, escriba un número positivo.
```

```text
CONVERTIDOR DE CENTÍMETROS A KENS Y SHAKUS
Escriba la cantidad de centímetros: 2000
2000 cm son 66.01 shakus, es decir 11 ken(s) y 0.01 shaku(s).
```

```text
CONVERTIDOR DE CENTÍMETROS A KENS Y SHAKUS
Escriba la cantidad de centímetros: 9876
9876 cm son 325.94 shakus, es decir 54 ken(s) y 1.94 shaku(s).
```

#### Libras, chelines, coronas y peniques

Escriba un programa que convierta una cantidad de peniques en libras,
chelines, coronas y peniques (moneda británica antigua): una libra son 20
chelines, un chelín son 12 peniques y una corona son 5 peniques.

```text
CONVERTIDOR A LIBRAS, CHELINES, CORONAS Y PENIQUES
Escriba la cantidad de peniques: 258
258 peniques son 1 libras, 1 chelines, 1 coronas y 1 peniques.
```

```text
CONVERTIDOR A LIBRAS, CHELINES, CORONAS Y PENIQUES
Escriba la cantidad de peniques: 31
31 peniques son 0 libras, 2 chelines, 1 coronas y 2 peniques.
```

#### Área, perímetro y diagonal de un rectángulo

Escriba un programa que pida la anchura y la altura de un rectángulo y escriba
su área, su perímetro y la longitud de su diagonal. Si algún valor no es mayor
que cero, el programa debe avisar.

```text
CÁLCULO DE DATOS DE UN RECTÁNGULO
Escriba la anchura del rectángulo: -4
Escriba la altura del rectángulo: 3
Por favor, escriba valores mayores que cero.
```

```text
CÁLCULO DE DATOS DE UN RECTÁNGULO
Escriba la anchura del rectángulo: 35
Escriba la altura del rectángulo: 43
La superficie del rectángulo es 1505.0
El perímetro del rectángulo es 156.0
La diagonal del rectángulo mide 55.4
```

> **Nota:** Por el teorema de Pitágoras, `diagonal² = anchura² + altura²`. La
> raíz cuadrada se puede calcular elevando a 0.5.

---

### Variables y operaciones: dificultad alta

[⬆ Volver al índice](#índice)

#### Día de la semana

Escriba un programa que calcule el día de la semana de cualquier fecha a partir
de 1583 (calendario gregoriano). Se utiliza el algoritmo de Claus Tøndering
(todas las divisiones son enteras):

- A = cociente de (14 − mes) / 12
- B = año − A
- C = mes + 12 · A − 2
- D = cociente de B / 4
- E = cociente de B / 100
- F = cociente de B / 400
- G = cociente de (31 · C) / 12
- H = día + B + D − E + F + G
- I = resto de H / 7

Si I vale 0 es domingo, si vale 1 es lunes, si vale 2 es martes, etc.

```text
CÁLCULO DEL DÍA DE LA SEMANA
Escriba el número de día: 15
Escriba el número de mes: 2
Escriba el número de año (a partir de 1583): 1564
¡Le he pedido un año posterior a 1582!
```

```text
CÁLCULO DEL DÍA DE LA SEMANA
Escriba el número de día: 24
Escriba el número de mes: 2
Escriba el número de año (a partir de 1583): 2017
El día 24 del mes 2 de 2017 es viernes
```

```text
CÁLCULO DEL DÍA DE LA SEMANA
Escriba el número de día: 31
Escriba el número de mes: 7
Escriba el número de año (a partir de 1583): 1990
El día 31 del mes 7 de 1990 es martes
```

> **Nota:** No hace falta comprobar que la fecha sea correcta, solo que el año
> sea posterior a 1582.

#### Dígito de control de una cuenta bancaria

Escriba un programa que calcule el primer dígito de control de una cuenta
bancaria (el que corresponde a la entidad y la oficina):

- Las 4 cifras de la entidad se multiplican, de izquierda a derecha, por 4, 8,
  5 y 10.
- Las 4 cifras de la oficina se multiplican, de izquierda a derecha, por 9, 7,
  3 y 6.
- Se suman todos los resultados y se calcula el resto de dividir entre 11.
- El dígito de control es 11 menos ese resto. Si sale 10, el dígito es 1; si
  sale 11, el dígito es 0.

```text
DÍGITO DE CONTROL CUENTA CORRIENTE
Escriba el primer dígito de la entidad: 2
Escriba el segundo dígito de la entidad: 0
Escriba el tercer dígito de la entidad: 3
Escriba el cuarto dígito de la entidad: 8
Escriba el primer dígito de la oficina: 6
Escriba el segundo dígito de la oficina: 4
Escriba el tercer dígito de la oficina: 3
Escriba el cuarto dígito de la oficina: 3
El dígito de control es 8.
Programa terminado
```

```text
DÍGITO DE CONTROL CUENTA CORRIENTE
Escriba el primer dígito de la entidad: -2
...
Escriba el cuarto dígito de la entidad: 88
...
Lo siento. No ha escrito correctamente los dígitos.
Programa terminado
```

> **Nota:** Otros ejemplos para comprobar: 0375 1281 → 3; 0038 3676 → 1;
> 9517 5646 → 0; 8194 7118 → 7.

---

## 2. Condicionales

[⬆ Volver al índice](#índice)

Retos para practicar la toma de decisiones.

> **Nota:** Para generar números al azar se usa `random.randint(a, b)` después de escribir `import random`. Por ejemplo, `random.randint(1, 6)` simula un dado.

---

### Condicionales: dificultad baja

[⬆ Volver al índice](#índice)

#### Par e impar

En los cuatro apartados el programa pide primero un número par y después un
número impar (positivos o negativos). Lo que cambia es **cuándo y cómo** avisa
de los errores.

##### Apartado 1

Si uno o los dos valores no son correctos, se muestra un único aviso al final.

```text
PAR E IMPAR (1)
Escriba un número par: -42
Escriba un número impar: 55
¡Gracias por su colaboración!
```

```text
PAR E IMPAR (1)
Escriba un número par: 9
Escriba un número impar: 2
Uno o más de los valores que ha escrito no son correctos.
Ejecute de nuevo el programa para volver a intentarlo.
```

##### Apartado 2

Si el número par no es correcto, se avisa y el programa termina sin pedir el
impar. Si es correcto, se pide el impar y se avisa si no lo es.

```text
PAR E IMPAR (2)
Escriba un número par: 11
No ha escrito un número par.
Ejecute de nuevo el programa para volver a intentarlo.
```

```text
PAR E IMPAR (2)
Escriba un número par: -8
Escriba un número impar: 16
No ha escrito un número impar.
Ejecute de nuevo el programa para volver a intentarlo.
```

##### Apartado 3

Se piden los dos números y, al final, se muestra un aviso por cada valor
incorrecto.

```text
PAR E IMPAR (3)
Escriba un número par: -7
Escriba un número impar: 12
No ha escrito un número par.
No ha escrito un número impar.
Ejecute de nuevo el programa para volver a intentarlo.
```

##### Apartado 4

Se avisa de cada error justo después de escribir el número, sin dejar de pedir
el siguiente.

```text
PAR E IMPAR (4)
Escriba un número par: 35
No ha escrito un número par.
Escriba un número impar: 53
Ejecute de nuevo el programa para volver a intentarlo.
```

```text
PAR E IMPAR (4)
Escriba un número par: -7
No ha escrito un número par.
Escriba un número impar: 12
No ha escrito un número impar.
Ejecute de nuevo el programa para volver a intentarlo.
```

#### Divisor de números

##### Apartado 1

Escriba un programa que pida dos números enteros y escriba si la división es
exacta o no, con el cociente y, si no es exacta, el resto.

```text
DIVISOR DE NÚMEROS
Escriba el dividendo: 14
Escriba el divisor: 5
La división no es exacta. Cociente: 2 Resto: 4
```

```text
DIVISOR DE NÚMEROS
Escriba el dividendo: 20
Escriba el divisor: 4
La división es exacta. Cociente: 5
```

##### Apartado 2

Modifique el programa anterior para que tenga en cuenta que no se puede dividir
por cero.

```text
DIVISOR DE NÚMEROS
Escriba el dividendo: 20
Escriba el divisor: 0
No se puede dividir por cero.
```

#### Comparador de números

Escriba un programa que pida dos números y escriba cuál es el menor y cuál el
mayor, o que son iguales.

```text
COMPARADOR DE NÚMEROS
Escriba un número: 23
Escriba otro número: 14.5
Menor: 14.5; Mayor: 23.0
```

```text
COMPARADOR DE NÚMEROS
Escriba un número: 5.0
Escriba otro número: 5
Los dos números son iguales.
```

#### Comparador de años

##### Apartado 1

Escriba un programa que pida el año actual y un año cualquiera y escriba
cuántos años han pasado desde ese año o cuántos faltan para llegar a él.

```text
COMPARADOR DE AÑOS
¿En qué año estamos?: 2019
Escriba un año cualquiera: 2024
Para llegar al año 2024 faltan 5 años.
```

```text
COMPARADOR DE AÑOS
¿En qué año estamos?: 2019
Escriba un año cualquiera: 1997
Desde el año 1997 han pasado 22 años.
```

```text
COMPARADOR DE AÑOS
¿En qué año estamos?: 2019
Escriba un año cualquiera: 2019
¡Son el mismo año!
```

##### Apartado 2

Modifique el programa anterior para que, si la diferencia es de un año, la
frase se escriba en singular.

```text
COMPARADOR DE AÑOS
¿En qué año estamos?: 2020
Escriba un año cualquiera: 2021
Para llegar al año 2021 falta 1 año.
```

#### Distancia entre dos números

Escriba un programa que pida dos números y escriba la distancia entre ellos,
**sin usar la función `abs()`**.

```text
DISTANCIA
Escriba un número: 7
Escriba otro número: 10
La distancia entre 7.0 y 10.0 es 3.0
```

```text
DISTANCIA
Escriba un número: -6
Escriba otro número: 6
La distancia entre -6.0 y 6.0 es 12.0
```

#### Dados (1)

Escriba un programa que simule un juego en el que dos jugadores, Alberto y
Bárbara, tiran un dado. Gana quien saque el valor más alto; si sacan lo mismo,
empatan.

```text
JUEGO DE DADOS (1)
Alberto ha sacado un 4.
Bárbara ha sacado un 6.
Ha ganado Bárbara.
```

```text
JUEGO DE DADOS (1)
Alberto ha sacado un 4.
Bárbara ha sacado un 4.
Han empatado.
```

---

### Condicionales: dificultad media

[⬆ Volver al índice](#índice)

#### Comparador de múltiplos

##### Apartado 1

Escriba un programa que pida dos números enteros y escriba si el mayor es
múltiplo del menor.

```text
COMPARADOR DE MÚLTIPLOS
Escriba un número: 6
Escriba otro número: 48
48 es múltiplo de 6.
```

```text
COMPARADOR DE MÚLTIPLOS
Escriba un número: 6
Escriba otro número: 49
49 no es múltiplo de 6.
```

##### Apartado 2

Modifique el programa anterior para que avise si se escriben valores negativos
o nulos.

```text
COMPARADOR DE MÚLTIPLOS
Escriba un número: 5
Escriba otro número: -10
Lo siento, este programa no admite valores negativos.
```

```text
COMPARADOR DE MÚLTIPLOS
Escriba un número: 0
Escriba otro número: 5
Lo siento, este programa no admite valores nulos.
```

#### Comparador de tres números

Escriba un programa que pida tres números y escriba si son los tres iguales, si
hay dos iguales o si son los tres distintos.

```text
COMPARADOR DE TRES NÚMEROS
Escriba un número: 6
Escriba otro número: 6.5
Escriba otro número más: 6
Ha escrito uno de los números dos veces.
```

```text
COMPARADOR DE TRES NÚMEROS
Escriba un número: 4.3
Escriba otro número: 5.14
Escriba otro número más: -6
Los tres números que ha escrito son distintos.
```

#### Años bisiestos

Escriba un programa que pida un año y escriba si es bisiesto o no, explicando
el motivo. Los años bisiestos son múltiplos de 4, pero los múltiplos de 100 no
lo son, aunque los múltiplos de 400 sí.

```text
COMPROBADOR DE AÑOS BISIESTOS
Escriba un año y le diré si es bisiesto: 2012
El año 2012 es un año bisiesto porque es múltiplo de 4 sin ser múltiplo de 100.
```

```text
COMPROBADOR DE AÑOS BISIESTOS
Escriba un año y le diré si es bisiesto: 2010
El año 2010 no es un año bisiesto.
```

```text
COMPROBADOR DE AÑOS BISIESTOS
Escriba un año y le diré si es bisiesto: 2000
El año 2000 es un año bisiesto porque es múltiplo de 400.
```

```text
COMPROBADOR DE AÑOS BISIESTOS
Escriba un año y le diré si es bisiesto: 1900
El año 1900 no es un año bisiesto porque es múltiplo de 100 sin ser múltiplo de 400.
```

#### Ecuación de primer grado

Escriba un programa que pida los coeficientes de una ecuación de primer grado
(`a x + b = 0`) y escriba la solución. La ecuación puede no tener solución,
tener una única solución (`x = -b / a`) o cumplirse para todos los números.

```text
ECUACIÓN A X + B = 0
Escriba el valor del coeficiente a: 0
Escriba el valor del coeficiente b: 3
La ecuación no tiene solución.
```

```text
ECUACIÓN A X + B = 0
Escriba el valor del coeficiente a: 4.2
Escriba el valor del coeficiente b: 21
La ecuación tiene una solución: -5.0
```

```text
ECUACIÓN A X + B = 0
Escriba el valor del coeficiente a: 0
Escriba el valor del coeficiente b: 0
Todos los números son solución.
```

#### Cálculo de áreas

Escriba un programa que pregunte si se quiere calcular el área de un triángulo
o la de un círculo. Si se elige triángulo (`T` o `t`), pide base y altura; si se
elige círculo (`C` o `c`), pide el radio. Después escribe el área.

```text
CÁLCULO DE ÁREAS
Elija una figura geométrica:
a) Triángulo
b) Círculo
¿Qué figura quiere calcular (Escriba T o C)? T
Escriba la base: 3
Escriba la altura: 5.5
Un triángulo de base 3.0 y altura 5.5 tiene un área de 8.25
```

```text
CÁLCULO DE ÁREAS
Elija una figura geométrica:
a) Triángulo
b) Círculo
¿Qué figura quiere calcular (Escriba T o C)? C
Escriba el radio: 2
Un círculo de radio 2.0 tiene un área de 12.566368
```

> **Nota:** Área del triángulo: `base * altura / 2`. Área del círculo:
> `pi * radio ** 2`, con `pi = 3.141592`.

#### ¿Más cerca del primero o del segundo?

Escriba un programa que pida tres números y diga si el tercero está más cerca
del primero o del segundo (sin usar `abs()`).

```text
MÁS CERCA, MÁS LEJOS
Escriba un número: 6
Escriba otro número: 8
Escriba otro número más: 3
3 está más cerca de 6 que de 8
```

```text
MÁS CERCA, MÁS LEJOS
Escriba un número: 7
Escriba otro número: 7
Escriba otro número más: 10
10 está a la misma distancia de 7 que de 7
```

#### Litros, galones y pintas

Escriba un programa que convierta litros en galones y pintas, o galones y
pintas en litros. Una pinta son 0,56826 litros y un galón son 8 pintas. Los
litros se escriben con 2 decimales, los galones sin decimales y las pintas con 1
decimal.

```text
GALONES Y PINTAS
Este programa permite:
a. Convertir litros en galones y pintas.
b. Convertir galones y pintas en litros.
Elija una opción: a
Convertir litros en galones y pintas
Número de litros: 5
5.0 litros son 1 galones y 0.8 pintas.
Programa terminado
```

```text
GALONES Y PINTAS
...
Elija una opción: b
Convertir galones y pintas en litros
Número de galones: 3
Número de pintas: 7
3 galones y 7.0 pintas son 17.62 litros.
Programa terminado
```

```text
GALONES Y PINTAS
...
Elija una opción: 2
Debe escribir a o b.
Programa terminado
```

#### Punto y circunferencia

Escriba un programa que pida el centro y el radio de una circunferencia y las
coordenadas de un punto, y diga si el punto está sobre la circunferencia,
dentro o fuera.

```text
PUNTO Y CIRCUNFERENCIA
Escriba la coordenada X del centro de la circunferencia: 30
Escriba la coordenada Y del centro de la circunferencia: 40
Escriba el radio de la circunferencia: 50
Escriba la coordenada X del punto: 0
Escriba la coordenada Y del punto: 0
El punto está sobre la circunferencia.
Programa terminado
```

```text
PUNTO Y CIRCUNFERENCIA
Escriba la coordenada X del centro de la circunferencia: -10
Escriba la coordenada Y del centro de la circunferencia: 6.5
Escriba el radio de la circunferencia: 20
Escriba la coordenada X del punto: 5
Escriba la coordenada Y del punto: 15
El punto está dentro de la circunferencia.
Programa terminado
```

> **Nota:** La distancia entre `(x1, y1)` y `(x2, y2)` es
> `((x2 - x1) ** 2 + (y2 - y1) ** 2) ** 0.5`.

#### Dados (2)

Dos jugadores, Carmen y David, tiran dos dados cada uno. Gana quien sume más
puntos. Si suman lo mismo, gana quien haya sacado el dado más alto. Si también
coincide, empatan.

```text
JUEGO DE DADOS (2)
Carmen ha sacado un 2 y un 4.
David ha sacado un 1 y un 5.
Ha ganado David.
```

```text
JUEGO DE DADOS (2)
Carmen ha sacado un 3 y un 5.
David ha sacado un 5 y un 3.
Han empatado.
```

#### Dados (3)

Dos jugadores, Elena y Fernando, tiran dos dados cada uno. Gana quien saque el
dado más alto. Si coincide, decide el otro dado. Si también coincide, empatan.

```text
JUEGO DE DADOS (3)
Elena ha sacado un 2 y un 5.
Fernando ha sacado un 4 y un 4.
Ha ganado Elena.
```

```text
JUEGO DE DADOS (3)
Elena ha sacado un 2 y un 4.
Fernando ha sacado un 3 y un 4.
Ha ganado Fernando.
```

#### El quince

Dos jugadores, Gloria y Héctor, sacan tres cartas al azar (del 1 al 10). Gana
quien sume más puntos sin pasarse de quince. Quien se pasa de quince, pierde.

```text
JUEGO DEL QUINCE
Gloria ha sacado un 8, un 2 y un 1.
Héctor ha sacado un 8, un 7 y un 2.
Ha ganado Gloria.
```

```text
JUEGO DEL QUINCE
Gloria ha sacado un 3, un 9 y un 5.
Héctor ha sacado un 8, un 2 y un 6.
No ha ganado nadie.
```

```text
JUEGO DEL QUINCE
Gloria ha sacado un 1, un 4 y un 8.
Héctor ha sacado un 8, un 2 y un 3.
Han empatado.
```

#### Piedra, papel, ¡tijera!

##### Apartado 1

Escriba un programa que simule una partida de piedra, papel o tijera entre Inés
y Juan. Piedra gana a tijera, tijera gana a papel y papel gana a piedra. Use
`random.randrange()` de forma que el 1 sea piedra, el 2 papel y el 3 tijera.

```text
PIEDRA, PAPEL, ... ¡TIJERA!
Inés ha sacado piedra.
Juan ha sacado papel.
Ha ganado Juan.
```

```text
PIEDRA, PAPEL, ... ¡TIJERA!
Inés ha sacado tijera.
Juan ha sacado tijera.
Han empatado.
```

##### Apartado 2

Resuelva el apartado anterior usando `random.choice()` para elegir
directamente entre `"piedra"`, `"papel"` y `"tijera"`.

##### Apartado 3

Amplíe el programa anterior con dos opciones más. Las reglas son: tijera corta
papel, papel tapa piedra, piedra aplasta lagarto, lagarto envenena a Spock,
Spock rompe tijera, tijera decapita lagarto, lagarto devora papel, papel
desautoriza a Spock, Spock vaporiza piedra y piedra aplasta tijera.

---

### Condicionales: dificultad alta

[⬆ Volver al índice](#índice)

#### Ecuación de segundo grado

Escriba un programa que pida los coeficientes de una ecuación de segundo grado
(`a x² + b x + c = 0`) y escriba la solución. Puede no tener solución real,
tener una solución, tener dos soluciones o cumplirse para todos los números.

```text
ECUACIÓN A X² + B X + C = 0
Escriba el valor del coeficiente a: 2
Escriba el valor del coeficiente b: -7
Escriba el valor del coeficiente c: 3
La ecuación tiene dos soluciones: 3.0 y 0.5
```

Casos para comprobar el programa:

| a | b | c | Resultado |
| --- | --- | --- | --- |
| 1 | -2 | 2 | Sin solución real |
| 2 | -7 | 3 | Dos soluciones: 0.5 y 3.0 |
| 1 | 2 | 1 | Una solución: -1.0 |
| 0 | 0 | 5 | Sin solución |
| 0 | 0 | 0 | Todos los números son solución |
| 0 | 3 | 2 | Una solución: -0.666... |

> **Nota:** Si hay dos soluciones, `x = (-b ± √(b² - 4ac)) / (2a)`.

#### Centímetros a kilómetros, metros y centímetros

##### Apartado 1

Escriba un programa que pida una distancia en centímetros y la escriba en
kilómetros, metros y centímetros.

```text
CONVERTIDOR DE CM A KM, M Y CM
Escriba una distancia en centímetros: 0
Escriba una distancia mayor que cero.
```

```text
CONVERTIDOR DE CM A KM, M Y CM
Escriba una distancia en centímetros: 43210
43210 centímetros son 0 km 432 m 10 cm.
```

##### Apartado 2

Modifique el programa anterior para que no escriba las unidades que valen cero.

```text
Escriba una distancia en centímetros: 100
100 centímetros son 1 m.
```

```text
Escriba una distancia en centímetros: 100001
100001 centímetros son 1 km 1 cm.
```

##### Apartado 3

Modifique el programa anterior para que escriba comas entre las unidades.

```text
Escriba una distancia en centímetros: 100510
100510 centímetros son 1 km, 5 m, 10 cm.
```

```text
Escriba una distancia en centímetros: 100100
100100 centímetros son 1 km, 1 m.
```

##### Apartado 4

Modifique el programa anterior para que escriba «y» antes de la última unidad.

```text
Escriba una distancia en centímetros: 100510
100510 centímetros son 1 km, 5 m y 10 cm.
```

```text
Escriba una distancia en centímetros: 100100
100100 centímetros son 1 km y 1 m.
```

#### ¿Existe la fecha?

Escriba un programa que pida una fecha (día, mes y año) y diga si existe.
Enero, marzo, mayo, julio, agosto, octubre y diciembre tienen 31 días; abril,
junio, septiembre y noviembre, 30; febrero, 28, o 29 en años bisiestos.

```text
COMPROBACIÓN DE FECHA
Escriba el número de día: 24
Escriba el número de mes: 2
Escriba el número de año: 2017
El día 24 del mes 2 del año 2017 existe.
```

```text
COMPROBACIÓN DE FECHA
Escriba el número de día: 0
Escriba el número de mes: 13
Escriba el número de año: 1999
El día 0 del mes 13 del año 1999 no existe.
```

```text
COMPROBACIÓN DE FECHA
Escriba el número de día: 29
Escriba el número de mes: 2
Escriba el número de año: 1900
El día 29 del mes 2 del año 1900 no existe.
```

#### ¿Sucesión aritmética o geométrica?

Escriba un programa que pida tres números y diga si forman una sucesión
aritmética (la diferencia entre términos consecutivos es constante), una
geométrica (el cociente es constante) o ninguna.

```text
SUCESIONES
Escriba un número: 5
Escriba otro número: 5
Escriba otro número más: 5
5 5 5 forman una sucesión aritmética de diferencia 0 y una sucesión geométrica de razón 1.0
```

```text
SUCESIONES
Escriba un número: 3
Escriba otro número: 9
Escriba otro número más: 27
3 9 27 forman una sucesión geométrica de razón 3.0
```

```text
SUCESIONES
Escriba un número: 2
Escriba otro número: -1
Escriba otro número más: 4
2 -1 4 no forman ni una sucesión aritmética ni geométrica
```

> **Nota:** Cuidado con los ceros al dividir. Casos para probar: `0 0 0`
> (aritmética de diferencia 0 y geométrica de cualquier razón), `4 0 0`
> (geométrica de razón 0), `2 4 6`, `2 4 8`, y que no son sucesiones: `3 6 10`,
> `0 0 6`, `1 5 0`, `3 0 2`.

---

## 3. Bucles

[⬆ Volver al índice](#índice)

Retos para practicar la repetición de instrucciones.

> **Nota:** Para generar números al azar se usa `random.randint(a, b)` después de escribir `import random`. Por ejemplo, `random.randint(1, 6)` simula un dado.

> **Nota:** En los dibujos, `print("* ", end="")` escribe un asterisco y un
> espacio sin saltar de línea, y `print()` salta de línea.

---

### Bucles: dificultad baja

[⬆ Volver al índice](#índice)

#### Pares e impares

Escriba un programa que pida dos números enteros y escriba qué números son
pares y cuáles impares desde el primero hasta el segundo. Si el segundo número
no es mayor o igual que el primero, el programa debe volver a pedirlo.

```text
Escriba un número entero: 5
Escriba otro número entero mayor o igual que 5: 3
¡Le he pedido un número mayor o igual que 5! Escríbalo de nuevo: 9
El número 5 es impar.
El número 6 es par.
El número 7 es impar.
El número 8 es par.
El número 9 es impar.
```

> **Nota:** Un número es par cuando `numero % 2 == 0`.

#### Divisores

Escriba un programa que pida un número entero mayor que cero y escriba sus
divisores.

```text
Escriba un número entero mayor que cero: -5
¡Le he pedido un número entero mayor que cero!
```

```text
Escriba un número entero mayor que cero: 200
Los divisores de 200 son 1 2 4 5 8 10 20 25 40 50 100 200
```

> **Nota:** Ningún divisor (salvo el propio número) es mayor que la mitad del
> número, así que el bucle puede llegar solo hasta la mitad y añadir el propio
> número al final.

#### Mayores que el primero y que el anterior

##### Apartado 1

Escriba un programa que pida cuántos valores se van a introducir, los pida y
escriba un aviso cada vez que un valor no sea mayor que el primero.

```text
¿Cuántos valores va a introducir? -1
¡Imposible!
```

```text
¿Cuántos valores va a introducir? 4
Escriba el número 1: 6
Escriba un número mayor que 6: 8
Escriba un número mayor que 6: 3
¡3 no es mayor que 6!
Escriba un número mayor que 6: 10
Gracias por su colaboración.
```

##### Apartado 2

Igual que el apartado anterior, pero cada valor se compara con el valor
anterior, no con el primero.

```text
¿Cuántos valores va a introducir? 4
Escriba el número 1: 6
Escriba un número mayor que 6: 8
Escriba un número mayor que 8: 7
¡7 no es mayor que 8!
Escriba un número mayor que 7: 10
Gracias por su colaboración.
```

#### Distintos al anterior

Escriba un programa que pida cuántos números se van a introducir, los pida y
escriba un aviso cada vez que un número no sea distinto del anterior.

```text
¿Cuántos valores va a introducir? -1
¡Imposible!
```

```text
¿Cuántos valores va a introducir? 4
Escriba un número: 6
Escriba un número distinto de 6: 10
Escriba un número distinto de 10: 10
¡10 no es distinto de 10!
Escriba un número distinto de 10: 9
Gracias por su colaboración
```

#### Contar negativos

Escriba un programa que pida cuántos números se van a introducir, los pida y
escriba cuántos de ellos son negativos. El mensaje final debe usar singular o
plural según corresponda.

```text
¿Cuántos números va a introducir? 0
¡Imposible!
```

```text
¿Cuántos números va a introducir? 2
Escriba el número 1: 4
Escriba el número 2: -3
Ha escrito 1 número negativo.
```

```text
¿Cuántos números va a introducir? 5
Escriba el número 1: -1
Escriba el número 2: 7
Escriba el número 3: -8
Escriba el número 4: 2
Escriba el número 5: -6
Ha escrito 3 números negativos.
```

#### Contar pares e impares

Escriba un programa que pida cuántos valores se van a introducir, los pida y
escriba cuántos son pares y cuántos impares.

```text
¿Cuántos valores va a introducir? 4
Escriba el número 1: 3
Escriba el número 2: 8
Escriba el número 3: 10
Escriba el número 4: 7
Ha escrito 2 números pares y 2 números impares.
Gracias por su colaboración.
```

#### Suma de pares e impares

Escriba un programa que pida cuántos números enteros se van a escribir, los
pida y escriba la suma de los pares y la suma de los impares.

```text
SUMADOR DE PARES E IMPARES
¿Cuántos números va a escribir? 4
Escriba un número entero: 6
Escriba un número entero: 9
Escriba un número entero: 7
Escriba un número entero: 2
La suma de los números pares que ha escrito es 8
La suma de los números impares que ha escrito es 16
Programa terminado
```

#### Suma de valores

Escriba un programa que pida cuántos valores se van a introducir (pueden ser
decimales), los pida y escriba su suma.

```text
¿Cuántos valores va a introducir? 3
Escriba el número 1: 2.5
Escriba el número 2: 4
Escriba el número 3: -1
La suma de los números que ha escrito es 5.5
```

#### Suma entre valores

##### Apartado 1

Escriba un programa que pida dos números enteros y escriba la suma de todos
los enteros desde el primero hasta el segundo. El primero debe ser positivo y
el segundo mayor que el primero; si no, se vuelven a pedir.

```text
Escriba un número entero positivo: -3
¡Le he pedido un número positivo! Escríbalo de nuevo: 3
Escriba un número entero mayor que 3: 1
¡Le he pedido un número mayor que 3! Escríbalo de nuevo: 7
La suma desde 3 hasta 7 es 25
```

##### Apartado 2

Mejore el programa anterior para que escriba también la suma término a término.

```text
Escriba un número entero positivo: 3
Escriba un número entero mayor que 3: 7
3 + 4 + 5 + 6 + 7 = 25
```

> **Nota:** Utilice dos bucles `for`: uno para calcular la suma y otro para
> escribir la línea final.

#### Factorial

Escriba un programa que pida un número entero mayor que cero y escriba su
factorial.

```text
Escriba un número entero mayor que cero: -5
¡Le he pedido un número entero mayor que cero!
```

```text
Escriba un número entero mayor que cero: 5
5! = 120
```

> **Nota:** El factorial de 0 es 1, así que el programa también podría aceptar
> el 0.

#### Sucesiones aritméticas

Escriba tres programas que muestren las cinco secuencias siguientes. Cada
programa debe usar `range()` con un número distinto de argumentos: el primero
con un argumento, el segundo con dos y el tercero con tres.

```text
2 4 6 8 10 12 14 16 18 20
20 22 24 26 28 30 32 34
10 14 18 22 26 30
40 35 30 25 20 15 10 5 0
1 2 3 4 5 6 7 8 9 10
```

> **Nota:** Basta con un espacio entre valores. En una sucesión aritmética la
> diferencia entre términos es el número por el que se multiplica la variable
> del bucle.

#### Tirada de dados

Escriba un programa que pida un número de dados y muestre el valor de cada uno
obtenido al azar.

```text
TIRADA DE DADOS
Número de dados: 0
¡Imposible!
```

```text
TIRADA DE DADOS
Número de dados: 5
Dados: 3 5 1 1 3
```

#### Tiradas de dado

Escriba un programa que pida un número de jugadores (al menos 2) y tire un dado
para cada uno.

```text
TIRADAS DE DADO
Número de jugadores: 1
¡Imposible!
```

```text
TIRADAS DE DADO
Número de jugadores: 4
Jugador 1: 3
Jugador 2: 3
Jugador 3: 5
Jugador 4: 1
```

#### ¿Continuar o terminar?

En cada apartado el programa repite la pregunta hasta que la respuesta
indique que hay que terminar y, al acabar, escribe `¡Hasta la vista!`. Fíjese
en que la comparación de textos distingue mayúsculas, minúsculas y tildes.

##### Apartado 1

El programa continúa solo si se responde exactamente `sí` (en minúsculas y con
tilde).

```text
¿Quiere continuar? sí
¿Quiere continuar? sí
¿Quiere continuar? Sí
¡Hasta la vista!
```

##### Apartado 2

El programa termina solo si se responde exactamente `SI` (en mayúsculas y sin
tilde).

```text
¿Quiere terminar? no
¿Quiere terminar? SÍ
¿Quiere terminar? SI
¡Hasta la vista!
```

##### Apartado 3

El programa termina solo si se responde exactamente `N`.

```text
¿Quiere terminar? (escriba N para terminar) n
¿Quiere terminar? (escriba N para terminar) tal vez
¿Quiere terminar? (escriba N para terminar) N
¡Hasta la vista!
```

##### Apartado 4

El programa continúa solo si se responde exactamente `no`.

```text
¿Quiere salir? no
¿Quiere salir? NO
¡Hasta la vista!
```

##### Apartado 5

El programa continúa si se responde `S` o `s`.

```text
¿Quiere continuar? (S/N) S
¿Quiere continuar? (S/N) s
¿Quiere continuar? (S/N) n
¡Hasta la vista!
```

##### Apartado 6

El programa termina si se responde `S` o `s`.

```text
¿Quiere terminar? (S/N) n
¿Quiere terminar? (S/N) quizás
¿Quiere terminar? (S/N) s
¡Hasta la vista!
```

#### Confirmar contraseña

##### Apartado 1

Escriba un programa que pida una contraseña y pida confirmarla hasta que las dos
coincidan.

```text
Escriba su contraseña: secreto
Confirme su contraseña: secretp
Las contraseñas no coinciden. Inténtelo de nuevo.
Escriba su contraseña: secreto
Confirme su contraseña: secreto
Contraseña confirmada.
```

##### Apartado 2

Mejore el programa anterior para que el usuario tenga como máximo 3 intentos para
confirmar la contraseña.

```text
Escriba su contraseña: secreto
Tiene 3 intentos para confirmar su contraseña.
Confirme su contraseña: secretp
Confirme su contraseña: Secreto
Confirme su contraseña: secret
Lo siento, no ha confirmado la contraseña. ¡Hasta la vista!
```

#### Hucha

##### Apartado 1

Escriba un programa que pida un objetivo de ahorro y vaya pidiendo cantidades
hasta que el total alcance o supere el objetivo.

```text
¿Cuánto quiere ahorrar? 100
Escriba una cantidad: 40
Escriba una cantidad: 35
Escriba una cantidad: 30
¡Objetivo conseguido! Ha ahorrado usted 105 euros.
```

##### Apartado 2

Mejore el programa anterior para que no acepte cantidades negativas.

```text
¿Cuánto quiere ahorrar? 50
Escriba una cantidad: 30
Escriba una cantidad: -10
Por favor, escriba una cantidad positiva.
Escriba una cantidad: 25
¡Objetivo conseguido! Ha ahorrado usted 55 euros.
```

#### Número mayor

Escriba un programa que pida dos números enteros y vuelva a pedir el segundo
hasta que sea mayor que el primero.

```text
NÚMERO MAYOR
Escriba un número: 8
Escriba un número mayor que 8: 5
5 no es mayor que 8. Inténtelo de nuevo: 8
8 no es mayor que 8. Inténtelo de nuevo: 12
Los números que ha escrito son 8 y 12.
```

#### Suma de números positivos

Escriba un programa que pida números hasta que se escriba uno negativo y
escriba la suma de los números escritos (sin contar el negativo).

```text
Escriba un número (negativo para terminar): 4
Escriba un número (negativo para terminar): 10
Escriba un número (negativo para terminar): -1
La suma de los números escritos es 14
```

#### Línea horizontal

```text
Anchura de la línea: 5
* * * * *
```

#### Línea horizontal con guiones

```text
Anchura de la línea: 5
* - - - *
```

#### Línea vertical

```text
Altura de la figura: 5
*
*
*
*
*
```

#### Línea vertical con barras

```text
Altura de la figura: 5
*
|
|
|
*
```

#### Rectángulo

```text
Anchura del rectángulo: 5
Altura del rectángulo: 3
* * * * *
* * * * *
* * * * *
```

#### Triángulo

```text
Altura del triángulo: 5
*
* *
* * *
* * * *
* * * * *
```

#### Triángulo invertido

```text
Altura del triángulo: 5
* * * * *
* * * *
* * *
* *
*
```

---

### Bucles: dificultad media

[⬆ Volver al índice](#índice)

#### Número primo

Escriba un programa que pida un número entero mayor que 1 y diga si es primo o
no.

```text
Escriba un número entero mayor que 1: 127
127 es primo.
```

```text
Escriba un número entero mayor que 1: 200
200 no es primo.
```

> **Notas:**
>
> - Basta con comprobar los posibles divisores hasta la raíz cuadrada del
>   número.
> - Pruebe con un número grande como `67867967`. Con un bucle `while` se puede
>   dejar de buscar en cuanto se encuentra un divisor.

#### Mayor, menor y media

Escriba un programa que pida cuántos valores se van a introducir, los pida y
escriba el mayor, el menor y la media aritmética.

```text
¿Cuántos valores va a introducir? 3
Escriba el número 1: 4
Escriba el número 2: 7
Escriba el número 3: 1
El mayor es 7.0, el menor es 1.0 y la media es 4.0
```

> **Nota:** Use variables auxiliares para el mayor y el menor, y dele como
> valor inicial el primer número introducido.

#### ¿Cuántos son mayores que el anterior?

Escriba un programa que pida cuántos números se van a introducir, los pida y
escriba cuántos son mayores que el anterior.

```text
¿Cuántos valores va a introducir? 4
Escriba el primer número: 3
Escriba el número 2: 5
Escriba el número 3: 3
Escriba el número 4: 7
Ha escrito 2 valores mayores que el anterior
```

> **Nota:** Pida el primer número antes del bucle y guarde en cada vuelta el
> último número para compararlo con el siguiente.

#### Producto y media geométrica

Escriba un programa que pida cuántos números se van a introducir (pueden ser
decimales), los pida y escriba su producto y su media geométrica (la raíz
n-ésima del producto) con un decimal.

```text
¿Cuántos valores va a introducir? 3
Escriba el número 1: 4
Escriba el número 2: 6
Escriba el número 3: 8
El producto de los números que ha escrito es 192.0
La media geométrica de los números que ha escrito es 5.8
```

> **Nota:** La raíz n-ésima se calcula elevando a `1 / n`.

#### Repeticiones de un número

Escriba un programa que pida un número entero y cuántos números se van a
escribir. Después pide esos números y dice si se ha escrito más veces el primer
número, menos veces o las mismas que el resto de números.

```text
REPETICIONES
Escriba un número entero: 3
¿Cuántos números va a escribir? 4
Escriba un número entero: 4
Escriba un número entero: 3
Escriba un número entero: 3
Escriba un número entero: 5
Ha escrito tantas veces el número 3 como el resto de números.
Programa terminado
```

```text
REPETICIONES
Escriba un número entero: 5
¿Cuántos números va a escribir? 3
Escriba un número entero: 1
Escriba un número entero: 2
Escriba un número entero: 5
Ha escrito menos veces el número 5 que el resto de números.
Programa terminado
```

```text
REPETICIONES
Escriba un número entero: 0
¿Cuántos números va a escribir? -3
¡Valor incorrecto! No puede escribir -3 números.
Programa terminado
```

#### Repasar las tablas de multiplicar

##### Apartado 1

Escriba un programa que genere una multiplicación de dos números al azar entre
2 y 10, pida el resultado y diga si es correcto.

```text
¿Cuánto es 7 x 8? 56
¡Respuesta correcta!
```

```text
¿Cuánto es 6 x 9? 52
¡Respuesta incorrecta! 6 x 9 = 54
```

##### Apartado 2

Amplíe el programa anterior para que primero pregunte cuántas preguntas se van
a hacer.

```text
¿Cuántas preguntas quiere? 0
¡Imposible!
```

```text
¿Cuántas preguntas quiere? 2
¿Cuánto es 3 x 4? 12
¡Respuesta correcta!
¿Cuánto es 9 x 7? 64
¡Respuesta incorrecta! 9 x 7 = 63
```

##### Apartado 3

Amplíe el programa anterior para que cuente las respuestas correctas e
incorrectas y dé una nota. Si la nota es 9 o más, el programa felicita al
usuario.

```text
¿Cuántas preguntas quiere? 3
¿Cuánto es 3 x 4? 12
¡Respuesta correcta!
¿Cuánto es 9 x 7? 64
¡Respuesta incorrecta! 9 x 7 = 63
¿Cuánto es 5 x 5? 25
¡Respuesta correcta!
Ha contestado bien 2 preguntas y mal 1 pregunta.
Su nota es 6.7
```

> **Nota:** `nota = correctas / total * 10`. Para redondear a un decimal se
> puede usar `round(nota, 1)`.

#### Cálculo estimado

##### Apartado 1

Escriba un programa que genere una multiplicación de dos números al azar entre
11 y 99, pida el resultado y diga si es correcto, si se acerca a menos del 10 %
o si se acerca a menos del 30 %.

```text
¿Cuánto es 23 x 41? 943
¡Respuesta correcta!
```

```text
¿Cuánto es 23 x 41? 900
Se ha acercado a menos del 10 %. El resultado es 943.
```

```text
¿Cuánto es 23 x 41? 700
Se ha acercado a menos del 30 %. El resultado es 943.
```

> **Nota:** El intento está a menos del 10 % si
> `resultado * 0.9 < intento < resultado * 1.1`, y a menos del 30 % si está
> entre `resultado * 0.7` y `resultado * 1.3`.

##### Apartado 2

Amplíe el programa anterior para que primero pregunte cuántas preguntas se van
a hacer (como en el ejercicio «Repasar las tablas de multiplicar»).

##### Apartado 3

Amplíe el programa anterior para que puntúe las respuestas: una respuesta
correcta vale 1 punto, a menos del 10 % vale 0.66, a menos del 30 % vale 0.33 y
el resto 0. Al final se escribe la nota sobre 10 y, si es 9 o más, se felicita
al usuario.

```text
¿Cuántas preguntas quiere? 4
...
Su nota es 5.0
```

#### Obtener valor (1)

Escriba un programa que pida un número de jugadores y un valor a conseguir,
tire un dado por jugador y marque a los jugadores que lo consiguen.

```text
OBTENER VALOR (1)
Número de jugadores: -4
¡Imposible!
```

```text
OBTENER VALOR (1)
Número de jugadores: 5
Valor a conseguir: 9
¡Imposible conseguir un 9!
```

```text
OBTENER VALOR (1)
Número de jugadores: 4
Valor a conseguir: 2
Jugador 1: 2 CONSEGUIDO
Jugador 2: 5
Jugador 3: 1
Jugador 4: 2 CONSEGUIDO
```

#### Obtener valor (2)

Escriba un programa que pida un número de dados y un valor a conseguir y tire
esos dados. El jugador gana si alguno de los dados tiene el valor buscado.

```text
OBTENER VALOR (2)
Número de dados: 5
Valor a conseguir: 8
¡Imposible conseguir un 8!
```

```text
OBTENER VALOR (2)
Número de dados: 5
Valor a conseguir: 3
Dados: 3 5 1 6 1
El jugador ha ganado.
```

```text
OBTENER VALOR (2)
Número de dados: 4
Valor a conseguir: 1
Dados: 6 2 4 4
El jugador ha perdido.
```

#### El dado más alto (1)

Escriba un programa que pida un número de dados, los tire y diga cuál es el
valor más alto.

```text
EL DADO MÁS ALTO (1)
Número de dados: 5
Dados: 2 4 1 2 3
El dado más alto es 4.
```

#### El dado más alto (2)

Escriba un programa que pida un número de dados y los tire para dos jugadores.
Gana el jugador que saque el dado más alto.

```text
EL DADO MÁS ALTO (2)
Número de dados: 5
Jugador 1: 3 1 1 4 6
Jugador 2: 4 6 5 4 2
Han empatado.
```

```text
EL DADO MÁS ALTO (2)
Número de dados: 3
Jugador 1: 5 2 3
Jugador 2: 1 1 4
Ha ganado el jugador 1.
```

#### Pares y nones

Escriba un programa que pida un número de dados y los tire. El primer jugador
gana un punto por cada dado par y el segundo por cada dado impar. Gana quien
tenga más puntos.

```text
PARES Y NONES
Número de dados: 7
Dados: 4 5 2 3 2 1 6
Ha ganado el jugador de los pares.
```

```text
PARES Y NONES
Número de dados: 8
Dados: 1 4 1 3 5 6 6 2
Han empatado.
```

#### El último dado más bajo

Escriba un programa que pida un número de jugadores y tire un dado para cada
uno. Gana el **último** jugador que saque el valor más bajo.

```text
EL DADO MÁS BAJO
Número de jugadores: 4
Jugador 1: 3
Jugador 2: 3
Jugador 3: 5
Jugador 4: 4
Ha ganado el jugador 2.
```

#### El dado más alto y más bajo

Escriba un programa que pida un número de dados (al menos 2) y los tire para
dos jugadores. Cada jugador suma su dado más alto y su dado más bajo; gana
quien obtenga más puntos.

```text
DADO MÁS ALTO Y MÁS BAJO
Número de dados: 6
Jugador 1: 3 1 1 4 6 2
Jugador 2: 4 3 5 4 2 4
Han empatado.
```

```text
DADO MÁS ALTO Y MÁS BAJO
Número de dados: 3
Jugador 1: 4 2 5
Jugador 2: 2 4 1
Ha ganado el jugador 1.
```

#### Dados iguales consecutivos

Escriba un programa que pida un número de dados (al menos 2) y los tire. Si
salen dos dados iguales seguidos, el jugador pierde; si no, gana.

```text
DADOS IGUALES
Número de dados: 6
Dados: 3 1 1 4 6 2
El jugador ha perdido.
```

```text
DADOS IGUALES
Número de dados: 4
Dados: 4 2 5 3
El jugador ha ganado.
```

#### Números mayores

Escriba un programa que pida números decimales mientras sean mayores que el
primero.

```text
NÚMEROS MAYORES
Escriba un número: 5.5
Escriba un número mayor que 5.5: 7
Escriba un número mayor que 5.5: 6.2
Escriba un número mayor que 5.5: 4
4.0 no es mayor que 5.5. ¡Programa terminado!
```

#### Cada vez más grandes

Escriba un programa que pida números enteros mientras cada número sea mayor que
el anterior.

```text
CADA VEZ MÁS GRANDES
Escriba un número: 3
Escriba un número mayor que 3: 7
Escriba un número mayor que 7: 15
Escriba un número mayor que 15: 10
10 no es mayor que 15. ¡Programa terminado!
```

#### Números positivos

Escriba un programa que pregunte cuántos números positivos se van a escribir
(debe ser mayor que 0) y pida números hasta que se hayan escrito esa cantidad de
positivos.

```text
¿Cuántos números positivos va a escribir? 2
Escriba un número: 4
Escriba un número: -2
Escriba un número: 0
Escriba un número: 9
Ha escrito 2 números positivos.
```

#### Suma hasta límite

Escriba un programa que pida un límite positivo (se vuelve a pedir si no lo es)
y pida números hasta que la suma supere el límite.

```text
Escriba un límite: -10
El límite debe ser positivo. Escriba un límite: 20
Escriba un número: 8
Escriba un número: 9
Escriba un número: 5
Ha superado el límite. La suma es 22.
```

#### Suma entre límites

Escriba un programa que pida un valor mínimo y un valor máximo y pida números
hasta que uno quede fuera del intervalo. Al final escribe cuántos números estaban
dentro.

```text
Escriba el valor mínimo: 10
Escriba el valor máximo: 20
Escriba un número: 12
Escriba un número: 19
Escriba un número: 25
Ha escrito 2 números entre 10 y 20.
```

#### Cuenta pares

##### Apartado 1

Escriba un programa que pida números pares (si se escribe un impar se vuelve a
pedir) y, tras cada número, pregunte si se quiere seguir (`S` o `s` para
seguir, cualquier otra respuesta para terminar). Al final escribe cuántos pares
se han escrito.

```text
CUENTA PARES (1)
Escriba un número par: 4
¿Quiere escribir otro número? (S/N): S
Escriba un número par: 7
7 no es par. Escriba un número par: 10
¿Quiere escribir otro número? (S/N): n
Ha escrito 2 números pares.
```

##### Apartado 2

Mejore el programa anterior para que la pregunta de continuar se repita hasta
que la respuesta sea `S`, `s`, `N` o `n`.

```text
CUENTA PARES (2)
Escriba un número par: 4
¿Quiere escribir otro número? (S/N): quizás
¿Quiere escribir otro número? (S/N): N
Ha escrito 1 número par.
```

#### Rectángulo hueco

Primero con guiones en el interior y después con espacios:

```text
Anchura del rectángulo: 6
Altura del rectángulo: 4
* * * * * *
* - - - - *
* - - - - *
* * * * * *
```

```text
Anchura del rectángulo: 6
Altura del rectángulo: 4
* * * * * *
*         *
*         *
* * * * * *
```

#### Rectángulos en vertical

Pida además cuántos rectángulos se dibujan uno debajo de otro. Primero
separados por una línea en blanco y después sin separación, compartiendo el
lado común:

```text
Anchura del rectángulo: 6
Altura del rectángulo: 4
Número de rectángulos en vertical: 2
* * * * * *
*         *
*         *
* * * * * *

* * * * * *
*         *
*         *
* * * * * *
```

```text
Anchura del rectángulo: 6
Altura del rectángulo: 4
Número de rectángulos en vertical: 3
* * * * * *
*         *
*         *
* * * * * *
*         *
*         *
* * * * * *
*         *
*         *
* * * * * *
```

#### Rectángulos en horizontal

Pida cuántos rectángulos se dibujan uno al lado de otro. Primero separados y
después compartiendo el lado común:

```text
Anchura del rectángulo: 6
Altura del rectángulo: 4
Número de rectángulos en horizontal: 3
* * * * * *  * * * * * *  * * * * * *
*         *  *         *  *         *
*         *  *         *  *         *
* * * * * *  * * * * * *  * * * * * *
```

```text
Anchura del rectángulo: 6
Altura del rectángulo: 4
Número de rectángulos en horizontal: 3
* * * * * * * * * * * * * * * *
*         *         *         *
*         *         *         *
* * * * * * * * * * * * * * * *
```

#### Diagonal descendente

Dibuje la figura primero con guiones y después con espacios.

```text
Altura de la línea: 5
- *
- - *
- - - *
- - - - *
- - - - - *
```

```text
Altura de la línea: 5
*
- *
- - *
- - - *
- - - - *
```

```text
Altura de la línea: 5
*
  *
    *
      *
        *
```

#### Diagonal ascendente

Dibuje la figura primero con guiones y después con espacios.

```text
Altura de la línea: 5
- - - - - *
- - - - *
- - - *
- - *
- *
```

```text
Altura de la línea: 5
- - - - *
- - - *
- - *
- *
*
```

```text
Altura de la línea: 5
        *
      *
    *
  *
*
```

#### Triángulo alineado a la derecha

Dibuje la figura primero con guiones y después con espacios.

```text
Altura del triángulo: 5
- - - - - *
- - - - * *
- - - * * *
- - * * * *
- * * * * *
```

```text
Altura del triángulo: 5
- - - - *
- - - * *
- - * * *
- * * * *
* * * * *
```

```text
Altura del triángulo: 5
        *
      * *
    * * *
  * * * *
* * * * *
```

#### Triángulo invertido alineado a la derecha

Dibuje la figura primero con guiones y después con espacios.

```text
Altura del triángulo: 5
- * * * * *
- - * * * *
- - - * * *
- - - - * *
- - - - - *
```

```text
Altura del triángulo: 5
* * * * *
- * * * *
- - * * *
- - - * *
- - - - *
```

```text
Altura del triángulo: 5
* * * * *
  * * * *
    * * *
      * *
        *
```

#### Triángulo lateral

```text
Anchura del triángulo: 4
*
* *
* * *
* * * *
* * *
* *
*
```

---

### Bucles: dificultad alta

[⬆ Volver al índice](#índice)

#### Sucesiones no aritméticas

Escriba un programa que muestre las secuencias siguientes. Hay que descubrir la
fórmula de cada una (cuadrados, cubos, divisiones, potencias...):

```text
1 4 9 16 25 36 49 64 81 100
2 5 10 17 26 37 50 65 82 101
8 27 64 125 216 343
1.0 0.5 0.3333... 0.25 0.2 0.1666...
2 6 12 20 30 42 56
1 10 100 1000 10000 100000
1.0 0.1 0.01 0.001 0.0001
1 -1 1 -1 1 -1 1 -1
```

> **Notas:**
>
> - Los puntos suspensivos indican que Python mostrará más decimales.
> - Calcule cada valor directamente a partir de la variable del bucle, no a
>   partir del valor anterior.
> - En las cinco primeras conviene usar `range()` con dos argumentos para no
>   empezar en cero.

#### Descomposición en factores primos

Escriba un programa que pida un número entero mayor que 1 y escriba su
descomposición en factores primos.

```text
Escriba un número entero mayor que 1: 360
360 = 2 x 2 x 2 x 3 x 3 x 5
```

```text
Escriba un número entero mayor que 1: 97
97 = 97
```

> **Nota:** Pruebe a dividir por 2 mientras sea posible, luego por 3, luego
> por 5... Para ir más rápido, después del 2 solo hace falta probar los números
> impares.

#### Rejilla de rectángulos

Pida cuántos rectángulos hay en horizontal y en vertical y dibuje la rejilla:

```text
Anchura del rectángulo: 6
Altura del rectángulo: 4
Número de rectángulos en horizontal: 3
Número de rectángulos en vertical: 2
* * * * * * * * * * * * * * * *
*         *         *         *
*         *         *         *
* * * * * * * * * * * * * * * *
*         *         *         *
*         *         *         *
* * * * * * * * * * * * * * * *
```

#### Letras

En estos ejercicios se pide la altura, la anchura y el grosor de una letra y se
dibuja con asteriscos. El programa debe comprobar los valores y, si alguno no
es válido, escribir un mensaje de error (basta con uno) sin dibujar nada. En
todas las letras los tres valores deben ser positivos.

- **C-1. Letra L.** La anchura y la altura deben ser mayores que el grosor.
- **C-2. Letra C.** La anchura debe ser mayor que el grosor y la altura mayor
  que el doble del grosor.
- **C-3. Letra U.** La anchura debe ser mayor que el doble del grosor y la
  altura mayor que el grosor.
- **C-4. Letra O.** La anchura y la altura deben ser mayores que el doble del
  grosor.
- **C-5. Letra T.** La anchura debe ser al menos dos unidades mayor que el
  grosor, la altura mayor que el grosor, y anchura y grosor deben ser los dos
  pares o los dos impares (para que el palo quede centrado).
- **C-6. Letra H.** La anchura debe ser mayor que el doble del grosor, la
  altura al menos dos unidades mayor que el grosor, y altura y grosor deben ser
  los dos pares o los dos impares.

```text
Letra L
Altura de la letra L: 9
Anchura de la letra L: 5
Grosor de la letra L: 3
* * *
* * *
* * *
* * *
* * *
* * *
* * * * *
* * * * *
* * * * *
```

```text
Letra C
Altura de la letra C: 5
Anchura de la letra C: 9
Grosor de la letra C: 2
* * * * * * * * *
* * * * * * * * *
* *
* * * * * * * * *
* * * * * * * * *
```

```text
Letra U
Altura de la letra U: 6
Anchura de la letra U: 4
Grosor de la letra U: 1
*     *
*     *
*     *
*     *
*     *
* * * *
```

```text
Letra O
Altura de la letra O: 7
Anchura de la letra O: 8
Grosor de la letra O: 2
* * * * * * * *
* * * * * * * *
* *         * *
* *         * *
* *         * *
* * * * * * * *
* * * * * * * *
```

```text
Letra T
Altura de la letra T: 5
Anchura de la letra T: 11
Grosor de la letra T: 3
* * * * * * * * * * *
* * * * * * * * * * *
* * * * * * * * * * *
        * * *
        * * *
```

```text
Letra H
Altura de la letra H: 10
Anchura de la letra H: 7
Grosor de la letra H: 2
* *       * *
* *       * *
* *       * *
* *       * *
* * * * * * *
* * * * * * *
* *       * *
* *       * *
* *       * *
* *       * *
```

```text
Letra O
Altura de la letra O: 7
Anchura de la letra O: 6
Grosor de la letra O: 3
La anchura debe ser mayor que el doble del grosor.
```

#### Pirámide

```text
Anchura del triángulo: 5
        *
      * * *
    * * * * *
  * * * * * * *
* * * * * * * * *
```

#### Pirámide hueca

```text
Altura del dibujo: 5
        *
      *   *
    *       *
  *           *
*               *
```

#### Juego de los veinte

- **A-1.** Escriba un programa que tire un dado (1 a 6) cada vez que el usuario
  pulse Intro. Si escribe cualquier otra cosa, el programa escribe
  `Programa terminado.`
- **A-2.** Añada la suma acumulada de las tiradas.
- **A-3.** Ahora juegan dos jugadores que tiran a la vez. Al terminar gana quien
  tenga más puntos; si tienen los mismos, `¡Empate!`.
- **A-4.** Cada jugador decide por su cuenta si vuelve a tirar o se planta.
- **A-5.** Gana el jugador que más se acerque a 20 sin pasarse.

```text
JUEGO DE LOS VEINTE
Pulse Intro para tirar el dado (otra tecla para terminar):
Dado: 4. Total: 4
Pulse Intro para tirar el dado (otra tecla para terminar):
Dado: 6. Total: 10
Pulse Intro para tirar el dado (otra tecla para terminar): x
Programa terminado.
```

#### Tragaperras

- **B-1.** Cada vez que se pulsa Intro, el programa saca tres números al azar del
  1 al 6. Cualquier otra tecla termina.
- **B-2.** Indique si no hay coincidencias, si hay dos iguales o si los tres son
  iguales.
- **B-3.** Añada monedas: se empieza con 1, cada tirada cuesta 1, una pareja
  paga 2 y un trío paga 5. Las monedas pueden quedar en negativo.
- **B-4.** El jugador elige con cuántas monedas empieza. El juego termina cuando
  se acaban las monedas o el jugador se retira, y se escribe cuánto ha ganado o
  perdido.

```text
TRAGAPERRAS
Monedas: 3. Pulse Intro para jugar (otra tecla para retirarse):
3 5 3 -> ¡Pareja! Gana 2 monedas.
Monedas: 4. Pulse Intro para jugar (otra tecla para retirarse): x
Se retira con 4 monedas. Ha ganado 1 moneda.
```

#### Operaciones

- **C-1.** El programa propone sumas de dos números al azar entre 1 y 100 hasta
  que el usuario acierte cinco.
- **C-2.** El programa pregunta primero cuántas respuestas correctas se exigen
  (más de 0) y al final escribe cuántos intentos se han necesitado.
- **C-3.** Escriba también el tiempo empleado.
- **C-4.** Al terminar, pregunte `¿Quiere probar otra vez? (S/N):` y, al salir,
  escriba el mejor tiempo conseguido.

> **Nota:** Para medir el tiempo se puede usar `time.perf_counter()` después de
> escribir `import time`: se guarda el valor al empezar y al terminar, y se
> restan.

#### Adivinar números

- **D-1.** El usuario indica un intervalo, el ordenador elige un número al azar
  dentro de él y el usuario intenta adivinarlo. Tras cada intento el programa
  dice si es demasiado pequeño o demasiado grande.
- **D-2.** Al revés: el usuario piensa un número y el ordenador intenta
  adivinarlo. El usuario contesta si su número es mayor, menor o igual.
  Opcional: detectar si el usuario hace trampas (las respuestas son
  contradictorias).

```text
ADIVINA EL NÚMERO
Límite inferior: 1
Límite superior: 100
Intento: 50
Demasiado grande.
Intento: 25
Demasiado pequeño.
Intento: 37
¡Correcto! Lo ha adivinado en 3 intentos.
```

---

## 4. Colecciones

[⬆ Volver al índice](#índice)

Retos para practicar `range()`, listas, arrays (`array.array`), tuplas,
conjuntos y diccionarios.

> **Nota:** Muchos ejercicios empiezan creando una lista de palabras: el programa
> pide cuántas palabras tiene la lista y después las pide una a una. Si el número
> es menor que 1, el programa escribe `¡Imposible!`.

---

### Colecciones: dificultad baja

[⬆ Volver al índice](#índice)

#### Listas fijas

Escriba un programa que escriba las listas siguientes, cada una con una
instrucción `print(list(range(...)))`:

```text
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
[4, 5, 6, 7, 8, 9, 10]
[-6, -5, -4, -3, -2, -1]
[-56, -55, -54, -53, -52, -51, -50]
[1, 3, 5, 7, 9, 11, 13, 15, 17]
[-6, -4, -2, 0, 2, 4, 6, 8, 10]
[100, 200, 300, 400, 500, 600, 700, 800, 900, 1000]
[10, 9, 8, 7, 6, 5, 4]
[-50, -51, -52, -53, -54, -55, -56]
[17, 15, 13, 11, 9, 7, 5, 3, 1]
[500, 400, 300, 200, 100, 0]
```

#### De 0 hasta un número

Escriba un programa que pida un número entero (que puede ser negativo) y
escriba la lista desde 0 hasta ese número.

```text
Escriba un número entero: 9
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

```text
Escriba un número entero: -5
[0, -1, -2, -3, -4, -5]
```

```text
Escriba un número entero: 0
[0]
```

#### De uno a otro

Escriba un programa que pida dos números enteros y escriba la lista de números
consecutivos desde el primero hasta el segundo, en orden creciente o
decreciente según corresponda.

```text
Escriba un número entero: 3
Escriba otro número entero: 12
[3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
```

```text
Escriba un número entero: 16
Escriba otro número entero: 5
[16, 15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5]
```

```text
Escriba un número entero: 5
Escriba otro número entero: 5
[5]
```

#### N números desde m

Escriba un programa que pida un número inicial `m` y una cantidad `n` y escriba
una lista de `n` números consecutivos que empiece en `m`.

```text
Número inicial: 4
Cantidad de valores: -2
¡La cantidad de valores no puede ser negativa!
```

```text
Número inicial: 4
Cantidad de valores: 10
[4, 5, 6, 7, 8, 9, 10, 11, 12, 13]
```

```text
Número inicial: 4
Cantidad de valores: 0
[]
```

#### Crear una lista

Escriba un programa que cree una lista de palabras y la escriba.

```text
Dígame cuántas palabras tiene la lista: 3
Dígame la palabra 1: Alberto
Dígame la palabra 2: Benito
Dígame la palabra 3: Carmen
La lista creada es: ['Alberto', 'Benito', 'Carmen']
```

```text
Dígame cuántas palabras tiene la lista: 0
¡Imposible!
```

#### Contar una palabra

Escriba un programa que cree una lista de palabras, pida una palabra y diga
cuántas veces aparece en la lista.

```text
Dígame cuántas palabras tiene la lista: 4
Dígame la palabra 1: Carmen
Dígame la palabra 2: Alberto
Dígame la palabra 3: Benito
Dígame la palabra 4: Carmen
La lista creada es: ['Carmen', 'Alberto', 'Benito', 'Carmen']
Dígame la palabra a buscar: Carmen
La palabra 'Carmen' aparece 2 veces en la lista.
```

```text
...
Dígame la palabra a buscar: Alberto
La palabra 'Alberto' aparece una vez en la lista.
```

```text
...
Dígame la palabra a buscar: David
La palabra 'David' no aparece en la lista.
```

#### Ordenar una lista

Escriba un programa que cree una lista de palabras y la ordene alfabéticamente.

```text
...
La lista creada es: ['Carmen', 'Alberto', 'Daniel', 'Benito']
La lista ordenada es: ['Alberto', 'Benito', 'Carmen', 'Daniel']
```

---

### Colecciones: dificultad media

[⬆ Volver al índice](#índice)

#### Listas a partir de un número

Escriba un programa que pida un número entero mayor que 0 y escriba varias
listas de números consecutivos:

```text
Escriba un número entero mayor que 0: 0
¡Le he pedido un número entero mayor que 0!
```

```text
Escriba un número entero mayor que 0: 5
[0, 1, 2, 3, 4, 5]
[5, 4, 3, 2, 1, 0]
[1, 2, 3, 4]
[4, 3, 2, 1]
[0, 1, 2, 3, 4, 5, 4, 3, 2, 1, 0]
```

```text
Escriba un número entero mayor que 0: 1
[0, 1]
[1, 0]
[]
[]
[0, 1, 0]
```

#### Listas entre dos números

Escriba un programa que pida dos números enteros, el segundo mayor que el
primero, y escriba varias listas:

```text
Escriba un número entero: 8
Escriba un número entero mayor que 8: 3
¡Le he pedido un número mayor que 8!
```

```text
Escriba un número entero: 5
Escriba un número entero mayor que 5: 11
[5, 6, 7, 8, 9, 10, 11]
[10, 9, 8, 7, 6, 5]
[6, 7, 8, 9, 10, 11, 12]
[10, 9, 8, 7, 6]
[5, 6, 7, 8, 9, 10, 11, 10, 9, 8, 7, 6, 5]
```

#### Números entre dos números

Escriba un programa que pida dos números enteros y escriba, de menor a mayor,
los números que hay estrictamente entre ellos.

```text
Escriba un número entero: 10
Escriba otro número entero: 4
[5, 6, 7, 8, 9]
```

```text
Escriba un número entero: 4
Escriba otro número entero: -3
[-2, -1, 0, 1, 2, 3]
```

```text
Escriba un número entero: 5
Escriba otro número entero: 6
[]
```

#### Números pares entre dos números

Escriba un programa que pida dos números enteros y escriba los números pares
entre ellos (incluidos los extremos si son pares).

```text
Número inicial: 9
Número final: 3
¡El número final debe ser mayor que el inicial!
```

```text
Número inicial: 3
Número final: 12
[4, 6, 8, 10, 12]
```

```text
Número inicial: 8
Número final: 8
[8]
```

#### Múltiplos entre dos números

Escriba un programa que pida tres números enteros (inicial, final y divisor) y
escriba los múltiplos del divisor entre los dos primeros, incluidos.

```text
Número inicial: 9
Número final: 37
Múltiplos de: 5
Entre 9 y 37 hay 6 múltiplos de 5:
[10, 15, 20, 25, 30, 35]
```

```text
Número inicial: 7
Número final: 10
Múltiplos de: 25
Entre 7 y 10 hay 0 múltiplos de 25:
[]
```

> **Nota:** El programa debe comprobar que el número final es mayor que el
> inicial y que el divisor es mayor que cero.

#### Sustituir una palabra

Escriba un programa que cree una lista de palabras, pida dos palabras y
sustituya en la lista la primera por la segunda.

```text
...
La lista creada es: ['Alberto', 'Carmen', 'Benito', 'Carmen']
Palabra a sustituir: Carmen
Sustituir por: David
La lista es ahora: ['Alberto', 'David', 'Benito', 'David']
```

#### Eliminar una palabra

Escriba un programa que cree una lista de palabras, pida una palabra y la
elimine de la lista (todas las veces que aparezca).

```text
...
La lista creada es: ['Alberto', 'Carmen', 'Carmen', 'Benito']
Palabra a eliminar: Carmen
La lista es ahora: ['Alberto', 'Benito']
```

#### Lista invertida

Escriba un programa que cree una lista de palabras y cree **otra lista** con
las mismas palabras en orden inverso (sin modificar la primera).

```text
...
La lista creada es: ['Alberto', 'Carmen', 'Benito', 'Daniel']
La lista inversa es: ['Daniel', 'Benito', 'Carmen', 'Alberto']
```

#### Quitar repeticiones

Escriba un programa que cree una lista de palabras y elimine las palabras
repetidas, conservando solo la primera vez que aparece cada una.

```text
...
La lista creada es: ['Alberto', 'Carmen', 'Benito', 'Carmen']
La lista sin repeticiones es: ['Alberto', 'Carmen', 'Benito']
```

#### Lista de divisores

Escriba un programa que pida un número y escriba la lista de todos sus
divisores (incluidos el 1 y el propio número) y cuántos hay.

```text
Escriba un número entero mayor que 0: 36
36 tiene 9 divisores:
[1, 2, 3, 4, 6, 9, 12, 18, 36]
```

```text
Escriba un número entero mayor que 0: 125
125 tiene 4 divisores:
[1, 5, 25, 125]
```

#### Sucesión recurrente

Escriba un programa que calcule los términos de la sucesión
`U(n+1) = a · U(n) + b`. El programa pide `a`, `b`, `U(0)` y el número de
términos.

```text
Valor de a: 2
Valor de b: -1
Valor de U(0): 3
Número de términos: 8
[3, 5, 9, 17, 33, 65, 129, 257]
```

#### Sucesión de Collatz

Escriba un programa que calcule los términos de la sucesión de Collatz: si un
término es impar, el siguiente es `3 · U(n) + 1`; si es par, el siguiente es
`U(n) / 2`. El programa pide `U(0)` y el número de términos.

```text
Valor de U(0): 7
Número de términos: 23
[7, 22, 11, 34, 17, 52, 26, 13, 40, 20, 10, 5, 16, 8, 4, 2, 1, 4, 2, 1, 4, 2, 1]
```

> **Curiosidad:** La conjetura de Collatz dice que, empiece donde empiece, la
> sucesión siempre llega a 1 y a partir de ahí repite 4, 2, 1. Nadie ha
> conseguido demostrarlo desde que se planteó en 1937.

#### Registro de temperaturas

##### Apartado 1

Escriba un programa que pida cuántos días se van a registrar y la temperatura
de cada día, y las guarde en un **array de números decimales**
(`array("f", ...)`). Después debe escribir la temperatura media, la máxima y la
mínima.

```text
¿Cuántos días quiere registrar? 4
Temperatura del día 1: 18.5
Temperatura del día 2: 21
Temperatura del día 3: 16.5
Temperatura del día 4: 20
Temperatura media: 19.0
Temperatura máxima: 21.0 (día 2)
Temperatura mínima: 16.5 (día 3)
```

##### Apartado 2

Amplíe el programa anterior para que escriba qué días han superado la media y
cuál ha sido la mayor subida de temperatura entre dos días consecutivos:

```text
...
Días por encima de la media: [2, 4]
Mayor subida: 3.5 grados (del día 3 al día 4)
```

> **Nota:** Intente añadir al array el texto `"calor"`. ¿Qué ocurre? ¿Por qué
> con una lista no ocurriría?

#### Notas de los alumnos

##### Apartado 1

Escriba un programa que pida el nombre y la nota de varios alumnos. Cada alumno
se guarda como una **tupla** `(nombre, nota)` dentro de una lista. Al terminar,
el programa escribe los aprobados y los suspensos.

```text
¿Cuántos alumnos hay? 3
Nombre del alumno 1: Ana
Nota de Ana: 7.5
Nombre del alumno 2: Luis
Nota de Luis: 4
Nombre del alumno 3: Marta
Nota de Marta: 9
Alumnos: [('Ana', 7.5), ('Luis', 4.0), ('Marta', 9.0)]
Aprobados: Ana (7.5), Marta (9.0)
Suspensos: Luis (4.0)
```

> **Nota:** Al recorrer la lista se puede desempaquetar cada tupla:
> `for nombre, nota in alumnos:`

##### Apartado 2

Amplíe el programa anterior para que escriba el alumno con la mejor nota y la
lista de alumnos ordenada de mayor a menor nota:

```text
...
Mejor nota: Marta (9.0)
Clasificación:
1. Marta - 9.0
2. Ana - 7.5
3. Luis - 4.0
```

#### Alumnos matriculados

##### Apartado 1

Escriba un programa que pida los alumnos matriculados en dos módulos y los
guarde en dos **conjuntos**. El usuario escribe los nombres uno a uno y termina
con una línea vacía. Después, el programa escribe:

- Los alumnos matriculados en los dos módulos.
- Los alumnos matriculados solo en el primero.
- Los alumnos matriculados solo en el segundo.
- Todos los alumnos, sin repetir.

```text
Alumnos de Redes (línea vacía para terminar):
Ana
Luis
Marta
Ana

Alumnos de Python (línea vacía para terminar):
Marta
Pedro
Ana

En los dos módulos: {'Ana', 'Marta'}
Solo en Redes: {'Luis'}
Solo en Python: {'Pedro'}
Todos los alumnos: {'Ana', 'Luis', 'Marta', 'Pedro'}
```

> **Nota:** Observe que `Ana` se ha escrito dos veces en Redes, pero el conjunto
> solo la guarda una vez. El orden en que se escriben los elementos de un
> conjunto puede variar.

##### Apartado 2

Escriba un programa que pida dos frases y escriba las letras que tienen en
común, las letras que solo aparecen en la primera y cuántas letras distintas
hay en total (sin contar espacios ni distinguir mayúsculas de minúsculas).
Las letras deben escribirse ordenadas alfabéticamente.

```text
Primera frase: Hola Mundo
Segunda frase: Adiós mundo
Letras comunes: ['a', 'd', 'm', 'n', 'o', 'u']
Solo en la primera: ['h', 'l']
Letras distintas en total: 11
```

---

### Colecciones: dificultad alta

[⬆ Volver al índice](#índice)

#### Eliminar las palabras de otra lista

Escriba un programa que cree dos listas de palabras y elimine de la primera
las palabras que aparecen en la segunda.

```text
Dígame cuántas palabras tiene la lista: 5
Dígame la palabra 1: Carmen
Dígame la palabra 2: Carmen
Dígame la palabra 3: Alberto
Dígame la palabra 4: Benito
Dígame la palabra 5: David
La lista creada es: ['Carmen', 'Carmen', 'Alberto', 'Benito', 'David']
Dígame cuántas palabras tiene la lista de palabras a eliminar: 3
Dígame la palabra 1: Benito
Dígame la palabra 2: Juan
Dígame la palabra 3: Carmen
La lista de palabras a eliminar es: ['Benito', 'Juan', 'Carmen']
La lista es ahora: ['Alberto', 'David']
```

> **Nota:** Si se borran elementos de una lista mientras se recorre de principio
> a fin, se saltan posiciones. Piense cómo evitarlo.

#### Comparar dos listas

Escriba un programa que cree dos listas de palabras, quite las repeticiones de
cada una y escriba cuatro listas: las palabras que aparecen en las dos, las que
solo aparecen en la primera, las que solo aparecen en la segunda y todas las
palabras (sin repetir).

```text
...
La primera lista es: ['Carmen', 'Alberto', 'Benito', 'Carmen']
La segunda lista es: ['Benito', 'Juan', 'Carmen']
Palabras que aparecen en las dos listas: ['Carmen', 'Benito']
Palabras que solo aparecen en la primera lista: ['Alberto']
Palabras que solo aparecen en la segunda lista: ['Juan']
Todas las palabras: ['Carmen', 'Benito', 'Alberto', 'Juan']
```

> **Nota:** Resuélvalo con listas y bucles. Cuando vea los conjuntos (`set`),
> compruebe lo sencillo que resulta con ellos.

#### Números primos

Escriba un programa que pida un número y escriba todos los números primos
hasta ese número.

```text
Escriba un número entero mayor que 1: 100
Primos hasta 100:
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
```

> **Nota:** Para saber si un número es primo, basta con comprobar si es
> divisible por alguno de los primos ya encontrados.

#### Contador de palabras y agenda

##### Apartado 1

Escriba un programa que pida una frase y cuente cuántas veces aparece cada
palabra, guardando el resultado en un **diccionario** (`palabra: veces`). No
debe distinguir mayúsculas de minúsculas.

```text
Escriba una frase: El perro y el gato y el ratón
{'el': 3, 'perro': 1, 'y': 2, 'gato': 1, 'ratón': 1}
el: 3
perro: 1
y: 2
gato: 1
ratón: 1
```

> **Nota:** `frase.lower().split()` devuelve la lista de palabras en
> minúsculas.

##### Apartado 2

Escriba un programa que gestione una agenda de teléfonos guardada en un
diccionario (`nombre: teléfono`) mediante un menú que se repite hasta que el
usuario elija salir:

```text
AGENDA
1. Añadir contacto
2. Buscar contacto
3. Borrar contacto
4. Ver todos
5. Salir
Opción: 1
Nombre: Ana
Teléfono: 600111222
Contacto añadido.

Opción: 1
Nombre: Ana
Ana ya está en la agenda. ¿Desea sustituir su teléfono? (s/n): n

Opción: 2
Nombre: Luis
Luis no está en la agenda.

Opción: 4
Ana: 600111222

Opción: 5
¡Hasta pronto!
```

##### Apartado 3

Amplíe la agenda para que cada contacto guarde **varios datos** usando un
diccionario dentro de otro (teléfono y correo) y añada la opción de buscar
contactos cuyo nombre empiece por un texto dado:

```text
agenda = {
    "Ana": {"telefono": "600111222", "correo": "ana@ejemplo.com"},
    "Andrés": {"telefono": "600333444", "correo": "andres@ejemplo.com"},
}
```

```text
Opción: 6
Buscar nombres que empiecen por: An
Ana - 600111222 - ana@ejemplo.com
Andrés - 600333444 - andres@ejemplo.com
```

---

## 5. Funciones

[⬆ Volver al índice](#índice)

> **¡Atención!** En principio, cualquier ejercicio se puede convertir en un
> ejercicio de funciones. Es decir, en cualquier programa se puede elegir una
> porción del programa e incluirla en una función. La tarea del programador
> consiste en crear las funciones adecuadas para que esas funciones se puedan
> utilizar varias veces en el mismo programa o en programas distintos.

En los retos con varios apartados, el primero pide resolver un ejercicio
sencillo con una o más funciones, y los siguientes piden un ejercicio nuevo en
el que se pueden reutilizar o modificar esas funciones.

---

### Funciones: dificultad baja

[⬆ Volver al índice](#índice)

#### ¿Qué escribe el programa? (1)

Indique, **sin ejecutarlo**, qué escribirá cada programa. Si el programa produce un error, indique cuál y por qué. Después ejecútelo para comprobar su respuesta.

##### Apartado 1

```python
def subrutina():
    global a
    print(a)
    a = a + 10
    return

a = 33
subrutina()
print(a)
```

##### Apartado 2

```python
def subrutina():
    global a
    a = 10
    print(a)
    return

a = 33
subrutina()
print(a)
```

##### Apartado 3

```python
def subrutina():
    a = b
    print(a)
    return

a = 4
b = 3
subrutina()
print(a)
```

##### Apartado 4

```python
def subrutina_1():
    a = 20
    return

def subrutina_2():
    global a
    a = 30
    return

a = 10
subrutina_1()
print(a)
subrutina_2()
print(a)
```

#### Dibujar rectángulos

##### Apartado 1

Escriba un programa que pida la anchura y altura de un rectángulo y lo dibuje
con caracteres producto (`*`). El dibujo lo debe realizar una **función que
reciba dos parámetros** (alto y ancho).

```text
Anchura del rectángulo: 5
Altura del rectángulo: 3
* * * * *
* * * * *
* * * * *
```

##### Apartado 2

Escriba un programa que pida la anchura y altura de un rectángulo y el carácter
a utilizar en el dibujo:

```text
Anchura del rectángulo: 5
Altura del rectángulo: 3
Carácter a utilizar: o
o o o o o
o o o o o
o o o o o
```

> **Nota:** El carácter a utilizar en el dibujo se puede enviar a la función
> como tercer parámetro.

#### Contador de años bisiestos

##### Apartado 1

Escriba un programa que pida un año y que escriba si es bisiesto o no. El
cálculo lo debe realizar una **función que reciba un parámetro** (el año) y
**devuelva `True` o `False`** según el año sea o no bisiesto.

Se recuerda que los años bisiestos son múltiplos de 4, pero los múltiplos de 100
no lo son, aunque los múltiplos de 400 sí. Algunos ejemplos: 2012 es bisiesto,
2010 no es bisiesto, 2000 es bisiesto, 1900 no es bisiesto.

```text
COMPROBADOR DE AÑOS BISIESTOS
Escriba un año y le diré si es bisiesto: 2000
El año 2000 es un año bisiesto.
```

##### Apartado 2

Escriba un programa que pida dos años y escriba cuántos años bisiestos hay entre
esas dos fechas (incluidos los dos años):

```text
CONTADOR DE AÑOS BISIESTOS
Escriba un año: 2000
Escriba otro año posterior a 2000: 1999
1999 no es mayor que 2000. Inténtelo de nuevo: 2013
De 2000 a 2013 hay 14 años, 4 de ellos bisiestos.
```

---

### Funciones: dificultad media

[⬆ Volver al índice](#índice)

#### ¿Qué escribe el programa? (2)

Indique, **sin ejecutarlo**, qué escribirá cada programa. Si el programa produce un error, indique cuál y por qué. Después ejecútelo para comprobar su respuesta.

##### Apartado 1

```python
def subrutina():
    global a
    print(a)
    a = 21
    return

subrutina()
a = 20
print(a)
```

##### Apartado 2

```python
def subrutina():
    nonlocal a
    print(a)
    a = 32
    return

a = 31
subrutina()
print(a)
```

##### Apartado 3

```python
def subrutina():
    print(a)
    a = 11
    return

a = 10
subrutina()
print(a)
```

##### Apartado 4

```python
def subrutina():
    def sub_subrutina():
        a = 5
        print(a)
        return

    a = 4
    sub_subrutina()
    print(a)
    return

a = 3
subrutina()
print(a)
```

##### Apartado 5

```python
def subrutina():
    def sub_subrutina():
        a = 5
        print(a)
        return

    return

a = 4
sub_subrutina()
print(a)
```

#### Dibujar triángulos

##### Apartado 1

Escriba un programa que pida la anchura de un triángulo y lo dibuje con
caracteres producto (`*`). El dibujo lo deben realizar **dos funciones que
reciban un parámetro** (ancho): una que dibuje la primera mitad del triángulo y
otra que dibuje la segunda mitad.

```text
Anchura del triángulo: 4
*
* *
* * *
* * * *
* * *
* *
*
```

##### Apartado 2

Escriba un programa que pida la anchura de un triángulo y dibuje una sucesión de
triángulos con caracteres producto (`*`):

```text
Anchura del triángulo: 3
*
* *
* * *
* *
*
*
* *
*
*
```

#### Generador de listas

##### Apartado 1

Escriba un programa que permita crear una lista de palabras (que puede ser
vacía). Para ello, el programa tiene que pedir un número y luego solicitar ese
número de palabras para crear la lista. Por último, el programa tiene que
escribir la lista. La lista debe ser solicitada por una **función (que no
necesita parámetros)**.

```text
Dígame cuántas palabras tiene la lista: 3
Dígame la palabra 1: Alberto
Dígame la palabra 2: Benito
Dígame la palabra 3: Carmen
La lista creada es: ['Alberto', 'Benito', 'Carmen']
```

> **Nota:** Se permite que la lista tenga 0 elementos. En caso de que el usuario
> escriba un número negativo, el programa puede avisar al usuario o simplemente
> crear una lista vacía.

##### Apartado 2

Escriba un programa que pida cuántas listas se quieren crear y las solicite a
continuación:

```text
Generador de listas
¿Cuántas listas quiere escribir? 2

Dígame cuántas palabras tiene la lista 1: 3
Dígame la palabra 1: Ana
Dígame la palabra 2: Bárbara
Dígame la palabra 3: Carmen
La lista 1 es: ['Ana', 'Bárbara', 'Carmen']

Dígame cuántas palabras tiene la lista 2: 2
Dígame la palabra 1: Alberto
Dígame la palabra 2: Bernardo
La lista 2 es: ['Alberto', 'Bernardo']
```

> **Nota:** Se puede añadir un parámetro a la función que crea la lista: el
> número de lista.

##### Apartado 3

Modifique el programa anterior de manera que las listas se escriban al final del
programa:

```text
Generador de listas
¿Cuántas listas quiere escribir? 2

Dígame cuántas palabras tiene la lista 1: 3
Dígame la palabra 1: Ana
Dígame la palabra 2: Bárbara
Dígame la palabra 3: Carmen

Dígame cuántas palabras tiene la lista 2: 2
Dígame la palabra 1: Alberto
Dígame la palabra 2: Bernardo

La lista 1 es: ['Ana', 'Bárbara', 'Carmen']
La lista 2 es: ['Alberto', 'Bernardo']
```

> **Nota:** Se puede crear una lista de listas en la que se vayan introduciendo
> las listas a medida que se generan.

---

### Funciones: dificultad alta

[⬆ Volver al índice](#índice)

#### ¿Qué escribe el programa? (3)

Indique, **sin ejecutarlo**, qué escribirá cada programa. Si el programa produce un error, indique cuál y por qué. Después ejecútelo para comprobar su respuesta.

##### Apartado 1

```python
def subrutina():
    def sub_subrutina():
        a = 5
        print(a)
        return

    global a
    a = 4
    sub_subrutina()
    print(a)
    return

a = 3
subrutina()
print(a)
```

##### Apartado 2

```python
def subrutina():
    def sub_subrutina():
        global a
        a = 5
        print(a)
        return

    global a
    a = 4
    sub_subrutina()
    print(a)
    return

a = 3
subrutina()
print(a)
```

##### Apartado 3

```python
def subrutina():
    def sub_subrutina():
        a += 3
        print(a)
        return

    a += 3
    sub_subrutina()
    print(a)
    return

a = 4
subrutina()
print(a)
```

##### Apartado 4

```python
def subrutina():
    def sub_subrutina():
        global a
        a = 5
        print(a)
        return

    a = 4
    sub_subrutina()
    print(a)
    return

a = 3
subrutina()
print(a)
```

#### Eliminar palabras de listas

##### Apartado 1

Escriba un programa que permita crear dos listas de palabras y que, a
continuación, elimine de la primera lista los nombres de la segunda lista. Las
listas deben ser solicitadas por una **función (que no necesita parámetros)** y
las palabras deben ser eliminadas por otra **función con dos parámetros** (las
dos listas).

```text
Dígame cuántas palabras tiene la lista: 5
Dígame la palabra 1: Carmen
Dígame la palabra 2: Carmen
Dígame la palabra 3: Alberto
Dígame la palabra 4: Benito
Dígame la palabra 5: David
La lista creada es: ['Carmen', 'Carmen', 'Alberto', 'Benito', 'David']

Dígame cuántas palabras tiene la lista de palabras a eliminar: 3
Dígame la palabra 1: Benito
Dígame la palabra 2: Juan
Dígame la palabra 3: Carmen

La lista de palabras a eliminar es: ['Benito', 'Juan', 'Carmen']
La lista es ahora: ['Alberto', 'David']
```

> **Nota:** Se permite que las listas tengan 0 elementos. En caso de que el
> usuario escriba un número negativo, el programa puede avisar al usuario o
> simplemente crear una lista vacía.

##### Apartado 2

Modifique el programa anterior de manera que el programa solicite dos listas
**sin repeticiones** y escriba el resultado al final:

```text
Dígame cuántas palabras tiene la lista 1: 5
Dígame la palabra 1: Carmen
Dígame la palabra 2: Carmen
Carmen ya está en la lista. Dígame la palabra 2: Pepe
Dígame la palabra 3: Alberto
Dígame la palabra 4: Benito
Dígame la palabra 5: David

Dígame cuántas palabras tiene la lista 2: 3
Dígame la palabra 1: Benito
Dígame la palabra 2: Juan
Dígame la palabra 3: Carmen

Las listas creadas inicialmente son:
['Carmen', 'Pepe', 'Alberto', 'Benito', 'David']
['Benito', 'Juan', 'Carmen']
Las listas tras borrar en la primera lista los elementos que aparecen en la segunda lista son:
['Pepe', 'David']
['Benito', 'Juan', 'Carmen']
```

> **Nota:** Se puede añadir un parámetro a la función que crea la lista: el
> número de lista.

##### Apartado 3

Modifique el programa anterior de manera que se escriban varias listas y el
programa elimine de las listas anteriores las palabras que aparecen en las
siguientes:

```text
Generador de listas
¿Cuántas listas quiere escribir? 3

Dígame cuántas palabras tiene la lista 1: 3
Dígame la palabra 1: Ana
Dígame la palabra 2: Bárbara
Dígame la palabra 3: Carmen

Dígame cuántas palabras tiene la lista 2: 3
Dígame la palabra 1: Alberto
Dígame la palabra 2: Bernardo
Dígame la palabra 3: Bárbara

Dígame cuántas palabras tiene la lista 3: 2
Dígame la palabra 1: Carmen
Dígame la palabra 2: Alberto

Las listas creadas inicialmente son:
['Ana', 'Bárbara', 'Carmen']
['Alberto', 'Bernardo', 'Bárbara']
['Carmen', 'Alberto']
Las listas tras borrar en cada lista las palabras de listas posteriores:
['Ana']
['Bernardo', 'Bárbara']
['Carmen', 'Alberto']
```

---

## 6. Ficheros

[⬆ Volver al índice](#índice)

En este ejercicio el programa crea un fichero HTML (y, en el último apartado,
también un fichero CSS). Abra el fichero generado en el navegador para ver el
resultado y revise su código fuente.

> **Nota:** Para escribir un fichero de texto:
>
> ```python
> with open("pagina.html", "w", encoding="utf-8") as fichero:
>     print("<p>¡Hola, mundo!</p>", file=fichero)
> ```

---

### Ficheros: dificultad media

[⬆ Volver al índice](#índice)

#### ¡Hola, mundo! con estilo

##### Apartado 1

Escriba un programa que genere una página que salude al mundo con un color de
fondo elegido al azar:

```html
<body style="background-color: hsl(303, 100%, 50%)">
  <p>¡Hola, mundo!</p>
</body>
```

> **Nota:** En `hsl(tono, 100%, 50%)` el tono es un número entre 0 y 360.

##### Apartado 2

Amplíe el programa anterior para que el tamaño del saludo se elija al azar
entre 200 % y 800 % (múltiplos de 100):

```html
<body style="background-color: hsl(166, 100%, 50%)">
  <p style="font-size: 400%">¡Hola, mundo!</p>
</body>
```

##### Apartado 3

Amplíe el programa anterior para que el tipo de letra se elija al azar entre
`serif`, `sans-serif`, `monospace` y `cursive`:

```html
<body style="background-color: hsl(65, 100%, 50%)">
  <p style="font-family: monospace; font-size: 800%">¡Hola, mundo!</p>
</body>
```

> **Nota:** Se puede usar `random.choice()` con una lista de las cuatro
> familias, o `random.randrange()` y un `if ... elif ... else`.

##### Apartado 4

Mejore el programa anterior para que genere dos ficheros: la página web y una
hoja de estilo CSS enlazada desde la página.

```html
<link rel="stylesheet" href="ficheros-1-b-4.css">
...
<body>
  <p>¡Hola, mundo!</p>
</body>
```

```css
body {
    background-color: hsl(155, 100%, 50%);
}

p {
    font-family: monospace;
    font-size: 600%;
}
```

---

## 7. Repaso

[⬆ Volver al índice](#índice)

Ejercicios que combinan todo lo anterior.

---

### Repaso: dificultad baja

[⬆ Volver al índice](#índice)

#### Convertidor a segundos

Escriba un programa que pida días, horas, minutos y segundos y calcule cuántos
segundos son en total.

```text
Convertidor a segundos
Dígame un número de días: 365
Dígame un número de horas: 5
Dígame un número de minutos: 48
Dígame un número de segundos: 45
365 días, 5 horas, 48 minutos y 45 segundos son 31556925 segundos
```

#### ¿Algún número par?

Escriba un programa que pregunte cuántos números se van a escribir, los pida y
diga si se ha escrito algún número par.

```text
Dígame cuántos números va a escribir: 5
Dígame el número 1: 17
Dígame el número 2: 5
Dígame el número 3: 7
Dígame el número 4: 22
Dígame el número 5: 19
Ha escrito algún número par
```

#### Lista de letras

Escriba un programa que pida un texto y cree una lista con sus caracteres.

```text
Dígame algo: Una prueba
La lista creada es ['U', 'n', 'a', ' ', 'p', 'r', 'u', 'e', 'b', 'a']
```

---

### Repaso: dificultad media

[⬆ Volver al índice](#índice)

#### Convertidor entre calendarios

El calendario musulmán empezó en el año 622 del calendario gregoriano y sus
años son algo más cortos. Una relación aproximada entre los dos es
`33 g = 32 m + 20526` (g: año gregoriano, m: año musulmán). Escriba un programa
que convierta un año de un calendario al otro en los dos sentidos.

```text
Convertidor entre calendarios
Dígame un año: 2002
El año 2002 del calendario gregoriano es aproximadamente el año 1423 del calendario musulmán.
El año 2002 del calendario musulmán es aproximadamente el año 2563 del calendario gregoriano.
```

#### Ripios

Escriba un programa que pida dos palabras y diga si riman: si coinciden las
tres últimas letras, riman; si solo coinciden las dos últimas, riman un poco;
si no, no riman.

```text
Ripios
Dígame una palabra: calamar
Dígame otra palabra: palomar
Las palabras calamar y palomar riman.
```

```text
Ripios
Dígame una palabra: madre
Dígame otra palabra: renombre
Las palabras madre y renombre riman un poco.
```

```text
Ripios
Dígame una palabra: pegajoso
Dígame otra palabra: calle
Las palabras pegajoso y calle no riman.
```

#### Grande, pequeño o en medio

Escriba un programa que pida tres números e indique de cada uno si es el más
grande, el más pequeño o el de en medio.

```text
Comparador de números
Escriba un número: 2000
Escriba un número: 1980
Escriba un número: 2500
2000 está en medio
1980 es el más pequeño
2500 es el más grande
```

```text
Comparador de números
Escriba un número: 25
Escriba un número: 25
Escriba un número: 12
25 es el más grande
25 es el más grande
12 es el más pequeño
```

#### Sucesión entera

Escriba un programa que pida un valor inicial, un valor final (mayor que el
inicial) y el número de valores intermedios, y escriba la lista de valores
equidistantes.

```text
Sucesión entera
Dígame el valor inicial: 10
Dígame el valor final (mayor que el inicial): 25
Dígame el número de valores intermedios (sin contar los extremos): 2
La lista correspondiente es [10, 15, 20, 25]
```

#### Palíndromos y capicúas

Escriba un programa que pida una palabra o un número y diga si es palíndromo o
capicúa (se lee igual al derecho y al revés).

```text
Dígame algo: 12321
12321 es capicúa o palíndroma
```

```text
Dígame algo: sometemos
sometemos es capicúa o palíndroma
```

#### Cambiar vocales

Escriba un programa que pida una frase y una vocal y cambie todas las vocales
de la frase por esa vocal.

```text
Dígame algo: tengo una hormiguita en la panchita
Dígame una vocal: a
La frase es ahora: tanga ana harmagaata an la panchata
```

> **Nota:** Convierta la frase en una lista, haga los cambios en la lista y
> vuelva a unirla con `"".join(lista)`.

#### Frases palíndromas

Escriba un programa que pida una frase y diga si es palíndroma, sin tener en
cuenta los espacios.

```text
Dígame algo: dabale arroz a la zorra el abad
dabale arroz a la zorra el abad es palíndroma
```

#### Letra del DNI

Escriba un programa que calcule la letra del DNI a partir del número. La letra
depende del resto de dividir el número entre 23:

| Resto | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Letra | T | R | W | A | G | M | Y | F | P | D | X | B |

| Resto | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Letra | N | J | Z | S | Q | V | H | L | C | K | E |

```text
Dígame su DNI (sin letra): 31415926
Su DNI (con letra) es: 31415926L
```

> **Nota:** Guardar las letras en la cadena `"TRWAGMYFPDXBNJZSQVHLCKE"` permite
> obtener la letra directamente con el resto como índice.

#### Años bisiestos y días entre dos años

Escriba un programa que pida dos años y escriba cuántos años bisiestos hay
entre ellos y cuántos días hay en total (incluidos los dos años).

```text
Dígame un año: 1800
Dígame otro año: 1900
Entre 1800 y 1900 (ambos incluidos) hubo/hay/habrá 24 años bisiestos y en total 36889 días.
```

```text
Dígame un año: 1900
Dígame otro año: 2000
Entre 1900 y 2000 (ambos incluidos) hubo/hay/habrá 25 años bisiestos y en total 36890 días.
```

---

### Repaso: dificultad alta

[⬆ Volver al índice](#índice)

#### Números romanos

Escriba un programa que convierta un número menor que 5000 a números romanos
(I = 1, V = 5, X = 10, L = 50, C = 100, D = 500, M = 1000). Se puede usar la
notación antigua, que permite hasta cuatro símbolos iguales seguidos.

```text
Dígame un número: 3799
En números romanos, 3799 se escribe MMMDCCLXXXXVIIII
```

> **Ampliación:** Use la notación moderna (IV, IX, XL, XC, CD, CM), en la que
> 3799 se escribe MMMDCCXCIX.

#### Domingo de Pascua

Escriba un programa que calcule la fecha del Domingo de Pascua de un año con el
método de Butcher (todas las divisiones son enteras):

1. a = resto de año / 19
2. b = cociente de año / 100; c = resto de año / 100
3. d = cociente de b / 4; e = resto de b / 4
4. f = cociente de (b + 8) / 25
5. g = cociente de (b − f + 1) / 3
6. h = resto de (19a + b − d − g + 15) / 30
7. i = cociente de c / 4; k = resto de c / 4
8. l = resto de (32 + 2e + 2i − h − k) / 7
9. m = cociente de (a + 11h + 22l) / 451
10. n = cociente de (h + l − 7m + 114) / 31; p = resto de (h + l − 7m + 114) / 31

El mes es `n` (3 = marzo, 4 = abril) y el día es `p + 1`.

```text
Dígame un año: 2002
El Domingo de Pascua del año 2002 fue/es/será el 31 de marzo.
```

```text
Dígame un año: 2003
El Domingo de Pascua del año 2003 fue/es/será el 20 de abril.
```

#### Master Mind (el usuario adivina)

Escriba una versión simplificada del Master Mind. El programa pide la longitud
de la cadena (de 2 a 9 cifras) y genera al azar una cadena de cifras **todas
distintas**. El usuario intenta adivinarla y, en cada intento, el programa dice
cuántas cifras ha acertado (en valor y en posición).

```text
Dígame la longitud de la cadena: 4
Intente adivinar la cadena: 1234
Con 1234 ha adivinado 1 valores.
Intente adivinar la cadena: 1243
Con 1243 ha adivinado 0 valores.
Intente adivinar la cadena: 1432
Con 1432 ha adivinado 2 valores.
Intente adivinar la cadena: 2431
Con 2431 ha adivinado 4 valores.
Felicidades
```

#### Master Mind (la máquina adivina)

Escriba un programa que juegue al Master Mind con las mismas reglas, pero
ahora es el usuario quien piensa la cadena y el ordenador quien intenta
adivinarla a partir de las respuestas.

```text
Dígame la longitud de la cadena: 4
Piense una cadena de 4 cifras distintas.
¿Es 2431? Dígame cuántas cifras he acertado: 1
¿Es 1324? Dígame cuántas cifras he acertado: 2
¿Es 4321? Dígame cuántas cifras he acertado: 0
¿Es 1234? Dígame cuántas cifras he acertado: 4
Gracias por jugar conmigo.
```

---

### Repaso: simulacro de examen

[⬆ Volver al índice](#índice)

Ejercicios con el formato de un examen práctico breve. Cada uno combina
varios temas del curso y se resuelve en un único programa.

En todos se valora, además de que el programa funcione:

- Usar las **funciones** que pide el enunciado.
- **Validar** los datos que escribe el usuario.
- Respetar el formato de los mensajes de los ejemplos.

#### Simulacro 1: corrector de exámenes tipo test

Un examen tipo test tiene 10 preguntas con cuatro opciones. La plantilla de
respuestas correctas se guarda en el programa:

```python
PLANTILLA = "ABCDABCDAB"
```

Escriba un programa que pregunte cuántos alumnos hay y, para cada uno, pida
su nombre y sus respuestas (un guion `-` indica una pregunta en blanco). Las
respuestas deben tener exactamente 10 caracteres; si no, se vuelven a pedir.

Cada acierto suma 1 punto, cada fallo resta 0.25 y las preguntas en blanco no
puntúan. Al final, el programa escribe la nota de cada alumno, la nota media
con dos decimales y el alumno con la mejor nota.

```text
CORRECTOR DE EXÁMENES
¿Cuántos alumnos hay? 3
Nombre: Lucía
Respuestas: ABCDABCDAB
Nombre: Hugo
Respuestas: ABCD
Debe escribir 10 respuestas. Respuestas: ABCDABCD--
Nombre: Sara
Respuestas: ABDDACCDBB

Lucía: 10.0
Hugo: 8.0
Sara: 6.25
Nota media: 8.08
Mejor nota: Lucía
```

**Funciones obligatorias:** `pedir_respuestas()` (devuelve una cadena de 10
caracteres) y `corregir(respuestas)` (devuelve la nota).

| Criterio | Puntos |
| --- | --- |
| Pedir los datos y validar la longitud | 3 |
| Corrección con aciertos, fallos y blancos | 4 |
| Nota media y mejor nota | 3 |

#### Simulacro 2: temperaturas de la semana

Escriba un programa que pida la temperatura máxima de cada día de la semana y
las guarde en una lista. Si el usuario no escribe un número, se le vuelve a
pedir. Después escribe la temperatura media con un decimal, el día más
caluroso, el día más frío y los días que han superado la media.

```text
TEMPERATURAS DE LA SEMANA
Temperatura del lunes: 18.5
Temperatura del martes: veinte
Escriba un número. Temperatura del martes: 20
Temperatura del miércoles: 22.5
Temperatura del jueves: 19
Temperatura del viernes: 17.5
Temperatura del sábado: 21
Temperatura del domingo: 23

Temperatura media: 20.2 ºC
Día más caluroso: domingo (23.0 ºC)
Día más frío: viernes (17.5 ºC)
Días por encima de la media: miércoles, sábado, domingo
```

> **Pista:** Guarde los nombres de los días en otra lista, en el mismo orden
> que las temperaturas.

**Funciones obligatorias:** `pedir_numero(mensaje)` (repite la pregunta hasta
que se escriba un número) y `media(lista)`.

| Criterio | Puntos |
| --- | --- |
| Pedir las temperaturas con validación | 3 |
| Temperatura media | 2 |
| Día más caluroso y más frío | 3 |
| Días por encima de la media | 2 |

#### Simulacro 3: comprobador de direcciones IP

Escriba un programa que pida direcciones IPv4 hasta que el usuario escriba una
línea vacía. Para cada dirección indica si es válida y, si no lo es, el
motivo. Una dirección es válida si tiene cuatro números enteros entre 0 y 255
separados por puntos.

Si la dirección es válida, el programa indica también su clase según el primer
número (A: 0-127, B: 128-191, C: 192-223, D: 224-239, E: 240-255) y si es
privada (empieza por `10.`, por `192.168.` o por `172.` seguido de un número
entre 16 y 31).

```text
COMPROBADOR DE DIRECCIONES IP
Dirección (vacía para terminar): 10.0.0
No es válida: debe tener 4 números separados por puntos.
Dirección (vacía para terminar): 192.168.1.300
No es válida: 300 no está entre 0 y 255.
Dirección (vacía para terminar): 172.20.5.1
Válida. Clase B, privada.
Dirección (vacía para terminar): 8.8.8.8
Válida. Clase A, pública.
Dirección (vacía para terminar):
Programa terminado.
```

> **Pista:** `"192.168.1.300".split(".")` devuelve
> `["192", "168", "1", "300"]`, y `"12a".isdigit()` devuelve `False`.

**Funciones obligatorias:** `comprobar_ip(texto)` (devuelve un mensaje de
error o una cadena vacía si es válida) y `clase_ip(primer_numero)`.

| Criterio | Puntos |
| --- | --- |
| Bucle hasta línea vacía | 1 |
| Validación con el motivo del error | 4 |
| Clase de la dirección | 2.5 |
| Dirección privada o pública | 2.5 |

#### Simulacro 4: temporada de un equipo

Escriba un programa que pida el nombre de un equipo y después los resultados
de sus partidos con el formato `goles a favor-goles en contra` (por ejemplo,
`3-1`), hasta que el usuario escriba una línea vacía. Si un resultado no tiene
ese formato, se avisa y no se cuenta.

Al terminar, el programa escribe los partidos jugados, ganados, empatados y
perdidos, los puntos (3 por victoria y 1 por empate) y los goles a favor y en
contra.

```text
TEMPORADA
Nombre del equipo: Leones
Resultado (vacío para terminar): 3-1
Resultado (vacío para terminar): 0-0
Resultado (vacío para terminar): 3_1
Formato incorrecto. Escriba, por ejemplo, 3-1.
Resultado (vacío para terminar): 1-2
Resultado (vacío para terminar): 2-0
Resultado (vacío para terminar):

Leones ha jugado 4 partidos: 2 ganados, 1 empatados y 1 perdidos.
Puntos: 7
Goles a favor: 6. Goles en contra: 3.
```

**Funciones obligatorias:** `leer_resultado(texto)` (devuelve una tupla con
los dos números, o `None` si el formato no es correcto) y
`puntos(goles_favor, goles_contra)`.

| Criterio | Puntos |
| --- | --- |
| Bucle hasta línea vacía | 1.5 |
| Validación del formato | 3 |
| Partidos ganados, empatados y perdidos | 2.5 |
| Puntos y goles | 3 |

#### Simulacro 5: butacas de una sala pequeña

Una sala tiene 3 filas de 5 butacas. Su estado se guarda en una lista de
listas, donde `"L"` es una butaca libre y `"X"` una ocupada. Cada entrada
cuesta 7 €.

Escriba un programa que pida reservas (fila y butaca) hasta que el usuario
escriba 0 como fila. Si la fila o la butaca no existen, o la butaca ya está
ocupada, se avisa. Al terminar, el programa muestra la sala y la recaudación.

```text
RESERVA DE BUTACAS
Fila (0 para terminar): 2
Butaca: 3
Reservada la butaca 3 de la fila 2.
Fila (0 para terminar): 2
Butaca: 3
Esa butaca ya está ocupada.
Fila (0 para terminar): 4
Esa fila no existe.
Fila (0 para terminar): 1
Butaca: 5
Reservada la butaca 5 de la fila 1.
Fila (0 para terminar): 0

    1 2 3 4 5
 1  L L L L X
 2  L L X L L
 3  L L L L L

Entradas vendidas: 2. Recaudación: 14 €
```

**Funciones obligatorias:** `crear_sala(filas, butacas)` (devuelve la lista de
listas con todas las butacas libres) y `mostrar_sala(sala)`.

| Criterio | Puntos |
| --- | --- |
| Crear la sala | 2 |
| Bucle de reservas con todas las comprobaciones | 4 |
| Mostrar la sala | 2.5 |
| Entradas vendidas y recaudación | 1.5 |

#### Simulacro 6: herramientas de texto

Escriba un programa que pida una frase y después muestre un menú que se
repite hasta que el usuario elige salir. Cada opción llama a una función que
recibe la frase y devuelve el resultado:

1. **Pasar a mayúsculas.**
2. **Contar palabras.**
3. **Contar vocales** (sin tildes, da igual que sean mayúsculas o
   minúsculas).
4. **Escribir al revés.**
5. **Salir.**

Si el usuario elige una opción que no existe, el programa avisa.

```text
HERRAMIENTAS DE TEXTO
Escriba una frase: Hola mundo desde Python

1. Pasar a mayúsculas
2. Contar palabras
3. Contar vocales
4. Escribir al revés
5. Salir
Opción: 1
HOLA MUNDO DESDE PYTHON

Opción: 2
La frase tiene 4 palabras.

Opción: 3
La frase tiene 7 vocales.

Opción: 4
nohtyP edsed odnum aloH

Opción: 7
Opción no válida.

Opción: 5
¡Hasta pronto!
```

**Funciones obligatorias:** `mayusculas(frase)`, `contar_palabras(frase)`,
`contar_vocales(frase)` y `al_reves(frase)`.

| Criterio | Puntos |
| --- | --- |
| Menú que se repite y opción no válida | 3 |
| Pasar a mayúsculas | 1.5 |
| Contar palabras | 1.5 |
| Contar vocales | 2 |
| Escribir al revés | 2 |

---

> La mayoría de estos ejercicios están adaptados del curso
> [Introducción a la programación con Python](https://www.mclibre.org/consultar/python/)
> de Bartolomé Sintes Marco (mclibre.org), distribuido bajo licencia
> [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es).

[⬆ Volver al índice](#índice) · [⌂ Volver al inicio](index.md)
