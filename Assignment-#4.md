******Abstract Class in java:-******
                   
                Abstraction is a process of hiding the implementation details and showing

               only functionality to the user.

              Another way, it shows only important things to the user and hides the internal details

              for example sending sms, you just type the text and send the message. 

               You don't know the internal processing about the message delivery.

           Abstraction lets you focus on what the object does instead of how it does it.

           A class that is declared as abstract is known as abstract class. 

          It needs to be extended and its method implemented. It cannot be instantiated.

******abstract method:-******

             A method that is declared as abstract and does not have implementation is known as abstract method.

******Example of abstract class that has abstract method:-******

       In this example, Bike the abstract class that contains only one abstract method run.
 
       It implementation is provided by the Honda class.

abstract class Bike{
  
  abstract void run(); 
 
}  
  
class Honda4 extends Bike{ 
 
void run(){System.out.println("running safely..");}  

  
public static void main(String args[]){  

 Bike obj = new Honda4();
  
 obj.run();
  
} 
 
}  

******  Interfaces class in java:- ******

    The interface keyword is used to declare an interface.

     Writing an interface is similar to writing a class. But a class describes 

     the attributes and behaviours of an object. And an interface contains behaviours 

    that a class implements.

   Unless the class that implements the interface is abstract,
 
   all the methods of the interface need to be defined in the class.

******    However, an interface is different from a class in several ways, including:-******

      You cannot instantiate an interface.

      An interface does not contain any constructors.

      All of the methods in an interface are abstract.

       An interface cannot contain instance fields. 

       The only fields that can appear in an interface must be declared both static and final.

     An interface is not extended by a class; it is implemented by a class.

      An interface can extend multiple interfaces.

******Simple example of Java interface:-******

      In this example, Printable interface have only one method, 

      its implementation is provided in the A class.

interface printable{  

void print();  
}  
  
class A6 implements printable{ 
 
public void print(){System.out.println("Hello");}  
  
public static void main(String args[]){ 
 
A6 obj = new A6(); 
 
obj.print(); 
 
 } 
 
}  

















 





