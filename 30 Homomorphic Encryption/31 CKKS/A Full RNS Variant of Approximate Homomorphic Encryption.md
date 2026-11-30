---
title: A Full RNS Variant of Approximate Homomorphic Encryption
date: 2026-11-07
tags:
  - HE
  - CKKS
  - RNS
status: reviewed
source: https://eprint.iacr.org/2018/931
---
**Summary:** Residue Number System (RNS) is a technique to represent a number with big modulus as a tuple of numbers with small moduli, which supports efficient arithmetic of big numbers with only word-size operations. To apply this to the [[Homomorphic Encryption for Arithmetic of Approximate Numbers|CKKS scheme]] to improve its performance, we introduce approximate basis for moduli and RNS-friendly basis conversion algorithm. We finally describe a full RNS variant of CKKS.

**Questions:** What I still don't understand.

## Residue Number System
---
**RNS representation:** Let $B = \{p_0, \dots, p_{k-1}\} \subset \mathbb Z$ be a *basis* (pairwise coprime integers) and let $P = p_0 \cdots p_{k-1}$. We denote the ring isomorphism from the Chinese remainder theorem (CRT) by $[ \cdot ]_B : \mathbb Z_P \rightarrow \mathbb Z_{p_0} \times \cdots \times \mathbb Z_{p_{k-1}}$, defined as $[a]_B = ([a]_{p_0}, \dots, [a]_{p_{k-1}})$. It is called the *residue number system (RNS) representation* of $a \in \mathbb Z_P$. It can be naturally extended to a ring isomorphism from $R_P$ to $R_{p_0} \times \cdots \times R_{p_{k-1}}$ by applying it coefficient-wise over the cyclotomic rings.

**Basis conversion:** Let $B = \{p_0, \dots, p_{k-1}\}$, $C = \{q_0, \dots, q_{\ell - 1}\}$, $D = \{p_0, \dots, p_{k-1}, q_0, \dots, q_{\ell-1}\} \subset \mathbb Z$ be bases and let $P = p_0 \cdots p_{k-1}$, $Q = q_0 \cdots q_{\ell-1}$. We can convert the RNS representation $[a]_C = (a^{(0)}, \dots, a^{(\ell-1)}) \in \mathbb Z_{q_0} \times \cdots \times \mathbb Z_{q_{\ell-1}}$ of an integer $a \in \mathbb Z_Q$ into
$$
\underset{C \rightarrow B}{\mathsf{Convert}}([a]_C) = \left( \left[ \sum_{j \in [\ell]} [a^{(j)} \hat q_j^{-1}]_{q_j} \cdot \hat q_j \right]_{p_i} \right)_{i \in [k]} \in \mathbb Z_{p_0} \times \cdots \times \mathbb Z_{p_{k-1}}
$$
where $\hat q_j = Q/q_j$ and the multiplicative inverse $\hat q_j^{-1}$ is computed in $\mathbb Z_{q_j}$.

> **Lemma 1 (RNS basis conversion).** For an integer $a \in \mathbb Z_Q$, $\mathsf{Convert}_{C \rightarrow B}([a]_C) = [a + Qe]_B$ for a small integer $e \in \mathbb Z$ satisfying $|a + Qe| \leq Q\ell/2$.

*Proof.* Since $\hat q_j \equiv 0 ~ (\text{mod} ~ q_i)$ for $i \neq j$, it holds that
$$
\sum_{j \in [\ell]} [a^{(j)} \hat q_j^{-1}]_{q_j} \cdot \hat q_j
\equiv \underbrace{\sum_{j \neq i} [a^{(j)} \hat q_j^{-1}]_{q_j} \cdot \hat q_j}_{0 ~ (\text{mod} ~ q_i)} + [a^{(i)} \hat q_i^{-1}]_{q_i} \cdot \hat q_i
\equiv a^{(i)} \hat q_i^{-1} \hat q_i \equiv a \mod q_i
$$
for every $i \in [\ell]$. Hence, by the Chinese remainder theorem, the right side is equivalent to $a$ modulo $Q$. Furthermore,
$$
\left\vert \sum_{j \in [\ell]} [a^{(j)} \hat q_j^{-1}]_{q_j} \cdot \hat q_j \right\vert
\leq \sum_{j \in [\ell]} | [a^{(j)} \hat q_j^{-1}]_{q_j} | \cdot \hat q_j
\leq \sum_{j \in [\ell]} \frac{q_j \hat q_j}{2} = \frac{Q\ell}{2}
$$
since $|[a^{(j)} \hat q_j^{-1}]_{q_j}| \leq q_j/2$ for every $j \in [\ell]$. $\blacksquare$

