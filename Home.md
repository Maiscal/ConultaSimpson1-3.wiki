# Consulta Simpson 1/3 wiki!


### ¿Qué es Simpson 1/3?
El método de Simpson 1/3 es una técnica de integración numérica que aproxima el área bajo una curva mediante la subdivisión del intervalo de integración en subintervalos pequeños y la aplicación de reglas de parábolas para cada par de subintervalos consecutivos.



$$\int_{a}^{b} f(x) dx ≅ (b − a) \frac{f(a) + 4f(x̄) + f(b)}{6}$$

Donde: 
x̄ corresponde a 
$x̄ = \frac{a + b}{2}$

Esta fórmula específica utiliza tres puntos para aproximar la integral, con los coeficientes 1, 4, 1, respectivamente, para los valores de la función en los extremos y en el punto medio del intervalo.

En general, el método de Simpson 1/3 tiende a proporcionar buenas aproximaciones para funciones suaves, pero es importante tener en cuenta que su precisión puede variar según la naturaleza de la función. Para esto se utiliza la formula de error de aproximación.

$$|valorEsperado - valorOptenido|$$

*_Esta formula hace que la aproximación sea mas precisa._

*_Para esta wiki vamos a utilizar el lenguaje de programación scala ya que este lenguaje soporta la programación funcional y reactiva necesaria para la representación de funciones._

### ¿Cómo se aplica en scala?

1. Se crea una función para representar la función matemática. Como es en el ejemplo.
Para este primer paso estamos definiendo una función que va recibirá 3 parámetros.


```scala
def integracion(f: Double => Double, a: Double, b: Double): Double= {}
```


2. Se determina el intervalo de integración, con sus operaciones relacionadas según la formula dada.
```scala
  val h = b - a
  val x = (a+b)/2
  val operacion = h * ((f(a)+ (4*f(x)) + f(b))/6)
  operacion
```
El codigo debería quedar tal que asi, implementando el paso 1 y el 2.
```scala
def integracion(f: Double => Double, a: Double, b: Double): Double= {
  val h = b - a
  val x = (a+b)/2
  val operacion = h * ((f(a)+ (4*f(x)) + f(b))/6)
  operacion
}
```

3. En este caso imprimiremos los datos que vamos a presentar. Además de crear un variable para poder ejecutar el mensaje.
```Scala 
val integral = integracion(f, a, b) // función y los limites
println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)
```

4. Ahora para calcular el error crearemos una función donde recibirá 2 parámetros.
El primero será el valorOptenido de la función ya realizada en los anteriores pasos y el segundo que será el valorEsperado. Este metodo retornara un dato de tipo _**String**_ dando un mensaje del resultado deseado. 

```Scala 
def calError(f1: Double, a: Double): String = {
  val error = Math.abs(a - f1)
  "El error es: " + error
}
val error = calError(integral,0.0)
```

### Codigo Completo de las funciones
```Scala
def integracion(f: Double => Double, a: Double, b: Double): Double= {
  val h = b - a
  val x = (a+b)/2
  val operacion = h * ((f(a)+ (4*f(x)) + f(b))/6)
  operacion
}

def calError(f1: Double, a: Double): String = {
  val error = Math.abs(a - f1)
  "El error es: " + error
}

val integral = integracion(f, a, b)

println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)

val error = calError(integral,0.0)
```
### Utilizando Scala para representar las funciones
5. Luego ya establecida la función, llamaríamos a las funciones en las cuales vamos a utilizar el método Simpson 1/3. Para este punto utilizaremos las siguientes funciones como ejemplo.
* Para las funciones solo llamaremos a los metodos ya creados anteriormente para implementarlos a los ejercicios planteados.
```Scala 
def integracion(f: Double => Double, a: Double, b: Double): Double= {
  val h = b - a
  val x = (a+b)/2
  val operacion = h * ((f(a)+ (4*f(x)) + f(b))/6)
  operacion
}

def calError(f1: Double, a: Double): String = {
  val error = Math.abs(a - f1)
  "El error es: " + error
}
```
# ## 
## Ejemplo 1
$$\int_{3}^{5} (-x^2 + 8x - 12) dx ≅ 7.33$$
```Scala 
val a = 3
val b = 5
val f1 = (x: Double) =>  - x * x + 8 * x - 12

/*IMPLEMENTANDO LAS FUNCIONES CREADAS*/

val integral = integracion(f1, a, b)
println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)
//El valor aproximado de la integral de f(x) entre a=3 y b=5 es: 7.333333333333333
val error = calError(integral,7.33)//0.0033333333333329662
 ```

