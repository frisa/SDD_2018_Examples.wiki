# Ten OO design patterns that every developer should know
The coding example to make the overview of the 10 most usable OO patterns

## Template Design Pattern
Define the skeleton of an algorithm in an operation, deferring some steps to subclasses. Template Method lets subclasses redefine certain steps of an algorithm without changing the algorithm's structure.

![1](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLTemplateDesignPattern.gif)

## Strategy Design Pattern
The strategy pattern is intended to provide a means to define a family of algorithms, encapsulate each one as an object, and make them interchangeable. The strategy pattern lets the algorithms vary independently from clients that use them.

![2](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLSttrategyDesignPattern.png)

## Decorator Design Pattern
Attach additional responsibilities to an object dynamically. 
Decorators provide flexible alternatives to subclassing for extending functionality.

![3](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLDecoratorDesignPattern.gif)

## Singleton Design Pattern
The Singleton pattern ensures a class has only one instance, and provides a global point of access to it.

![4](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLSingletonDesignPattern.png)

## Command Design Pattern
Command design pattern is a behavioral design pattern in which an object is used to encapsulate all information needed to perform an action or trigger an event at a later time. This information includes the method name, the object that owns the method and values for the method parameters.
Four terms always associated with the command pattern are command, receiver, invoker and client. A command object knows about receiver and invokes a method of the receiver. Values for parameters of the receiver method are stored in the command, the receiver object to execute these methods is also stored in the command object by aggregation. The receiver then does the work when the execute() method in command is called. An invoker object knows how to execute a command, and optionally does bookkeeping about the command execution. The invoker does not know anything about a concrete command, it knows only about the command interface. Invoker object(s), command objects and receiver objects are held by a client object, the client decides which receiver objects it assigns to the command objects, and which commands it assigns to the invoker. The client decides which commands to execute at which points. To execute a command, it passes the command object to the invoker object.

![5](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLCommandDesignPattern.gif)

## Observer Design Pattern
The observer pattern is a software design pattern in which an object, called the subject, maintains a list of its dependents, called observers, and notifies them automatically of any state changes, usually by calling one of their methods.
It is mainly used to implement distributed event handling systems, in "event driven" software. Most modern languages such as C# have built in "event" constructs which implement the observer pattern components, for easy programming and short code.
The observer pattern is also a key part in the familiar model–view–controller (MVC) architectural pattern.[1] The observer pattern is implemented in numerous programming libraries and systems, including almost all GUI toolkits.

![6](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLObserverDesignPattern.gif)

## Proxi Design Pattern
Provide a surrogate or placeholder for another object to control access to it.

![7](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLProxiDesignPattern.gif)

## Adapter Design Pattern
Convert the interface of a class into another interface clients expect. Adapter (or Wrapper) lets classes work together that couldn't otherwise because of incompatible interfaces. Adapter pattern's motivation is that we can reuse existing software if we can modify the interface.

![8](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLAdapterDesignPattern.gif)

## Abstract Factory Pattern
The abstract factory pattern provides a way to encapsulate a group of individual factories that have a common theme without specifying their concrete classes.[1] In normal usage, the client software creates a concrete implementation of the abstract factory and then uses the generic interface of the factory to create the concrete objects that are part of the theme. The client doesn't know (or care) which concrete objects it gets from each of these internal factories, since it uses only the generic interfaces of their products.[1] This pattern separates the details of implementation of a set of objects from their general usage and relies on object composition, as object creation is implemented in methods exposed in the factory interface.

![9](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLAbstractFactoryPattern.png)

## Prototype Design Pattern
Prototype allows us to hide the complexity of making new instances from the client. In this sample, we used prototype manager to set the registry of concrete prototypes.