## Modulus Switching
---
**Approximate basis:** In [[Homomorphic Encryption for Arithmetic of Approximate Numbers|CKKS]], the ciphertext modulus should be chosen as a power of a fixed base $Q_\ell = q^\ell$ to have the same scaling ratio. But this point makes it difficult to use the RNS representation. To overcome this obstacle, we use a basis consisting of approximate values of a fixed base. Given a scalar factor $q$ and a bit precision $\eta$, we find a basis $C = \{q_0, \dots, q_L\} \in \mathbb Z$ such that $|q/q_\ell-1| < 2^{-\eta}$ for every $\ell \in [L+1]$. We set the level-$\ell$ ciphertext modulus as $Q_\ell = q_0 \cdots q_\ell$ so that $Q_\ell / Q_{\ell - 1} = q_\ell \approx q$. Then the rescaling algorithm converts an encryption of a message $m$ at level $\ell$ into an encryption of $m/q_\ell$ at level $\ell-1$. An approximation is bounded by
$$
\left\vert \frac{m}{q_\ell} - \frac{m}{q} \right\vert = \left\vert \frac{q}{q_\ell} - 1 \right\vert \left\vert \frac{m}{q} \right\vert < 2^{-\eta} \left\vert \frac{m}{q} \right\vert
$$
so it does not destroy the significant digits when $\eta$ is sufficiently large.

