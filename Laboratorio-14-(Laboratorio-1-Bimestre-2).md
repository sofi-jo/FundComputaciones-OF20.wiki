# **3.10.2 Ciclos**
## 22. Describa la salida de los siguientes ciclos:
### b) Proc 

    Entero: i, j, k
    Para(i = 3, 1,−1)Haga 
     Para(j = 1, i, 1)Haga 
      Para(k = i, j,−1)Haga
      Escriba i,j,k
      Fin Para
     Fin Para
    Fin Para
   Fin proc

![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/lab%201%20bm%202/prueba%20de%20escrit%201.PNG)

## 23. Escriba instrucciones Para individuales para los siguientes casos:

### a) Al usar un contador _i_ que tiene valor inicial de 1, un valor final de 20 y un incremento de 1.
 
   Para( i<-1, i<=20, i++)

### b) Al usar un contador _icuenta_ que tiene un valor inicial de 1, un valor final 20 y un incremento de 2.

   Para( icuenta<-1, i<=20, i<-i+2)

### c) Al usar un contador _j_ que tiene un valor inicial de 1, un valor final de 100 y un incremento de 5.

   Para( j<-1, i<=100, i<-i+5)

### d) Al usar un contador _icuenta_ que tiene valor inicial de 20, un valor final de 1 y un incremento de -1.

   Para( icuenta<-20, i<=1, i<-i-1)

### e) Al usar un contador _icuenta_ que tiene valor inicial de 20, un valor final de 1 y un incremento de -2.

   Para( icuenta<-20, i<=1, i<-i-2)

### f) Al usar un contador _cuenta_ que tiene valor inicial de 1.0, un valor final de 16.2 y un incremento de 0.2.

   Para( cuenta<-1.0, i<=16.2, i<-0.2)

### g) Al usar un contador _xcnt_ que tiene valor inicial de 20.0, un valor final de 10.0 y un incremento de -

   Para( xcnt<-20.0, i<=10.0, i<-i-)

## 25. Determine el valor de la variable total después que se ejecuta cada uno de los siguientes ciclos

a) Proc 

     Entero: total, i
     total ← 0
        Para(i = 1, 10, 1)Haga 
          total ← total + 1
        Fin Para
   Fin proc

![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/lab%201%20bm%202/variable%20tot%20a.PNG)

b) Proc 

    Entero: total, cuenta
     total ← 1
      Para(cuenta = 1, 10, 1)Haga 
        total ← total ∗ 2
      Fin Para
   Fin proc

![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/lab%201%20bm%202/variable%20tot%20b.PNG)

c) Proc 

      Entero: total, i
      total ← 0
        Para(i = 10, 15, 1)Haga 
          total ← total + i
        Fin Para
     Fin proc

![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/lab%201%20bm%202/variable%20tot%20c.PNG)

d) Proc 

      Entero: total, i
      total ← 50
        Para(i = 1, 10, 1)Haga 
           total ← total − 1
        Fin Para
    Fin proc

![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/lab%201%20bm%202/variable%20tot%20d.PNG)

e) Proc 

      Entero: total, icnt
      total ← 1
        Para(icnt = 1, 8, 1)Haga 
          total ← total ∗ icnt
        Fin Para
     Fin proc

![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/lab%201%20bm%202/variable%20tot%20e.PNG)

f ) Proc 

       Entero: total, j
       total ← 1.0
         Para(j = 1, 5, 1)Haga 
          total ← total/2.0
         Fin Para
     Fin proc

![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/lab%201%20bm%202/variable%20tot%20f.PNG)

## 27. Escriba un algoritmo que calcule y visualice el más grande, el más pequeño y la media de N números. El valor de N se solicitaría al principio del algoritmo y los números serán introducidos por el usuario.

Entrada: 1 2 3 2 3 5

Salida: Media: 2.66, Mayor: 5, Menor: 1

Entrada: 1 2 3 2 3 5

Salida: Media: 2.66, Mayor: 5, Menor: 1

INICIO

//Declaración de Variables//

lim,num,m,me ,i(0-n)

suma,prom,d(0-n)

 //Inicialización de Variables

   lim<-0;num<-0;m<-999999999;me<-(-999999999);suma<-0;prom<-0

 //Entrada de datos

   <<"Ingrese la cantidad de numeros:"

   <<lim

 //Proceso de datos

    Para(int i=0;i<lim;i++)Haga

      <<"Ingrese el numero " + (i+1) + ":"

     >>num

     suma=suma+num

 Si(num<ma)entonces


     ma=num


 Fin_Si


     Si(num>me)entonces


     me=num


     Fin_si
   Fin_Para

   prom= suma

 //Salida

    <<"Media = " + pro

   <<"Numero mayor =" + m

   <<"Numero menor =" + me

FIN

## 29. Calcule el factorial de un número leído utilizando las sentencias Mientras que y Para.

Entrada: 5

Salida: 120

INICIO

 //Declaración de Variables

   n,fac,c,d(0-n)

 //Inicializacion de Variables//

   n<- 0;fact<-1,cont<-1

 //Entrada de datos//

  <<"Ingrese el numero: "

    n

 //Proceso de datos//

   Mientras (cont<=n) Hacer

    fac<-fac*cont

    cont<-cont+1

   Fin_Mientras

 //Salida de Datos//

   <<"EL factorial es : " + fac

FIN

## 36. Construya un algoritmo que reciba como datos de entrada n números enteros y regrese como dato de salida el mayor de estos números.

Entrada: 4 6 2 7 3

Salida: El número mayor es: 7

INICIO

 //Declaración de Variables//

   cant,num,mayor, i(0-n)

 //Inicializacion de Variables//

   cant<-0;num<-0;mayor<-(-99999999)

 //Entrada de Datos//

   <<"Ingrese la cantidad de numeros:"

   <<cant

 //Proceso de Datos//

   Para(i=0;i<cant;i++)Haga

     <<"Ingrese el numero + (i+1) + ":"

     >>num

       si(num>ma)entonces


         ma=num


       Fin_si
   Fin_Para

 //Salida de Datos//

   <<"El numero mayor es : " + ma

FIN