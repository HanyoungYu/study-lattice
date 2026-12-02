---
title: Fast Fully Homomorphic Encryption over the Torus
date: 2026-11-10
tags:
  - "#LWE"
  - "#RLWE"
  - "#GSW"
  - "#TFHE"
status: reviewed
source: https://eprint.iacr.org/2018/421
---
**Summary.** This note describes how the TFHE encryption scheme works. It redefines the (R)LWE and (R)GSW based cryptosystems over the torus and explains how homomorphic multiplication can be implemented through external and internal products. They are utilized with some other techniques like key switching for bootstrapping of TFHE ciphertexts.

**Questions.** 
- I want to deal with homomorphic evaluation of look-up table (LUT), deterministic weighted finite automata (DWFA), and bit sequence representation (BSR) encryption. They all are explained in Chapter 5 in the original paper.
- ~~The original paper defines the gadget vector and matrix over the torus. However, in the construction of GSW encryption, the multiplication $\mu \mathbf G_k$ is not well-defined since the message and the gadget matrix both are defied over the torus.~~ Actually not. Don't be confused: TLWE messages live in the torus but TGSW messages live in the integer ring.

## Torus Variant of (R)LWE
---
Instead of working over $\mathbb Z_q = \mathbb Z / q \mathbb Z$ or $R_q = \mathbb Z_q[X] / (X^{N}+1)$, we use a scale-invariant version: over the torus $\mathbb T = \mathbb R / \mathbb Z$ or the torus ring $T = \mathbb T[X] / (X^N + 1)$. Moreover, we define a *phase* as a Lipschitz morphism from a $\mathbb Z$(resp. $R$)-module to $\mathbb T$(resp. $T$). This is a generalized decryption circuit. We can define the search and decision TLWE problems as follows, using phases $\varphi_{\mathbf s}(b, \mathbf a) = b + \langle \mathbf a, \mathbf s \rangle \in \mathbb T$ and error distribution $D$. TRLWE problems can be defined in the same manner.
- Search TLWE: given arbitrarily many samples from the distribution $U(\ker \varphi_{\mathbf s}) + D$, find the secret $\mathbf s \in \mathbb Z^n$.
- Decision TLWE: for a fixed secret $\mathbf s \in \mathbb T^n$, distinguish the distribution $U(\ker \varphi_{\mathbf s}) + D$ from the uniform distribution $U(\mathbb T^{n+1})$.

## T(R)GSW and External/Internal Product
---
**Gadget decomposition.** For a gadget vector $\mathbf g \in \mathbb T^d$, the gadget matrix $\mathbf G_k$ is defined by
$$
\mathbf G_k = \mathbf I_k \otimes \mathbf g = 
\begin{bmatrix} 
\mathbf g & 0 & \cdots & 0 \\
0 & \mathbf g & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & \mathbf g
\end{bmatrix}
\in \mathbb T^{dk \times k}.
$$
For any $\mathbf u \in \mathbb T^k$, its *gadget decomposition* is a vector $\mathbf v = \mathbf G_k^{-1}(\mathbf u) \in \mathbb Z^{dk}$ which minimizes $\Vert \mathbf G_k^\top \mathbf v - \mathbf u \Vert_\infty$, i.e. $\mathbf v = (\mathbf g^{-1}(u_1), \cdots, \mathbf g^{-1}(u_k))$. In the ring setting, gadget matrix and decomposition are defined over $T^{dk \times k}$ and $R^{dk}$, respectively.

In this section, only TGSW setting would be described. For TRGSW, it is enough to replace $\mathbb T$, $\mathbb Z$ with $T$, $R$ respectively and to set the LWE dimension as $n = 1$.

