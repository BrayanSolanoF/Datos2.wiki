**Manejo de memoria**
***


`Sistema Operativo`
* Principales funciones del sistema operativo.
* Software 
* El sistema operativo se puede ver como el nivel top del hardware
* Algunas características pueden ser:

-Provee un API para desarrolladores que abstrae los recursos
-Maneja todos los recursos de la maquina
-Gestiona los procesos
-Gestiona la memoria 
-Gestiona archivos y el disco

* Existen diferentes esquemas o enfoques de como manejar la memoria:
-Multiprogramación 
-Memoria Virtual 

* El manejo de memoria es parte del sistema operativo

* Address spaces: Esto significa que cada programa obtiene una sección de la memoria para el mismo.
 -Base y registros limitados
 -Re localización dinamica
 -Intercambio de multiprogramación 

**Jerarquia de memoria**
* -Registros: Rápidos pero limitado
* -Cache: Espacio limitado
* -Memoria principal
* -Disco Magnetico: CD-ROM, CD-RW,  DVD-RW, DVD-RAM
* -Lectores 
* -Discos Externos
* -Cintas Magnéticas: No se usan solo en centros antiguos.

`CPU`
Transfiere palabras hacia el Cache y viceversa, luego el Cache transfiere bloques hacia memoria principal y viceversa

`Multiprogramación`
Técnica por la que dos o más procesos pueden alojarse en la memoria principal y ser ejecutados concurrentemente por el procesador o CPU.

`Virtual Memory`
* Cada programa tiene su espacio de memoria 
* Cuando los datos no se encuentran en la memoria fisica se da un fallo de pagina de memoria fisica 
* Un programa en ejecución tiene una estructura bien conocida para su memoria 

**Stack**

* Seccion de la memoria que se comporta de acuerdo al LIFO(Last in first out)
* Esta compuesta de un conjunto de una serie de frames y cada frame es una llamada a la función 
* Cuando una función es llamada una nueva serie de frames es insertada en la pila 
* Cada stack de frames contiene al menos los siguientes elementos:> 
* Espacio de almacenaje para variables automáticas () para la nueva función llamada
* Los argumentos o parámetros de la llamada de función 

* La pila maneja la memoria
* Cuando una pila frame se saca de la pila todo el almacenamiento es liberado 

`Heap `

* Es una seccion de un proceso de memoria layout
* No se administra automáticamente 
> Yo como programador debo manejar el heap para:
* Asignar memoria 
* Desasignar memoria/Liberar memoria 
* Reasignar memoria 

`Como interactuar con heap:`

> El lenguaje de Programación provee un API para esto, por ejemplo en C usted tiene:
* MALLOC: Asigna un solo bloquepara demandar memoria 
* CALLOC
* REALLOC
* FREE: Liberar memoria 

* Cuando se utiliza Heap debemos tener en cuenta que se debe liberar memoria 

**Ventajas y desventajas de ambos:**

>  -Usar heap si:
* Necesito almacenar grandes bloques de memoria
* Necesito mantener una variable por cierto tiempo
* Necesito crear una estructura que crezca dinamicamente 

> -Usar Stack si:

* Necesito solo variables pequeñas o de tipos bien conocidos
* Y se que las variables no van a crecer dinámicamente



**Punteros**

* Almacena una referencia hacia algo, ese algo puede ser una variable(posición en memoria)

* Un puntero no guarda un valor, solo señala ese valor

* Guarda una referencia hacia otro valor.Esto almacena la dirección de memoria de un valor en memoria.

> Un puntero en C/C++ es un tipo de Dato especial:
* int*
* double*
* char*

* Cuando un puntero es declarado la memoria es asignada para el mismo.

* Cualquier puntero toma la misma cantidad de espacio que un entero

* Especificar un tipo para el puntero es dar como una insinuación de el tipo de dato que es apuntado

* Un puntero es normalmente usado para tratar con variables en heap pero también puede ser usado en stack

* Para asignar un valor de un puntero, necesito usar el operador &

* Para obtener el valor apuntado por el puntero se usa el operador *


**Void o punto generico**
***


> Que es un puntero?

Un puntero es una variable la cual almacena la dirección de otra variable

_Por ejemplo:_

Queremos hacer un puntero llamado *ptr el cual va a apuntar a demo

* int demo;
* int *ptr;

* *ptr =&demo; // Ahora ptr apunta a demo

El puntero *ptr se hace de tipo entero (int) debido a que ptr va a apuntar hacia un dato (variable) de tipo entero

Ahora si queremos hacer otra variable de tipo entero

* int var;

* *ptr = &var; // Ahora ptr apunta hacia var

Entonces ptr va a poder apuntar ya que es el mismo tipo de dato

