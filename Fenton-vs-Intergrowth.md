# Fenton vs Intergrowth

## Iteraciones

### Inicial

![Iteración 1 Fenton vs Intergrowth](images/iteracion1Fenton.png)

### Resultados prueba de  usabilidad

1. Al hacer la propuesta inicial se pensaba que se tenían los pesos de los bebés desde la semana 22, sin embargo, al recibir los datos y reunirse con el usuario surgió que solo se tiene el peso al nacer y el peso de la semana en que entran el programa. Por lo anterior para el modismo utilizado en la imagen 1 no hay continuidad ni relación entre las semanas, por lo tanto, no se utilizará line chart y se reemplazará por un bar chart. 

2. Se desea poder distinguir la información de los bebés que son prematuros y los que no (Son considerados prematuros los que nacen antes de la semana 37). Por lo anterior se agregará un filtro al primer modismo que permite ver únicamente la información inferior a la semana 37 (prematuro) o la información a partir de la semana 37. 

3. No se es claro que es cada una de las curvas utilizadas y porque se utiliza el percentil 10 en el segundo modismo. Por lo anterior, se agrega un párrafo introductorio de la definición de cada una de las curvas. Adicionalmente se añadirá la explicación de porque se utiliza el percentil 10 para determinar si una persona tiene problemas de crecimiento o no.  

4. No es claro que las personas a la izquierda de la marca de percentil en el segundo modismo presentan problemas de crecimiento. Por lo anterior, se adicionará una interacción “hover” en el segundo modismo que al pararse en cualquier punto a la izquierda de la marca del percentil 10 se especificara que son personas con problemas de crecimiento, por otro lado, al pararme en cualquier punto de la derecha del percentil 10 se especificará que son personas sin problemas de crecimiento. Finalmente, al pararme en cualquier persona entre las dos marcas de percentil se especificará que son personas que tienen problema de crecimiento únicamente para una curva. 

5. Se descarta la idea de utilizar peso y talla para validar si una persona tiene problemas de crecimiento por experticia del cliente. Se utilizará únicamente peso. 

### Final

![Iteración final Fenton vs Intergrowth](images/finalFenton.png)

## Limpieza Datos

Para la limpieza de datos se hicieron principalmente 2 cosas

1. Ignorar las datos de las personas que tenían menor peso en la entrada al programa que al nacer. Esto debido a que implica que la medición del peso al nacer estuvo mal realizada

2. Ignorar los datos de las personas que no tenían registrado peso al nacer o edad gestacional 


## What

Para las tareas de comparación de la curva Fenton e Intergrowth la fundación canguro cuenta con una base de datos tipo tabla. Donde cada fila representa las características de una persona que ha ingresado en la fundación. Entre los atributos encontramos género, peso al nacer y edad gestacional.

Genero -> Categorico 

Peso al nacer -> Ordenado cuantitativo y secuencial

Edad gestacional -> Ordenado cuantitativo y secuencial

## Why

(Compare, Distribution) Comparar la distribución de las curvas Intergrowth-21 y Fenton-2013

(Present, Distribution) Presentar la distribución de los pesos al nacer de los bebés por edad gestacional 
	
(Present, Distribution) Presentar la distribución del número de personas con problemas de crecimiento por edad gestacional en base a la curva Fenton e Intergrowth

## How

Con el fin de comparar las curvas Intergrowth-21 y Fenton-2013 se utilizarán principalmente 2 modismos. El primero es un bar chart con eje express tanto en “x” que corresponde a la semana de gestación como en “y” que corresponde a la cantidad de personas con problemas de crecimiento. La marca utilizada son puntos y el canal utilizado es posición. Este modismo ayudará al usuario a poder identificar la cantidad de bebés con problemas de crecimiento sea usando la curva Fenton o Intergrowth tanto en niños como para niñas. 
 
El segundo modismo utilizado cuenta únicamente con el eje “x” el cual es express y representa el peso de un bebé en una semana dada de gestación. Este modismo es utilizado para identificar la distribución de todo el grupo de niños en una semana dada. La marca utilizada es punto y el canal es de posición. En este modismo se tendrán dos líneas verticales que representan el percentil 10 tanto de la curva Fenton como de la intergrowth, esto debido a que personas ubicadas detrás de estas líneas representan a una persona con problemas de crecimiento para la curva. Adicionalmente, personas ubicadas entre estas dos líneas representan a personas que son consideradas con problemas de crecimiento para una curva, pero no para la otra.  
 
La interacción utilizada para estos modismos es principalmente un onclick para el eje “x” del primer modismo el cual será el input de semana de gestación para el segundo modismo que se recalculara en tiempo real. Adicionalmente, en el segundo modismo se podrá hacer click sobre cualquier punto para ver más información del bebe. 

## Insights

1. Para los bebés de género masculino no existe una diferencia entre que curva utilizar para semanas de gestacion entre 34 y 41

2. Para los bebés de género femenino en general se tienen resultados muy diferentes dependiendo de que curva se utiliza para determinar si tienen problemas de crecimiento o no


