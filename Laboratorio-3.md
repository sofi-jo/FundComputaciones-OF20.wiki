### Universidad Técnica Particular de Loja
Nombre: Adriana Sofía Jaramillo Ochoa
Fecha: 13 /Oct / 2019
## Investigar:
### Sistemas de Numeración
El sistema de numeración de uso común, conocido como sistema decimal o base 10, utiliza diez dígitos (0, 1,..., 9) para representar números. El sistema decimal es posicional porque el valor de un número se obtiene multiplicando cada dígito por la potencia de 10 que le corresponde a la posición del dígito dentro del número.

* Conversión de decimal a binario
Para  pasar  un  número  entero  de  base  decimal  a  base binaria,  se  divide  el  número  decimal  para  2,  el  cociente se  vuelve  a  dividir  entre  dos,  y  así  sucesivamente;  los restos obtenidos forman el número en el sistema binario.
 ![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/tarea3fc/uno.png)
### Conversión de binario a decimal
Para convertir un número entero de base binaria en base decimal  se  recurre  al  polinomio  equivalente  operando este en modo decimal.
![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/tarea3fc/Captura.PNG)
* Operación con números binarios
1. Suma en Binario
La tabla de sumar, en binario, es mucho más sencilla que en decimal. Sólo hay que recordar cuatro combinaciones posibles:
Las sumas 0 + 0, 0 + 1 y 1 + 0 son evidentes:

0 + 0 = 0

0 + 1 = 1

1 + 0 = 1


Pero la suma de 1+1, que sabemos que es 2 en el sistema decimal, debe escribirse en binario con dos cifras (10) y, por tanto 1+1 es 0 y se arrastra una unidad, que se suma a la posición siguiente a la izquierda.

1. Resta en Binario
Las restas 0 - 0, 1 - 0 y 1 - 1 son evidentes:

0 – 0 = 0

1 – 0 = 1

1 – 1 = 0


La resta 0 - 1 se resuelve, igual que en el sistema decimal, tomando una unidad prestada de la posición siguiente: 10 - 1, es decir, 210 – 110 = 1.  Esa unidad prestada debe devolverse, sumándola, a la posición siguiente.

1. Multiplicación Binaria
Como los factores de la multiplicación sólo pueden ser CEROS o UNOS, el producto sólo puede ser CERO o UNO. En otras palabras, las tablas de multiplicar del cero y del uno son muy fáciles de aprender:
En un ordenador, sin embargo, la operación de multiplicar se realiza mediante sumas repetidas. Eso crea algunos problemas en la programación porque cada suma de dos UNOS origina un arrastre, que se resuelven contando el número de UNOS y de arrastres en cada columna. Si el número de UNOS es par, la suma es un CERO y si es impar, un UNO. Luego, para determinar los arrastres a la posición superior, se cuentan las parejas de UNOS.

1. División Binaria
La división es muy fácil de realizar, porque no son posibles en el cociente otras cifras que UNOS y CEROS.
Se intenta dividir el dividendo por el divisor, empezando por tomar en ambos el mismo número de cifras (100 entre 110, en el ejemplo). Si no puede dividirse, se intenta la división tomando un dígito más (1001 entre 100).
Si la división es posible, entonces, el divisor sólo podrá estar contenido una vez en el dividendo, es decir, la primera cifra del cociente es un UNO. En ese caso, el resultado de multiplicar el divisor por 1 es el propio divisor. Restamos las cifras del dividendo del divisor y bajamos la cifra siguiente.
El procedimiento de división continúa del mismo modo que en el sistema decimal.

![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/tarea3fc/tres.PNG)
![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/tarea3fc/cuatro.PNG)
