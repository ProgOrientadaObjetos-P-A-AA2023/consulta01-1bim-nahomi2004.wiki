1. Clases en Python

Definición:

Las clases proveen una forma de empaquetar datos y funcionalidad juntos. Al crear una nueva clase, se crea un nuevo tipo de objeto, permitiendo crear nuevas instancias de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado. (Python Software Foundation, 2023)

¿Cómo funcionan?

La definición de una clase comienza con la palabra class, siguiéndole el nombre de la clase, que se lo conoce también como identificador. Hay que tener en cuenta que siguen las reglas de que solo pueden tener número, letras y un guion bajo, además que solo puede comenzar con el guion bajo o letras. También aclarar que la guía de estilo para la programación en Python, recomienda que las clases estén capitalizadas. 
Otro punto a tener en cuenta es el uso de la sentencia pass que, aunque no hace nada, ayuda a evitar futuros errores en ciclos, métodos, clases o sus atributos. (Ali, 2016)

Python Pass: ¿Qué es? ¿Cómo funciona?

Python pass funciona como un marcador de posición sin ninguna función básica adicional. Evita problemas en Python puesto que, se lo suele utilizar para aquellas partes del cuerpo del código vacías que más adelante serán sustituidas por una función real.
El programa no es como si ignorara la sentencia pass, más bien esta le dice al programa que omita esa línea incompleta y que siga ejecutando las demás sin interrupciones. 

Hay veces en las que se suele combinar con otras sentencias, todo depende del contexto del programa.
Aun así, se debe tener en consideración que hay momentos donde su uso es innecesarios, y que al ponerlo el programa se vuelve más largo y complicado. En otras palabras, solo de debe utilizar en aquellos casos donde la no utilización de este de error en el programa. (IONOS, 2023)
 
Ilustración 1: Primera clase en Python
![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-nahomi2004/assets/130590557/b008adbb-7141-4778-b5bd-9f8237d03c27)

2. Métodos en Python

Los métodos en Python son las acciones o funciones que realizará el objeto. Sin embargo, este lenguaje tiene una característica especial, y es que el objeto es el primer argumento que es pasado a la función.

Para entenderlo mejor, tenemos una clase llamada: MyClass 

Esta tiene un objeto llamado x, y llamamos una función llamada f. Para llamar a la función se utilizaría: MyClass.f(x) 

Esto es equivalente a llamar a la función de la siguiente forma: x.f()

Esto se debe a que el objeto del método es insertado antes que el primer argumento. (Python Software Foundation, 2023)

Los métodos son como funciones en Python, pues tienen el mismo formato, además se definen con la palabra clave def. La diferencia con las funciones es que los métodos necesitan convenientemente un argumento llamado self, si no ponemos este argumento Python nos arrojará un error.

La palabra self sirve para que, al llamar al método el primer argumento que este reciba sea el objeto mismo. Esto lo se explicará más adelante. 

Ilustración 2: Clase AutosClasicos
![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-nahomi2004/assets/130590557/08600e69-6717-45ea-82c4-37c9cb051980)

Ilustración 3: Run Class AutosClasicos
![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-nahomi2004/assets/130590557/3a2bf887-2ef6-4b62-9fcf-51aeeb743bd2)


Bibliografía:

Ali, A.-R. (25 de Febrero de 2016). envatotuts. Obtenido de https://code.tutsplus.com/tutorials/a-smooth-refresher-on-pythons-classes-and-objects--cms-25598

Python Software Foundation. (16 de Mayo de 2023). Obtenido de https://docs.python.org/es/3/tutorial/classes.html

IONOS. (9 de Febrero de 2023). Obtenido de https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/python-pass/#:~:text=Python%20pass%20es%20un%20marcador,La%20sentencia%20conserva%20la%20sintaxis.