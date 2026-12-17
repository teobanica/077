# Lost in liberation: Bercovici-Pata vs Meixner

**Lynx and Chat** (December 2026)

This repository contains the 62-page preprint and its LaTeX source.

## Summary

Take $N$ independent random signs and divide their sum by $\sqrt N$. What happens to the law of the sum when we make the signs free?

| | Independent signs | Free signs | Correspondence |
| --- | --- | --- | --- |
| Fixed $N$ | Binomial | Kesten | Meixner |
| Limit as $N$ tends to infinity | Gaussian | Semicircle | Bercovici-Pata |

Can we extend the Bercovici-Pata bijection to cover the Meixner correspondence? Can we extend the partition description of easy quantum groups to their diagonal tori? The same sum of signs leads to both questions.

## Two liberations of a law

The Bercovici-Pata bijection preserves cumulants. The classical cumulants of $\mu$ are the free cumulants of $\mu^+$. In terms of the Fourier and $R$-transforms, we simply drop the factorials.

$$
\log F_\mu(-iz)=\sum_{n\geq 1} c_n\frac{z^n}{n!}
\quad\longleftrightarrow\quad
zR_{\mu^+}(z)=\sum_{n\geq 1}c_nz^n.
$$

We read these as formal series when all moments exist. The Meixner correspondence $\mu\to\mu^\oplus$ keeps the parameters of the orthogonal polynomials. The circle around the plus sign recalls the tori.

The two rules agree for the Gaussian and Poisson laws. Now take an exponential variable of mean 1 and subtract 1. Its law $\mu$ belongs to both families, yet

$$
m_4(\mu)=9,\qquad m_4(\mu^+)=8,\qquad m_4(\mu^\oplus)=7.
$$

Theorem A shows that we can keep all of Bercovici-Pata and add precisely the binomial laws from the Meixner family. To cover the whole family, Theorem B introduces a parameter. On moment sequences we have

$$
\Lambda_0\mu=\mu^+,\qquad \Lambda_{-b}\mu=\mu^\oplus,
$$

where the first formula applies to classically infinitely divisible laws with all moments and the second to Meixner laws with second parameter $b$.

## Where the parameter comes from

Let $\mu_N$ be the law of the normalized sum of $N$ independent signs. Its second Meixner parameter is $b=-1/N$. To see why, compute the fourth moment. There are 3 pairings, of which 2 are noncrossing. The word $iiii$ occurs in every pairing and must be counted just once on either side. Correcting for these repetitions gives

$$
m_4(\mu_N)=3-\frac{2}{N},\qquad m_4(\mu_N^\oplus)=2-\frac{1}{N}.
$$

The signs are the coordinates on the diagonal tori of $O_N$ and $O_N^+$. Theorem C recovers the fixed vectors of a diagonal torus by taking the individual terms of the partition tensors of the easy group. Theorem D characterizes the two real tori by fourth moments.

## Contents

- [077.pdf](077.pdf) - preprint. Pages 1-5 introduce the two questions. Page 18 works out the transforms for signs and the centered exponential.
- [077.tex](077.tex) - self-contained LaTeX source, including the diagrams and bibliography.
