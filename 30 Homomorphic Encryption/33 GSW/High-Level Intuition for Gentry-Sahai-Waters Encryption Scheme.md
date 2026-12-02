---
title: High-Level Intuition for Gentry-Sahai-Waters Encryption Scheme
date: 2026-11-30
tags:
  - LWE
  - GSW
status: reviewed
source: https://shaih.github.io/pubs/he-chapter.pdf
---
**Summary.** This note review the principle of Gentry-Sahai-Waters (GSW) encryption scheme at high level. It is first inspired by the homomorphic property of eigenvalues for fixed a eigenvector. But the property itself is not secure, so we introduce a small error. Then the ciphertext matrix is seem to be a stack of LWE samples. To keep the LWE error small after matrix multiplication, the flattening gadget is introduced and the eigenvalue equation is rewritten with the decomposed ciphertext matrix.

## Eigenvectors and Eigenvalues
---
The high-level intuition for GSW encryption scheme comes from the concepts of *eigenvectors* and *eigenvalues* in linear algebra. Let $\mathbb F$ be a field and let $\mathbf C \in \mathbb F^{n \times n}$ be a square matrix. Recall that $\mathbf s \in \mathbb F^n$ is an eigenvector of $\mathbf C$ with corresponding eigenvalue $\mu \in \mathbb F$ if we have $\mathbf{Cs} = \mu \mathbf s$. It is easy to see that, if $\mathbf C_1, \mathbf C_2 \in \mathbb F^{n \times n}$ share the same eigenvector $\mathbf s$ with corresponding eigenvalues $\mu_1, \mu_2$, then
$$
(\mathbf C_1 \pm \mathbf C_2) \cdot \mathbf s = (\mu_1 + \mu_2) \cdot \mathbf s
\quad \text{and} \quad
(\mathbf C_1 \mathbf C_2) \cdot \mathbf s = (\mu_1\mu_2) \cdot \mathbf s.
$$
It is therefore tempting to construct a cryptosystem where $\mathbf s$ is the secret key and an encryption of a value $\mu$ is a matrix that has $\mathbf s$ as an eigenvector with $\mu$ the corresponding eigenvalue. Then we could use matrix addition and multiplication to implement homomorphic addition and multi-plication over $\mathbb F$. The problem, of course, is that this scheme is insecure: given a matrix, finding eigenvectors and eigenvalues is easy by solving roots of the characteristic polynomial.

## Learning with Error
---
Attempting to improve security, we may try adding some noise, making $\mathbf s$ an *approximate* rather than an exact eigenvector of the ciphertext matrices, and relying on the hardness of LWE to get security. Specifically, we would like to work over $\mathbb Z_q$ and maintain the invariant that a plaintext scalar $\mu$ is encrypted relative to a secret key $\mathbf s$ by a matrix $\mathbf C$ such that $\mathbf{Cs} = \mu \mathbf s + \mathbf e$ for a small noise vector $\mathbf e \in \mathbb Z_q^n$. We can construct $\mathbf C$ by adding $\mu \mathbf I_n$, the part deciding the eigenvalue, to the matrix of LWE samples $\mathbf Z \in \mathbb Z_q^{n \times n}$, which is indistinguishable from a uniformly random matrix. 

Adding some noise may help security, but does it hurt the homomorphic operations? At least for adding things still seem to work: if we have $\mathbf C_i \mathbf s = \mu_i \mathbf s + \mathbf e_i$ for $i = 1, 2$ then also
$$
(\mathbf C_1 + \mathbf C_2) \cdot \mathbf s = (\mu_1 + \mu_2) \cdot \mathbf s + (\mathbf e_1 + \mathbf e_2)
$$
so the noise vector is still small. For multiplication, however, we have
$$
\begin{split}
(\mathbf C_1 \mathbf C_2) \cdot \mathbf s 
& = \mathbf C_1 \cdot (\mu_2 \mathbf s + \mathbf e_2)
= (\mathbf C_1 \mathbf s) \cdot \mu_2 + \mathbf C_1 \mathbf e_2 \\
& = (\mu_1 \mathbf s + \mathbf e_1) \cdot \mu_2 + \mathbf C_1 \mathbf e_2
= (\mu_1 \mu_2) \cdot \mathbf s + (\mu_2 \mathbf e_1 + \mathbf C_1 \mathbf e_2).
\end{split}
$$
The noise vector $\mathbf e^* = \mu_2 \mathbf e_1 + \mathbf C_1 \mathbf e_2$ may not be small anymore. If the ciphertext matrix $\mathbf C_1$ has large entries, then so would the vector $\mathbf e^*$, no matter how small $\mathbf e_1$ is. Similarly, if the plaintext scalar $\mu_2$ is large then $\mu_2 \mathbf e_1$ will be large.

