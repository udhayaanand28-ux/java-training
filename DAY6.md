# Day 6 — Trapping Rain Water

Given the heights of bars of width 1, calculate how much water remains between
the bars after it rains. For each position, the water level is limited by the
shorter of the tallest bars to its left and right.

Sample input:

```text
10
7 0 4 2 5 0 6 4 0 5
```

Sample output:

```text
25
```

## 1. Check both sides for every position

For each interior bar, find the maximum height to its left and right. Add the
difference between the shorter maximum and the bar's height when that
difference is positive.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] height = new int[n];
        for (int i = 0; i < n; i++) {
            height[i] = sc.nextInt();
        }

        long water = 0;
        for (int i = 1; i < n - 1; i++) {
            int leftMax = 0;
            int rightMax = 0;

            for (int j = 0; j < i; j++) {
                leftMax = Math.max(leftMax, height[j]);
            }
            for (int j = i + 1; j < n; j++) {
                rightMax = Math.max(rightMax, height[j]);
            }

            int boundary = Math.min(leftMax, rightMax);
            if (boundary > height[i]) {
                water += boundary - height[i];
            }
        }

        System.out.println(water);
        sc.close();
    }
}
```

Time complexity: `O(n²)`. Extra space: `O(1)`.

## 2. Precompute the maximums (dynamic programming)

Build arrays where `leftMax[i]` is the tallest bar from the start through `i`,
and `rightMax[i]` is the tallest bar from `i` through the end. Then calculate
the water above each bar in constant time.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] height = new int[n];
        for (int i = 0; i < n; i++) {
            height[i] = sc.nextInt();
        }

        if (n < 3) {
            System.out.println(0);
            sc.close();
            return;
        }

        int[] leftMax = new int[n];
        int[] rightMax = new int[n];
        leftMax[0] = height[0];
        for (int i = 1; i < n; i++) {
            leftMax[i] = Math.max(leftMax[i - 1], height[i]);
        }

        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = Math.max(rightMax[i + 1], height[i]);
        }

        long water = 0;
        for (int i = 0; i < n; i++) {
            water += Math.min(leftMax[i], rightMax[i]) - height[i];
        }

        System.out.println(water);
        sc.close();
    }
}
```

Time complexity: `O(n)`. Extra space: `O(n)`.

## 3. Two pointers

Start at both ends and keep track of the tallest bar seen from each side. Move
the pointer on the side with the shorter current bar: that side's maximum
determines the water level there, so its contribution can be calculated
without precomputing arrays.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] height = new int[n];
        for (int i = 0; i < n; i++) {
            height[i] = sc.nextInt();
        }

        int left = 0;
        int right = n - 1;
        int leftMax = 0;
        int rightMax = 0;
        long water = 0;

        while (left < right) {
            if (height[left] < height[right]) {
                if (height[left] >= leftMax) {
                    leftMax = height[left];
                } else {
                    water += leftMax - height[left];
                }
                left++;
            } else {
                if (height[right] >= rightMax) {
                    rightMax = height[right];
                } else {
                    water += rightMax - height[right];
                }
                right--;
            }
        }

        System.out.println(water);
        sc.close();
    }
}
```

Time complexity: `O(n)`. Extra space: `O(1)`.

All three solutions assume nonnegative bar heights. The accumulated water uses
`long` so the result can exceed the range of an `int`.
