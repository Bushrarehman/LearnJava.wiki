Abstract in Java:

Abstract Class:

A class Which contains abstract keyword is called Abstract Class.

Abstract methods:

A method that is declared as abstract and does not have implementation is known as abstract method. It can have abstract and non abstract methods.

It is a process of hiding the implementation details and only show functionality.
Its needs to be extended and its method implemented.
Abstract class never static and final.
Any class that extends an abstract class must implement all the abstract methods declared by the super class.
Abstract class inherit from other class and provide implementations abstract methods in it.

Syntax:

Abstract class class_name{ }

Example:

abstract class Car{

abstract void run();

}

class Honda extends Car

{

void run()

{

System.out.println("running very fast");

}

public static void main(String args[]){

Car obj = new Honda();

obj.run();

}
}

interfaces in java:

An interface is an reference type in java similar to a class , can contain only constants, method signatures, default methods, static methods, and nested types. only static methods,default methods contain method bodies. Interfaces cannot be instantiated—they can only be implemented by classes or extended by other interfaces.

Use of Interface through code:

interface methods{

public void add(int a, int b);

public void mult(int x, int y);

}

public class UseMethod implements methods{

public void add(int a, int b){

System.out.println("add:"+(a+b));

}

public void mult(int x, int y){

System.out.println("mult:"+(x*y));

}

void sub(int l,int m){

System.out.println("sub:"+(l-m));

}

public static void main(String arg[]){

UseMethod obj= new UseMethod();

obj.add(10,20);

obj.mult(2,5);

obj.sub(10,5);

}

}

