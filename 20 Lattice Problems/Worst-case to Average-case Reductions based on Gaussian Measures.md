---
title: Worst-case to Average-case Reductions based on Gaussian Measures
date: 2026-11-24
tags:
  - SIS
  - SIVP
status: reviewed
source: https://cims.nyu.edu/~regev/papers/average.pdf
---
**Summary.** This note show that the short integer solution problem $\mathrm{SIS}(n, m, q)$ *on the average* for $m = \Theta(n \log n)$ and $q = O(n^2 \log n)$ is as hard as solving the short independent vectors problem $\mathrm{SIVP}(n, \gamma)$ in the *worst case* for the approximation factor $\gamma = \omega(n \log n)$.

## Lattice Problems
---
**Generalized independent vectors problem.** An input to $\mathrm{GIVP}(n, \gamma, \phi)$ is an $n$-dimensional lattice $\Lambda \subseteq \mathbb R^n$ (represented by its basis $\mathbf B \in \mathbb R^{n \times n}$). The goal is to output a set of $n$ linearly independent vectors $\mathbf S \subset \Lambda$ such that $\Vert \mathbf S \Vert \leq \gamma(n) \cdot \phi(\Lambda)$, where 
- $\gamma$ is an approximation factor depending on dimension $n$, and
- $\phi$ is a function depending on lattice $\Lambda$.
Here we denote by $\Vert \mathbf S \Vert$ the largest $\ell_2$-norm of vectors in $\mathbf S$. Taking $\phi = \lambda_n$ as an $n$-th successive minima, $\mathrm{GIVP}(n, \gamma, \lambda_n)$ is exactly the same problem as $\mathrm{SIVP}(n, \gamma)$.

**Incremental guaranteed distance decoding.** An input to $\mathrm{IncGDD}(n, \gamma, \phi, g)$ is 
- an $n$-dimensional lattice $\Lambda \subseteq \mathbb R^n$,
- a set of $n$ linearly independent vectors $\mathbf S \subset \Lambda$,
- a target point $\mathbf t \in \mathbb R^n$, and
- a real value $r > \gamma(n) \cdot \phi(\Lambda)$.
The goal is to output a lattice vector $\mathbf s \in \Lambda$ such that $\Vert \mathbf s - \mathbf t \Vert \leq \Vert \mathbf S \Vert / g + r$. The real value $g > 0$ determines how much shorter the distance is than vectors in $\mathbf S$. The value $r$ guarantees the existence of close vector to $\mathbf t$.

**Short integer solution problem.** An input to $\mathrm{SIS}(n, m, q, \beta)$ is a matrix $\mathbf A \in \mathbb Z_q^{n \times m}$. The goal is to output a nonzero vector $\mathbf z \in \mathbb Z^m$ such that $\mathbf{Az} \equiv 0 ~ (\text{mod} ~ q)$ and $\Vert \mathbf z \Vert \leq \beta$. We assume $n < m$ to guarantee the existence of nonzero solution to $\mathbf{Az} \equiv 0 ~ (\text{mod} ~ q)$. We also assume $\beta \geq \sqrt m \cdot q^{n/m}$ to guarantee the existence of short solution, which is proved by the pigeonhole principle. If we omit the bound $\beta$, it is implicitly set as small as possible, i.e. $\beta = \sqrt m \cdot q^{n/m}$.

## Main Result
---
> **Theorem 1.** ($\mathrm{SIVP} \leq \mathrm{SIS}$) For any integer $m = \Theta(n \log n)$ there exists a modulus $q = O(n^2 \log n)$ such that for any approximation factor $\gamma = \omega(n \log n)$, solving $\mathrm{SIS}(n, m, q)$ *on the average* with non-negligible probability is at least as hard as solving the *worst-case* problem $\mathrm{SIVP}(n, \gamma)$.

