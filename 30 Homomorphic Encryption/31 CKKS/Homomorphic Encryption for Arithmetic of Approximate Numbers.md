---
title: Homomorphic Encryption for Arithmetic of Approximate Numbers
date: 2026-10-26
tags:
  - "#HE"
  - "#CKKS"
  - "#RLWE"
status: reviewed
source: https://eprint.iacr.org/2016/421
---
**Summary:** The CKKS scheme supports an approximate arithmetic over $\mathbb{R}$ or $\mathbb{C}$ by treating noises as natural approximation errors. It uses the rescaling procedure which homomorphically evaluates rounding of plaintext to manage the magnitude of plaintext. It also proposes a new batching technique for a RLWE-based construction through the canonical embedding map on the ring of integers.

**Questions:** 
- Would the tagged informations (bounds of messages and errors) harm the security of this scheme? Could we directly convert the decisional RLWE problem to the IND-CPA experiment with tagged CKKS ciphertext? What tags should be added in the uniform case?
- ~~I could not understand how to induce the bounds of relative errors. How to restrict the subsidiary error bound term $\beta^*$ arisen by homomorphic multiplication?~~ This is answered in [[#My Opinion]].

## Encryption Scheme
---
**Plaintext encoding for packing:** 
- $\mathsf{Encode}(\mathbf{z}; \Delta)$: Expand a vector $\mathbf{z} \in \mathbb{C}^{N/2}$ into $H$, discretize it to the lattice $\sigma(R)$ after multiplying a scaling factor $\Delta$, and convert it into the ring $R = \mathbb{Z}[X]/(X^N + 1)$. Finally output the integral polynomial $m = \sigma^{-1}(\lfloor \Delta \pi^{-1}(\mathbf{z}) \rceil_{\sigma(R)})$, where $\sigma$ and $\pi$ are the [[canonical embedding map]] and the natural projection from $H$ to $\mathbb{C}^{N/2}$, respectively.
- $\mathsf{Decode}(m; \Delta)$: For a polynomial $m \in R$, output the vector $\mathbf{z} = \pi \circ \sigma(\Delta^{-1} m)$.

**Key generation, encryption and decryption:** Almost identical to the standard public key (R)LWE-based encryption scheme.

**Homomorphic addition:** Exploit the linearity of (R)LWE-based ciphertexts.

**Homomorphic multiplication:** Prepare a key-switching key for $s^2$, called an evaluation key $\mathsf{evk}$, which has the property $\langle \mathsf{evk}, \mathsf{sk} \rangle \approx Ps^2$. For two ciphertexts $\mathbf{c}_1 = (b_1, a_1)$ and $\mathbf{c_2} = (b_2, a_2)$, output a new ciphertext $\mathbf{c}_\text{mult} = (b_1 b_2, a_1 b_2 + a_2 b_1) + \lfloor P^{-1} [a_1 a_2 \cdot \mathsf{evk}]_{Pq_\ell} \rceil \in R_{q_\ell}^2$.

**Rescaling:** For a level-$\ell$ ciphertext $\mathbf{c} \in R_{q_\ell}^2$, output a level-$\ell'$ ciphertext $\mathbf{c}' = \lfloor (q_\ell' / q_\ell) \mathbf{c} \rceil \in R_{q_{\ell'}}^2$. 

**Tagged informations:** In order to dynamically manage the magnitudes of messages and errors, a full ciphertext will be of the form $(\mathbf{c}, \ell, \nu, B)$, where $\nu \in \mathbb{R}$ and $B \in \mathbb{R}$ are upper bound of message and noise in the level-$\ell$ ciphertext $\mathbf{c} \in R_{q_\ell}^2$, respectively.

## Noise Estimation
---
**Sampling distributions:**
- Sample every RLWE error $e \leftarrow D_\sigma$, each of whose coefficient is drawn independently from the discrete Gaussian distribution over $\mathbb{Z}$ of variance $\sigma^2$.
- Sample the secret $s$ uniformly from the set $\{ s \in R : ||s||_1 = h \wedge ||s||_\infty = 1 \}$ , i.e. among signed binary vectors in $\{0, \pm 1\}^N$ whose Hamming weight is $h$. It has a variance $h$.
- In the subroutine $\mathsf{Encrypt}$, sample a polynomial $v \in R$ so that each coefficient becomes $\pm 1$ with probability $1/4$ for each or becomes $0$ otherwise. It has a variance $N/2$.

We will use $6 \sigma$ as an high-probability for a random variable with variance $\sigma^2$. For a multiplication of two independent subgaussian random variables with variances $\sigma_1^2$ and $\sigma_2^2$, we will use a high-probability bound $16 \sigma_1 \sigma_2$.

> **Lemma 1 (encoding and encryption).** Encryption noise is bounded by $B_\text{clean} = 8\sqrt{2} \sigma N + 6 \sigma \sqrt{N} + 16 \sigma \sqrt{hN} = O(\sigma N)$. If $m \leftarrow \mathsf{Encode}(\mathbf{z}; \Delta)$ and $\mathbf{c} \leftarrow \mathsf{Encrypt}(\mathsf{pk}, m)$ for some $\mathbf{z} \in \mathbb{Z}[i]^{N/2}$ and $\Delta > N + 2B_\text{clean}$, then $\textsf{Decode}(\textsf{Decrypt}(\mathsf{sk}, \mathbf{c}); \Delta) = \mathbf{z}$.

*Proof.* For a ciphertext $\mathbf{c} \leftarrow \mathsf{Encrypt}(\mathsf{pk}, m)$, The encryption noise is bounded by
$$
|| \sigma( \langle \mathbf{c}, \mathsf{sk} \rangle - m ) ||_\infty
= || \sigma( ve + e_0 + se_1 ) ||_\infty
\leq 8\sqrt{2} \sigma N + 6 \sigma \sqrt{N} + 16 \sigma \sqrt{hN}.
$$
An encryption of $m = \mathsf{Encode}(\mathbf{z}; \Delta)$ is also a valid encryption of $\Delta \sigma^{-1} \circ \pi^{-1}(\mathbf{z})$ with an increased error bound $B = B_\text{clean} + N/2$ where rounding errors for each coefficient are added. The error would be removed by rounding in decoding algorithm if $\Delta^{-1}B < 1/2$. $\blacksquare$

> **Lemma 2 (rescaling).** Let $(\mathbf{c}, \ell, \nu, B)$ be an encryption of $m$. Then $(\mathbf{c}', \ell', p^{\ell' - \ell} \nu, p^{\ell' - \ell} B + B_\text{rs})$ is a valid encryption of $p^{\ell' - \ell}m$ for $\mathbf{c}' \leftarrow \mathsf{Rescale}_{\ell \rightarrow \ell'}(\mathbf{c})$ and $B_\text{rs} = (3 + 8\sqrt{h})\sqrt{N/3} = O(\sqrt{hN})$.

*Proof.* The rescaled ciphertext $\mathbf{c}'$ satisfies $\langle \mathbf{c}', \mathsf{sk} \rangle = p^{\ell' - \ell}(m + e) + e'$ for the rounding error vector $\mathbf{e} = (e_0, e_1) = \mathbf{c}' - p^{\ell' - \ell}\mathbf{c}$ and the error polynomial $e' = \langle \mathbf{e}, \mathsf{sk} \rangle = e_0 + se_1$. We assume that each coefficient of $e_0$ and $e_1$ is computationally indistinguishable from the discretized uniform random variable in the interval $[0, 1)$ with a variance $1/12$. Then $e'$ is bounded by
$$
||\sigma(e')||_\infty = ||\sigma(e_0 + se_1)||_\infty \leq 6 \sqrt{\frac{N}{12}} + 16 \sqrt{\frac{hN}{12}} = (3 + 8\sqrt{h})\sqrt{\frac{N}{3}}
$$
as desired. $\blacksquare$

> **Lemma 3 (addition and multiplication).** Let $(\mathbf{c}_i, \ell, \nu_i, B_i)$ be encryptions of $m_i$ for $i = 1, 2$, and let $\mathbf{c}_\text{add} \leftarrow \mathsf{Add}(\mathbf{c}_1, \mathbf{c}_2)$ and $\mathbf{c}_\text{mult} \leftarrow \mathsf{Multiply}(\mathsf{evk}, \mathbf{c}_1, \mathbf{c}_2)$. Then $(\mathbf{c}_\text{add}, \ell, \nu_1 + \nu_2, B_1 + B_2)$ and $(\mathbf{c}_\text{mult}, \ell, \nu_1 \nu_2, \nu_1 B_2 + \nu_2 B_1 + B_1 B_2 + B_\text{mult}(\ell))$ are valid encryptions of $m_1 + m_2$ and $m_1 m_2$, respectively, where $B_\text{ks} = 8 \sigma N / \sqrt{3}$ and $B_\text{mult}(\ell) = q_\ell B_\text{ks}/P + B_\text{rs}$.

*Proof.* Let $\mathbf{c}_i = (b_i, a_i)$ and $\langle \mathbf{c}_i, \mathsf{sk} \rangle = m_i + e_i$ for $i = 1, 2$. The ciphertext $\mathbf{c}_\text{mult}$ contains an error $m_1e_2 + m_2e_1 + e_1e_2$ from the original ciphertexts and an additional error from the term $\lfloor P^{-1} [a_1 a_2 \cdot \mathsf{evk}]_{Pq_\ell} \rceil$. The additional error can be decomposed to two parts: an error $e' = P^{-1}a_1a_2e$ where $e$ is the RLWE noise in $\mathsf{evk}$, and a rounding error bounded by $B_\text{rs}$. We assume that $a_1a_2$ behaves as a uniform random variable on $R_{q_\ell}$ with a variance $q_\ell^2 N / 12$. Then $e'$ is bounded by
$$
|| \sigma(e') ||_\infty \leq \frac{16}{P} \sqrt{\frac{q_\ell^2 N}{12}} \sqrt{\sigma^2 N} = \frac{8q_\ell \sigma N}{\sqrt{3}P} = \frac{q_\ell B_\text{ks}}{P}
$$
as desired. $\blacksquare$

## My Opinion
---
The paper seems to lead to the conclusion that the precision loss during homomorphic circuit evaluation exceeds at most one more bit compared to unencrypted circuit. The bound $\beta_*$ for subsidiary error $\beta_1 \beta_2 + (B_\text{mult}(\ell) + p^{\ell - \ell'} B_\text{rs}) / \nu_1 \nu_2$ in homomorphic multiplication is introduced for that purpose. However, I could not understand the justification of the choice of $\beta_* = \beta_0$ as a bound of relative errors of fresh ciphertexts. Instead, I am more convinced to the following argument (by Claude).
We write $\delta = (B_\text{mult}(\ell) + p^{\ell - \ell'} B_\text{rs}) / \nu_1 \nu_2$ so that a relative error in $\mathbf{c}_\text{mult}$ is bounded by $\beta_\text{mult} = \beta_1 + \beta_2 + \beta_1 \beta_2 + \delta$. If the message bound always satisfies $\nu \geq p$ and if we use large enough $P = O(pq_L)$, then the term $\delta$ is asymptotically bounded by $\delta = O(N/p)$ so its magnitude can be reduced by choosing large enough $p$. Then we can argue again at most one bit loss of precision with the following lemma:

> **Lemma 6a.** Let $(\mathbf{c}, \ell, p, p\beta_0)$ be an encryption of $m$ and let $d$ be a positive integer. Then one can compute a valid encryption $(\mathbf{c}', \ell - \lceil \log d \rceil, p, p\beta_d)$ of $m^d / p^{d-1}$ for some real number $\beta_d \leq 2(d \beta_0 + (d-1) \delta)$.

*Proof.* Apply a trick to the whole bound:
$$
1 + \beta_\text{mult} = (1 + \beta_1)(1 + \beta_2) + \delta \leq (1 + \beta_1)(1 + \beta_2)(1 + \delta).
$$
By induction, the degree-$d$ evaluation satisfies
$$
1 + \beta_d \leq (1 + \beta_0)^d (1 + \delta)^{d-1} \leq \exp(d \beta_0 + (d-1) \delta).
$$
If $d\beta_0 + (d-1)\delta \leq 1$, then $e^x - 1 \leq (e-1)x$ gives the desired result. Note that as $\delta$ being smaller, $\beta_d$ approaches to $d\beta_0$, so we get more flexible bound of precision loss. $\blacksquare$ 