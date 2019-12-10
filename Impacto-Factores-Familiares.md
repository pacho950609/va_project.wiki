# Impacto Factores Familiares
Este post presenta el contexto, características y solución a la tarea requerida de conocer el posible impacto que tengan los factores socioeconómicos de los padres en el retardo a nivel psicométrico, neurológico y de coeficiente intelectual.
## Entrevista 1
Se tuvo el primer encuentro con la doctora Nathalie Charpak, directora de la [Fundación Canguro](https://fundacioncanguro.co/), en esta [reunión](https://github.com/pacho950609/va_project/wiki/Entrevistas) se nos manifiesta la necesidad de evaluar el impacto entre diversos factores familiares de un bebé, tales como peso y talla de los padres, ingreso percápita, nutrición familiar, consumo de alcohol o sustancias psicoactivas, y el retardo en psicometría y neurología del bebé luego de nacer. Estos datos son tomados a los 6 y 12 meses.

## Iteración 1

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

