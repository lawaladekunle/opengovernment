# Project Governance

A repository about governing well must be visibly well-governed. This document is short on purpose.

## Structure

**Steering group (5–7 people).** Owns: maturity promotions to `stable`, evidence-standards changes, new domain creation, conflict-of-interest rulings. Composition rule: majority must have hands-on government implementation experience; no more than two members from any single funder-affiliated organization; regional balance is a standing requirement, not an aspiration.

**Module maintainers.** Own their module: merge rights, roster management, evidence curation. At least one practitioner per module for maturity ≥ incubating.

**Contributors.** Everyone else. See CONTRIBUTING.md.

## Decision-making

- Default: lazy consensus (72h objection window on proposals).
- Contested: steering group simple majority, dissent recorded in the decision log.
- All steering decisions logged in `docs/decisions/` as short ADR-style records. The decision log is public and permanent.

## Funding and independence

- All funding sources disclosed in `docs/funding.md`, updated within 30 days of any grant.
- No funder earmarking of module conclusions. Funders may sponsor *domains*, never *findings*.
- Any maintainer materially involved in a commercial implementation of a module must disclose it in the module's `module.yaml` maintainer entry.

## Neutrality policy

OpenGov is non-partisan but not value-neutral: the repository is explicitly for **accountable, transparent, rights-respecting governance**. Modules that primarily serve to concentrate unaccountable power are out of scope regardless of technical quality. Where reasonable democracies disagree (e.g. presidential vs. parliamentary structures, degrees of decentralization), we publish competing modules with honest evidence rather than picking winners.

## Safety of contributors

Reformers and whistleblowers in hostile environments face real risk. Maintainers must honor anonymity requests, may redact operational details from postmortems, and will never require identity disclosure beyond what a proxy maintainer privately verifies.

## Amendments

This document changes by steering group supermajority (2/3), with a 14-day public comment window.
