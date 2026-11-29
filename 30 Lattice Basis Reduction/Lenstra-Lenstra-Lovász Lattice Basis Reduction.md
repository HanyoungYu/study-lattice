---
title: Lenstra-Lenstra-Lovász Lattice Basis Reduction
date: 2026-10-29
tags:
  - basis-reduction
status: reviewed
source: https://cims.nyu.edu/~regev/teaching/lattices_fall_2004/ln/lll.pdf
---
**Summary:** We propose the definition of Lenstra-Lenstra-Lovász (LLL) reduced basis and an efficient algorithm to obtain such basis.

## LLL Reduced Basis
---
Given a basis $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{R}^n$, denote its Gram-Schmidt process orthogonal basis by $\mathbf{B}^* = \{ \mathbf{b}_1^*, \dots, \mathbf{b}_n^* \}$ and the Gram-Schmidt coefficients by $\mu_{i, j}$. Let $\pi_i$ be the projection orthogonal to $\mathbf{b}_1, \dots, \mathbf{b}_{i-1}$.

> **Definition 1 (LLL reduced basis).** A basis $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{R}^n$ is LLL reduced with parameter $\delta \in (1/4, 1)$ if the following holds:
- (size-reduced) $|\mu_{i, j}| < 1/2$ for all $1 \leq j < i \leq n$, and
- (Lovász condition) $\delta || \mathbf{b}_{i}^* ||^2 \leq || \mathbf{b}_{i+1}^* ||^2 + \mu_{i+1, i}^2|| \mathbf{b}_i^* ||^2$ for all $1 \leq i < n$.

The Lovász condition says that $\pi_i(\mathbf{b}_{i+1})$ is not much shorter than $\pi_i(\mathbf{b}_i)$; it is exactly equivalent to the inequality $\delta || \pi_i(\mathbf{b}_i) ||^2 \leq || \pi_i(\mathbf{b}_{i+1}) ||^2$.

> **Claim 1 (GapSVP with exponential approximation ratio).** Let $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{R}^n$ be an LLL reduced basis with parameter $\delta \in (1/4, 1)$. Then $|| \mathbf{b}_1 || \leq \gamma \lambda_{1}(\Lambda(\mathbf{B}))$ for $\gamma = (\delta - 1/4)^{-(n-1)/2}$.

*Proof.* By the Lovász condition and size-reduced property, we have $|| \mathbf{b}_{i+1}^* || \geq \sqrt{\delta - \mu_{i+1, i}^2} || \mathbf{b}_i^* || \geq \sqrt{\delta - 1/4} || \mathbf{b}_i^* ||$ for all $1 \leq i < n$. Hence it holds that
$$
|| \mathbf{b}_1 || = || \mathbf{b}_1^* || \leq \left( \delta - \frac{1}{4} \right)^{-(i-1)/2} || \mathbf{b}_i^* || \leq \left( \delta - \frac{1}{4} \right)^{-(n-1)/2} || \mathbf{b}_i^* ||
$$
for all $1 \leq i \leq n$. The desired result holds since $\lambda_1(\Lambda(\mathbf{B})) \geq \min_i || \mathbf{b}_i^* ||$. $\blacksquare$

## Reduction Algorithm
---
> **Algorithm 1 (LLL reduction).**
> **Input:** A lattice basis $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{Z}^n$ and a parameter $\delta \in (1/4, 1)$.
> **Output:** An LLL reduced basis for $\Lambda(\mathbf{B})$.

*(Start)* Compute $\mathbf{B}^* = \{ \mathbf{b}_1^*, \dots, \mathbf{b}_n^* \}$
*(Reduction step)*
For $i = 2, \dots, n$ do
    For $j = i-1, \dots, 1$ do
	    $\mathbf{b}_i \leftarrow \mathbf{b}_i - c_{i, j} \mathbf{b}_j$ where $c_{i, j} \leftarrow \lfloor \mu_{i, j} \rceil$ 
*(Swap step)*
For $i = 1, \dots, n-1$ do
	If $\delta || \mathbf{b}_{i}^* ||^2 > || \mathbf{b}_{i+1}^* ||^2 + \mu_{i+1, i}^2|| \mathbf{b}_i^* ||^2$ then
		Swap $\mathbf{b}_i \leftrightarrow \mathbf{b}_{i+1}$
		Go to *Start*
Return $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \}$

