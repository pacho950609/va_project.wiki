# Retardo de crecimiento Intrauterino

En la presente página se expone las principales características del proyecto, algunas explicaciones clave por parte del cliente, el impacto de las entrevistas y abstracciones por parte del grupo con respecto al problema de conocer el imparto de RCIU durante los últimos años.

## Entrevista 1

De acuerdo a la [entrevista 1](https://github.com/pacho950609/va_project/wiki/Entrevistas) una de las tareas más inquietantes por parte del cliente es: saber como se ha comportado y determinar el impacto del RCIU en los bebés recién nacidos a través de tiempo. Esto surge debido a los constantes cambios y mejoras que se ha tenido por parte de las entidades de salud y los mensajes del cuidado a las futuras mamás.

## Prototipo inicial

![Mock Inicial](images/MockFinal.png)

Al llevar el mock up inicial y entender las pruebas de usabilidad, obtuvo algunas reglamentaciones prácticas que mejoraron la misma. Estas fueron: descripción de los ejes, colores de las curvas, comprensión de extremos de la gráfica y qué significaba cada una.

De esta se generaron mas pruebas a personas del común, donde es necesario explicar un poco a fondo el tema de la salud que se está llevando a cabo, los datos mostrados y el significado de los mismos.

## Entrevista 2

La [entrevista 2](https://github.com/pacho950609/va_project/wiki/Entrevistas) fue llevada a cabo, donde las variables a ser utilizadas fueron cambiadas y mejoradas según el criterio del cliente. Por lo cual, fue necesario reemplantear el why y verificar que cumpliera con los objetivos de la tarea.

## Replanteamiento

![Primer Viz](images/FirstViz.png)

La primera tarea fue resuelta, donde se encontraron algunos outliers dentro de la gráfica y, como fue deductivo, la fundación Canguro podría tener mayor números de bebés prematuros en su programa, más no intuir si realmente aumentó o disminuyó. Por lo que el consejo fue utilizar una visualización de análisis más concreta: boxplot.

## Planteamiento final

![BoxPlot](images/Boxplot.png)

El prototipo final cambió, debido a que es más acertada la posición de un boxplot que permite, por medio de sus cuartiles y mediana, determinar verdaderamente si hay o no una disminución de los niños nacidos con RCIU, más cuando el cliente justifica que desde el 2009, existe un mes más de receso para la madre y la lactancia.

Por otra parte, el cliente especifica su interés de conocer este impacto por el sexo del recién nacido:

![](images/PorSexo.png)

Nota: se eliminaron los datos nulos y un tercer valor del sexo llamado ambiguo. Este comenzó a registrarse desde el año 2016.

Por ultimo, el nivel de escolaridad de los padres, de las visualizaciones anteriores, desarrolló de la siguiente manera:

![](images/EducacionPadres.png)

## Pasos a seguir

El siguiente planteamiento es la versión final de la visualización. Esta es llevada a cabo después de las charlas, pruebas de usabilidad y descubrimiento de información relevante para el usuario final.

## ¿Cómo estaban los datos?

Para esta tarea, conocer el comportamiento de los datos otorgados por la fundación, se observó el documento de Excel en que las columnas podrían superar las 100 variables. Por lo tanto, se tomé en cuenta Navio con las variables más cercanas a la visualización deseada.

## Limpieza de los datos y renombre

![Clean Data](images/CleanData.jpg)

Con este primer plano de la data, se procede a eliminar columnas irrelevantes para las tareas que se plantearán a continuación.

Existen datos null que dificultarían el proceso de la visualización al no aportar un valor significatovo, por ende, se consultó al cliente en la [entrevista 2](https://github.com/pacho950609/va_project/wiki/Entrevistas) donde estuvo de acuerdo en omitirlos.

## What
La base de datos de la fundación Canguro ha pasado por varias tecnologías desde el año 1997 hasta el 2018; durante estos años se han cambiado, editado y derivados con el propósito de ser más asertivos a la hora de mostrar resultados en sus conferencias. Los usuarios manifiestan el interés de encontrar resultados desde el año 1994 y se establece, como primera opción, obtener toda esta cantidad de registros en formato Excel. Pero al final, la base de datos entregada solo está compuesta por los años 2006 a 2018. 

Con base en lo anterior, se establece que el conjunto de datos proviene de una **tabla**, con registros de tiempo (timestamp), lo que permite concluir como: **datos temporales**.

Asimismo, se definen las variables a trabajar como:

Las variables establecidas dentro de la entrevista y que son de interés de analizar para nuestros usuarios son:


* Categóricas
   o Sexo del bebé
   
* Ordenadas: Ordinal

   o Educación de los padres. -> Secuencial

* Ordenadas: Cuantitativas

   o Peso -> Secuencial.

   o Talla (estatura) -> Secuencial.

   o PC (perímetro cefálico) -> Secuencial.

   o Retardo de crecimiento intrauterino -> Secuencial.

   o Años -> divergent.

## Why

Escrito en términos de tamara, se declaró como verbo y sustantivos (abstracción del problema). Asimismo, está planeada con base en el impacto que desea ver el usuario con respecto al retardo de crecimiento intrauterino en los años, sexo del bebé y según la condición de los padres.

**T1 (Present, Distribution)** presentar la distribución (impacto) del retardo crecimiento intrauterino por periodos de tiempo (semanas). 

**T1.1 (Compare, Trends).** Comparar el retardo de crecimiento intrauterino dependiendo del sexo y su tendencia a través de cierto periodo de tiempo.

**T1.2 (Browse, Correlation)**. Buscar la cantidad de bebes con problemas de menor peso y su relación con la situación actual de la madre (educación).

Para terminar esta sección, cabe resaltar que las tareas han tenido cambios según [las entrevistas](https://github.com/pacho950609/va_project/wiki/Entrevistas) y mejoras dentro de usabilidad y presentación en clase.


## How
Este how fue una combinación de estrategias para mostrar la mediana que se presenta dentro de los datos y cómo el BoxPlot genera una ayuda pertinente con respecto a la distribución de los niños recién nacidos (eje Y) y el año en que se presentó (eje X). Esto permite hacer uso de los canales más efectivos, junto a la combinación de color en las marcas (puntos) y el ccolor del boxplot (tarea 1). 

Linechart: perfecto para hacer las comparaciones y el desarrollo de la tarea 2, en que el canal X vuelve a ejercer la función de representar el tiempo, el eje Y la cantidad de RCIU, pero con la diferencia de no hacer una distribución, sino una comparación directa. Las marcas indicas las principales interelaciones de los datos y son diferenciadas por la variable categórica del sexo (un color rosado para las niñas y otro azul para los niños).

HeatMap: Finalmente, con el propósito de cuantificar la variables de RCIU, junto a la formación de los padres (categórica) a través del tiempo minimo y máximo de los datos (años eje Y) se utilizó un heatmap. Donde la mayor intensidad del color (hue) permite encontrar factores puntuales y distribuciones conjuntas en la educación del padre, la madre y los neonatos (tarea 3).

## Insights

1. Aunque los esfuerzos de la fundación y el avance tecnológico y de infraestructura de las principales entidades de salud, se puede observar de la tarea 1, el comportamiento de menor a mayor cantidad de niños con RCIU. Esto es demostrado gracias a la mediana que se observa en los BoxPlot, en que el año 2015 a 2018, hay un desplazamiento de la mediana hacia la parte superior. Esto quiere decir que más del 50 % de los datos se encuentran másde la mitad, traduciendo en que hay mayor cantidad de niños con RCIU. Esta afirmación contrasta a la primera hipótesis del cliente, pero también fundamenta la ley en que el estado 
incluyó mayor cantidad de niños prematuros en la fundación y por ende el RCIU aumentó (preguntado y argumentado 
por la doctora).

2. Las niñas presentan un mayor índice de RCIU dentro de los últimos años, lo cual hace pertinente dar un poco más de cuidado a las niñas que están por nacer.

3. Desde el ámbito familiar, la educación de los padres parece tener una fuerte determinación de RCIU en su aumento. Para la tarea a implementar, se muestra un aumento en el nivel de escolaridad secundaria, pero que ha disminuido en los que obtienen una educación de nivel superior. Lo anterior permite concluir, a nivel muy general, que a mayor nivel educativo de las personas, hay un decremento de 
RCIU de forma significativa. Se resalta esta conclusión de manera muy general, debido a que se debe contrastar 
con otras variables como edad y situación económica.

### Creado y editado por: [Gonzalo Linares Navarro](https://twitter.com/Dragonzer)
