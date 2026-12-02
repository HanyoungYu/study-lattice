---
title: Multi-Key Homomophic Encryption from TFHE
date: 2026-11-10
tags:
  - "#MKHE"
  - TFHE
status: reviewed
source: https://eprint.iacr.org/2019/116
---
**Summary:** This note shows how TFHE extends to the multi-key setting, Its main tools are multi-key-switching, which applies single-key switching per party, and a compact *uni-encryption* that extends to a multi-key RGSW ciphertext. The hybrid product is a multi-key extension of RGSW external product. This gives a multi-key homomorphic multiplexer, which together with multi-key-switching yields gate bootstrapping nearly identical to single-key TFHE.

**Questions:** ~~I want to understand how this paper inspired the method of [[Efficient Multi-Key Homomorphic Encryption with Packed Ciphertexts#Relinearization|relinearization in multi-key BFV/CKKS]]. It sometimes seems similar, but I have not grasped the exact connections.~~ My consideration is written in [[Efficient Multi-Key Homomorphic Encryption with Packed Ciphertexts#My Opinion|this section]].

## Preliminaries about TFHE
---
We adopt the notions about the [[Fast Fully Homomorphic Encryption over the Torus#Torus Variant of (R)LWE|torus variants of lattice cryptography]], especially about the [[Fast Fully Homomorphic Encryption over the Torus#T(R)GSW and External/Internal Product|RGSW encryption scheme and external product]] from the original TFHE paper. We use the same [[Fast Fully Homomorphic Encryption over the Torus#Setup and Notation|setup and notation]] as in that note, but a *common reference string* (CRS) is required in the RLWE setup in addition. The prefix 'T' for the torus will be also omitted.

$\mathsf{RLWE.Setup}(1^\lambda)$: Return the public parameter $pp^\mathsf{RLWE} = (n, \psi, \beta, B, d, \mathbf a)$ with a common reference string $\mathbf a \leftarrow U(T^d)$.

## Multi-Key-Switching
---
Suppose the $i$-th party computes and publishes its key-switching key $\mathsf{ksk}_i \leftarrow \mathsf{LWE.KskGen}(\mathbf t_i, \mathbf s_i)$ for its two LWE secrets $\mathbf t_i \in \mathbb T^N$ and $\mathbf s_i \in \mathbb T^n$. Multi-key-switching is a kind of repetitive [[Fast Fully Homomorphic Encryption over the Torus#Basic Schemes|single-key-switching]] and their compilation.

$\mathsf{LWE.MKSwitch}(\overline{\mathsf{ct}}; \{ \mathsf{ksk}_i \}_{1 \leq i \leq k})$: Given a ciphertext $\overline{\mathsf{ct}} = (b, \mathbf a_1, \dots, \mathbf a_k) \in \mathbb T^{kN+1}$ and a sequence of the key-switching keys $\mathsf{ksk}_i = \{ \mathbf K_{i, j} \}_{1 \leq j \leq N} \in (\mathbb T^{d' \times (n+1)})^N$,
1. compute $(b_i', \mathbf a_i') = \sum_{j=1}^N \mathbf g'^{-1}(a_{i, j})^\top \mathbf K_{i, j} \in \mathbb T^{n+1}$ for all $1 \leq i \leq k$ and let $b' = b + \sum_{i=1}^k b_i' \in \mathbb T$;
2. return the ciphertext $\overline{\mathsf{ct}}' = (b', \mathbf a_1', \dots, \mathbf a_k') \in \mathbb T^{kn + 1}$.

The key-switched ciphertext $\overline{\mathsf{ct}}'$ is decryptable by $(1, \mathbf s_1, \dots, \mathbf s_k)$ due to the property of the key-switching key $\mathbf K_{i, j} (1, \mathbf s_i)^\top \approx t_{i, j} \mathbf g'$:
$$
b' + \sum_{i=1}^k \langle \mathbf a_i', \mathbf s_i \rangle
= b + \sum_{i=1}^k \sum_{j=1}^N \mathbf g'^{-1}(a_{i, j})^\top \mathbf K_{i, j} \begin{bmatrix} 1 \\ \mathbf s_i\end{bmatrix}
\approx b + \sum_{i=1}^k \sum_{j=1}^N a_{i, j} t_{i, j}
= b + \sum_{i=1}^k \langle \mathbf a_i, \mathbf t_i \rangle.
$$

## Uni-Encryption
---
$\mathsf{RLWE.UniEnc}(\mu, z)$: For an input plaintext $\mu \in R$ and a secret key $z \in R$, it generates and returns the ciphertext $\mathbf D = [ \mathbf d_0 | \mathbf d_1 | \mathbf d_2 ] \in T^{d \times 3}$ as follows:
1. Sample $\mathbf d_1 \leftarrow U(T^d)$, $r \leftarrow \psi$, and $\mathbf e_1 \leftarrow D_\beta^d$. Set $\mathbf d_0 = -z \mathbf d_1 + r \mathbf g + \mathbf e_1 \in T^d$.
2. Sample $\mathbf e_2 \leftarrow D_\beta^d$. Set $\mathbf d_2 = r \mathbf a + \mu \mathbf g + \mathbf e_2 \in T^d$ for the common reference string $\mathbf a$.

The uni-encryption is easily rearranged in the standard form of [[Fast Fully Homomorphic Encryption over the Torus#T(R)GSW and External/Internal Product|RGSW ciphertexts]] as follows, which contains $4/3$ times more entries than uni-encryption. Given $d$ RLWE samples $[ \mathbf b | \mathbf a ] \in T^{d \times 2}$ for $\mathbf b = -z \mathbf a + \mathbf e$, we define a matrix $\mathbf M \in R^{2d \times d}$ as
$$
\mathbf M = [~ \mathbf g^{-1}(-a_1) ~|~ \cdots ~|~ \mathbf g^{-1}(-a_d) ~|~ \mathbf g^{-1}(b_1) ~|~ \cdots ~|~ \mathbf g^{-1}(b_d) ~]^\top.
$$
Then the matrix $\mathbf C = \mathbf M [ \mathbf d_0 | \mathbf d_1 ] + \mathbf I_2 \otimes \mathbf d_2 \in T^{2d \times d}$ is an RGSW encryption of $\mu$ because
$$
\mathbf M \begin{bmatrix} \mathbf d_0 & \mathbf d_1 \end{bmatrix} \begin{bmatrix} 1 \\ z \end{bmatrix}
= \mathbf M \left( r \mathbf g + \mathbf e_1 \right)
= r \left( \begin{bmatrix} -\mathbf a \\ \mathbf b \end{bmatrix} + \mathbf e_\text{decomp} \right) + \mathbf M \mathbf e_1
\approx r \begin{bmatrix} -\mathbf a \\ \mathbf b \end{bmatrix}, \\
\left( \mathbf I_2 \otimes \mathbf d_2 \right) \begin{bmatrix} 1 \\ z \end{bmatrix} 
= \begin{bmatrix} 1 \\ z \end{bmatrix} \otimes \left( r \mathbf a + \mu \mathbf g + \mathbf e_2 \right)
= r \begin{bmatrix} \mathbf a \\ -\mathbf b + \mathbf e \end{bmatrix} + \begin{bmatrix} 1 \\ z \end{bmatrix} \otimes (\mu \mathbf g + \mathbf e_2)
\approx r \begin{bmatrix} \mathbf a \\ -\mathbf b \end{bmatrix} + \mu \left( \begin{bmatrix} 1 \\ z \end{bmatrix} \otimes \mathbf g \right),
$$
for a decomposition error $\mathbf e_\text{decomp} \in T^{2d}$.

## Hybrid Product
---
$\mathsf{RLWE.Prod}(\overline{\mathbf c}, \mathbf D_i, \{ \mathbf b_j \}_{1 \leq j \leq k})$: Given a multi-key RLWE encryption $\overline{\mathbf c} \in T^{k+1}$ of a message $\nu \in T$ and the public keys $\mathbf b_j \in T^d$ of $k$ parties, multiply a uni-encryption $\mathbf D_i \leftarrow \mathsf{RLWE.UniEnc}(\mu_i, z_i)$ of the $i$-th party to $\overline{\mathbf c}$ and return a multi-key RLWE encryption of $\mu_i \nu$.

We suggest two implementation of the hybrid product. The first method generalizes the idea of [[#Uni-Encryption|uni-encryption]] into the multi-key case. The second method reduces the errors using depth-two  decomposition of the ciphertext.

#### First Method: Multi-Key GSW External Product
---
**Ciphertext extension.** We extend the uni-encryption $\mathbf D_i = [ \mathbf d_{i,0} | \mathbf d_{i,1} | \mathbf d_{i,2} ] \in T^{d \times 3}$ to a multi-key RGSW encryption $\overline{\mathbf D}_i \in T^{d(k+1) \times (k+1)}$. Note that the public keys $\mathbf b_j$ come from the CRS $\mathbf a \in T^d$. Define a decomposition matrix $\overline{\mathbf M} \in R^{d(k+1) \times d}$ as
$$
\overline{\mathbf M} = [~ \mathbf g^{-1}(-a_1) ~|~ \cdots ~|~ \mathbf g^{-1}(-a_d) ~|~ \mathbf g^{-1}(b_{1,1}) ~|~ \cdots ~|~ \mathbf g^{-1}(b_{1,d}) ~|~ \cdots ~|~ \mathbf g^{-1}(b_{k,1}) ~|~ \cdots ~|~ \mathbf g^{-1}(b_{k,d}) ~]^\top.
$$
It is constructed to satisfy $\overline{\mathbf M}\mathbf g \approx (-\mathbf a, \mathbf b_1, \dots, \mathbf b_k) \in T^{d(k+1)}$ within decomposition errors. Next, rearrange the uni-encryption as
$$
\mathbf D_i' = [~ \mathbf d_{i,0} ~|~ \underbrace{ 0 ~|~ \cdots ~|~ 0 ~|~ \mathbf d_{i,1} ~|~ 0 ~|~ \cdots ~|~ 0}_{\text{zeros except the }i\text{-th column}} ~] \in T^{d \times (k+1)}
$$
so that $\mathbf D_i' \overline{\mathbf z} = \mathbf d_{i,0} + z_i \mathbf d_{i,1} \approx r_i \mathbf g$ for the concatenated secret $\overline{\mathbf z} = (1, z_1, \dots, z_k) \in R^{k+1}$. Now we compute the extended ciphertext as $\overline{\mathbf D}_i = \overline{\mathbf M}\mathbf D_i' + \mathbf I_{k+1} \otimes \mathbf d_{i,2}$, which satisfies the [[Fast Fully Homomorphic Encryption over the Torus#T(R)GSW and External/Internal Product|property of RGSW encryption]]:
$$
\overline{\mathbf D}_i \overline{\mathbf z}
= \overline{\mathbf M} \mathbf D_i' \overline{\mathbf z} + \overline{\mathbf z} \otimes \mathbf d_{i,2}
\approx r_i \overline{\mathbf M} \mathbf g + \overline{\mathbf z} \otimes (r_i \mathbf a + \mu_i \mathbf g)
\approx \mu_i (\overline{\mathbf z} \otimes \mathbf g).
$$
The last approximation holds since the $j$-th row block of the vector $\overline{\mathbf M} \mathbf g + \overline{\mathbf z} \otimes \mathbf a$ is equal to the RLWE error $\mathbf e_j = \mathbf b_j + z_j \mathbf a$ of the $j$-th party.

**External product.** Finally return the [[Fast Fully Homomorphic Encryption over the Torus#T(R)GSW and External/Internal Product|external product]] $\overline{\mathbf c}' = \overline{\mathbf c} \boxdot \overline{\mathbf D}_i \in T^{k+1}$.

#### Second Method: Refinement
---
The first method 
1. decomposes each entry of the public keys $\mathbf a$ and $\mathbf b_j$ for $1 \leq j \leq k$,
2. takes the inner product of it with the vectors $\mathbf d_{i, 0}$ and $\mathbf d_{i,1}$,
3. decomposes each entry of the ciphertext $\overline{\mathbf c}$, and then
4. takes the inner product of the results in step 2 and 3.

The uni-encryption components $\mathbf d_{i,0}$ and $\mathbf d_{i,1}$ are multiplied by decomposed vectors twice, so the errors are too much amplified. The new method changes the order of operations as follows so that the errors in uni-encryption are amplified only once:
1. decomposes each entry of the ciphertext $\overline{\mathbf c}$,
2. takes the inner product of it with the public keys $\mathbf a$ and $\mathbf b_j$ for $1 \leq j \leq k$,
3. decomposes the results in the previous step, and then
4. takes the inner product of it with the vectors $\mathbf d_{i, 0}$ and $\mathbf d_{i,1}$.

We first compute the following polynomials in $T$ for all $0 \leq j \leq k$:
$$
u_j = \langle \mathbf g^{-1}(c_j), \mathbf d_{i, 2} \rangle, \quad
v_j = \langle \mathbf g^{-1}(c_j), \mathbf b_j \rangle, \quad
w_{j, 0} = \langle \mathbf g^{-1}(v_j), \mathbf d_{i, 0} \rangle, \quad
w_{j, 1} = \langle \mathbf g^{-1}(v_j), \mathbf d_{i, 1} \rangle.
$$
Here we exceptionally define $\mathbf b_0 = -\mathbf a$. Then we return the multi-key ciphertext $\overline{\mathbf c}' = (c_0', \dots, c_k') \in T^{k+1}$ where
$$
c_0' = u_0 + \sum_{j=0}^k w_{j, 0}, \quad
c_i' = u_i + \sum_{j=0}^k w_{j, 1}, \quad
c_j' = u_j \quad \text{for} \quad j \neq 0, i.
$$
Correctness holds:
$$
\sum_{j=0}^k u_j z_j 
\approx \sum_{j=0}^k \langle \mathbf g^{-1}(c_j), r_i \mathbf a + \mu_i \mathbf g \rangle \cdot z_j
\approx r_i \sum_{j=0}^k \langle g^{-1}(c_j), z_j \mathbf a \rangle + \mu_i \sum_{j=0}^k c_j z_j
\approx -r_i \sum_{j=0}^k v_j + \mu_i \nu, \\
\sum_{j=0}^k (w_{j,0} + w_{j,1} z_i)
= \sum_{j=0}^k \langle \mathbf g^{-1}(v_j), \mathbf d_{i, 0} + z_i \mathbf d_{i, 1} \rangle
\approx r_i \sum_{j=0}^k v_j.
$$
Note that the vector $\mathbf u = (u_0, \dots, u_k) \in T^{k+1}$ is exactly the same as $(\mathbf I_{k+1} \otimes \mathbf d_{i, 2}^\top) \cdot \mathbf G_{k+1}^{-1}(\overline{\mathbf c})$, the second term of the external product $\overline{\mathbf c} \boxdot \overline{\mathbf D}_i$ in the first method. The rest part $\sum_{j=0}^k w_{j, 0}$ and $\sum_{j=0}^k w_{j, 1}$ are where the different order of operations is applied.

## Gate Bootstrapping
---
The multi-key version of $\mathsf{RLWE.CMux}(\overline{\mathbf c}_0, \overline{\mathbf c}_1, \mathbf D_i, \{ \mathbf b_j \}_{1 \leq j \leq k})$ returns $\overline{\mathbf c}_0 + \overline{\mathbf c}'$ for the hybrid product $\overline{\mathbf c}' \leftarrow \mathsf{RLWE.Prod}(\overline{\mathbf c}_1 - \overline{\mathbf c}_0, \mathbf D_i, \{ \mathbf b_j \}_{1 \leq j \leq k})$. Taking as inputs two multi-key ciphertexts with
- public keys $\mathsf{pk}_i = \mathbf b_i = -z_i \mathbf a + \mathbf e_i$ for $\mathbf e_i \leftarrow \psi^d$,
- bootstrapping keys $\mathsf{bk}_i = \{ \mathbf D_{i,j} \}_{1 \leq j \leq n}$ for $\mathbf D_{i, j} \leftarrow \mathsf{RLWE.UniEnc}(s_{i, j}, z_i)$, and
- key-switching keys $\mathsf{ksk}_i \leftarrow \mathsf{LWE.KskGen}(\mathbf z_i^*, \mathbf s_i)$ of each $i$-th party
for $1 \leq i \leq k$, the homomorphic NAND gate (or any other fan-in-2 gates) can be implemented in almost the same way as [[Fast Fully Homomorphic Encryption over the Torus#Gate Bootstrapping|in this paper]], utilizing multi-key-switching and multi-key homomorphic multiplexer.