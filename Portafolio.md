Agregar jerarquia de memoria 
* -Registros
* -Cache
* -memoria principal
* -Disco Magnetico
* -Lectores 
* -Discos Externos
* -Cintas Magneticas
CPU Transfiere palabras hacia el Cache y viceversa, luego el Cache transfiere bloques hacia memoria principal y viceversa
* Multiprogramación: Técnica por la que dos o más procesos pueden alojarse en la memoria principal y ser ejecutados concurrentemente por el procesador o CPU.

Virtual Memory: Cada programa tiene su espacio de memoria 

Cuando los datos no se encuentran en la memoria fisica se da un fallo de pagina de memoria fisica 

Como administrar la memoria a nivel de programación ?

Como es la memoria de un programa estructurada ?

Un programa en ejecución tiene una estructura bien conocida para su memoria 

Stack 

Seccion de la memoria que se comporta de acuerdo al LIFO(Last in first out)

Esta compuesta de un conjunto de una serie de frames y cada frame es una llamada a la función 

Cuando una función es llamada una nueva serie de frames es insertada en la pila 

Cada stack de frames contiene al menos los siguientes elementos:
Espacio de almacenaje para variables automáticas () para la nueva función llamada
Los argumentos o parámetros de la llamada de función 


Sistemas Operativos de Tanenban. 


La pila maneja la memoria 

Cuando una pila frame se saca de la pila todo el almacenamiento es liberado 

Heap 


Es una seccion de un proceso de memoria layout

No se administra automáticamente 

Yo como programador debo manejar el heap para:
allocate memoria 
Deallocate memoria/Liberar memoria 
Reasignar memoria 

Como interactuar con el heap 

El lenguaje de Programación provee un API para esto, por ejemplo en C usted tiene:
MALLOC: Asigna un solo bloquepara demandar memoria 
CALLOC
REALLOC
FREE: Liberar memoria 
