> **Void o punto generico**

Que es un puntero?

Un puntero es una variable la cual almacena la dirección de otra variable

Por ejemplo:

Queremos hacer un puntero llamado *ptr el cual va a apuntar a demo

int demo;
int *ptr;

*ptr =&demo; // Ahora ptr apunta a demo

El puntero *ptr se hace de tipo entero (int) debido a que ptr va a apuntar hacia un dato (variable) de tipo entero

Ahora si queremos hacer otra variable de tipo entero

int var;

*ptr = &var; // Ahora ptr apunta hacia var

Entonces ptr va a poder apuntar ya que es el mismo tipo de dato

Sin embargo si hacemos una variable de tipo float

float gp;

*ptr = &gp; // No es permitido ya que los tipo de datos son diferentes 



**Pero Void Pointer es una excepción**

Veamos un ejemplo de código:

#include<iostream>
int main()
{
int data = 50;        
int *int_ptr;          > Nota: tanto int_ptr como void_ptr son ambos punteros y ambos pueden apuntar hacia 50 que es
void *void_ptr;              la variable data de tipo entero.
void_ptr =&data;             Por lo tanto vemos como un puntero de tipo void apunta hacia una variable de tipo int
int_ptr =(*int)void_ptr;   En esta linea vemos como un puntero de tipo entero(int_ptr) apunta a un valor en el pu-
cout<<*int_ptr;            ntero void "(*int)void_ptr" esto se llama un operador de casteo en donde tenemos que
return 0;                  decirle al compilador que tipo de valor esta almacenando el puntero void.
}                     Para el casting debemos tener el tipo de dato entre parentesis y * después del tipo de dato
                      por ejemplo (char*) o (float*)> 






