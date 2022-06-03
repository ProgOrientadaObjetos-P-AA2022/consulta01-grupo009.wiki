# [**Python**](https://datademia.es/blog/que-es-python)
Python es un lenguaje de programación de alto nivel que se utiliza para desarrollar aplicaciones de todo tipo. A diferencia de otros lenguajes como **Java** o **.NET**, se trata de un lenguaje interpretado, es decir, que no es necesario compilarlo para ejecutar las aplicaciones escritas en Python, sino que se ejecutan directamente por el ordenador usando un programa denominado interpretador, por lo que no es necesario “traducirlo” a lenguaje máquina
### [**¿Dónde se usa Python?**](https://www.akademus.es/blog/programacion/principales-usos-python/)
- En análisis de datos y en big data.
- En la minería de datos
- En la creación de inteligencia artificial (IA).
- En Blockchain, que es una base de datos muy conocida por ser la base sobre la que se sustentan las criptomonedas
- En el aprendizaje automático siendo esto de mucha ayuda para las (IA)
- En el desarrollo web
- En la creación de juegos y gráficos 3D
### [**Clases,**](https://docs.python.org/es/3/tutorial/classes.html#:~:text=Las%20clases%20de%20Python%20proveen,clase%20base%20con%20el%20mismo) [**objetos**](https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/#:~:text=Python%20es%20un%20lenguaje%20orientado%20a%20objetos,-S%C3%AD%2C%20soy%20un&text=Cuando%20creas%20una%20variable%20y,Y%20as%C3%AD%20podr%C3%ADa%20seguir%20indefinidamente.) [**y constructores en Python**](https://es.acervolima.com/constructores-en-python/)
Las clases proveen una forma de empaquetar datos y funcionalidad juntos. Al crear una nueva clase, se crea un nuevo tipo de objeto, permitiendo crear nuevas instancias de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado. Python es un lenguaje orientado a objetos, de modo que tiene soporte de primer nivel para la creación de clases. No obstante, no es condición necesaria hacer uso de ellas para poder crear un programa (esto ocurre en otros lenguajes, como Java).


Las clases de Python proveen todas las características normales de la Programación Orientada a Objetos: el mecanismo de la herencia de clases permite múltiples clases base, una clase derivada puede sobreescribir cualquier método de su(s) clase(s) base, y un método puede llamar al método de la clase base con el mismo nombre

#### [**Clases y**](https://docs.python.org/es/3/tutorial/classes.html#:~:text=Las%20clases%20de%20Python%20proveen,clase%20base%20con%20el%20mismo) [**Objetos**](https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/#:~:text=Python%20es%20un%20lenguaje%20orientado%20a%20objetos,-S%C3%AD%2C%20soy%20un&text=Cuando%20creas%20una%20variable%20y,Y%20as%C3%AD%20podr%C3%ADa%20seguir%20indefinidamente.)
¿Cómo crearíamos una clase en Python? La estructura de clase más simple en Python luciría de la siguiente manera:

La definición de una clase comienza con la palabra clave class, y className sería el nombre de la clase (identificador). Ten en cuenta que el nombre de la clase sigue las mismas reglas que los nombres de variables en Python, es decir, solo pueden comenzar con una letra o un subrayado _, y solo pueden contener letras, números o guiones bajos.

