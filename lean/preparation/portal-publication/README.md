# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Zelinsky’s Conjecture 13 on relative density among odd primitive non-deficient numbers

## Original statement

    For a positive integer $n$, let $\sigma(n)$ be the sum of its positive divisors, let $\operatorname{rad}(n)$ be the product of its distinct prime divisors, and let $v_p(n)$ be the exponent of $p$ in its prime factorization. Define
    $$
    B=\{n\ge 2 : p^{v_p(n)+1}<2\operatorname{rad}(n)\text{ for every prime }p\mid n\}.
    $$
    
    Let $C_O$ be the set of odd primitive non-deficient positive integers. Thus $n\in C_O$ when $n$ is odd, $\sigma(n)\ge 2n$, and $\sigma(d)<2d$ for every positive proper divisor $d$ of $n$. For a set $S$ of positive integers, write $S(x)=|\{n\in S : n\le x\}|$.
    
    Conjecture 13 asserts that
    $$
    \lim_{x\to\infty}\frac{(B\cap C_O)(x)}{C_O(x)}=0.
    $$

## Source or original work

    Joshua Zelinsky, Must a Primitive Non-Deficient Number Always Have a Small Component?, Journal of Integer Sequences 29 (2026), Article 26.4.3. Cited text arXiv:2005.12115v5 (3 July 2026), DOI 10.48550/arXiv.2005.12115. §3, Conjecture 13, printed and PDF p. 9. The preceding paragraphs define B, C_O and S(x). The divisor sum, radical and primitive non-deficiency are introduced in §1, p. 1.

## Definitions and assumptions

    The counts include the upper endpoint. For real $x\ge 1$, $S(x)=S(\lfloor x\rfloor)$, so the same limit can be taken along natural-number cutoffs.
