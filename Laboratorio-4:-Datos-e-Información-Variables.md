### Universidad Tecnica Particular de Loja
## Tarea 4 Variables
### Identificación de Variables
![](https://github.com/sofi-jo/FundComputaciones-OF20/blob/master/tarea%204.PNG)
# Identificación de variables:      
## Ejercicio 1: Se requiere crear una cuenta de correo electrónico.
<table class="egt">

  <tr>
    <th scope="row">Nombre de la Variable</th>
    <th>Descripción</th>
    <th>Tipo de dato</th>
    <th>Tipo de Variable</th>
    <th>Dominio</th>
  </tr>
  <tr>
    <th>Ingresar al Url</th>
    <td>Ingresar a la página donde vamos a crear a la cuenta de correo eléctronico e ingresar en registrarse</td>
    <td>Cadena</td>
    <td>Entrada</td>
    <td>x(40)</td>
  </tr>
  <tr>
    <th>Ingresar datos</th>
    <td>Ingresar datos personales como: Nombre, Apellido, etc</td>
    <td>Cadena</td>
    <td>Entrada</td>
    <td>x(50)[{A-Z}; {a-z}; B{}]</td>
  </tr>
  <tr>
    <th>Ingresar fecha de nacimiento</th>
    <td>Ingresar día, mes y año de nacimiento</td>
    <td>Cadena</td>
    <td>Entrada</td>
    <td>x[1(1-31)-1(1-12)-4(0-9)]</td>
  </tr>
  <tr>
    <th>Ingresar un nombre</th>
    <td>Ingresar el nombre de nuestro usuario</td>
    <td>Cadena</td>
    <td>Entrada</td>
    <td>x(15)[{a-z};{0-9}]</td>

  </tr>
  <tr>
    <th>Ingresar contraseña</th>
    <td>Ingresar lla contraseña para nuestra cuenta</td>
    <td>Cadena</td>
    <td>Entrada</td>
    <td>x(15)[{a-z};{0-9}]</td>
</table>

## Ejercicio 2: Se requiere resolver una regla de tres simple.

<table class="egt">

  <tr>
    <th scope="row">Nombre de la Variable</th>
    <th>Descripción</th>
    <th>Tipo de dato</th>
    <th>Tipo de Variable</th>
    <th>Expresiones</th>
  </tr>
  <tr>
    <th>A</th>
    <td>Valor de la variable 1</td>
    <td>Decimal</td>
    <td>Entrada</td>
    <td>d(0-n)</td>
  </tr>
  <tr>
    <th>B</th>
    <td>Valor de la variable 2</td>
    <td>Decimal</td>
    <td>Entrada</td>
    <td>d(0-n)</td>
  </tr>
  <tr>
    <th>C</th>
    <td>Valor de la variable 3</td>
    <td>Decimal</td>
    <td>Entrada</td>
    <td>d(0-n)</td>
  </tr>
  <tr>
    <th>Establecer proporcionalidad</th>
    <td>Establecer la proporcionalidad entre A y B</td>
    <td></td>
    <td></td>
    <td>A -> B</td>

  </tr>
  <tr>
    <th>Se calcula D</th>
    <td>Encontrar el valor de D multiplicando (B) por (C) dividiéndolo para (A) </td>
    <td>Decimal</td>
    <td>Proceso</td>
    <td>(B*C)/A  ->D</td>
  </tr>
  <tr>
    <th>Presentar Resultado</th>
    <td>Obtener el valor final de D</td>
    <td>Decimal</td>
    <td>Salida</td>
    <td>d(0-n)</td>

</table>