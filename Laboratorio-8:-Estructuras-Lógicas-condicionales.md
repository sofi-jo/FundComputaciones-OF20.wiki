### 3.10.1 Condicionales

## 1. Escriba instrucciones Si-Sino apropiadas para cada una de las siguientes condiciones:

**a) Si un ángulo es igual a 90 grados, imprima el mensaje “El ángulo es un ángulo recto”; de lo contrario imprima el mensaje “El ángulo no es un ángulo recto”.**

Inicio

 Si (angulo == a 90) entonces

    << "El ángulo es un ángulo recto"

 Sino

    <<"El ángulo no es un ángulo recto"

 Fin-si 

Fin 

**b) Si la temperatura está por encima de 100 grados, despliegue el mensaje “arriba del punto de ebullición del agua”; de lo contrario despliegue el mensaje “abajo del punto de ebullición del agua”.**

Inicio 

 Si(temperatura>=100 grados) entonces

    <<"arriba del punto de ebullición del agua"

 Sino 

    <<"abajo del punto de ebullición del agua”
  
 Fin-si

Fin

**c) Si el número es positivo, sume al número sumpos, sino sume el número a sumneg.**

Inicio 

  Si (num>=1) entonces

     num=num+sumpos

  Sino

     num=num+sumneg
   
  Fin-si
  
  Fin

**d) Si la pendiente es menor que 0.5, fije la variable flag en 0; de lo contrario fijar flag en 1.**
 
 Inicio

    Si(pendiente<0.5) entonces

      flag=0

    Sino

      flag=1
  
  Fin

**e) Si la edad es mayor que 18, muestre el mensaje “La persona es mayor de edad”; en caso contrario, muestre “La persona es menor de edad”.**

Inicio
   
    Si(edad>18) entonces

      <<"La persona es mayor de edad"

    Sino

      <<"La persona es menor de edad"

    Fin-si

Fin

**f) Si el ingreso es ‘F’, muestre el mensaje “Es una mujer”; en caso contrario, “Es un hombre”.**

Inicio

    Si(ingreso=="F") entonces

      <<"Es una mujer"

    Sino

      <<"Es un hombre"

    Fin-si

Fin

**g) Si la diferencia entre voltios1 y voltios2 es menor que 0.001, fije la variable aprox en 0, de lo contrario calcule aprox como la cantidad (voltios1 − voltios2)/2.0.**

Inicio

    Si(voltios1-voltios2<0.001) entonces

      aprox=0

     Sino

       aprox=(voltios1-voltios2)/2.0

     Fin-si

Fin

**h) Si la frecuencia es superior a 60, despliegue el mensaje “La frecuencia es demasiado alta”.**

Inicio

      Si(frecuencia>60) entonces

        <<"La frecuencia es demasiado alta"

      Fin-si

Fin

**i ) Si la diferencia entre temp1 y temp2 excede 2.4, calcule error como (temp1 − temp2) ∗ 0.01.**

Inicio

      Si(temp1-temp2>2.4) entonces

         error=(temp1-temp2)*0.01

      Fin-si

Fin

**j ) Si la diferencia entre teorico y experimental excede en 5, calcule error como (teorico − experimental) ∗ 100/teorico.**

Inicio


    Si(teorico-experimental>5) entonces

      error=(teorio-experimental)*100/teorico

    Fin-si

Fin

**k) Si x es mayor que y y z es menor que 20, lea un valor para p.**

Inicio

    Si((x>y)&&(Z<20) entonces
 
      >>"Ingrese el valor de p"

      <<p

    Fin-si

Fin

**l) Si la distancia es mayor que 20 y es menor que 35, lea un valor para tiempo.**

Inicio

  Si((distancia>20)&&(distancia<35)) entonces

   >>"Ingrese valor para tiempo"

   <<tiempo

  Fin-si

Fin

## 2. Haga un algoritmo que dada una fecha entre 01/01/1990 al 31/12/2010, determine si es correcta o incorrecta. Tenga en cuenta los años bisiestos.

Entrada: El día, mes y año de una fecha.

Salida: Debería decir si la fecha ingresada es válida o no.

**Inicio**

  //Declaración de variables

   dia(i(0-n)), mes(i(0-n)), año(i(0-n))

  //Inicialización de variables
 
   dia<-0, mes<-0, anio<-0

  //Entrada de datos

   <<"Ingrese el dia"
   >>dia

   <<"Ingrese el numero del mes"
   >>mes

   <<"Ingrese el año"
   >>anio
 
  //Proceso
 
   Si(anio>= 1990 && año <=2010) entonces

     Si( mes>0 && mes <=12) entonces

       Si( mes ==1 || mes ==3 || mes == 5 || mes == 7|| mes==8 || mes==10 || mes==12) entonces

         Si( día>0 && dia <= 31) entonces
 
           << "Fecha correcta"

         Sino

           <<"Fecha incorrecta"

         Fin-si

       Fin-si
      
       Si( mes==4 || mes==6 || mes==9 || mes==11) entonces

         Si (dia>0 && dia <=30) entonces

           <<"Fecha correcta"

         Sino

           <<"Fecha incorrecta"

       Fin-si

       Si(anio % 4==0 && anio % 100 !=0) entonces

         Si(dia>0 && <=29) entonces

           <<"fecha correcta

         Sino

           <<"fecha incorrecta"

       Sino 

         Si(dia>0 && dia <=28) entonces

           <<"fecha correcta"

         Sino 

           <<"fecha incorrecta"

         Fin-si

       Fin-si   
       
     Fin-si

   Fin-si 