**TGSW ciphertext.** TGSW is a torus variant of [[High-Level Intuition for Gentry-Sahai-Waters Encryption Scheme|GSW encryption scheme]]. A TGSW ciphertext is defined as $\mathbf C = \mathbf Z + \mu \mathbf G_{n+1} \in \mathbb T^{d(n+1) \times (n+1)}$ with the matrix $\mathbf Z = [~ \mathbf b ~ | ~ \mathbf A ~]$ of $d(n+1)$ TLWE samples with a secret $\mathbf s \in \mathbb Z^n$ and the message $\mu \in \mathbb Z$. It has a defining property
$$
\mathbf C \begin{bmatrix} 1 \\ \mathbf s \end{bmatrix}
= \begin{bmatrix} \mathbf b & \mathbf A\end{bmatrix} \begin{bmatrix} 1 \\ \mathbf s \end{bmatrix} + \mu (\mathbf I_k \otimes \mathbf g)\left( \begin{bmatrix} 1 \\ \mathbf s \end{bmatrix} \otimes 1 \right)
= \mathbf e + \mu \left( \begin{bmatrix} 1 \\ \mathbf s \end{bmatrix} \otimes \mathbf g \right) \in \mathbb T^{d(n+1)}
$$
where the vector $\mathbf e = \mathbf b + \mathbf{As}$ is the TLWE error. Note that the $i$-th row of $\mathbf C$ is a TLWE encryption of the $i$-th component of $\mu(1, \mathbf s) \otimes \mathbf g$.

**External product.** Given a TGSW ciphertext $\mathbf C_1 \in \mathbb T^{d(n+1) \times (n+1)}$ of a message $\mu_1 \in \mathbb Z$ and a TLWE ciphertext $\mathbf c_2 \in \mathbb T^{n+1}$ of a message $\mu_2 \in \mathbb T$, we define the *external product* $\boxdot$ between the two ciphertexts as $\mathbf C_1 \boxdot \mathbf c_2 = \mathbf C_1^\top \mathbf G_{n+1}^{-1}(\mathbf c_2) \in \mathbb T^{n+1}$. This is a valid TLWE encryption of $\mu_1 \mu_2$ because
$$
(\mathbf C_1 \boxdot \mathbf c_2)^\top \begin{bmatrix} 1 \\ \mathbf s \end{bmatrix}
= \mathbf G_{n+1}^{-1}(\mathbf c_2)^\top \mathbf C_1 \begin{bmatrix} 1 \\ \mathbf s \end{bmatrix}
\approx \mu_1 \mathbf G_{n+1}^{-1}(\mathbf c_2)^\top \left( \begin{bmatrix} 1 \\ \mathbf s \end{bmatrix} \otimes \mathbf g \right)
\approx \mu_1 \mathbf c_2 \begin{bmatrix} 1 \\ \mathbf s \end{bmatrix}
\approx \mu_1 \mu_2 \in \mathbb T.
$$

**Internal product.** Given two TGSW ciphertexts $\mathbf C_1, \mathbf C_2 \in \mathbb T^{d(n+1) \times (n+1)}$ of messages $\mu_1, \mu_2 \in \mathbb Z$, we define the *internal product* $\boxtimes$ between the two ciphertexts as row-wise external products:
$$
\mathbf C_1 \boxtimes \mathbf C_2
= \begin{bmatrix} (\mathbf C_1 \boxdot \mathbf c_{2, 1})^\top \\ \vdots \\ (\mathbf C_1 \boxdot \mathbf c_{2, d(n+1)})^\top \end{bmatrix}
= \begin{bmatrix} \mathbf G_{n+1}^{-1}(\mathbf c_{2, 1})^\top \\ \vdots \\ \mathbf G_{n+1}^{-1}(\mathbf c_{2, d(n+1)})^\top\end{bmatrix} \mathbf C_1 \in \mathbb T^{d(n+1) \times (n+1)}
\quad \mbox{for} \quad \mathbf C_2 = \begin{bmatrix} \mathbf c_{2, 1}^\top \\ \vdots \\ \mathbf c_{2, d(n+1)}^\top \end{bmatrix}.
$$
This is a valid TGSW encryption of $\mu_1 \mu_2$ due to the properties of external product and TGSW ciphertext.

$\mathsf{LWE.CMux}(\mathbf c_0, \mathbf c_1, \mathbf D)$: Given two TLWE ciphertexts $\mathbf c_0, \mathbf c_1 \in \mathbb T^{n+1}$ and a TGSW ciphertext $\mathbf D \in \mathbb T^{d(n+1) \times (n+1)}$ which encrypts a bit $\mu \in \{0, 1\}$, it returns a TLWE ciphertext $\mathbf c_0 + \mathbf D \boxdot (\mathbf c_1 - \mathbf c_0)$ which encrypts the same message as $\mathbf c_\mu$. We also define $\mathsf{RLWE.CMux}(\cdot)$ as a ring variant.

