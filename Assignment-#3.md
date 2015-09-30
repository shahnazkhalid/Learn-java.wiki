   ****# Java.util.scanner:****

        A simple text Scanner which can prase primitive type and string using regular expression.
        A scanner breaks its input into token using a delimiter pattern which by default with spaces.
        The resulting token may then be converted into values of different types using the various next method.

     ****  Example:****

      Scanner cs=new Scanner(system.in);
      int i=sc nextInt();

   ******Methods of Scanner class:******

     1  void close()

     2 pattern delimiter()

     3 string next()

     4 int nextInt()

     5 string to string ()

     6 boolean has next()

     7 string nextline()

     8 float nextFloat()

     9 local local()

     10 byte nextbyte()

    ****Classes:****
 
    
       *  applet

       *  sql

       *  io

       *  math

       *  awt

       *  lang 

 ****java. Sql:****
             Java sql provides the processing data stored in data source (usuall a relational database )
             using java in programming language.

  ****java.lang****
               contain the classes that are fundamental to desigen of the java pprogramming 
               language.

  ****java.math****:
                this package to performing arbitrary precision intger arithmetic and arbitrary 
               precision decimal decimal.

  ****java.awt**** (abstract windows toolkit) :**
              java awt provides classes for awt api such as text field, lable, text radio button
              awt is an develop GUI window based application in java.

   ****java.io****
               java.io package provides classes for input and out through data stream,serialization
               and the file system.

 **** java.applet:****
                 Applet is the special type of program that is embeded in the web pages to the 
                   generates the dynamic content. it run inside the browser and work at clint side.

 ****Methods of applet:****

       void init()

       void start()

       void stop()

       void destroy()

   ****Public void init():****
                             It is used to initialize the applet . it invoked only once.

  **** Public void start():**** 
                           It is used to invoked the after the init() method or browser is
                           maximized. It is used to start applet.

  ****Public void stop():****
                         It is used to stop the applet and minimized the browser.

  **** public void destroy():****
                            It is used to destroy the applet. it is invoked the only once.

  ****** Garbage collector : ******
                        In java garbage collector means unreferenced object. Garbage collection is 
                      way to destroy the unused object.It is make the java memory efficient because 
                       garbage collector remove the unreferenced object from heap memory.
                       In java Garbage collection is done by automatically.

     ** How can object be unreferenced ?**  
    
    1 By nulling the referenced.

    2 By assigning a referenced to another.

    3 By annonymous object etc.

****** RUN time Methods for cleanup the memory:******

   *  finalized method ()

   * gc method()


****** Finalized method():******
                           If we have created any object without any object without new 
                          you can finalized method to perform processing .
  ******gc method():******
                   Garbage collection is performed by a deamon thread called garbage collector.
                   this thread calls the finalize method before object is garbage collected.

****** Example of run time garbage collector:******

      public class TestGarbage1{

      public void finalize()

      {System.out.println("Object Garbage collector");

      TestGarbage1 s1=new TestGarbage1();

      TestGarbage1 s2=new TestGarbage1();

     s1=null;

     s2=null;

     System.gc();
}

}





                      



           










                   







                













          
       













