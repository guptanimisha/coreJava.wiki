**JVM Internals**

* JRE is the implementation of Java Virtual Machine (JVM), which analyzes the bytecode, interprets the code, and executes it. 

![](http://www.javainterviewpoint.com/wp-content/uploads/2016/01/JVM-Architecture.png)

JVM has three subsystems:
* class loader subsystem
* runtime data area
* execution engine

class loader subsystem
***

dynamic class loading functionality is handled. Loads, links and initialises the class file when it refers class at runtime (first time only, not at compile time).