The output basis is size-reduced due to the reduction step and satisfies Lovász condition due to the swap step. An interesting point is that the running time is polynomial in input size.

> **Definition 2 (potential).** The potential of a basis $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{Z}^n$ is defined by
$$
D = \prod_{i=1}^n || \mathbf{b}_i^* ||^{n-i+1} = \prod_{i=1}^n \det \Lambda(\mathbf{b}_1, \dots, \mathbf{b}_i) \in \mathbb{N}.
$$

> **Lemma 1 (polynomial number of iterations).** The number of iterations is polynomial in $M = \max \{ n, \log( \max_i || \mathbf{b}_i || ) \}$.

*Proof.* If the Lovász condition fails at index $i$, the swap step replaces $\mathbf{b}_{i}^*$ by $\pi_i (\mathbf{b}_{i+1}^*)$ so the determinant $\det \Lambda(\mathbf{b}_1, \dots, \mathbf{b}_i)$ is changed, but the others determinants are kept intact. Thus it decrease the potential by ratio
$$
\frac{D_\text{new}}{D_\text{old}} = \frac{|| \pi_i (\mathbf{b}_{i+1}^*) ||}{|| \mathbf{b}_i^* ||} < \sqrt{\delta}
$$
because the swap occurs when $\delta || \pi_i(\mathbf{b}_i) ||^2 > || \pi_i(\mathbf{b}_{i+1}) ||^2$. Since potentials are positive integers, the algorithm finishes leastways at $D = 1$. Hence we can bound the number of iterations by
$$
\log_{1/\sqrt{\delta}} D = \frac{2}{\log (1 / \delta)} \sum_{i=1}^n (n-i+1) \log || \mathbf{b}_i^* || \leq \frac{n(n+1) \log ( \max_i ||\mathbf{b}_i || )}{\log (1 / \delta)} = \text{poly}(M)
$$
for any constant $\delta \in (1/4, 1)$. $\blacksquare$

We omit the proof that the running time of each iteration is also polynomial in $M$. Clearly we perform only a polynomial number of arithmetic operations and the numbers that arise in each iteration could be represented using polynomial number of bits.

## Reduction on a Generating Set
---
We generalize the reduction algorithm to cover such inputs that
1. the input vectors may not be independent, but *generate* the lattice and
2. the first some input vectors may be already LLL reduced.
If a vector is a $\mathbb{Z}$-linear combination of previous ones, it becomes zero during the reduction step. Removing it does not affect the generated lattice and even prevents division by zero. It would be used in the [[Block Korkin-Zolotarev Lattice Basis Reduction#Reduction Algorithm|BKZ reduction algorithm]] as a subroutine.

> **Algorithm 2 (generalized LLL reduction).**
> **Input:** Vectors $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_m \} \subset \mathbb{Z}^n$, a parameter $\delta \in (1/4, 1)$, and the starting stage $s \in \{ 1, \dots, n \}$ (default $s = 1$). Assume that the Gram-Schmidt coefficients are already computed.
> **Output:** An LLL reduced basis for $\Lambda(\mathbf{B})$.

$i \leftarrow s$
While $i \leq m$ do
	*(Reduction step)*
	Compute $\mu_{i, j}$ for $j = 1, \dots, i-1$
    For $j = i-1, \dots, 1$ do
		$\mathbf{b}_i \leftarrow \mathbf{b}_i - c_{i,j} \mathbf{b}_j$ where $c_{i, j} \leftarrow \lfloor \mu_{i, j} \rceil$
		$\mu_{i, k} \leftarrow \mu_{i, k} - c_{i, j} \mu_{j, k}$ for $k = 1, \dots, j-1$
		$\mu_{i, j} \leftarrow \mu_{i, j} - c_{i, j}$
	*(Dependence check)*
	If $\mathbf{b}_i = \mathbf{0}$ then
		Delete $\mathbf{b}_i$ (the next vector shift into position $i$)
		$m \leftarrow m - 1$
		Go to *Reduction step*
	*(Swap step)*
	If $i > 1$ and $\delta || \mathbf{b}_{i-1}^* ||^2 > || \mathbf{b}_{i}^* ||^2 + \mu_{i, i-1}^2|| \mathbf{b}_{i-1}^* ||^2$ then
		Swap $\mathbf{b}_{i-1} \leftrightarrow \mathbf{b}_i$
		$i \leftarrow i-1$
		Go to *Reduction step*
	Else $i \leftarrow i + 1$
Return $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \}$