**Modulus raising:** We describe a procedure $\mathsf{ModUp}_{C \rightarrow D}$ which computes an RNS representation $[\tilde a]_D$ from $[a]_C$, where $\tilde a \equiv a ~ (\text{mod} ~ Q)$ and $| \tilde a | \leq Q\ell/2$. For bases $B$, $C$, and $D$, we use the same setting to [[#Residue Number System]] from now on.

> **Algorithm 1 (modulus raising).** 
> **Input:** An RNS representation $[a]_C = (a^{(0)}, \dots, a^{(\ell-1)})$ and bases $C$, $D$.
> **Output:** An RNS representation $[\tilde a]_D$ for $\tilde a \equiv a ~ (\text{mod} ~ Q)$ and $| \tilde a | \leq Q\ell/2$.

$(\tilde a^{(0)}, \dots, \tilde a^{(k-1)}) \leftarrow \mathsf{Convert}_{C \rightarrow B}([a]_C)$.
Return $(\tilde a^{(0)}, \dots, \tilde a^{(k-1)}, a^{(0)}, \dots, a^{(\ell-1)})$.

**Modulus reduction:** Contrary to modulus raising, the procedure $\mathsf{ModDown}_{D \rightarrow C}$ computes an RNS representation $[b]_C$ from $[\tilde b]_D$, where $b \approx P^{-1} \tilde b$. The algorithm consists of three parts.
1. Take the first component $[\tilde b]_B$ which is the same as $[a]_B$ for $a = [\tilde b]_P$.
2. Convert $[\tilde b]_B$ to $[\tilde a]_C$ where $\tilde a \equiv \tilde b ~ (\text{mod} ~ P)$ and $| \tilde a | \leq Pk/2 \ll PQ$.
3. Derive the RNS representation of $b = P^{-1}(\tilde b - \tilde a) \approx P^{-1} \tilde b$ with respect to the basis $C$.

> **Algorithm 2 (modulus reduction).**
> **Input:** An RNS representation $[\tilde b]_D = (\tilde b^{(0)}, \dots, \tilde b^{(k+\ell-1)})$ and bases $C$, $D$.
> **Output:** An RNS representation $[b]_C$ for $b \approx P^{-1} \tilde b$.

$(\tilde a^{(0)}, \dots, \tilde a^{(\ell-1)}) \leftarrow \mathsf{Convert}_{B \rightarrow C}(\tilde b^{(0)}, \dots, \tilde b^{(k-1)})$.
For $j = 0, \dots, \ell - 1$ do
	$b^{(j)} \leftarrow \left[ P^{-1} (\tilde b^{(k+j)} - \tilde a^{(j)}) \right]_{q_j}$.
Return $(b^{(0)}, \dots, b^{(\ell-1)})$.

## Full RNS Variant of CKKS
---
**Setup:** Choose a base integer $q$, a power-of-two ring dimension $N$, the number of levels $L$, and the bit precision $\eta$. We also choose a secret key distribution $\chi_\text{key}$, an encryption key distribution $\chi_\text{enc}$, and an error distribution $\chi_\text{err}$. For RNS, choose a basis $D = \{p_0, \dots, p_{k-1}, q_0, \dots, q_L\}$ such that $|q/q_\ell - 1| < 2^{-\eta}$ for $1 \leq \ell \leq L$. Write some bases and constants as
$$
B = \{p_0, \dots, p_{k-1}\}, \quad C_\ell = \{ q_0, \dots, q_\ell \}, \quad D = B \cup C_\ell = \{p_0, \dots, p_{k-1}, q_0, \dots, q_\ell\}, \\
P = p_0 \cdots p_{k-1}, \quad Q_\ell = q_0 \cdots q_\ell, \quad \hat p_i = P/p_i, \quad \hat q_{\ell, j} = Q_\ell / q_j
$$
for $0 \leq i < k$ and $0 \leq j \leq \ell \leq L$. Pre-compute the constants $[\hat p_i]_{q_j}$, $[\hat p_i^{-1}]_{p_i}$, and $[P^{-1}]_{q_j}$ to run the procedures $\mathsf{Convert}_{B \rightarrow C_\ell}$ and $\mathsf{ModDown}_{D_\ell \rightarrow C_\ell}$. Also pre-compute the constants $[\hat q_{\ell, j}]_{p_i}$ and $[\hat q_{\ell, j}^{-1}]_{q_j}$ to run the procedures $\mathsf{Convert}_{C_\ell \rightarrow B}$ and $\mathsf{ModUp}_{C_\ell \rightarrow D_\ell}$.

**Key-switching key:** Given two secrets $s_1, s_2 \in R$, sample uniform elements $(a'^{(0)}, \dots, a'^{(k+L)}) \leftarrow U(R_{p_0} \times \cdots \times R_{q_L})$ and an error $e' \leftarrow \chi_\text{err}$. Set the key-switching key $\mathsf{ksk}_{s_1 \rightarrow s_2}$ as
$$
\underset{s_1 \rightarrow s_2}{\mathsf{ksk}} = \left( \underset{s_1 \rightarrow s_2}{\mathsf{ksk}}^{(i)} = (b'^{(0)}, a'^{(0)}) \right)_{0 \leq i \leq k+L} \in R_{p_0}^2 \times \cdots \times R_{q_L}^2
$$
where $b'^{(i)} = [-a'^{(i)}s_2 + e']_{p_i}$ for $0 \leq i < k$ and $b'^{(k+j)} = [-a'^{(k+j)}s_2 + Ps_1 + e']_{q_j}$ for $0 \leq j \leq L$.

**Key generation:** Sample $s \leftarrow \chi_\text{key}$ and set the secret key as $\mathsf{sk} = (1, s)$. Sample uniform elements $(a^{(0)}, \dots, a^{(L)}) \leftarrow U(R_{q_0} \times \dots \times R_{q_L})$, an error $e \leftarrow \chi_\text{err}$, and set the public key as
$$
\mathsf{pk} = \left( \mathsf{pk}^{(j)} = (b^{(j)}, a^{(j)}) \right)_{0 \leq j \leq L} \in R_{q_0}^2 \times \cdots \times R_{q_L}^2
$$
where $b^{(j)} = [-a^{(j)}s + e]_{q_j}$ for $0 \leq j \leq L$. Set the evaluation key as $\mathsf{evk} = \mathsf{ksk}_{s^2 \rightarrow s}$.

**Encryption:** Given a message $m \in R$, sample $v \leftarrow \chi_\text{enc}$ and $e_0, e_1 \leftarrow \chi_\text{err}$. Return a ciphertext
$$
\mathsf{ct} = \left( \mathsf{ct}^{(j)} = [ v \cdot \mathsf{pk}^{(j)} + (m + e_0, e_1)) ]_{q_j} \right)_{0 \leq j \leq L} \in R_{q_0}^2 \times \cdots \times R_{q_L}^2.
$$

**Decryption:** Given a ciphertext $\mathsf{ct} = (\mathsf{ct}^{(0)}, \dots, \mathsf{ct}^{(\ell)})$, return $[ \langle \mathsf{ct}^{(0)}, \mathsf{sk} \rangle ]_{q_0}$. The encrypted plaintext should satisfy $\Vert m \Vert_\infty < q_0/2$ in order to recover a correct value at the lowest level.

**Homomorphic addition:** Given two ciphertexts $\mathsf{ct}$ and $\mathsf{ct}'$ of the same level $\ell$, return a ciphertext $\mathsf{ct}_\text{add} = \mathsf{ct} + \mathsf{ct}'$ where the addition is component-wise.

**Homomorphic multiplication:** Perform the following algorithm.

> **Algorithm 3 (homomorphic multiplication).**
> **Input:** Two ciphertexts $\mathsf{ct} = \left( (c_0^{(j)}, c_1^{(j)}) \right)_{0 \leq j \leq \ell},  \mathsf{ct}' = \left( (c_0'^{(j)}, c_1'^{(j)}) \right)_{0 \leq j \leq \ell} \in R_{q_0}^2 \times \cdots \times R_{q_\ell}^2$ of level $\ell$.
> **Output:** A ciphertext $\mathsf{ct}_\text{mult} \in R_{q_0}^2 \times \cdots \times R_{q_\ell}^2$ of level $\ell$.

*(Compute $d_0$, $d_1$, $d_2$)*
For $j = 0, \dots, \ell$ do
	$d_0^{(j)} \leftarrow \left[ c_0^{(j)} c_0'^{(j)} \right]_{q_j}$, $d_1^{(j)} \leftarrow \left[ c_0^{(j)} c_1'^{(j)} + c_1^{(j)} c_0'^{(j)} \right]_{q_j}$, $d_2^{(j)} \leftarrow \left[c_1^{(j)} c_1'^{(j)} \right]_{q_j}$.
*(Raise modulus to $PQ_\ell$ to multiply by $\mathsf{evk}$)*
$\left( \tilde d_2^{(0)}, \dots, \tilde d_2^{(k-1)}, d_2^{(0)}, \dots, d_2^{(\ell)} \right) \leftarrow \underset{C_\ell \rightarrow D_\ell}{\mathsf{ModUp}} \left( d_2^{(0)}, \dots, d_2^{(\ell)} \right)$.
*(Compute $\tilde{\mathsf{ct}} = [\tilde d_2 \cdot \mathsf{evk}]_{PQ_\ell}$)*
For $i = 0, \dots, k-1$ do
	$\left( \tilde c_0^{(i)}, \tilde c_1^{(i)} \right) \leftarrow \left[ \tilde d_2^{(i)} \cdot \mathsf{evk}^{(i)} \right]_{p_i}$.
For $j = 0, \dots, \ell$ do
	$\left( \tilde c_0^{(k+j)}, \tilde c_1^{(k+j)} \right) \leftarrow \left[ d_2^{(j)} \cdot \mathsf{evk}^{(k+j)} \right]_{q_j}$.
*(Reduce modulus to $Q_\ell$ and obtain $\hat{\mathsf{ct}} \approx P^{-1} \cdot \tilde{\mathsf{ct}}$)*
$\left( \hat c_0^{(0)}, \dots, \hat c_0^{(\ell)} \right) \leftarrow \underset{D_\ell \rightarrow C_\ell}{\mathsf{ModDown}} \left( \tilde c_0^{(0)}, \dots, \tilde c_0^{(k+\ell)} \right)$.
$\left( \hat c_1^{(0)}, \dots, \hat c_1^{(\ell)} \right) \leftarrow \underset{D_\ell \rightarrow C_\ell}{\mathsf{ModDown}} \left( \tilde c_1^{(0)}, \dots, \tilde c_1^{(k+\ell)} \right)$.
*(Merge the $d_0 + d_1 s$ part)*
For $j = 0, \dots, \ell$ do
	$\mathsf{ct}_\text{mult}^{(j)} \leftarrow \left( \hat c_0^{(j)} + d_0^{(j)}, \hat c_1^{(j)} + d_1^{(j)} \right)$.
Return $\mathsf{ct}_\text{mult} \leftarrow \left( \mathsf{ct}_\text{mult}^{(0)}, \dots, \mathsf{ct}_\text{mult}^{(\ell)} \right)$.

**Rescaling:** Given a level-$\ell$ ciphertext $\mathsf{ct} = (\mathsf{ct}^{(0)}, \dots, \mathsf{ct}^{(\ell)})$, compute $\mathsf{ct}'^{(j)} = [q_\ell^{-1} (\mathsf{ct}^{(j)} - \mathsf{ct}^{(\ell)})]_{q_j}$ for $0 \leq j < \ell$, because the rounding function $\lfloor q_\ell^{-1} \mathsf{ct} \rceil$ is equal to $q_\ell^{-1}(\mathsf{ct} - [\mathsf{ct}]_{q_\ell})$. Return a level-$(\ell-1)$ ciphertext $\mathsf{ct}' = (\mathsf{ct}'^{(0)}, \dots, \mathsf{ct}'^{(\ell-1)}) \in R_{q_0} \times \cdots \times R_{q_{\ell-1}}$.

## Noise Estimation
---
In this part, we adopt the same notations, distributions, and heuristics to the [[Homomorphic Encryption for Arithmetic of Approximate Numbers#Noise Estimation|original scheme]]. Every procedure except the homomorphic multiplication has the same error bound, if the bit precision of basis approximation is large enough. Homomorphic multiplication causes larger error due to the basis conversion in modulus raising and reduction.

> **Lemma 1 (homomorphic multiplication error).** Let $([\mathsf{ct}]_{C_\ell}, \ell, \nu, B)$ and $([\mathsf{ct}']_{C_\ell}, \ell, \nu', B')$ be level-$\ell$ encryptions of messages $m, m' \in R$, respectively. For $[\mathsf{ct}_\text{mult}]_{C_\ell} \leftarrow \mathsf{Multiply}([\mathsf{ct}]_{C_\ell}, [\mathsf{ct}']_{C_\ell}; \mathsf{evk})$, $([\mathsf{ct}_\text{mult}]_{C_\ell}, \ell, \nu_1 \nu_2, \nu_1 B_2 + \nu_2 B_1 + B_1 B_2 + B_\text{mult}(\ell))$ is a valid encryption of $m_1 m_2$, where $B_\text{mult}(\ell) = \sqrt{(\ell+1)/2} \cdot P^{-1} Q_\ell B_\text{ks} + \sqrt{k} \cdot B_\text{rs}$.

*Proof.* The output of the modulus raising is the RNS representation $[\tilde d_2]_{D_\ell}$ of
$$
\tilde d_2 = \sum_{j = 0}^\ell [d_2^{(j)} \hat q_{\ell, j}^{-1}]_{q_{j}} \cdot \hat q_{\ell, j} \in R_{PQ_\ell}.
$$
It heuristically behaves like the sum of $\ell+1$ independent random variables over $U(R_{Q_\ell})$, so its variance is $(\ell+1) Q_\ell^2 N / 24$. The ciphertext $\tilde{\mathsf{ct}} = [\tilde d_2 \cdot \mathsf{evk}]_{PQ_\ell}$ has an error $\tilde d_2 e'$ which is bounded by
$$
\Vert \sigma(\tilde d_2 e') \Vert_\infty \leq 16 \sqrt{\frac{(\ell+1) Q_\ell^2 N}{24}} \sqrt{\sigma^2 N} = \sqrt{\frac{\ell+1}{2}} \cdot Q_\ell B_\text{ks}.
$$
Likewise, after the modulus reduction, the errors $P \hat c_0 - \tilde c_0$ and $P \hat c_1 - \tilde c_1$ behave like the sum of $k$ independent random variables over $U(R_P)$. Both have variance $kP^2N/12$, so the following bound holds:
$$
\begin{align}
\Vert \sigma(\langle P \cdot \hat{\mathsf{ct}} - \tilde{\mathsf{ct}}, \mathsf{sk} \rangle) \Vert_\infty
& \leq \Vert \sigma( P \hat c_0 - \tilde c_0 ) \Vert_\infty + \Vert \sigma( (P \hat c_1 - \tilde c_1)s ) \Vert_\infty \\
& \leq 6 \sqrt{\frac{kP^2N}{12}} + 16 \sqrt{\frac{hkP^2N}{12}} = \sqrt{k} \cdot PB_\text{rs}.
\end{align}
$$
Dividing both error bounds by $P$, we obtain the desired result. $\blacksquare$ 