# Ejercicio 1:

Se desea realizar una miniespecificación que escriba los nombres de los días de la semana en función del valor de una variable DIA introducida por teclado. 

INICIO

  //Declaración de variables

     dia(i(0-n))

    //Inicialización de variables

     dia<-0

    // Entrada de datos

     <<”Ingrese el número de día”
     << “1. Lunes”
     << “2. Martes”
     << “3. Miércoles”
     << “4. Jueves”
     << “5. Viernes”
     << “6. Sábado”
     << “7. Domingo”
     << “Escribe el número del día de la semana”
     >>dia

    //Proceso
      Dependiendo de (dia) haga
       Opción 1:
       << “Lunes”
       Opción 2:
       << “Martes”

       Opción 3:
       << “Miércoles”

       Opción 4:
       << “Jueves”

       Opción 5:
       << “Viernes”

       Opción 6:
       << “Sábado”

       Opción 7:
       << “Domingo”
                     
      Fin_Dependiendo_De

      <<"El día es", +dia

FIN



 

## Ejercicio 2:

Realice una miniespecificación que permitan determinar qué paquete se puede comprar una persona con el dinero que recibirá en diciembre, considerando lo siguiente:

Paquete A. Si recibe $50,000 o más se comprará una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones.

Paquete B. Si recibe menos de $50,000 pero más (o igual) de $20,000, se comprará una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones.

Paquete C. Si recibe menos de $20,000 pero más (o igual) de $10,000, se comprará dos pares de zapatos, tres camisas y tres pantalones.

Paquete D. Si recibe menos de $10,000, se tendrá que conformar con un par de zapatos, dos camisas y dos pantalones.

INICIO

  //Declaración de variables

     opc(i(0-n)) x(i(0-n))

    //Inicialización de variables

     opc<-0, x<-0

    // Entrada de datos
     <<"Ingrese el paquete que recibirá"
     <<1. Paquete A: se comprará una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones.
     <<2. Paquete B: se comprará una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones.
     <<3. Paquete C: se comprará dos pares de zapatos, tres camisas y tres pantalones.
     <<4. Paquete D: se tendrá que conformar con un par de zapatos, dos camisas y dos pantalones.

     << "Ingrese el monto que recibirá en el mes de diciembre"
     >>x      


    //Proceso
      Dependiendo de (opc) haga

       Opción 1:

         Si( x>= 50 000) entonces
          << "Paquete A: se comprará una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones."
         FinSi
                                
       Opción 2:

         Si( x<50 000 && x>= 20 000) entonces
          << "Paquete B: se comprará una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones."
         FinSi   

       Opción 3:
       
          Si(x<20 000 && x>= 10000 ) entonces
           << "Paquete C: se comprará dos pares de zapatos, tres camisas y tres pantalones."
          FinSi   
                       
       Opción 4:

          Si(  x < 10 000 ) entonces
           << "Paquete D: se tendrá que conformar con un par de zapatos, dos camisas y dos pantalones."       
          FinSi   
                    
 
      Fin_Dependiendo_De

      <<"El paquete a recibir es: ", +opc

FIN