## Setup and Notation
---
The prefix 'T' will be omitted from here. We use both of LWE and RLWE to construct the TFHE scheme. We first give a compilation of notations for (R)LWE parameters to prevent confusion.

$\mathsf{LWE.Setup}(1^\lambda)$: It takes as input the security parameter $\lambda$.
1. Set the LWE dimension $n$.
2. Set the key distribution $\chi$ over $\mathbb Z$ and choose the error parameter $\alpha$.
3. Set the decomposition base $B' \geq 2$ and degree $d'$ for gadget vector $\mathbf g' = (B'^{-1}, \dots, B'^{-d'})$.
Return the public parameter $pp^\mathsf{LWE} = (n, \chi, \alpha, B', d')$.

$\mathsf{RLWE.Setup}(1^\lambda)$: It takes as input the security parameter $\lambda$.
1. Set the RLWE dimension $N$ which is a power of two.
2. Set the key distribution $\psi$ over $R$ and choose the error parameter $\beta$.
3. Set the decomposition base $B \geq 2$ and degree $d$ for gadget vector $\mathbf g = (B^{-1}, \dots, B^{-d})$.
Return the public parameter $pp^\mathsf{RLWE} = (n, \psi, \beta, B, d)$.

We denote the LWE secret as $\mathbf s \in \mathbb Z^n$ and the RLWE secret as $z \in R$ to distinguish. We make a assumption that the key distributions $\chi$ and $\psi$ are binary.

## Basic Schemes
---
**Blind rotation.** Given an RLWE encryption $\mathsf{ct} \in T^2$ of a message $m \in T$ under a secret $z \in R$, we homomorphically evaluate the multiplication $X^{\tilde b + \langle \tilde{\mathbf a}, \mathbf s \rangle} \cdot m$ with known integers $(\tilde b, \tilde{\mathbf a}) \in \mathbb Z_{2N}^{n+1}$ and a secret binary vector $\mathbf s \in \{0, 1\}^n$, where the exponent is alike to the LWE phase. To implement,
1. prepare a bootstrapping key $\mathsf{bk} \leftarrow \mathsf{RGSW.BkGen}(\mathbf s, z)$, whose $j$-th entry $\mathbf D_j \in T^{2d \times 2}$ is an RGSW encryption of the $j$-th entry $s_j \in \{0, 1\}$ of $\mathsf s$ under the secret $z$, and
2. run Algorithm 1 to obtain an RLWE encryption $\mathsf{ct}' \leftarrow \mathsf{RLWE.BlindRot}(\mathsf{ct}, (\tilde b, \tilde{\mathbf a}); \mathsf{bk})$.

> **Algorithm 1.** $\mathsf{RLWE.BlindRot}(\mathsf{ct}, (\tilde b, \tilde{\mathbf a}); \mathsf{bk})$.
> **Input:** An RLWE ciphertext $\mathsf{ct} \in T^2$, integers $(\tilde b, \tilde{\mathbf a}) \in \mathbb Z_{2N}^{n+1}$, and RGSW ciphertexts $\mathsf{bk} = \{ \mathbf D_j \}_{1 \leq j \leq n} \in (T^{2d \times 2})^n$ of messages in $\{0, 1\}$ under the same secret as $\mathsf{ct}$.
> **Output:** An RLWE ciphertext $\mathsf{ct}' \in T^2$ under the same secret as $\mathsf{ct}$.

$\mathsf{ct}' \leftarrow X^{-\tilde b} \cdot \mathsf{ct}$
For $j = 1, \dots, n$ do
	$\mathsf{ct}' \leftarrow \mathsf{RLWE.CMux}(\mathsf{ct}', X^{\tilde a} \cdot \mathsf{ct}', \mathbf D_j)$
Return $\mathsf{ct}'$

