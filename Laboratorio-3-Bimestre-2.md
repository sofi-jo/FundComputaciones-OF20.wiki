# Pag 270

## 11. Escriba un algoritmo que calcule la suma de los elementos de la diagonal principal de una matriz n × n.

Entrada:

1 2 3 4

5 1 6 7

8 9 1 1

2 3 4 1

Salida: La suma de los elementos de la diagonal principal es 4.

Inicio

  i,j,sum,n, i[0-n]
  
  sum<- 0; n<- 4

  M[n,n], i[0-n]

  Para( i<-0 ; i<n ;i++) hacer

   << ”Ingrese los elementos de la fila “, +i

   Para ( j<-0; j<n ; j++) hacer

    << ”Ingrese el elemento para la posición” +i  “j ”, +j

       >>M[i,j]

   Fin_Para 

  Fin_Para

  Para(i<-0; i<n; i++) hacer

   Para(j<-0; j<n; j++) hacer

     Si(i==j)entonces

      sum<-sum+ A[i,j]

     Fin_Si

   Fin_Para
 
  Fin_Para

<<”La suma de los elementos de la de la diagonal principal es: ”,+sum

Fin

## 12. Escriba un algoritmo que permita sumar el número de elementos positivos y negativos de una matriz de m × n.

Entrada:

−1 2 3 4

5 −1 6 7

8 9 −1 1

2 3 4 −1

Salida: La suma de los Números Positivos es 54.

La suma de los Números Negativos es −4.

Inicio

 sumapos, sumaneg , i, j, n, i[0-n]

 sumapos<-0,  sumaneg<-0,  i<-0, j<-0, n<-4

 m[n,n], i[0-n]

 Para(i<-0 ; i<n ; i++)hacer

  <<”Ingrese los elementos de la fila “,+i

  Para(j<-0, j<n;j++)hacer

    <<”Ingrese el elemento para posición” +i  “j ”, +j

      >>m[i,j]

  Fin_Para

 Fin_Para

 Para(i<-0 ; i<n ; i++) hacer

  Para(j<-0; j<n; j++) hacer

    Si(matriz[i,j]>0)entonces

      Sumapos <- sumapos + matriz[i,j]

    Sino

      sumaneg<- sumaneg + matriz[i,j]

    Fin_Si

  Fin_Para

 Fin_Para

 <<”La suma de los números Positivos es: “, +sumpos

 <<”La suma de los números negativos es: “, + sumneg

Fin


## 15. Una matriz m × m es simétrica si sus elementos satisfacen aij = aji. Realice un algoritmo que determine si una matriz es o no simétrica.

Entrada:

1 2 3 4

2 1 2 3

3 2 1 2

4 3 2 1

Salida: La matriz SI es simétrica.

Inicio
 i, j, n, i[0-n]

 n<- 4

 matriz[n,n],i[0-n]

 Para( i<-0 ; i<n ;i++) hacer

  <<”Ingrese los elementos de la fila “,+i

  Para ( j<-0; j<n ; j++) hacer

    <<”Ingrse el elemnto en la posición” +i  “j ”, +j

     >>A[i,j]

   Fin_Para 

  Fin_Para

 Para(i<-0; i<n; i++) hacer

  Para(j<-0;j<n;j++) hacer

    Si(matriz[i,j] == matriz[i,j]) entonces

      mensaje <-"La matriz SI es simétrica" 

    Sino

      mensaje <-"La matriz NO es simétrica"

   Fin_Si 

  Fin_Para

 Fin_Para

Fin
