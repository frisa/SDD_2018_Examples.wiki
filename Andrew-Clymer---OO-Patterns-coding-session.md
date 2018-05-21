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
Encapsulates a request as an object, thereby letting us parameterize other objects with different requests, queue or log requests, and support undoable operations.

![5](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLCommandDesignPattern.gif)

## Observer Design Pattern
Observer Pattern's intent is to define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

![6](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLObserverDesignPattern.gif)

## Proxi Design Pattern
Provide a surrogate or placeholder for another object to control access to it.

![7](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLProxiDesignPattern.gif)

## Adapter Design Pattern
Convert the interface of a class into another interface clients expect. Adapter (or Wrapper) lets classes work together that couldn't otherwise because of incompatible interfaces. Adapter pattern's motivation is that we can reuse existing software if we can modify the interface.

![8](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLAdapterDesignPattern.gif)

## Abstract Factory Pattern
Provide an interface for creating families of related or dependent objects without specifying their concrete classes.
Abstract Factory pattern lets a class defer instantiation to subclasses. To name the method more descriptively, it can be named as Factory and Product Family Method.

![9](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/UMLAbstractFactoryPattern.png)

## Prototype Design Pattern
Prototype allows us to hide the complexity of making new instances from the client. In this sample, we used prototype manager to set the registry of concrete prototypes.