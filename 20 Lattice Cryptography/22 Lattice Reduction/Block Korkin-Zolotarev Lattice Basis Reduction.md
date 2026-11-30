---
title: Block Korkin-Zolotarev Lattice Basis Reduction
date: 2026-11-05
tags:
  - basis-reduction
status: reviewed
source: https://www.lattices.io/algorithms/bkz
---
**Summary:** We propose the definition of Block Korkin-Zolotarev (BKZ) reduced basis and an algorithm to obtain such basis. This is the best lattice reduction algorithm known in practice, but the time complexity is exponential to the block size $\beta$. It is important to control the block size $\beta$ properly so that the algorithm runs efficiently.

**Questions:** 
- I want to study more about randomness of lattices, which is based on Haar measures of classical groups. But it requires basic knowledge of topology and measure theory as preliminary which I lacks.
- Is the geometric series assumption just empirical? Otherwise, does it have a mathematical rationale, e.g. a proof of this result under some probability distribution?

## BKZ Reduced Basis
---
We follows the notations in the definition of [[Lenstra-Lenstra-Lovász Lattice Basis Reduction#LLL Reduced Basis|LLL reduced basis]]. In addition, let $\mathbf{B}[j:k]$ be the local projected block $\pi_j (\mathbf{b}_j), \dots, \pi_j (\mathbf{b}_k)$ and $\Lambda[j:k]$ be the lattice spanned by $\mathbf{B}[j:k]$ whose dimension is $k - j + 1$.

> **Definition 1 (BKZ reduced basis).** A basis $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{R}^n$ is BKZ reduced with parameter $\delta \in (1/4, 1)$ and block size $\beta \in \{ 2, \dots, n \}$ if it is [[Lenstra-Lenstra-Lovász Lattice Basis Reduction|LLL reduced]] with parameter $\delta$ and if the vector $\mathbf{b}_j^*$ is the shortest nonzero vector in the lattice $\Lambda[j: j+\beta-1]$ for each $j \in \{ 1, \dots, n \}$.

## Reduction Algorithm
---
We use the [[Lenstra-Lenstra-Lovász Lattice Basis Reduction#Reduction on a Generating Set|generalized LLL reduction algorithm]] as $\mathsf{LLL}(\mathbf{B}[1:m]; \delta; s)$ and a subroutine solving $\mathsf{SVP}(\mathbf{B}[j:k])$ by enumeration which returns a nonzero vector $\mathbf{v} = (v_j, \dots, v_k) \in \mathbb{Z}^{k-j+1}$ such that
$$
\left\Vert \pi_j \left( \sum_{i = j}^k v_i \mathbf{b}_i \right) \right\Vert = \lambda_1 (\Lambda[j:k]).
$$
> **Algorithm 1 (BKZ reduction).**
> **Input:** A lattice basis $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{Z}^n$, a parameter $\delta \in (1/4, 1)$, and a block size $\beta \in \{ 2, \dots, n\}$.
> **Output:** A BKZ reduced basis for $\Lambda(\mathbf{B})$.

$\mathbf{B} \leftarrow \mathsf{LLL}(\mathbf{B}; \delta; 1)$
$z \leftarrow 0$, $j \leftarrow 0$ ($z$ counts consecutive iterations with no changes)
While $z < n-1$ do
	$j \leftarrow (j \text{ mod } (n-1)) + 1$ ($j$ repeats $1, \dots, n-1, 1, \dots$)
	$k \leftarrow \min(j+\beta-1, n)$, $\ell \leftarrow \min(k+1, n)$
	$\mathbf{v} \leftarrow \mathsf{SVP}(\mathbf{B}[j:k])$
	If $\mathbf{v} = (\pm 1, 0, \dots, 0)$ then
		$\mathbf{B}[1:\ell] \leftarrow \mathsf{LLL}(\mathbf{B}[1:\ell]; \delta; \ell)$
		$z \leftarrow z+1$
	Else (if $\mathbf{b}_j^*$ is not the shortest in $\Lambda[j:k]$)
		$\mathbf{B}[1:\ell] \leftarrow \mathsf{LLL}(\mathbf{B}[1:j-1], \sum_{i=j}^k v_i \mathbf{b}_i, \mathbf{B}[j+1, \ell]; \delta; j)$
		$z \leftarrow 0$
Return $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \}$

No good upper bound on the time complexity of the algorithm is known due to the enumeration subroutine solving SVP. The best upper bound known is $2^{\Theta(\beta)}$. In practice, reduction with $\beta = 20$ is practical, but the running time significantly increases for $\beta \geq 25$, making any $\beta \geq 40$ too expensive for high-dimensional lattices. The paper [[BKZ 2.0: Better Lattice Security Estimates]] by Chen and Nguyen improve the efficiency introducing early abort, preprocessing, pruning, etc. 

## Hermite Factor
---
For a basis $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{R}^n$ of a lattice $\Lambda$, the Hermite factor $\gamma$ is defined as
$$
\gamma = \frac{|| \mathbf{b}_1 ||}{\det(\Lambda)^{1/n}} = \frac{|| \mathbf{b}_1 ||}{(\prod_{i=1}^n || \mathbf{b}_i^* ||)^{1/n}}
$$
and the root Hermite factor is $\delta = \gamma^{1/(n-1)}$ so $||\mathbf{b}_1|| = \delta^{n-1} \det(\Lambda)^{1/n}$. It measures how short the first basis vector is relative to the lattice volume. It is the natural quantity because it can be predicted for a reduction algorithm independently of the particular lattice. Empirically, LLL gives $\delta \approx 1.02$ and BKZ with block size $\beta$ gives 
$$
\delta(\beta) \approx \left( \frac{\beta}{2\pi e} (\pi\beta)^{1/\beta} \right)^{1/2(\beta-1)}
$$
under some heuristic assumptions.

> **Assumption 1 (Gaussian heuristic).** For a "nice" region $S \subset \mathbb{R}^m$ (measurable, not too thin or elongated relative to the lattice), the number of lattice points in $S$ is $|S \cap \Lambda| \approx \text{vol}(S)/\det(\Lambda)$.

Let $B_n(R) \subset \mathbb{R}^m$ be an $n$-dimensional ball of radius $R$. The limit of $|B_n(R) \cap \Lambda|$ as $R \rightarrow \lambda_1(\Lambda)$ is $0$ from below and $2$ from above (except negligible probability of having multiple shortest vector). Taking $1$ as midpoint of two values, we would argue $\text{vol}(B_n(\lambda_1(\Lambda)))/\det(\Lambda) \approx 1$, i.e.
$$
\lambda_1(\Lambda)
\approx \left( \frac{\det(\Lambda)}{V_n} \right)^{1/n}
= \frac{\det(\Lambda)^{1/n} \Gamma(n/2+1)^{1/n}}{\sqrt{\pi}}
\approx \sqrt{\frac{n}{2 \pi e}} (\pi n)^{1/2n} \det(\Lambda)^{1/n}
$$
where $V_n$ is the $n$-dimensional volume of $B_n(1)$.

> **Assumption 2 (geometric series assumption).** For a BKZ reduced basis $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{R}^n$, the Gram-Schmidt norms decay geometrically, i.e. $|| \mathbf{b}_i^* || = || \mathbf{b}_1 || \rho^{-(i-1)}$ for $\rho > 1$.

Many of experiments checked that the two assumptions held on average over [[random lattices]]. Now we derive the amount of achievable root Hermite factor by BKZ.

> **Claim 1 (BKZ root Hermite factor).** Under assumptions 1 and 2, a BKZ reduced basis $\mathbf{B} = \{ \mathbf{b}_1, \dots, \mathbf{b}_n \} \subset \mathbb{R}^n$ with a block size $\beta$ gives a root Hermite factor
$$
\delta = V_\beta^{-1/\beta(\beta-1)} \approx \left( \frac{\beta}{2\pi e} (\pi\beta)^{1/\beta} \right)^{1/2(\beta-1)}.
$$

*Proof.* Apply the geometric series assumption:
$$
\det(\Lambda) = \prod_{i=1}^n || \mathbf{b}_1 || \rho^{-(i-1)} = || \mathbf{b}_1 ||^n \rho^{-n(n-1)/2}.
$$
Put this to the definition of root Hermite factor:
$$
\delta = \left( \frac{|| \mathbf{b}_1 ||}{\det(\Lambda)^{1/n}} \right)^{1/(n-1)} = \rho^{1/2}.
$$
Now apply the geometric series assumption to the first block only with the Gaussian heuristic:
$$
\det(\Lambda[1:\beta]) = \prod_{i=1}^\beta || \mathbf{b}_1 || \rho^{-(i-1)} = || \mathbf{b}_1 ||^\beta \rho^{-\beta(\beta-1)/2} = \lambda_1(\Lambda[1:\beta])^\beta V_\beta.
$$
We have $|| \mathbf{b}_1 || = \lambda_1(\Lambda[1:\beta])$ since the lattice is BKZ reduced, so canceling gives $\rho = V_\beta^{-2/\beta(\beta-1)}$, hence $\delta = V_\beta^{-1/\beta(\beta-1)}$ as desired. String's approximation gives the final result. $\blacksquare$ 