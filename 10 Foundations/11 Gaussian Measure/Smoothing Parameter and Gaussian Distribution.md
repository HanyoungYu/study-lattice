---
title: Smoothing Parameter an Gaussian Distribution
date: 2026-11-26
tags: []
status: reviewed
source: https://cims.nyu.edu/~regev/papers/average.pdf
---
**Summary.** This note introduce the *smooth parameter* and its properties related to the Gaussian distribution. The Poisson summation formula has a foundational role to define the smooth parameter. It is used to show that a Gaussian distribution $D_s$ reduced modulo a parallelepiped $P$ is close to uniform if the parameter $s$ is not less than the smooth parameter. Furthermore, if $s$ is two times larger than the smooth parameter, then the discrete Gaussian distribution $D_s(\Lambda)$ has similar properties to the continuous one.

## Fourier Transform
---
We ignore convergence condition throughout this note. It is known that the Fourier transform is well-defined (in fact, it is a linear automorphism) over the [Schwartz space](https://en.wikipedia.org/wiki/Schwartz_space), and the Gaussian functions belong to the Schwartz space.

> **Definition 1.** (Fourier transform) The *Fourier transform* of a function $f: \mathbb R^n \to \mathbb C$ is the function $\hat f: \mathbb R^n \to \mathbb C$ defined as follows and it is inverted by the *inverse Fourier transform* as follows:
$$
\hat f(\mathbf y) = \int_{\mathbb R^n} f(\mathbf x) e^{-2\pi i \langle \mathbf x, \mathbf y \rangle} d \mathbf x, \quad
f(\mathbf x) = \int_{\mathbb R^n} \hat f(\mathbf y) e^{2\pi i \langle \mathbf x, \mathbf y \rangle} d \mathbf y.
$$

The following properties of the Fourier transform could be proved easily.

> **Lemma 2.** For all functions $f, g: \mathbb R^n \to \mathbb C$ and $\mathbf x, \mathbf y, \mathbf z \in \mathbb R^n$, the following holds:
1. (linearity) $af(\mathbf x) + bg(\mathbf x) \overset{\mathcal F}{\longmapsto} a \hat f(\mathbf y) + b \hat g(\mathbf y)$ for $a, b \in \mathbb C$.
2. (domain shifting) $f(\mathbf x - \mathbf z) \overset{\mathcal F}{\longmapsto} \hat f(\mathbf y) e^{-2\pi i \langle \mathbf y, \mathbf z \rangle}$.
3. (image shifting) $f(\mathbf x) e^{2\pi i \langle \mathbf x, \mathbf z \rangle} \overset{\mathcal F}{\longmapsto} \hat f(\mathbf y - \mathbf z)$.
4. (scaling) $f(a \mathbf x) \overset{\mathcal F}{\longmapsto} a^{-n} \cdot \hat f(\mathbf y / a)$ for $a > 0$.
5. (conjugation) $(f(\mathbf x))^* \overset{\mathcal F}{\longmapsto} (\hat f(-\mathbf y))^*$.
6. (convolution) $(f * g)(\mathbf x) \overset{\mathcal F}{\longmapsto} \hat f(\mathbf y) \cdot \hat g(\mathbf y)$ and $f(\mathbf x) \cdot g(\mathbf x) \overset{\mathcal F}{\longmapsto} (\hat f * \hat g)(\mathbf y)$.
7. (derivative) $\nabla_{\mathbf u} f(\mathbf x) \overset{\mathcal F}{\longmapsto} 2\pi i \langle \mathbf u, \mathbf y \rangle \hat f(\mathbf y)$ if the directional derivative $\nabla_{\mathbf u} f$ exists.
8. (separation) $f_1(x_1) \cdots f_n(x_n) \overset{\mathcal F}{\longmapsto} \hat f_1(y_1) \cdots \hat f_n(y_n)$.
9. (bounding) $| \hat f(\mathbf y) | \leq \int_{\mathbb R^n} | f(\mathbf x) | d \mathbf x$.

**Gaussian function.** The Fourier transform the one-dimensional Gaussian function $\rho(x) = e^{-\pi x^2}$ is
$$
\hat\rho(y) 
= \int_\mathbb R e^{-\pi x^2 - 2\pi i xy} dx
= e^{-\pi y^2} \int_\mathbb R e^{-\pi(x^2 + iy^2)} dx
= e^{-\pi y^2} \int_\mathbb R e^{-\pi t^2} dt
= e^{-\pi y^2}
$$
where the third equality holds by [Cauchy's theorem](https://en.wikipedia.org/wiki/Cauchy%27s_integral_theorem) over rectangular path. That is, $\rho(x)$ is invariant over the Fourier transform. So is the $n$-dimensional Gaussian function $\rho(\mathbf x) = e^{-\pi \Vert \mathbf x \Vert^2}$ by the separation property in Lemma 2. Now the scaling property in Lemma 2 gives the formula $\hat\rho_s(\mathbf y) = s^n \rho_{1/s}(\mathbf y)$ for the scaled Gaussian function $\rho_s(\mathbf x) = \rho(\mathbf x/s)$.

## Fourier Series
---
> **Definition 3.** (Fourier series) Let $\Lambda$ be an $n$-dimensional full-rank lattice with fundamental parallelepiped $P$ and let $f: \mathbb R^n \to \mathbb C$ be a $\Lambda$-periodic function. The *Fourier series* of $f$ is the function $\hat f: \Lambda^* \to \mathbb C$ given as follows and it is inverted by the following formula:
$$
\hat f(\mathbf y) = \frac{1}{\mathrm{vol}(\Lambda)} \int_P f(\mathbf x) e^{-2\pi i \langle \mathbf x, \mathbf y \rangle} d \mathbf x, \quad
f(\mathbf x) = \sum_{\mathbf y \in \Lambda^*} \hat f(\mathbf y)e^{2\pi i \langle \mathbf x, \mathbf y \rangle}.
$$

From now on, we abuse the following notation for simplicity: $f(S) = \sum_{x \in S}f(x)$ for a countable set $S$, only when the right summation converges.

> **Lemma 4.** (Poisson summation formula) For an $n$-dimensional full-rank lattice $\Lambda$ and a nice enough function $f: \mathbb R^n \to \mathbb C$, $f(\Lambda) = \mathrm{vol}(\Lambda^*) \hat f(\Lambda^*)$.

*Proof.* The function $g(\mathbf x) = f(\mathbf x + \Lambda)$ is $\Lambda$-periodic and hence we can consider its Fourier series. For any $\mathbf y \in \Lambda^*$ we have
$$
\begin{align}
\hat g(\mathbf y) 
& = \frac{1}{\mathrm{vol}(\Lambda)} \int_P \sum_{\mathbf z \in \Lambda} f(\mathbf x + \mathbf z)e^{-2\pi i \langle \mathbf x, \mathbf y \rangle} d \mathbf x
= \frac{1}{\mathrm{vol}(\Lambda)} \int_P  \sum_{\mathbf z \in \Lambda} f(\mathbf x + \mathbf z)e^{-2\pi i \langle \mathbf x + \mathbf z, \mathbf y \rangle} d \mathbf x \\
& = \frac{1}{\mathrm{vol}(\Lambda)} \int_{\mathbb R^n} f(\mathbf t) e^{-2\pi i\langle \mathbf t, \mathbf y \rangle} d \mathbf t
= \mathrm{vol}(\Lambda^*) \hat f(\mathbf y)
\end{align}
$$
where we used that $\langle \mathbf z , \mathbf y \rangle \in \mathbb Z$. By the inversion formula in Definition 3, it holds that $g(0) = \hat g(\Lambda^*)$ so we obtain the desired result $f(\Lambda) = \mathrm{vol}(\Lambda^*) \hat f(\Lambda^*).$ $\blacksquare$

**PSF for Gaussians.** Applying Lemma 4 to the Gaussian function $\rho_s$, we obtain the formula $\rho_s(\Lambda) = s^n \mathrm{vol}(\Lambda^*) \rho_{1/s}(\Lambda^*)$ and its shifted variant $\rho_s(\Lambda + \mathbf x) = s^n \mathrm{vol}(\Lambda^*) \sum_{\mathbf y \in \Lambda^*} \rho_{1/s}(\mathbf y) e^{-2\pi i \langle \mathbf x, \mathbf y \rangle}$. Applying triangle inequality, we obtain the following useful lemma and we can generalize the result to non-full-rank lattices.

> **Lemma 5.** For any (not necessarily full-rank) lattice $\Lambda \subset \mathbb R^n$, any vector $\mathbf x \in \mathbb R^n$, and any $s > 0$, the inequality $\rho_s(\Lambda + \mathbf x) \leq \rho_s(\Lambda)$ holds.

*Proof.* If the lattice $\Lambda$ is full-rank, then the dual lattice $\Lambda^*$ is well-defined. By triangle inequality,
$$
\rho_s(\Lambda + \mathbf x) 
= s^n \mathrm{vol}(\Lambda^*) \sum_{\mathbf y \in \Lambda^*} \rho_{1/s}(\mathbf y) e^{-2\pi i \langle \mathbf x, \mathbf y \rangle}
\leq s^n \mathrm{vol}(\Lambda^*) \rho_{1/s}(\Lambda^*) = \rho_s(\Lambda)
$$
since $e^{-2\pi i \langle \mathbf x, \mathbf y \rangle}$ has absolute value $1$. If $\Lambda$ is not full-rank, then define the subspace $V = \mathrm{span}(\Lambda) \subset \mathbb R^n$ and orthogonally decompose $\mathbf x = \mathbf v + \mathbf w$ for $\mathbf v \in V$ and $\mathbf w \in V^\bot$. Now we can use the above inequality in $V$ because $\Lambda$ is full-rank in the subspace $V$ and $\rho_s$ is spherically symmetric:
$$
\rho_s(\Lambda + \mathbf x)
= \rho_s(\Lambda + \mathbf v) \cdot \rho_s(\mathbf w)
\leq \rho_s(\Lambda + \mathbf v)
\leq \rho_s(\Lambda). \quad \blacksquare
$$

## Smoothing Parameter
---
Let $\mathbf X \in \mathbb R^n$ be a random variable following the Gaussian distribution $D_s$ whose density function is the normalized Gaussian function $\nu_s(\mathbf x) = s^{-n} \rho_s(\mathbf x)$. We are concerned with the distribution of $\mathbf Y = \mathbf X ~ \mathrm{mod} ~ P$ for a fundamental parallelepiped $P$ of a lattice $\Lambda$. We calculate its density function $f_\mathbf Y$ with Poisson summation formula as follows:
$$
f_\mathbf Y(\mathbf x) 
= \nu_s(\mathbf x + \Lambda) 
= s^{-n} \rho_s(\mathbf x + \Lambda) 
= \mathrm{vol}(\Lambda^*) \sum_{\mathbf y \in \Lambda^*} \rho_{1/s}(\mathbf y) e^{-2\pi i \langle \mathbf x, \mathbf y \rangle}.
$$
The statistical distance between the distribution of $\mathbf Y$ and the uniform distribution on $P$ is
$$
\begin{align}
\Delta(\mathbf Y, U(P)) 
& = \frac{1}{2} \int_P \left| f_\mathbf Y(\mathbf x) - \frac{1}{\mathrm{vol}(P)} \right| d \mathbf x
= \frac{\mathrm{vol}(\Lambda^*)}{2} \int_P \left| \sum_{\mathbf y \in \Lambda^* \setminus \{0\}} \rho_{1/s}(\mathbf y) e^{-2\pi i \langle \mathbf x, \mathbf y \rangle} \right| d \mathbf x \\
& \leq \frac{\mathrm{vol}(\Lambda^*)}{2} \int_P \rho_{1/s}(\Lambda^* \setminus \{0\}) d \mathbf x
= \frac{1}{2} \rho_{1/s}(\Lambda^* \setminus \{0\})
\end{align}
$$
where the inequality uses the triangle inequality. This leads to the definition of the smoothing parameter (Definition 6) and the bound for the statistical distance (Theorem 7). Note that the above inequality also holds when the center of the Gaussian distribution is shifted by $\mathbf c$.

> **Definition 6.** (smoothing parameter) For any $\varepsilon > 0$, we define the *smoothing parameter* of a full-rank lattice $\Lambda$ as the smallest $s$ such that $\rho_{1/s}(\Lambda^* \setminus \{0\}) \leq \varepsilon$ and denote it by $\eta_\varepsilon(\Lambda)$.

> **Theorem 7.** Let $\Lambda$ be a full-rank lattice with a fundamental parallelepiped $P$. If $s \geq \eta_\varepsilon(\Lambda)$, then the statistical distance between $D_s(\mathbf c) ~ \mathrm{mod} ~ P$ and $U(P)$ is at most $\varepsilon/2$.

The next lemma shows that when the Gaussian parameter $s$ is large enough, some statistical properties of discrete Gaussian distribution are very close to the continuous one.

> **Lemma 8.** Let $\Lambda \subset \mathbb R^n$ be a full-rank lattice. For any point $\mathbf c \in \mathbb R^n$, unit vector $\mathbf u \in \mathbb R^n$, real numbers $0 < \varepsilon < 1$ and $s \geq 2 \eta_\varepsilon(\Lambda)$,
$$
\left\vert \underset{\mathbf x \sim D_s(\Lambda, \mathbf c)}{\mathrm{Exp}}[ \langle \mathbf x - \mathbf c, \mathbf u \rangle ] \right\vert \leq \frac{\varepsilon s}{1-\varepsilon}, \quad
\left\vert \underset{\mathbf x \sim D_s(\Lambda, \mathbf c)}{\mathrm{Exp}} \left[ \langle \mathbf x - \mathbf c, \mathbf u \rangle^2 \right] - \frac{s^2}{2\pi} \right\vert \leq \frac{\varepsilon s^2}{1-\varepsilon}.
$$

*Proof.* Without loss of generality, we prove the inequalities for $s = 1$ and $\mathbf u = \mathbf e_1$. Then the result is generalized by rotating and scaling the lattice. Define a function $f: \mathbb R^n \to \mathbb C$ as $f(\mathbf x) = \rho(\mathbf x - \mathbf c)$ then its first and second derivatives satisfies
$$
\frac{\partial f}{\partial x_1}(\mathbf x) = -2\pi(x_1 - c_1) \cdot \rho(\mathbf x - \mathbf c), \quad
\frac{\partial^2 f}{\partial x_1^2}(\mathbf x) = \left( 4\pi^2(x_1 - c_1)^2 - 2\pi \right) \cdot \rho(\mathbf x - \mathbf c).
$$
By Lemmas 2 and 4,
$$
\sum_{\mathbf x \in \Lambda}(x_1 - c_1) \cdot \rho(\mathbf x - \mathbf c) 
= -\frac{1}{2\pi} \cdot \frac{\partial f}{\partial x_1}(\Lambda)
= -i \mathrm{vol}(\Lambda^*) \cdot \sum_{\mathbf y \in \Lambda^*} y_1 \cdot \hat f(\mathbf y), \\
\sum_{\mathbf x \in \Lambda} \left( (x_1 - c_1)^2 - \frac{1}{2\pi} \right) \cdot \rho(\mathbf x - \mathbf c)
= \frac{1}{4\pi^2} \cdot \frac{\partial^2 f}{\partial x_1^2}(\Lambda)
= -\mathrm{vol}(\Lambda^*) \cdot \sum_{\mathbf y \in \Lambda^*} y_1^2 \cdot \hat f(\mathbf y).
$$
Taking absolute norms to both sides, and using that $|y_1| \cdot \rho(\mathbf y) \leq \rho_2(\mathbf y)$ and $y_1^2 \cdot \rho(\mathbf y) \leq \rho_2(\mathbf y)$,
$$
\left\vert \sum_{\mathbf x \in \Lambda}(x_1 - c_1) \cdot \rho(\mathbf x - \mathbf c) \right\vert
\leq \mathrm{vol}(\Lambda^*) \sum_{\mathbf y \in \Lambda^* \setminus \{0\}} |y_1| \cdot \rho(\mathbf y)
\leq \mathrm{vol}(\Lambda^*) \cdot \rho_2(\Lambda^* \setminus \{0\}), \\
\left\vert \sum_{\mathbf x \in \Lambda} \left( (x_1 - c_1)^2 - \frac{1}{2\pi} \right) \cdot \rho(\mathbf x - \mathbf c) \right\vert
\leq \mathrm{vol}(\Lambda^*) \sum_{\mathbf y \in \Lambda^* \setminus \{0\}} y_1^2 \cdot \rho(\mathbf y)
\leq \mathrm{vol}(\Lambda^*) \cdot \rho_2(\Lambda^* \setminus \{0\}).
$$
Dividing left sides of two inequalities by $f(\Lambda) = \mathrm{vol}(\Lambda^*) \cdot \hat f(\Lambda^*)$, we get the desired expectations which are bounded by
$$
\frac{\mathrm{vol}(\Lambda^*) \cdot \rho_2(\Lambda^* \setminus \{0\})}{\mathrm{vol}(\Lambda^*) \cdot \hat f(\Lambda^*)}
\leq \frac{\rho_2(\Lambda^* \setminus \{0\})}{1 - \rho(\Lambda^* \setminus \{0\})}
\leq \frac{\varepsilon}{1-\varepsilon}
$$
since $\eta_\varepsilon(\Lambda) \leq 1/2$. $\blacksquare$

> **Corollary 9.** (first and second moment) Let $\Lambda \subset \mathbb R^n$ be a full-rank lattice. For any point $\mathbf c \in \mathbb R^n$,  real numbers $0 < \varepsilon < 1$ and $s \geq 2 \eta_\varepsilon(\Lambda)$,
$$
\left\Vert \underset{\mathbf x \sim D_s(\Lambda, \mathbf c)}{\mathrm{Exp}}[\mathbf x - \mathbf c] \right\Vert^2 
\leq \left( \frac{\varepsilon}{1-\varepsilon} \right)^2 s^2n, \quad
\underset{\mathbf x \sim D_s(\Lambda, \mathbf c)}{\mathrm{Exp}}\left[ \Vert \mathbf x - \mathbf c \Vert^2 \right] 
\leq \left( \frac{1}{2\pi} + \frac{\varepsilon}{1-\varepsilon} \right) s^2 n.
$$

*Proof.* Take any orthonormal basis $\mathbf u_1, \dots, \mathbf u_n \in \mathbb R^n$. Then
$$
\left\Vert \underset{\mathbf x \sim D_s(\Lambda, \mathbf c)}{\mathrm{Exp}}[\mathbf x - \mathbf c] \right\Vert^2 
= \sum_{i=1}^n \left( \underset{\mathbf x \sim D_s(\Lambda, \mathbf c)}{\mathrm{Exp}}[ \langle \mathbf x - \mathbf c, \mathbf u_i \rangle ] \right)^2
\leq \left( \frac{\varepsilon}{1-\varepsilon} \right)^2 s^2n, \\
\underset{\mathbf x \sim D_s(\Lambda, \mathbf c)}{\mathrm{Exp}}\left[ \Vert \mathbf x - \mathbf c \Vert^2 \right] 
= \sum_{i=1}^n \left( \underset{\mathbf x \sim D_s(\Lambda, \mathbf c)}{\mathrm{Exp}} \left[ \langle \mathbf x - \mathbf c, \mathbf u \rangle^2 \right] \right)
\leq \left( \frac{1}{2\pi} + \frac{\varepsilon}{1-\varepsilon} \right) s^2 n
$$
using Lemma 8 and triangle inequality. $\blacksquare$

## Lower and Upper Bounds
---
The smoothing parameter has the following lower (Lemma 10) and upper (Lemma 11) bounds.

> **Lemma 10.** (lower bound) For any $n$-dimensional full-rank lattice $\Lambda$ and any $0 < \varepsilon < 2$,
$$
\eta_\varepsilon(\Lambda) 
\geq \sqrt{\frac{\ln 2/\varepsilon}{\pi}} \cdot \frac{1}{\lambda_1 (\Lambda^*)}
\geq \sqrt{\frac{\ln 2/\varepsilon}{\pi}} \cdot \frac{\lambda_n(\Lambda)}{n}.
$$

*Proof.* Let $\mathbf v \in \Lambda^*$ be a vector of length $\lambda_1(\Lambda^*)$ and let $s = \eta_\varepsilon(\Lambda)$. Then,
$$
\varepsilon
= \rho_{1/s}(\Lambda^* \setminus \{0\}) 
\geq \rho_{1/s}(\mathbf v) + \rho_{1/s}(-\mathbf v) = 2e^{-\pi(s \lambda_1(\Lambda^*))^2}
\implies
s \geq \sqrt{\frac{\ln 2/\varepsilon}{\pi}} \cdot \frac{1}{\lambda_1(\Lambda^*)}.
$$
The second inequality is by the [[New Bounds in Some Transference Theorems in the Geometry of Numbers|transference theorem]]. $\blacksquare$

> **Lemma 11.** (upper bound) For any $n$-dimensional full-rank lattice $\Lambda$ and any $\varepsilon > 0$,
$$
\eta_\varepsilon(\Lambda) \leq \sqrt{\frac{\ln(2n(1 + 1/\varepsilon))}{\pi}} \cdot \lambda_n(\Lambda).
$$

*Proof.* Let $r = \sqrt{\ln(2n(1 + 1/\varepsilon))/\pi}$ and $s = r \lambda_n(\Lambda)$. Our goal is to show that $\rho_{1/s}(\Lambda^* \setminus \{0\}) \leq \varepsilon$. Let $\{ \mathbf v_1, \dots, \mathbf v_n \} \subset \Lambda$ be a set of $n$ linearly independent vectors each of length at most $\lambda_n(\Lambda)$, which exists by the definition of successive minima. Define the set $S_{i, j} = \{\mathbf y \in \Lambda^* : \langle \mathbf v_i, \mathbf y \rangle = j\}$, then we can write it as $S_{i, j} = S_{i, 0} + \mathbf w_{i, j} + j \mathbf u_i$ for $\mathbf u_j = \mathbf v_i / \Vert \mathbf v_i \Vert^2$ and some vector $\mathbf w_{i,j}$ orthogonal to $\mathbf v_i$. Using $\Vert \mathbf u_i \Vert \geq 1 / \lambda_n(\Lambda)$ and Lemma 5, we see that
$$
\rho_{1/s}(S_{i, j}) 
= \rho_{1/s}(S_{i, 0} + \mathbf w_{i, j}) \cdot \rho_{1/s}(j \mathbf u_i)
\leq \rho_{1/s}(S_{i,0}) \cdot e^{-\pi(jr)^2}.
$$
Using the bound $\sum_{j \neq 0} x^{-j^2} \leq 2 \sum_{j>0} x^{-j} = 2/(j-1)$ for all $x > 1$, we get
$$
\rho_{1/s}(\Lambda^* \setminus S_{i,0})
= \sum_{j \neq 0} \rho_{1/s}(S_{i, j})
\leq \rho_{1/s}(S_{i,0}) \cdot \sum_{j \neq 0} e^{-\pi(jr)^2}
\leq (\rho_{1/s}(\Lambda^*) - \rho_{1/s}(\Lambda^* \setminus S_{i, 0})) \cdot \frac{2}{e^{\pi r^2} - 1} \\
\implies \rho_{1/s}(\Lambda^* \setminus S_{i,0}) 
\leq \frac{2}{e^{\pi r^2} + 1} \cdot \rho_{1/s}(\Lambda^*).
$$
Since $\rho_{1/s}$ is positive, summing over all $1 \leq i \leq n$ gives  
$$
\rho_{1/s}(\Lambda^* \setminus \{0\})
\leq \sum_{i=1}^n \rho_{1/s}(\Lambda^* \setminus S_{i,0})
\leq \frac{2n}{e^{\pi r^2} + 1} \cdot (1 + \rho_{1/s}(\Lambda^* \setminus \{0\})) \\
\implies \rho_{1/s}(\Lambda^* \setminus \{0\}) 
\leq \frac{2n}{e^{\pi r^2} + 1 - 2n}
< \frac{1}{e^{\pi r^2}/2n - 1}
= \varepsilon
$$
by our choice of $r$. $\blacksquare$ 

Lemma 11 is equivalently written as Corollary 12. It says that if the ratio $r = \eta_\varepsilon(\Lambda)/\lambda_n(\Lambda)$ grows just slightly faster than $\sqrt{\log n}$, then the *unevenness* $\varepsilon \approx 2n/e^{\pi r^2}$ becomes negligibly small.

> **Corollary 12.** For any super-logarithmic function $\omega(\log n)$, there exist a negligible function $\varepsilon(n)$ such that $\eta_\varepsilon(\Lambda) \leq \sqrt{\omega(\log n)} \cdot \lambda_n(\Lambda)$.