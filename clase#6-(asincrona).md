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


Sintaxis de un constructor

class_name()
{
//body
} 

Caracteristicas de los constructores: 
* Su nombre es igual al de la clase
* El constructor es llamado cuando un objeto de la clase es creado
* Si no hay un objeto creado, el constructor no sera llamado.
* Si existen multiples objetos creados, el constructor sera llamada una vez por cada objeto  


**Constructor Copia**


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

Básicamente es la forma de poder agregar objetos a un objeto ya creado

5+5=10 eso si lo reconoce el compilador

obj3 = obj2 + obj1 esto no lo reconoce el compilador 

 
Sintaxis 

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

Existen dos tipo de operadores:


* Unarios: operan con un solo operador como ++ ó --

* Binarios: operan con dos operadores como +, -, * ejemplo: a+b ó a*c

**Code example:**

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


**Despues de compilar y ejecutar **

F: -11 I:-10
F: 5 I:-11
