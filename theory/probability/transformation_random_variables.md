# Vector Random Variables:

## Joint CDF, PMF and PDF

- TODO: Work through a few examples here. 

## Marginal and Conditional Distributions

- TODO: Work through the Joint Gaussian distribution and derive the marginal and conditional distributions from it.
- TODO: Work through a few more examples.

## Generral Transformation of 2-D Random Variables

### Setup & Assumptions:

- Suppose that we have two jointly continuous random variables $X$ and $Y$ with a joint PDF $f_{X,Y}(x,y)$ defined over the support $\mathcal{S}_{X,Y} \subseteq \mathbb{R}^2$.

- We define a transformation $g: \mathbb{R}^2 \to \mathbb{R}^2$ by

$$
(U,V) = g(X,Y) = (g_1(X,Y), g_2(X,Y))
$$

- We make the following two important assumptions about the transformation $g$:
  - $g$ is invertible (bijective), i.e., there exists a function $g^{-1}: \mathbb{R}^2 \to \mathbb{R}^2$ such that $g^{-1}(g(X,Y)) = (X,Y)$ for all $(X,Y) \in \mathcal{S}_{X,Y}$.
  - The inverse transformation $g^{-1}$ has continuous partial derivatives.

- Thus, there exists a well-defined inverse transformation $g^{-1}$ with continuous partial derivatives.

$$
(X,Y) = g^{-1}(U,V) = (h_1(U,V), h_2(U,V)),
$$

### Parallelogram Area Approximation: 

<p align="center">
  <img src="images/parallelogram_area_approximation.png"  width="720" />
  <figcaption align="center">Figure 1: Parallelogram Area Approximation</figcaption>
</p>

- Consider a small rectangle in the $(U,V)$ plane with a bottom left corner at $(u_0,v_0)$ and side lengths $\Delta u$ and $\Delta v$. The are of this rectangle is: 

$$
\Delta_{uv} = \Delta u \cdot \Delta v
$$

- When the inverse transformation is applied to this small rectangle, it's straight edges will in general map to curved edges in the $(X,Y)$ plane as shown in figure below. 
- Because we choose $\Delta u$ and $\Delta v$ to be small and made the assumption that the transformation is smooth, the curved edges of the transformed region in the $(X,Y)$ plane can be approximated as straight lines, forming a parallelogram. 

- Using a first-order Taylor expansion, the adjacent sides of the parallelogram in the $(X,Y)$ plane can be approximated by the following vectors:

  1. **Bottom edge vector (a):**

  $$
  \mathbf{a} = h(u_0 + \Delta u, v_0) - h(u_0, v_0) \approx \frac{\partial h}{\partial u}(u_0,v_0) \Delta u
  $$

  2. **Left edge vector (b):**

  $$
  \mathbf{b} = h(u_0, v_0 + \Delta v) - h(u_0, v_0) \approx \frac{\partial h}{\partial v}(u_0,v_0) \Delta v
  $$

- Given the adjacent vectors, the area of the parallelogram can be approximated by the magnitude of their cross product:

$$
\Delta A_{xy} \approx |\mathbf{a} \times \mathbf{b}|
$$

where $\mathbf{a} \times \mathbf{b}$ denotes the 2-D cross product (determinant) of the vectors $\mathbf{a}$ and $\mathbf{b}$:

$$
\mathbf{a} \times \mathbf{b} = 
\begin{vmatrix}
a_x & a_y \\
b_x & b_y
\end{vmatrix}
$$

- In terms of the partial derivatives of $h$, this becomes:

$$
\Delta A_{xy} \approx \left| \frac{\partial h_1}{\partial u}(u_0,v_0) \frac{\partial h_2}{\partial v}(u_0,v_0) - \frac{\partial h_1}{\partial v}(u_0,v_0) \frac{\partial h_2}{\partial u}(u_0,v_0) \right| \Delta u \Delta v
$$

- If we examine the terms inside the absolute value, we recognize them as the determinant of the Jacobian matrix of the inverse transformation $h$ evaluated at $(u_0,v_0)$:

$$
J_h(u_0,v_0) = 
\begin{vmatrix}
\frac{\partial h_1}{\partial u} & \frac{\partial h_1}{\partial v} \\
\frac{\partial h_2}{\partial u} & \frac{\partial h_2}{\partial v}
\end{vmatrix}_{(u_0,v_0)}
$$

- Therefore, the area of the parallelogram can be written as:

$$
\Delta A_{xy} \approx |J_h(u_0,v_0)| \Delta u \Delta v
$$

- Taking the limit as $\Delta u, \Delta v \to 0$, we obtain the differential area element in the $(X,Y)$ plane:

$$
dA_{xy} = dx \, dy = |J_h(u,v)| \, du \, dv
$$

### Derivation of the Probability Density Function (PDF) 

#### Equate Probabilities Over Regions: 

- Let $B \subseteq \mathbb{R}^2$ be a region in the $(U,V)$ plane, and let $A = g^ {-1}(B) \subseteq \mathbb{R}^2$ be the corresponding pre-image region in the $(X,Y)$ plane.

- The probability of $(U,V)$ falling in region $B$ is equal to the probability of $(X,Y)$ falling in region $A$:

$$
\mathbb{P}((U,V) \in B) = \mathbb{P}((X,Y) \in A)
$$

- Expressing these probabilities in terms of the joint PDFs, we have:

$$
\iint_B f_{U,V}(u,v) \, du \, dv = \iint_A f_{X,Y}(x,y) \, dx \, dy
$$

#### Apply the Change of Variables Formula

- Using the differential area element derived earlier, we can rewrite the integral over region $A$ in terms of the $(U,V)$ coordinates:

$$
\iint_A f_{X,Y}(x,y) \, dx \, dy = \iint_B f_{X,Y}(h_1(u,v), h_2(u,v)) \, |J_h(u,v)| \, du \, dv
$$

- Comparing this with the integral over region $B$, we obtain the joint PDF of $(U,V)$:

$$
f_{U,V}(u,v) = f_{X,Y}(h_1(u,v), h_2(u,v)) \, |J_h(u,v)|
$$


## Generalization to Higher Dimensions

### Case 1: Transformation from $\mathbb{R}^n$ to $\mathbb{R}^n$:

- In this case, the transformation is from an $n$-dimensional space to another $n$-dimensional space. The Jacobian matrix $J_h$ is an $n \times n$ matrix, and the differential volume element transforms as:

$$
dV_{x} = |J_h(\mathbf{u})| \, dV_{u}
$$

where $dV_{x}$ and $dV_{u}$ are the differential volume elements in the $\mathbb{R}^n$ spaces of $\mathbf{x}$ and $\mathbf{u}$, respectively.

- The joint PDF of the transformed random vector $\mathbf{U}$ can be obtained similarly by equating probabilities over corresponding regions and applying the change of variables formula:

$$
f_{\mathbf{U}}(\mathbf{u}) = f_{\mathbf{X}}(h_1(\mathbf{u}), \dots, h_n(\mathbf{u})) \, |J_h(\mathbf{u})|
$$

### Case 2: Transformation from $\mathbb{R}^n$ to $\mathbb{R}^m$ with $m \le n$:

## Mean and Covariance of Vector Random Variables


