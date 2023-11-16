# Descripcion
El metodo simpson es un metodo que consiste en la aproximacion del calculo del area plana bajo una curva utilizando
trapecios curvilıneos a partir una interpolacion con una funcion cuadratica

## Formula General

![image](https://github.com/JuanD425567/Proyecto-de-Investigacion/assets/115765197/80351f41-2d4e-4960-8644-d6c026971e9f)

## Ejemplo
Un ejemplo de su uso: 

![Screenshot 2023-11-14 160739](https://github.com/JuanD425567/Proyecto-de-Investigacion/assets/115765197/e61ffa37-556d-453f-a997-9e483b1d2832)

***
# Solucion

## Funcion de aproximacion

```scala
 def integral(a: Double, b: Double, f: Double => Double): Double  = 
    val h = (b - a)
    val x_media = (a + b) / 2
    val resultado = (h) * (f(a) + 4 * f(x_media) + f(b))/6
    resultado

``` 


Aqui se define la funcion con el nombre **"integral"** y le decimos que va a recibir 
un double con el nombre "a", un segundo double con el nombre **"b"**, y una funcion con nombre **"f"** que recibe un parametro 
double para retornar igualmente un double
Dentro de la funcion "integral" declaramos 3 variables
1. **"h"**, esta se encarga de restar b-a
2. **"x_media"** esta hace el calculo de (a+b)/2
Estos valores se calculan para simplificar el calculo de la variable **"resultado"**.
3. **"resultado"**, esta variable se encarga de hacer el calculo de la aproximacion del valor de la integral 
 ![image](https://github.com/JuanD425567/Proyecto-de-Investigacion/assets/115765197/80351f41-2d4e-4960-8644-d6c026971e9f)
Despues de todo este proceso la funcion "integral" retorna un Double


## Calculo de error
```scala
    def calculo_error(a: Double, b: Double): Double =
    val margen = b - a
    margen
``` 



Aqui se define la funcion de nombre **"calculo_error"**, la cual recibe 2 parametros de tipo Double,** "a"** y **"b"**
retornando un Double

-Dentro de la funcion se declara la variable **"margen"** que se encarga de restar el parametro **"a"** y **"b"**
**"a-b"**
 Devolviendo **"margen"**

-Usamos "math.abs" para calcular el valor absoluto que existe en el resultado de la resta, ya que el valor absoluto nunca va ser negativo y por lo tanto
el margen de error no va ser negativo.

-El proposito de esta funcion definida es el calcular el margen de error que existe entre la aproximacion
y el valor real

## Lanzamiento de Codigo


    
![Screenshot 2023-11-14 202451](https://github.com/JuanD425567/Proyecto-de-Investigacion/assets/115765197/c1082299-5308-46f8-9265-391a6ae25258)

```scala
    def f(x: Double): Double = -x*x+8*x-12
    val resultadoIntegral1 = integral(3, 5, f)
    val error1 = calculo_error(7.33, resultadoIntegral1)
``` 

 
  




-En este apartado la intencion es llamar y enviar valores a la funcion de aproximacion y al calculo de error
cada llamado pasa por su formula propia para obtener el valor de **"f"**
la plantilla de la que se parte es la siguiente

1.Funcion propia: El calculo propio de cada valor para obtener f
	  Para la estructura de esta funcion, primero se define la funcion **"f"**, donde se especifica
	  que va a recibir un parametro de nombre **"x"** de tipo Double, dentro de la funcion hace el calculo
	  correspondiente a cada integral.

2.Llamado de la integral: Aqui se define una variable **"resultadoIntegral"** donde guardamos 
el valor que nos retorna **"integral"**, aqui enviamos los parametros que tiene como requisito dicha
funcion.

3.Calculo error se encarga de enviar el valor obtenido de la integral, con el valor obtenido de la aproximacion
a la funcion definida **"calculo_error"**, la cual retorna el valor que existe de error entre la aproximacion
y el resultado obtenido