**Fin**             

## 3. Haga un algoritmo que dado dos números determine si uno es divisor del otro.

Entrada: Dos números enteros.

Salida: Si el número menor es o no divisor del otro.

**Inicio** 

 //Declaración de variables

   num1(i(0-n)), num2(i(0-n))

 //Inicialización de variables

   num1<-0, num2<-0

 //Entrada de datos

   <<"Ingrese el valor del número 1"

   >>num1

   <<"Ingrese el valor del número2"

   >>num2

 //Proceso

   Si(num2<num1) entonces
   
      Si(num1%num2==0) entonces

       <<"el número menor es divisor del otro"

      Sino

       <<"el numero menor no es divisor del otro"

      Fin-si

   Sino

       Si(num2%num1==0) entonces

       <<"el número menor es divisor del otro"

      Sino

       <<"el numero menor no es divisor del otro"

      Fin-si

   Fin-si

**Fin**   

## 4. Escriba un algoritmo para calcular el valor de la presión en libras por pulgada cuadrada (psi) de una onda descrita como sigue:

Para tiempo, t, igual a o menor que 35 segundos, la presión es 0.46t psi, y para tiempo mayor que 35 segundos la presión es 0.19t + 9.45 psi.

El programa deberá pedir el tiempo como entrada y deberá desplegar la presión como salida.

Entrada: El tiempo

Salida: Presión en psi.

**Inicio** 

 //Declaración de variables

   t(i(0-n)), presion(d(0-n)),

 //Inicialización de variables

   t<-0, presion<-0

 //Entrada de datos

   <<"Ingrese el valor tiempo"

   >>t

 //Proceso

   Si(t<=35)entonces

     presion<-0.46t psi

   Sino

     presion<-0.19t + 9.45 psi.

   Fin-si

**Fin**

## 5. Construya un algoritmo que reciba como datos de entrada tres números enteros, y regrese como dato de salida un mensaje que diga si esos tres números enteros pueden ser las medidas de los lados de un triángulo rectángulo.

Entrada: Tres números enteros.

Ej: 4, 4, 4.

Salida: No pueden ser los lados de un triángulo rectángulo.

**Inicio** 

 //Declaración de variables

   num1(i(0-n)), num2(i(0-n)), num3(i(0-n))

 //Inicialización de variables

   num1<-0, num2<-0, num<-0

 //Entrada de datos

   <<"Ingrese el valor del número 1"

   >>num1

   <<"Ingrese el valor del número2"

   >>num2

   <<"Ingrese el valor del número3"

   >>num3

 //Proceso

   Si(((num1)ˆ2+(num2)ˆ2)==(num3)ˆ2) entonces

    <<"Las medidas son de un triangulo de rectangulo"

   Sino Si(((num1)ˆ2+(num3)ˆ2)==(num2)ˆ2)entonces

    <<"Las medidas son de un triangulo de rectangulo"

   Sino Si (num3)ˆ2+(num2)ˆ2)==(num1)ˆ2)entonces

    <<"Las medidas son de un triangulo de rectangulo"
   Sino

    <<"Las medidas no son de un triangulo rectangulo"

   Fin-si

**Fin**
     

## 7. Escriba un algoritmo que le pida al usuario que introduzca dos números. Si el primer número introducido es mayor que el segundo, el programa deberá imprimir el mensaje “El primer número es mayor”; de lo contrario deberá imprimir el mensaje “El primer número es menor”. Pruebe su algoritmo introduciendo los números 5 y 8 y luego usando los números 11 y 2. ¿Qué piensa que desplegara su algoritmo si los dos números introducidos son iguales? Pruebe este caso.

**Inicio** 

 //Declaración de variables

   num1(i(0-n)), num2(i(0-n))

 //Inicialización de variables

   num1<-0, num2<-0

 //Entrada de datos

   <<"Ingrese el valor del número 1"

   >>num1

   <<"Ingrese el valor del número2"

   >>num2


 //Proceso

   Si(num1>num2) entonces

     <<"El primer numero es mayor"

   Sino

     <<"El primer numero es menor"

   Fin-si

**Fin**

## 8. La tolerancia de componentes críticos en un sistema se determina por la aplicación de acuerdo con la siguiente tabla:

Estado de la especificación Tolerancia

Exploración espacial      Menor que 0.1%

Grado militar                  Mayor que o igual a 0.1% y menor que 1%

Grado comercial            Mayor que o igual a 1% y menor que 10%

