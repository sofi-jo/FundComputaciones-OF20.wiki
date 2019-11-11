
# 21. Realice la representación del siguiente dominio
Representar una clave de 13 dígitos, 5 son letra, y 8 número a excepción de los números 3,5 y 7

clave[x(13)[(5)[x(A-Z),(a-z)]],[(8)[i(0-n)!(3,5,7)]]]

# 22. Resuelva siguientes expresiones paso a paso por orden de precedencia 

{–[(10/2)v(20*30(5+15-2)>2*4)]^[3^2>4^3]}

{–[5v10800>8]^[9>64]}

{5^10800<8^9>64}

{V^F^F}

F

# 23. Identifique las variables del siguiente enunciado y desarrollar, algoritmos orientado a datos, miniespecificacion y prueba de escritorio del siguiente ejercicio.

## Una librería vende libros bajo las siguientes condiciones: si el cliente es tipo 1(docente) se le descuenta el 30%, si el cliente es tipo 2 (estudiante) se le descuenta el 20% y si el cliente es de tipo 3 se le descuenta el 10%. Cuando el cliente realiza la compra, se deben ingresar: el nombre del cliente, tipo de cliente(1,2,3), la cantidad de libros y el costo del libro. Si la cantidad de libros solicitada es mayor de 5 de hace un descuento adicional de 4%, en caso de ser mayor de 10 unidades se hace un descuento adicional de 8%. Al final del proceso se debe presentar nombre del cliente, total a pagar, descuento y neto a pagar 

![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/tabla1.PNG)

**Inicio**
  //Declaración de Variables

    reb1,reb2,reb3,costoLib,totalSinR,total,subtotal,d(0-n)
 
    cantLib,i(o-n) tipo,(1,2,3) nomb,x(30)

  //Inicializacion de Variables

     reb1 <- 0, reb2 <- 0, reb3 <- 0, costoLib <- 0, totalSinR <- 0,

     total <- 0, subtotal <- 0, cantLib <- 0, tipo <- 0 

  //Entrada de Datos

    <<"Ingrese su nombre"
    >>nomb
    <<"Ingrese el tipo de cliente" 
    >>tipo
    <<"Ingrese la cantidad de libros"
    >>cantLib



# 24. Analice,desarrolle la miniespecificación y realice una prueba de escritorio para el siguiente ejercicio 

## El director de una escuela está organizando un viaje de estudios, y requiere determinar cuánto debe cobrar a cada alumno y cuánto debe pagar a la compañía de viajes por el servicio. La forma de cobrar es la siguiente si son 100 alumnos o más, el costo por cada alumno es de $65; de 50 a 99 alumnos, el costo es de $70, de 30 a 49, de $95, y si son menos de 30, el costo de la renta del autobús es de $4000, sin importar el número de alumnos 

Salida: Presentar el pago a la compañía de autobuses y lo que debe pagar cada alumno por el viaje 


Inicio 

 //Declaración de variables

   X(i(0-n))
 
 //Inicialización de variables
   
   X<-0 

 //Entrada de datos 
  
   <<“Escribir la cantidad de estudiantes que realizarán el viaje”

   >>X

 //Proceso 

   Si(x>=100) entonces

     <<“Cada estudiante deberá pagar $65"

   Sino

     Si(x>=50 && x<100) entonces

     <<“Cada estudiante deberá pagar $70"

     Sino 

       Si(x>=30 && x<50) entonces
     <<“Cada estudiante deberá pagar $95"

       Sino 

          Si(x<30 ) entonces

     <<“El costó de la renta del autobús es de $4000 sin importar el número de alumnos"
          FinSi

       FinSi

     FinSi

   Fin Si 

<table class="egt">

 <tr>

   <td>x</td>

   <td>Pantalla</td>


 </tr>

 <tr>

   <td>0</td>

   <td></td>

 </tr>

 <tr>

   <td>57</td>

   <td>“Cada estudiante deberá pagar $70"</td>


 </tr>

</table>


 
Fin 
# 25.Analice,desarrolle la miniespecificación y realice una prueba de escritorio para el siguiente ejercicio 

Dado un número que se ingresa por teclado se debe verificar si el número es: (a) par o impar, (b) positivo o negativo 

Datos de entrada: -5
Salida: El número -5 es impar 
            El número -5 es negativo 

Inicio 

 //Declaración de variables

   num(i(0-n))
 
 //Inicialización de variables
   
   num<-0 

 //Entrada de datos

   <<“Escribir el número”

   >>num

 //Proceso 

   Si(num%2==0) entonces

     <<“El número”, +num, “es par”


   Sino
   
     <<“El número”, +num, “es impar”

    FinSi 


    Si(num>0) entonces

     <<“El número”, +num, “es positivo”


   Sino
   
     <<“El número”, +num, “es negativo ”

    FinSi 

Fin 


<table class="egt">

 <tr>

   <td>num</td>

   <td>Pantalla</td>


 </tr>

 <tr>

   <td>0</td>

   <td></td>

 </tr>

 <tr>

   <td>-5</td>

   <td>“El numero -5 es impar"

   "El número -5 es negativo "</td>


 </tr>

</table>

