### Convertir los ejercicios en Miniespecificaciones
## 3.7 Calculo del área de un triángulo
Diseñar un algoritmo para calcular el área de un triangulo.

Análisis: El área de un triangulo esta en función de la longitud de su base
y su altura y esta representada por la expresion aritmetica A = (base ×
altura)/2.

Proc: Área del triángulo

Entero: base, altura, área

Lea base, altura // Lee los datos de entrada base y altura

área ← (base × altura)/2 // Calcula el área

Escriba “El área del triangulo es ”, área

// Escribe los resultados del área

Fin proc

### Inicio
  //Declaración de Variables

  base(i(0-n)),altura(i(0-n)), area(i(0-n))

  //Inicializacion de variables

  base<-0, altura<-0, area<-0

  //Entrada de datos

  <<"Ingresar el valor de la base"
  >> base

  <<"Ingresar el valor de altura"
  >>altura
  
  //Proceso
  area<- (base*altura)/2

  //Salida de datos
  <<"El área del triangulo", "es", +area

### Fin

## Ejemplo 3.8 Cálculo de la longitud de una circunferencia de radio r

Diseñe un algoritmo para calcular la longitud de una circunferencia de radio r.

Análisis: La longitud de una circunferencia de radio r está dada por la
ecuación

L = 2πr

El valor de π es una constante igual a 3.1416; y la variable del radio (r)
debe ser leída.

Proc: Longitud de circunferencia

Real: r, Pi, L

Lea r // Lee el radio (r) de la circunferencia

Pi ← 3.1416 // Se inicializa la constante π

L ← 2 × Pi × r // Calcula la longitud de la circunferencia

Escriba “La longitud de la circunferencia es igual a”, L

// Escribe los resultados del cálculo de la longitud L de la circunferencia
Fin proc

### Inicio
  //Declaración de Variables

  r(d(0-n)), Pi(c(3,1416)), l(d(0-n))

  //Inicializacion de variables

  r<-0, Pi<-3,1416, l<-0

  //Entrada de datos

  <<"Ingresar el valor de r"
  >> r

  <<"Ingresar el valor de Pi"
  >>Pi
 
  //Proceso

  l<- (2*Pi*r)

  //Salida de datos

  <<"La longitud de la circunferencia", "es", +l

### Fin

## Ejemplo 3.9 Cálculo del volumen de un cono

Diseñar un algoritmo para calcular el volumen de un cono teniendo como datos de entrada la generatriz (g) del cono y su radio (r).

Análisis: La generatriz (g) del cono en función de la altura del cono (h) y de su radio (r) es igual a g2 = h2 + r2; luego h =&#8730;(g2−r2) , derivado de lo cual, teniendo la altura, se puede calcular el volumen del cono, el cual es
igual a V = (πr2h)/3.

Proc: Volumen del cono
Real: g, r, Pi, h, V

Lea g, r // Lee los datos de entrada, la generatriz
// y el radio

Pi ← 3.1416 // Se inicializa la constante π

h ← √(g + g − r + r) // Cálculo de la altura (h) en función de la
// generatriz y el radio

V ← (Pi * r * r * h)/3 // Calcula del volumen (V ) del cono

Escriba “El volumen del cono es ”, V

// Escribe el resultado volumen
Fin proc

### Inicio
  //Declaración de Variables

  g(d(0-n)), Pi(c(3,1416)), r(d(0-n)), h(d(0-n)), v(d(0-n))

  //Inicializacion de variables

  g<-0, Pi<-3,1416, r<-0, h<-0, v<-0

  //Entrada de datos

  <<"Ingresar el valor de g"
  >> g

  <<"Ingresar el valor de r"
  >>r
 
  //Proceso

  h ← √(g + g − r + r)

  v ← (Pi * r * r * h)/3

  //Salida de datos

  <<"El volumen del cono", "es", +v

### Fin

## Ejemplo 3.10 Número total de conexiones entre los servidores de una red dado un conjunto de n servidores que apoyen una red de computadores.

Diseñe un algoritmo para calcular el número total de conexiones entre los
servidores que soportan la red.
Análisis: Un servidor (server ) es, a su vez, un computador que al estar inserto en una red de computadores suministra servicios de procesamiento de información a otros computadores que reciben el nombre de “clientes”.
El número de conexiones entre los servidores a través de la red, siendo el número de servidores n, está representado por la tabla 3.1.
Tabla 3.1 Generación del número de conexiones (C) derivadas de un conjunto de servidores (N)

Número de servidores (n)  Número total de conexiones (C)

0                                0

1                                0

2                                1

3                                3

4                                6

.                                .

.                                .

.                                .

N                      <sup>N</sup>&frasl;<sub>2</sub>=<sup>N(N − 1)</sup>&frasl;<sub>2</sub>



Proc: Total conexiones entre n servidores 
Entero: n, c

Lea n // Lee n, el n´umero de servidores de la red

