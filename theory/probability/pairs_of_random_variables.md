## Two Random Variables: 

- TODO: 
    - Formulate the connection between a sample space, the individual samples within it, and the random variables defined on that sample space.

### Joint PMF of Two Discrete Random Variables:


### Marginal PMF:
Given the joint PMF of two discrete random variables, we can obtain the marginal PMF of each variable by summing over the possible values of the other variable.

Suppose that the joint PMF of two discrete random variables $X$ and $Y$ is given by $p_{X,Y}(x,y)$. The marginal PMFs of $X$ and $Y$ can be obtained as follows:

$$
p_X(x) = \sum_y p_{X,Y}(x,y) \\
p_Y(y) = \sum_x p_{X,Y}(x,y)
$$

The converse is not always true: Given the marginal PMFs of two discrete random variables, we cannot always determine their joint PMF. This is because the joint PMF contains information about the relationship between the two variables, which is not captured by the marginal PMFs alone. The only case where we can determine the joint PMF from the marginal PMFs is when the two random variables are independent. In that case, the joint PMF can be expressed as the product of the marginal PMFs.

## Continuous Random Variables:

For continiuous random variables, the concepts are similar to those for discrete random variables, but we work with probability density functions (PDFs) instead of probability mass functions (PMFs). And instead of summing over possible values, we integrate over the range of the random variables. Need to brush up on the basic concepts of integration before coming back to this section.

### Joint CDF of Two Continuous Random Variables:

The joint CDF $F_{X,Y}(x,y)$ is defined as:
$$
F_{X,Y}(x,y) = P(X \le x, Y \le y)
$$

Properties of the joint CDF $F_{X,Y}(x,y)$ of two continuous random variables $X$ and $Y$ include:
- $F_{X,Y}(x,y)$ is non-decreasing in both $x$ and $y$.
- $\lim_{x \to -\infty} F_{X,Y}(x,y) = 0$ and $\lim_{y \to -\infty} F_{X,Y}(x,y) = 0$.
- $\lim_{x \to \infty, y \to \infty} F_{X,Y}(x,y) = 1$.
- $F_{X,Y}(x,y)$ is right-continuous in both $x$ and $y$.

### Joint PDF of Two Continuous Random Variables:

A joint PDF $f_{X,Y}(x,y)$ of two continuous random variables $X$ and $Y$ is a function such that:

$$
f_{X,Y}(x,y) \ge 0 \quad \text{for all } x, y
$$
and
$$
\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f_{X,Y}(x,y) \, dx \, dy = 1
$$

The main requirements for a joint PDF $f_{X,Y}(x,y)$ are:
- Non-negativity: $f_{X,Y}(x,y) \ge 0$ for all $x$ and $y$.
- Integrability: $f_{X,Y}(x,y)$ must be integrable over the entire range of $x$ and $y$, which is ensured by the normalization condition.
- Normalization: $\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f_{X,Y}(x,y) \, dx \, dy = 1$.

The PDF does not need to be continuous (or smooth). It only needs to satisfy the non-negativity and normalization conditions.

### Marginal PDF:

### Examples: 
1. Jointly uniform random variables:

2. Jointly Gaussian random variables:
 - TODO: Derive the joint PDF of two jointly Gaussian random variables, and then derive the marginal PDFs of each variable from the joint PDF.
 - TODO: Plot the joint PDF and the marginal PDFs to visualize the relationship between the two variables.
 - Interesting fact: The marginal PDFs of two jointly Gaussian random variables are also Gaussian, and their means and variances can be derived from the parameters of the joint distribution. 
 - TODO: Prove and derive the means and variances of the marginal PDFs from the parameters of the joint distribution.
- Pre-reqs: 
    - Trick of completing the squares to remove the independent variable from the exponent within the integral 
    - Understanding of the Gaussian integral and its properties: Can be proved by squaring the intergal and converting to polar coordinates. 
    - Need to get familiar with the technique of integration by parts. 


 ## Independence of Two Random Variables:


 ### Linearity of the Expectation:

For any two random variables $X$ and $Y$, and any constants $a$ and $b$, the expectation operator is linear:
$$
E[aX + bY] = aE[X] + bE[Y]
$$

This property holds regardless of whether $X$ and $Y$ are independent or not.


### Expectation of the Product of Independent Random Variables:

If $X$ and $Y$ are independent random variables, then the expectation of their product is the product of their expectations:
$$
E[XY] = E[X]E[Y]
$$

This property is a direct consequence of the definition of independence and the linearity of the expectation operator.

### Correlation of Two Random Variables:


### Covariance of Two Random Variables:

### TODO: Examples of Covariance and Correlation
