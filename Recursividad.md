## Fecha: ##
17/01/2018

## Tema: ##
Recursividad en programación

## Desarrollo: ##
**Definición:**

Un método recursivo es aquel método que se llama a sí mismos, ya sea de forma directa o indirecta. De manera directa el método se llama a sí mismo durante ejecución, y de forma indirecta este llama a otro método, que a su vez puede hacer una llamada de vuelta al método recursivo.

**Propiedades:**

* Tienen un caso base.
* Debe existir una salida de la secuencia.
* Cada llamada recursiva debe ser un problema menos complejo. 

**Ejemplo:**

Recursividad para hacer los recorridos de un árbol binario de búsqueda (ABB).
	
```
    // Metodo para recorrido pre-orden (R-I-D)
    public static void Preorden(Nodo actual){
        if (actual != null) {
            System.out.println(actual.valor);
            Preorden(actual.izq);
            Preorden(actual.der);
        }
    }
    // Metodo para recorrido in-orden (I-R-D)
    public static void Inorden(Nodo actual) {
        if (actual != null) {
            Inorden(actual.izq);
            System.out.println(actual.valor);
            Inorden(actual.der);
        }
    }
    // Metodo para recorrido post-orden (I-D-R)
    public static void Postorden(Nodo actual) {
        if (actual != null) {
            Postorden(actual.izq);
            Postorden(actual.der);
            System.out.println(actual.valor);
        }
    }
```

Como podemos ver, cada uno de los métodos de recorrido se llama así mismo dos veces para realizar la impresión del árbol.

## Conclusiones: ##
La recursividad, es un concepto bastante importante y bien básico de la programación, sin embargo es bastante difícil de asimilar al principio. Se supone que es algo que se va entendiendo con práctica y tiempo y que tiene bastante importancia en la programación.

## Recomendaciones: ##
Se recomienda a los estudiantes de programación que se familiaricen con el método de recursividad, ya que es bastante 

## Bibliografía: ##
* Deitel, H. M., & Deitel, P. J. (2004). Cómo programar en Java. Pearson Educación.
* Joyanes Aguilar, L., & Aguilar, L. J. (2003). Fundamentos de programación: algoritmos y estructura de datos y objetos.

## Anexos: ##