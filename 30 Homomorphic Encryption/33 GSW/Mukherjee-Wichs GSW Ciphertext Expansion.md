---
title: Mukherjee-Wichs GSW Ciphertext Expansion
date: 2026-11-30
tags:
  - "#GSW"
  - "#MKHE"
status: reviewed
source: https://eprint.iacr.org/2015/345
---
**Summary.** This note explains Mukherjee-Wichs multi-key GSW ciphertext expansion. It begins with a gadget-based linear-combination operation which produces pseudo-encryptions. The masking scheme encrypts the entries of the randomness matrix so that an extension term can cancel the cross-key contribution while preserving the message phase. Theextension terms are assembled into a block ciphertext decryptable under the concatenated secret key, with the error bounded mainly from the pseudo-encryption noise.

**Questions.** Now I understand that the structure of expanded ciphertext in two papers [[Multi-Key Homomorphic Encryption from TFHE]], [[Efficient Multi-Key Homomorphic Encryption with Packed Ciphertexts]] is similar to this paper. The uni-encryption algorithms, however, has totally different structure up to my comprehension. *I want to ask Prof. Song:* is there an inspiration in Mukherjee-Wichs extension leading to the uni-encryption in multi-key TFHE?

## GSW Encryption Scheme
---
For GSW encryption scheme, borrow some notations in [[High-Level Intuition for Gentry-Sahai-Waters Encryption Scheme]]. Given a gadget matrix $\mathbf G = \mathbf I_n \otimes \mathbf g \in \mathbb Z_q^{N \times n}$, a matrix $\mathbf A \in \mathbb Z_q^{N \times n}$ of $N$ LWE samples under secret $\mathbf t \in \mathbb Z_q^n$, and randomness $\mathbf R \in \{0, 1\}^{N \times N}$, a GSW ciphertext $\mathbf C \in \mathbb Z_q^{N \times n}$ is written as $\mathbf C = \mathbf A + \mu \mathbf G$ for symmetric-key setting or as $\mathbf C = \mathbf{RA} + \mu \mathbf G$ for public-key setting.
Given a gadget decomposition $\mathbf G^{-1}(\cdot)$, homomorphic addition and multiplication of ciphertexts $\mathbf C_1, \mathbf C_2$ are defined as $\mathbf C^+ = \mathbf C_1 + \mathbf C_2$ and $\mathbf C^\times = \mathbf G^{-1}(\mathbf C_1) \cdot \mathbf C_2$, respectively.

## Pseudo-Encryption
---
A pseudo-encryption is kind of homomorphic evaluation of linear combination. Given a plaintext vector $\mathbf v \in \mathbb Z_q^N$ and a (secret) matrix $\mathbf M \in \{0, 1\}^{N \times N}$, the goal is to construct a pseudo-ciphertext $\mathbf X$ having a property $\mathbf{Xt} \approx \mathbf{Mv}$. Note that $\mathbf X$ cannot be correctly decrypted since $\mathbf{Mv}$ is far from the format $\mu \mathbf G$. A concrete construction is described as follows.

$\mathsf{LinComb}(\mathbf U, \mathbf v)$. Suppose that the secret matrix $\mathbf M$ is given in the format $\mathbf U = \{\mathbf U_{i, j}\}_{1 \leq i, j \leq N}$ where $\mathbf U_{i, j}$ is an encryption of the $(i, j)$-th entry $m_{i, j}$ under secret $\mathbf t$.
1. For each $1 \leq i, j \leq N$ define a matrix $\mathbf V_{i, j} \in \mathbb Z_q^{N \times n}$ whose $(i, 1)$-th entry is $v_j$ and others are $0$.
2. Output $\mathbf X = \sum_{1 \leq i, j \leq N} \mathbf G^{-1}(\mathbf V_{i, j}) \cdot \mathbf U_{i, j}$.