c ← n × (n − 1)/2 // Calcula la expresión del número de conexiones

Escriba “Para una cantidad de servidores n = ”, n

// Escribe el número de servidores

Escriba “Existe un número total de conexiones = ”, c

// Número total de conexiones

Fin proc

### Inicio
  //Declaración de Variables

  n(i(0-n)), c(i(0-n))

  //Inicializacion de variables

  n<-0, c<-0

  //Entrada de datos

  <<"Ingrese el número de servidores"
  >> n

  //Proceso

  c<-(n*(n-1)/2)

  //Salida de datos

  <<"Para una cantidad de número de servidores : ", +n

  <<"Existe un total de conexiones de : ", +c

### Fin

## Ejemplo 3.11 Cálculo del número de metros cúbicos contaminados por una pila

Si es posible que una sola pila contamine 175 000 litros de agua, ¿cuántos metros cúbicos de agua serán contaminados por la población de una ciudad de n millones de habitantes en un año si cada persona utiliza 2 pilas al semestre?

Análisis: En los dos semestres del año cada persona utilizara 4 pilas. Luego, el número de litros que contaminan los n millones de personas es de 4 × n × 175000 (n en millones). Por lo tanto, el número de metros cúbicos contaminados (Mcc) es igual a 4 × 175 × n, porque un metro cúbico tiene
1000 litros.

Proc: Metros cúbicos contaminados

Entero: n, Mcc

Lea n // Lee en millones n, el número de// habitantes de la ciudad
Mcc ← 4 × 175 × n // Calcula la expresión del número de m3 // contaminados

Escriba “Una ciudad con un número de = ”, n, “ millones de habitantes”
// Escribe el resultado de la contaminación

Escriba “Contamina = ”, Mcc, “ millones de metros cúbicos de H2O”
// Si n = 1 millón, 700 millones de metros cúbicos de agua
// son contaminados

Fin proc

### Inicio
  //Declaración de Variables

  n(i(0-n)), c(i(0-n))

  //Inicializacion de variables

  n<-0, Mcc<-0

  //Entrada de datos

  <<"Ingrese el número de habitantes de la ciudad"
  >> n

  //Proceso
  Mcc<-4*175*n

  //Salida de datos
  <<"Una ciudad con un número de habitantes de= ",+n, "millones de habitantes";
  <<"Contamina= ", +Mcc, "millones de metros cúbicos de H2O";

### Fin

## Ejemplo 3.12 Cálculo de la resistencia total de un circuito en paralelo

Suponga que un circuito eléctrico tiene dos resistencias en paralelo, R1 y R2, diseñe un algoritmo para calcular la resistencia total del circuito.

Análisis: La resistencia total de un circuito en paralelo de n resistencias
está representada por la ecuación:  1/Rt= 1/R1 + 1/R2 + ... +1/Rn

Luego, la resistencia total del circuito está dada por la fórmula

Rt= 1/[(1/R1)+(1/R2)...+(1+Rn)]

Por lo tanto, cuando se tienen dos resistores conectados en paralelo, la resistencia total es:

Rt= 1/[(1/R1)+(1/R2)]

Proc: Cálculo de la resistencia total de dos resistores conectados en paralelo 

Lea R1,R2 // Lee los resistores R1 y R2 del circuito

// Calcula la expresión del número de conexiones

Rt ← 1/((1/R1) + (1/R2))

Escriba “Para un circuito con dos resistores = ”, R1, “, ”, R2

// Escribe el valor de las resistencia conectadas en paralelo R1 y R2

Escriba “conectado en paralelo, la resistencia total Rt es igual a = ”, Rt

// Escribe el calculo de la resistencia total

Fin proc
### Inicio
  //Declaración de Variables

  R1(d(0-n)), R2(d(0-n)), Rt(d(0-n))

  //Inicializacion de variables

  R1<-0, R2<-0, Rt<-0

  //Entrada de datos

  <<"Ingrese El valor del Resistor 1"
  >> R1


  <<"Ingrese El valor del Resistor 2"
  >> R2

  //Proceso

  Rt<-1/((1/R1) + (1/R2))

  //Salida de datos

  <<"Un circuito de resistores",+R1, "y", +R2;

  <<"Conectado en paralelo, la resistencia total es: ", +Rt

### Fin 

## Ejemplo 3.13 Área del trapecio circular

Dado el radio mayor (R) y el radio menor (r) de un trapecio circular de amplitud en grados igual a g grados, diseñe un algoritmo que calcule el área del trapecio circular.
Análisis: La ecuación representativa del área (A) del trapecio circular es
A = [∏(R² - r²)]/360

Proc: Cálculo del área del trapecio circular 

// Lee primero el radio mayor (Rma), el radio menor (Rme) y

// la amplitud en grado (g)

// Se debe tener en cuenta diferenciar las variables

// de lecturas de los dos radios

