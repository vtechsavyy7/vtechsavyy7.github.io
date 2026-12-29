## Real Number System

From an abstract algebraic perspective, the real number system can be defined as a **complete ordered field**. 

So one naturally asks the following questions:
- What is a field?
- What is an ordered field?
- What is a complete field?

### Field in Abstract Algebra

A field is a set $F$ equipped with two binary operations: addition (+) and multiplication (·), satisfying the following properties:

- **(A0) Closure under Addition**: For any two elements $a, b \in F$, the sum $a + b$ is also in $F$.
- **(A1) Associativity**: For any three elements $a, b, c \in F$, we have $(a + b) + c = a + (b + c)$ and $(a \cdot b) \cdot c = a \cdot (b \cdot c)$.
- **(A2) Commutativity**: For any two elements $a, b \in F$, we have $a + b = b + a$ and $a \cdot b = b \cdot a$.
- **(A3) Existence of Zero Element**: There exists an element $0$ in $F$ such that for any element $a \in F$, we have $a + 0 = a$.
- **(A4) Additive Inverses**: For every element $a \in F$, there exists an element $-a \in F$ such that $a + (-a) = 0$.

- **(M0) Closure under Multiplication**: For any two elements $a, b \in F$, the product $a \cdot b$ is also in $F$.
- **(M1) Associativity**: For any three elements $a, b, c \in F$, we have $(a \cdot b) \cdot c = a \cdot (b \cdot c)$.
- **(M2) Commutativity**: For any two elements $a, b \in F$, we have $a \cdot b = b \cdot a$.
- **(M3) Multiplicative Inverses**: For every non-zero element $a \in F$, there exists an element $a^{-1} \in F$ such that $a \cdot a^{-1} = 1$.
- **(M4) Identity Elements**: There exist two distinct elements $0$ and $1$ in $F$ such that for any element $a \in F$, we have $a + 0 = a$ and $a \cdot 1 = a$.


- **(D) Distributivity**: For any three elements $a, b, c \in F$, we have $a \cdot (b + c) = (a \cdot b) + (a \cdot c)$.

Trivia: 
- Difference between a field, a ring, and a group:
    - A **group** is a set with a single binary operation that satisfies closure, associativity, identity, and invertibility.
    - A **ring** is a set with two binary operations (addition and multiplication) that satisfies the properties of a group under addition and has distributivity of multiplication over addition.
    - A **field** is a ring in which every non-zero element has a multiplicative inverse.

### Rational Numbers

### Irrational Numbers

- According to legend, the discovery of irrational numbers was made by Hippasus of Metapontum, a student of Pythagoras. The rationality of numbers was so sacred and fundamental to the Pythagorean clan that Hippasus was allegedly drowned at sea for revealing the existence of irrational numbers.

- Non-existence of the square root of 2 in the rational numbers can be proven by contradiction. A whole number can be proven to be both odd and even, which is a contradiction.
- Relation to a unit square: Take a unit square with side length 1 and apply Pythagoras' theorem to find the length of the diagonal. The length of the diagonal is \(\sqrt{2}\), which cannot be expressed as a ratio of two integers, hence it is irrational.

Note: Complex numbers are also a field, but they are not ordered. The real numbers are the only complete ordered field. TODO: Read more about this!

### Order Properties of the Real Numbers

The order properties are certain properties that we assign to the set of real numbers, which allow us to compare and arrange them in a meaningful way. We define three main order properties of the real numbers from which we can derive other order properties. We define a subset $\mathbb{P}$ of $\mathbb{R}$, which is the set of all positive real numbers. The three main order properties are:

- If $a$, $b$ are in $\mathbb{P}$, then $a + b$ is in $\mathbb{P}$.
- If $a$, $b$ are in $\mathbb{P}$, then $a \cdot b$ is in $\mathbb{P}$.
- For any real number $a$, exactly one of the following is true: $a$ is in $\mathbb{P}$, $-a$ is in $\mathbb{P}$, or $a = 0$.

### Convergence to Zero Proof: 

If $a$ is a real number, such that $0 \leq a < \epsilon$ for every $\epsilon > 0$, then $a = 0$.

**Proof**: Suppose $a > 0$. Then we can choose $\epsilon = \frac{a}{2} > 0$. But then we have $0 \leq a < \frac{a}{2}$, which is a contradiction. Hence, $a = 0$.  (By Contradiction)

**Intuition**: If a number is less than every positive number, then it must be zero. Think of it as a sequence of positive numbers that are getting smaller and smaller, approaching zero. At the same time, the sequence is bounded below by zero. The only number that can be less than all positive numbers and still be bounded below by zero is zero itself.

### Theorem: 
If $ab > 0$ then either $a > 0$ and $b > 0$, or $a < 0$ and $b < 0$.

**Proof**: TODO: Use reciprocal property of real numbers to prove this theorem.

### A-G Mean Inequality:
If $a$ and $b$ are positive real numbers, then the arithmetic mean of $a$ and $b$ is greater than or equal to the geometric mean of $a$ and $b$. That is,

$$
\frac{a + b}{2} \geq \sqrt{ab}
$$

### Bernoulli's Inequality:
If $x > -1$ and $n$ is a positive integer, then $(1 + x)^n \geq 1 + nx$.

**Proof**: TODO: Use induction to prove this theorem.

**Use Cases**: Bernoulli's inequality is useful in various mathematical contexts, including analysis, probability theory, and numerical methods. It provides a lower bound for the growth of exponential functions and can be applied to estimate the behavior of sequences and series. Additionally, it is often used in the study of inequalities and optimization problems.

## Absolute Value of Real Numbers


## Triangle Inequality: 
    The triangle inequality has an interesting proof. Need to come back to this in a while. 




