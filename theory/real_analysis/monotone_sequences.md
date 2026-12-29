# Monotone Sequences 

<u>Definition</u>: 
- A sequence $(a_n)$ is said to be increasing if $a_n \leq a_{n+1}$ for all $n \in \mathbb{N}$.
- Similarly, a sequence $(a_n)$ is said to be decreasing if $a_n \geq a_{n+1}$ for all $n \in \mathbb{N}$.
- A sequence that is either increasing or decreasing is called a monotone sequence.

#### Examples:


## Monotone Convergence Theorem: 

<u>Theorem</u>: <i>A monotone sequence in $\mathbb{R}$ is convergent if and only if it is bounded.</i>

<u>Proof</u>:
- Let $ X = (x_n)$ be a monotone sequence in $\mathbb{R}$ that is bounded.

Case 1: $X$ is increasing and bounded above: 
- Since $X$ is bounded above, $x_n \leq M$ for some $M \in \mathbb{R}$ and for all $n \in \mathbb{N}$.
- By the completeness property of $\mathbb{R}$, the set $\{x_n : n \in \mathbb{N}\}$ has a least upper bound, $x^* = \sup\{x_n : n \in \mathbb{N}\}$.
- Since $x^*$ is the supremum of the set $\{x_n : n \in \mathbb{N}\}$, for any $\epsilon > 0$, there exists a $K \in \mathbb{N}$ such that $x^* - \epsilon < x_K \leq x^*$.
- Since the sequence is increasing, for all $n \geq K$, we have $x_n \geq x_K $.
- Thus, for all $n \geq K$, we have $x^* - \epsilon < x_K \leq x_n \leq x^* < x^* + \epsilon$. 
- Thus, $x^* - \epsilon < x_n < x^* + \epsilon$ for all $n \geq K$.
- Therefore, for all $n \geq K$, we have $|x_n - x^*| < \epsilon$, which shows that $x_n \to x^*$ as $n \to \infty$.
