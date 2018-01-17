Fecha: 17-01-2018

## DESARROLLO:
La recursividad permite que un bloque de intrucciones se ejecute un cierto número de veces, es decir realiza una llamada a una función de ella misma, evitando de esa manera el uso de bucles y otros iteradores, una solución recursiva es, normalmente, menos eficiente en términos de tiempo de computadora.

Los métodos recursivos se pueden usar en cualquier situación en la que la solución puede ser expresada como una sucesión de pasos o transformaciones gobernadas por un conjunto de reglas claramente definidas.

Hay muchos algoritmos que sólo se resuelven con recursividad, o al menos cuya resolución más directa y elegante está basada en realizar funciones recursivas, que se llamen a si mismas para obtener el resultado final. Por ejemplo el recorrido de diversas estructuras de datos, como las de tipo árbol, siempre se acostumbran a realizar de manera recursiva, para poder estar seguros de que pasamos por todas las ramas del árbol.

En la recursividad consta de 2 partes:
- Base:
Es la última instancia que obtiene un método recursivo permitiéndole a este ser infinito. Para que un definición recursiva este completamente identificada es necesario tener un componente base que se calcule sin recursividad.

- Regla recursiva: 
Las estructuras de control que se pueden formar combinando de manera válida la secuenciación iteración condicional y selección también son válidos.

Tipos:
- Directa: Cuando un subprograma se llama a si mismo una o mas veces directamente.
- Indirecta: Cuando se definen una serie de subprogramas usándose unos a otros.

Para medir la eficacia de un algoritmo recursivo se tienen en cuenta tres factores:
- Tiempo de ejecución
- Uso de memoria
- Legibilidad y facilidad de comprensión
Como se dijo antes, las soluciones recursivas suelen ser más lentas que las iterativas por el tiempo empleado en la gestión de las sucesivas llamadas a los métodos. Además consumen más memoria ya que se deben guardar los contextos de ejecución de cada método que se llama.

A pesar de estos inconvenientes, en ciertos problemas, la recursividad conduce a soluciones que son mucho más fáciles de leer y comprender que su correspondiente solución iterativa. En estos casos una mayor claridad del algoritmo puede compensar el coste en tiempo y en ocupación de memoria.

## CONCLUSIONES Y RECOMENDACIONES
Se puede concluir que la recursividad es una técnica muy importante en la resolución de problemas y en la programación.
Su principal ventaja es la simplicidad de comprensión y su gran potencia, favoreciendo la resolución de problemas de manera natural, sencilla y elegante; y facilidad para comprobar y convencerse de que la solución del problema es correcta.
El inconveniente es la ineficiencia tanto en tiempo como en memoria, dado que para permitir su uso es necesario transformar el programa recursivo en otro iterativo, que utiliza bucles y pilas para almacenar las variables.

## BIBLIOGRAFÍA
https://es.slideshare.net/DigitalXlien/recursividad-en-poo-java
http://instintologico.com/introduccion-a-la-recursividad/
http://algoritmicayaracuy.blogspot.com/2009/11/recursividad.html
https://desarrolloweb.com/articulos/funciones-recursivas-recursividad.html
http://puntocomnoesunlenguaje.blogspot.com/2012/04/recursividad-en-java.html
http://exa.unne.edu.ar/informatica/programacion1/public_html/archivos/recursividad_1.pdf

## ANEXOS
![](http://www.monografias.com/trabajos104/programacion-recursividad/img11.png)
![](https://www.google.com.ec/search?biw=1366&bih=662&tbm=isch&sa=1&ei=2NdeWuLEJoa3zwKb8YTgBg&q=recursividad+programacion&oq=recursividad+pro&gs_l=psy-ab.3.0.0j0i24k1l9.48.342.0.1950.3.3.0.0.0.0.298.298.2-1.1.0....0...1c.1.64.psy-ab..2.1.298....0.7opNo2x3VDE#imgdii=cDdQDdvkhhp8xM:&imgrc=847W1xWQ24rqQM:)