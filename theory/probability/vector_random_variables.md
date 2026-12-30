# Vector Random Variables:

## Joint CDF, PMF and PDF

- TODO: Work through a few examples here. 

## Marginal and Conditional Distributions

- TODO: Work through the Joint Gaussian distribution and derive the marginal and conditional distributions from it.
- TODO: Work through a few more examples.

## Mean and Covariance of Vector Random Variables

- The mean vector of a vector random variable $\mathbf{X} = [X_1, X_2, \dots, X_n]^T$ is defined as:

$$
\mathbf{m}_\mathbf{X} = \mathbb{E}[\mathbf{X}] = 
\begin{bmatrix}
\mathbb{E}[X_1] \\
\mathbb{E}[X_2] \\
\vdots \\
\mathbb{E}[X_n]
\end{bmatrix}
$$

- The correlation matrix of a vector random variable $\mathbf{X}$ is defined as:

$$
\mathbf{R}_\mathbf{X} = \mathbb{E}[\mathbf{X}\mathbf{X}^T]
$$

where $\oslash$ denotes element-wise division and $\mathbf{\sigma}_\mathbf{X}$ is the vector of standard deviations of the components of $\mathbf{X}$.

- The covariance matrix of a vector random variable $\mathbf{X}$ is defined as:

$$
\mathbf{C}_\mathbf{X} = \mathbb{E}[(\mathbf{X} - \mathbf{m}_\mathbf{X})(\mathbf{X} - \mathbf{m}_\mathbf{X})^T]
$$

## Linear Transformations of Vector Random Variables

- Consider a linear transformation of a vector random variable $\mathbf{X}$:

$$
\mathbf{Y} = \mathbf{A}\mathbf{X}
$$

where $\mathbf{A}$ is a matrix.

- The mean vector of $\mathbf{Y}$ can be derived using the linearity of expectation and is given by:

$$
\mathbf{m}_\mathbf{Y} = \mathbb{E}[\mathbf{Y}] = \mathbf{A}\mathbf{m}_\mathbf{X}
$$

- The covariance matrix of $\mathbf{Y}$ is given by:

$$
\begin{aligned}
\mathbf{C}_\mathbf{Y} &= \mathbb{E}[(\mathbf{Y} - \mathbf{m}_\mathbf{Y})(\mathbf{Y} - \mathbf{m}_\mathbf{Y})^T] \\
  &= \mathbb{E}[(\mathbf{A}\mathbf{X} - \mathbf{A}\mathbf{m}_\mathbf{X})(\mathbf{A}\mathbf{X} - \mathbf{A}\mathbf{m}_\mathbf{X})^T] \\
  &= \mathbb{E}[\mathbf{A}(\mathbf{X} - \mathbf{m}_\mathbf{X})(\mathbf{X} - \mathbf{m}_\mathbf{X})^T\mathbf{A}^T] \\
  &= \mathbf{A}\mathbf{C}_\mathbf{X}\mathbf{A}^T
\end{aligned}
$$

## Diagonalization of the Covariance Matrix (TODO)

- The covariance matrix $\mathbf{C}_\mathbf{X}$ is symmetric and positive semi-definite, which means it can be diagonalized by an orthogonal matrix. 

- Specifically, there exists an orthogonal matrix $\mathbf{P}$ such that:

$$
\mathbf{P}^T \mathbf{C}_\mathbf{X} \mathbf{P} = \mathbf{\Lambda}
$$

where $\mathbf{\Lambda}$ is a diagonal matrix containing the eigenvalues of $\mathbf{C}_\mathbf{X}$.

## Karhunen-Loève Expansion (TODO)

- The eigenvectors of the covariance matrix $\mathbf{C}_\mathbf{X}$ form an orthonormal basis, and the Karhunen-Loève expansion represents the vector random variable $\mathbf{X}$ in terms of these eigenvectors and uncorrelated random coefficients.

- Need to read up more about the eigenvectors and eigenvalues of the covariance matrix. 

- They could provide an interesting point of view on the denoising process of diffusion models (Maybe)


## Jointly Gaussian Vector Random Variables (TODO)

## Linear Transformations of Gaussian Vector Random Variables (TODO)

- Note: A linear transformation can be viewed as a coordinate transformation of the vector random variable.




