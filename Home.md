# Conulta Simpson 1/3 wiki!

### INTRODUCCION 
## ¿Qué es Simpson 1/3?
El método de Simpson 1/3 es una técnica de integración numérica que aproxima el área bajo una curva mediante la subdivisión del intervalo de integración en subintervalos pequeños y la aplicación de reglas de parábolas para cada par de subintervalos consecutivos.



$$\int_{a}^{b} f(x) dx ≅ (b − a) \frac{(a) + 4f(x̄) + f(b)}{6}$$

Donde: 
x̄ corresponde a 
$x̄ = \frac{a + b}{2}$

Esta fórmula específica utiliza tres puntos para aproximar la integral, con los coeficientes 1, 4, 1, respectivamente, para los valores de la función en los extremos y en el punto medio del intervalo.



* _Para esta wiki vamos a utilizar el lenguaje de programación scala ya que este lenguaje soporta la programación funcional y reactiva necesaria para la representación de funciones._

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
El codigo debería quedar tal que asi.
```scala
def integracion(f: Double => Double, a: Double, b: Double): Double= {
  val h = b - a
  val x = (a+b)/2
  val operacion = h * ((f(a)+ (4*f(x)) + f(b))/6)
  operacion
}
```

4. Damos un mensaje en el cual vamos a presentar el resultado de la aproximación solicitada.
```Scala
println("El valor aproximado de la integral de f(x) entre a="+ a +" y b="+ b + " es: "+integral)
```

3. Luego ya establecida la función, llamaríamos a las funciones en las cuales vamos a utilizar el metodo Simpson 1/3. Para este punto utilizaremos las siguientes funciones como ejemplo.


## Ejemplo 1
$$\int_{3}^{5} (-x^2 + 8x - 12) dx ≅ 7.33$$
```Scala 
val f1 = (x: Double) =>  - x * x + 8 * x - 12 // 5 ! 3 
 ```

## Ejemplo 2
$$\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333$$
```Scala 
val f1 = (x: Double) =>  - x * x + 8 * x - 12 // 5 ! 3 
 ```

## Ejemplo 3
$$\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333$$
```Scala 
val f1 = (x: Double) =>  - x * x + 8 * x - 12 // 5 ! 3 
 ```

## Ejemplo 4
$$\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333$$
```Scala 
val f1 = (x: Double) =>  - x * x + 8 * x - 12 // 5 ! 3 
 ```

## Ejemplo 5
$$\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333$$
```Scala 
val f1 = (x: Double) =>  - x * x + 8 * x - 12 // 5 ! 3 
 ```

## Ejemplo 6
$$\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333$$
```Scala 
val f1 = (x: Double) =>  - x * x + 8 * x - 12 // 5 ! 3 
 ```

## Ejemplo 7
$$\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333$$
```Scala 
val f1 = (x: Double) =>  - x * x + 8 * x - 12 // 5 ! 3 
 ```