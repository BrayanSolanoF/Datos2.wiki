**Continuamos con Heap...**

Cuando se utiliza la heap debemos tener en cuenta que se debe liberar memoria 

-Usar heap si:
Necesito almacenar grandes bloques de memoria
Necesito mantener una variable por cierto tiempo
Necesito crear una estructura que crezca dinamicamente 

-Usar Stack si:

Necesito solo variables pequeñas o de tipos bien conocidos
Y se que las variables no van a crecer dinámicamente

Agregar cuadro comparativo de heap y stack!!


**Punteros**

Almacena una referencia hacia algo, ese algo puede ser una variable(posición en memoria)

Un puntero no guarda un valor, solo señala ese valor

Guarda una referencia hacia otro valor.Esto almacena la dirección de memoria de un valor en memoria.

Un puntero en C/C++ es un tipo de Dato especial:
* int*
* double*
* char*

Cuando un puntero es declarado la memoria es asignada para el mismo.

Cualquier puntero toma la misma cantidad de espacio que un entero

Especificar un tipo para el puntero es dar como una insinuación de el tipo de dato que es apuntado

Un puntero es normalmente usado para tratar con variables en heap pero también puede ser usado en stack

Para asignar un valor de un puntero, necesito usar el operador &

Para obtener el valor apuntado por el puntero se usa el operador *