Sin embargo si hacemos una variable de tipo float

* float gp;

* *ptr = &gp; // No es permitido ya que los tipo de datos son diferentes 



**Pero Void Pointer es una excepción**
***


_Veamos un ejemplo de código:_

#include<iostream>
int main()
{
int data = 50;        
int *int_ptr;         
void *void_ptr;              
void_ptr =&data;             
int_ptr =(*int)void_ptr;  
cout<<*int_ptr;           
return 0;                  
}                     


> Nota: tanto int_ptr como void_ptr son ambos punteros y ambos pueden apuntar hacia 50 que es la variable data de tipo entero.
Por lo tanto vemos como un puntero de tipo void apunta hacia una variable de tipo int
int_ptr =(*int)void_ptr; En esta linea vemos como un puntero de tipo entero(int_ptr) apunta a un valor en el pu-
ntero void "(*int)void_ptr" esto se llama un operador de casteo en donde tenemos que decirle al compilador que tipo de valor esta almacenando el puntero void.
Para el casting debemos tener el tipo de dato entre parentesis y * después del tipo de dato
Por ejemplo (char*) o (float*)> 


**Constructores**
***

Sintaxis de un constructor

class_name()
{
//body
} 

> Caracteristicas de los constructores: 
* Su nombre es igual al de la clase
* El constructor es llamado cuando un objeto de la clase es creado
* Si no hay un objeto creado, el constructor no sera llamado.
* Si existen multiples objetos creados, el constructor sera llamada una vez por cada objeto  


**Constructor Copia**
***


Un constructor copia es usado para declarar e inicializar un objeto desde otro objeto.
  

int main()
{
example obj1(50);
example obj2(obj1); Esta linea es llamada constructor copia
return 0;      
}

Otras maneras de representarlo es:

example obj1(50);
example obj2;
obj2=obj1; 


**Operator Overloading**
***


Básicamente es la forma de poder agregar objetos a un objeto ya creado

5+5=10 eso si lo reconoce el compilador

obj3 = obj2 + obj1 esto no lo reconoce el compilador 

 
`Sintaxis `

return type classname::operator  "operator siendo overloaded"
{
//body
}
 

Por ejemplo:

demo demo :: operator+(demo)
{
//body 
}


+(demo) Esto significa que el operador esta siendo overloaded 

`Existen dos tipo de operadores:`


* Unarios: operan con un solo operador como ++ ó --

* Binarios: operan con dos operadores como +, -, * ejemplo: a+b ó a*c

_Code example:_

#include <iostream>
using namespace std;
 
class Distance {
   private:
      int feet;             // 0 to infinite
      int inches;           // 0 to 12
      
   public:
      // required constructors
      Distance() {
         feet = 0;
         inches = 0;
      }
      Distance(int f, int i) {
         feet = f;
         inches = i;
      }
      
      // method to display distance
      void displayDistance() {
         cout << "F: " << feet << " I:" << inches <<endl;
      }
      
      // overloaded minus (-) operator
      Distance operator- () {
         feet = -feet;
         inches = -inches;
         return Distance(feet, inches);
      }
};

int main() {
   Distance D1(11, 10), D2(-5, 11);
 
   -D1;                     // apply negation
   D1.displayDistance();    // display D1

   -D2;                     // apply negation
   D2.displayDistance();    // display D2

   return 0;
}


_Despues de compilar y ejecutar_ 

F: -11 I:-10
F: 5 I:-11






**Conceptos de Little endian and Big endian.**
***

`Big Endian:`

* Este formato que puede parecer una forma más "natural" de escritura es utilizado por procesadores usados en máquinas Apple entre otras.
* Los datos 13 y "trece" expresados en hexadecimal son 0x3133 y 0x74726563650d0a, pues bien escritos como datos de 2 bytes en formato Big Endian quedan:

_0x31 0x33 y 0x74 0x72 0x65 0x63 0x65 0x0d 0x0a_

`Little Endian`
* Este formato es adoptado por la mayoría de procesadores Intel.

* Los mismos datos hexadecimales de antes escritos como datos de 2 bytes en formato Little Endian quedan:

_0x33 0x31 y 0x0a 0x0d 0x65 0x63 0x65 0x72 0x74_

**OOP**
***


`Objeto`
Un objeto crea paquetes para datos y procedimientos para operar los datos

`Encapsular` 
Es un estado interno de un objeto de encontrarse encapsulado

`Metodos y atributos`
Procedimientos que son llamados métodos y operados en los datos de los objetos

`Interfaz de objeto`
* Puede ser el nombre de un método
* Parametros
* Valores retornados que son llamados la asignación de un metodo

`Clase` 
Plantilla que define la implementación del objeto, ademas especifica los atributos e interfaz del objeto

