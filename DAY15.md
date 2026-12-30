# Day 15 — Binary Search and Sorting

## Binary Search

Binary search finds a value in a **sorted** array by repeatedly discarding half of the remaining search range. It takes `O(log N)` time and, in its iterative form, `O(1)` auxiliary space.

For an inclusive range `[left, right]`:

1. Start with `left = 0` and `right = N - 1`.
2. Calculate `mid = left + (right - left) / 2` to avoid integer overflow.
3. If `arr[mid]` is the key, return `mid`.
4. If `arr[mid] < key`, continue with `left = mid + 1`; otherwise continue with `right = mid - 1`.
5. If `left > right`, the key is not present.

The array must be sorted in ascending order for this version of binary search.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int key = sc.nextInt();
        int left = 0;
        int right = n - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (arr[mid] == key) {
                System.out.println("found:" + mid);
                return;
            } else if (arr[mid] < key) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        System.out.println("element is not found");
    }
}
```

Example input:

```text
10
10 15 20 25 30 35 40 45 50 55
35
```

Output:

```text
found:5
```

### Recursive Binary Search

The same search can be written recursively. This version uses `O(log N)` call-stack space in the worst case.

```java
import java.util.Scanner;

class Main {
    static int binarySearch(int[] arr, int left, int right, int key) {
        if (left > right) {
            return -1;
        }

        int mid = left + (right - left) / 2;
        if (arr[mid] == key) {
            return mid;
        }
        if (arr[mid] < key) {
            return binarySearch(arr, mid + 1, right, key);
        }
        return binarySearch(arr, left, mid - 1, key);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int key = sc.nextInt();
        System.out.println(binarySearch(arr, 0, n - 1, key));
    }
}
```

## Search Insert Position (Lower Bound)

Given a sorted array of distinct values, find the index of `key` if it exists. Otherwise, return the index where it can be inserted to keep the array sorted. The array is not modified.

A lower bound is the first index whose value is greater than or equal to the key. Use a half-open search range `[left, right)`, initially `[0, N)`. When the loop ends, `left` is the answer, including when the key belongs at the end of the array.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int key = sc.nextInt();
        int left = 0;
        int right = n;

        while (left < right) {
            int mid = left + (right - left) / 2;
            if (arr[mid] < key) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }

        System.out.println(left);
    }
}
```

Examples for `[1, 3, 5, 6]`:

| Key | Result | Meaning |
|---:|---:|---|
| `5` | `2` | Existing value at index 2 |
| `2` | `1` | Insert before 3 |
| `7` | `4` | Insert after the last value |

Time complexity is `O(log N)` and auxiliary space is `O(1)`.

## First and Last Occurrence

In a sorted array with duplicates, ordinary binary search may return any matching index. To find the full range, run two bound searches:

- **Lower bound:** first index with value greater than or equal to the key.
- **Upper bound:** first index with value greater than the key.

If the lower bound is `N` or does not contain the key, print `-1 -1 0`. Otherwise, the last occurrence is `upperBound - 1`, and the count is `upperBound - lowerBound`.

```java
import java.util.Scanner;

class Main {
    static int lowerBound(int[] arr, int key) {
        int left = 0;
        int right = arr.length;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (arr[mid] < key) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        return left;
    }

    static int upperBound(int[] arr, int key) {
        int left = 0;
        int right = arr.length;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (arr[mid] <= key) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        return left;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int key = sc.nextInt();
        int first = lowerBound(arr, key);

        if (first == n || arr[first] != key) {
            System.out.println("-1 -1 0");
        } else {
            int afterLast = upperBound(arr, key);
            int last = afterLast - 1;
            int count = afterLast - first;
            System.out.println(first + " " + last + " " + count);
        }
    }
}
```

For input array `[10, 20, 20, 20, 20, 30, 40]` and key `20`, the output is:

```text
1 4 4
```

Both searches take `O(log N)` time; total auxiliary space is `O(1)`. The array is not modified.

## Sorting

Sorting arranges array elements in ascending or descending order. These examples sort in ascending order.

### Bubble Sort

Bubble sort repeatedly compares adjacent values and swaps them if they are out of order. After each pass, the largest remaining value moves to the end. Its average and worst-case time complexity is `O(N^2)`; its auxiliary space is `O(1)`.

```java
import java.util.Scanner;

class Bubble {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < n - i - 1; j++) {
                if (arr[j] > arr[j + 1]) {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }

        for (int value : arr) {
            System.out.print(value + " ");
        }
    }
}
```

### Selection Sort

Selection sort finds the smallest value in the unsorted portion and swaps it into the next position. Its time complexity is `O(N^2)` and its auxiliary space is `O(1)`.

```java
import java.util.Scanner;

class Selection {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        for (int i = 0; i < n - 1; i++) {
            int min = i;
            for (int j = i + 1; j < n; j++) {
                if (arr[j] < arr[min]) {
                    min = j;
                }
            }

            int temp = arr[i];
            arr[i] = arr[min];
            arr[min] = temp;
        }

        for (int value : arr) {
            System.out.print(value + " ");
        }
    }
}
```
