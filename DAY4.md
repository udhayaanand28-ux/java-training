# Day 4 — Patterns, Number Manipulation, and Recursion

## 1. Print a concentric number pattern

Read the number of rows and print a square whose values increase toward the
center.

Sample input:

```text
6
```

Sample output:

```text
111111
122221
123321
123321
122221
111111
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int size = sc.nextInt();

        for (int i = 1; i <= size; i++) {
            for (int j = 1; j <= size; j++) {
                int top = i;
                int left = j;
                int bottom = size - i + 1;
                int right = size - j + 1;
                int value = Math.min(Math.min(top, bottom),
                        Math.min(left, right));
                System.out.print(value);
            }
            System.out.println();
        }
        sc.close();
    }
}
```

## 2. Print a clockwise spiral of numbers

Fill each outer layer clockwise, then continue inward.

Sample input:

```text
6
```

Sample output:

```text
1 2 3 4 5 6
20 21 22 23 24 7
19 32 33 34 25 8
18 31 36 35 26 9
17 30 29 28 27 10
16 15 14 13 12 11
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int size = sc.nextInt();

        for (int i = 0; i < size; i++) {
            for (int j = 0; j < size; j++) {
                int layer = Math.min(Math.min(i, j),
                        Math.min(size - i - 1, size - j - 1));
                int width = size - 2 * layer;
                int start = size * size - width * width + 1;
                int value;

                if (i == layer) {
                    value = start + j - layer;
                } else if (j == size - layer - 1) {
                    value = start + width - 1 + i - layer;
                } else if (i == size - layer - 1) {
                    value = start + 3 * (width - 1) - j + layer;
                } else {
                    value = start + 4 * (width - 1) - i + layer;
                }
                System.out.print(value + " ");
            }
            System.out.println();
        }
        sc.close();
    }
}
```

## 3. Reverse an integer

The remainder operation preserves the sign of a negative input, so this also
reverses negative numbers.

Sample input:

```text
-1012
```

Sample output:

```text
-2101
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        int reversed = 0;

        while (number != 0) {
            int digit = number % 10;
            reversed = reversed * 10 + digit;
            number /= 10;
        }

        System.out.println(reversed);
        sc.close();
    }
}
```

## 4. Check whether a number is prime

Check divisors only up to the square root of the input. Numbers less than 2
are not prime.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        boolean isPrime = number >= 2;

        for (int divisor = 2;
             isPrime && divisor <= number / divisor;
             divisor++) {
            if (number % divisor == 0) {
                isPrime = false;
            }
        }

        System.out.println(isPrime ? "prime number" : "not prime number");
        sc.close();
    }
}
```

## 5. Check whether a number is an Adam number

A number is an Adam number when the reverse of its square is equal to the
square of its reverse. For example, `12` is an Adam number:
`12² = 144`, and `21² = 441`, whose reverse is `144`.

```java
import java.util.Scanner;

class Main {
    static long reverse(long number) {
        long reversed = 0;
        while (number != 0) {
            reversed = reversed * 10 + number % 10;
            number /= 10;
        }
        return reversed;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        long number = sc.nextLong();
        long square = number * number;
        long reversed = reverse(number);
        long reverseOfReverseSquare = reverse(reversed * reversed);

        if (reverseOfReverseSquare == square) {
            System.out.println("Adam number");
        } else {
            System.out.println("Not Adam number");
        }
        sc.close();
    }
}
```

## 6. Print prime numbers in a range

Read the inclusive lower and upper bounds and print the primes separated by
commas.

```java
import java.util.Scanner;