`Instancia` 
* Instanciar una clase es crear un objeto
* Cuando una instancia es creada se localiza en la memoria de un objeto y se asocia a los métodos de esta memoria

`Herencia`
* Un objeto que tiene varios hijos y los mismos heredan o pueden accesar a a los datos y operaciones de sus padres, básicamente el hijo hereda todas las características de su padre
* La idea basica de la herencia es reutilizar código.

`Clase abstracta`
Este tipo de clase no puede ser instancia, es decir no puedo crear objetos con la misma, solo la puedo utilizar para heredar.

`Overriding method` 
Es remplazar el método original de su padre

`Overloading`
Significa que una clase puede tener mas de un metodo con el mismo nombre pero con diferentes parámetros o valores de retorno

`Polimorfismo` Es cuando una clase permite sobreescribir un método de la clase padre, es cuando dos clases ejecutan la misma acción de manera diferente.

**Unified Modeling Language (UML)**
***

`Por qué modelar es necesario ?`

* Comunica la estructura deseada y comportamiento de un sistema
* Visualiza y controla la arquitectura de un sistema
* Demuestra como un sistema esta construido 
* 


`UML esta compuesto de tres tipos de modelos`

* Funcional 
* Objeto
* Dinamico

Cada modelo esta compuesto de un conjunto de diagramas

**Modelo Funcional**

* Captura el comportamiento de un sistema, subsistema, clases y componentes.

* Particiona el sistema en transacciones para que tenga sentido para el usuario.


`Relaciones para el uso de diagramas en modelo funcional:`
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/CasosDeUso.png)


* Además permite remplazar el comportamiento de la base de caso de uso.



**Modelo Objeto**

* También conocido como vista estatica
* Este diagrama captura la estructura del objeto, incluye todas las estructuras de datos y las operaciones de datos

`Relaciones para el uso de diagramas en modelo objeto:`

![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/CasosDeUsoModeloObjeto.png)



**Modelo Dinamico**

* Secuencia de diagramas que son usados para formalizar el comportamiento dinámico de un sistema y visualizar el objeto de comunicación.


Patrones de Diseño 
***


Es una regularidad discernible en el mundo o un diseño artificial.

`Patrones de diseño en el contexto POO`

Es una solución reusable general para un problema que ocurre comúnmente con un contexto en diseño de software.

Cada patron tiene los siguientes elementos:
* Nombre:Describe el patron en una o dos palabras.
* Problema:Describe cuando se puede aplicar el patron.
* Solución:Describe los elementos que conforman el diseño, sus relaciones y colaboraciones.
* Consecuencias:Resultados y compensación de aplicar el patron.

Los patrones pueden se clasificados en propósito y alcance.
* Propósito: Refleja lo que el patron hace.
* Alcance: Especifica si el patron aplica para las clases y objetos.

`Categorias:`
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/Categorias.png)


Patrones Creacionales
***

Abstraen el proceso de instanciación

Tienen dos enfoques principales:
* Encapsular el conocimiento sobre una clase en concreto del sistema en uso.
* Oculta como las instancias de las clases con creadas y puestas juntas.

**Patron de creational Builder**


`Aplica cuando:` El algoritmo para crear un objeto complejo debería ser independiente de las partes que conforman el objeto y como están ensambladas.
`Consecuencias:`
* Deja variar el producto interno de la representación
* Aísla el código para la construcción 🏗  y representación 
* Da un mejor control sobre el proceso de construcción

`Código ejemplo:`

