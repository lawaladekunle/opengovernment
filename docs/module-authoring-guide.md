# Module Authoring Guide

1. Open a New Module Proposal issue. Wait for acceptance (checks: overlap, demand, reviewer availability).
2. Copy the reference module structure: modules/public-finance/procurement-transparency/
3. Write module.yaml first — it forces honesty about preconditions and evidence. Validate: `make validate` (schema/module.schema.yaml).
4. Write evidence/failure-modes.md BEFORE polishing the success narrative.
5. Legal templates: bracketed variables, drafter's notes on every contested clause, no jurisdiction-specific cross-references in the base.
6. Localization: state which capacity tier the base targets; add tier variants only if you can defend them.
7. Request review per CONTRIBUTING.md tiers.

Anti-patterns: encyclopedic scope; advocacy without institutional design; evidence
grades as marketing; templates that assume the capacity of the country the author
last worked in.
