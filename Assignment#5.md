
# # # What is immute able object?

 immutable object is an object whose state cannot be modified after it is created.

 This is in contrast to a mutable object, which can be modified after it is created. 

Strings and other concrete objects are typically expressed as immutable objects to
 
improve readability and runtime efficiency in object-oriented programming. Immutable objects 

are also useful because they are inherently thread-safe.Other benefits are that they are simpler

 to understand and reason about and offer higher security than mutable objects.

**A classic example of an immutable object is an instance of the Java String class:**

String s = "ABC";

s.toLowerCase();

The method toLowerCase() will not change the data "ABC" that s contains. Instead, 

a new String object is instantiated and given the data "abc" during its construction. 

A reference to this String object is returned by the toLowerCase() method. To make the 

String s contain the data "abc", a different approach is needed.

s = s.toLowerCase();

Now the String s references a new String object that contains "abc". There is nothing 

in the syntax of the declaration of the class String that enforces it as immutable; rather,
 
none of the String class's methods ever affect the data that a String object contains, thus making
 
it immutable.

 **keyword final:**
 is used in implementing immutable primitive types and object references,[3] but it cannot, 

by itself, make the objects themselves immutable. See below examples:

Primitive type variables (int, long, short, etc.) can be reassigned after being defined.
 
We can prevent this using final.

int i = 42; //int is of primitive type

i = 43; // OK

final int j = 42;

j = 43; // does not compile. j is final so can't be reassigned

Reference types cannot be made immutable just by using the final keyword. final only prevents reassignment.

**What is muteable object?**

 mutable object - an object that is liable to change.Mutable classes like StringBuffer

 or your own custom. It can be change in another thread. 

Example:
 
int a=2;

int b,c;

c=b=a;
public static void main(string[]args);

{

System.out.println(a,+b,+c);

}















