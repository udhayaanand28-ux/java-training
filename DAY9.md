# Day 9 — StringBuilder, Anagrams, and Pangrams

## 1. Expand encoded text

In this format, a group of letters followed by a number is repeated that many
times. Any letters remaining at the end, without a number, are kept once.

Sample input:

```text
abc3efg2
```

Sample output:

```text
abcabcabcefgefg
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String encoded = sc.next();
        StringBuilder result = new StringBuilder();
        int segmentStart = 0;
        int i = 0;

        while (i < encoded.length()) {
            if (encoded.charAt(i) < '0' || encoded.charAt(i) > '9') {
                i++;
                continue;
            }

            int segmentEnd = i;
            int repeat = 0;
            while (i < encoded.length()
                    && encoded.charAt(i) >= '0' && encoded.charAt(i) <= '9') {
                repeat = repeat * 10 + (encoded.charAt(i) - '0');
                i++;
            }

            String segment = encoded.substring(segmentStart, segmentEnd);
            for (int count = 0; count < repeat; count++) {
                result.append(segment);
            }
            segmentStart = i;
        }

        result.append(encoded.substring(segmentStart));
        System.out.println(result);
        sc.close();
    }
}
```

`StringBuilder` avoids repeatedly creating new strings while constructing the
result. The repeat count is assumed to fit in an `int`.

## 2. `StringBuilder`

`String` is immutable: operations that appear to change a string return a
different string. `StringBuilder` is mutable, so its contents can be changed
without creating a new builder for each operation.

| Method | Purpose |
| --- | --- |
| `append(value)` | Adds a value to the end. |
| `insert(index, value)` | Inserts a value at an index. |
| `replace(start, end, value)` | Replaces the range from `start` (inclusive) to `end` (exclusive). |
| `delete(start, end)` | Removes the range from `start` (inclusive) to `end` (exclusive). |
| `deleteCharAt(index)` | Removes the character at an index. |
| `setCharAt(index, ch)` | Replaces the character at an index. |
| `reverse()` | Reverses the builder's contents. |

```java
StringBuilder text = new StringBuilder("hello");
text.append(" world");
text.insert(5, ",");
text.setCharAt(0, 'H');
text.deleteCharAt(5);
text.replace(6, 11, "Java");
text.reverse();
```

## 3. Check whether two strings are anagrams

Two strings are anagrams when they contain the same characters with the same
frequencies. This example ignores spaces and letter case and assumes the
remaining characters are English letters.

Sample input:

```text
Dormitory
Dirty room
```

Sample output:

```text
Anagram
```

```java
import java.util.Scanner;

class Main {
    private static void updateCounts(String text, int[] frequency, int change) {
        for (int i = 0; i < text.length(); i++) {
            char ch = Character.toLowerCase(text.charAt(i));
            if (ch == ' ') {
                continue;
            }
            if (ch < 'a' || ch > 'z') {
                throw new IllegalArgumentException("Only English letters and spaces are allowed");
            }
            frequency[ch - 'a'] += change;
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String first = sc.nextLine();
        String second = sc.nextLine();
        int[] frequency = new int[26];

        updateCounts(first, frequency, 1);
        updateCounts(second, frequency, -1);

        for (int count : frequency) {
            if (count != 0) {
                System.out.println("Not Anagram");
                sc.close();
                return;
            }
        }

        System.out.println("Anagram");
        sc.close();
    }
}
```

Time complexity: `O(n + m)`, where `n` and `m` are the input lengths. Extra
space: `O(1)` because the frequency array always has 26 entries.

## 4. Check whether a sentence is a pangram

A pangram contains every English letter from `a` through `z` at least once.
Spaces, digits, and punctuation do not count as letters.

Sample input:

```text
The quick brown fox jumps over the lazy dog
```

Sample output:

```text
Pangram
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String text = sc.nextLine();
        boolean[] seen = new boolean[26];
        int distinctLetters = 0;

        for (int i = 0; i < text.length(); i++) {
            char ch = Character.toLowerCase(text.charAt(i));
            if (ch >= 'a' && ch <= 'z' && !seen[ch - 'a']) {
                seen[ch - 'a'] = true;
                distinctLetters++;
            }
        }

        System.out.println(distinctLetters == 26 ? "Pangram" : "Not Pangram");
        sc.close();
    }
}
```

Time complexity: `O(n)`. Extra space: `O(1)`.

## 5. Build the lexicographically smallest palindromic string

A palindrome can be formed from a string only if at most one character has an
odd frequency. To get the lexicographically smallest palindrome, put half of
each character's copies in ascending order on the left, the odd-frequency
character (if any) in the middle, and the left half in reverse on the right.
This example assumes lowercase English letters.

Sample input:

```text
malayalam
```

Sample output:

```text
aalmymlaa
```

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String text = sc.nextLine();
        int[] frequency = new int[26];

        for (int i = 0; i < text.length(); i++) {
            char ch = text.charAt(i);
            if (ch < 'a' || ch > 'z') {
                throw new IllegalArgumentException("Only lowercase English letters are allowed");
            }
            frequency[ch - 'a']++;
        }

        int oddCount = 0;
        int middleIndex = -1;
        for (int i = 0; i < frequency.length; i++) {
            if (frequency[i] % 2 != 0) {
                oddCount++;
                middleIndex = i;
            }
        }

        if (oddCount > 1) {
            System.out.println("Not Possible");
            sc.close();
            return;
        }

        StringBuilder left = new StringBuilder();
        for (int i = 0; i < frequency.length; i++) {
            for (int count = 0; count < frequency[i] / 2; count++) {
                left.append((char) ('a' + i));
            }
        }

        StringBuilder palindrome = new StringBuilder(left);
        if (middleIndex != -1) {
            palindrome.append((char) ('a' + middleIndex));
        }
        palindrome.append(new StringBuilder(left).reverse());
        System.out.println(palindrome);
        sc.close();
    }
}
```

Time complexity: `O(n + 26)`. Extra space: `O(n + 26)` for the frequency
array and output builders.
