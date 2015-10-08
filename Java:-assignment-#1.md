  # ** Q#1: What is Object In java?**

  Ans: In java Object is a collection of data and functions. Object may represent a person
 
,thing or place in real world.In OOP ,data and all possible functions on data are group together.
   
**Example: **
   
        person can be an example of an object .it has some properties and characteristics 

        that describes what is it . some properties of person are as follows:

        *  Name 

        * age 

        * height

        A person object also has some functions that describes.  A functions are action 

        that can performed by an 
                                                  
         object are as  follows :

        * Walk

        * Talk 

        *  Eat 
   # **  Q#2: What is class?**

     Ans: A class is used to define the characteristics of objects. It is used as model
 
        to creating different object same type .The class keyword is used to declared a class .
          
           Class (name of the class)

         {

        (Here define member of class)

         }
         
          
   The class consist of methods.In java, a method is like function i.e. used to expose 

    behaviour of an object.

 **  class contain three types of variable.**

      1.  instance variable. 
 
      2. static variable 

      3. local variable 
      
   ** Instance variable in Java:**

       A variable that is created inside the class but outside the method,

   is known as instance variable.Instance variable doesn't get memory at compile time.

  It gets memory at run time when object(instance) is created.

That is why, it is known as instance variable.

  ** Static variable:** 

        The static variables is class level variables.With the class level variables we 

     use static key word.A static variable value cannot change in the whole code.

    **local variables:**

         the local variables are methods level variables . these variables are declare in the method  
  
         body.its variable scope just in method level .when method is destroy these variables are also destroy.

 ** Example:**
  
      class Student {

    static int rollno=10;

    String name ="ABC";

    void insert record()

{
    .
    .
    .
}

    void Fee record()

{
   .
   .
   .
}

    void std_issue_book record ()

  {

     .
     .
     .

}

}
   
 # **Q#3:Difference between class and object in java ?**

  Ans:  Class is a blueprint or a model .the term “class” means in the context of OOP.

 The term ‘class’ refers to the actual written piece of code which is used to define
 
the behavior of any given class. So, a class is a static piece of code that consists 

of attributes which don’t change during the execution of a program – like the method 

definitions within a class.The class key word is used to created the class .
 
   ** Object:**

      Objects are instances of Class.

     while Objects are actual things which are created out of those blueprint or model.

     New key word are used to created an object.

     String name = new String("Java")

     The term ‘object’, however, refers to an actual instance of a class. 

     Every object must belong to a class. Objects are created and eventually destroyed –
 
     so they only live in the program for a limited time. While objects   are ‘living’ their
 
     properties may also be changed signficantly.


# **     Q#4: difference between primitive and non primitive data types in java? and explain it?**
       
 ** Primitive data type:**

       The term "data type" and "primitive data type" are often used interchangeably.Primitive data

      types are predefined types of data, which are supported by the programming language.

      For example, integer, character, and string are all primitive data types. Programmers can

      use these data types when creating variables in their programs. For example, a programmer may
 
      create a variable called "lastname" and define it as a string data type. The variable will then 

      store data as a string of characters.
        
    Data type                     Size                
    int                           32-bit              
    short                         16-bit       
    long                          64-bit                        
    byte                          8-bit                            
    float                         32-bit                          
    double                        64-bit                           
    char                          16-bit                             
    boolean   
   

 ** Non primitive data type:**

      Non-primitive data types are not defined by the programming language, but are instead

     created by the programmer. They are sometimes called "reference variables,

   " or "object references," since they reference a memory location, which stores the data.
 
    In the Java programming language, non-primitive data types are simply called "objects" because
  
    they are created, rather than predefined. While an object may contain any type of data, 

    the information referenced by the object may still be stored as a primitive data type.

 ** Example: **

           char[] arr = { 'a', 'b', 'c', 'd' }; 
      
 
    














