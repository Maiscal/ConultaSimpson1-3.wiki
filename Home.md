# Conulta Simpson 1/3 wiki!

### ¿Qué es Simpson 1/3?

El método de Simpson 1/3 es una técnica de integración numérica que aproxima el área bajo una curva mediante la subdivisión del intervalo de integración en subintervalos pequeños y la aplicación de reglas de parábolas para cada par de subintervalos consecutivos.

\int_{a}^{b} f(x) dx ≅ (b − a) \frac{(a) + 4f(x̄) + f(b)}{6}


### ¿Como se aplica en scala?
1. Crea una función en Scala que represente la función matemática que deseas integrar.

``def integracion(f: Double => Double, a: Double, b: Double): Double= {
  val h = b - a
  val x = (a+b)/2
  h * ((f(a)+ (4*f(x)) + f(b))/6)
}``