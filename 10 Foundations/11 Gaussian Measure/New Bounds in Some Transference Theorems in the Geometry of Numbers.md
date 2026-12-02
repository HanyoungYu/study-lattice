---
title: New Bounds in Some Transference Theorems in the Geometry of Numbers
date: 2026-11-27
tags: []
status: reviewed
source: https://www.academia.edu/30829134/New_bounds_in_some_transference_theorems_in_the_geometry_of_numbers
---
**Summary.** We proves Banaszczyk's inequality and the transference theorem. Banaszczyk's inequality says that overwhelming mass of the sum $\rho_s(L + \mathbf t)$ is concentrated in a small ball around the origin. It leads to the transference theorem, which gives a linear bound for the product of $i$-th successive minima in a lattice $L$ and $(n-i+1)$-th one in its dual $L^*$.

**Questions.** I want to find the exact expansion factors for the upper bound of the transference theorem. Is there more optimal choice of parameters?

## Banaszczyk's Inequality
---
Throughout this note, we denote by $B(r) \subset \mathbb R^n$ the open $n$-ball of radius $r > 0$ around the origin. We also adopt the notations for Gaussian functions and their sum from [[Smoothing Parameter and Gaussian Distribution|this note]].

> **Lemma 1.** (Banaszczyk's inequality) Let $L \subset \mathbb R^n$ be a full-rank lattice. For $c \geq 1$, $s > 0$, $\mathbf t \in \mathbb R^n$,
$$
\rho_s \left( (L + \mathbf t) \setminus B \left(cs \sqrt{\frac{n}{2\pi}} \right) \right) 
\leq \left( c e^{-\tfrac{c^2-1}{2}} \right)^n \cdot \rho_s(L).
$$

*Proof.* The left side can be written as
$$
\rho_s \left( (L + \mathbf t) \setminus B \left(cs \sqrt{\frac{n}{2\pi}} \right) \right) 
= \sum_{\mathbf v \in L + \mathbf t \\ \Vert \mathbf v \Vert \geq cs \sqrt{\tfrac{n}{2\pi}}} e^{ - \tfrac{\pi}{s^2} \Vert \mathbf v \Vert^2 }
= \sum_{\mathbf v \in L + \mathbf t \\ \Vert \mathbf v \Vert \geq cs \sqrt{\tfrac{n}{2\pi}}} e^{-\tfrac{\pi}{s^2}\left(1-\tfrac{1}{c^2}\right) \Vert \mathbf v \Vert^2} \cdot e^{-\tfrac{\pi}{c^2s^2} \Vert \mathbf v \Vert^2}.
$$
Bound the first term using that the vector $\mathbf v$ is outside the ball, then add some (positive) terms associated to inside the ball:
$$
\sum_{\mathbf v \in L + \mathbf t \\ \Vert \mathbf v \Vert \geq cs \sqrt{\tfrac{n}{2\pi}}} e^{-\tfrac{\pi}{s^2}\left(1-\tfrac{1}{c^2}\right) \Vert \mathbf v \Vert^2} \cdot e^{-\tfrac{\pi}{c^2s^2} \Vert \mathbf v \Vert^2}
\leq \sum_{\mathbf v \in L + \mathbf t \\ \Vert \mathbf v \Vert \geq cs \sqrt{\tfrac{n}{2\pi}}} e^{-\tfrac{c^2-1}{2}n} \cdot e^{-\tfrac{\pi}{c^2s^2} \Vert \mathbf v \Vert^2}
\leq e^{-\tfrac{c^2-1}{2}n} \cdot \rho_{cs}(L + \mathbf t).
$$
Using [[Smoothing Parameter and Gaussian Distribution#Fourier Series|Poisson summation formula]], we get the desired result:
$$
\rho_{cs}(L + \mathbf t)
\leq \rho_{cs}(L)
= c^ns^n \mathrm{vol}(L^*) \rho_{1/cs}(L^*)
\leq c^ns^n \mathrm{vol}(L^*) \rho_{1/s}(L^*)
= c^n \rho_s(L). \quad \blacksquare
$$

The following lemma gives a simple bound for Banaszczyk's inequality when $c$ is close to $1$. We omit the derivation; this is a basic calculus.

> **Lemma 2.** If $c = \sqrt{1 + \beta / \sqrt n}$ for some $\beta \geq 0$, then $\left( c e^{-\tfrac{c^2-1}{2}} \right)^n \leq e^{-\tfrac{\beta^2}{4c^2}}.$

## Transference Theorem
---
A simple version of Banaszczyk's transference theorem is $1 \leq \lambda_i(L) \cdot \lambda_{n-i+1}(L^*) \leq n$. In fact, the upper bound is not optimal; it can decrease by a constant factor $1/2\pi$ with small error as follows:
$$
1 \leq \lambda_i(L) \cdot \lambda_{n-i+1}(L^*) \leq \frac{n}{2\pi} \left( 1 + O \left( \frac{1}{\sqrt n} \right) \right).
$$

> **Proposition 3.** (lower bound) $\lambda_i(L) \cdot \lambda_{n-i+1}(L^*) \geq 1$ for any full-rank lattice $L \subset \mathbb R^n$.

*Proof.* Choose $i$ linearly independent vectors $\mathbf v_1, \dots, \mathbf v_i \in L$ of length at most $\lambda_i(L)$ and $n-i+1$ independent vectors $\mathbf w_1, \dots, \mathbf w_{n-i+1} \in L^*$ of length at most $\lambda_{n-i+1}(L^*)$. The $n+1$ vectors are in $\mathbb R^n$ so there is a pair of not orthogonal vectors. Without loss of generality, let $\mathbf v_1$ and $\mathbf w_1$ be such pair. Since $\langle \mathbf v_1, \mathbf w_1 \rangle \in \mathbb Z \setminus \{0\}$, by Cauchy-Schwartz inequality, it holds that 
$$
\lambda_i(L) \cdot \lambda_{n-i+1}(L^*) \geq \Vert \mathbf v_1 \Vert \cdot \Vert \mathbf w_1 \Vert \geq | \langle \mathbf v_1, \mathbf w_1 \rangle | \geq 1. \quad \blacksquare
$$

The upper bound would be proved by contradiction. Assuming that the inequality does not hold, the proof gives two bounds for both sides of the equality in the following lemma and shows that the bounds does not coincide.

> **Lemma 4.** Let $L \subset \mathbb R^n$ be a full-rank lattice. For any $s > 0$ and $\mathbf t \in \mathbb R^n$,
$$
\frac{\rho_s(L + \mathbf t)}{\rho_s(L)} 
= \underset{\mathbf u \sim D_{1/s}(L^*)}{\mathrm{Exp}} [ \cos 2\pi \langle \mathbf t, \mathbf u \rangle ].
$$

*Proof.* Using [[Smoothing Parameter and Gaussian Distribution#Fourier Series|Poisson summation formula]],
$$
\frac{\rho_s(L + \mathbf t)}{\rho_s(L)}
= \sum_{\mathbf u \in L^*} \frac{\rho_{1/s}(\mathbf u)}{\rho_{1/s}(L^*)} \cdot e^{-2\pi i \langle \mathbf t, \mathbf u \rangle}
= \underset{\mathbf u \sim D_{1/s}(L^*)}{\mathrm{Exp}} [ \cos 2\pi \langle \mathbf t, \mathbf u \rangle ] - i \underset{\mathbf u \sim D_{1/s}(L^*)}{\mathrm{Exp}} [ \sin 2\pi \langle \mathbf t, \mathbf u \rangle ].
$$
Since the left side is real, the imaginary part of the right side is zero. $\blacksquare$

> **Theorem 5.** (upper bound) For any full-rank lattice $L \subset \mathbb R^n$,
$$
\lambda_i(L) \cdot \lambda_{n-i+1}(L^*) \leq \frac{n}{2\pi} \left( 1 + \frac{8}{\sqrt n} \right).
$$

*Proof.* For $n=1$, it is clear that $\lambda_1(L) \cdot \lambda_1(L^*) = 1$. For $n=2$, we can verify that $\lambda_1(L) \cdot \lambda_2(L^*) \leq 2 / \sqrt 3$. Now suppose that $n \geq 3$. In fact, we will prove the bound
$$
\lambda_i(L) \cdot \lambda_{n-i+1}(L^*) 
\leq \frac{nc}{2\pi} \left( c + \frac{\alpha}{\sqrt n} \right)
= \frac{n}{2\pi} \left( 1 + \frac{c\alpha + \beta}{\sqrt n} \right)
\quad \text{for} \quad c = \sqrt{1 + \frac{\beta}{\sqrt n}}.
$$
and then choose proper constants $\alpha, \beta$. Suppose that the inequality does not hold. Scaling the lattice, we can assume without loss of generality that
$$
\lambda_i(L) > \left( c + \frac{\alpha}{\sqrt n} \right) \sqrt{\frac{n}{2\pi}}, \quad
\lambda_{n-i+1}(L^*) > c \sqrt{\frac{n}{2\pi}}.
$$
Let $M$, $N$ be lattices generated by
$$
L \cap B \left( \left( c + \frac{\alpha}{\sqrt n} \right) \sqrt{\frac{n}{2\pi}} \right), \quad
L^* \cap B \left( c \sqrt{\frac{n}{2\pi}} \right),
$$
respectively, and let $V = \mathrm{span}(M)$, $W = \mathrm{span}(N)$. Then $\dim(V) \leq i-1$, $\dim(W) \leq n-i$ and hence $\dim(V^\bot) + \dim(W^\bot) \geq n+1$. Thus there is a nonzero vector $\mathbf t \in V^\bot \cap W^\bot$; say it has length $\alpha/\sqrt{2\pi}$.

We first give an upper bound on the left side of Lemma 4 (for $s = 1$). Split $L$ into $M$ and $L \setminus M$;
$\rho(L + \mathbf t) = \rho(M + \mathbf t) + \rho((L \setminus M) + \mathbf t)$. Since $\mathbf t$ is orthogonal to $M$,
$$
\rho(M + \mathbf t) = \rho(M) \cdot \rho(\mathbf t) \leq e^{-\pi \Vert \mathbf t \Vert^2} \cdot \rho(L) = e^{-\tfrac{\alpha^2}{2}} \cdot \rho(L).
$$
For the rest, we have the following relation of inclusion:
$$
\begin{align}
(L \setminus M) + \mathbf t
& \subseteq \left( L \setminus B \left( \left( c + \frac{\alpha}{\sqrt n} \right) \sqrt{\frac{n}{2\pi}} \right) \right) + \mathbf t \\
& \subseteq L \setminus B \left( \left( c + \frac{\alpha}{\sqrt n} \right) \sqrt{\frac{n}{2\pi}} - \Vert \mathbf t \Vert \right) 
= L \setminus B \left( c \sqrt{\frac{n}{2\pi}} \right).
\end{align}
$$
Using [[#Banaszczyk's Inequality|Lemmas 1 and 2]],
$$
\rho((L \setminus M) + \mathbf t) 
\leq \rho \left( L \setminus B \left(c \sqrt{\frac{n}{2\pi}} \right) \right) \leq e^{-\tfrac{\beta^2}{4c^2}} \cdot \rho(L).
$$
Joining the two bounds, we obtain the following upper bound (A):
$$
\frac{\rho(L + \mathbf t)}{\rho(L)}
= \frac{\rho(M + \mathbf t)}{\rho(L)} + \frac{\rho((L \setminus M) + \mathbf t)}{\rho(L)}
\leq e^{-\tfrac{\alpha^2}{2}} + e^{-\tfrac{\beta^2}{4c^2}}.
$$

We now give a lower bound on the right side of Lemma 4. Split $L^*$ into $N$ and $L^* \setminus N$. For $\mathbf u \in N$, use the orthogonality $\langle \mathbf t, \mathbf u \rangle = 0$. For $\mathbf u \in L^* \setminus N$, use the trivial bound $\cos 2\pi \langle \mathbf t, \mathbf u \rangle \geq -1$.
$$
\begin{align}
\underset{\mathbf u \sim D(L^*)}{\mathrm{Exp}} [ \cos 2\pi \langle \mathbf t, \mathbf u \rangle ]
& = \sum_{\mathbf u \in N} \frac{\rho(\mathbf u)}{\rho(L^*)} \cdot \cos 2\pi \langle \mathbf t, \mathbf u \rangle + \sum_{\mathbf u \in L^* \setminus N} \frac{\rho(\mathbf u)}{\rho(L^*)} \cdot \cos 2\pi \langle \mathbf t, \mathbf u \rangle \\
& \geq \frac{\rho(N)}{\rho(L^*)} - \frac{\rho(L^* \setminus N)}{\rho(L^*)}
= 1 - 2 \cdot \frac{\rho(L^* \setminus N)}{\rho(L^*)}.
\end{align}
$$
Applying [[#Banaszczyk's Inequality|Lemmas 1 and 2]], we obtain the following lower bound (B):
$$
\rho( L^* \setminus N) 
\leq \rho \left( L^* \setminus B \left(c \sqrt{\frac{n}{2\pi}} \right) \right) \leq e^{-\tfrac{\beta^2}{4c^2}} \cdot \rho(L^*)
\implies 
\underset{\mathbf u \sim D(L^*)}{\mathrm{Exp}} [ \cos 2\pi \langle \mathbf t, \mathbf u \rangle ] 
\geq 1 - 2 e^{-\tfrac{\beta^2}{4c^2}}.
$$

Choose $\alpha = 2$ and $\beta = \sqrt{18}$, then it holds that $e^{-\tfrac{\alpha^2}{2}} < 0.136$ and $e^{-\tfrac{\beta^2}{4c^2}} < 0.272$ when $n \geq 3$. Then the upper bound by (A) is $<0.408$ and the lower bound by (B) is $>0.456$, a contradiction. We can also check that $c\alpha + \beta < 8$ so the desired inequality holds. $\blacksquare$ 