## Sequences in $\mathbb{R}$

A sequence in $\mathbb{R}$ is a function that maps from the natural numbers $\mathbb{N}$ to the real numbers $\mathbb{R}$. It is typically denoted as $(a_n)_{n \in \mathbb{N}}$ or simply $(a_n)$, where $a_n$ represents the $n$-th term of the sequence.

### Examples of Sequences: 

A sequence can be specified in various ways, such as:
1. Explicitly listing its terms: $( a_n = 1, 2, 3, 4, \ldots )$
2. Using a formula: $( a_n = \frac{1}{n} )$
3. Recursively: $( a_1 = 1, a_{n+1} = a_n + 1 )$.
    - Another example of a recursive sequence is the Fibonacci sequence, defined by $F_1 = 1$, $F_2 = 1$, and $F_{n} = F_{n-1} + F_{n-2}$ for $n \geq 3$.


### Limit of a Sequence

The limit of a sequence is a fundamental concept in real analysis.

<u>Definition</u>: A sequence $X = (x_n)$ in $\mathbb{R}$ is said to converge to a limit $x \in \mathbb{R}$ if for every $\epsilon > 0$, there exists a natural number $K(\epsilon)$ such that for all $n \geq K$, the inequality $|x_n - x| < \epsilon$ holds. In this case, we write $\lim_{n \to \infty} x_n = x$.

The notation $K(\epsilon)$ indicates that the choice of $K$ may depend on the value of $\epsilon$. This definition captures the idea that as $n$ becomes large, the terms of the sequence get arbitrarily close to the limit $x$.


### Uniqueness of Limits of Sequences

<u>Proposition</u>: <i>A sequence in $\mathbb{R}$ can have at most one limit.</i>

<u>Proof</u>: Suppose a sequence $(x_n)$ converges to two limits $x_1$ and $x_2$. Then, for any $\epsilon > 0$, there exist natural numbers $K_1$ and $K_2$ such that for all $n \geq K_1$, $|x_n - x_1| < \epsilon/2$, and for all $n \geq K_2$, $|x_n - x_2| < \epsilon/2$. Let $K = \max(K_1, K_2)$. Then, for all $n \geq K$, we have:
$$|x_1 - x_2| = |x_1 - x_n + x_n - x_2| \leq |x_1 - x_n| + |x_n - x_2| < \epsilon/2 + \epsilon/2 = \epsilon.$$
The first inequality follows from the triangle inequality, and the second inequality follows from the convergence of the sequence to both limits. </br>
Thus, $|x_1 - x_2| < \epsilon$ for any $\epsilon > 0$. Since $\epsilon > 0$ is arbitrary, it follows that $x_1 = x_2$.

<p style="text-align: right;">Q.E.D.</p>

### Examples (Refer to `sequences.ipynb`) 
