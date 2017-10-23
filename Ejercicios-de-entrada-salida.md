# Lista de ejercicios - Para estos ejercicios no deberá usar estructuras de repetición.

* **P01.** Escribir un programa que muestre la tabla de multiplicar de cualquier número entero n ingresado. Es importante que los números aparezcan alineados.

* [tabla de multiplicar - OmegaUp](https://omegaup.com/arena/problem/Tabla-multiplicar/#problems)

```
$ ./tabla 
125
  1 x 125 = 125
  2 x 125 = 250
  3 x 125 = 375
  4 x 125 = 500
  5 x 125 = 625
  6 x 125 = 750
  7 x 125 = 875
  8 x 125 = 1000
  9 x 125 = 1125
 10 x 125 = 1250
$ ./tabla 
9
  1 x   9 =   9
  2 x   9 =  18
  3 x   9 =  27
  4 x   9 =  36
  5 x   9 =  45
  6 x   9 =  54
  7 x   9 =  63
  8 x   9 =  72
  9 x   9 =  81
 10 x   9 =  90
```

* **P02.** Lea un número entero N (0 &lt; N &lt; 1000).  Utilizando operadores a nivel de bits muestre el valor en binario. Use el siguiente ejemplo como referencia para el formato de salida:

```
$ ./OperadoresBits 
127
0 0 0 0 1 1 1 1 1 1 1

$ ./OperadoresBits 
39
0 0 0 0 0 1 0 0 1 1 1

$ ./OperadoresBits 
498
0 0 1 1 1 1 1 0 0 1 0
```


* **P03.** Escriba un programa que lea un número entero positivo, deberá imprimir los dígitos en orden inverso dejando un espacio entre cada uno. Imprima 8 dígitos para cada número, por lo que deberá considerar los 0 a la izquierda en caso de que el número leído sea de menos de 8 dígitos. Para este problema use divisiones enteras y módulos.

```
$ ./numeroInvertir
127
0 0 0 0 0 7 2 1

$ ./numeroInvertir
87654321
1 2 3 4 5 6 7 8

$ ./numeroInvertir
4569
9 6 5 4 0 0 0 0
```


* **P04.** Escriba un programa que lea un número entero positivo de 32 bits en hexadecimal (**%x**). Use operadores a nivel de bits y máscaras para mostrar los dígitos por separado. Imprima siempre los 8 dígitos en hexadecimal.


```
$ ./numeroHexa
0xabc123
0 0 a b c 1 2 3

$ ./numeroHexa
0x12de
0 0 0 0 1 2 d e 
```


* **P05.** Escriba un programa que lea un caracter. Deberá imprimir el caracter en la siguiente línea y su valor numérico correspondiente en código ASCII y en hexadecimal. Vea los ejemplos para mayor detalle.
```
$ ./ascii
a
Caracter       a
ASCII         97
Hexadecimal   61

$ ./ascii
z
Caracter       z
ASCII        122
Hexadecimal   7a

$ ./ascii
@
Caracter       @
ASCII         64
Hexadecimal   40
```


* **P06.** Escriba un programa que lea 3 valores reales positivos correspondientes a los lados de un triángulo. deberá calcular e imprimir el área del triángulo. Suponga que los lados siempre son válidos. Use el tipo de dato **double**. [Area de un triángulo (OmegaUp)](https://omegaup.com/arena/problem/area-triangulo-inout#problems)

![area triangulo ](https://github.com/moiseserg/peUTM/blob/master/images/areaTriangulo.png)


```
$ ./areaTriang 
8 10 6
Lado 1:     8.0000
Lado 2:    10.0000
Lado 3:     6.0000

Area  :    24.0000

$ ./areaTriang 
15 
12 
20
Lado 1:    15.0000
Lado 2:    12.0000
Lado 3:    20.0000

Area  :    89.6657

$ ./areaTriang 
1   1  1
Lado 1:     1.0000
Lado 2:     1.0000
Lado 3:     1.0000

Area  :     0.4330
```



* **P07.** Escriba un programa que lea 3 valores reales (**a**, **b**, **c**)correspondientes a los coeficientes de la ecuación **ax<sup>2</sup> + bx + c**. Suponga únicamente casos en que las raíces son reales y diferentes. Muestre los valores de las raíces.  Use tipos de datos **double**. Considere en el siguiente formato:

* [Raíces (OmegaUp) - Usar operador ternario](https://omegaup.com/arena/problem/Raices#problems)
* [Raíces de un polinomio de segundo grado](https://omegaup.com/arena/problem/raices-p2/#problems)

```
$ ./raices 
2 5 -9
Raíz 1: 2.4244
Raíz 2: -7.4244

$ ./raices 
2 5 -9
Raíz 1: 1.2122
Raíz 2: -3.7122
```


* **P08.** Suponga dos puntos sobre un plano cartesiano. Calcule la distancia entre dos puntos, dados como datos de entrada las coordenadas de los puntos en valores reales. Use tipo de dato **double** para todas las operaciones.

```
$ ./distancia
(0,1) 
(1,0)
Punto 1: (    0.0000,     1.0000)
Punto 2: (    1.0000,     0.0000)
Distancia: 1.4142

$ ./distancia
(125.66, 966.33)
(12.33, -9633.9)
Punto 1: (  125.6600,   966.3300)
Punto 2: (   12.3300, -9633.9000)
Distancia: 10600.8358

```

* **P09.** Escribe un programa que lea la hora actual en formato hora:minutos:segundos e imprima la hora que será después de pasado un segundo.  Use módulos para resolver este problema para no tener que usar condiciones.
[Reloj (OmegaUp)](https://omegaup.com/arena/problem/Reloj#problems)
```
$ ./reloj
22:15:32
22:15:33

$ ./reloj
03:05:59
03:06:00

$ ./reloj
23:59:59
00:00:00
```

* **P10.** Escribe un programa que lea la hora actual en formato **hora:minutos** e imprima el ángulo entre las manecillas del reloj.

[Manecillas del reloj](https://omegaup.com/arena/problem/manecillas-reloj/#problems)

| Entrada de ejemplo| Salida para el ejemplo  |
| -------- | ------- |
|12:00 | 0.000 |
|9:00 | 90.000 |
|3:19 | 14.500 |
|12:46 | 107.000 |

