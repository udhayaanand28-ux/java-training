# Day 14 — Wrapper Classes, Packages, Access Specifiers, and Streams

## Wrapper Classes

Wrapper classes convert primitive data types into objects and objects back into primitive values.

These classes are available in `java.lang`, which is imported automatically.

The main wrapper operations are:

1. Convert a primitive value into a wrapper object.
2. Convert a wrapper object into a primitive value.
3. Convert a primitive value into a `String`.
4. Convert a string into a wrapper object.
5. Convert a numeric string into a primitive value.

### Primitive Value to Wrapper Object

```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        int a = 5;
        String s1 = "15";

        Integer a1 = new Integer(a);
        Integer a2 = new Integer(s1);

        System.out.println(a2 + " " + a1);
    }
}
```

Output:

```text
15 5
```

### Wrapper Object to Primitive Value

```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        Integer a = 10;
        int a1 = a.intValue();

        System.out.println(a1);
    }
}
```

Output:

```text
10
```

### Primitive Value to String

```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        int a = 100;
        String s1 = Integer.toString(a);

        System.out.println(s1);
        System.out.println(s1.getClass().getSimpleName());
    }
}
```

Output:

```text
100
String
```

### String Object to Number Object

```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        String s1 = "123";
        Integer i = Integer.valueOf(s1);

        System.out.println(i);
    }
}
```

Output:

```text
123
```

### Number String to Primitive Number

```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        int sum = 0;

        for (String arg : args) {
            int value = Integer.parseInt(arg);
            sum = sum + value;
        }

        System.out.println(sum);
    }
}
```

## Packages

A package is a collection of related classes and interfaces.

Java has two types of packages:

1. System packages
2. User-defined packages

### System Packages

Some commonly used system packages are:

- `java.lang`: Language-related classes such as `String` and `Integer`. This package is imported automatically.
- `java.io`: Input and output classes such as `FileInputStream`, `FileOutputStream`, `BufferedReader`, and `BufferedWriter`.
- `java.util`: Utility classes such as collections and queue implementations.
- `java.net`: Networking classes such as sockets.
- `java.awt`: Abstract Window Toolkit classes for graphical user interfaces.
- `java.applet`: Classes used to create and run applets.
- `java.sql`: Classes for database and SQL operations.

### User-Defined Package

A user can define a package using the `package` keyword. Classes from that package can be imported using the `import` keyword.

`College/Student.java`

```java
package College;

public class Student {
    int r;
    String n;
    double a;

    public Student(int roll, String name, double avg) {
        r = roll;
        n = name;
        a = avg;
    }

    public void print() {
        System.out.println("Student Rollno: " + r);
        System.out.println("Student Name: " + n);
        System.out.println("Student Average: " + a);
    }
}
```

`Stud.java`

```java
import College.*;

class Stud {
    public static void main(String[] args) {
        Student s1 = new Student(101, "Sabari", 95.5);
        s1.print();
    }
}
```

## Access Specifiers

Access specifiers define where a class, method, or variable can be accessed.

| Access Specifier | Same Class | Subclass in Same Package | Other Class in Same Package | Subclass in Other Package | Other Class in Other Package |
|---|---|---|---|---|---|
| `public` | Yes | Yes | Yes | Yes | Yes |
| `protected` | Yes | Yes | Yes | Yes | No |
| Friendly/package-private | Yes | Yes | Yes | No | No |
| `private` | Yes | No | No | No | No |

## Streams

A stream transfers data from one point to another.

- An input stream transfers input data from a source to the program or CPU.
- An output stream transfers output data from the program or CPU to an output device.

### Stream Types

Streams are also divided based on the type of data they handle.

#### Byte Streams

Byte streams transfer binary data in bytes:

- `BufferedInputStream`
- `BufferedOutputStream`
- `DataInputStream`
- `DataOutputStream`
- `FileInputStream`
- `FileOutputStream`
- `InputStreamReader`
- `OutputStreamWriter`

#### Character Streams

Character streams transfer text data:

- `BufferedReader`
- `BufferedWriter`
- `FileReader`
- `FileWriter`
- `InputStreamReader`
- `OutputStreamWriter`