Entero:Rma, Rme, g, Pi, A

LeaRma,Rme, g

Pi ← 3.1416 // Se inicializa la constante Pi

A ← (Pi × (Rma × Rma − Rme × Rme) × g)/360

// Calcula el área del trapecio circular
Escriba “Para un trapecio de radio mayor y de radio menor

iguales a = ”, Rma, “, ”, Rme

Escriba “Si el trapecio tiene una amplitud en grados de = ”, g

Escriba “El área del trapecio circular es igual a = ”, A

// Escribe el área del trapecio circular

Fin proc
### Inicio
  //Declaración de Variables

  Rma(i(0-n)), numPi(c(3,1416)), Rme(i(0-n)), g(i(0-n)), A(d(0-n))

  //Inicializacion de variables

  Rma<-0, numPi<-3,1416, Rme<-0, g<-0, A<-0

  //Entrada de datos

  <<"Ingresar el valor de el radio mayor"
  >> Rma

  <<"Ingresar el valor de el radio menor"
  >>Rme

  <<"Ingresar el valor de la amplitud en grados"
  >>g
 
  //Proceso

  A<-(numPi*(Rma*Rma-Rme*Rme))/360

  //Salida de datos

  <<"Si el trapecio tiene una amplitud de",+g ,"El área del trapecio circular es :",+A

### Fin

Ejemplo 3.14 Cálculo del valor presente


Suponga que un inversionista invierte un capital C a una tasa de interés t durante n años. Si el interés de inversión es del 7 %, diseñe un algoritmo que calcule el valor presente del capital invertido al final del año K de la inversión.

Análisis: Un capital C que se invierte a una tasa de interés del t a n años al término de los años mencionados recibir ‘a un capital que traído a valor presente (V P) es igual a: VP= C/ (1 + t)n 

Proc: Valor presente de una inversión 

Entero: C, K

Real: t, V P

Lea C,K // Se lee el capital C y el número de años K

t ← 7/100 // Se inicializa la constante del interés de inversión

V P ← C/(1 + t)<sup>k</sup> // Se calcula el valor presente de la inversión en los K años

// La notación ++ es el símbolo del operador exponencial

Escriba “El valor presente de la inversión es = ”, V P

Fin proc
### Inicio
  //Declaración de Variables

  c(i(0-n)), K(i(0-n)), t(d(0-n)), VP(d(0-n))

  //Inicializacion de variables

  c<-0, K<-0, t<-0, VP<-0

  //Entrada de datos

  <<"Ingresar el valor de el capital"
  >> c

  <<"Ingresar el valor de el número de años "
  >>k
 
  //Proceso

  t<-7/100
  VP<- C/(1+t)^k
 

  //Salida de datos

  <<"El valor presente de la inversión es:", +VP

### Fin


Ejemplo 3.15 Método de ciframiento del Caesar

Suponga el sistema de números digitales [0 al 9]; en un sistema de seguridad
utilizan el método de cifrado llamado Caesar Method con un desplazamiento
de n (1 ≤ n ≤ 9); si se captura un digito fuente igual a d, diseñe una algoritmo para cifrar el digito.

Análisis: Los número digitales son 0 1 2 3 4 5 6 7 8 9; si cada uno de ellos se cifra con el método del Caesar con desplazamiento de 1 unidad, los resultados son 1 2 3 4 5 6 7 8 9 10; si a estos números se le aplica el módulo 10, el resultado de la función da un texto cifrado de números igual a 1 2 3 4 5 6 7 8 9 0; luego, si el código es 72815234 si se cifran sus dígitos, con la función de cifrado anteriormente expuesta, da como resultado 83926345;

por lo tanto, la función de Encriptación  (E) que recibe un dígito d y se
desplaza n posiciones de cifrado está representada por la ecuación

En(d) = (d + n)mod 10

Proc: Caesar Method con desplazamiento n 

Entero: d, n, c

Lea d, n // Se lee el dígito que se va a cifrar d y el desplazamiento aplicado n

c ← (d + n)mod 10 // cifrado del d´ıgito con desplazamiento  n sobre la variable c

// mod es la función módulo

Escriba “El dígito de entrada = ”, d

Escriba “Cifrado con el método del Caesar con un desplazamiento = ”, d

Escriba “El dígito cifrado es igual a = ”, c

Fin proc

### Inicio
  //Declaración de Variables

  n(i(0-n)), d(i(0-n)), c(i(0-n))

  //Inicialización de variables

  n<-0, d<-0, c<-0

  //Entrada de datos

  <<"Ingrese el dígito que se va a cifrar "
  >> d

  <<"Ingrese el desplazamiento aplicado"
  >> n

  //Proceso

  c ← (d + n)mod 10

  //Salida de datos

  <<"El dígito de entrada",n,
    "cifrado con el método del caesar con un desplazamiento: ",d 
    " el dígito cifrado es igual a:",c

### Fin 

