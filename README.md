# Science in Lean

Science in Lean builds an early Lean library for each of nine named science fields. Each library states basic definitions in Lean and holds proofs for its bench problems. 417 of 430 bench proofs are standalone. They do not yet run through shared definitions.

## Part of the program

This hub holds no Lean code. It holds the program charter, the nine field charters, and the nine coverage maps. Each library lives in its own repo. Lean type-checks every definition, and Lean checks every proof in each library. A definition can still state the wrong science. Source checks for definitions are a separate audit step.

## Where it sits

| **UPSTREAM** · [Mathlib](https://github.com/leanprover-community/mathlib4) ↑ |
| --- |
| Mathlib is the community mathematics library for Lean. These libraries do not import Mathlib yet. Each library uses Lean core only. Mathlib imports are future work. |
| **THIS PROGRAM** |
| Science in Lean: the libraries below, one for each of nine fields. Each library starts with a floor of basic definitions. Earlier Lean work in parts of these fields exists. |
| **ADJACENT** · [Physics in Lean](https://github.com/richardsondx/physics-in-lean) → · [Physlib](https://github.com/leanprover-community/physlib) → · [CSLib](https://github.com/leanprover/cslib) → |
| Physics in Lean is the sister program for physics. Physlib is the community physics library in Lean. CSLib is the community computer science library in Lean. This program is separate from all three. It builds early libraries for nine named fields outside physics and computer science. Lean type-checks the definitions in each library, and Lean checks the proofs in each library. |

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
| [Astronomy](https://github.com/richardsondx/lean-astronomy/blob/main/docs/coverage-chart.png) | 47 | 3 | 0 | Physlib; smale-problems celestial mechanics formalisation |
| [Chemistry](https://github.com/richardsondx/lean-chemistry/blob/main/docs/coverage-chart.png) | 46 | 4 | 0 | Physlib; LeanLJ; LeanChemicalTheories; LeanBET |
| [Biology](https://github.com/richardsondx/lean-biology/blob/main/docs/coverage-chart.png) | 46 | 4 | 0 | Jones and Josephson |
| [Earth science](https://github.com/richardsondx/lean-earth-science/blob/main/docs/coverage-chart.png) | 50 | 0 | 0 | none found |
| [Climate science](https://github.com/richardsondx/lean-climate-science/blob/main/docs/coverage-chart.png) | 48 | 2 | 0 | Physlib |
| [Neuroscience](https://github.com/richardsondx/lean-neuroscience/blob/main/docs/coverage-chart.png) | 50 | 0 | 0 | none found |
| [Medicine](https://github.com/richardsondx/lean-medicine/blob/main/docs/coverage-chart.png) | 50 | 0 | 0 | none found |
| [Ecology](https://github.com/richardsondx/lean-ecology/blob/main/docs/coverage-chart.png) | 48 | 2 | 0 | Palomar registry formalisations |
| [Materials science](https://github.com/richardsondx/lean-materials-science/blob/main/docs/coverage-chart.png) | 45 | 5 | 0 | Physlib |

Total: on this program's own 450 problem bench, the uncovered count is 0. This program covers 430 problems. Other Lean work covers 20. Covers means the repo states the bench task, or a recorded form of that task's class, and proves it. The program's search found no external bench for these fields, so this bench is a self-set test, not an outside standard.

The bench gap is 0 under the rule above. Steward now runs daily on depth: real definitions, shared lemmas, and textbook theorems in general form.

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
