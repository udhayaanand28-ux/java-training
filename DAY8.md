# Day 8 — Two Pointers, Loops, and Strings

## 1. Container With Most Water

Given an array where each value represents a vertical line's height, choose
two lines that can hold the most water. The container's area is the shorter
line's height multiplied by the distance between the lines.

The two-pointer approach starts with the widest possible container. After
checking its area, move the pointer at the shorter line inward: moving the
taller line cannot improve the limiting height and makes the width smaller.

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0;
        int right = height.length - 1;
        int maxArea = 0;

        while (left < right) {
            int area = Math.min(height[left], height[right]) * (right - left);
            maxArea = Math.max(maxArea, area);

            if (height[left] <= height[right]) {
                left++;
            } else {
                right--;
            }
        }

        return maxArea;
    }
}
```

Time complexity: `O(n)`. Extra space: `O(1)`.

## 2. Minimum ship capacity to deliver packages within a number of days

Packages must be loaded in the given order, and a package cannot be split.
Find the smallest ship capacity that delivers all packages within the given
number of days. The capacity must be at least the heaviest package and at most
the sum of all package weights. Binary search this range instead of increasing
the capacity one unit at a time.

Sample input:

```text
10 5
1 2 3 4 5 6 7 8 9 10
```

Sample output:

```text
15
```

```java
import java.util.Scanner;

class Main {
    private static int daysNeeded(int[] weights, long capacity) {
        int days = 1;
        long load = 0;

        for (int weight : weights) {
            if (load + weight > capacity) {
                days++;
                load = 0;
            }
            load += weight;
        }

        return days;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int allowedDays = sc.nextInt();
        int[] weights = new int[n];
        long low = 0;
        long high = 0;

        for (int i = 0; i < n; i++) {
            weights[i] = sc.nextInt();
            low = Math.max(low, weights[i]);
            high += weights[i];
        }

        while (low < high) {
            long capacity = low + (high - low) / 2;
            if (daysNeeded(weights, capacity) <= allowedDays) {
                high = capacity;
            } else {
                low = capacity + 1;
            }
        }

        System.out.println(low);
        sc.close();
    }
}
```

Time complexity: `O(n log(sum of weights))`. Extra space: `O(n)` for the
weights array. This assumes `n` and `allowedDays` are positive and weights are
nonnegative.

## 3. Enhanced `for` loop

The enhanced `for` loop (also called the for-each loop) visits each element of
an array or collection in order. Use it when the element's index is not
needed.

```java
for (int value : arr) {
    System.out.print(value + " ");
}
```

## 4. Strings

A Java `String` is an immutable sequence of characters. The `String` class is
in the `java.lang` package, so it does not need to be imported.

Common methods:

| Method | Purpose |
| --- | --- |
| `length()` | Returns the number of characters. |
| `toLowerCase()` / `toUpperCase()` | Returns a case-converted string. |
| `trim()` | Removes leading and trailing characters with code points up to U+0020. |
| `concat(other)` | Returns this string followed by `other`. |
| `replace(old, replacement)` | Replaces matching characters or character sequences. |
| `equals(other)` | Compares string contents and returns a boolean. |
| `charAt(index)` | Returns the character at a zero-based index. |
| `indexOf(value)` | Returns the first matching index, or `-1` if not found. |
| `toCharArray()` | Copies the string's characters into a `char[]`. |

Use `equals` rather than `==` to compare string contents.

## 5. Check whether a string is a palindrome

A palindrome reads the same forward and backward. Compare characters from
both ends, moving toward the middle. This version is case-sensitive and treats
spaces and punctuation as characters.

Sample input:

```text
malayalam
```

Sample output:

```text
palindrome
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();
        int left = 0;
        int right = s.length() - 1;
        boolean isPalindrome = true;

        while (left < right) {
            if (s.charAt(left) != s.charAt(right)) {
                isPalindrome = false;
                break;
            }
            left++;
            right--;
        }

        System.out.println(isPalindrome ? "palindrome" : "not palindrome");
        sc.close();
    }
}
```

Time complexity: `O(n)`. Extra space: `O(1)`.

## 6. Count uppercase, lowercase, digits, spaces, and special characters

Read a full line and classify each character. In this example, a space means
the literal space character `' '`; tabs and other whitespace are counted as
special characters.

Sample input:

```text
Hi Hello World1234
```

Sample output:

```text
3 9 4 2 0
```

The output order is uppercase, lowercase, digits, spaces, and special
characters.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();
        int uppercase = 0;
        int lowercase = 0;
        int digits = 0;
        int spaces = 0;
        int special = 0;

        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            if (Character.isUpperCase(ch)) {
                uppercase++;
            } else if (Character.isLowerCase(ch)) {
                lowercase++;
            } else if (ch >= '0' && ch <= '9') {
                digits++;
            } else if (ch == ' ') {
                spaces++;
            } else {
                special++;
            }
        }

        System.out.println(uppercase + " " + lowercase + " " + digits + " "
                + spaces + " " + special);
        sc.close();
    }
}
```

Time complexity: `O(n)`. Extra space: `O(1)`.
