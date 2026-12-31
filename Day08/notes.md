# Operators and Operands

**1. Operators**
- Operators are predefined symbols that are used to perform a specific task or operation.

**Examples:**

| Operator | Meaning        |
| -------- | -------------- |
| `+`      | Addition       |
| `-`      | Subtraction    |
| `*`      | Multiplication |
| `/`      | Division       |
| `%`      | Modulus        |

**Example:**

```java
10 + 20
```

Here, `+` is the operator.

**2. Operands**

\- Operands are the values or data on which an operator performs an operation.

**Example:**

```java
10 + 20
```

Here:

- `10` – Operand
- `20` – Operand
- `+` – Operator

# Characteristics of Operators
**1. Every Operator Returns a Result**
- Every operator returns a result with a particular data type and value.

**Example 1:**

```java
10 + 20
```

Result:

- Type: `int`
- Value: `30`

**Example 2:**

```java
10 + 10.2
```

Result:

- Type: `double`
- Value: `20.2`

**Explanation:**

- In the first example, both operands are integers, so the result is an integer.
- In the second example, one operand is an integer and the other is a double, so Java returns the result as a double.
- 

**2. Precedence (Priority) of Operators**

- Precedence means the priority of an operator.
- When an expression contains more than one operator, operator precedence decides which operation will be performed first.

**Example:**

```java
10 + 5 * 2
```

**Execution:**

1. First, multiplication (`*`) is performed.
2. Then, addition (`+`) is performed.

```plaintext
10 + 5 * 2
10 + 10
   20
```

**Result:**

- Type: `int`
- Value: `20`

**Remember:** Multiplication has higher precedence than addition.

**3. Associativity of Operators**

- Associativity means the direction in which operators are evaluated when they have the same precedence.
- There are two types of associativity:

1. Left to Right
2. Right to Left

**1. Left to Right Associativity**

\- In left-to-right associativity, the expression is evaluated from left to right.

**Example:**

```java
10 + 2 - 7
```

**Execution:**

```plaintext
10 + 2 - 7
12 - 7
   5
```

**Result:**

- Type: `int`
- Value: `5`

**2. Right to Left Associativity**

\- In right-to-left associativity, the assignment operation works from right to left.

**Example:**

```java
int a = 10;
a = a + 5;
```

**Execution:**

```plaintext
a = 10 + 5
a = 15
```

**Final Value:**

```plaintext
a = 15
```

Here, the assignment operator (`=`) has right-to-left associativity.