[Builder in C++](https://refactoring.guru/design-patterns/builder/cpp/example)

Patrones Estructurales
***

* Se refieren a como las clases y objetos están compuestos para formar estructuras extensas.

* Además describen las formas para componer un objeto y realizar nuevas funcionalidades

**Patron estructural Facade**

`Proposito:` Proporciona una interfaz unificada a un conjunto de interfaces en un <br>subsistema. Facade define una interfaz de nivel superior que facilita el uso del subsistema.

`Aplica cuando:` 
* Se quiere proveer una interfaz simple de un sistema complejo.
* Hay muchas dependencias entre los clientes y las clases de implementación. Facade desvincula el 
subsistema de los clientes.
`Consecuencias:` 
* Protege al cliente de los componentes del subsistema, 
haciendo el subsistema más fácil de usar
* Promueve el acoplamiento débil entre clientes y subsistemas.

`Código ejemplo:`
[Facade in C++](https://refactoring.guru/design-patterns/facade/cpp/example)


**Patron estructural Adapter**

`Propósito:` Convierta la interfaz de una clase en otra interfaz que el cliente espera. Adapter permite que las clases trabajen juntas que de otro modo no podrían estar a causa de interfaces incompatibles.

`Aplica cuando:` 
* Desea utilizar una clase existente y su interfaz no coincide con la que necesita.
* Desea crear una clase reutilizable que coopere con clases no relacionadas o imprevistas, es decir, clases que no tienen necesariamente interfaces compatibles.

`Consecuencias de Adapter en una clase:` No funcionará cuando queremos adaptar una clase y todas sus 
subclases

`Consecuencias de Adapter en un objeto:` El adaptador también puede agregar funcionalidad a todos los 
adaptees (todas las subclases) a la vez.

`Código ejemplo:`

[Adapter in C++](https://refactoring.guru/design-patterns/adapter/cpp/example)

Patrones de comportamiento
***

* Se ocupan de los algoritmos y la asignación de responsabilidades entre objetos
* Describir los patrones de comunicación entre clases u objetos


**Patron de diseño Observer**


`Propósito:` Defina una dependencia de uno a varios entre objetos así que cuando un objeto cambia de estado, todos sus dependientes se notifican y actualizan automáticamente.
`Aplica cuando:` 
* Una abstracciones tiene dos aspectos: uno depende del otro
* Un cambio en un objeto requiere cambiar otros y no sabes cuántos más son
`Consecuencias:`
* Actualizaciones inesperadas: los observadores no tienen conocimiento de la presencia de los demás, no saben el costo de cada cambio para el sistema general

`Código ejemplo:` 
[Observer in C++](https://refactoring.guru/design-patterns/observer/cpp/example)

Calidad de producto de software
***

La calidad de software se refiere a dos cosas diferentes:
* Calidad en el proceso de creación de software
* Calidad en el producto de software


`Que es QA?`

Aseguramiento de calidad

El aseguramiento de la calidad es un conjunto de actividades destinadas a garantizar que el proceso de desarrollo o mantenimiento sea adecuado para garantizar que un sistema cumpla sus objetivos

`Que es QC?`

Control de calidad

El control de calidad es un conjunto de actividades diseñadas 
para evaluar un producto de trabajo desarrollado

`Que es testing ?`

Las pruebas son una de las actividades de control de calidad.Es el proceso de ejecutar un sistema con la intención de encontrar defectos.


`Que es calidad ?`

ISO define la calidad como el grado en que un conjunto de características inherentes cumplen los requerimientos.


ISO se divide en cuatro partes:
* Modelo de calidad
* Metricas internas: Interno está relacionado con la estructura del software, la arquitectura, el código: atributos estáticos
* Metricas externas: Externo está relacionado con cómo se comporta el software bajo ciertas circunstancias
* Calidad del uso de métricas

![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/ISO.png)


Analysis de algoritmos
***

Que es un algoritmo ?
* Un algoritmo es "un conjunto finito de instrucciones precisas para realizar un cálculo o para resolver un problema

Como se representa un algoritmo ?

![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/Representacion%20de%20algoritmo.png)


`Características de un algoritmo `

* Preciso: Y con una secuencia clara de pasos. La ejecución del algoritmo varias veces con la misma entrada, debe generar la misma salida.
* Ser finito: Terminar después de un numero finito de pasos
* Entrada/Salida: Debe recibir cero o mas entradas y producir alíenos una salida
* No debe ser ambiguo: Cada paso debe ser claro y tener solo un significado
* Efectivo: Cada operación debe ser básica y hacer lo que se supone que debe hacer en un tiempo finito.


`Eficacia vs Eficiencia`

* La eficacia consiste en hacer la tarea correcta, completar actividades y alcanzar metas.
* La eficiencia consiste en hacer las cosas de una manera óptima, por ejemplo, hacerlo de la manera más rápida o menos costosa.



`Eficiencia de un algoritmo`

Hay muchas medidas para la eficiencia de un algoritmo. La mayoría de los comunes son el tiempo y el espacio. Otros incluyen:

* Velocidad de transmisión 
* Uso temporal del disco
* Disco de disco a largo plazo


`Factores que afectan el tiempo de ejecución de un programa`

* Sistema computacional (CPU, Memoria, Disco)
* Compilador
* Lenguaje de programación 
* Sistema operativo
* Desarrollador

Como medir la eficiencia de un algoritmo?

*Analisis empírico:Es el acto de ejecutar un programa informático, un conjunto de programas u otras operaciones, con el fin de evaluar el rendimiento relativo de un objeto, normalmente mediante la ejecución de una serie de pruebas estándar y ensayos en su contra. También conocido como benchmark.
*Analisis teorico de un algoritmo:Es una parte importante de la teoría de la complejidad computacional, que proporciona una estimación teórica de los recursos necesarios de un algoritmo para resolver un problema computacional específico

Por qué analizar un algoritmo?

* Descubrir las características de un algoritmo para evaluar su idoneidad para diversas aplicaciones.
* Comparar un algoritmo con otros algoritmos para la misma aplicación
* Clasificar problemas y algoritmos por dificultad
* Predecir el rendimiento, comparar algoritmos, ajustar parámetros


`Instrucciones elementales` 
* Las instrucciones que siempre tardan el mismo tiempo y esta vez son independientes del tamaño de entrada.
* No nos importa cuántos ciclos de la instrucción necesita ser ejecutada
 

`Instrucciones/Paso contado`
* Cuenta el número de veces que se ejecuta cada instrucción elemental. Puede ser tedioso calcular toda la función.
* El objetivo es calcular tres funciones que describan:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/Casos.png)

Notación Big O
***
Indica el límite superior del tiempo de ejecución de un algoritmo
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/BigO.png)

* Tiempo constante O(1): asignar valor a variable, insertar en array

* Tiempo logaritmico O(logn): for, búsqueda binaria, insertar o eliminar en heap de memoria

* Tiempo lineal O(n): un loop se ejecuta n veces, si las intrucciones dentro es O(1) el del loop es N*O(1)

* Tiempo logaritmico lineal O(n*logn): un log con un lineal, heap sort, merge sort

* Tiempo cuadrático O(ne2): 2 lineales, busqueda en matriz, quicksort o insertion sort.


**Search Algorithms**

`Búsqueda Sequencial`

* Es la búsqueda mas simple
* Se utiliza para buscar un elemento en una lista
* Tiene complejidad O(n)

_Ejemplo de código:_

* Con array no ordenado:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/ArrayNoOrdenado.png)
* Con array ordenado:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/ArrayOrdenado.png)

