# Fenton vs Intergrowth

## Iteraciones

### Inicial

![Iteración 1 Fenton vs Intergrowth](images/iteracion1Fenton.png)

### Final

![Iteración final Fenton vs Intergrowth](images/finalFenton.png)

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


