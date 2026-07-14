# OpenGov: Forkable Governance Infrastructure

**Governance-as-code: battle-tested institutional designs, packaged as forkable modules, ready for the next reform window.**

Most governance failure is not a knowledge problem — the designs for functional procurement, independent judiciaries, and honest public finance are well understood somewhere. What's missing is a way to get a **credible, evidence-tagged, adaptable blueprint** into the hands of reformers *fast*, during the short windows when change is politically possible.

OpenGov is that repository.

## What this is

- A library of **governance modules**: discrete, adoptable institutional designs (a procurement transparency law, an anti-corruption commission structure, a digital ID architecture) — never whole systems of government.
- Every module ships with **legal templates, institutional design, implementation sequencing, evidence of where it worked, and documented failure modes**.
- Adaptation happens by **forking**: a country implementation is a fork with a documented diff, and the diffs themselves become knowledge.

## What this is not

- Not a think-tank publication archive. Everything here is structured for **reuse**, not citation.
- Not a universal constitution generator. Modules are narrow by design.
- Not neutral on evidence: modules carry evidence grades, and claims without implementation history are labeled as such.

## Repository layout

```
opengov/
├── modules/                  # The product. Organized by domain.
│   ├── public-finance/
│   │   └── procurement-transparency/   ← fully worked reference module
│   ├── digital-public-infrastructure/
│   ├── justice-rule-of-law/
│   ├── elections-representation/
│   ├── service-delivery/
│   └── anti-corruption/
├── implementations/          # Country fork records: who adopted what, with diffs
├── registry/modules.yaml     # Machine-readable index of all modules + status
├── schema/                   # JSON Schemas: module.yaml, implementation reports
├── docs/                     # Authoring guide, evidence standards, adoption strategy
├── .github/                  # Issue templates: postmortems, implementation reports
├── CONTRIBUTING.md           # Contribution model and review tiers
└── GOVERNANCE.md             # How this project itself is governed
```

## Anatomy of a module

Every module is a directory with this shape (enforced by `schema/module.schema.yaml`):

```
<module-name>/
├── module.yaml               # Metadata: maturity, evidence grade, preconditions
├── README.md                 # What it is, when to use it, when NOT to
├── legal/                    # Model law / statute / regulation templates
├── institutional-design.md   # Org structure, appointments, funding, independence
├── implementation/           # Sequencing, budget ranges, staffing, 90-day plan
├── evidence/
│   ├── implementations.yaml  # Where it's run, outcomes, conditions
│   └── failure-modes.md      # Where it collapsed and why — required, not optional
└── localization/             # Legal-system variants, capacity tiers, language
```

See [`modules/public-finance/procurement-transparency/`](modules/public-finance/procurement-transparency/) for the reference implementation of this structure.

## Quick start by user type

**Reformer inside government (minister, PS, agency head):**
1. Find your module in `registry/modules.yaml` — filter by domain and capacity tier.
2. Read the module README's *preconditions* section honestly. If your context fails the preconditions, read `localization/` for the degraded-capacity variant before giving up.
3. Fork into `implementations/<your-country>/`, open a draft PR, and request a practitioner reviewer from the module's maintainer roster.

**Civil society / opposition:**
- Use the `legal/` templates to move from criticism to a concrete, costed alternative: "here is the exact bill" is a different political weapon than "the government is corrupt."

**Practitioner who has implemented something:**
- Your experience is the scarcest resource here. File an implementation report (issue template) or — more valuable — a failure postmortem. Join a module's reviewer roster via `CONTRIBUTING.md`.

**Researcher:**
- Evidence contributions must follow `docs/evidence-standards.md`. Structured for reuse: preconditions, outcomes, conditions — not literature review.

## Design principles

1. **Modules, not monoliths.** Nobody adopts a system of government. They adopt pieces.
2. **Failure documentation is first-class.** A module without a `failure-modes.md` cannot reach `stable` maturity. Post-mortems outrank success stories.
3. **Preconditions are honest.** Every module states what it assumes: state capacity, judicial independence, fiscal space, political conditions. A template that pretends to be universal is a trap.
4. **Diffs are knowledge.** Why Kenya's adaptation changed clause 14 matters as much as clause 14 itself.
5. **The network is the product.** The repo is a coordination surface for practitioners. Text without reviewers is a PDF graveyard.

## Status

Early. The wedge strategy, first target modules, and adoption playbook are in [`docs/adoption-strategy.md`](docs/adoption-strategy.md).

## License

All original content: CC-BY 4.0. Legal templates are explicitly dedicated for adaptation without attribution requirements in enacted law (see LICENSE.md).
