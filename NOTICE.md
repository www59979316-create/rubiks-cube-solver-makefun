# Attribution

This solver is my own implementation of Herbert Kociemba's two-phase
algorithm for the 3x3x3 Rubik's Cube (published 1992; the algorithm behind
Cube Explorer, min2phase and kociemba). The cubie model, the coordinate
system (twist / flip / slice / corner and edge permutations) and the
pruning-table design follow the standard public presentation of that
algorithm, as in the cubejs project:

- cubejs 1.3.2 (https://github.com/ldez/cubejs), MIT
  - Copyright (c) 2013-2017 Petri Lehtinen <petri@digip.org>
  - Copyright (c) 2018 Ludovic Fernandez

All code in `main.ts` was written for this entry. The search strategy on top
of the algorithm — a guaranteed first solution, then best-of-three whole-cube
views under fixed node budgets — is my own.
