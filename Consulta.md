# FUNCIONES SIN NOMBRE

## Qué son las funciones anónimas.?

Es una función que no se almacena en un archivo de programa es decir que no tiene o se le asigna un nombre, pero se asocia con una variable cuyo tipo de datos es [function_handle] que actúa como un vinculo para indicar el uso de esta función anónima (https://es.mathworks.com/help/matlab/ref/function_handle.html).

 funciones anónimas y funciones nombradas.
Sintaxis en Scala:

## funciones nombradas.

def nombrefuncion(parametro1: Tipo, parametro2: Tipo): TipoDeRetorno = {
}
def suma(a: Int, b: Int): Int = {
  a + b
}
 ## funciones anónimas
(parametro1: Tipo, parametro2: Tipo) => {
}

val suma = (a: Int, b: Int) => a + b

### Trasformar función nombrada a anónima


def f (n : Int ) : Int = (1 to n).product

val f: Int => Int = (n: Int) => (1 to n).product

