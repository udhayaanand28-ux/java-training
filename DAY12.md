# Day 12 — Casting, Abstraction, Interfaces, and Collections

## 1. Reference type casting

A reference variable has a declared type, while the object it refers to has a
runtime type. Casting changes how the compiler treats that reference; it does
not convert one object into another.

### Upcasting

Upcasting assigns a subclass object to a superclass reference. It is implicit
and safe. The reference can access members declared by the superclass, while
overridden instance methods still use the object's runtime implementation.

```java
class Shape {
    void describe() {
        System.out.println("Shape");
    }
}

class Rectangle extends Shape {
    @Override
    void describe() {
        System.out.println("Rectangle");
    }

    void resize() {
        System.out.println("Resizing rectangle");
    }
}

class Main {
    public static void main(String[] args) {
        Shape shape = new Rectangle(); // upcasting
        shape.describe();              // prints "Rectangle"
    }
}
```

### Downcasting

Downcasting assigns a superclass reference to a subclass reference. It must
be explicit, and it is valid only when the referenced object really is an
instance of that subclass. An invalid cast throws `ClassCastException`.

```java
Shape shape = new Rectangle();

if (shape instanceof Rectangle) {
    Rectangle rectangle = (Rectangle) shape;
    rectangle.resize();
}
```

The cast does not change the object; it makes subclass-specific members
available through the reference after the runtime type is checked.

## 2. Multiple inheritance

Java does not allow a class to extend more than one class. For example, the
following class declaration is not valid:

```text
class C extends A, B { }
```

Allowing multiple parent classes can create ambiguity when both parents
provide an implementation of the same method (the diamond problem). Java
classes can implement multiple interfaces instead.

## 3. Abstraction and abstract classes

Abstraction exposes what an object can do while hiding implementation
details. An abstract class cannot be instantiated directly. It can contain
abstract methods (methods without a body), concrete methods, fields, and
constructors. A concrete subclass must implement every inherited abstract
method.

```java
abstract class Polygon {
    abstract double area();
    abstract double perimeter();
}

class Rectangle extends Polygon {
    private final double side1;
    private final double side2;

    Rectangle(double side1, double side2) {
        this.side1 = side1;
        this.side2 = side2;
    }

    @Override
    double area() {
        return side1 * side2;
    }

    @Override
    double perimeter() {
        return 2 * side1 + 2 * side2;
    }
}

class Main {
    public static void main(String[] args) {
        Polygon rectangle = new Rectangle(5, 10);
        System.out.println("Area of rectangle = " + rectangle.area());
        System.out.println("Perimeter of rectangle = " + rectangle.perimeter());
    }
}
```

Output:

```text
Area of rectangle = 50.0
Perimeter of rectangle = 30.0
```

An abstract class with only abstract methods is sometimes called a *pure
abstract class* in introductory material; an interface is generally the
better Java construct when only a contract is needed.

## 4. Interfaces

An interface defines a contract that implementing classes agree to fulfill.
Its abstract methods must be implemented by a concrete class. Interfaces can
also have `default` and `static` methods.

One interface can extend another:

```java
interface A extends B {
    void doA();
}
```

A class can implement more than one interface:

```java
interface Printable {
    void print();
}

interface Saveable {
    void save();
}

class Document implements Printable, Saveable {
    @Override
    public void print() {
        System.out.println("Printing document");
    }

    @Override
    public void save() {
        System.out.println("Saving document");
    }
}
```

Interface methods that are implicitly abstract are `public`, so their
implementations must also be `public`.

## 5. Collections overview

The Java Collections Framework provides interfaces and classes for working
with groups of objects. `Iterable` supports iteration, and `Collection`
extends `Iterable`. `List`, `Set`, and `Queue` are subinterfaces of
`Collection`; `Map` is a separate interface for key-value pairs.

### List

A `List` is ordered and allows duplicate elements. Common implementations
include:

- `ArrayList` — general-purpose resizable array.
- `LinkedList` — linked list that also implements `Deque`.
- `Vector` — synchronized legacy resizable array.

Common operations include `add`, `remove`, and `clear`. Lists can be sorted
with `list.sort(...)` or `Collections.sort(list)`.

### Stack

`Stack` is a legacy class with last-in, first-out operations: `push`,
`pop`, and `peek`. `peek` reads the top element without removing it, and
`isEmpty` checks whether the stack has no elements. For new code, Java's
`Deque` implementations, such as `ArrayDeque`, are generally preferred as
stacks.

### PriorityQueue

A `PriorityQueue` returns elements according to priority, not insertion
order. With natural ordering, the head is the least element; a comparator can
change the ordering. Use `offer` to add, `poll` to remove the head, and
`peek` to inspect it without removal. It is commonly implemented with a
heap.
