# Longest Valid Parentheses

Java solution for finding the length of the longest well-formed parentheses substring.

## Approach

Use a stack to store the indices of unmatched opening parentheses. Initialize the stack with `-1` as a base index.

- Push the current index when the character is `(`.
- For `)`, pop the stack.
- If the stack becomes empty, push the current index as the new base.
- Otherwise, calculate the valid substring length as the current index minus the index at the top of the stack.

## Run

```bash
javac Main.java
java Main
```

Enter a string containing only `(` and `)`. The program prints the maximum valid substring length.

## Examples

| Input | Output |
|---|---:|
| `(()` | 2 |
| `()()())` | 4 |
| empty string | 0 |

## Complexity

- Time: O(n)
- Space: O(n)