**Sample extraction.** Given an RLWE encryption $\mathsf{ct} = (b, a) \in T^2$ of a message $m \in T$ under a secret $z \in R$, we can extract its constant term $m_0 \in \mathbb T$. The $\mathsf{RLWE.Extract}(\mathsf{ct})$ procedure returns $\mathsf{ct}' = (b_0, \mathbf a) \in \mathbb T^{N+1}$ where $b_0$ is the constant term of $b$ and $\mathbf a = (a_0, \dots, a_{N-1})$ is the coefficient vector of $a$. It is an LWE encryption of $m_0$ under the secret $\mathbf z^* = (z_0, -z_{N-1}, \dots, -z_1) \in \mathbb Z^N$, since
$$
\varphi_s(\mathsf{ct}) 
= \sum_{i=0}^{N-1} b_i X^i + \sum_{i = 0}^{N-1} \sum_{j = 0}^{N-1} a_i z_j X^{i+j} 
= \underbrace{b_0 + a_0 z_0 - a_1 z_{N-1} - \cdots - a_{N-1} z_1}_{\text{constant term}} + \cdots \mod X^N+1.
$$

**Key switching.** We first construct a key-switching key $\mathsf{ksk} \leftarrow \mathsf{LWE.KskGen}(\mathbf t, \mathbf s)$. Then we can transform an LWE ciphertext $\mathsf{ct} \in \mathbb T^{N+1}$ under the secret $\mathbf t \in \mathbb Z^N$ into another LWE encryption $\mathsf{ct}' \leftarrow \mathsf{LWE.KeySwitch}(\mathsf{ct}; \mathsf{ksk})$ of the same message under the secret $\mathbf s \in \mathbb Z^n$.

