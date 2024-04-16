# Programación orientada a objetos (POO)
***
## Organizadores Graficos
***
![OrganizadorGrafico1](https://raw.githubusercontent.com/CarlosValladares215/POO_pilaresFundamentales/main/OrganizadorG1.png)

![OrganizadorGrafico2](https://raw.githubusercontent.com/CarlosValladares215/POO_pilaresFundamentales/main/OrganizadorG2.png)

***

## Diagramas

***

### **1. POO aplicado en una biblioteca virtual**

Este diagrama muestra las clases que podria tener una biblioteca virtual, la cual consta de 3 clases principales, que se comunican entre si atreves de sus métodos, permitiendo la elaboracion de objetos utiles para diferenciar a los usuarios y tipos de libros.



![DiagramaBiblioteca](https://raw.githubusercontent.com/CarlosValladares215/POO_pilaresFundamentales/main/Diagramas/POO_EjemploN1.png)


En todo este diagrama la abstraccion ha servido para simplificar varias carácteristicas inecesarias que un libro posee en la vida real, solo agregando en su clase lo necesario para ser utilizado para la creacion de objetos o nuevas subclases a partir de la herencia, de la misma forma la herencia en este diagrama ha tenido un impacto positivo a la hora de necesitar nuevas sub clases que pudieran ser mas específicas en su trabajo
Como por ejemplo, la clase hija denominada "LibroEjercios" hereda todas las propiedades y metodos de su clase padre para poder realizar preguntas de una manera mas interactiva de lo que haria un libro, es por eso que al ser tan específico se opto por generar una subclase. 

Ademas para evitar de que cualquiera pudiera llamar a los metodos desde cualquer momento se utilizo el metodo del encapsulamiento, creando propiedades y metodos privados y protegidos de cualquier error que pueda pasar, optando por crear un metodo publico que actue como intermediario en las ocasiones que se necesite de la informacion guardada en las variables o si se necesita ejecutar un metodo en el momento adecuado

Por otro lado el polimorfismo fue aplicado para hacer que las subclases generadas a partir de la herencia pudieran tener más formas de crear un objeto, haciendo que nuestro programa sea mas flexible

Asi fue como se aplicaron los cuatro pilares de la POO, el siguiente diagrama muestra como serian los objetos creados apartir de las clases.


![DiagramaObjetos](https://raw.githubusercontent.com/CarlosValladares215/POO_pilaresFundamentales/main/POO_Ejemplo1_Objetos.png)