**Correctness and noise estimation.** Write $\mathbf U_{i, j} \mathbf t = m_{i, j} \mathbf{Gt} + \mathbf e_{i, j}$. Then
$$
\mathbf{Xt} 
= \sum_{1 \leq i, j \leq N} \mathbf G^{-1}(\mathbf V_{i, j}) \cdot (m_{i, j} \mathbf{Gt} + \mathbf e_{i, j})
= \left( \sum_{1 \leq i, j \leq N} m_{i, j} \mathbf V_{i, j} \right) \cdot \mathbf t + \sum_{1 \leq i, j \leq N} \mathbf G^{-1}(\mathbf V_{i, j}) \cdot \mathbf e_{i, j}.
$$
We decompose $\mathbf v$ into matrices $\mathbf V_{i, j}$ in accordance with the given structure so that
$$
\sum_{1 \leq i, j \leq N} m_{i, j} \mathbf V_{i, j}
= \sum_{j = 1}^N \left( m_{1, j} \begin{bmatrix} v_j & \cdots \\ \vdots & \end{bmatrix} \right) + \cdots + \sum_{j = 1}^N \left( m_{N, j} \begin{bmatrix} \vdots \\ v_j & \cdots \end{bmatrix} \right)
= \begin{bmatrix} \mathbf{Mv} & \cdots \end{bmatrix}.
$$
(dotted parts are filled with $0$.) Because the first entry of $\mathbf t$ is $1$, only the first column $\mathbf{Mv}$ remains after right-multiplying by $\mathbf t$. For the error, if $\Vert \mathbf e_{i, j} \Vert_\infty \leq \beta$, then
$$
\left\Vert \sum_{1 \leq i, j \leq N} \mathbf G^{-1}(\mathbf V_{i, j}) \cdot \mathbf e_{i, j} \right\Vert_\infty
\leq N^2 \cdot \max_{1 \leq i, j \leq N}\left\Vert \mathbf G^{-1}(\mathbf V_{i, j}) \cdot \mathbf e_{i, j} \right\Vert_\infty
\leq N^3 \beta.
$$

## Masking Scheme
---
A masking scheme allows us to output a GSW encryption $\mathbf C$ of a bit $\mu$ with a public key $\mathbf A$ and an auxiliary value $\mathbf U$ such that
- the pair $(\mathbf C, \mathbf U)$ computationally hide $\mu$ (just like $\mathbf C$ alone) and
- later, given another public key $\mathbf A'$, we can compute a matrix $\mathbf X$ such that $\mathbf{Xt} + \mathbf{Ct}' \approx \mu \mathbf{Gt}'$.