`Búsqueda Binaria`

* Encuentra un numero en un array ordenado
* Compara la entrada de un elemento con la mitad del array
* Si la entrada hace match, retorna el indice de ese elemento
* Se utiliza con arrays ordenados
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/BinaryCode.png)

`Búsqueda Interpolar`
* Es una modificación de búsqueda binaria
* En cada paso trata de calcular donde debería estar el numero

`Hashing`
* Mapea conjuntos largos de datos a conjuntos pequeños 
* Es un método de búsqueda rápida
* Permite encontrar y asignar un indice a un valor de llave

`Funciones Hash`
_Sustracción Sucesiva_
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/FuncionHash.png)
_Aritmetica Modular_
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/AritmeticaModular.png)
_Metodo Mid-Square_
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/Mid-Square.png)
_Metodo Truncation_
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/Truncation.png)
_Metodo Folding_
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/Folding.png)
`Collisions`
* Las colisiones son prácticamente inevitables
* Se da en llaves con mas de un indice

**Cómo lidiar con las colisiones??**

`Pathfinding`
* Encuentra el camino más corto entre dos puntos
* Es basado en el algoritmo de Dijkstra

`Tipos de Pathfinding`
***

* `Forma simple:`
Es cuando no hay obstáculos
* `Rebote aleatorio:`
Es como la forma simple pero con obstáculos 
* `Seguimiento de objetos:`
Básicamente, ve directamente a la meta y cuando encuentres un obstáculo, selecciona una pared y rodea el obstáculo hasta que tengas un camino para ir directamente al objeto.
* `Búsqueda de primera amplitud:`
> * Basada en la búsqueda de grafos
> * Es ineficiente
* 'Búsqueda de primera distancia:`
> * La búsqueda de primera distancia asume la misma distancia entre movimientos verticales, horizontales y diagonales.
* `A*`
 
> * Es precisa
> * Rapida
> * Una de las más comunes en programación de juegos
> * aplicación:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/A*.png)


**Diseño de Algoritmos**

`Qué es diseño??`
* Un plan o dibujo producido para mostrar el aspecto y las funciones de un objeto antes de su construcción.

`Proceso de diseño de algoritmos`
* Formular el problema con suficiente precisión matemática
* Diseñar un algoritmo para el problema
* Analizar el algoritmo para verificar si es correcto y evaluar la eficiencia del algoritmo.

