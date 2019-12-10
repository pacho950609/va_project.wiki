# Impacto Factores Familiares
Este post presenta el contexto, características y solución a la tarea requerida de conocer el posible impacto que tengan los factores socioeconómicos de los padres en el retardo a nivel psicométrico, neurológico y de coeficiente intelectual.

## Iteración 1

### Entrevista 1
Se tuvo el primer encuentro con la doctora Nathalie Charpak, directora de la [Fundación Canguro](https://fundacioncanguro.co/), en esta [reunión](https://github.com/pacho950609/va_project/wiki/Entrevistas) se nos manifiesta la necesidad de evaluar el impacto entre diversos factores familiares de un bebé, tales como peso y talla de los padres, ingreso percápita, nutrición familiar, consumo de alcohol o sustancias psicoactivas, y el retardo en psicometría y neurología del bebé luego de nacer. Estos datos son tomados a los 6 y 12 meses.

### What 

#### Dataset

El dataset recibido es una tabla con registros de tiempo (timestamp), lo que permite concluir como: una tabla temporal.

#### Variables
* Categóricas: 
  * Sexo del bebé
* Ordenadas: 
  * Ordinal
    * Educación de los padres. -> Secuencial 
  * Cuantitativa
    * Peso -> Secuencial
    * Talla (estatura) -> Secuencial 
    * Retardo de crecimiento intrauterino -> Secuencial
    * Coeficiente Neuro-desarrollo -> Secuencial
    * Evaluación psicométrica -> Secuencial
    * Meses -> Secuencial

### Why

 #### T3 __(Compare, Correlation)__ __Comparar__ la __relación__ entre el retardo de crecimiento del bebé al momento de la entrada a Canguro y la psicometría y neurología de este al año de nacido 

##### T3.1  __(Identify, Features)__ __Identificar__ los __pacientes__ con deficiencias neuronlógicas y Psicométricas al finalizar el programa Canguro 

##### T3.2 __(Summarize, trends)__  __Resumir__ los pacientes con retardo de crecimiento intrauterino y extrauterino y su __tendencia_ a desarrollar deficiencias neurológicas y psicométricas al finalizar el programa Canguro 

### How

* Marcas: Lineas, puntos 

* Canales: 
  * Posición espacial (eje X): Fecha. Express 
  * Posición espacial (eje Y): Examen neurológico. Express 
  * Saturación: Retardo de crecimiento. Express 
  * Interacciones:  
    * Selección de variables: Cambiara la posición espacial en el eje Y a: 
    * Examen psicométrico. Express 
    * Coeficiente intelectual: Express 
    * Filtrar: De acuerdo a la selección de variables (Tipo alimentación, escolaridad de los padres, edad de los padres) Se ocultarán o mostrarán los datos. 

![Mock Inicial Tarea 3](images/Mock1Tarea3.png)

## Iteración 2

### Entrevista 2

En el segundo [encuentro](https://github.com/pacho950609/va_project/wiki/Entrevistas) con la doctora Nathalie Charpak, nos mnifiesta que se deberían ampliar las variables con las cuales analizar el impacto, incluyendo los factores de contexto de la familia del bebé. Por esta razón, se debe replantear el what para la tarea.

Por otra parte, con el Mock entregado en esta entrevista, el grupo nota fallas de este a nivel de diseño con el número de datos, ya que con el volumen de registros que tiene el dataset, la visualización planteada presentaría problemas de oclusión, por lo que se debe cambiar el how para la tarea.

### Datos recibidos

Luego de la entrevista y la entrega de una nueva versión del dataset, el grupo encuentra que este cuenta con más de 200 variables, además, se tiene una considerable cantidad de registros con datos nulos. Se tiene entonces una tabla de más de 200 columnas con un aporximado de 10000 registros.

### Limpieza de datos

Se procede entonces a limpiar la tabla con el fin de reducir el número de variables y registros para completar a cablaidad la tarea. Se reduce el número de variables a 57, incluyendo los factores socioeconómicos de relevancia, los resultados de los examenes psicométricos, neurológicos y de coeficiente intelectual y la curva LubchencoFenton. 

En segundo lugar, se filtran los registros cuyos valores de los exámenes realizados son nulos, ya que estos datos son cruciales para la visualiación. 

Como resultado, se tiene una tabla temporal de 57 variables con un aporximado de 5000 registros, con algunos datos nulos en ciertos factores socioeconómicos de la familia, pero con los resultados de los examenes realizados completos.

### What 

#### Dataset

El dataset recibido es una tabla con registros de tiempo (timestamp), lo que permite concluir como: una tabla temporal.

#### Variables
* Categóricas: 
  * Embarazo Múltiple
  * Situación de Pareja
  * Tipo de Vivienda
  * Situacion Laboral de la Madre
  * Situacion Laboral del Padre
  * Embarazo Deseado
  * ¿Recibió Ayuda en Casa el Primer Mes?
  * ¿Fue Hospitalizada durante el Embarazo?
  * rh Madre
  * ¿Madre Consumió Alcohol Durante el Embarazo?
  * ¿Madre Consumió Drogas Durante el Embarazo?
  * ¿Madre Fumó Durante el Embarazo?
  * Infección Urinaria
  * Rubeola
  * Toxoplasmosis
  * Sífilis
  * HIV
  * Malaria
  * Hepatitis B
  * Medicamentos Consumidos Durante el Embarazo
  * Lugar de Nacimiento
  * Sexo del Bebé
  * Convulsiones
  * ¿Madre Desea Amamantar?
  
* Ordenadas: 
  * Ordinal
    * Escolaridad de la Madre _(Secuencial)_
    * Escolaridad del Padre _(Secuencial)_
    * Distancia Vivienda en Transporte _(Secuencial)_
    * Nutricion Familiar _(Secuencial)_
    * LubchencoFenton _(Secuencial)_
    * Examen Neurológico 3m _(Secuencial)_
    * Examen Neurológico 6m _(Secuencial)_
    * Examen Neurológico 9m _(Secuencial)_
    * Examen Neurológico 12m _(Secuencial)_
    * Retraso Psicomotor 6m _(Secuencial)_
    * Retraso Psicomotor 12m _(Secuencial)_
    
  * Cuantitativa
    * Ingreso Mensual del Hogar _(Secuencial)_
    * Número de Personas en el Hogar _(Secuencial)_
    * Número de Menores de 5 Años en el Hogar _(Secuencial)_
    * Hasta qué Mes Trabajó en Embarazo _(Secuencial)_
    * Edad de la Madre _(Secuencial)_
    * Peso de la Madre _(Secuencial)_
    * Talla de la Madre _(Secuencial)_
    * Peso del Padre _(Secuencial)_
    * Talla del Padre _(Secuencial)_
    * Número de Embarazos _(Secuencial)_
    * Número de Partos _(Secuencial)_
    * Número de Cesáreas _(Secuencial)_
    * Número de Embarazos Ectópicos _(Secuencial)_
    * Número de Partos de Prematuros _(Secuencial)_
    * Número de Partos de Mortinatos _(Secuencial)_
    * Número de Controles Prenatales _(Secuencial)_
    * Mes de inicio de control Prenatal _(Secuencial)_
    * Percápita _(Secuencial)_
    * Puntaje Examen Psicomotor 6m _(Secuencial)_
    * Puntaje Examen Psicomotor 12m _(Secuencial)_
    * Coeficiente Intelectual 6m _(Secuencial)_
    * Coeficiente Intelectual 12m _(Secuencial)_

### Why

 #### T3 __(Compare, Correlation)__ __Comparar__ la __relación__ entre diferentes factores socioeconómicos de los padres y la psicometría y neurología del bebé a los 6 y 12 meses de nacido 

##### T3.1  __(Identify, Features)__ __Identificar__ los __factores socioeconómicos__ que inciden en la y la psicometría y neurología del bebé a los 6 y 12 meses de nacido 

##### T3.2 __(Summarize, trends)__  __Resumir__ los pacientes con retardo de crecimiento intrauterino y extrauterino y su __tendencia_ a desarrollar deficiencias neurológicas y psicométricas al finalizar el programa Canguro 

### How

* Marcas:  puntos 

* Canales: 
  * Posición espacial Alineada _(eje X),(Canal de magnitud)_: Resultado del examen. Express 
  * Hue _(Canal de identidad)_: Factor socioeconómico. Separate,order and align
  * Reducción de Items: Filtrado de acuerdo al factor socioeconómico que seleccione el usuario.
  * Juxtaposición de vistas: mismo encoding _(GroupPlot)_, datos diferentes _(Resultado de exámenes)_ __(SMALL MULTIPLES)__
  * Navegación:  
    * Selección de un punto: se muestran los puntos que comparten la misma categoría del examen. se muestran datos adicionales a través de un tooltip
![Mock Final Tarea 3](images/Mock2Tarea3.png)