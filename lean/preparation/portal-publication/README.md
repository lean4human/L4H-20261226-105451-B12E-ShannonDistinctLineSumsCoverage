# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does Shannon’s spiral with distinct row and column sums reach every positive integer

## Original statement

    Does every positive integer occur at least once? Equivalently, for every integer $m\ge1$, is there an index $n\ge1$ with $a(n)=m$?

## Source or original work

    Scott R. Shannon proposed the conjecture in July 2026. Sudharsan Rajendiran recorded a Lean statement in Open Math Agents. The reduction by stjordanis establishes properties of the rule and leaves two hypotheses.

## Definitions and assumptions

    Write $a(1)=1$ at the origin of the square grid. Move right, up, left and down cyclically, walking $1,1,2,2,3,3,\ldots$ cells on successive runs. At each new cell choose the least positive integer for which, after placing it, all occupied row totals and all occupied column totals together are pairwise distinct. Each occupied line contributes one sum of its filled cells. Update both affected totals simultaneously. Entries may repeat. The test begins with $a(2)$.
