# Day 11 — Constructor Overloading and Inheritance

## 1. Constructor overloading

Constructor overloading means defining multiple constructors in the same class
with different parameter lists. Java chooses a constructor based on the
arguments passed when an object is created.

This example calculates a bank value from weight, an experience bonus, and an
optional value bonus:

```java
import java.util.Scanner;

class Bank {
    private final int id;
    private final double weight;
    private final int experience;
    private final double value;

    Bank(int id, double weight) {
        this(id, weight, 0, 0);
    }

    Bank(int id, double weight, int experience) {
        this(id, weight, experience, 0);
    }

    Bank(int id, double weight, int experience, double value) {
        this.id = id;
        this.weight = weight;
        this.experience = experience;
        this.value = value;
    }

    double calculate() {
        double result = weight * 40;
        if (experience == 1) {
            result += 100;
        }
        if (value != 0) {
            result += value * 2 / 100;
        }
        return result;
    }

    void print() {
        System.out.printf("%d %.2f%n", id, calculate());
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice = sc.nextInt();

        switch (choice) {
            case 1:
                new Bank(sc.nextInt(), sc.nextDouble()).print();
                break;
            case 2:
                new Bank(sc.nextInt(), sc.nextDouble(), sc.nextInt()).print();
                break;
            case 3:
                new Bank(sc.nextInt(), sc.nextDouble(), sc.nextInt(),
                        sc.nextDouble()).print();
                break;
            default:
                throw new IllegalArgumentException("Unknown choice: " + choice);
        }
        sc.close();
    }
}
```

Sample input:

```text
3
104 5 1 10000
```

Sample output:

```text
104 500.00
```

## 2. Inheritance

Inheritance lets a class reuse and extend the fields and methods of another
class. The class being extended is the **superclass** (base class); the class
that extends it is the **subclass** (derived class). Use `extends` to inherit
from a class:

```text
class Subclass extends Superclass {
    // additional fields and methods
}
```

A Java class can extend only one class. Java supports single, multilevel, and
hierarchical class inheritance. Multiple inheritance of classes is not
supported; similar combinations of behavior can be modeled with interfaces.

### Single inheritance

One subclass extends one superclass. A `Rect` object can use the inherited
circle methods as well as its own rectangle methods:

```java
class Circle {
    int radius;

    void setRadius(int radius) {
        this.radius = radius;
    }

    void printArea() {
        System.out.println(3.14 * radius * radius);
    }
}

class Rect extends Circle {
    int length;
    int breadth;

    void setDimensions(int length, int breadth) {
        this.length = length;
        this.breadth = breadth;
    }

    void printRectangleArea() {
        System.out.println(length * breadth);
    }
}

class Main {
    public static void main(String[] args) {
        Rect rectangle = new Rect();
        rectangle.setRadius(14);
        rectangle.printArea();
        rectangle.setDimensions(10, 20);
        rectangle.printRectangleArea();
    }
}
```

Output:

```text
615.44
200
```

## 3. The `super` keyword

Use `super(...)` in a subclass constructor to call a superclass constructor.
It must be the first statement in the subclass constructor. `super.method()`
calls the superclass implementation of an overridden method.

```java
class Circle {
    int radius;

    Circle(int radius) {
        this.radius = radius;
    }

    void printArea() {
        System.out.println(3.14 * radius * radius);
    }
}

class Rect extends Circle {
    int length;
    int breadth;

    Rect(int radius, int length, int breadth) {
        super(radius);
        this.length = length;
        this.breadth = breadth;
    }

    void printRectangleArea() {
        System.out.println(length * breadth);
    }
}

class Main {
    public static void main(String[] args) {
        Rect rectangle = new Rect(14, 10, 20);
        rectangle.printArea();
        rectangle.printRectangleArea();
    }
}
```

Output:

```text
615.44
200
```

## 4. Method overriding

Overriding happens when a subclass provides its own implementation of an
inherited instance method with the same signature. Use `@Override` so the
compiler can check that the method really overrides a superclass method.

```java
class Circle {
    int radius;

    Circle(int radius) {
        this.radius = radius;
    }

    void print() {
        System.out.println(3.14 * radius * radius);
    }
}

class Rect extends Circle {
    int length;
    int breadth;

    Rect(int radius, int length, int breadth) {
        super(radius);
        this.length = length;
        this.breadth = breadth;
    }

    @Override
    void print() {
        super.print();
        System.out.println(length * breadth);
    }
}

class Main {
    public static void main(String[] args) {
        Rect rectangle = new Rect(14, 10, 20);
        rectangle.print();
    }
}
```

Output:

```text
615.44
200
```

## 5. The `final` keyword