*Proof.* We use the problem $\mathrm{IncGDD}(n, \gamma, \phi, g)$ as an intermediate block for the worst-case to average-case reduction. We first prove $\mathrm{IncGDD}(n, \gamma', \eta_\varepsilon, g) \leq \mathrm{SIS}(n, m, q, \beta)$ in [[#Worst-case to Average-case|Lemma 4]]. Here, taking $m = \Theta(n \log n)$, $g = 8$, and $\beta = \sqrt m \cdot q^{n/m}$ gives $q \geq 8mn q^{n/m}$ i.e. $q = O(n^2 \log n)$ and $\gamma' = O(n \sqrt{\log n})$. In [[#Other Reductions|Lemma 5]], we extend the reduction by $\mathrm{GIVP}(n, 8\gamma', \eta_\varepsilon) \leq \mathrm{IncGDD}(n, \gamma', \eta_\varepsilon, g)$. The bound for the [[Smoothing Parameter and Gaussian Distribution#Lower and Upper Bounds|smoothing parameter]] $\eta_\varepsilon(\Lambda) \leq \sqrt{\omega(\log n)} \cdot \lambda_n(\Lambda)$ results to the reduction $\mathrm{SIVP}(n, \gamma) \leq \mathrm{GIVP}(n, 8\gamma', \eta_\varepsilon)$ for $\gamma = 8\gamma' \sqrt{\omega(\log n)} = \omega(n \log n)$. $\blacksquare$

## Worst-case to Average-case
---
> **Lemma 2.** (sampling) There is a PPT algorithm $\mathcal S(\Lambda, \mathbf t, s)$ that on input an $n$-dimensional lattice $\Lambda$ with fundamental parallelepiped $P$, a vector $\mathbf t \in \mathbb R^n$, and a real $s \geq \eta_\varepsilon(\Lambda)$ for some $\varepsilon > 0$, outputs a pair of vectors $(\mathbf c, \mathbf y) \in P \times \Lambda$ such that
- the distribution of vector $\mathbf c$ is within statistical distance $\Delta(\mathbf c, U(P)) \leq \varepsilon/2$ from the uniform distribution over $P$;
- for any $\hat{\mathbf c} \in P$, the conditional distribution of $\mathbf y$ given $\mathbf c = \hat{\mathbf c}$ is equal to the discrete Gaussian distribution $D_s(\Lambda, \mathbf t + \hat{\mathbf c})$.

*Proof.* The procedure $\mathcal S(\Lambda, \mathbf t, s)$ is the following:
1. Sample a noise vector $\mathbf r \leftarrow D_s(\mathbf t)$ from the continuous Gaussian distribution.
2. Output $\mathbf c = - \mathbf r ~\text{mod}~ P$ and $\mathbf y = \mathbf r + \mathbf c$.

The first property directly comes from the definition of [[Smoothing Parameter and Gaussian Distribution#Smoothing Parameter|smoothing parameter]]. For the second property, fix any $\hat{\mathbf c} \in P$. Conditioning on $\mathbf c = \hat{\mathbf c}$ is the same as conditioning on $\mathbf r + \hat{\mathbf c} \in \Lambda$. Hence, the distribution of $\mathbf r + \hat{\mathbf c}$ under this condition is $D_s(\Lambda, \mathbf t + \hat{\mathbf c})$. $\blacksquare$

> **Lemma 3.** (combining) There is a PPT algorithm $\mathcal A^{\mathcal F}(\Lambda, \mathbf S, \mathbf C, q)$ that on input an $n$-dimensional lattice $\Lambda$ with fundamental parallelepiped $P$, a set of $n$ linearly independent vectors $\mathbf S \subset \Lambda$, a set of $m$ vectors $\mathbf C \subset P$, and a positive integer $q$, makes a single oracle call $\mathbf z \leftarrow \mathcal F(\mathbf A)$ and outputs a vector $\mathbf x \in \mathbb R^n$ such that
- if the matrix $\mathbf C \in P^m$ is distributed uniformly at random, then so is the query matrix $\mathbf A \in \mathbb Z_q^{n \times m}$;
- if the oracle's answer satisfies $\mathbf z \in \Lambda_q^\bot(\mathbf A)$ (the [[Solving Decision-LWE via Solving the Short Integer Solutions Problem#Lattice Duality|SIS lattice]]), then the output satisfies $\mathbf x \in \Lambda$;
- the distance is bounded by $\Vert \mathbf x - \mathbf{Cz} \Vert \leq n \sqrt m \Vert \mathbf S \Vert \Vert \mathbf z \Vert / q$.

*Proof.* The procedure $\mathcal A^{\mathcal F}(\Lambda, \mathbf S, \mathbf C, q)$ is the following:
1. Sample $m$ uniformly random lattice vectors $\mathbf v_i \leftarrow U(\Lambda ~\text{mod}~ P(\mathbf S))$ for each $1 \leq i \leq m$ and define the matrix $\mathbf V = [\mathbf v_1 | \cdots | \mathbf v_m]$.
2. Define the matrix $\mathbf W = \mathbf V + \mathbf C ~\text{mod}~ P(\mathbf S)$ whose each column is distributed uniformly at random over $P(\mathbf S)$, if so is $\mathbf C$ over $P$.
3. Define the query $\mathbf A = \lfloor q \mathbf S^{-1} \mathbf W \rfloor \in \mathbb Z_q^{n \times m}$ and invoke the oracle $\mathcal F$ to obtain $\mathbf z \leftarrow \mathcal F(\mathbf A)$.
4. Output the vector $\mathbf x = (\mathbf C - \mathbf W + \mathbf{SA}/q) \mathbf z$.

The first property is clear. The second property holds because $\mathbf C = \mathbf W ~ (\text{mod} ~ P)$ and $\mathbf{Az}/q \in \mathbb Z^n$. For the third property, write $\mathbf U = q \mathbf S^{-1} \mathbf W$ so that
$$
\Vert \mathbf x - \mathbf{Cz} \Vert 
= \left\Vert \left( \mathbf W - \frac{\mathbf{SA}}{q} \right) \mathbf z \right\Vert
= \frac{1}{q} \Vert \mathbf S (\mathbf U - \lfloor \mathbf U \rfloor) \mathbf z \Vert.
$$
Since all entries of $\mathbf U - \lfloor \mathbf U \rfloor$ are in $[0, 1)$, the vector $(\mathbf U - \lfloor \mathbf U \rfloor) \mathbf z$ has all entries bounded by $\Vert \mathbf z \Vert_1 \leq \sqrt m \Vert \mathbf z \Vert$. Then follows by triangle inequality that $\Vert \mathbf S (\mathbf U - \lfloor \mathbf U \rfloor) \mathbf z \Vert \leq n \sqrt m \Vert \mathbf S \Vert \Vert \mathbf z \Vert$. $\blacksquare$

> **Lemma 4.** ($\mathrm{IncGDD} \leq \mathrm{SIS}$) For any integers $g > 0$ and $m, \beta = \text{poly}(n)$, and a negligible number $\varepsilon = \text{negl}(n)$, there is a PPT reduction from solving $\mathrm{IncGDD}(n, \gamma, \eta_\varepsilon, g)$ for $\gamma = \beta \sqrt n$ in the worst case to solving $\mathrm{SIS}(n, m, q, \beta)$ for $q \geq gn \sqrt m \beta$ on the average with non-negligible probability.

*Proof.* Let $\mathcal F$ be an oracle that solves $\mathrm{SIS}(n, m, q, \beta)$ on the average. In other words, denoting as $H(\mathbf A)$ the event that the oracle output $\mathbf z \leftarrow \mathcal F(\mathbf A)$ satisfies $\mathbf z \in \Lambda_q^\bot(\mathbf A) \setminus \{0\}$ and $\Vert \mathbf z \Vert \leq \beta$, it holds for a non-negligible value $\delta = 1 / \text{poly}(n)$ that $\Pr[H(\mathbf A')] \geq \delta$ when $\mathbf A'$ is uniformly random.

Given an $\mathrm{IncGDD}(n, \gamma, \eta_\varepsilon, g)$ instance $(\Lambda, \mathbf S, \mathbf t, r)$, the reduction performs the following:
1. Pick an index $j \leftarrow U(\{1, \dots, m\})$ and a nonzero integer $\alpha \leftarrow U(\{-\beta, \dots, \beta\} \setminus \{0\})$ uniformly at random. For each $1 \leq i \leq m$, define the vector $\mathbf t_j = - \mathbf t / \alpha$ if $i = j$, or $\mathbf t_j = 0$ otherwise.
2. For each $1 \leq i \leq m$, compute the pair $(\mathbf c_i, \mathbf y_i) \leftarrow \mathcal S(\Lambda, \mathbf t_i, s)$ for $s = 2r / \gamma$ using the sampling procedure of Lemma 2. Define the matrices $\mathbf C = [\mathbf c_1 | \cdots | \mathbf c_m]$ and $\mathbf Y = [\mathbf y_1 | \cdots | \mathbf y_m]$.
3. Call the combining algorithm $\mathbf x \leftarrow \mathcal A^{\mathcal F}(\Lambda, \mathbf S, \mathbf C, q)$ in Lemma 3 using $\mathcal F$ as an oracle. Output the vector $\mathbf s = \mathbf x - \mathbf{Yz}$ where $\mathbf z \leftarrow \mathcal F(\mathbf A)$ is the answer returned by $\mathcal F$ to $\mathcal A$'s query $\mathbf A$.

We first show that there is a good guess for an entry of the oracle output. Denote as $H_{j, \alpha}(\mathbf A)$ the event that that the oracle output $\mathbf z \leftarrow \mathcal F(\mathbf A)$ satisfies $\mathbf z \in \Lambda_q^\bot(\mathbf A) \setminus \{0\}$, $\Vert \mathbf z \Vert \leq \beta$, and $z_j = \alpha$. The union bound for all possible $j \in \{1, \dots, m\}$ and $\alpha \in \{-\beta, \dots, \beta\} \setminus \{0\}$ gives
$$
\sum_{j, \alpha} \Pr[H_{j, \alpha}(\mathbf A')] 
\geq \Pr \left[ \bigcup_{j, \alpha} H_{j, \alpha}(\mathbf A') \right]
= \Pr[H(\mathbf A')]
\geq \delta
$$
for a uniformly random matrix $\mathbf A' \in \mathbb Z_q^{n \times m}$. This implies that there is a specific index $(j, \alpha)$ such that $\Pr[H_{j, \alpha}(\mathbf A')]  \geq \delta/2m\beta$, which is non-negligible. For the rest of the proof, we fix the index.

Next we show that the event $H_{j, \alpha}(\mathbf A)$ for oracle's query $\mathbf A$ has probability almost the same as above. We start from that the distribution of $\mathbf C$ is indistinguishable from uniform by Lemma 2:
$$
\Delta(\mathbf C, U(P^m)) 
\leq \sum_{i=1}^m \Delta(\mathbf c_i, U(P))
\leq \frac{m\varepsilon}{2}
= \text{negl}(n).
$$
On input a uniformly random matrix $\mathbf C' \leftarrow U(P^m)$, the distribution of the query $\mathbf A' \in \mathbb Z_q^{n \times m}$ asked by $\mathcal A^{\mathcal F}(\Lambda, \mathbf S, \mathbf C, q)$ is also uniform. The statistical distance cannot increase by the application of a (possibly randomized) function, so it holds that $\Delta(\mathbf A, U(\mathbb Z_q^{n \times m})) \leq \Delta(\mathbf C, U(P^m))$. Furthermore, we obtain $|\Pr[H_{j, \alpha}(\mathbf A)] - \Pr[H_{j, \alpha}(\mathbf A')]| \leq \Delta(\mathbf A, U(\mathbb Z_q^{n \times m}))$ by applying the indicator function $\mathbf 1_{H_{j, \alpha}}$.

Now we condition on the event $H_{j, \alpha}(\mathbf A)$. Define the matrix $\mathbf T = [\mathbf t_1 | \cdots | \mathbf t_m]$ then we have $\mathbf{Tz} = -\mathbf t$
since $\mathbf t_j = -\mathbf t/\alpha$ and $z_j = \alpha$. Hence we can write $\mathbf s - \mathbf t = \mathbf x + (\mathbf T - \mathbf Y) \mathbf z$. By Lemma 3, we have
$$
\Vert \mathbf x - \mathbf{Cz} \Vert \leq \frac{n \sqrt m \beta \Vert \mathbf S \Vert}{q} \leq \frac{\Vert \mathbf S \Vert}{g}
$$
so all we have to do is to bound the probability that $\Vert (\mathbf C + \mathbf T - \mathbf Y) \mathbf z \Vert \leq r$. Then it holds by the triangle inequality that $\Vert \mathbf s - \mathbf t \Vert \leq \Vert \mathbf S \Vert / g + r$ so $\mathrm{IncGDD}(n, \gamma, \eta_\varepsilon, g)$ is solved.

Each vector $\mathbf y_i$ is distributed according to $D_s(\Lambda, \mathbf t_i + \mathbf c_i)$ for $1 \leq i \leq m$ by Lemma 2. Because $s \geq 2\eta_\varepsilon(\Lambda)$, it holds for $\mathbf R = \mathbf Y - \mathbf C - \mathbf T$ by the property of [[Smoothing Parameter and Gaussian Distribution#Smoothing Parameter|discrete Gaussian random variables]] that
$$
\mathrm{Exp}[\Vert \mathbf r_i \Vert^2] \leq \left( \frac{1}{2\pi} + \frac{\varepsilon}{1-\varepsilon} \right) s^2 n, \quad
\Vert \mathrm{Exp}[\mathbf r_i] \Vert^2 \leq \left( \frac{\varepsilon}{1-\varepsilon} \right)^2 s^2 n.
$$
Since each column of $\mathbf R$ is independent, we can bound the expectation of $\Vert \mathbf{Rz} \Vert^2$ as follows:
$$
\begin{align}
\mathrm{Exp} & [\Vert \mathbf{Rz} \Vert^2]
= \sum_{i, j = 1}^m z_i z_j \mathrm{Exp}[\langle \mathbf r_i, \mathbf r_j \rangle] 
= \sum_{i=1}^m z_i^2 \mathrm{Exp}[\Vert \mathbf r_i \Vert^2] + \sum_{i \neq j} z_i z_j \langle \mathrm{Exp}[\mathbf r_i], \mathrm{Exp}[\mathbf r_j] \rangle \\
& \leq \Vert \mathbf z \Vert^2 \left( \frac{1}{2\pi} + \frac{\varepsilon}{1-\varepsilon} \right) s^2 n + \Vert \mathbf z \Vert_1^2 \left( \frac{\varepsilon}{1-\varepsilon} \right)^2 s^2 n
\leq \left( \frac{1}{2\pi} + \frac{\varepsilon}{1-\varepsilon} + m \left( \frac{\varepsilon}{1-\varepsilon} \right)^2 \right) \beta^2 s^2 n.
\end{align}
$$
Using $s = 2r / \gamma$ and $\gamma = \beta \sqrt n$, we get $\beta^2 s^2 n = 4r^2$. Also, since $m = \mathrm{poly}(n)$ and $\varepsilon = \mathrm{negl}(n)$,
$$
\mathrm{Exp} [\Vert \mathbf{Rz} \Vert^2]
\leq \left( \frac{1}{2\pi} + \mathrm{negl}(n) \right) \cdot 4r^2 \leq \frac{2}{3}r^2
$$
for sufficiently large $n$. Then we get the bound $\Pr[\Vert \mathbf{Rz} \Vert > r] \leq 2/3$ by Markov inequality. This proves that the probability of $\Vert \mathbf s - \mathbf t \Vert \leq \Vert \mathbf S \Vert / g + r$ is at least $1/3$. $\blacksquare$

## Other Reductions
---
The original paper describes three reductions from different lattice problems to $\mathrm{IncGDD}$. In this note, we only deal with the reduction from $\mathrm{GIVP}$, which leads to the desired one from $\mathrm{SIVP}$.

> **Lemma 5.** ($\mathrm{GIVP} \leq \mathrm{IncGDD}$) For any $\gamma \geq 1$ and any $\phi$, there exists a reduction from $\mathrm{GIVP}(n, 8\gamma, \phi)$ to $\mathrm{IncGDD}(n, \gamma, \phi, 8)$.

*Proof.* The reduction is the following iterative process:
1. Initially let $\mathbf S$ be any basis of the input lattice $\Lambda$.
2. Reorder the set $\mathbf S$ so that $\mathbf s_1$ is the longest vector. Then take $\mathbf t$ to be a vector orthogonal to $\mathbf s_2, \dots, \mathbf s_n$ of length $\Vert \mathbf S \Vert / 2$.
3. Apply the $\mathrm{IncGDD}(n, \gamma, \phi, 8)$ oracle with the instance $(\Lambda, \mathbf S, \mathbf t, r)$ for $r = \Vert \mathbf S \Vert / 8$.
4. If it succeeds, we obtain a vector $\mathbf u \in \Lambda$ with distance at most $\Vert \mathbf S \Vert / 8 + r = \Vert \mathbf S \Vert / 4$. Then replace $\mathbf s_1$ with $\mathbf u$ and go back to the step 2.
5. If it fails, it must be the case that $r \leq \gamma(n) \cdot \phi(\Lambda)$, i.e. $\Vert \mathbf S \Vert \leq 8 \gamma(n) \cdot \phi(\Lambda)$. Then we abort and output $\mathbf S$.

In step 4, the vector $\mathbf u$ has length at most $\Vert \mathbf t \Vert + \Vert \mathbf S \Vert / 4 = \Vert \mathbf S \Vert \cdot (3/4)$. This procedure terminates after a polynomial number of steps since the potential $\prod_{i=1}^n \Vert \mathbf s_i \Vert$ decreases by a constant ratio at each step. In step 5, the output $\mathbf S$ is clearly a solution to $\mathrm{GIVP}(n, 8\gamma, \phi)$. $\blacksquare$