4. Constructores en Python

Los constructores en Python sirven para inicializar valores. El método __init__() sirve para llamar al constructor y siempre se llama cuando se crea el objeto. 
Hay dos tipos de constructores: predeterminados y parametrizados.

Los constructores predeterminados son aquellos que no reciben ningún argumento. Su definición tiene un solo argumento que hace referencia a la instancia construida.
Los constructores parametrizados, muy al contrario, reciben varios argumentos. El primer argumento que toma el constructor es self, que es el que hace referencia a la instancia construida, y luego de este recibe los argumentos que le proporcione el programador. (Greyrat, 2022)

¿Qué es self? ¿Para qué sirve?

La palabra self puede ser tomada como el sinónimo de this, en otros lenguajes.
Cuando llamamos al método no se le debe pasar self, porque el programa “se encarga de hacerlo”. El tipo de dato que puede devolver es: texto, número, fecha, hora, etc.
Se utiliza para hacer referencia al contenido del objeto, y con lo que este esté explícitamente asociado. Además, se puede operar con él en formato condicional, informaciones de herramientas, texto de marcador, la opción Ocultar objeto si, las opciones de Inspector de accesibilidad de Título y Ayuda, en cálculos de definición de campos. (Claris, s.f.)
 
Ilustración 6: Creación del constructor
![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-nahomi2004/assets/130590557/6db06912-122b-44b6-aecf-b3f92e2b0485)
 

Ilustración 7: Imprimir los atributos del objeto
![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-nahomi2004/assets/130590557/635e6fdd-53ff-4aac-9bba-6bb22f993054)


Bibliografía:

Claris. (s.f.). Obtenido de https://help.claris.com/es/pro-help/content/self.html#:~:text=Descripción,aplicar%20a%20los%20distintos%20objetos.

Greyrat, R. (5 de Julio de 2022). Barcelona Geeks. Obtenido de https://barcelonageeks.com/constructores-en-python/