- A **final variable** can be assigned only once. It is often used for
  constants, for example `static final double TAX_RATE = 0.05;`.
- A **final method** cannot be overridden by a subclass.
- A **final class** cannot be extended.

## 6. Overloading and overriding

| Overloading | Overriding |
| --- | --- |
| Same method name with different parameter lists | Subclass redefines an inherited method with the same signature |
| Usually occurs in the same class | Occurs between a superclass and subclass |
| Resolved at compile time | Selected at runtime for instance methods |
| Does not require inheritance | Requires inheritance |

Constructor overloading follows the same different-parameter-list idea, but
constructors themselves are not inherited or overridden.

## 7. `finally` and finalization

`finally` is an optional exception-handling block that runs after `try` and
`catch`, whether or not an exception was thrown. It is commonly used for
cleanup; for resources such as files, try-with-resources is usually preferred.

`finalize()` is unrelated to `finally`. The garbage collector does not
guarantee when (or whether) it will call `finalize()`, and finalization is
deprecated. Do not use it to release resources; use try-with-resources or
explicit cleanup instead.

## 8. Inheritance example: employee transport allowance

The allowance is 5% of salary for distances up to 10, 10% up to 30, and 15%
for larger distances.

```java
import java.util.Scanner;

class Employee {
    int employeeId;
    String employeeName;
    double basicSalary;

    Employee(int id, String name, double salary) {
        employeeId = id;
        employeeName = name;
        basicSalary = salary;
    }

    void displayEmployee() {
        System.out.println(employeeId + " " + employeeName);
    }
}

class TransportEmployee extends Employee {
    int distance;

    TransportEmployee(int id, String name, double salary, int distance) {
        super(id, name, salary);
        this.distance = distance;
    }

    double calculateAllowance() {
        if (distance <= 10) {
            return basicSalary * 0.05;
        }
        if (distance <= 30) {
            return basicSalary * 0.10;
        }
        return basicSalary * 0.15;
    }

    void displaySalaryDetails() {
        displayEmployee();
        System.out.printf("%.2f%n", calculateAllowance());
        System.out.printf("%.2f%n", basicSalary + calculateAllowance());
    }
}

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int id = sc.nextInt();
        sc.nextLine();
        String name = sc.nextLine();
        double salary = sc.nextDouble();
        int distance = sc.nextInt();

        TransportEmployee employee =
                new TransportEmployee(id, name, salary, distance);
        employee.displaySalaryDetails();
        sc.close();
    }
}
```

Sample input:

```text
101
Arjun
20000
8
```

Sample output:

```text
101 Arjun
1000.00
21000.00
```

## 9. Multilevel inheritance and certification

In multilevel inheritance, a class extends a class that is already a subclass:
`Student` → `AcademicRecord` → `Certification`.

```java
import java.util.Scanner;

class Student {
    int registerNumber;
    String studentName;

    Student(int number, String name) {
        registerNumber = number;
        studentName = name;
    }

    void displayStudent() {
        System.out.println(registerNumber + " " + studentName);
    }
}

class AcademicRecord extends Student {
    int mark1;
    int mark2;
    int mark3;

    AcademicRecord(int number, String name, int mark1, int mark2, int mark3) {
        super(number, name);
        this.mark1 = mark1;
        this.mark2 = mark2;
        this.mark3 = mark3;
    }

    int calculateTotal() {
        return mark1 + mark2 + mark3;
    }

    double calculateAverage() {
        return calculateTotal() / 3.0;
    }
}

class Certification extends AcademicRecord {
    Certification(int number, String name, int mark1, int mark2, int mark3) {
        super(number, name, mark1, mark2, mark3);
    }

    String determineCertificate() {
        double average = calculateAverage();
        if (average < 40) {
            return "Not Qualified";
        }
        if (average < 50) {
            return "Qualified";
        }
        if (average < 70) {
            return "Bronze";
        }
        if (average < 85) {
            return "Silver";
        }
        return "Gold";
    }

    void displayResult() {
        displayStudent();
        System.out.println(calculateTotal());
        System.out.println(calculateAverage());
        System.out.println(determineCertificate());
    }
}

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int id = sc.nextInt();
        sc.nextLine();
        String name = sc.nextLine();
        int mark1 = sc.nextInt();
        int mark2 = sc.nextInt();
        int mark3 = sc.nextInt();

        Certification student =
                new Certification(id, name, mark1, mark2, mark3);
        student.displayResult();
        sc.close();
    }
}
```

Sample input:

```text
101
loki
90 90 99
```

Sample output:

```text
101 loki
279
93.0
Gold
```

### Hierarchical inheritance

In hierarchical inheritance, multiple subclasses extend the same superclass:

```text
        A
       / \
      B   C
```
