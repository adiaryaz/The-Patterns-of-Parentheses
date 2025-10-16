# The Patterns of Parentheses

A simple program to generate a triangular pattern of parentheses based on a user-provided positive integer.

-----

## 📝 Description

This program takes a single positive integer, `n`, as input and prints a pattern using the `()` string. The pattern consists of `n` rows, where each row `i` contains `i` repetitions of the `()` string. If the input is not a positive integer (i.e., it is zero or negative), the program will not generate a pattern.

-----

## 🎯 Problem Statement

### Input:

  * A single integer (n).

### Output:

  * A triangle pattern of parentheses if `n` is a positive integer.
  * "NoPattern" if `n` is zero or a negative number.

### Rules:

1.  The input number **n** must be a **positive integer** (greater than 0) for the pattern to be generated.
2.  If the input is zero or negative, the program should output the message **"NoPattern"**.
3.  For a positive `n`, the pattern will have `n` lines. The first line has one `()`, the second has two `()()`, and so on, up to the `n`-th line which has `n` repetitions of `()`.

-----

## 💡 Examples

### Example 1 (n = 1)

**Input:**

```
1
```

**Output:**

```
()
```

**Explanation:** The pattern has 1 row, containing 1 `()` string.

### Example 2 (n = 2)

**Input:**

```
2
```

**Output:**

```
()
()()
```

**Explanation:** The pattern grows from 1 to 2 `()` strings over 2 rows.

### Example 3 (n = 4)

**Input:**

```
4
```

**Output:**

```
()
()()
()()()
()()()()
```

**Explanation:** The pattern has 4 rows, with the number of `()` strings increasing in each row.

### Example 4 (n = 0)

**Input:**

```
0
```

**Output:**

```
NoPattern
```

**Explanation:** The input is zero, which is not a positive integer.

### Example 5 (n = -5)

**Input:**

```
-5
```

**Output:**

```
NoPattern
```

**Explanation:** The input is a negative number, which is outside the valid range.

-----

## 🚀 How to Use

1.  **Clone this repository**

    ```bash
    git clone https://github.com/adiaryaz/The-Patterns-of-Parentheses.git
    cd parentheses-pattern
    ```

2.  **Run the program** (assuming the file is `main.py`):

    ```bash
    python main.py
    ```

    Enter a positive integer when prompted to see the result.
