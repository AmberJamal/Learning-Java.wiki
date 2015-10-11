**Abstract & Interface**
                         
	
 **The "absract" keyword can be used on Classes & Methods**

The “abstract” keyword can be used on classes and methods. A class declared with the “abstract” keyword cannot be instantiated, and that is the only thing the “abstract” keyword does. Example of declaring a abstract class:
**Declaring a Class**

abstract CalendarSystem (String name);

When a class is declared abstract, then, its methods may also be declared abstract.
When a method is declared abstract, the method can not have a definition. This is the only effect the abstract keyword has on method. Here's a example of a abstract method:

**Declaring a Method**

abstract int get_person_id (String name);

Abstract classes and abstract methods are like skeletons. It defines a structure, without any implementation.
Note that, only abstract classes can have abstract methods. Abstract class does not necessarily require its methods to be all abstract.
Classes declared with the abstract keyword are solely for the purpose of extension (inheritance) by other classes.

**Rational for Absract Class Method**

Abstract class is a parent for a collection of subclasses, where itself declares certain methods but doesn't define any implementations. This is so that, subclasses all inherit the same set of methods and variables, and are free to implement them or add in addition.
For example, the “java.lang.Number” is a abstract class. Its subclasses includes:
Byte, Double, Float, Integer, Long, Short
All these subclass inherit and implement **"Java.lang number's"** abstract methods:
byteValue()
doubleValue()
floatValue()
intValue()
longValue()
shortValue()
             
**Interfaces** 
                          An interface is a reference type in Java, it is similar to class, it is a collection of abstract methods. A class implements an interface, thereby inheriting the abstract methods of the interface.
Writing an interface is similar to writing a class. But a class describes the attributes and behaviours of an object. And an interface contains behaviours that a class implements.

**Declaring Interface**
The interface keyword is used to declare an interface. Here is a simple example to declare an interface:

**Example**

/* File name : NameOfInterface.java */
import java.lang.*;
//Any number of import statements

public interface NameOfInterface
{
   //Any number of final, static fields
   //Any number of abstract method declarations\
}
   
**Implementing Interface**
A class uses the implements keyword to implement an interface. The implements keyword appears in the class declaration following the extends portion of the declaration.
/* File name : MammalInt.java */
public class MammalInt implements Animal{

   public void eat(){
      System.out.println("Mammal eats");
   }
**Output**

ammal eats
          
**Use of Interface in java**
                        
•	It is used to achieve fully abstraction.
•	By interface, we can support the functionality of multiple inheritance.
•	It can be used to achieve loose coupling.

