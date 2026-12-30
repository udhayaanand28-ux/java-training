# Day 7 — Arrays and Matrices

## 1. Find the missing number

An array contains `n - 1` distinct numbers from `1` through `n`. Subtract the
sum of the array elements from the expected sum of that range.

Sample input:

```text
6
1 2 3 4 5
```

Sample output:

```text
6
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        long expectedSum = (long) n * (n + 1) / 2;
        long actualSum = 0;

        for (int i = 0; i < n - 1; i++) {
            actualSum += sc.nextInt();
        }

        System.out.println(expectedSum - actualSum);
        sc.close();
    }
}
```

Time complexity: `O(n)`. Extra space: `O(1)`. This assumes the input contains
exactly the distinct values from `1` through `n`, with one value missing.

## 2. Find a majority element with Boyer–Moore voting

A majority element occurs more than `n / 2` times. Boyer–Moore voting finds a
candidate in one pass; a second pass is required to verify that the candidate
actually is a majority.

Sample input:

```text
5
1 2 1 1 3
```

Sample output:

```text
1
```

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

        int candidate = 0;
        int votes = 0;
        for (int value : arr) {
            if (votes == 0) {
                candidate = value;
            }
            votes += value == candidate ? 1 : -1;
        }

        int occurrences = 0;
        for (int value : arr) {
            if (value == candidate) {
                occurrences++;
            }
        }

        if (occurrences > n / 2) {
            System.out.println(candidate);
        } else {
            System.out.println("No Majority");
        }
        sc.close();
    }
}
```

Time complexity: `O(n)`. Extra space: `O(n)` for the input array; the voting
algorithm itself uses `O(1)` extra space.

### Frequency-array approach

A frequency array stores how often each value occurs. This version assumes all
input values are nonnegative and reasonably small, because the array size
depends on the largest value.

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        int max = 0;

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
            if (arr[i] < 0) {
                throw new IllegalArgumentException("Values must be nonnegative");
            }
            max = Math.max(max, arr[i]);
        }

        int[] frequency = new int[max + 1];
        for (int value : arr) {
            frequency[value]++;
        }

        int mostFrequent = 0;
        int maxFrequency = 0;
        for (int value = 0; value < frequency.length; value++) {
            if (frequency[value] > maxFrequency) {
                maxFrequency = frequency[value];
                mostFrequent = value;
            }
        }

        if (maxFrequency > n / 2) {
            System.out.println(mostFrequent);
        } else {
            System.out.println("No Majority");
        }
        sc.close();
    }
}
```

Use a map-based frequency count when values may be negative or very large.

## 3. Multidimensional arrays

An array with more than one index is a multidimensional array. For example,
`int[][] matrix = new int[rows][columns];` creates a two-dimensional array.
The first index selects a row and the second selects a column.

## 4. Sum the upper and lower triangles

For a square matrix, positions where `row < column` are above the main
diagonal, and positions where `row > column` are below it. The diagonal is
excluded from both sums.

Sample input:

```text
4
1 0 5 2
1 2 0 1
0 2 2 1
1 5 5 5
```

Sample output:

```text
Upper sum: 9
Lower sum: 14
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[][] matrix = new int[n][n];

        for (int row = 0; row < n; row++) {
            for (int column = 0; column < n; column++) {
                matrix[row][column] = sc.nextInt();
            }
        }

        long upperSum = 0;
        long lowerSum = 0;
        for (int row = 0; row < n; row++) {
            for (int column = 0; column < n; column++) {
                if (row < column) {
                    upperSum += matrix[row][column];
                } else if (row > column) {
                    lowerSum += matrix[row][column];
                }
            }
        }

        System.out.println("Upper sum: " + upperSum);
        System.out.println("Lower sum: " + lowerSum);
        sc.close();
    }
}
```

## 5. Transpose a matrix

The transpose swaps rows and columns. A matrix with `r` rows and `c` columns
becomes one with `c` rows and `r` columns.

Sample input:

```text
2 3
1 2 3
4 5 6
```

Sample output:

```text
1 4
2 5
3 6
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int rows = sc.nextInt();
        int columns = sc.nextInt();
        int[][] matrix = new int[rows][columns];

        for (int row = 0; row < rows; row++) {
            for (int column = 0; column < columns; column++) {
                matrix[row][column] = sc.nextInt();
            }
        }

        for (int column = 0; column < columns; column++) {
            for (int row = 0; row < rows; row++) {
                System.out.print(matrix[row][column]);
                if (row < rows - 1) {
                    System.out.print(" ");
                }
            }
            System.out.println();
        }
        sc.close();
    }
}
```

## 6. Count islands with depth-first search

Treat each `1` as land and each `0` as water. Each time an unvisited land cell
is found, start a depth-first search (DFS) to mark all connected land cells.
This example uses four-way connectivity: up, down, left, and right.

Sample input:

```text
3 3
1 0 0
0 1 1
0 1 0
```

Sample output:

```text
2
```

```java
import java.util.Scanner;

class Main {
    private static void visit(int[][] grid, int row, int column) {
        if (row < 0 || row >= grid.length
                || column < 0 || column >= grid[0].length
                || grid[row][column] == 0) {
            return;
        }

        grid[row][column] = 0;
        visit(grid, row + 1, column);
        visit(grid, row - 1, column);
        visit(grid, row, column + 1);
        visit(grid, row, column - 1);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int rows = sc.nextInt();
        int columns = sc.nextInt();
        int[][] grid = new int[rows][columns];

        for (int row = 0; row < rows; row++) {
            for (int column = 0; column < columns; column++) {
                grid[row][column] = sc.nextInt();
            }
        }

        int islands = 0;
        for (int row = 0; row < rows; row++) {
            for (int column = 0; column < columns; column++) {
                if (grid[row][column] == 1) {
                    islands++;
                    visit(grid, row, column);
                }
            }
        }

        System.out.println(islands);
        sc.close();
    }
}
```

The DFS marks cells by changing them to `0`, so the input grid is modified.
Time complexity is `O(rows * columns)`. Recursive DFS can use up to
`O(rows * columns)` call-stack space.

If diagonal neighbors should also connect, visit the four diagonal directions
in addition to the four directions above. That is still DFS/flood fill, not
backtracking: cells remain marked after a visit instead of being restored
when a recursive call returns.

## 7. Rotting oranges with breadth-first search

Each minute, a rotten orange infects fresh oranges directly above, below, left,
or right. Breadth-first search (BFS) processes all oranges at the same distance
from the initially rotten oranges together. The grid uses `0` for empty,
`1` for fresh, and `2` for rotten.

Sample input:

```text
3 3
2 1 1
1 1 0
0 1 1
```

Sample output:

```text
4
```

```java
import java.util.ArrayDeque;
import java.util.Queue;
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int rows = sc.nextInt();
        int columns = sc.nextInt();
        int[][] grid = new int[rows][columns];
        Queue<Integer> rotten = new ArrayDeque<>();
        int fresh = 0;

        for (int row = 0; row < rows; row++) {
            for (int column = 0; column < columns; column++) {
                grid[row][column] = sc.nextInt();
                if (grid[row][column] == 2) {
                    rotten.add(row * columns + column);
                } else if (grid[row][column] == 1) {
                    fresh++;
                }
            }
        }

        int minutes = 0;
        int[] rowStep = {1, -1, 0, 0};
        int[] columnStep = {0, 0, 1, -1};

        while (fresh > 0 && !rotten.isEmpty()) {
            int levelSize = rotten.size();
            boolean infectedThisMinute = false;

            for (int i = 0; i < levelSize; i++) {
                int position = rotten.remove();
                int row = position / columns;
                int column = position % columns;

                for (int direction = 0; direction < 4; direction++) {
                    int nextRow = row + rowStep[direction];
                    int nextColumn = column + columnStep[direction];
                    if (nextRow >= 0 && nextRow < rows
                            && nextColumn >= 0 && nextColumn < columns
                            && grid[nextRow][nextColumn] == 1) {
                        grid[nextRow][nextColumn] = 2;
                        fresh--;
                        rotten.add(nextRow * columns + nextColumn);
                        infectedThisMinute = true;
                    }
                }
            }

            if (infectedThisMinute) {
                minutes++;
            }
        }

        System.out.println(fresh == 0 ? minutes : -1);
        sc.close();
    }
}
```

Time complexity: `O(rows * columns)`. Extra space: `O(rows * columns)` for the
queue. If any fresh orange cannot be reached, the program prints `-1`; if
there are no fresh oranges initially, it prints `0`.
