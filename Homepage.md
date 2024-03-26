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

MongoDB es una base de datos NoSQL de código abierto. Como base de datos no relacional, puede procesar datos estructurados, semiestructurados y no estructurados. Utiliza un modelo de datos no relacional orientado a documentos y un lenguaje de consulta no estructurado.

MongoDB es muy flexible y permite combinar y almacenar múltiples tipos de datos. También almacena y maneja mayores cantidades de datos que las bases de datos relacionales tradicionales. MongoDB usa un formato de almacenamiento de documentos llamado BSON, que es una forma binaria de JSON (JavaScript Object Notation o notación de objetos de JavaScript) que puede acomodar más tipos de datos.
¿Cómo funciona MongoDB?
MongoDB almacena objetos de datos en colecciones y documentos en lugar de las tablas y filas que se utilizan en las bases de datos relacionales tradicionales. Las colecciones comprenden conjuntos de documentos, que son equivalentes a tablas en una base de datos relacional. Los documentos consisten en pares clave-valor, que son la unidad básica de datos en MongoDB.

La estructura de un documento se puede cambiar simplemente añadiendo campos nuevos o eliminando los existentes. Los documentos pueden definir una clave principal como identificador único y los valores pueden ser una variedad de tipos de datos, incluidos otros documentos, matrices y matrices de documentos.



# ¿Qué es una API?

API es el acrónimo de Application Programming Interfaces (Interfaces de Programación de Aplicaciones). Las APIs se emplean para facilitar la integración entre sistemas diferentes. En términos simples, desempeñan un papel esencial al facilitar la interacción entre diversos componentes de software y aplicaciones. Además, las APIs deben adherirse a ciertos protocolos y estándares, que permiten a los desarrolladores acceder a funcionalidades específicas o datos provenientes de servicios, bibliotecas o sistemas externos. Estas cumplen un papel primordial en el desarrollo de software moderno, dando lugar a la creación de ecosistemas complejos e interconectados.


API significa “interfaz de programación de aplicaciones”. En el contexto de las API, la palabra aplicación se refiere a cualquier software con una función distinta. La interfaz puede considerarse como un contrato de servicio entre dos aplicaciones. Este contrato define cómo se comunican entre sí mediante solicitudes y respuestas. La documentación de su API contiene información sobre cómo los desarrolladores deben estructurar esas solicitudes y respuestas.
Una API (siglas en inglés de Application Programming Interfaces, que en español significa interfaz de programación de aplicaciones) es un conjunto de definiciones y protocolos que permiten que diferentes aplicaciones se comuniquen entre sí y compartan información y funcionalidades

Una API es como un puente que facilita la transferencia de datos y funcionalidades entre dos aplicaciones. Aunque no son visibles para los usuarios finales, son circuitos internos que los desarrolladores utilizan para hacer funcionar herramientas y servicios.
Funcionamiento: Se genera una petición de API desde la aplicación del cliente y se envía un pedido a la aplicación destino para procesarla. De forma genérica, este pedido tiene un tipo, un encabezado y un cuerpo. Una vez que el servidor API recibe el pedido, este la procesa y envía una respuesta a la aplicación del cliente según la información solicitada.: 

Las API establecen reglas sobre cómo un módulo de software se comunica o interactúa con otro para cumplir una o muchas funciones. Pueden ser privadas, abiertas o locales, y permiten que las aplicaciones se conecten y compartan datos.


![APIejemplo2](https://github.com/cristinaegus/M3-C6-Python-Assigment/assets/151626172/1976facf-9a73-4e90-8169-978938a0db21)



Cuando abres un juego en tu móvil y te conectas a tu cuenta de Facebook para iniciar sesión, estás utilizando una API.
Las API pueden ser auténticos kits de herramientas, y su estructura determina cómo responderá el servicio o software al que envíes una solicitud.

¿Porque son importantes las pruebas de API?
Son importantes porque garantizan que la comunicación de los datos entre sistemas de software sea precisa. Además, esto ayuda a prevenir inconsistencias de datos o interpretaciones erróneas. Los desarrolladores de API están trabajando en nuevas funciones, mejoras, así como corrección de errores, en consecuencia, las APIs suelen sufrir cambios. Las pruebas de API no solo evalúan las nuevas funcionalidades, sino también aseguran que los nuevos cambios no estén afectando las existentes. Además, las pruebas exhaustivas ayudan a identificar posibles cuellos de botella de rendimiento y vulnerabilidades de seguridad que pueden impactar al sistema en general.

![What-is-an-API](https://github.com/cristinaegus/M3-C6-Python-Assigment/assets/151626172/0c36d253-3af4-4504-837f-7dc294a2323c)


En resumen, las API son esenciales para el funcionamiento de aplicaciones y servicios, permitiendo la comunicación y colaboración entre diferentes sistemas.


# ¿Qué es Postman?

# ¿Qué es el polimorfismo?

# ¿Qué es un método dunder?

# ¿Qué es un decorador de python?