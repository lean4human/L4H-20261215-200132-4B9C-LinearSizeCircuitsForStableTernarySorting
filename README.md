# Linear size circuits for stable ternary sorting

## Original statement

Does there exist a constant $c$ such that for every $n\ge 0$ a circuit with at most $cn$ gates computes $f$ on every word of length $n$ over $\{0,1,2\}$? For the empty word $f(\lambda)=\lambda$. For each suffix $x$, set $f(0x)=0f(x)$, $f(1x)=1f(x)$ and $f(2x)=f(x)2$.

## Source or original work

Kenneth W. Regan posed the stable sorting question in his essay on information flow and on Open Problem Garden.

## Definitions and assumptions

At each length a fixed circuit has ternary inputs and one output wire per position. A gate applies any binary operation on trits to two input or earlier gate wires. A missing wire supplies zero. Wires can be used repeatedly. Size counts gates.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Linear-size circuits for stable ternary sorting?

https://web.archive.org/web/20250125092255id_/http://www.openproblemgarden.org/op/linear_size_circuits_for_stable_0_1_2_sorting

File SHA-256: 8ce5e83ecbde882ba832882fa55fe1ba32b72b956a5e7285a527c4f2cdc0bb6f

Open Problem Garden, node 474, Problem, recursive definition and circuit question

Can $ O(n) $-size circuits compute the function $ f $ on $ \{0,1,2\}^* $ defined inductively by $ f(\lambda) = \lambda $, $ f(0x) = 0f(x) $, $ f(1x) = 1f(x) $, and $ f(2x) = f(x)2 $?
