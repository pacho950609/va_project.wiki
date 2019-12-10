# Retardo de crecimiento Intrauterino

En la presente página se expone las principales características del proyecto, algunas explicaciones clave por parte del cliente, el impacto de las entrevistas y abstracciones por parte del grupo con respecto al problema de conocer el imparto de RCIU durante los últimos años.

## Entrevista 1

De acuerdo a la [entrevista 1](https://github.com/pacho950609/va_project/wiki/Entrevistas) una de las tareas más inquietantes por parte del cliente es: saber como se ha comportado y determinar el impacto del RCIU en los bebés recién nacidos a través de tiempo. Esto surge debido a los constantes cambios y mejoras que se ha tenido por parte de las entidades de salud y los mensajes del cuidado a las futuras mamás.

## Prototipo inicial

[Mock Inicial](/images/MockFinal.png)

Al llevar el mock up inicial y entender las pruebas de usabilidad, obtuvo algunas reglamentaciones prácticas que mejoraron la misma. Estas fueron: descripción de los ejes, colores de las curvas, comprensión de extremos de la gráfica y qué significaba cada una.

De esta se generaron mas pruebas a personas del común, donde es necesario explicar un poco a fondo el tema de la salud que se está llevando a cabo, los datos mostrados y el significado de los mismos.

## Entrevista 2

La [entrevista 2](https://github.com/pacho950609/va_project/wiki/Entrevistas) fue llevada a cabo, donde las variables a ser utilizadas fueron cambiadas y mejoradas según el criterio del cliente. Por lo cual, fue necesario reemplantear el why y verificar que cumpliera con los objetivos de la tarea.

## Replanteamiento

[Primer Viz](/images/FirstViz.png)


## Prtotipo final

## Pasos a seguir

El siguiente planteamiento es la versión final de la visualización. Esta es llevada a cabo después de las charlas, pruebas de usabilidad y descubrimiento de información relevante para el usuario final.

## ¿Cómo estaban los datos?

Para esta tarea, conocer el comportamiento de los datos otorgados por la fundación, se observó el documento de Excel en que las columnas podrían superar las 100 variables. Por lo tanto, se tomé en cuenta Navio con las variables más cercanas a la visualización deseada.

## Limpieza de los datos y renombre

[Clean Data](images/CleanData.JPEG)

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

Para terminar esta sección, cabe resaltar que las tareas han tenido cambios según[las entrevistas](https://github.com/pacho950609/va_project/wiki/Entrevistas) y mejoras dentro de usabilidad y presentación en clase.


## How

## Insights

## Otros

## Enlaces


