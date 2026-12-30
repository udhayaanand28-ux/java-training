# Day 10 — Constructors, `static`, and Method Overloading

## 1. Electricity bill using a constructor

The bill uses these slabs:

| Units | Charge |
| --- | --- |
| First 100 | 50 fixed + 2 per unit |
| 101–200 | 250 fixed + 3 per unit above 100 |
| Above 200 | 550 fixed + 5 per unit above 200 |

The constructor initializes the consumer details. `calculateBill` uses a local
variable for the remaining units so calling it more than once returns the same
bill.

```java
import java.util.Scanner;

class Sample {
    private final int no;
    private final int units;
    private final String name;

    public Sample(int no, String name, int units) {
        this.no = no;
        this.name = name;
        this.units = units;
    }

    public double calculateBill() {
        if (units > 200) {
            return 550 + (units - 200) * 5;
        }
        if (units >= 101) {
            return 250 + (units - 100) * 3;
        }
        return 50 + units * 2;
    }

    public void displayBill() {
        System.out.println(no + " " + name);
        System.out.printf("%.2f%n", calculateBill());
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        String name = sc.next();
        int units = sc.nextInt();

        Sample consumer = new Sample(number, name, units);
        consumer.displayBill();
        sc.close();
    }
}
```

## 2. Constructors

A constructor has the same name as its class and has no return type, not even
`void`. It is called automatically when an object is created with `new`.

If a class declares no constructor, Java provides an implicit no-argument
constructor. Once any constructor is declared, Java does not provide that
implicit constructor; add one explicitly if it is needed.

The `Sample` constructor above is a parameterized constructor. A class can
provide multiple constructors with different parameter lists; this is
constructor overloading.

## 3. The `static` keyword

`static` members belong to the class rather than to an individual object.
Call a static method through its class name, such as
`Sample1.displayBill()`.

- A static method can directly use static fields and call static methods.
- It cannot directly use instance fields or call instance methods; it needs
  an object to do so.
- A static method cannot use `this` or `super`.

Here, the static `main` method calls another static method. That method creates
a `Sample` object because the consumer details and bill method are instance
members.

```java
import java.util.Scanner;

class Sample {
    private final int no;
    private final int units;
    private final String name;

    public Sample(int no, String name, int units) {
        this.no = no;
        this.name = name;
        this.units = units;
    }

    public double calculateBill() {
        if (units > 200) {
            return 550 + (units - 200) * 5;
        }
        if (units >= 101) {
            return 250 + (units - 100) * 3;
        }
        return 50 + units * 2;
    }
}

class Sample1 {
    public static void displayBill() {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        String name = sc.next();
        int units = sc.nextInt();

        Sample consumer = new Sample(number, name, units);
        System.out.println(number + " " + name);
        System.out.printf("%.2f%n", consumer.calculateBill());
        sc.close();
    }

    public static void main(String[] args) {
        Sample1.displayBill();
    }
}
```

## 4. Polymorphism and method overloading

Polymorphism means “many forms.” Compile-time polymorphism includes
overloading: methods share a name but have different parameter lists. The
compiler selects the matching method based on the arguments.

This example overloads `calculateCost` for a square, rectangle, and circle.
Material rates are 5, 8, and 12 for material choices 1, 2, and 3 respectively.
It prints each cost in input order and then the total.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import java.util.Scanner;

class Sample {
    static double getMaterialRate(int material) {
        if (material == 1) {
            return 5;
        }
        if (material == 2) {
            return 8;
        }
        return 12;
    }

    double calculateCost(int side, int material) {
        return side * side * getMaterialRate(material);
    }

    double calculateCost(int length, int breadth, int material) {
        return length * breadth * getMaterialRate(material);
    }

    double calculateCost(double radius, int material) {
        return Math.PI * radius * radius * getMaterialRate(material);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int count = sc.nextInt();
        Sample obj = new Sample();
        List<String> costs = new ArrayList<>();
        double total = 0;

        for (int i = 0; i < count; i++) {
            int choice = sc.nextInt();
            double cost;
            switch (choice) {
                case 1:
                    int side = sc.nextInt();
                    int squareMaterial = sc.nextInt();
                    cost = obj.calculateCost(side, squareMaterial);
                    costs.add(Double.toString(cost));
                    break;
                case 2:
                    int length = sc.nextInt();
                    int breadth = sc.nextInt();
                    int rectangleMaterial = sc.nextInt();
                    cost = obj.calculateCost(length, breadth, rectangleMaterial);
                    costs.add(Double.toString(cost));
                    break;
                case 3:
                    double radius = sc.nextDouble();
                    int circleMaterial = sc.nextInt();
                    cost = obj.calculateCost(radius, circleMaterial);
                    costs.add(String.format(Locale.ROOT, "%.2f", cost));
                    break;
                default:
                    throw new IllegalArgumentException("Unknown shape choice: " + choice);
            }
            total += cost;
        }

        for (String cost : costs) {
            System.out.println(cost);
        }
        System.out.printf(Locale.ROOT, "%.2f%n", total);
        sc.close();
    }
}
```

Sample input:

```text
3
1 4 1
2 5 3 2
3 2.0 1
```

Sample output:

```text
80.0
120.0
62.83
262.83
```