class Main {
    static boolean isPrime(int number) {
        if (number < 2) {
            return false;
        }
        for (int divisor = 2; divisor <= number / divisor; divisor++) {
            if (number % divisor == 0) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int start = sc.nextInt();
        int end = sc.nextInt();
        boolean first = true;

        for (int number = start; number <= end; number++) {
            if (isPrime(number)) {
                if (!first) {
                    System.out.print(",");
                }
                System.out.print(number);
                first = false;
            }
        }
        System.out.println();
        sc.close();
    }
}
```

## 7. The secret locker verification

A password is accepted when the sum of its digits equals the product of its
digits. The input is a positive integer.

Sample input:

```text
123
```

Sample output:

```text
Accepted
```

### Iterative solution

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        int sum = 0;
        int product = 1;

        while (number > 0) {
            int digit = number % 10;
            sum += digit;
            product *= digit;
            number /= 10;
        }

        System.out.println(sum == product ? "Accepted" : "Rejected");
        sc.close();
    }
}
```

### Recursive solution

```java
import java.util.Scanner;

class Main {
    static void verify(int number, int sum, int product) {
        if (number == 0) {
            System.out.println(sum == product ? "Accepted" : "Rejected");
            return;
        }

        int digit = number % 10;
        verify(number / 10, sum + digit, product * digit);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        verify(sc.nextInt(), 0, 1);
        sc.close();
    }
}
```

## 8. Calculate a factorial recursively

The factorial of `n` is the product of all positive integers up to `n`.
`0!` is `1`. This example expects a nonnegative input.

```java
import java.util.Scanner;

class Main {
    static long factorial(int number) {
        if (number <= 1) {
            return 1;
        }
        return number * factorial(number - 1);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println(factorial(sc.nextInt()));
        sc.close();
    }
}
```

For `5`, the calls expand as `5 × factorial(4)`, `4 × factorial(3)`,
`3 × factorial(2)`, `2 × factorial(1)`, and `1`.

## 9. Reverse a number recursively

```java
import java.util.Scanner;

class Main {
    static int reverse(int number, int reversed) {
        if (number == 0) {
            return reversed;
        }
        return reverse(number / 10, reversed * 10 + number % 10);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        System.out.println(reverse(number, 0));
        sc.close();
    }
}
```

## 10. Print Fibonacci numbers recursively

Print the first `n` Fibonacci numbers, beginning with `0`. This direct recursive
version is intended for small inputs because it repeats calculations.

```java
import java.util.Scanner;

class Main {
    static int fibonacci(int number) {
        if (number == 0) {
            return 0;
        }
        if (number == 1) {
            return 1;
        }
        return fibonacci(number - 1) + fibonacci(number - 2);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int count = sc.nextInt();
        for (int i = 0; i < count; i++) {
            System.out.println(fibonacci(i));
        }
        sc.close();
    }
}
```

## 11. Check for an Armstrong number

An Armstrong number is equal to the sum of its digits, each raised to the
number of digits. For example, `153 = 1³ + 5³ + 3³`.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        int original = number;
        int temp = number;
        int digits = 0;
        int sum = 0;

        while (temp > 0) {
            digits++;
            temp /= 10;
        }
        if (digits == 0) {
            digits = 1;
        }

        temp = number;
        while (temp > 0) {
            int digit = temp % 10;
            sum += (int) Math.pow(digit, digits);
            temp /= 10;
        }

        if (sum == original) {
            System.out.println(original + " is an Armstrong number");
        } else {
            System.out.println(original + " is not an Armstrong number");
        }
        sc.close();
    }
}
```

## 12. Check for a palindrome number recursively

A number is a palindrome if it is unchanged when its digits are reversed.

```java
import java.util.Scanner;

class Main {
    static int reverse(int number, int reversed) {
        if (number == 0) {
            return reversed;
        }
        return reverse(number / 10, reversed * 10 + number % 10);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        int reversed = reverse(number, 0);

        if (number >= 0 && number == reversed) {
            System.out.println(number + " is a Palindrome number");
        } else {
            System.out.println(number + " is not a Palindrome number");
        }
        sc.close();
    }
}
```

## 13. Count lamps using recursion

This recursive sum calculates `1 + 2 + ... + n`, where `n` is the number of
lamps.

```java
import java.util.Scanner;

class Main {
    static int countLamps(int number) {
        if (number <= 0) {
            return 0;
        }
        return number + countLamps(number - 1);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println(countLamps(sc.nextInt()));
        sc.close();
    }
}
```

## 14. Count arrangements using a factorial

The number of arrangements of `n` distinct objects is `n!`. This example
expects a nonnegative input.

```java
import java.util.Scanner;

class Main {
    static long countArrangements(int number) {
        if (number <= 1) {
            return 1;
        }
        return number * countArrangements(number - 1);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println(countArrangements(sc.nextInt()));
        sc.close();
    }
}
```