`Tecnicas de diseño de algoritmos`
* Son muy útiles al evaluar la complejidad inherente de un problema y al formular un algoritmo para resolverlo.
* Categorías:
> `Divie y Conquer`
* Divide: Romper el problema en partes
* Conquer: Resolver el problema en cada parte _recursivamente_
* Combinar: Las soluciones de los subproblemas en una sola solución.
* Ejemplo:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/DivideConquer.png)
> `Backtracking`
* Probar y eliminar posibilidades de forma sistemática.
* Encuentra todas o algunas soluciones.
* Utilizado ampliamente por lenguajes como Prolog.
* Ejemplo (Eight Queens Problem) 
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/Queens.png)
> `Programación Dinamica`
* Características: 
> * Subestructura optimizada: La solución de un problema de optimización dado se puede encontrar mediante la combinación de soluciones óptimas a sus subproblemas.
> * Superposición de problema: El espacio de subproblemas debe ser pequeño, tienes que resolver el mismo subproblema una y otra vez.
* Ejemplo: 
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/Dynamic.png)
> `Algoritmos Heuristicos`
* Son algoritmos que encuentran soluciones que garantizan estar cerda de lo mas optimizado
* También llamados algoritmos de aproximación 
* Ejemplos de algoritmos Heuristicos:
> * Algoritmos Genéticos
*  Los algoritmos genéticos (GA) son algoritmos de búsqueda heurística adaptativa basados ​​en las ideas evolutivas de la selección natural y la genética.
* Representan una explotación inteligente de una búsqueda aleatoria utilizada para resolver problemas de optimización.
* Abarca definiciones como:  
  * Population: Grupo de todos los individuos
  * Search Space: Todas las posibles soluciones del problema
  * Genome: Colección de cromosomas para un individuo
  * Reproducción: Combinación de genes padres
  * Mutation: Errores durante la reproducción 
  * Individuo: Posible solución
  * Fitness: Función usada para seleccionar los mejores individuos.
*Representación de una solución:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/Genetic.png)

> * Algoritmos Greedy
  * En algunos casos, no proporciona una solución óptima. 
  * Puede aproximarse a una solución óptima.
* Ejemplo:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/GreedyExample.png)

> `Algoritmos Probabilisticos`
* Algoritmos que utilizan números aleatorios para decidir qué hacer a continuación.
* Encontrar la solución óptima requiere demasiado tiempo o recursos.
* Categorias:
  * Las Vegas: Estos algoritmos siempre producen resultados óptimos.
  * Monte Carlo: Produce resultados óptimos con alguna probabilidad. 
* Ejemplos: Hashing, Sorting, Searching.

**External Storage Structures**

* Los dispositivos de almacenamiento informático se clasifican normalmente en memoria principal o principal y almacenamiento secundario o periférico.
* El almacenamiento primario generalmente se refiere a la memoria de acceso aleatorio
* El almacenamiento secundario se refiere a dispositivos como unidades de disco duro, sdd, USB extraíbles ...

`Cuales son las diferencias entre almacenamiento primario y secundario??`

_Hard Disk Drive_

* A menudo abreviado como disco duro, disco duro o HDD
* Almacena datos en platos rígidos que giran rápidamente con superficies magnéticas
* Partes:
  * Platos: El plato es un disco metálico circular que se monta dentro de una unidad de disco duro.
  * Pistas: Cada plato se divide en miles de círculos concéntricos.
  * Sectores: Cada pista se divide en pequeñas unidades llamadas sectores.
  * Cabezas de lectura y escritura: Interfaz entre el campo magnético donde se almacenan los datos y los componentes electrónicos del   disco duro.

* Tipos:
  * IDE: Son las siglas de Integrated Drive Electronics y era un término utilizado para diferenciar una nueva tecnología de disco duro.
  * SCSI: (Interfaz de sistema de computadora pequeña) es un conjunto de estándares para conectar una computadora con un dispositivo.
* RAID 0
  * Conjunto redundante de discos económicos
  * Mejora del rendimiento
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/RAID0.png)
* RAID 1
  * Reflejando
  * Los datos se escriben de forma idéntica en dos unidades
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/RAID1.png)
* RAID 2
  * No es comúnmente usado en la practica
  * El bit de paridad se calcula a través del conjunto de bits correspondiente y se almacena en al menos una unidad de paridad.
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/RAID2.png)
* RAID 3
  * Bandas de nivel de bytes
  * La paridad se calcula en los bytes correspondientes y se almacena en una unidad de paridad dedicada.
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/RAID3.png)
* RAID 4
  * Rayado a nivel de bloque
  * Es equivalente a Raid 5, con la diferencia de que todos los datos de paridad se almacenan en una única unidad.
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/RAID4.png)
* RAID 5
  * Proporciona tolerancia a fallos incluso si fallan dos discos
  * Distribuya paridad y datos en todas las unidades.
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/RAID5.png)
* RAID 6
  * Paridad de distribución doble
  * Tolerancia a fallos hasta discos fallidos
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/RAID6.png)
* RAID 10
  * Los datos se escriben en franjas en los discos primarios
  * Los discos primarios se han reflejado en los discos secundarios.
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/RAID10.png)

**File Systems**
* Al igual que con cualquier otro recurso de la computadora, el sistema operativo proporciona una representación abstracta: Archivos
* Los archivos son unidades lógicas de información creadas por procesos.
* Tipos
  * Ext2, Ext3 (Linux)
  * NTFS (Windows)
  * FAT, FAT32 (DOS, Windows)
  * CDFS (CD Rom)