Grado de juguete          Mayor que o igual a 10%

Usando esta información  escriba un algoritmo que acepte la lectura de tolerancia de un componente y determine la especificación que debería asignarse al componente.

Entrada: 0.02

Salida: Exploración espacial
**Inicio** 

 //Declaración de variables

   toleracia(d(0-n))

 //Inicialización de variables

   tolerancia<-0

 //Entrada de datos

   <<"Ingrese el grado de tolerancia"

   >>tolerancia

 //Proceso
  
   Si(tolerancia<0.1) entonces

     <<"Exploracion espacial"

   Sino Si(tolerancia>=0.1 && tolerancia<1) entonces

     <<"Grado militar"

   Sino Si(toleracia>=1 && toleracia<10) entonces

     <<"Grado comercial"

   Sino Si(tolerancia>=10) entonces

     <<"Grado de juguete"

   Fin-Si

**Fin**

## 10. Escriba un programa que lea tres enteros y emita un mensaje que indique si están o no en orden numérico.

Entrada: 3

Entrada: 2

Entrada: 5

Salida: Los números no están orden.

Entrada: 3

Entrada: 4

Entrada: 5

Salida: Los números si están orden
**Inicio** 

 //Declaración de variables

   num1(i(0-n)), num2(i(0-n)), num3(i(0-n))

 //Inicialización de variables

   num1<-0, num2<-0, num<-0

 //Entrada de datos

   <<"Ingrese el valor del número 1"

   >>num1

   <<"Ingrese el valor del número2"

   >>num2

   <<"Ingrese el valor del número3"

   >>num3

 //Proceso

   Si(num1<num2)entonces

    Si(num2<num3) entonces 

      <<"Estan en orden"

    Sino

      <<"No estan orden"

    Fin-Si

   Sino

      <<"No estan en orden"

   Fin-si

**Fin**
     
          
## 11. Escriba una sentencia Si-Sino que clasifique un entero en una de las siguientes categorías y escriba un mensaje adecuado:

x <0     0≤ x ≤ 100     x > 100

Entrada: 5

Salida: El número es menor o igual que 100 y mayor o igual que 0.

 //Declaración de variables

   x(i(0-n))

 //Inicialización de variables

   x<-0

 //Entrada de datos

   <<"Ingrese el valor del x"

   >>x

 //Proceso
  
   Si(x<0)entonces

    <<"El número es menor que 0"

   Sino Si(0<=x<=100)entonces

    <<"El número es mayor igual que 0 y menor igual a 100"

   Sino Si(x>100)entonces

    <<"El número es mayor a 100"
   
   Fin-si

**Fin**

## 14. Escriba un algoritmo que clasifique un entero leído del teclado de acuerdo a los siguientes puntos:

a) Si es 30 o mayor, o negativo, visualice un mensaje en ese sentido;

b) si es un número primo, potencia de 2 o un número compuesto, visualice
el mensaje correspondiente;

c) si es 0 o 1, muestre “cero” o “unidad”, según corresponda.

Entrada: 12

Salida: El número corresponde a la categoría B.

  //Declaración de variables
   x(d(0-n))
  //Inicialización de variables
   x<-0
  //Entrada de datos
  <<"Ingresa el número"
  >>x
  //Proceso
    Si( x>30 | x<0) entonces
      >>"El número corresponde a la categoría A"
    Sino
      Si(

## 17. El costo de inscripción en un concurso de Algoritmia es de 100 000 pesos por inscripción de la universidad más 5 000 pesos por cada alumno participante. Si la universidad se inscribe con al menos 250 participantes, no se cobran los 100 000 pesos de inscripción del colegio. Haga un algoritmo que reciba como entrada el número de estudiantes que un colegio va a inscribir en un evento de olimpiadas y que calcule el monto del pago por la inscripción.

Entrada: 50

Salida: 350000

Entrada: 252

Salida: 1260000
**Inicio**

 //Declaración de variables

   x(i(0-n)) valor(i(0-n)

 //Inicialización de variables

   x<-0, 

 //Entrada de datos

   <<"Ingrese el valor del x"

   >>x

   Si(x>=250)entonces 

     valor=5000*x

   Sino

     valor=100000+(5000*x)

   Fin-si

**Fin**
    
## 18. Haga un programa que reciba como entrada tres números y diga si hay alguno que sea múltiplo de los otros dos; en caso afirmativo debe decir cuál es.

Entrada: 5, 3, 2

Salida: No

Entrada: 5, 20, 4

Salida: Si, 20
**Inicio** 

 //Declaración de variables

   a(i(0-n)), b(i(0-n)), c(i(0-n))

 //Inicialización de variables

   a<-0, b<-0, c<-0

 //Entrada de datos

   <<"Ingrese el valor del número 1"

   >>a

   <<"Ingrese el valor del número2"

   >>b

   <<"Ingrese el valor del número3"

   >>c

 //Proceso
   Si (a%b==0)entonces
     Si (b%c==0)entonces
       Si (a%c==0)entonces
         >>Si, +


