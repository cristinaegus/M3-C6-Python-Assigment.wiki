## Full Stack Course :  M3-Checkpoint 6-Python-Assigment wiki!


# ¿Para qué usamos Clases en Python?

Empezaremos diciendo que, en este lenguaje de programación, 
Python “todo es un objeto”: por lo tanto, en un lenguaje donde la programación esta orientada a los objetos (POO) o en inglés (OOP)

Necesitamos la clase para definir el objeto contenido en esa clase.
¿Qué hacen las clases en programación?
Una clase es un elemento de la programación orientada a objetos que actúa como una plantilla y va a definir las características 
y comportamientos de un objeto. 
La clase es como el molde con el que se crean nuevos objetos de ese tipo.

Ejemplo grafico

![Class](https://aprendepython.es/_images/mold.png)

En el proceso de diseño de una clase hay que tener en cuenta – entre otros – el principio de responsabilidad única, 
intentando que los atributos y los métodos que contenga esa clase estén enfocados a un objetivo único y bien definido.

 Un ejemplo:
```
# creamos la clase que puede tener datos dentro () y realizar una función. 
# En los  nombres de clases normalmente se debe utilizar la convención” CapWords.” (primera letra en mayúscula)

class Invoice : 

	def greeting():
		return”‘Hi There”
# creamos un objeto almacenado en la variable

inv_one = Invoice()

print (inv_one)
```
Una clase en Python es una estructura de programación que permite definir un conjunto de métodos y atributos que describen un objeto o entidad. 
Las clases son un concepto fundamental en la programación orientada a objetos, que se utilizan para modelar entidades del mundo real o abstracto en un programa.

La programación orientada a objetos (POO) o en sus siglas inglesas OOP es una manera de programar (paradigma) que permite llevar al código mecanismos usados con entidades de la vida real.

Sus beneficios son los siguientes:

_Encapsulamiento:_
Permite empaquetar el código dentro de una unidad (objeto) donde se puede determinar el ámbito de actuación.

_Abstracción:_
Permite generalizar los tipos de objetos a través de las clases y simplificar el programa.

_Herencia:_
Permite reutilizar código al poder heredar atributos y comportamientos de una clase a otra.

`Polimorfismo:`
Permite crear múltiples objetos a partir de una misma pieza flexible de código.


# ¿Qué método se ejecuta automáticamente cuando se crea una instancia de una clase?

El método se denomina en ingles” _Instantation_”, es decir creación de instancias.

La instancia se utiliza para crear un objeto dentro una clase:

Un método de instancia es un método que modifica o accede al estado del objeto al que hace referencia. Recibe self como primer parámetro, el cual se convierte en el propio objeto sobre el que estamos trabajando. Python envía este argumento de forma transparente: no hay que pasarlo como argumento.
Instanciación de clases
Para crear un objeto de una determinada clase se utiliza el nombre de la clase seguida de los parámetros necesarios para crear el objeto entre paréntesis.
clase(parámetros): Crea un objeto de la clase inicializado con los parámetros dados.
Cuando se crea un objeto de una clase se dice que el objeto es una instancia de la clase.

Ejemplo:

```
class Saludo:
  mensaje = "Bienvenido "  # Definición de un atributo
  def saludar(self, nombre):  # Definición de un método   
      print(self.mensaje + nombre)
      return
s = Saludo()
s.saludar('Alf')

# Resultado 
Bienvenido Alf

```
También podemos construir múltiples instancias de nuestra clase. Esto es el auténtico potencial de la (POO) Programación Orientada a Objetos, al hacer esto puede que queramos fijar distintos valores iniciales para cada objeto. Podemos pasar datos a los constructores para dar a cada objeto un distinto valor inicial:

Ejemplo:

```
class GrupoAnimal:
    X = 0
    Nombre = ' '
    def __init__(self, nom):
        self.nombre = nom
        print(self.nombre, 'construido')
    def grupo(self):
        self.X = self.X + 1
        print(self.nombre, 'recuento grupal', self.X)
s = GrupoAnimal('Sally')
j = GrupoAnimal('Jim')
s.grupo()
j.grupo()
s.grupo()
``` 
El resultado muestra que cada objeto ( s y j ) contienen sus propias copias independientes de  x  y nom:
```
Sally construido
Jim construido
Sally recuento grupal 1
Jim recuento grupal 1
Sally recuento grupal 2
```



# ¿Cuáles son los tres verbos de API?

# ¿Es MongoDB una base de datos SQL o NoSQL?
MongoDB es una base de datos NoSQL. El término “NoSQL” significa “no solo SQL”. 
Para entender los que significa explicaremos cuales son las diferencias entre estos dos tipos de bases de datos:


![NoSQL - Color3](https://github.com/cristinaegus/M3-C6-Python-Assigment/assets/151626172/f4a47f8e-438b-461a-886e-39ea3e526b14)

![](https://lucid.app/documents/embedded/ff24a137-8d02-46cd-9574-37dd4bbbd8fb)

![SQL - Color2](https://github.com/cristinaegus/M3-C6-Python-Assigment/assets/151626172/4de55f38-c3ce-4297-8ae6-ace0a4bb01f9)

En resumen, MongoDB es una base de datos NoSQL que ofrece modelos de datos flexibles, escalabilidad horizontal y consultas rápidas. A diferencia de las bases de datos SQL, MongoDB utiliza colecciones de documentos en lugar de tablas de filas para organizar y almacenar datos


# ¿Qué es una API?

# ¿Qué es Postman?

# ¿Qué es el polimorfismo?

# ¿Qué es un método dunder?

# ¿Qué es un decorador de python?