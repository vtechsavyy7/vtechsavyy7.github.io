# Jacob Bernoulli

## Resources: 
- [Medium Article](https://medium.com/myverytech/jacob-bernoulli-bd3461bf5237)
- [Bernoulli's Contribution to e](https://scholzdatabank.com/blog/all/bernoulli-s-concept-of-compounding-interest-and-another-simple-formula-to-compute-euler-s-number-e)


## TODO: 

- Bernoulli asked the question" *"What happens to compound interest if it is calculated continuously?"*
  - Show a graph and table with an explanation using a single unit of currency and different compounding frequencies (e.g., yearly, monthly, daily, continuously). 
  - Prove that the sequence is bounded and monotone. Thus, converges!

## How is Compounding Interest Calculated?

- Start with an initial investment of 1 unit of currency and an **annual** interest rate of $i$.
- If we divide the year into $n$ compounding periods, we divide the annual interest rate by $n$ and apply it $n$ times. The amount after the first compuding period is: 

$$
A_1 = 1 \cdot \left(1 + \frac{i}{n}\right) = 1 + \frac{i}{n}
$$
- The amount after the second compuding period is:

$$
A_2 = A_1 \cdot \left(1 + \frac{i}{n}\right) = \left(1 + \frac{i}{n}\right)^2
$$

- The amount after $n$ compuding periods is:

$$
A_n = \left(1 + \frac{i}{n}\right)^n
$$


## Continuous Compounding and the Sequence $e_n$

Consider an initial investment of 1 unit of currency with an annual interest rate of 100%. The amount after 1 year with different compounding frequencies is given by:

- Yearly: $(1 + 1)^1 = 2$
- Semi-Annually: $(1 + \frac{1}{2})^2 = 2.25$
- Quarterly: $(1 + \frac{1}{4})^4 \approx 2.4414$
- Monthly: $(1 + \frac{1}{12})^{12} \approx 2.6130$
- Daily: $(1 + \frac{1}{365})^{365} \approx 2.7146$
- Continuously: $\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.7183$

## Convergence Proof of the Sequence $e_n$

- Bernoulli proved the convergence of the sequence $e_n := \left(1 + \frac{1}{n}\right)^n$, we show that it is monotone and bounded.

- Bernoulli applied the Binomial Theorem to expand $\left(1 + \frac{1}{n}\right)^n$:

$$
e_n = \left(1 + \frac{1}{n}\right)^n = 1 + \binom{n}{1}\frac{1}{n} + \binom{n}{2}\frac{1}{n^2} + \cdots + \binom{n}{n}\frac{1}{n^n}
$$

- He then 