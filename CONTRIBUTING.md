# Contributing to OpenGov

The repository is really a network of practitioners wearing a repo costume. These rules exist to keep the text credible and the network alive.

## The four contribution types

### 1. Implementation reports (highest value, lowest friction)
You implemented something — a module from here, or an institution that should become one. File the **Implementation Report** issue template. ~30 minutes of your time. A maintainer converts it into structured evidence. You do not need to write markdown or know git.

### 2. Failure postmortems (the crown jewels)
"We implemented X in country Y and it collapsed because of Z" is worth more than ten success stories — and it's exactly what institutions with reputational incentives don't publish. Use the **Failure Postmortem** issue template. Anonymous submission is supported via maintainer proxy: contact any maintainer listed in `GOVERNANCE.md` and they will file on your behalf with source verification kept private.

Postmortems are blameless by policy: we document mechanisms (what incentive, what capacity gap, what political reversal), not villains by name.

### 3. Module contributions
New modules or improvements to existing ones. Requirements:

- **New module proposal first.** Open a proposal issue before writing. Maintainers check for overlap, demand-evidence, and whether a practitioner reviewer exists. A module nobody with implementation experience will review does not get merged — text without reviewers is a PDF graveyard.
- `module.yaml` must validate against `schema/module.schema.yaml` (CI enforces).
- Evidence claims must follow `docs/evidence-standards.md`. Grade honestly; a D-grade module clearly labeled is welcome, an inflated B is not.
- `evidence/failure-modes.md` is required before a module can be promoted past `incubating`.
- Legal templates must be drafted for adaptation: bracketed variables (`[APPOINTING AUTHORITY]`), drafter's notes explaining *why* each contested clause is shaped as it is, and no jurisdiction-specific cross-references in the base template.

### 4. Country forks (adaptations)
Adapting a module for a real jurisdiction:

1. Copy the module into `implementations/<country>/<module-id>/`.
2. Adapt. Every substantive change gets a **diff note**: a one-paragraph explanation of *why* the local context required it. The diff notes are the product — they teach the next adapter what varies and what doesn't.
3. Open a PR. It will be reviewed by (a) one module maintainer, and (b) if available, a practitioner from a comparable context.
4. Forks are living records: update `status` (operating / partial / abandoned / reversed) honestly as reality unfolds. An `abandoned` fork with a good postmortem is a successful contribution.

## Review tiers

| Change | Review required |
|---|---|
| Typos, formatting, link fixes | 1 maintainer, any |
| Evidence additions | 1 maintainer + evidence-standards checklist |
| Legal template changes | 1 legal-drafter + 1 practitioner maintainer |
| New module (draft) | Proposal accepted + 2 maintainers |
| Maturity promotion (→ incubating / stable) | Module criteria met + steering group sign-off (see GOVERNANCE.md) |
| Country fork PR | 1 module maintainer (+1 comparable-context practitioner, best effort) |

## What we don't accept

- Advocacy content without institutional design. This is a build repo, not an opinion venue.
- Evidence laundering: citing a think-tank summary of a study instead of the study; presenting pilots as at-scale results; omitting known failed implementations of a design you're promoting.
- Ideological rebranding of contested models as settled. Contested designs are welcome *labeled as contested*, with the strongest known counter-evidence included.
- Content that would deanonymize whistleblowers or endanger in-country reformers. Maintainers may redact identifying operational detail from postmortems.

## Reviewer roster

Practitioners can join a module's reviewer roster by opening a roster issue with: what you implemented, where, in what role, and one referee. Roster membership is per-module, not global. This is deliberately lightweight — the scarce resource is your experience, not your credentials.

## Style

- Templates in plain language; drafter's notes carry the sophistication.
- Every document answers "who is the reader and what do they do next" in its first screen.
- Link, don't duplicate. One source of truth per fact; modules cross-reference via `related_modules`.
