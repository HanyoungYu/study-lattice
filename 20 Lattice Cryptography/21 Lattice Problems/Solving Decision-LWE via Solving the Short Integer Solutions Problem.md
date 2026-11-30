---
title: Solving Decision-LWE via Solving the Short Integer Solutions Problem
date: 2026-11-06
tags:
  - LWE
  - SIS
status: reviewed
source: https://eprint.iacr.org/2015/046
---
**Summary:** Two lattice problems LWE and SIS are in fact dual of each other. A close-vector problem in an LWE lattice can be reduced to a short-vector problem in a SIS lattice. Then by BKZ-reducing a basis an adversary can solve decision LWE in the case $n / \log q \ll b$ for the BKZ block size $b$.

## Lattice Duality
---
Define two $q$-ary lattices in $\mathbb{Z}^m$:
$$
\Lambda_q(\mathbf A) = \{ \mathbf z \in \mathbb Z^m: \exists \mathbf s \in \mathbb Z_q^n ~ \text{s.t.} ~ \mathbf z \equiv \mathbf{As} ~ (\text{mod}~q) \}, \quad
\Lambda_q^\bot(\mathbf A) = \{ \mathbf x \in \mathbb Z^m: \mathbf A^\top \mathbf x \equiv 0 ~ (\text{mod} ~ q) \}.
$$
LWE is a close-vector (bounded distance decoding) problem in $\Lambda_q(\mathbf A)$ because an LWE sample is a matrix $\mathbf A \in \mathbb Z_q^{m \times n}$ with a lattice point plus an error. SIS is a short-vector problem in $\Lambda_q^\bot(\mathbf A)$.

> **Lemma 1 (LWE/SIS duality).** The two lattices $\Lambda_q(\mathbf A)$ and $\Lambda_q^\bot(\mathbf A)$ are dual up to scaling: $\Lambda_q^\bot(\mathbf A) = q\Lambda_q(\mathbf A)^*$ or equivalently $\Lambda_q(\mathbf A) = q\Lambda_q^\bot(\mathbf A)^*$.

*Proof.* A vector $\mathbf x \in \mathbb Z^m$ lies in $q\Lambda_q(\mathbf A)^*$ if and only if $\langle \mathbf x, \mathbf z \rangle \equiv 0 ~ (\text{mod}~q)$ for every lattice point $\mathbf z \in \Lambda_q(\mathbf A)$. We can write $\mathbf z = \mathbf{As} + q\mathbf t$ for some $\mathbf s \in \mathbb Z^n$ and $\mathbf t \in \mathbb Z^m$, so it is equivalent to 
$$
\langle \mathbf x, \mathbf{As} + q\mathbf t \rangle 
\equiv \langle \mathbf x, \mathbf{As} \rangle + q\langle \mathbf x, \mathbf t \rangle 
\equiv \langle \mathbf A^\top \mathbf x, \mathbf s \rangle \equiv 0 \mod q.
$$
It holds that $\mathbf A^\top \mathbf x \equiv 0 ~ (\text{mod} ~ q)$ to satisfy this equation for all $\mathbf s \in \mathbb Z_q^n$, which is exactly the condition for $\mathbf x \in \Lambda_q^\bot(\mathbf A)$. $\blacksquare$

> **Corollary 1 (LWE/SIS lattice determinant).** For a full-rank lattice $\mathbf A \in \mathbb Z_q^{m \times n}$, the determinants of LWE and SIS lattices are $\det(\Lambda_q(\mathbf A)) = q^{m-n}$ and $\det(\Lambda_q^\bot(\mathbf A)) = q^n$.

*Proof.* Without loss of generality, we could decompose the matrix $\mathbf A^\top = \begin{bmatrix} \mathbf A_1^\top & \mathbf A_2^\top \end{bmatrix}$ so that $\mathbf A_1 \in \mathbb Z_q^{n \times n}$ is full-rank. Likewise decompose the vector $\mathbf x^\top = \begin{bmatrix} \mathbf x_1^\top & \mathbf x_2^\top \end{bmatrix}$ so that
$$
\mathbf A^\top \mathbf x = \mathbf A_1^\top \mathbf x_1 + \mathbf A_2^\top \mathbf x_2 \equiv 0 ~ (\text{mod} ~ q) ~ \Longleftrightarrow ~ \mathbf x_1 \equiv -\bar{\mathbf A}^\top \mathbf x_2 ~ (\text{mod} ~ q)
$$
where $\bar{\mathbf A} = \mathbf A_2 \mathbf A_1^{-1} \in \mathbb Z_q^{(m-n) \times n}$. Here $\mathbf x_2 \in \mathbb Z^{m-n}$ is free, so a basis of the SIS lattice $\Lambda_q^\bot(\mathbf A)$ is
$$
\mathbf B^\bot = \begin{bmatrix} q\mathbf I_n & -\bar{\mathbf A}^\top \\ 0 & \mathbf I_{m-n} \end{bmatrix}
$$
whose determinant is $q^n$. Then $\det(\Lambda_q(\mathbf A)) = q^m/\det(\Lambda_q^\bot(\mathbf A)) = q^{m-n}$ by lemma 1. $\blacksquare$

