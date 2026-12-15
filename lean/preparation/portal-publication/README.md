# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Linear size circuits for stable ternary sorting

## Original statement

    Does there exist a constant $c$ such that for every $n\ge 0$ a circuit with at most $cn$ gates computes $f$ on every word of length $n$ over $\{0,1,2\}$? For the empty word $f(\lambda)=\lambda$. For each suffix $x$, set $f(0x)=0f(x)$, $f(1x)=1f(x)$ and $f(2x)=f(x)2$.

## Source or original work

    Kenneth W. Regan posed the stable sorting question in his essay on information flow and on Open Problem Garden.

## Definitions and assumptions

    At each length a fixed circuit has ternary inputs and one output wire per position. A gate applies any binary operation on trits to two input or earlier gate wires. A missing wire supplies zero. Wires can be used repeatedly. Size counts gates.
