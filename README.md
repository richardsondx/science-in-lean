# Science in Lean

Science in Lean builds a Mathlib grade Lean proof library for each science that has none.

## Part of the program

This hub holds no Lean code. It holds the program charter, the nine field charters, and the nine coverage maps. Each library lives in its own repo. Lean checks every definition in each library.

## Where it sits

| **UPSTREAM** · [Mathlib](https://github.com/leanprover-community/mathlib4) ↑ |
| --- |
| Mathlib gives the base: analysis, algebra, and probability. This program builds on that base. |
| **THIS PROGRAM** |
| Science in Lean: the libraries below, one per science that had no Lean library. The floor of each field comes first. |
| **ADJACENT** · [Physics in Lean](https://github.com/richardsondx/physics-in-lean) → · [Physlib](https://github.com/leanprover-community/physlib) → · [CSLib](https://github.com/leanprover/cslib) → |
| Physics in Lean is the sister program for physics. Physlib is the community physics library in Lean. CSLib is the community computer science library in Lean. This program is separate from all three. It builds the checked library layer for the other sciences. |

## Libraries

| Field | Repo | Step in build order |
| --- | --- | --- |
| Physics | [physics-in-lean](https://github.com/richardsondx/physics-in-lean) | Sister program, covers physics |
| Astronomy | [lean-astronomy](https://github.com/richardsondx/lean-astronomy) | 1 |
| Chemistry | [lean-chemistry](https://github.com/richardsondx/lean-chemistry) | 2 |
| Biology | [lean-biology](https://github.com/richardsondx/lean-biology) | 3 |
| Earth science | [lean-earth-science](https://github.com/richardsondx/lean-earth-science) | 4 |
| Climate science | [lean-climate-science](https://github.com/richardsondx/lean-climate-science) | 5 |
| Neuroscience | [lean-neuroscience](https://github.com/richardsondx/lean-neuroscience) | 6 |
| Medicine | [lean-medicine](https://github.com/richardsondx/lean-medicine) | 7 |
| Ecology | [lean-ecology](https://github.com/richardsondx/lean-ecology) | 8 |
| Materials science | [lean-materials-science](https://github.com/richardsondx/lean-materials-science) | 9 |

## Coverage

Each field has a bench of 50 problems, in 7 subfields. Each problem sits in exactly one set. Each field name links to that field's coverage chart.

| Field | Science in Lean covers | Other Lean work covers | Neither covers (the gap) | Other Lean work |
| --- | --- | --- | --- | --- |
| [Astronomy](https://github.com/richardsondx/lean-astronomy/blob/main/docs/coverage-chart.png) | 21 | 3 | 26 | Physlib; smale-problems celestial mechanics formalisation |
| [Chemistry](https://github.com/richardsondx/lean-chemistry/blob/main/docs/coverage-chart.png) | 20 | 4 | 26 | Physlib; LeanLJ; LeanChemicalTheories; LeanBET |
| [Biology](https://github.com/richardsondx/lean-biology/blob/main/docs/coverage-chart.png) | 21 | 4 | 25 | Jones and Josephson |
| [Earth science](https://github.com/richardsondx/lean-earth-science/blob/main/docs/coverage-chart.png) | 21 | 0 | 29 | none found |
| [Climate science](https://github.com/richardsondx/lean-climate-science/blob/main/docs/coverage-chart.png) | 21 | 2 | 27 | Physlib |
| [Neuroscience](https://github.com/richardsondx/lean-neuroscience/blob/main/docs/coverage-chart.png) | 21 | 0 | 29 | none found |
| [Medicine](https://github.com/richardsondx/lean-medicine/blob/main/docs/coverage-chart.png) | 21 | 0 | 29 | none found |
| [Ecology](https://github.com/richardsondx/lean-ecology/blob/main/docs/coverage-chart.png) | 20 | 2 | 28 | Palomar registry formalisations |
| [Materials science](https://github.com/richardsondx/lean-materials-science/blob/main/docs/coverage-chart.png) | 21 | 5 | 24 | Physlib |

Total: the gap is 243 of 450 bench problems. Rule: ours means a landed library in that repo states the bench task or a recorded form of that task's class. The bench is ours: no external bench exists for these fields.

Target: Neither = 0 on every field. Steward runs daily until the gap is closed.

## Build order, foundation first

1. [Astronomy](https://github.com/richardsondx/lean-astronomy)
2. [Chemistry](https://github.com/richardsondx/lean-chemistry)
3. [Earth science](https://github.com/richardsondx/lean-earth-science)
4. [Materials science](https://github.com/richardsondx/lean-materials-science)
5. [Biology](https://github.com/richardsondx/lean-biology)
6. [Ecology](https://github.com/richardsondx/lean-ecology)
7. [Neuroscience](https://github.com/richardsondx/lean-neuroscience)
8. [Medicine](https://github.com/richardsondx/lean-medicine)
9. [Climate science](https://github.com/richardsondx/lean-climate-science)

## Counting rule

A theorem count in this hub counts theorem declarations only. The count tool is grep for lines that start with theorem, per repo. Counts state the date of the count.

## Charters and coverage

- Program: [PROGRAM.md](PROGRAM.md)
- Charters: the docs folder holds one CHARTER file per field.
- Coverage: the docs folder holds one COVERAGE file per field.

## License

MIT. See [LICENSE](LICENSE).
