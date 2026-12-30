# Day 2 — Conditional Statements

## 1. Check divisibility by 3 and 5

Print `Hi` when the number is divisible by 3 and `Hello` when it is divisible
by 5. Both messages are printed when both conditions are true.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        if (n % 3 == 0) {
            System.out.println("Hi");
        }
        if (n % 5 == 0) {
            System.out.println("Hello");
        }
    }
}
```

## 2. Check whether a number is even or odd

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        if (n % 2 == 0) {
            System.out.println("even");
        } else {
            System.out.println("odd");
        }
    }
}
```

## 3. Check divisibility and the quotient's parity

Read a number and a divisor. If the number is divisible by the divisor, print
the quotient and whether it is even or odd; otherwise, print `not divisible`.
The divisor is assumed to be nonzero.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int d = sc.nextInt();

        if (n % d == 0) {
            int quotient = n / d;
            System.out.println("Divisible");
            System.out.println("Quotient:" + quotient);

            if (quotient % 2 == 0) {
                System.out.println("even");
            } else {
                System.out.println("odd");
            }
        } else {
            System.out.println("not divisible");
        }
    }
}
```

## 4. Royal Trends shopping discount

Customers receive no discount below ₹1,000, 10% from ₹1,000 through ₹4,999,
20% from ₹5,000 through ₹9,999, and 30% from ₹10,000 onward.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int amount = sc.nextInt();
        int discount;

        if (amount < 1000) {
            discount = 0;
        } else if (amount < 5000) {
            discount = amount * 10 / 100;
        } else if (amount < 10000) {
            discount = amount * 20 / 100;
        } else {
            discount = amount * 30 / 100;
        }

        int finalAmount = amount - discount;
        System.out.println("Discount: " + discount);
        System.out.println("Final amount: " + finalAmount);
    }
}
```

## 5. Switch fall-through

Without `break` statements, execution continues through the remaining cases
after a match. With `n = 2`, all statements from `case 2` onward execute.

```java
class Main {
    public static void main(String[] args) {
        int n = 2;
        int sum = 10;

        switch (n) {
            case 1:
                sum += 5;
            case 2:
                sum += 9;
            case 3:
                sum += 8;
            default:
                sum -= 5;
        }

        System.out.println(sum);
    }
}
```

## 6. Nested `while` and `do-while` loops

This example shows that `break` exits only the innermost loop. When `i` becomes
3, the `do-while` loop ends, but the outer `while` loop continues.

```java
class Main {
    public static void main(String[] args) {
        int i = 1;

        while (i < 8) {
            do {
                i++;
                if (i == 3) {
                    break;
                }
                System.out.println(i);
            } while (i < 5);
        }
    }
}
```

## 7. Stable energy code

Repeatedly replace a number with the sum of the squares of its digits. The
number is stable if the transformation reaches `1`; otherwise, it eventually
reaches the cycle containing `4`. This solution expects a nonnegative input.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        long n = sc.nextLong();

        while (n != 1 && n != 4) {
            long sum = 0;
            while (n > 0) {
                long digit = n % 10;
                sum += digit * digit;
                n /= 10;
            }
            n = sum;
        }

        if (n == 1) {
            System.out.println("Stable");
        } else {
            System.out.println("Unstable");
        }
    }
}
```
