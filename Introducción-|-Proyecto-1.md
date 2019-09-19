----
**Descripción del Problema:**

----

> Los componentes básicos ofrecidos por este sistema son:
> 
> ![](https://github.com/SkyHunter2099/TEC-Portafolio_Algoritmos_y_Estructuras_de_Datos_I/blob/master/Project%20%231%20Circuit%20Designer/src/Images/Componentes.png)

La aplicación permite al usuario arrastrar y conectar las compuertas disponibles. La salida de una compuerta se puede convertir en la entrada de otra. Es decir, las compuertas sse pueden interconectar entre sí.

Las entradas se etiquetan con una i<número> y las salidas con una o<número>. Todas las líneas deberántener asociado un color aleatorio. Una vez terminado el sistema podrá calcular la tabla de verdad delcircuito y decir cuál sería el resultado que enviará con determinadas entradas.

El modelo creado por el usuario, puede guardarse como un nuevo componente en la paleta de compuertas de la aplicación. El programa debe ser capaz de realizar la simulación de la salida para una determinada entrada. El usuario insertar los valores para las entradas y se calcula el resultado que daría el circuito.

> A continuación se presenta un ejemplo de un circuito lógico y su respectiva tabla de verdad.
> 
> ![](https://github.com/SkyHunter2099/TEC-Portafolio_Algoritmos_y_Estructuras_de_Datos_I/blob/master/Project%20%231%20Circuit%20Designer/src/Images/Fig1.png) 
> 
> Fig. 1. Esquema lógico de un sumador medio (half adder)
> 
> ![](https://github.com/SkyHunter2099/TEC-Portafolio_Algoritmos_y_Estructuras_de_Datos_I/blob/master/Project%20%231%20Circuit%20Designer/src/Images/Fig2.png)
> 
> Fig 2.  Tabla de verdad del circuito anterior
> 
> A continuación se muestra un esquema general de la aplicación por construir:
> 
> ![](https://github.com/SkyHunter2099/TEC-Portafolio_Algoritmos_y_Estructuras_de_Datos_I/blob/master/Project%20%231%20Circuit%20Designer/src/Images/Esquema1.png)

Para representar el estado del circuito en memoria, el estudiante debe diseñar una lista que permita representar las compuertas y sus interconexiones. Es decir, conforme se agregan compuertas al diseño, se agrega un nuevo nodo en una lista. Dicho nodo puede tener uno o más enlaces a otros 