The masking scheme consists of two steps. Uni-encryption generates the pair $(\mathbf C, \mathbf U)$ from a bit $\mu$ and a public key $\mathbf A$, and then extension generates a matrix $\mathbf X$ having desired property.
$$
\mu 
\quad \xrightarrow{\mathsf{UniEnc}(\mu, \mathbf A)} \quad (\mathbf C, \mathbf U)
\quad \xrightarrow{\mathsf{Extend}(\mathbf U, \mathbf A, \mathbf A')} \quad \mathbf X
$$
We now show how to implement such masking scheme.

$\mathsf{UniEnc}(\mu, \mathbf A)$. Set $\mathbf C = \mathbf{RA} + \mu \mathbf G$ where $\mathbf R \in \{0, 1\}^{N \times N}$ is randomness. Encrypt each element of $\mathbf R$ to get $N^2$ ciphertexts: $\mathbf U_{i, j} \leftarrow \mathsf{Encrypt}(r_{i, j}, \mathbf A)$. Set $\mathbf U = \{\mathbf U_{i, j}\}_{1 \leq i, j \leq N}$.

$\mathsf{Extend}(\mathbf U, \mathbf A, \mathbf A')$. Denote by $\mathbf a_1$, $\mathbf a_1'$ the first columns of public keys $\mathbf A$, $\mathbf A'$, respectively. Set the pseudo-encryption $\mathbf X \leftarrow \mathsf{LinComb}(\mathbf U, \mathbf a_1' - \mathbf a_1)$.

**Common reference string model.** Before proving correctness, we point out that all public keys are made from the *common* randomness. In other words, the two public keys $\mathbf A = [\mathbf a_1 | \mathbf A_{2:n}]$ and $\mathbf A' = [\mathbf a_1'|\mathbf A_{2:n}']$ have the same randomness $\mathbf A_{2:n} = \mathbf A_{2:n}'$. The difference of first columns comes only from the difference of secrets; $\mathbf a_1 \approx -\mathbf A_{2:n} \mathbf t_{2:n}$ and $\mathbf a_1' \approx -\mathbf A_{2:n} \mathbf t_{2:n}'$.

**Correctness and noise estimation.** Write $\mathbf{Xt} = \mathbf R(\mathbf a_1' - \mathbf a_1) + \mathbf e^\text{psd}$ for a pseudo-encryption error such that $\Vert \mathbf e^\text{psd} \Vert_\infty \leq N^3 \beta$. For the part $\mathbf{Ct}'$, it is equal to
$$
\mathbf{Ct}' 
= (\mathbf{RA} + \mu \mathbf G) \mathbf t'
= \mathbf R \cdot \left( (\mathbf A - \mathbf A') \mathbf t' + \mathbf e' \right) + \mu \mathbf{Gt}'
= \mathbf R (\mathbf a_1 - \mathbf a_1') + \mu \mathbf{Gt}' + \mathbf{Re}'.
$$
The last equality comes from the fact that the second to last columns of $\mathbf A - \mathbf A'$ are $0$ and $\mathbf t'$ has its first entry $1$. Adding the two equality, we obtain $\mathbf{Xt} + \mathbf{Ct}' = \mu \mathbf{Gt}' + (\mathbf e^\text{psd} + \mathbf{Re}')$ with the error bound $\Vert \mathbf e^\text{psd} \Vert_\infty + \Vert \mathbf{Re}' \Vert_\infty \leq (N^3 + N)\beta$ when $\Vert \mathbf e' \Vert_\infty \leq \beta$.

## Expanded Ciphertext
---
Given a ciphertext $\mathbf C_i$ of message $\mu$ under the $i$-th party's secret $\mathbf t_i$, it can be expanded into $\overline{\mathbf C}$ which is a ciphertext of the same message under concatenated secret $\overline{\mathbf t}$. Assuming that there are $k$ parties, we first define expanded gadget $\overline{\mathbf G} = \mathbf I_k \otimes \mathbf G \in \mathbb Z_q^{Nk \times nk}$. The goal is to construct a matrix $\overline{\mathbf C} \in \mathbb Z_q^{Nk \times nk}$ satisfying $\overline{\mathbf{Ct}} \approx \mu \overline{\mathbf{Gt}}$ for concatenated secret $\overline{\mathbf t}^\top = [\mathbf t_1^\top ~ \cdots ~ \mathbf t_k^\top] \in \mathbb Z_q^{nk}$.

We know that $\overline{\mathbf{Gt}}$ is concatenation of $\mathbf{Gt}_j$, so the result of the masking scheme may be useful. In detail, let $(\mathbf C_i, \mathbf U_i) \leftarrow \mathsf{UniEnc}(\mu, \mathbf A_i)$ and $\mathbf X_{i, j} \leftarrow \mathsf{Extend}(\mathbf U_i, \mathbf A_i, \mathbf A_j)$. Then the expanded ciphertext 
$$
\overline{\mathbf C} = \begin{bmatrix}
\mathbf C_i & \cdots & 0 & \mathbf X_{i, 1} & 0 & \cdots & 0 \\
\vdots & \ddots & \vdots & \vdots & \vdots & \ddots & \vdots \\
0 & \cdots & \mathbf C_i & \mathbf X_{i, i-1} & 0 & \cdots & 0 \\
0 & \cdots &  0 & \mathbf C_i & 0 & \cdots & 0 \\
0 & \cdots & 0 & \mathbf X_{i, i+1} & \mathbf C_i & \cdots & 0 \\
\vdots & \ddots & \vdots & \vdots & \vdots & \ddots & \vdots \\
0 & \cdots & 0 & \mathbf X_{i, k} & 0 & \cdots & \mathbf C_i
\end{bmatrix}
$$
has the desired property
$$
\overline{\mathbf{Ct}}
= \begin{bmatrix} \mathbf X_{i, 1} \mathbf t_i + \mathbf C_i \mathbf t_1 \\ \vdots \\ \mathbf C_i \mathbf t_i \\ \vdots \\ \mathbf X_{i, k} \mathbf t_i + \mathbf C_i \mathbf t_k \end{bmatrix}
= \begin{bmatrix} \mathbf{Gt}_1 + \mathbf e_{i, 1}^\text{msk} \\ \vdots \\ \mathbf{Gt}_i + \mathbf e_i \\ \vdots \\ \mathbf{Gt}_k + \mathbf e_{i, k}^\text{msk} \end{bmatrix}
= \overline{\mathbf{Gt}} + \overline{\mathbf e}
$$
for the stacked error $\Vert \overline{\mathbf e} \Vert_\infty \leq (N^3 + N)\beta$, which follows the bound of masking error.