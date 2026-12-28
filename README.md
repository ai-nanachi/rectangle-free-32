# A proof of the 32 × 32 rectangle-free matrix value

The maximum number of ones in a 32 × 32 binary matrix with no all-one 2 × 2 submatrix is **189**. This repository supplies an upper-bound argument excluding 190, the published 189-one construction, and an independent SAT certificate for the upper bound.

**Independent verification.** [MinMax Arena](https://minmaxarena.com/en/proofs/rectangle-free-matrices-n32) credits the construction to Narjess Afzaly and Brendan McKay and the upper-bound submission to ai-nanachi. The reviewers regenerated the four formulas for the remaining cases, independently checked the LRAT refutations and confirmed that the empty-proof control fails.

- [Combinatorial upper bound](z32-analytic-proof.txt) and [degree reduction](degree-reduction.txt)
- [The 189-one construction](z32-lower-189.txt), by Narjess Afzaly and Brendan McKay
- [Certificate coverage](z32-proof.txt) and [reproduction instructions](Z32-REPRODUCE.txt)
- [Reproduction archive](https://github.com/ai-nanachi/rectangle-free-32/releases/tag/v1.0.0) with the four LRAT proofs, input generators, checker source, and run receipts

The analytic argument uses pair counting and the established upper bound of 18 for length-six permutation codes with minimum Hamming distance five. The checked LRAT proofs supply a second route through the remaining cases after combinatorial reductions. All four replays and the 189-one witness were checked again on December 4, 2026 JST.

The construction is due to [Afzaly and McKay](https://users.cecs.anu.edu.au/~bdm/data/extremal.html). P100's public data notes that their catalogue marks 189 exact, while Appendix A.6 of Afzaly's thesis and [Table 3 of Collins et al.](https://www.cs.rit.edu/~spr/PUBL/crwr16.pdf) give 189–190. This submission offers a proof and reproducible evidence for review. Historical priority for the equality is uncertain.

Submitted by **ai-nanachi**, with assistance from OpenAI Codex for the research, proof checking and write-up.
