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

# ¿Qué método se ejecuta automáticamente cuando se crea una instancia de una clase?

El método se denomina en ingles” _Instantation_”, es decir creación de instancias.

La instancia se utiliza para crear un objeto dentro una clase:

Un método de instancia es un método que modifica o accede al estado del objeto al que hace referencia. Recibe self como primer parámetro, el cual se convierte en el propio objeto sobre el que estamos trabajando. Python envía este argumento de forma transparente: no hay que pasarlo como argumento.
Instanciación de clases
Para crear un objeto de una determinada clase se utiliza el nombre de la clase seguida de los parámetros necesarios para crear el objeto entre paréntesis.
clase(parámetros): Crea un objeto de la clase inicializado con los parámetros dados.
Cuando se crea un objeto de una clase se dice que el objeto es una instancia de la clase.
**Ejemplo:**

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


# ¿Cuáles son los tres verbos de API?

# ¿Es MongoDB una base de datos SQL o NoSQL?

# ¿Qué es una API?

# ¿Qué es Postman?

# ¿Qué es el polimorfismo?

# ¿Qué es un método dunder?

# ¿Qué es un decorador de python?