## Ejemplo 2
$$\int_{0}^{2} 3x^2 dx ≅ 8$$
```Scala 
val a = 0
val b = 2
val f2= (x: Double) =>  3 * (x * x)

/*IMPLEMENTANDO LAS FUNCIONES CREADAS*/

val integral = integracion(f2, a, b)
println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)
//El valor aproximado de la integral de f(x) entre a=0 y b=2 es: 8.0
val error = calError(integral,8.0)//0.0
 ```

## Ejemplo 3
$$\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333$$
```Scala 
val a = -1
val b = 1
val f3 = (x: Double) => x + 2*(x*x)-(x * x * x)+ 5*(x*x*x*x) 

/*IMPLEMENTANDO LAS FUNCIONES CREADAS*/

val integral = integracion(f3, a, b)
println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)
//El valor aproximado de la integral de f(x) entre a=-1 y b=1 es: 4.666666666666667
val error = calError(integral,3.333)//1.3336666666666668
 ```

## Ejemplo 4
$$\int_{1}^{2} \frac{2x + 1}{x^2 + x}dx ≅ 1.09861$$
```Scala 
val a = 1
val b = 2
val f4 = (x: Double) =>  (2*x+1)/(x*x+x) 

/*IMPLEMENTANDO LAS FUNCIONES CREADAS*/

val integral = integracion(f4, a, b)
println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)
//El valor aproximado de la integral de f(x) entre a=1 y b=2 es: 1.0999999999999999
val error = calError(integral,1.09861)//0.0013899999999997803
```

## Ejemplo 5
$$\int_{0}^{1} e^xdx ≅ 1.71828$$
```Scala 
val a = 0
val b = 1
val f5 = (x: Double) =>Math.pow(Math.E,x) 

/*IMPLEMENTANDO LAS FUNCIONES CREADAS*/

val integral = integracion(f5, a, b)
println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)
//El valor aproximado de la integral de f(x) entre a=0 y b=1 es: 1.7188611518765928
val error = calError(integral,1.71828)//5.811518765928003E-4
```

## Ejemplo 6
$$\int_{2}^{3} \frac{1}{\sqrt{x - 1}}dx ≅ 0.828427$$
```Scala 
val a = 2
val b = 3
val f6 = (x: Double) =>  1/Math.sqrt(x - 1) 

/*IMPLEMENTANDO LAS FUNCIONES CREADAS*/

val integral = integracion(f6, a, b)
println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)
//El valor aproximado de la integral de f(x) entre a=2 y b=3 es: 0.8288488508162422
val error = calError(integral,0.828427)//4.2185081624213083E-4

 ```

## Ejemplo 7

$$\int_{0}^{1} \frac{1}{1 + x^2}dx ≅ 0.785398$$
```Scala 
val a = 0
val b = 1
val f7 = (x : Double) => 1/(1+x*x) 

/*IMPLEMENTANDO LAS FUNCIONES CREADAS*/

val integral = integracion(f7, a, b)//0.7833333333333333
println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)
//El valor aproximado de la integral de f(x) entre a=0 y b=1 es: 0.7833333333333333
val error = calError(integral,0.785398) //0.0020646666666667146
 ```
 