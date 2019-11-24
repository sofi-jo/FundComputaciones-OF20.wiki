# Desarrollar los siguientes ejercicios:

## Desarrollar la miniespecificación y prueba de escritorio de los siguientes ejercicios utilice la estructuras Mientras-que: 

### Diseñe una miniespecificación que dé como salida todos los números pares del 2 al 100. Presentar cada número.

Inicio

  num, lim i(o-n) 

  num<-0, lim<-0

  <<"Ingrese el limite"
  >>lim 

  <<"Ingrese un numero"
  >>num
 
  Mientras(num<lim) hacer

    num<-num +2 

    <<"El numero es", +num

  Fin_Mientras

Fin 



### Diseñe una miniespecificación  que dé como salida número en orden invertido del 25 al 0. Presentar cada número

Inicio
  num, lim i(o-n) 

  num<-0, lim<-0

  <<"Ingrese el limite"
  >>lim 

  <<"Ingrese un numero"
  >>num
 
  Mientras(num<lim) hacer

    num<-num-1

    <<"El numero es", +num

  Fin_Mientras

Fin 

### Diseñe una miniespecificación para Encontrar el número mayor de N números que ingrese el usuario.

Inicio
  num, cont, lim i(o-n) 

  num<-0, lim<-0

  <<"Ingrese el limite"
  >>lim 

  <<"Ingrese un numero"
  >>num
 
  Mientras(cont<lim) hacer
    cont<- cont + 1
    

    

    <<"El numero es", +num

  Fin_Mientras

Fin 
### Diseñe una miniespecificación para resolver lo siguiente: Un vendedor ha realizado N ventas y desea saber cuántas fueron por 10,000 o menos, cuántas fueron por más de 10,000 pero por menos de 20,000, y cuánto fue el monto de las ventas de cada una y el monto global. Realice un algoritmo para determinar los totales.

Inicio
  ventas, lim, cont, vent, ve, mont i(o-n) 

  ventas<-0, lim<-0, cont<-1, vent<-0, ve<-0, mont<-0

  <<"Ingrese el limite"
  >>lim 

   Mientras(cont<lim) hacer
    <<"Ingrese el monto de venta
    >>ventas 
       
    Si (ventas<= 10000) entonces

     vent <- vent + vent 

     <<"El numero de ventas menor a 10000 es: ",+vent

     Sino 
        Si (ventas > 10000)&&(ventas < 20000) entonces
 
         ve <- ve + ve  
       
        <<"El numero de ventas por más de 10,000 pero por menos de 20,000 ",+ve

       Fin_Si

     Fin_Si    
           cont<-cont + 1

      <<"El numero es", +num

   Fin_Mientras
     
     mont <-(vent + ve)

Fin 
### Realice una miniespecificación para leer las calificaciones de N alumnos y de- termine el número de aprobados y reprobados.

## Del Libro de Mancilla, pág. 197, desarrollar los siguientes ejercicios:
## Realizar en PSINT —> Pág. 190, ejercicios: 3.125, 3.126, 3.127