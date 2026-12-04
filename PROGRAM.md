# Science in Lean, Program Charter, Draft
Date: 2 Dec 2026.
Status: Stage 1 draft for the owner to approve or edit.
Rule: nothing runs until the owner approves a Charter.
Rule: this run creates no repo and pushes nothing.

## Goal
- Build an early Lean proof library for each named science, and deepen it toward Mathlib standards over time.
- One repo holds one library, plus one hub with no Lean code.
- Each library lets a reader state a claim before anyone checks it.
- Coverage aims at the full field, in dependency order.

## Target
- The target is a stated result for each of the 50 problems on this program's own bench for the field.
- Every bench problem ends proved in our repos.
- Neither is 0 for all 9 fields.
- At target setting, on Dec 2, 2026, the gap was 421 of 450 problems.
- Steward runs daily until the gap is closed.

## The Mathlib standard, in concrete terms
- No file holds sorry or admit, at any check.
- Axioms stay inside propext, Classical.choice, and Quot.sound only.
- CI stays green on every push to the main branch.
- CI uses the Mathlib cache, so builds stay fast and repeatable.
- CI runs the Lean linter on every push.
- CI runs a sorry check and an axiom check on every push.
- Each repo pins lakefile and lean-toolchain to one shared version.
- The shared version starts at Physics in Lean baseline v4.36.0.
- Names use Mathlib style: clear names, namespaces by subfield.
- Theorems state units and assumptions in the statement itself.
- Docs use one taxonomy: floor, core, then advanced topics.
- Each repo README shows CI, Lean, and licence badges that match reality.
- Each theorem count in the hub states its counting rule.
- Author, verifier, and judge stay separate on every change.

## Repo list, proposed names
- Hub: richardsondx/science-in-lean, no Lean code, index and charters only.
- Chemistry: richardsondx/lean-chemistry.
- Biology: richardsondx/lean-biology.
- Earth science: richardsondx/lean-earth-science.
- Climate science: richardsondx/lean-climate-science.
- Astronomy: richardsondx/lean-astronomy.
- Neuroscience: richardsondx/lean-neuroscience.
- Medicine: richardsondx/lean-medicine.
- Ecology: richardsondx/lean-ecology.
- Materials science: richardsondx/lean-materials-science.

## Boundary and ownership map
- Each shared topic has exactly one owning repo.
- Other repos watch that topic and link to the owner.
- Quantum mechanics and thermodynamics laws: Physics in Lean owns. All nine watch.
- General math, analysis, algebra, probability: Mathlib owns. All nine watch.
- Quantum chemistry and bonding theory: lean-chemistry owns. Materials and biology watch.
- Biochemistry molecules: lean-chemistry owns structure. lean-biology owns function in cells.
- Genetic code, inheritance, evolution mechanisms: lean-biology owns. Ecology and medicine watch.
- Wild populations, food webs, biodiversity: lean-ecology owns. Biology and climate watch.
- Human physiology, diagnosis, drugs, trials: lean-medicine owns. Biology and neuroscience watch.
- Brain and nerve mechanisms: lean-neuroscience owns. Medicine owns care and treatment.
- Geology, oceans, water cycle, ice on Earth: lean-earth-science owns. Climate watches.
- Long term climate change, feedbacks, attribution: lean-climate-science owns. Earth watches.
- Stars, galaxies, exoplanets, sky coordinates: lean-astronomy owns. Physics watches theory.
- Cosmology and relativity theory: Physics in Lean owns. Astronomy owns observations.
- Crystal defects and material failure: lean-materials-science owns. Chemistry and physics watch.
- Minerals as natural objects: lean-earth-science owns. Materials owns engineered use.
- Disease spread in human populations: lean-medicine owns counts. Ecology owns wild hosts.
- Semiconductor band theory: Physics in Lean owns theory. Materials owns device properties.
- Catalysis and corrosion chemistry: lean-chemistry owns. Materials owns service life.
- Climate health impacts: lean-medicine owns health claims. Climate owns the drivers.

## Build order, foundation first
- Step 1: lean-astronomy, since it needs physics and math only.
- Step 2: lean-chemistry, since it needs quantum mechanics and thermodynamics.
- Step 3: lean-earth-science, since it needs physics, fluids, and chemistry.
- Step 4: lean-materials-science, since it needs chemistry and condensed matter.
- Step 5: lean-biology, since it needs chemistry and probability.
- Step 6: lean-ecology, since it needs biology and population dynamics.
- Step 7: lean-neuroscience, since it needs biology, chemistry, and signals.
- Step 8: lean-medicine, since it needs biology, chemistry, and neuroscience.
- Step 9: lean-climate-science, since it joins earth, physics, chemistry, and ecology.
- The hub repo comes first in time, before any library repo.
- A later step may start its floor while an early step grows.
- No step claims core coverage before its floor builds green.

## First lease proposal, for every repo
- Lease length: 30 days from Charter approval.
- Mode: review branches and pull requests only.
- The owner merges every pull request. Steward never merges.
- Scope: one repo per lease, under its own Charter file.
- First fix per repo: one small floor file, with CI proof.
- Cadence: one weekly digest, at most one owner decision per digest.
- Cost cap: the owner sets the dollar cap at approval. Blank here.
- Renewal needs a drift check and a fresh Charter approval.

## Red items, held for the owner
- Repo creation is a red item. This run prepares it only.
- A public API change is a red item in every lease.
- A proof strategy change is a red item in every lease.
- Any spend, publish, or push action is a red item here.
