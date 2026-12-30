# Day 3 — Loops, Number Problems, and Menus

## 1. `break`, `continue`, and labeled `break`

### Stop a loop with `break`

```java
class Main {
    public static void main(String[] args) {
        int i = 0;
        while (i < 6) {
            i++;
            if (i == 3) {
                break;
            }
            System.out.println(i);
        }
    }
}
```

Output:

```text
1
2
```

### Skip an iteration with `continue`

```java
class Main {
    public static void main(String[] args) {
        int i = 0;
        while (i < 6) {
            i++;
            if (i == 3) {
                continue;
            }
            System.out.println(i);
        }
    }
}
```

Output:

```text
1
2
4
5
6
```

### Exit an outer loop with a label

```java
class Main {
    public static void main(String[] args) {
        int i = 0;
        int j = 0;

        outer: while (i < 6) {
            i++;
            while (j < 5) {
                j++;
                if (j == 3) {
                    break outer;
                }
                System.out.println(i);
            }
        }
    }
}
```

Output:

```text
1
1
```

## 2. Calculate daily savings

Ashwin deposits an initial amount on day one and increases the deposit by a
fixed increment each day. Print the total savings and the amount deposited on
the final day.

Sample input:

```text
100 20 5
```

Sample output:

```text
Total Savings: 700
Last Day Savings: 180
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int amount = sc.nextInt();
        int increment = sc.nextInt();
        int days = sc.nextInt();
        int total = 0;
        int lastDayAmount = amount;

        for (int day = 1; day <= days; day++) {
            total += lastDayAmount;
            if (day < days) {
                lastDayAmount += increment;
            }
        }

        System.out.println("Total Savings: " + total);
        System.out.println("Last Day Savings: " + lastDayAmount);
        sc.close();
    }
}
```

## 3. Find the ticket with the highest digit total

Check each ticket in the inclusive range. If several have the same maximum
digit total, keeping the first maximum selects the smallest ticket number.

Sample input:

```text
10 30
```

Sample output:

```text
Winning Ticket: 29
Digit Total: 11
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int start = sc.nextInt();
        int end = sc.nextInt();
        int winningTicket = start;
        int maxDigitTotal = -1;

        for (int ticket = start; ticket <= end; ticket++) {
            int number = ticket;
            int digitTotal = 0;

            while (number > 0) {
                digitTotal += number % 10;
                number /= 10;
            }

            if (digitTotal > maxDigitTotal) {
                maxDigitTotal = digitTotal;
                winningTicket = ticket;
            }
        }

        System.out.println("Winning Ticket: " + winningTicket);
        System.out.println("Digit Total: " + maxDigitTotal);
        sc.close();
    }
}
```

## 4. Reduce a number to one digit

Repeatedly replace the number with the sum of its digits. Print the final
single-digit value and the number of transformations.

Sample input:

```text
9875
```

Sample output:

```text
Final Value: 2
Transformations: 3
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        int transformations = 0;

        while (number > 9) {
            int sum = 0;
            int current = number;

            while (current > 0) {
                sum += current % 10;
                current /= 10;
            }

            number = sum;
            transformations++;
        }

        System.out.println("Final Value: " + number);
        System.out.println("Transformations: " + transformations);
        sc.close();
    }
}
```

## 5. Verify a numerical identity card

Add the digits of a positive identification number. The card is accepted when
the original number is divisible by its digit total.

Sample input:

```text
18
```

Sample output:

```text
Digit Total: 9
Accepted
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int number = sc.nextInt();
        int current = number;
        int digitTotal = 0;

        while (current > 0) {
            digitTotal += current % 10;
            current /= 10;
        }

        System.out.println("Digit Total: " + digitTotal);
        if (number % digitTotal == 0) {
            System.out.println("Accepted");
        } else {
            System.out.println("Not accepted");
        }
        sc.close();
    }
}
```

## 6. Calculate the garden expenditure

The pathway lies between the fountain and the outer garden. The grass occupies
the area outside the pathway. Use the given costs per square metre.

Input order: garden radius, fountain radius, pathway width, tile cost, grass
cost.

Sample input:

```text
20 5 3 100 50
```

Sample output:

