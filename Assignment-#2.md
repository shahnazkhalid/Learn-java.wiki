 ** Q#1: what Is Modifiers? **

   Ans:Modifiers are keywords that you add to those definitions to change their meanings. 
   The Java language has a wide variety of modifiers, including the following:

   1: Java Access Modifiers

   2: Non Access Modifiers

    To use a modifier, you include its keyword in the definition of a class, method, or variable.

    The modifier precedes the rest of the statement.

    *** Access Control Modifiers:**

   Java provides a number of access modifiers to set access levels for classes, variables,
    methods and  constructors. The four access levels are:

   **1 Visible to the package, the default. No modifiers are needed.**

     Default access modifier means we do not explicitly declare an access modifier
    for a class, field, method, etc . Within the same Packages

    A variable or method declared without any access control modifier is available to

    any other class in the same package. The fields in an interface are implicitly public 
    static final and the methods in an interface are by default public.
    We cannot Override the Static fields.if you try to override it
    does not show any error but it does not work  what we except.

**   2 Visible to the class only (private).**

      Methods,Variables and Constructors Methods, Variables and Constructors that  
      are declared private can only be accessed within the declared class itself.
     Variables that are declared private can be accessed outside the class if public get 
     methods are present in the class. Variables, methods and constructors which are declared 
     protected in a super class can be accessed only by the sub classes in other package 
     or any class within the package of the protected members' class.

  If you make any class constructor private, you cannot create the instance of that class from outside the class.

 **For example:**

class A{ 
 
private A(){}//private constructor
  
void msg(){System.out.println("Hello java");}
  
}
  
public class Simple{ 
 
 public static void main(String args[]){ 
 
   A obj=new A();//Compile Time Error
  
 }
  
} 
 
       ** 3 Visible to the world (public).**

    A class, method, constructor, interface etc declared public can be accessed from any other class.
    Therefore fields, methods, blocks declared inside a public class can be accessed from
   any class belonging to the Java Universe.
   Different Packages
   However if the public class we are trying to access is in a different package, 
   then the public class still need to be imported.
   Because of class inheritance, all public methods and variables of a class are inherited by its sub classes.
   Role of Private Constructor
  The public access modifier is accessible everywhere. It has the widest scope among all other modifiers.


Example of public access modifier

//save by A.java  
  
package pack;
  
public class A{
  
public void msg(){System.out.println("Hello");}
  
}
  
//save by B.java  
  
package mypack;  

import pack.*;  
  
class B{ 
 
  public static void main(String args[]){ 
 
   A obj = new A();
  
   obj.msg(); 
 
  }  

}  
  ** 4 Visible to the package and all sub classes (protected). **

     The protected access modifier cannot be applied to class and interfaces.
     Methods, fields can be declared protected, how ever methods and fields in a interface
     cannot be declared protected.Protected access gives the subclass a chance to use the 
     helper method or variable, while preventing a non related class from trying to use it.

   Example of protected access modifier

   In this example, we have created the two packages pack and mypack. 
   The A class of pack package is public, so can be accessed from outside the package.
   But msg method of this package is declared as protected, so it can be accessed from outside
    the class only through inheritance.


package pack;
  
public class A{  

protected void msg(){System.out.println("Hello");} 
 
}  
  
package mypack; 
 
import pack.*;  
  
class B extends A{ 
 
  public static void main(String args[]){  

   B obj = new B(); 
 
   obj.msg();
  
  } 
 
} 
 
Output:Hello

     ***  Non Access Modifiers:**

        Java provides a number of non-access modifiers to achieve many other functionality.

        The static modifier for creating class methods and variables

        The final modifier for finalizing the implementations of classes, methods, and variables.

        The abstract modifier for creating abstract classes and methods.

        The synchronized and volatile modifiers, which are used for threads.

** Q#2What is Constructors in Java?**

   Ans:Constructor in java is a special type of method that is used to initialize the object.
   Java constructor is invoked at the time of object creation. It constructs the values
    i.e. provides data for the object that is why it is known as constructor.

 **Rules for creating java constructor**

  There are basically two rules defined for the constructor.

  Constructor name must be same as its class name

  Constructor must have no explicit return type

 ** Types of java constructors**

    There are two types of constructors:

   1:Default constructor (no-arg constructor)

   2: Parameterized constructor

   **Java Default Constructor**

      A constructor that have no parameter is known as default constructor.
      Syntax of default constructor:

    <class_name>(){}  

    Example of default constructor:

     In this example, we are creating the no-arg constructor in the Bike class. 
     It will be invoked at the time of    object creation.

   class Bike1{ 
 
  Bike1()

   {

   System.out.println("Bike is created");}  

  public static void main(String args[]){  

  Bike1 b=new Bike1();
  
 }
  
 } 
 
   Purpose of default constructor:  

     Default constructor provides the default values to
     the object like 0, null etc.depending on the type.

  **Java parameterized constructor**

  A constructor that have parameters is known as parameterized constructor.

  Why use parameterized constructor?

   Parameterized constructor is used to provide different values to the distinct objects.

   Example of parameterized constructor

   In this example, we have created the constructor of Student class that have two parameters.
   We can have any number of parameters in the constructor.

class Student4{
  
    int id;

  
    String name;  
      
    Student4(int i,String n){ 
 
    id = i;
  
    name = n;
  
    }  

    void display()

    {
   System.out.println(id+" "+name);

    }  
   
    public static void main(String args[]){  

    Student4 s1 = new Student4(111,"Karan"); 
 
    Student4 s2 = new Student4(222,"Aryan"); 
 
    s1.display();
  
    s2.display(); 
 
   }  
}
  
Test it Now
  Output:

  111 Karan
  222 Aryan
    **Constructor Overloading in Java**

   Constructor overloading is a technique in Java in which a class can have any number of
   constructors that differ in parameter lists.The compiler differentiates these 
   constructors by taking into account the number of parameters in the list and their type.

Example of Constructor Overloading

class Student5{ 
 
    int id;
  
    String name; 
 
    int age;
  
    Student5(int i,String n){ 
 
    id = i;  

    name = n; 
 
    }  

    Student5(int i,String n,int a){ 
 
    id = i; 
 
    name = n; 
 
    age=a; 
 
    }  

    void display(){System.out.println(id+" "+name+" "+age);} 
 
    public static void main(String args[]){  

    Student5 s1 = new Student5(111,"Karan");
  
    Student5 s2 = new Student5(222,"Aryan",25); 
 
    s1.display();
  
    s2.display();
  
   } 
 
}  












  




  




 