
# Longest Valid Parentheses

## Problem Statement

Given a string containing just the characters '(' and ')', return the length of the longest valid (well-formed) parentheses substring.

## Examples

### Example 1
**Input:**
```text
s = "(()"
```
**Output:**
```text
2
```
**Explanation:** The longest valid parentheses substring is "()".

### Example 2
**Input:**
```text
s = ")()())"
```
**Output:**
```text
4
```
**Explanation:** The longest valid parentheses substring is "()()".

### Example 3
**Input:**
```text
s = ""
```
**Output:**
```text
0
```

## Constraints

- 0 <= s.length <= 3 * 10^4
- s[i] is '(' or ')'.

## Approach

Stack

1. Initialize a stack with -1.
2. Traverse the string using a loop.
3. If the current character is '(', push its index into the stack.
4. If the current character is ')', pop the stack.
5. If the stack becomes empty, push the current index.
6. Otherwise, calculate the valid substring length.
7. Update the maximum length.

## Python Solution

See [solution.py](solution.py).

## Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

## Language

Python 3
