Polymorphism is a Greek word that means "many-shaped",and it occurs when we have many classes that are related to each other by **inheritance**. lets us inherit fields and methods from another class. Polymorphism uses those methods to perform different tasks. This allows us to perform a single action in different ways.
A derived class can override a base class member only if the base class member is declared as **virtual** or **abstract**

Fields can't be virtual; only methods, properties, events, and indexers can be virtual. When a derived class overrides a virtual member, that member is called even when an instance of that class is being accessed as an instance of the base class.
`
DerivedClass B = new DerivedClass();
B.DoWork();  // Calls the new method.

BaseClass A = B;
A.DoWork();  // Also calls the new method.
`
## Types of Polymorphism
There are two types of polymorphism in C#:

* Static / Compile Time Polymorphism
* Dynamic / Runtime Polymorphism

### Compile Time Polymorphism
Method overloading is an example of Static polymorphism. TOverloading is the concept in which method names are the same with different parameters. The method/function has the same name but different signatures in overloading. It is also known as Early binding. It is also known as Compile Time Polymorphism because the decision of which method is to be called is made at compile time.

Here C# compiler checks the number of parameters passed and the parameter type, decides which method to call, and throws an error if no matching method is found.

### Dynamic / Runtime Polymorphism
Dynamic/runtime polymorphism is also known as late binding. Here, the method name and the method signature (the number of parameters and parameter type must be the same and may have a different implementation). Method overriding is an example of dynamic polymorphism.
Method overriding can be done using **inheritance**. With method overriding, it is possible for the base class and derived class to have the same method name and the same something. The compiler would not be aware of the method available for overriding the functionality, so the compiler does not throw an error at compile time. The compiler will decide which way to call at runtime, and if no method is found, it throws an error.