* Los programadores utilizan un API para interactuar con el sistema de archivos
* Tipos de acceso
  * Secuencial: Se encontraba en sistemas operativos menos recientes.
  * Random: Introducido con el uso de los discos
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/ACCESO.png)

**Directorios**
* Archivos especiales que son usados para realizar un seguimiento de los archivos.
* La forma más simple de un directorio de sistemas es tener un directorio conteniendo todos los archivos.

**Compression Algorithms**

* Lossless compression: Reduce bits identificando y eliminando redundancia estadística.
* Lossy compression: Reduce bits identificando información innecesaria y removiendo.
* Arithmetic Coding: Usada en las compresiones anteriores, codifica todo el mensaje en un solo número.

`Lossy Compression`
* La compresión con pérdida es una compresión en la que se pierde parte de la información de la secuencia del mensaje original.
* Esto significa que las secuencias originales no se pueden regenerar a partir de la secuencia comprimida.

`Lossless Compression`
* Reduce bits identificando y eliminando redundancia estadística.
* Algunos ejemplos son:
  * Huffman: La idea detrás de la codificación de Huffman es asignar códigos binarios lo más cortos posible a los símbolos que aparecen con mayor frecuencia en los datos y construye un árbol binario, este árbol es usado para asignar códigos a los símbolos de la entrada.
  > * Compression: 
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/CompressionHuffman.png)
  > * Decompression:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/DecompressionHuffman.png)
  * LZ77: El principio de este método es utilizar parte de la secuencia de entrada como diccionario, el codificador mantiene una cadena de memoria intermedia (o búfer) llamada "ventana" y mueve los datos ingresados ​​en ella, de derecha a izquierda, como si estuvieran codificando símbolos.
  > * Compression:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/LZ77Compression.png)
  > * Decompression:
![](https://github.com/BrayanSolanoF/Datos2/blob/master/ImagenesPortafolio/LZ77Decompression.png)
  * LZ78:
  * LZW:

Backtracking
***

* Ejercicio de la mochila, el cual se utiliza para hacer combinaciones, donde se deben meter elementos en una mochila con un peso máximo, estos elementos tienen un peso y un beneficio definido.
* Se debe obtener la mejor combinación que más beneficio nos dé y que no sobrepase el peso de la mochila. 

Se desarrolla el problema mediante tres métodos:
***


**1.Recursividad**

_Enfoque:_ una solución simple es considerar todos los subconjuntos de elementos y calcular el peso total y el valor de todos los subconjuntos. Considere los únicos subconjuntos cuyo peso total es menor que W. De todos estos subconjuntos, elija el subconjunto de valores máximos. 

_Estructura optima:_ Para tener en cuenta todos los subconjuntos de elementos, puede haber dos casos para cada elemento. 

* Case 1: el elemento se incluye en el subconjunto óptimo. 
* Case 2: El elemento no se incluye en el conjunto óptimo. 

Por lo tanto, el valor máximo que se puede obtener de 'n' elementos es el máximo de los dos valores siguientes. 

* Valor máximo obtenido por los elementos n-1 y el peso W (excluyendo el enésimo elemento). 
* Valor del enésimo elemento más el valor máximo obtenido por los elementos n-1 y W menos el peso del enésimo elemento (incluido el enésimo elemento).



_Código ejemplo:_


/* A Naive recursive implementation of 
0-1 Knapsack problem */
#include <bits/stdc++.h> 
using namespace std; 

// A utility function that returns 
// maximum of two integers 
int max(int a, int b) { return (a > b) ? a : b; } 

// Returns the maximum value that 
// can be put in a knapsack of capacity W 
int knapSack(int W, int wt[], int val[], int n) 
{ 

	// Base Case 
	if (n == 0 || W == 0) 
		return 0; 

	// If weight of the nth item is more 
	// than Knapsack capacity W, then 
	// this item cannot be included 
	// in the optimal solution 
	if (wt[n - 1] > W) 
		return knapSack(W, wt, val, n - 1); 

	// Return the maximum of two cases: 
	// (1) nth item included 
	// (2) not included 
	else
		return max( 
			val[n - 1] + knapSack(W - wt[n - 1], 
									wt, val, n - 1), 
			knapSack(W, wt, val, n - 1)); 
} 

// Driver code 
int main() 
{ 
	int val[] = { 60, 100, 120 }; 
	int wt[] = { 10, 20, 30 }; 
	int W = 50; 
	int n = sizeof(val) / sizeof(val[0]); 
	cout << knapSack(W, wt, val, n); 
	return 0; 
} 

**Output**

220


**2.Dynamic Programming(DP) problems**


_Enfoque:_ En la programación dinámica trabajaremos considerando los mismos casos que se mencionan en el enfoque recursivo. En una tabla DP[][] vamos a considerar todos los pesos posibles de '1' a 'W' como las columnas y pesos que se pueden mantener como las filas. 
El estado DP[i][j] denotará el valor máximo de 'j-weight' teniendo en cuenta todos los valores de '1 a ith'. Así que si consideramos 'wi' (weight in ‘ith’ row) podemos rellenarlo en todas las columnas que tienen ‘weight values > wi’. Ahora pueden tener lugar dos posibilidades:

* Rellene 'wi' en la columna dada. 
* No rellene 'wi' en la columna dada.

Ahora tenemos que tomar un máximo de estas dos posibilidades, formalmente si no llenamos el peso 'ith' en la columna 'jth', entonces el estado DP[i][j] será el mismo que DP[i-1][j] pero si llenamos el peso, DP[i][j] será igual al valor de 'wi' valor de la columna que pesa 'j-wi' en la fila anterior. Así que tomamos el máximo de estas dos posibilidades para llenar el estado actual.


_Código ejemplo: _

// A Dynamic Programming based 
// solution for 0-1 Knapsack problem 
#include <stdio.h> 

// A utility function that returns 
// maximum of two integers 
int max(int a, int b) 
{ 
	return (a > b) ? a : b; 
} 

// Returns the maximum value that 
// can be put in a knapsack of capacity W 
int knapSack(int W, int wt[], int val[], int n) 
{ 
	int i, w; 
	int K[n + 1][W + 1]; 

	// Build table K[][] in bottom up manner 
	for (i = 0; i <= n; i++) { 
		for (w = 0; w <= W; w++) { 
			if (i == 0 || w == 0) 
				K[i][w] = 0; 
			else if (wt[i - 1] <= w) 
				K[i][w] = max( 
					val[i - 1] + K[i - 1][w - wt[i - 1]], 
					K[i - 1][w]); 
			else
				K[i][w] = K[i - 1][w]; 
		} 
	} 

	return K[n][W]; 
} 

int main() 
{ 
	int val[] = { 60, 100, 120 }; 
	int wt[] = { 10, 20, 30 }; 
	int W = 50; 
	int n = sizeof(val) / sizeof(val[0]); 
	printf("%d", knapSack(W, wt, val, n)); 
	return 0; 
} 

**Output**
220


**3.Técnica de Memorización**

_Enfoque:_ Este método es básicamente una extensión del enfoque recursivo para que podamos superar el problema del cálculo de casos redundantes y, por lo tanto, una mayor complejidad. Podemos resolver este problema simplemente creando una matriz 2D que puede almacenar un estado determinado (n, w) si lo obtenemos la primera vez. Ahora, si nos encontramos con el mismo estado (n, w) de nuevo en lugar de calcularlo en complejidad exponencial, podemos devolver directamente su resultado almacenado en la tabla en tiempo constante.

_Código ejemplo:_

// Here is the top-down approach of 
// dynamic programming 
#include <bits/stdc++.h> 
using namespace std; 

// Returns the value of maximum profit 
int knapSackRec(int W, int wt[], int val[], 
				int i, int** dp) 
{ 
	// base condition 
	if (i < 0) 
		return 0; 
	if (dp[i][W] != -1) 
		return dp[i][W]; 

	if (wt[i] > W) { 

		// Store the value of function call 
		// stack in table before return 
		dp[i][W] = knapSackRec( 
W, wt, val, i - 1, dp); 
		return dp[i][W]; 
	} 
	else { 

		// Store value in a table before return 
		dp[i][W] = max( 
			val[i] + knapSackRec( 
						W - wt[i], wt, val, i - 1, dp), 
			knapSackRec(W, wt, val, i - 1, dp)); 

		// Return value of table after storing 
		return dp[i][W]; 
	} 
} 

int knapSack(int W, int wt[], int val[], int n) 
{ 
	// double pointer to declare the 
// table dynamically 
	int** dp; 
	dp = new int*[n]; 

	// loop to create the table dynamically 
	for (int i = 0; i < n; i++) 
		dp[i] = new int[W + 1]; 

	// loop to initially filled the 
// table with -1 
	for (int i = 0; i < n; i++) 
		for (int j = 0; j < W + 1; j++) 
			dp[i][j] = -1; 
	return knapSackRec(W, wt, val, n - 1, dp); 
} 

int main() 
{ 
	int val[] = { 10, 20, 30 }; 
	int wt[] = { 1, 1, 1 }; 
	int W = 2; 
	int n = sizeof(val) / sizeof(val[0]); 
	cout << knapSack(W, wt, val, n); 
	return 0; 
} 

**Output**

50




