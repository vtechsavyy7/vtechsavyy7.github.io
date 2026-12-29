# Kullback-Leibler (KL) Divergence

## Resources: 

## Definition


## KL Divergence between Two Multivariate Gaussians


Given two multivariate Gaussian distributions: $p = \mathcal{N}(\mu_p, \Sigma_p)$ and $q = \mathcal{N}(\mu_q, \Sigma_q)$, the KL divergence of approximate distribution $q$ from target distribution $p$ is given by:

$$
D_{\text{KL}}(p \| q) = \frac{1}{2} \left[ \log \frac{|\Sigma_q|}{|\Sigma_p|} - k + \text{tr}(\Sigma_q^{-1} \Sigma_p) + (\mu_q - \mu_p)^\top \Sigma_q^{-1} (\mu_q - \mu_p) \right]
$$

where $k$ is the dimensionality of the Gaussian distributions.


### Derivation: 

The KL divergence between two multivariate Gaussians can be derived from the general definition of KL divergence:

$$
D_{\text{KL}}(p \| q) = \mathbb{E}_{p} \left[ \log \frac{p(x)}{q(x)} \right] = \mathbb{E}_{p}[\log p(x) - \log q(x)]
$$

For multivariate Gaussians, the probability density functions are:

$$
q(x) = \frac{1}{(2\pi)^{k/2} |\Sigma_q|^{1/2}} \exp\left(-\frac{1}{2} (x - \mu_q)^\top \Sigma_q^{-1} (x - \mu_q)\right)
$$

$$
p(x) = \frac{1}{(2\pi)^{k/2} |\Sigma_p|^{1/2}} \exp\left(-\frac{1}{2} (x - \mu_p)^\top \Sigma_p^{-1} (x - \mu_p)\right)
$$

Let's look at the terms in the expectation separately:

- **First term**: $\mathbb{E}_{p}[\log p(x)]$

Substituting the expression for $p(x)$:

$$
\mathbb{E}_{p}[\log p(x)] = \mathbb{E}_{p} \left[ -\frac{k}{2} \log (2\pi) - \frac{1}{2} \log |\Sigma_p| - \frac{1}{2} (x - \mu_p)^\top \Sigma_p^{-1} (x - \mu_p) \right]
$$

Since $\mathbb{E}_{p}[(x - \mu_p)^\top \Sigma_p^{-1} (x - \mu_p)] = \text{tr}(\Sigma_p^{-1} \Sigma_p) = k$ (using the trace trick), we get:

$$
\mathbb{E}_{p}[\log p(x)] = -\frac{k}{2} \log (2\pi) - \frac{1}{2} \log |\Sigma_p| - \frac{k}{2}
$$

- **Second term**: $\mathbb{E}_{p}[\log q(x)]$

Substituting the expression for $q(x)$:

$$
\mathbb{E}_{p}[\log q(x)] = \mathbb{E}_{p} \left[ -\frac{k}{2} \log (2\pi) - \frac{1}{2} \log |\Sigma_q| - \frac{1}{2} (x - \mu_q)^\top \Sigma_q^{-1} (x - \mu_q) \right]
$$

Expanding the quadratic term:

$$
\mathbb{E}_{p}[(x - \mu_q)^\top \Sigma_q^{-1} (x - \mu_q)] = \text{tr}(\Sigma_q^{-1} \Sigma_p) + (\mu_q - \mu_p)^\top \Sigma_q^{-1} (\mu_q - \mu_p)
$$

Thus,

$$
\mathbb{E}_{p}[\log q(x)] = -\frac{k}{2} \log (2\pi) - \frac{1}{2} \log |\Sigma_q| - \frac{1}{2} \left[ \text{tr}(\Sigma_q^{-1} \Sigma_p) + (\mu_q - \mu_p)^\top \Sigma_q^{-1} (\mu_q - \mu_p) \right]
$$

Finally, the KL divergence is:

$$
D_{\text{KL}}(p \| q) = \mathbb{E}_{p}[\log p(x)] - \mathbb{E}_{p}[\log q(x)]
$$

Substituting the expressions for $\mathbb{E}_{p}[\log p(x)]$ and $\mathbb{E}_{p}[\log q(x)]$ and simplifying leads to the closed-form expression given above.

$$
D_{\text{KL}}(p \| q) = \frac{1}{2} \left[ \log \frac{|\Sigma_q|}{|\Sigma_p|} - k + \text{tr}(\Sigma_q^{-1} \Sigma_p) + (\mu_q - \mu_p)^\top \Sigma_q^{-1} (\mu_q - \mu_p) \right]
$$

## Simplification #1: Diagonal Covariance Matrices

If the covariance matrices are diagonal, i.e., $\Sigma_p = \text{diag}(\sigma_{p,1}^2, \dots, \sigma_{p,k}^2)$ and $\Sigma_q = \text{diag}(\sigma_{q,1}^2, \dots, \sigma_{q,k}^2)$, the KL divergence simplifies to:

$$
D_{\text{KL}}(p \| q) = \frac{1}{2} \sum_{i=1}^{k} \left[ \log \frac{\sigma_{q,i}^2}{\sigma_{p,i}^2} - 1 + \frac{\sigma_{p,i}^2}{\sigma_{q,i}^2} + \frac{(\mu_{q,i} - \mu_{p,i})^2}{\sigma_{q,i}^2} \right]
$$
## Simplification #2: Both Gaussians are Isotropic

If both Gaussians are isotropic, their covariance matrices are of the form $\Sigma_p = \sigma_p^2 I$ and $\Sigma_q = \sigma_q^2 I$. The KL divergence simplifies to:

$$
D_{\text{KL}}(p \| q) = \frac{1}{2} \left[ k \log \frac{\sigma_q^2}{\sigma_p^2} - k + \frac{k \sigma_p^2}{\sigma_q^2} + \frac{\|\mu_q - \mu_p\|^2}{\sigma_q^2} \right]
$$


