# Day 5 — Recursion and Dynamic Programming

## 1. Convert a decimal number to binary recursively

Read a nonnegative integer and print its binary representation. The recursive
calls process higher-order bits first; `0` is handled separately.

Sample input:

```text
10
```

Sample output:

```text
1010
```

```java
import java.util.Scanner;

public class RobotCommunicationSystem {
    public static void convertToBinary(int n) {
        if (n == 0) return;
        convertToBinary(n / 2);
        System.out.print(n % 2);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        if (n == 0) {
            System.out.println(0);
        } else {
            convertToBinary(n);
        }
    }
}
```

## 2. Count mountain-climbing routes with memoization

Count the ways to climb `n` steps when each move covers either one or two
steps. Memoization stores results for subproblems so they are not recalculated.
This example supports `n` from 0 through 45.

Sample input:

```text
5
```

Sample output:

```text
8
```

```java
import java.util.Arrays;
import java.util.Scanner;

public class MountainClimbingChallenge {
    static long[] memo = new long[46];

    public static long countWays(int n) {
        if (n <= 2) return n;
        if (memo[n] != -1) return memo[n];
        return memo[n] = countWays(n - 1) + countWays(n - 2);
    }

    public static void main(String[] args) {
        Arrays.fill(memo, -1);
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        System.out.println(countWays(n));
    }
}
```

## 3. Array processing

Array processing means storing values in an array and accessing them with
looping statements. The examples below read the array size first, followed by
the array values.

### Read and print array values

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int size = sc.nextInt();
        int[] values = new int[size];

        for (int i = 0; i < size; i++) {
            values[i] = sc.nextInt();
        }

        for (int value : values) {
            System.out.print(value + " ");
        }
        System.out.println();
        sc.close();
    }
}
```

### Sum values ending in a lucky digit

Add each array value whose last digit equals the supplied lucky digit.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int size = sc.nextInt();
        int[] values = new int[size];

        for (int i = 0; i < size; i++) {
            values[i] = sc.nextInt();
        }
        int luckyDigit = sc.nextInt();
        int sum = 0;

        for (int value : values) {
            if (Math.abs(value % 10) == luckyDigit) {
                sum += value;
            }
        }

        System.out.println(sum);
        sc.close();
    }
}
```

### Sum values containing a lucky digit

Unlike the previous example, this checks every digit and adds each matching
array value only once.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int size = sc.nextInt();
        int[] values = new int[size];

        for (int i = 0; i < size; i++) {
            values[i] = sc.nextInt();
        }
        int luckyDigit = sc.nextInt();
        int sum = 0;

        for (int value : values) {
            long remaining = Math.abs((long) value);
            if (value == 0 && luckyDigit == 0) {
                sum += value;
                continue;
            }
            while (remaining > 0) {
                if (remaining % 10 == luckyDigit) {
                    sum += value;
                    break;
                }
                remaining /= 10;
            }
        }

        System.out.println(sum);
        sc.close();
    }
}
```

### Find the minimum and maximum

This example expects at least one array value.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int size = sc.nextInt();
        int[] values = new int[size];

        for (int i = 0; i < size; i++) {
            values[i] = sc.nextInt();
        }

        int minimum = values[0];
        int maximum = values[0];
        for (int value : values) {
            if (value < minimum) {
                minimum = value;
            }
            if (value > maximum) {
                maximum = value;
            }
        }

        System.out.println("MINIMUM: " + minimum);
        System.out.println("MAXIMUM: " + maximum);
        sc.close();
    }
}
```

### Find the second-largest distinct value

If the array has no second distinct value, the program prints a message rather
than treating a duplicate maximum as the second maximum.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int size = sc.nextInt();
        int[] values = new int[size];

        for (int i = 0; i < size; i++) {
            values[i] = sc.nextInt();
        }

        int maximum = Integer.MIN_VALUE;
        int secondMaximum = Integer.MIN_VALUE;
        boolean foundMaximum = false;
        boolean foundSecondMaximum = false;

        for (int value : values) {
            if (!foundMaximum || value > maximum) {
                if (foundMaximum) {
                    secondMaximum = maximum;
                    foundSecondMaximum = true;
                }
                maximum = value;
                foundMaximum = true;
            } else if (value < maximum
                    && (!foundSecondMaximum || value > secondMaximum)) {
                secondMaximum = value;
                foundSecondMaximum = true;
            }
        }

        if (foundSecondMaximum) {
            System.out.println("Second maximum: " + secondMaximum);
        } else {
            System.out.println("No second distinct maximum");
        }
        sc.close();
    }
}
```
