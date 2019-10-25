# Desarrollar el algoritmo en lenguaje natural, el algoritmo orientado a datos y Miniespecificación 
## Obtención de promedios 
### Algorítmo en lenguaje natural

**Inicio**

1.Ingresar la nota 1 

2.Ingresar la nota 2 

3.Ingresar la nota 3
 
4.Sumar la nota 1, nota 2 y nota 3 

5.Dividir la suma de las notas para 3 

6.Presentar el promedio
 
**Fin**
## Algorítmo orientado a datos
<table class="egt">

  <tr>
    <th scope="row">Nombre </th>
    <th>Descripción</th>
    <th>Tipo de dato</th>
    <th>Tipo de Variable</th>
    <th>Expresiones</th>
  </tr>
  <tr>
    <th>nota1</th>
    <td>Valor de la nota 1</td>
    <td>d(0-n)</td>
    <td>Entrada</td>
    <td></td>
  </tr>
  <tr>
    <th>nota2</th>
    <td>Valor de la nota 2</td>
    <td>d(0-n)</td>
    <td>Entrada</td>
    <td></td>
  </tr>
  <tr>
    <th>nota3</th>
    <td>Valor de la nota 3</td>
    <td>d(0-n)</td>
    <td>Entrada</td>
    <td></td>
  </tr>
  <tr>
    <th>subtotal</th>
    <td>Suma de las tres notas</td>
    <td>d(0-n)</td>
    <td>Proceso</td>
    <td>( nota1+ nota2+ nota3) -> subtotal</td>

  </tr>
  <tr>
    <th>total</th>
    <td>Dividir el subtotal para 3</td>
    <td>d(0-n)l</td>
    <td>Proceso</td>
    <td>(subtotal/3)-> total</td>
  </tr>
  <tr>
    <th>Promedio</th>
    <td>Presentar resultado total</td>
    <td>d(0-n)</td>
    <td>Salida</td>
    <td></td>

</table>

### Miniespecificación
**Inicio**

  //Declaración de variables

   nota1[d(0-n)], nota2[d(0-n)], nota3[d(0-n)], Subtotal[d(0-n)], total[d(0-n)]

  //Inicialización de variables

   nota1->0, nota2 ->0, nota3 ->0, subtotal ->0, total ->0

  //Entrada de Datos

  <<"Ingresar el valor de la nota1"
  >>nota1

  <<"Ingresar el valor de la nota2"
  >>nota2

  <<"Ingresar el valor de la nota3"
  >>nota3

  Subtotal- nota1+ nota2+ nota3
  Total- subtotal/3

  <<""El promedio de las notas:"",
     +total

   **Fin**

## Conversión de litros a galones 
### Algorítmo en lenguaje natural

**Inicio**

1.Ingresar la cantidad de litros

2.Ingresar el nombre del liquido

3.Calcular la cantidad de galones dividiento los litros para 0,26
 
4.Presentar Resultado

**Fin**

## Algorítmo orientado a datos

<table class="egt">

  <tr>
    <th scope="row">Nombre </th>
    <th>Descripción</th>
    <th>Tipo de dato</th>
    <th>Tipo de Variable</th>
    <th>Expresiones</th>
  </tr>
  <tr>
    <th>litros</th>
    <td>cantidad de litros</td>
    <td>d(0-n)</td>
    <td>Entrada</td>
    <td></td>
  </tr>
  <tr>
    <th>liquido</th>
    <td>nombre del líquido</td>
    <td>x(20)</td>
    <td>Entrada</td>
    <td></td>
  </tr>
  <tr>
    <th>Subtotal</th>
    <td>Dividir la cantidad de galones para 0,26</td>
    <td>c(0,26)</td>
    <td>Proceso</td>
    <td>Subtotal -> (litros/0,26)</td>
  </tr>
  <tr>
    <th>Total</th>
    <td>Presentar el valor total</td>
    <td>d(0-n)</td>
    <td>Proceso</td>
    <td> Total -> subtotal</td>

  </tr>
  <tr>
    <th>Galones</th>
    <td>Presentar resultado</td>
    <td>d(0-n)l</td>
    <td>Salida</td>
    <td>Galones-> total</td>
  </tr>
  <tr>
  

</table>

### Miniespecificación
**Inicio**
  //Declaración de variables
   litros[d(0-n)], nombreLiquido[x(20)], Subtotal[d(0-n)], total[d(0-n)], galones [d(0-n)]

  //Inicialización de variables
   litros->0, nota2 ->0, nota3 ->0, subtotal ->0, total ->0

  //Entrada de Datos
  <<"Ingresar el valor de la nota1"
  >>nota1

  <<"Ingresar el valor de la nota2"
  >>nota2

  <<"Ingresar el valor de la nota3"
  >>nota3

  Subtotal- nota1+ nota2+ nota3
  Total- subtotal/3

  <<""El promedio de las notas:"",
     +total

   **Fin**