$\mathsf{LWE.KskGen}(\mathbf t, \mathbf s)$: Given LWE secrets $\mathbf t \in \mathbb Z^N$ and $\mathbf s \in \mathbb Z^n$, it returns the key-switching key $\mathsf{ksk} = \{ \mathbf K_j \}_{1 \leq j \leq N} \in (\mathbb T^{d' \times (n+1)})^N$ from $\mathbf t$ to $\mathbf s$. For each $1 \leq j \leq N$, the $j$-th entry is generated by
1. sampling $\mathbf A_j \leftarrow U(\mathbb T^{d' \times n})$ and $\mathbf e_j \leftarrow D_\alpha^{d'}$, and 
2. returning $\mathbf K_j = [~ \mathbf b_j ~|~ \mathbf A_j ~]$ where $\mathbf b_j = - \mathbf A_j \mathbf s + \mathbf e_j + t_j \mathbf g' \in \mathbb T^{d'}$.

$\mathsf{LWE.KeySwitch}(\mathsf{ct}; \mathsf{ksk})$: Given an LWE ciphertext $\mathsf{ct} = (b, \mathbf a) \in \mathbb T^{N+1}$ and a key-switching key $\mathsf{ksk} = \{ \mathbf K_j \}_{1 \leq j \leq N} \in (\mathbb T^{d' \times (n+1)})^N$, return the ciphertext $\mathsf{ct}' = (b, 0) + \sum_{j=1}^N \mathbf g'^{-1}(a_j)^\top \mathbf K_j \in \mathbb T^{n+1}$.

Each entry of the key-switching key has the property $\mathbf K_j (1, \mathbf s)^\top \approx t_j \mathbf g'$. So the phase of the new ciphertext is $\varphi_{\mathbf s}(\mathsf{ct}') \approx b + \sum_{j=1}^N \langle \mathbf g'^{-1}(a_j), t_j \mathbf g' \rangle \approx \varphi_{\mathbf t}(\mathsf{ct})$, approximated to the previous phase.

## Gate Evaluation
---
We encode a bit $m \in \{0, 1\}$ into the message space $\{0, 1/4\}$ with a scaling factor $1/4$. We desire that the noise amplitude is at most $1/16$. That is, the output ciphertext of $\mathsf{TFHE.Enc}(m; \mathbf s)$ is an LWE encryption $\mathsf{ct} = (b, \mathbf a) \in \mathbb T^{n+1}$ such that $\Vert \varphi_{\mathbf s}(\mathsf{ct}) - m/4 \Vert_\infty < 1/16$.

Given two encryptions $\mathsf{ct}_1, \mathsf{ct}_2 \in \mathbb T^{n+1}$ of bits $m_1, m_2 \in \{0, 1\}$, a new ciphertext $\mathsf{ct}' = (5/8, 0, \dots, 0) - \mathsf{ct}_1 - \mathsf{ct}_2$ satisfies $\Vert \varphi_{\mathbf s}(\mathsf{ct}') - m'/2 \Vert_\infty < 1/4$ for $m' = m_1 \barwedge m_2$. This is a homomorphic evaluation of the NAND gate, but the scaling factor $1/2$ is different and it has a larger error. Check it:
- if both bits are $0$, the phase of $\mathsf{ct}'$ is in the range $(1/2, 4/3)$, which is closer to $1/2$;
- if one bit is $1$ and the other is $0$, the phase is in the range $(1/4, 1/2)$ closer to $1/2$; and
- if both bits are $1$, the phase is in the range $(0, 1/4)$ closer to $0$.

We can implement other basic gates as follows.
- NOT: $(1/4, 0, \dots, 0) - \mathsf{ct}_1$ (scaling factor $1/4$, no noise amplification).
- AND: $(-1/8, 0, \dots, 0) + \mathsf{ct}_1 + \mathsf{ct}_2$.
- OR: $(1/8, 0, \dots, 0) + \mathsf{ct}_1 + \mathsf{ct}_2$.
- XOR: $2(\mathsf{ct}_1 + \mathsf{ct}_2)$.

## Gate Bootstrapping
---
Bootstrapping is necessary to normalize scaling factor and error size of homomorphically gate-evaluated ciphertext. We first prepare and publish a bootstrapping key $\mathsf{bk} \leftarrow \mathsf{RGSW.BkGen}(\mathbf s, z)$ and a key-switching key $\mathsf{ksk} \leftarrow \mathsf{LWE.KskGen}(\mathbf z^*, \mathbf s)$, under the *circular security assumption*.

**Testing polynomial.** We define a testing polynomial in $R$ as
$$
h(X) = X^{N/2} \cdot \sum_{j = 0}^{N-1} X^j = - 1 - X - \cdots - X^{N/2-1} + X^{N/2} + \cdots + X^{N-1} \mod X^N + 1.
$$
It has a property to determine via its constant term whether an integer $k \in \mathbb Z_{2N}$ is in $[-N/2, N/2)$ or $[N/2, 3N/2)$. If $k \in [-N/2, N/2)$ then $X^k \cdot h(X)$ has $-1$ as the constant term, otherwise $+1$. We use it with [[#Basic Schemes|blind rotation and sample extraction]] to homomorphically round off the phase of the given ciphertext.

$\mathsf{TFHE.Bootstrap}(\mathsf{ct}; \mathsf{bk}, \mathsf{ksk})$: Given an LWE ciphertext $\mathsf{ct} = (b, \mathbf a) \in \mathbb T^{n+1}$, a bootstrapping key $\mathsf{bk} \in (T^{2d \times 2})^n$, and a key-switching key $\mathsf{ksk} \in (\mathbb T^{d' \times (n+1)})^N$, perform the following procedure.
1. Compute $\tilde b = \lfloor 2N \cdot b \rceil \in \mathbb Z_{2N}$ and $\tilde{\mathbf a} = \lfloor 2N \cdot \mathbf a \rceil \in \mathbb Z_{2N}^n$.
2. Initialize a trivial, noiseless RLWE ciphertext as $\mathsf{ct}' = ((1/8) \cdot h(X), 0) \in T^2$.
3. Compute $\mathsf{ct}' \leftarrow (1/8, 0) + \mathsf{RLWE.BlindRot}(\mathsf{ct}', (\tilde b, \tilde{\mathbf a}); \mathsf{bk})$. It is an encryption of $0$ if $\tilde b + \langle \tilde{\mathbf a}, \mathbf s \rangle$ is in the range $[-N/2, N/2)$, i.e. $\varphi_{\mathbf s}(\mathsf{ct}) \in [-1/4, 1/4)$ except some marginal error. Otherwise, if $\varphi_{\mathbf s}(\mathsf{ct}) \in [1/4, 3/4)$, then $\mathsf{ct}'$ is an encryption of $1/4$.
4. Compute $\mathsf{ct}^* \leftarrow \mathsf{RLWE.Extract}(\mathsf{ct}')$. This step converts an RLWE ciphertext of $m/4$ into an LWE ciphertext of the same message by extracting the constant term.
5. Compute and return $\mathsf{ct}'' \leftarrow \mathsf{LWE.KeySwitch}(\mathsf{ct}^*; \mathsf{ksk})$. The new ciphertext is decryptable by $\mathbf s$.