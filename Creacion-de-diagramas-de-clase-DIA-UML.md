## Fecha
11/11/2017
## Tema 
Creación diagramas de clase DIA-UML
## Desarrollo
El Lenguaje Unificado de Modelado (UML por sus siglas en inglés) es un lenguaje estandar diseñado para visualizar, construir y documentar software orientado a objetos.
El modelado es esencial en la construcción de software para:
* Comunicar la estructura de un sistema complejo.
* Especificar el comportamiento deseado del sistema.
* Comprender mejor lo que estamos construyendo.
* Descubrir oportunidades de simplificación y re-utilización.

La principal ventaja de los diagramas UML es que unifica las distintas notaciones previas. Los inconvenientes son la falta de integracion con otras tecnicas y su complejidad.

### Diagramas de clase
Muestran un conjunto de clases y sus relaciones.
![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/ejemplo.jpg)

Las relaciones entre los diagramas pueden ser asociativas, de herencia, de uso o de contenimiento.
Un diagrama de clases esta compuesto por:
* Clases: atributos, métodos y visibilidad.
* Relaciones: herencia, composición, agregación, asociación o uso.

La clase es la unidad básica que encapsula toda la información de un objeto. A través de ella podemos modelar el entorno en estudio. Se representa mediante un rectángulo con tres divisiones.

![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/clase1.jpg)

El rectángulo superior contiene el nombre de la clase, el intermedio contiene los atributos o variables, y el inferior contiene los métodos u operaciones.

**Atributos y métodos**

Pueden ser de tres tipos:
* Public (+): indica que el atributo será visible en todas las clases.
* Private (-): el atributo solo se podrá visualizar desde dentro de la clase.
* Protected (#): indica que el atributo no será accesible desde fuera de la clase, pero si desde las subclases (herencia).

**Relaciones entre clases**

En UML las relaciones tienen distintos grados de dependencia y se anotan en cada extremo:
* Uno o muchos: 1..*
* 0 o muchos: 0..*
* Numero fijo: m

_1. Herencia_

Indica que una subclase hereda los métodos y atributos de una super clase.

![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/herencia2.jpg)

_2. Agregación_

En este caso se tiene dos posibilidades:
* Por valor: es una relación estática donde la subclase esta condicionada a la existencia de la clase superior, también se conoce como composición.
* Por referencia: es una relación dinámica donde la subclase es independiente a la clase superior. También se conoce como agregación.

![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/agregacion2.jpg)

_3. Asociación_

Permite asociar objetos que colaboran entre sí. Por ejemplo:

![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/easociacion.jpg)

_4. Dependencia o uso_

Se denota la dependencia de una clase de otra.

![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/edependencia.jpg)

## Conclusiones
Los diagramas de clase son usados fundamentalmente en la Programación Orientada a Objetos (POO). Las cosas que existen y que nos rodean se agrupan naturalmente en categorías. Una clase es una categoría o grupo de cosas que tienen
atributos y acciones similares. Es decir que la creación de diagramas de clase se da en que cualquier ámbito.

## Recomendaciones
En  nuestra carrera estos conocimientos son básicos, ya que posteriormente se trabajará todo esto de una manera más amplia. Por lo tanto, es imprescindible conocer estos conceptos para después desarrollarlos en nuestros programas.

## Bibliografia
* Booch G., Rumbaugh J. & Jacobson I. (s.f.). OPP - Introducción: Java. Fernando Berzal.
* Universidad de Chile. (s.f). Tutorial de UML - Modelo de Clases. [online] Disponible en: https://users.dcc.uchile.cl/~psalinas/uml/modelo.html [Acceso 11 Oct. 2017].
* Diagramas del UML. (s.f.). Cátedra de Proyecto. Retrieved 11 October 2017, from http://www.teatroabadia.com/es/uploads/documentos/iagramas_del_uml.pdf
* Manual de Umbrello UML Modeller. (2001). Docs.kde.org. Retrieved 11 October 2017, from https://docs.kde.org/trunk4/es/kdesdk/umbrello/index.html

## Anexos
