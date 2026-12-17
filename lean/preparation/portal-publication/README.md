# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s proposed square-root collinearity bound from quadratically many four-point lines

## Original statement

    For every fixed real number $c>0$, do there exist a real constant $b>0$ and an integer $N\geq 0$, depending only on $c$, such that for every $n\geq N$, every $n$-point set $P\subset\mathbb{R}^2$ satisfying the density hypothesis has an affine line $\ell$ with $|P\cap\ell|\geq b\sqrt{n}$?
    
    Equivalently, with $h_c(n)$ the minimum of the largest collinear point count over admissible $n$-point sets, and $h_c(n)=+\infty$ if there is no admissible set, is $h_c(n)\gg_c n^{1/2}$ as $n\to\infty$?

## Source or original work

    Paul Erdős, Some of my Favourite Problems in Number Theory, Combinatorics, and Geometry (1995), page 182, geometry problem 5, proposed lower bound. Erdős Problems 102 attributes the later counterexample to Zach Hunter.

## Definitions and assumptions

    Let $P\subset\mathbb{R}^2$ be a set of $n$ distinct points. The density hypothesis requires at least $cn^2$ distinct affine lines $\ell$ with $|P\cap\ell|>3$. Thus every counted line contains at least four points of $P$. The real number $c>0$ is fixed independently of $n$ and $P$.
