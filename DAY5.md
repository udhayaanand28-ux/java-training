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
