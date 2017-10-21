## Fecha: ##
20/10/2017

## Tema: ##
Constructores en Java

## Desarrollo: ##
Un constructor es una subrutina perteneciente a la clase que posee unas características especiales:
* Se llama igual que la clase.
* No devuelve ningún valor, ni siquiera "void".
* Pueden existir varios, pero siguiendo las reglas de la sobrecarga de funciones.
* De entre los que existan, tan sólo uno se ejecutará al crear un objeto de la clase.
* Debe declararse público para que pueda ser invocado desde cualquier parte donde se desee crear un objeto de su clase.

Su función es inicializar el objeto y sirve para asegurarnos que los objetos siempre contengan valores válidos. En Java, todos los campos son inicializados automáticamente con un valor por defecto, igualmente, si para una clase no se define ningún método constructor se crea uno automáticamente por defecto. El constructor por defecto es un constructor sin parámetros que no hace nada.

Un constructor se invoca cuando se crea un objeto de la clase mediante el operador "new". Si tenemos varios métodos constructores en la clase, podemos llamar a un constructor desde otro utilizando "this". 

La declaración del constructor se hace de la siguiente manera:

ModificadorDeAcceso NombreClase (lista de parametro) {}

`public class Asignatura (String nota, int creditos) {}`

Para la llamada al constructor se crea la instancia "new", la cual reserva un lugar almacenamiento e invoca al constructor. 

Los tipos de constructores son:
* Por defecto: no recibe ningún parámetro.
* Constructor de copia: solo tienen un parámetro, el cual es una referencia a un objeto de su misma clase.
* Constructor común: recibe parámetros para asignarles valores iniciales.

## Conclusiones: ##
Los constructores se utilizan muy a menudo en la Programación Orientada a Objetos (POO), por lo tanto es un método muy importante. Se utiliza para la creación de clases y objetos.

## Recomendaciones: ##
El uso de constructores facilita la organización de nuestros programas, por lo tanto nos ayuda a elaborar trabajos más complicados y encontrar los errores de programación de una manera más rápida.

## Bibliografía: ##
* Barnes, D. J., & Kölling, M. (2007). Programación orientada a objetos con Java. MANEJO EFICIENTE DEL TIEMPO.
* Deitel, H. M., & Deitel, P. J. (2004). Cómo programar en Java. Pearson Educación.


## Anexos: ##
