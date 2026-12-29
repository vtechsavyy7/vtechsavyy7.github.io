## Limit Theorems

This section presents some important limit theorems that are useful in the study of sequences and series in real analysis. These theorems provide conditions under which limits can be evaluated and manipulated.


### Bounded Sequences

<u>Definition</u>: A sequence $X = (x_n)$ is said to be bounded if there exists a real number $M > 0$ such that $|x_n| \leq M$ for all $n \in \mathbb{N}$. In other words, the terms of the sequence do not grow beyond a certain fixed value.

### Bounded Sequence Theorem

<u>Theorem</u>: <i>Every convergent sequence in $\mathbb{R}$ is bounded.</i>

<u>Proof</u>: 
- Suppose a sequence $(x_n)$ converges to a limit $x \in \mathbb{R}$. 
- Then, for $\epsilon = 1$, there exists a natural number $K$ such that for all $n \geq K$, $|x_n - x| < 1$. 
- Using the triangle inequality: $|x_n| = |x_n - x + x| \leq |x_n - x| + |x| < 1 + |x|$ for all $n \geq K$.
- Let $M = \max\{|x_1|, |x_2|, \ldots, |x_{K-1}|, |x| + 1\}$. Then, for all $n \in \mathbb{N}$, we have $|x_n| \leq M$.
- Thus, the sequence $(x_n)$ is bounded.

<p style="text-align: right;">Q.E.D.</p>

### Operations on Sequences

The familiar operations of addition, subtraction, multiplication, and division can be applied to sequences as well. If $X= (x_n)$ and $Y = (y_n)$ are two sequences, we can define new sequences as follows:
1. Addition: $X + Y:= (x_n + y_n)$
2. Subtraction: $X - Y:= (x_n - y_n)$
3. Multiplication: $X \cdot Y:= (x_n \cdot y_n)$
4. Division: $X / Y:= (x_n / y_n)$, provided $y_n \neq 0$ for all $n \in \mathbb{N}$.


#### Theorem: Operations on Convergent Sequences