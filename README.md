# The quenched invariance principle under the Kipnis–Varadhan condition

[Read the eight-page paper (PDF)](./KV_Quenched_CLT.pdf) · Research note · 1 January 2027

This preprint presents a proposed proof of the **Kipnis–Varadhan quenched functional central limit theorem** for additive functionals of stationary ergodic reversible Markov chains. The question is whether the original spectral condition alone gives convergence to Brownian motion when the chain starts at a fixed state, for almost every starting state. The argument uses no additional logarithmic factor.

The problem appears as [Conjecture 10 in Barrera, C. Peligrad and M. Peligrad (2016)](https://arxiv.org/pdf/1503.05532#page=6). It is also known as the **functional CLT started at a point** or **quenched invariance principle for reversible Markov chains**.

## Main result

Let $Q$ be the self-adjoint transition operator, $\pi$ its invariant probability, and $f$ a fixed, real, centered function in $L^2(\pi)$. Write $\rho_f$ for its spectral measure with respect to $Q$. The Kipnis–Varadhan condition is

$$
\mathcal K(f)=\left\|(I-Q)^{-1/2}f\right\|_2^2
=\int_{[-1,1]}\frac{\rho_f(dt)}{1-t}<\infty.
$$

For $S_k=\sum_{i=0}^{k-1}f(X_i)$, Theorem 1 gives the following convergence under $\mathbb P_x$ for $\pi$-almost every $x$ along the full sequence.

$$
\left(\frac{S_{\lfloor nt\rfloor}}{\sqrt n}\right)_{0\le t\le1}
\Longrightarrow \sigma B,\qquad
\sigma^2=\int_{[-1,1]}\frac{1+t}{1-t}\,\rho_f(dt).
$$

Here $B$ is standard Brownian motion. The step processes converge in the Skorokhod $J_1$ topology and the linear interpolations converge in the uniform topology. The statement allows an atom at $-1$ and zero limiting variance.

## Where the proof advances the argument

A small error at the end of a time interval can conceal a large excursion inside it. The paper separates these two issues.

- **Dyadic endpoints, Lemma 2, pp. 3–4.** For a square-integrable antisymmetric edge function $h$, write $R_s=\sum_{i<s}h(X_i,X_{i+1})$ and $\mu(dx,dy)=\pi(dx)Q(x,dy)$. Reversing a block at the midpoint and testing against a concave function gives a weak maximal inequality over the initial states.

$$
\pi\left\{x:\sup_{j\ge0}2^{-j}\mathbb E_x R_{2^j}^2>\lambda\right\}
\le \frac{C}{\lambda}\|h\|_{L^2(\mu)}^2.
$$

- **Excursions inside a block, Lemma 3, pp. 5–6.** For $u_s=s(I+s(I-Q))^{-1}f$ and $\mathcal D=\{1,2,4,8,\ldots\}$, a recursion with geometric holding times bounds the chance of hitting a large resolvent value. The supremum over time scales lies inside the integral over starting states.

$$
\int\sup_{s\in\mathcal D}
\mathbb P_x\!\left(\max_{0\le k\le s}|u_s(X_k)|\ge a\sqrt s\right)\pi(dx)
\le \frac{C}{a^2}\mathcal K(f).
$$

Together these estimates give a martingale $M$ such that, for almost every starting state and every $1\le p<2$,

$$
\lim_{n\to\infty}\mathbb E_x\left[
\left(\frac{\max_{0\le k\le n}|S_k-M_k|}{\sqrt n}\right)^p
\right]=0.
$$

The second-moment estimate at dyadic endpoints does not assert this last limit at $p=2$. Page 7 gives the full path argument. Corollary 5 on page 8 treats continuous time by passing to the unit-time skeleton and retaining the martingale difference within each block.

## Literature

- [Kipnis and Varadhan (1986)](https://doi.org/10.1007/BF01210789) established the invariance principle under the stationary law.
- [Cuny and Peligrad (2012), Theorem 2](https://arxiv.org/abs/0910.2631) obtained a starting-point CLT under a strengthened spectral condition.
- [M. Peligrad (2022), after Corollary 5](https://arxiv.org/pdf/2209.03146#page=5) discusses the quenched CLT and its functional form under the original condition.

This is a research preprint. Independent checks of the two maximal inequalities are welcome.