```text
Pathway Area: 122.52
Grass Area: 1055.58
Total Cost: 65030.97
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double gardenRadius = sc.nextDouble();
        double fountainRadius = sc.nextDouble();
        double pathwayWidth = sc.nextDouble();
        double tileCost = sc.nextDouble();
        double grassCost = sc.nextDouble();

        double pathwayOuterRadius = fountainRadius + pathwayWidth;
        double pathwayArea = Math.PI
                * (pathwayOuterRadius * pathwayOuterRadius
                - fountainRadius * fountainRadius);
        double grassArea = Math.PI
                * (gardenRadius * gardenRadius
                - pathwayOuterRadius * pathwayOuterRadius);
        double totalCost = pathwayArea * tileCost + grassArea * grassCost;

        System.out.printf("Pathway Area: %.2f%n", pathwayArea);
        System.out.printf("Grass Area: %.2f%n", grassArea);
        System.out.printf("Total Cost: %.2f%n", totalCost);
        sc.close();
    }
}
```

## 7. Print a hollow right triangle

Sample input:

```text
5
```

Sample output:

```text
*
**
* *
*  *
*****
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int rows = sc.nextInt();

        for (int i = 1; i <= rows; i++) {
            for (int j = 1; j <= i; j++) {
                if (j == 1 || j == i || i == rows) {
                    System.out.print("*");
                } else {
                    System.out.print(" ");
                }
            }
            System.out.println();
        }
        sc.close();
    }
}
```

## 8. Number operations menu

Select an operation and enter a number. The Adams-number check compares the
square of the number with the reverse of the square of its reversed number.

```java
import java.util.Scanner;

class Main {
    static int reverseNumber(int number) {
        int reversed = 0;
        while (number > 0) {
            reversed = reversed * 10 + number % 10;
            number /= 10;
        }
        return reversed;
    }

    static boolean isAdamsNumber(int number) {
        int reversed = reverseNumber(number);
        return number * number == reverseNumber(reversed * reversed);
    }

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

        System.out.println("1. Reverse Number");
        System.out.println("2. Adams Number");
        System.out.println("3. Prime Number");
        System.out.println("4. Odd or Even");
        int choice = sc.nextInt();
        System.out.print("Enter a number: ");
        int number = sc.nextInt();

        switch (choice) {
            case 1:
                System.out.println("Reversed Number = "
                        + reverseNumber(number));
                break;
            case 2:
                System.out.println(isAdamsNumber(number)
                        ? "Adams Number" : "Not an Adams Number");
                break;
            case 3:
                System.out.println(isPrime(number)
                        ? "Prime Number" : "Not a Prime Number");
                break;
            case 4:
                System.out.println(number % 2 == 0
                        ? "Even Number" : "Odd Number");
                break;
            default:
                System.out.println("Invalid Choice");
        }
        sc.close();
    }
}
```

## 9. Repeating menu with a happy-number check

A happy number eventually reaches `1` when each number is replaced by the sum
of the squares of its digits.

```java
import java.util.Scanner;

class Main {
    static int reverse(int number) {
        int reversed = 0;
        while (number > 0) {
            reversed = reversed * 10 + number % 10;
            number /= 10;
        }
        return reversed;
    }

    static boolean isAdamsNumber(int number) {
        int reversed = reverse(number);
        return number * number == reverse(reversed * reversed);
    }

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

    static boolean isHappyNumber(int number) {
        while (number > 9) {
            int sum = 0;
            while (number > 0) {
                int digit = number % 10;
                sum += digit * digit;
                number /= 10;
            }
            number = sum;
        }
        return number == 1 || number == 7;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice;

        do {
            System.out.println("1. Adams Number");
            System.out.println("2. Reverse Number");
            System.out.println("3. Prime Number");
            System.out.println("4. Happy Number");
            System.out.println("5. Exit");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                case 2:
                case 3:
                case 4:
                    int number = sc.nextInt();
                    if (choice == 1) {
                        System.out.println(isAdamsNumber(number)
                                ? "Adams number" : "Not an Adams number");
                    } else if (choice == 2) {
                        System.out.println(reverse(number));
                    } else if (choice == 3) {
                        System.out.println(isPrime(number)
                                ? "Prime" : "Not Prime");
                    } else {
                        System.out.println(isHappyNumber(number)
                                ? "Happy number" : "Not Happy");
                    }
                    break;
                case 5:
                    System.out.println("Thankyou");
                    break;
                default:
                    System.out.println("Invalid Choice");
            }
        } while (choice != 5);

        sc.close();
    }
}
```