## LWE-to-SIS Reduction
---
> **Lemma 2 (LWE-to-SIS).** If an efficient adversary solves the short integer solution problem $\text{SIS}_{q, m, n, \beta}$ with non-negligible probability, then the decisional-LWE problem $\text{DLWE}_{q, n, \Psi_\sigma}$ can be efficiently solved for $\sigma = O(q/\beta)$.

*Proof.* Given $m$ LWE samples $(\mathbf A, \mathbf b) \in \mathbb Z_q^{m \times n} \times \mathbb Z_q^{m}$, consider the SIS lattice $\Lambda_q^\bot(\mathbf A)$ and assume that we find a short nonzero vector $\mathbf x \in \Lambda_q^\bot(\mathbf A)$ such that $|| \mathbf x || \leq \beta$. If $(\mathbf A, \mathbf b)$ is uniform, then so is $\langle \mathbf b, \mathbf x \rangle \in \mathbb Z_q$. Otherwise, if $\mathbf b \equiv \mathbf z + \mathbf e ~ (\text{mod} ~ q)$ for a vector $\mathbf z \in \Lambda_q(\mathbf A)$ in the LWE lattice and an error vector $\mathbf e \leftarrow \Psi_\sigma^m$, then $\langle \mathbf b, \mathbf x \rangle \equiv \langle \mathbf e, \mathbf x \rangle ~(\text{mod} ~ q)$ by lemma 1. Here $\langle \mathbf e, \mathbf x \rangle$ is essentially Gaussian with standard deviation $\sigma || \mathbf x || \leq \beta \sigma$.

To distinguish discrete Gaussian distribution $D_{\mathbb Z, \beta\sigma}$ reduced modulo $q$ from uniform distribution over $\mathbb Z_q$, it is necessary that $\beta\sigma \leq \eta_\varepsilon(q \mathbb Z)$ for a non-negligible $\varepsilon > 0$. By definition of [[Smoothing Parameter and Gaussian Distribution|smoothing parameter]] $\eta_\varepsilon(\Lambda)$, it equals to $\rho_{1/\beta\sigma}((1/q) \mathbb Z \setminus \{0\}) \geq \varepsilon$ for the function $\rho_s(x) = \exp(-\pi x^2/s^2)$. Since the terms corresponding to $x = \pm 1/q$ dominates the sum,
$$
\rho_{1/\beta\sigma} \left( \frac{1}{q} \mathbb Z \setminus \{0\} \right)
\approx 2 \exp \left(- \frac{\pi \beta^2 \sigma^2}{q^2} \right) \geq 2\exp(-\pi c^2)
$$
if $\sigma \leq cq/\beta$ for a constant $c > 0$. Taking $\varepsilon = 2 \exp (-\pi c^2)$ is enough if $c$ is not too large. $\blacksquare$

## LWE Hardness
---
Suppose that we have a basis of the lattice $\Lambda_q^\bot(\mathbf A)$ with [[Block Korkin-Zolotarev Lattice Basis Reduction#Hermite Factor|root Hermite factor]] $\delta$. That is, we can find a lattice vector $\mathbf w \in \Lambda_q^\bot(\mathbf A)$ such that $|| \mathbf w || \leq \beta$ for $\beta = \delta^{m-1} \det(\Lambda_q^\bot(\mathbf A))^{1/m}$. Put this to the inequality $\beta \leq cq/\sigma$ with corollary 1 and take logarithms:
$$
(m-1) \log\delta + \frac{n}{m} \log q \leq \log \frac{cq}{\sigma}.
$$
By the AM-GM inequality, the left side is minimized at $m = \sqrt{n \log q / \log \delta}$ as $2 \sqrt{n \log q \log \delta} - \log \delta$. Hence it suffices to satisfy
$$
2\sqrt{n \log q \log \delta} \leq \log \frac{cq}{\sigma} ~ \Longleftrightarrow ~ \log \delta \leq \frac{\log^2 (cq/\sigma)}{4n \log q} \approx \frac{\log q}{4n}
$$
where the last approximation is valid when $c/\sigma \ll q$.

The [[Block Korkin-Zolotarev Lattice Basis Reduction#Hermite Factor|BKZ reduction]] with a block size $b \geq 2$ achieves the root Hermite factor and its logarithm
$$
\delta \approx \left( \frac{b}{2\pi e} (\pi b)^{1/b} \right)^{1/2(b-1)} ~ \Longrightarrow ~ \log \delta \approx \frac{1}{2(b-1)} \left( \log \frac{b}{2\pi e} + \frac{\log(\pi b)}{b} \right) = \frac{\log b}{2b} + O \left( \frac{1}{b} \right).
$$
Hence it is enough to take the block size $b$ so large as $n / \log q \leq b / (2 \log b)$ to solve decision-LWE. This is why we fix the ratio $n / \log q$ as constant, choosing parameters for LWE-based cryptosystems.