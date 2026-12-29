# Gaussian (a.k.a Normal) Distribution

## Resources: 

- [Not a Rocket Scientist: Gaussian Distribution](https://notarocketscientist.xyz/posts/2023-01-27-how-gauss-derived-the-normal-distribution/)
- [Proofs of the Gaussian Integral](https://kconrad.math.uconn.edu/blurbs/analysis/gaussianintegral.pdf)

## History: 

- Abraham de Moivre introduced the concept of a bell-shaped curve to approximate the binomial distribution for large sample sizes. 
- He was trying to approximate the binomial distribution for large sample sizes as a deviation from the mean, which led to the formulation of the bell-shaped curve.

TODO: 
- Derive how Abraham de Moivre approximated the binomial distribution using the bell-shaped curve.
- Read about the De-Moivre-Laplace Theorem and understand how it connects the binomial distribution to the Gaussian distribution for large sample sizes.

- Johann Carl Friedrich Gauss (1777–1855) further developed the concept and applied it to the method of least squares, leading to the formalization of the Gaussian distribution, also known as the normal distribution.
- He was the teacher of Bernhard Riemann, who made significant contributions to mathematics, including the development of Riemannian geometry and the Riemann hypothesis. Also advised Richard Dedekind, another prominent mathematician known for his work in number theory and abstract algebra.
- His 1823 publication ["Theoria combinationis observationum erroribus minimis obnoxiae"](https://en.wikisource.org/wiki/Translation:Theoria_combinationis_observationum_erroribus_minimis_obnoxiae) laid the foundation for the method of least squares and the formalization of the Gaussian distribution.
- 

### Gauss's Derivation: Starting from the Method of Least Squares

- Suppose that we measure an unknown true scalar value $\mu$ multiple times, and each measurement is subject to random errors. 
- Let the measurements be denoted by $x_1, x_2, \dots, x_n$, where each $x_i = \mu + \epsilon_i$ and $\epsilon_i$ represents the independent random error associated with the $i$-th measurement.
- Galileo Galilei made the following assumptions about the random errors $\epsilon_i$:
    - The errors are independent.
    - The errors are distributed symmetrically around zero.
    - Small errors are more likely than large errors.

- Under these assumptions, Gauss sought to estimate the unknown true value $\mu$ by minimizing the sum of squared errors, leading to the method of least squares.

- Let $f(\epsilon)$ denote the probability density function of the random errors $\epsilon_i$. Our goal is to determine the form of $f(\epsilon)$ that is consistent with the assumptions made about the errors and the method of least squares.

- Let's start by calculating the likelihood function for the *independent* measurements $x_1, x_2, \dots, x_n$ given the PDF $f(\epsilon)$. The likelihood function is the joint probability of observing the *independent* measurements, expressed as a function of the unknown parameter $\mu$:

$$
L(\mu) = \prod_{i=1}^n f(x_i - \mu)
$$

- Taking the natural logarithm of the likelihood function gives the log-likelihood function:

$$
\ell(\mu) = \log L(\mu) = \sum_{i=1}^n \log f(x_i - \mu)
$$

- Since we want to maximize the log-likelihood function with respect to $\mu$, we take the derivative of $\ell(\mu)$ with respect to $\mu$ and set it equal to zero:

$$
\frac{d\ell(\mu)}{d\mu} = \sum_{i=1}^n \frac{d}{d\mu} \log f(x_i - \mu) = 0
$$

- Let $g(\epsilon) = \frac{d}{d\epsilon} \log f(\epsilon)$. Then the condition for the maximum likelihood estimate becomes:

$$
\sum_{i=1}^n g(x_i - \mu) = \sum_{i=1}^n g(\epsilon_i) = 0
$$


- Gauss made one further assumption: he assumed that the probability density function $f(\epsilon)$ should be such that the maximum likelihood estimate of $\mu$ is equal to the sample mean of the measurements $x_1, x_2, \dots, x_n$. In other words, under the chosen PDF for the errors, the sample mean is the most probable estimate of the true value $\mu$.

- The sample mean is given by:

$$
\bar{x} = \frac{x_1 + x_2 + \dots + x_n}{n}
$$

- So Gauss assumed that the maximum likelihood estimate of $\mu$ should be equal to the sample mean $\bar{x}$. Thus, 

$$
\mu = \bar{x} = \frac{x_1 + x_2 + \dots + x_n}{n}
$$

Thus, 

$$
x_1 + x_2 + \dots + x_n - n\mu = \sum_{i=1}^n (x_i - \mu) = \sum_{i=1}^n \epsilon_i = 0
$$

- Now, we have two conditions that must be satisfied under Gauss's assumptions:
  1. The sum of the errors is zero: $\sum_{i=1}^n \epsilon_i = 0$.
  2. The sum of the function $g(\epsilon)$ evaluated at the errors is zero: $\sum_{i=1}^n g(\epsilon_i) = 0$.

- According to Cauchy's functional equation, the function $g(\epsilon)$ must be linear in $\epsilon$ in order to satisfy the above two conditions. 

Thus, 

$$
g(\epsilon) = f'(\epsilon) / f(\epsilon) = k\epsilon
$$
for some constant $k$. 

- Integrating the differential equation $f'(\epsilon) / f(\epsilon) = k\epsilon$ gives us:

$$
ln f(\epsilon) = \frac{k}{2} \epsilon^2 + A
$$
where $A$ is a normalization constant. 

- Exponentiating both sides gives:

$$
f(\epsilon) = e^A e^{\frac{k}{2} \epsilon^2} = C e^{\frac{k}{2} \epsilon^2}
$$
where $C = e^A$ is a normalization constant.



### Gaussian Integral: 

The Gaussian integral is a fundamental integral in probability theory and mathematical physics, defined as:

$$
\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$

It first surfaced in the work of Abraham de Moivre, who used it to approximate the binomial distribution for large sample sizes. It was evaluated analytically by Pierre-Simon Laplace, who provided a rigorous derivation of the integral's value. Carl Friedrich Gauss later utilized the Gaussian integral in his work on the Gaussian distribution and the method of least squares, while giving credit to Laplace for the analytical evaluation of the integral.

### TODO: Proof of the Gaussian Integral
- Poisson's Method using polar coordinates to evaluate the double integral of the squared Gaussian function.

