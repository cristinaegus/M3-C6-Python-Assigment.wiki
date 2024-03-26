

## Full Stack Course :  M3-Checkpoint 6-Python-Assignment wiki!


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

_Polimorfismo:_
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
Método HTTP se refiere a la acción que se debe realizar en una solicitud HTTP, como obtener información, enviar información, actualizar información o eliminar información.

Los métodos HTTP más comunes utilizados en las API son:

GET: utilizado para recuperar información del servidor. Esta solicitud no cambia nada en el servidor y se considera una operación "segura" ya que no modifica ningún dato en el servidor. Por ejemplo, al hacer una solicitud GET a una API de clima, puedes obtener datos sobre el pronóstico del tiempo.
Supongamos que queremos tener un pronóstico del tiempo en Santa Cruz de Tenerife. Existen múltiples servicios online que ofrecen datos meteorológicos. En este caso vamos a usar https://open-meteo.com/. 
La cuestión es que los datos que devuelve esta API son en formato JSON#. Así que aprovecharemos para convertirlos de forma apropiada:

El formato JSON es ampliamente utilizado para el intercambio de datos entre aplicaciones. Hay ocasiones en las que la respuesta a una petición viene en dicho formato. Para facilitar su tratamiento requests nos proporciona un método que convierte el contenido JSON a un diccionario de Python.





```
Import Requests
sc_tfe = (28.4578025, -16.3563748)
params = dict(latitude=sc_tfe[0], longitude=sc_tfe[1], hourly='temperature_2m')
url = 'https://api.open-meteo.com/v1/forecast'

response = requests.get(url, params=params)

response.url
'https://api.open-meteo.com/v1/forecast?latitude=28.4578025&longitude=-16.3563748&hourly=temperature_2m'

data = response.json()

type(data)
dict

data.keys()
dict_keys(['utc_offset_seconds', 'elevation', 'latitude', 'hourly_units', 'longitude', 'generationtime_ms', 'hourly']
```
Ahora podríamos mostrar la predicción de temperaturas de una manera algo más visual. Según la documentación de la API sabemos que la respuesta contiene 168 medidas de temperatura correspondientes a todas las horas durante 7 días. Supongamos que sólo queremos mostrar la predicción de temperaturas hora a hora para el día de mañana:
```
temperatures = data['hourly']['temperature_2m']

# Las temperaturas también incluyen el día de hoy
for i, temp in enumerate(temperatures[24:48], start=1):
    print(f'{temp:4.1f}', end=' ')
    if i % 6 == 0:
        print()
resultado:
12.0 11.9 11.9 11.8 11.8 11.7
11.7 11.7 11.6 12.0 12.8 13.6
13.9 14.0 14.1 13.9 13.7 13.3
12.8 12.2 11.8 11.7 11.6 11.5
```

POST: utilizado para enviar información al servidor para que la procese. Esta solicitud puede crear o modificar datos en el servidor y no es considerada una operación "segura". Por ejemplo, al enviar datos de un formulario a una API para crear una nueva entrada en una base de datos.

PUT: utilizado para actualizar información existente en el servidor. Esta solicitud puede crear nuevos datos si no existen y también puede modificar datos existentes. Es considerada una operación "no segura". Por ejemplo, si deseas modificar la información de un usuario en una base de datos, puedes hacer una solicitud PUT a la API correspondiente.

Estos tres primeros son los más utilizados, pero también existen los siguientes:
DELETE: utilizado para eliminar información del servidor. Esta solicitud es considerada una operación "no segura" ya que elimina información del servidor.
También hay otros métodos HTTP menos comunes como HEAD, OPTIONS, CONNECT, TRACE y PATCH que se utilizan en casos específicos.


Estos verbos son fundamentales para interactuar con APIs y acceder a datos o servicios en línea
Tipos de peticiones:
Con” requests” podemos realizar peticiones mediante cualquier método HTTP . Para ello, simplemente usamos el método correspondiente del paquete:

```
_Método HTTP_	_Llamada_
GET		requests.get()
POST		requests.post()
PUT		requests.put()
DELETE	        requests.delete()
HEAD		requests.head()
OPTIONS	        requests.options()

```

# ¿Es MongoDB una base de datos SQL o NoSQL?
MongoDB es una base de datos NoSQL. El término “NoSQL” significa “no solo SQL”. 
Para entender los que significa explicaremos cuales son las diferencias entre estos dos tipos de bases de datos:


![NoSQL - Color3](https://github.com/cristinaegus/M3-C6-Python-Assigment/assets/151626172/f4a47f8e-438b-461a-886e-39ea3e526b14)
_Creación propia -LucidChart-_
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

Postman es una plataforma API para crear y utilizar API. 
Es una aplicación que nos permite testear APIs a través de una interfaz gráfica de usuario. Postman simplifica cada paso del ciclo de vida de la API y agiliza la colaboración para que puedas crear mejores API y más rápido.

Es utilizado por los desarrolladores para testear colecciones y catálogos APIs (tanto a nivel front-end como back-end), para gestionar el ciclo de vida de las APIs, mejorar el trabajo colaborativo y mejorar la organización del proceso de diseño y desarrollo

Su interfaz sencilla y auto explicativa, con sólidas capacidades de prueba y funciones de automatización permite a los usuarios garantizar la confiabilidad y funcionalidad de sus APIs.

Cuales son los beneficios que aporta utilizar Postman:

Aseguramiento de la calidad: las pruebas de API mantienen la confianza y la reputación al asegurar un desempeño confiable.
Detección temprana de problemas: las pruebas tempranas de API (“shift left”) identifican y permiten resolver defectos en etapas tempranas.
Conservación de recursos: las pruebas automatizadas de API ahorran tiempo e impulsan la innovación.
Iteración rápida: las pruebas de API en pipeline CI/CD permiten liberaciones frecuentes sin errores.
Organización eficiente de las pruebas: la interfaz de Postman permite crear colecciones reutilizables, lo que mejora la organización y el uso compartido de las pruebas.
Integración continua sin problemas: Postman se integra a la perfección con las principales herramientas de integración continua, proporcionando visibilidad de las versiones generadas de API junto con las pruebas y el desarrollo. 
Colaboración en tiempo real: las capacidades de control y colaboración de Postman promueven el intercambio de datos en tiempo real y el trabajo en equipo, reduciendo la duración del ciclo de desarrollo. 
Diseño y simulación: las funcionalidades de diseño y simulación de Postman eliminan la necesidad de configuración inicial del servidor backend, acelerando el desarrollo de la API.

La razón por la que estas pruebas son importantes:
Estas son importantes porque garantizan que la comunicación de los datos entre sistemas de software sea precisa. Además, esto ayuda a prevenir inconsistencias de datos o interpretaciones erróneas. Los desarrolladores de API están trabajando en nuevas funciones, mejoras, así como corrección de errores, en consecuencia, las APIs suelen sufrir cambios. Las pruebas de API no solo evalúan las nuevas funcionalidades, sino también aseguran que los nuevos cambios no estén afectando las existentes. Además, las pruebas exhaustivas ayudan a identificar posibles cuellos de botella de rendimiento y vulnerabilidades de seguridad que pueden impactar al sistema en general

![componentes-mas-usados-postman-1024x578](https://github.com/cristinaegus/M3-C6-Python-Assigment/assets/151626172/4f7bba43-0768-458a-a718-f3ac1ea6bd66)



Jerarquía
Al momento de ejecutar un API, Postman sigue una jerarquía que ayuda a organizar las ideas al igual que el contexto en el cual va a existir nuestro código. Empezando por los Pre-Script y terminando con la pestaña de Test. Iniciando a nivel de la Colección, luego las Carpetas, para terminar con los Request mismos.

Esa secuencia de ejecución permite generalizar y modularizar nuestro código al igual que el alcance, que va a tener al momento de ser interpretado. Primero todo lo que se encuentra dentro una Colección, luego todo lo que está a nivel Carpeta(s), para finalmente llegar al Request. El mismo camino lo sigue cuando hay que procesar la Response. Cómo se puede observar en el siguiente gráfico.


![jerarquia-postman-1024x268](https://github.com/cristinaegus/M3-C6-Python-Assigment/assets/151626172/c69ec911-f260-4b7e-bdd3-9b11c8dcb1c6)



Postman es la mejor herramienta para desarrolladores de software y para probar API. Su interfaz sencilla y auto explicativa, con sólidas capacidades de prueba y funciones de automatización permite a los usuarios garantizar la confiabilidad y funcionalidad de sus APIs. Siguiendo esta guía paso a paso, puedes entender los beneficios de usar Postman en pruebas de API e integrarla como su herramienta de automatización de pruebas de API. En definitiva, ayudará a lanzar un producto de software de calidad a los usuarios finales.


# ¿Qué es el polimorfismo?

El polimorfismo permite crear múltiples objetos a partir de una misma pieza flexible de código.

Los objetos de una clase hija heredan los atributos y métodos de la clase madre y, por tanto, a priori tienen el mismo comportamiento que los objetos de la clase madre. Pero la clase hija puede definir nuevos atributos o métodos o reescribir los métodos de la clase madre de manera que sus objetos presenten un comportamiento distinto. Esto último se conoce como sobrecarga.

De este modo, aunque un objeto de la clase hija y otro de la clase madre pueden tener un mismo método, al invocar ese método sobre el objeto de la clase hija, el comportamiento puede ser distinto a cuando se invoca ese mismo método sobre el objeto de la clase madre. Esto se conoce como polimorfismo y es otra de las características de la programación orientada a objetos(POO).

Un ejemplo de la utilización del polimorfismo para crear un generador de código HTML en Python: 
De esta manera generaremos código que luego podamos añadir a nuestras paginas en HTML :


```
class Heading:
  def __init__(self, content):
    self.content = content

  def render(self):
    return f'<h1>{self.content}</h1>'

class Div:
  def __init__(self, content):
    self.content = content

  def render(self):
    return f'<div>{self.content}</div>'

div_one = Div('Some content')
heading = Heading('My Amazing Heading')
div_two = Div('Another div')

def html_render(tag_object):
  print(tag_object.render())

html_render(div_one)
html_render(div_two)
html_render(heading)

```

Resultado

```
<div>Some content</div>
<div>Another div</div>
<h1>My Amazing Heading</h1>

```
En este ejemplo hemos creado una “render-function”, utilitzamos menos código para el mismo resultado. La función html_render no tiene que saber qué tipo de clase esta tratando. No importa si es un< div> o un heading, pero cada uno de ellos tiene una “ render-function” eso es todo lo que importa.


# ¿Qué es un método dunder?
Las clases en Python son famosas por sus métodos mágicos, comúnmente referidos con dunder que viene del Inglés y significa “double underscore”.  Representado por __  __ Es decir, son métodos definidos con doble barra baja, tanto al principio con al final del nombre del mismo.

Un ejemplo de método dunder sería el método  –init—

En la definición de una clase suele haber un método llamado __init__ que se conoce como inicializador. Este método es un método especial que se llama cada vez que se instancia una clase y sirve para inicializar el objeto que se crea. Este método crea los atributos que deben tener todos los objetos de la clase y por tanto contiene los parámetros necesarios para su creación, pero no devuelve nada. Se invoca cada vez que se instancia un objeto de esa clase.
Cuando se crea una instancia de una clase, el método __init__  y se utiliza para realizar cualquier inicialización que sea necesaria para la instancia.
Es decir, el método __init__ se usa para asignar valores iniciales a los atributos de una instancia de la clase.

Un Ejemplo de esto: Para crear una variable dentro de un objeto y devolver una cadena(“string” )formateado.


```
class Invoice:
  def __init__(self, client, total):
      self.client = client
      self.total = total

  def formatter(self):
      return f'{self.client} owes: ${self.total}'

Google = Invoice('Google', 100)
Snapchat = Invoice('Snapchat', 200)

print(Google.formatter())
print(Snapchat.formatter())

#resultado
Google owes: $100
SnapChat owes: $200

```



# ¿Qué es un decorador de python?
Un decorador en Python es una función que recibe otra función como parámetro, le añade cosas y retorna una función diferente. Son herramientas muy útiles. Nos permiten envolver una función dentro de otra y modificar el comportamiento de esta última sin modificarla permanentemente, sin alterar el código.

Un decorador es una función que recibe como parámetro una función y devuelve otra función. Se podría ver como un caso particular de una [clausura](https://aprendepython.es/core/modularity/functions/#clausuras)

![decorator-behaviour](https://github.com/cristinaegus/M3-C6-Python-Assigment/assets/151626172/654fc706-3142-4c5d-9315-b57f673da09b)

Los decoradores en Python son una característica poderosa que nos permite modificar el comportamiento de funciones al envolverlas dentro de otras funciones. Estos decoradores nos permiten escribir código más limpio y compartir funcionalidades comunes.
¿Qué significa la arroba en Python?
En Python, un decorador es una función que toma otra función como argumento y devuelve una nueva función que generalmente agrega alguna funcionalidad al comportamiento original. Los decoradores se aplican utilizando el símbolo @ seguido del nombre de la función decoradora justo encima de la función que deseas decorar.
@property, que viene por defecto con Python, y puede ser usado para modificar un método para que sea un atributo o propiedad. 
Una función decoradora ("decorator function" en inglés) es una función que agrega funcionalidad a otra función que recibe como argumento.

Usar una función decoradora es como añadir chispas de chocolate a un helado. Nos permite agregar funcionalidad a una función existente sin modificarla.

En el siguiente ejemplo puedes ver la estructura general de una función decoradora en Python:

La sintaxis para definir propiedades es muy concisa y fácil de leer.
Puedes acceder al valor de los atributos de instancias como si fueran atributos públicos y usar la magia de los intermediarios (getters y setters) para validar valores nuevos y para evitar acceder o modificar los valores directamente.
Puedes "reutilizar" el nombre de una propiedad para evitar crear nuevos nombres para el getter, setter y deleter.

El decorador puede ser usado sobre un método, que hará que actúe como si fuera un atributo.
```
class Clase:
    def __init__(self, mi_atributo):
        self.__mi_atributo = mi_atributo

    @property
    def mi_atributo(self):
        return self.__mi_atributo
```
Como si de un atributo normal se tratase, podemos acceder a el con el objeto . y nombre.
```
mi_clase = Clase("valor_atributo")
mi_clase.mi_atributo
# 'valor_atributo'
```
Muy importante notar que aunque mi_atributo pueda parecer un método, en realidad no lo es, por lo que no puede ser llamado con ().

#mi_clase.mi_atributo()  Error! Es un atributo, no un método
Tal vez te preguntes para que sirve esto, ya que el siguiente código hace exactamente lo mismo sin hacer uso de decoradores.
```
class Clase:
    def __init__(self, mi_atributo):
        self.mi_atributo = mi_atributo

mi_clase = Clase("valor_atributo")
mi_clase.mi_atributo
# 'valor_atributo'
```
Bien, la explicación no es sencilla, pero está relacionada con el concepto de encapsulación de la programación orientada a objetos. Este concepto nos indica que en determinadas ocasiones es importante ocultar el estado interno de los objetos al exterior, para evitar que sean modificados de manera incorrecta. Para la gente que venga del mundo de Java, esto no será nada nuevo, y está muy relacionado con los métodos set()y get() que veremos a continuación.

La primera diferencia que vemos entre los códigos anteriores es el uso de __ antes de mi_atributo. Cuando nombramos una variable de esta manera, es una forma de decirle a Python que queremos que se “oculte” y que no pueda ser accedida como el resto de atributos.
```
class Clase:
    def __init__(self, mi_atributo):
        self.__mi_atributo = mi_atributo

mi_clase = Clase("valor_atributo")
# mi_clase.__mi_atributo  Error!
```

Esto puede ser importante con ciertas variables que no queremos que sean accesibles desde el exterior de una manera no controlada. Al definir la propiedad con @property el acceso a ese atributo se realiza a través de una función, siendo por lo tanto un acceso controlado.
```
class Clase:
    def __init__(self, mi_atributo):
        self.__mi_atributo = mi_atributo

    @property
    def mi_atributo(self):
        # El acceso se realiza a través de este "método" y
        # podría contener código extra y no un simple retorno
        return self.__mi_atributo
```
Otra utilidad podría ser la consulta de un parámetro que requiera de muchos cálculos. Se podría tener un atributo que no estuviera directamente almacenado en la clase, sino que precisara de realizar ciertos cálculos. Para optimizar esto, se podrían hacer los cálculos sólo cuando el atributo es consultado.

Por último, existen varios añadidos al decorador @property como pueden ser el setter. Se trata de otro decorador que permite definir un “método” que modifica el contenido del atributo que se esté usando.
```
class Clase:
    def __init__(self, mi_atributo):
        self.__mi_atributo = mi_atributo

    @property
    def mi_atributo(self):
        return self.__mi_atributo

    @mi_atributo.setter
    def mi_atributo(self, valor):
        if valor != "":
            print("Modificando el valor")
            self.__mi_atributo = valor
        else:
            print("Error está vacío")
```
De esta forma podemos añadir código al setter, haciendo que por ejemplo realice comprobaciones antes de modificar el valor. Esto es una cosa que de usar un atributo normal no podríamos hacer, y es muy útil de cara a la encapsulación.
```
mi_clase = Clase("valor_atributo")
mi_clase.mi_atributo
# 'valor_atributo'

mi_clase.mi_atributo = "nuevo_valor"
mi_clase.mi_atributo
# 'nuevo_valor'

mi_clase.mi_atributo = ""
# Error está vacío
```
Resulta lógico pensar que si un determinado atributo pertenece a una clase, si queremos modificarlo debería de tener la “aprobación” de la clase, para asegurarse que ninguna entidad externa está “haciendo cosas raras”.

