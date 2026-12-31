## Types of Operators

- Operators are divided into two categories:

1. Based on operands
2. Based on tasks

## **A. Based on Operands**

There are three types:

1. **Unary Operator:** An operator that takes only one operand to perform an operation is called a unary operator.

   Example: `++a`, `--a`, `-a`
2. **Binary Operator:** An operator that takes two operands to perform an operation is called a binary operator.

   Example: `10 + 20`
3. **Ternary Operator:** An operator that takes three operands to perform an operation is called a ternary operator.

   Example: `a > b ? a : b`

## **B. Based on Tasks**

- There are six types mentioned in your notes:

1. Arithmetic Operators
2. Relational Operators
3. Conditional Operators
4. Compound Assignment Operators
5. Increment / Decrement Operators
6. Logical Operators

**1. Arithmetic Operators**

- Arithmetic operators are used to perform mathematical operations.

| Operator | Operation      |
| -------- | -------------- |
| `+`      | Addition       |
| `-`      | Subtraction    |
| `*`      | Multiplication |
| `/`      | Division       |
| `%`      | Modulus        |


**1. Addition (**`+`**)**

- The `+` operator is used for addition and string concatenation.

**A. Addition**

```java
10 + 10
```

Output: `20`

**B. Concatenation**

- Concatenation means joining two or more strings or values.

```java
"Hello" + 10
```

Output:

```plaintext
Hello10
```

| Expression          | Output      |
| ------------------- | ----------- |
| `10 + 10`           | `20`        |
| `'A' + 'B'`         | `131`       |
| `'C' + 2`           | `101`       |
| `"Hello" + 10`      | `Hello10`   |
| `'A' + "Hello"`     | `AHello`    |
| `10 + 10 + "Hello"` | `20Hello`   |
| `"Hello" + 10 + 25` | `Hello1025` |

**Example 1: String Concatenation**

```java
String name = "Rohan";

System.out.println("My name is " + name);
```

Output:

```plaintext
My name is Rohan
```

**Example 2: Integer Concatenation**

```java
int age = 20;

System.out.println("My age is " + age);
```

Output:

```plaintext
My age is 20
```

**2. Subtraction (**`-`**)**

- The subtraction operator is used to subtract one value from another.

**Examples:**

```java
10 - 5
```

Output: `5`

```java
'B' - 'A'
```

Output: `1`

Explanation: `'B'` has value 66 and `'A'` has value 65.

**3. Multiplication (**`*`**)**

- The multiplication operator is used to multiply two values.

**Example:**

```java
5 * 3
```

Output:

```plaintext
15
```

**4. Division (**`/`**)**

- The division operator is used to divide one value by another.

**Example:**

```java
123 / 10
```

Output:

```plaintext
12
```

Note: When both operands are integers, Java performs integer division and removes the decimal part.

**5. Modulus (**`%`**)**

- The modulus operator returns the remainder after division.

**Example:**

```java
123 % 10
```

Output:

```plaintext
3
```
