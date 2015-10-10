
  **What is immute able object?**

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

is used in implementing immutable primitive types and object references,but it cannot, 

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

**What is String class in java?**

Ans:Strings, which are widely used in Java programming, are a sequence of characters. 

In the Java programming language, strings are objects. string are enclosed in double qoutes ""; 

The Java platform provides the String class to create and manipulate strings.

Creating Strings:

The most direct way to create a string is to write:

String greeting = "Hello world!";
 
**Methods of string class:**

**Int length():**

Returns the length of this string.

**str2.concat(st1):**
This returns a new string that is string1 with string2 added to it at the end.

 You can also use the concat() method with string literals,

**String trim():**

Returns a copy of the string, with leading and trailing whitespace omitted.

**String toLowerCase():**

Converts all of the characters in this String to lower case using the rules of the default locale.

**string toupperCase():**

Converts all of the characters in this String to upper case using the rules of the default locale.


**String toString():**

This object (which is already a string!) is itself returned.

**String replace(char oldChar, char newChar):**

Returns a new string resulting from replacing all occurrences of oldChar in this string with newChar.

**char charAt(int index):**

Returns the character at the specified index.

**boolean startsWith(String prefix):**

Tests if this string starts with the specified prefix.

**boolean endsWith(String prefix):**

Tests if this string ends with the specified prefix.


**int indexOf(String str, int fromIndex):**

Returns the index within this string of the first occurrence of the specified substring, starting at the specified index.