## Gadget Decomposition
---
To recover functionality, we want to ensure that both the plaintext scalars and ciphertext matrices are kept small. Keeping the plaintext small can be done by encrypting only 0’s and 1’s and using only NAND gates, which are implemented over $\mathbb Z_q$ as $\mathrm{NAND}(x, y) = 1 - xy$.

To ensure that the ciphertext matrices have small entries we use the *flattening gadget* $\mathbf G$. This allows one to take a high-norm object (scalar, vector, or even matrix) and represent it by a low-norm but high-dimensional one. At high level, we say there is a *gadget decomposition* $\mathbf G^{-1}(\cdot)$ such that $\Vert \mathbf G^{-1}(\mathbf C) \Vert$ is small and $\mathbf G^{-1}(\mathbf C) \cdot \mathbf G = \mathbf C$. Concretely, it can be implemented by entry-wise binary decomposition of the matrix for the flattening gadget
$$
\mathbf G = \mathbf I_n \otimes \mathbf g \in \mathbb Z_q^{n\ell \times n}
\quad \text{for} \quad
\mathbf g = \begin{bmatrix} 1 & 2 & \dots & 2^{\ell-1} \end{bmatrix}^\top,
\quad
\ell = \lceil \log_2 q \rceil.
$$

Recalling the form of the noise from the previous version, we would like to use the low-norm $\mathbf G^{-1}(\mathbf C_1)$ instead of $\mathbf C_1$ itself in the multiplication procedure. Namely, we want the homomorphic multiplication procedure to be $\mathbf G^{-1}(\mathbf C_1) \cdot \mathbf C_2$. To make the dimensions match, we need the ciphertext matrices to be $N$-by-$n$ matrices with $N = n\ell$.

To maintain correctness we need to introduce the gadget $\mathbf G$ into the invariant that we maintain. A plaintext scalar $\mu$ is now encrypted relative to a secret key $\mathbf s \in \mathbb Z_q^n$ by a matrix $\mathbf C \in \mathbb Z_q^{N \times n}$ such that $\mathbf{Cs} = \mu \mathbf {Gs} + \mathbf e$ for a small noise $\mathbf e \in \mathbb Z_q^N$. With this modification, a ciphertext matrix now has the form $\mathbf C = \mathbf Z + \mu \mathbf G$ for much more LWE samples $\mathbf Z \in \mathbb Z_q^{N \times n}$ and the plaintext term $\mu \mathbf G$, not $\mu \mathbf I$. Then the decomposed matrix $\mathbf G^{-1}(\mathbf C) \in \mathbb Z_q^{N \times N}$ is interpreted to have (approximate) eigenvector $\mathbf{Gs}$ with corresponding (approximate) eigenvalue $\mu$, because
$$
\mathbf G^{-1}(\mathbf C) \cdot (\mathbf{Gs}) = \mathbf{Cs} = \mu \cdot (\mathbf{Gs}) + \mathbf e.
$$

Let $\mathbf C_i \in \mathbb Z_q^{N \times n}$ (for $i = 1, 2$) be two matrices that encrypt two bits $b_i \in \{0, 1\}$ relative to the secret key $\mathbf s$, i.e. $\mathbf C_i \mathbf s = b_i \cdot (\mathbf{Gs}) + \mathbf e_i$ for small noises $\mathbf e_i \in \mathbb Z_q^N$. Then we have
$$
\begin{split}
\left( \mathbf G^{-1}(\mathbf C_1) \cdot \mathbf C_2 \right) \cdot \mathbf s
& = \mathbf G^{-1}(\mathbf C_1) \cdot \left( b_2 \cdot (\mathbf{Gs}) + \mathbf e_2 \right)
= \left( \mathbf G^{-1}(\mathbf C_1) \cdot (\mathbf{Gs}) \right) \cdot b_2 + \mathbf G^{-1}(\mathbf C_1) \cdot \mathbf e_2 \\
& = \left( b_1 \cdot (\mathbf{Gs}) + \mathbf e_1 \right) \cdot b_2 + \mathbf G^{-1}(\mathbf C_1) \cdot \mathbf e_2
= (b_1 b_2) \cdot (\mathbf{Gs}) + \underbrace{\left( b_2 \mathbf e_1 + \mathbf G^{-1}(\mathbf C_1) \cdot \mathbf e_2 \right)}_{\mathbf e^*}.
\end{split}
$$
As $\mathbf G^{-1}(\mathbf C_1) \in \{0, \pm 1\}^{N \times N}$ and $b_2 \in \{0, 1\}$, the $\ell_\infty$ norm of $\mathbf e^*$ is bounded by
$$
\Vert \mathbf e^* \Vert_\infty 
\leq \Vert \mathbf e_1 \Vert_\infty + N \cdot \Vert \mathbf e_2 \Vert_\infty
\leq (N+1) \cdot \max \{ \Vert \mathbf e_1 \Vert, \Vert \mathbf e_2 \Vert \}.
$$