![Imagen no cargada](https://i.postimg.cc/HkbDyhRV/11.png)

*La sentencia pass no hace nada. Puede ser utilizada cuando se requiere una sentencia sintácticamente, pero el programa no requiere acción alguna*

![Imagen no cargada](https://i.postimg.cc/br6bLg5n/12.png)

Para crear una instancia (objeto) de esta clase, simplemente haremos lo siguiente:

![Imagen no cargada](https://i.postimg.cc/6qdRxwTd/13.png)

Esto significa que hemos creado un nuevo objeto jorge del tipo Person. Para crear un objeto solo debemos escribir el nombre de la clase, seguido de unos paréntesis.


Podemos identificar de qué clase es jorge, y qué espacio ocupa en la memoria escribiendo: print (jorge). En ese caso, obtendrás algo similar a:

![Imagen no cargada](https://i.postimg.cc/gJ6dJ2V6/14.png)

#### [**Atributos**](https://docs.hektorprofe.net/python/programacion-orientada-a-objetos/atributos-y-metodos/)

Los atributos son como propiedades que queremos añadir a la clase (tipo). Por ejemplo, para nuestra clase Person, vamos a añadir dos atributos: name y school.

![Imagen no cargada](https://i.postimg.cc/qv5sP2rr/15.png)

Ahora, vamos a crear un nuevo objeto del tipo Person con más detalle, completando estos atributos que acabamos de añadir:

![Imagen no cargada](https://i.postimg.cc/qRnWhkwt/16.png)

#### [**Metodos**](https://docs.hektorprofe.net/python/programacion-orientada-a-objetos/atributos-y-metodos/)

Los métodos son cómo funciones en Python, ya que se definen con la palabra clave def y cuentan con el mismo formato que las funciones. En nuestra clase, vamos a definir un método que imprima el nombre (name) y la escuela (school) de una persona (Person).


![Imagen no cargada](https://i.postimg.cc/B6QMs4y9/17.png)

Los métodos son como funciones. Sin embargo, la principal diferencia es que los métodos necesitan tener un argumento llamado self, que se refiere al objeto del método que está siendo llamado (es decir jorge). En una llamada al método, no necesitamos pasar self como un argumento, Python se encargará de eso por nosotros.

Si no ponemos self como argumento en print_name(), Python arrojará un error similar a este:


![Imagen no cargada](https://i.postimg.cc/bJwcMX9d/18.png)


Por supuesto, puedes pasar más de un argumento al método. Vamos a hacer el proceso de imprimir el nombre y la escuela en un solo método.

![Imagen no cargada](https://i.postimg.cc/Pq4NYjqq/19.png)

#### [**Constructores**](https://es.acervolima.com/constructores-en-python/)


La función constructora se utiliza para inicializar todos los atributos de la clase. El nombre de esta función constructora es el mismo que el de la clase. El concepto de función constructora es el mismo en Python, pero el nombre de la función constructora es __init__() para todas las clases. El constructor en Python siempre toma un parámetro, es decir, un puntero al objeto que llama. 

![Imagen no cargada](https://i.postimg.cc/mkRPHgYh/20.png)

Creamos un constructor no parametrizado para la clase Person y creamos un objeto de clase Person en la función main. El constructor fue llamado cuando creamos el objeto con p1 = Person().

#### [**Crear varios constructores**](https://www.iteramos.com/pregunta/26733/multiples-constructores-en-python)


En varios lenguajes de programacion, existe un concepto llamado constructores múltiples donde podemos crear tantos constructores para una sola clase como queramos. Desafortunadamente, no podemos definir varios constructores para una sola clase en Python. Un método general para sortear esta limitación es utilizar un constructor de parámetros predeterminado. Un constructor de parámetros predeterminado es el que asigna automáticamente un valor a sus atributos de clase si no se pasa ningún parámetro al crear el objeto de clase. El constructor de parámetros predeterminado asigna el valor especificado al atributo de clase si se especifica algún valor durante la creación del objeto.


![Imagen no cargada](https://i.postimg.cc/9M3dLT5f/21.png)

Creamos un constructor de parámetros predeterminado en el código anterior especificando el valor predeterminado durante la definición de la función. El constructor de la clase Person toma un nombre de parámetro y lo asigna al parámetro de clase name. El valor predeterminado del nombre del parámetro es Tom. Creamos dos objetos p1 y p2 de la clase Person en la función principal. El objeto p1 no especifica ningún valor durante la inicialización; el objeto p2 pasa Mark como parámetro de constructor. Luego llamamos a la función show() con p1 y p2. La función show() muestra el valor del atributo name. Cuando p1 llama a la función show(), la salida es el valor predeterminado Name = Tom, pero cuando p2 llama a la función show(), la salida es Name = Mark porque especificamos Mark mientras crea el objeto p2.

## Bibliografia

* https://datademia.es/blog/que-es-python
* https://www.akademus.es/blog/programacion/principales-usos-python/
* https://docs.python.org/es/3/tutorial/classes.html#:~:text=Las%20clases%20de%20Python%20proveen,clase%20base%20con%20el%20mismo
* https://docs.hektorprofe.net/python/programacion-orientada-a-objetos/atributos-y-metodos/
* https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/#:~:text=Python%20es%20un%20lenguaje%20orientado%20a%20objetos,-S%C3%AD%2C%20soy%20un&text=Cuando%20creas%20una%20variable%20y,Y%20as%C3%AD%20podr%C3%ADa%20seguir%20indefinidamente.
* https://www.iteramos.com/pregunta/26733/multiples-constructores-en-python