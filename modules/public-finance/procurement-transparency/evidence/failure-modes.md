# Failure Modes: Procurement Transparency

Blameless, mechanism-level. Each entry: pattern → mechanism → early-warning signs → design counter.

## FM-1: Quiet strangulation
**Pattern.** Law passes, platform launches, ribbon is cut — then agencies gradually stop publishing, or publish only low-value contracts.
**Mechanism.** No personal cost to non-publication; procurement officers' discretion is worth more to them than compliance.
**Early warnings.** Publication rate by agency trends down after month 6; high-value contracts disproportionately missing; "technical difficulties" tickets pile up.
**Design counter.** Non-publication is a procurement-law violation with personal liability for the accounting officer; payment systems refuse to disburse against contracts without a published OCDS record (the "no publish, no pay" interlock — the single highest-leverage clause in the model law).

## FM-2: Garbage-in compliance
**Pattern.** Publication rates look great; the data is unusable — wrong categories, lumped line items, scanned PDFs of handwritten forms uploaded as "open data."
**Mechanism.** Compliance is measured by volume, not usability; malicious compliance is cheap.
**Early warnings.** Red-flag analytics return near-zero hits (real data always has anomalies); field-level completeness stats diverge from record counts.
**Design counter.** Statute references the data standard by name with field-level minimums; automated validation gates publication; completeness scores published per-agency (league tables shame effectively).

## FM-3: Disclosure without teeth
**Pattern.** Excellent data, active monitoring, documented red flags — no prosecutions, no debarments, nothing changes. Public cynicism deepens; the reform is discredited as theater.
**Mechanism.** The transparency layer was built without the enforcement interlock; investigative and prosecutorial institutions were never brought in.
**Early warnings.** Complaints-to-sanctions conversion ratio near zero after year 1.
**Design counter.** Complaints mechanism has statutory deadlines and automatic escalation; debarment is administrative (doesn't wait for criminal conviction); pair with `audit-institution-independence` module. Honest note: this counter is only partial — if the entire justice chain is captured, this module alone cannot fix that, and the README says so.

## FM-4: Donor-driven orphaning
**Pattern.** Built under a donor program, runs beautifully for the program's duration, dies within 24 months of the program closing.
**Mechanism.** Operating costs and key staff sat in the project budget, not the state budget; no domestic constituency was built.
**Early warnings.** Platform team paid via project top-ups; no budget line item by year 2.
**Design counter.** Sequencing plan requires a domestic budget line by month 12 as a promotion gate; civil-society monitoring layer creates a constituency that screams when the system degrades.

## FM-5: Platform-first sequencing in tier-1 capacity
**Pattern.** A sophisticated e-procurement platform is procured (ironically, often opaquely) before agencies can operate it. Officers route around it; a parallel paper process persists; the platform becomes a fiction layer.
**Mechanism.** Reform designed for the capacity the country wishes it had.
**Early warnings.** Training completion <50% at launch; emergency/exception procurement share climbing.
**Design counter.** Tier-1 variant mandates disclosure of the existing paper process first (scan-and-publish with structured summaries), platform second. Ugly and effective beats elegant and fictional.

## FM-6: Reversal at transition
**Pattern.** New government inherits the system and defunds, "upgrades," or legally guts it — especially if the reform is branded to the previous administration.
**Mechanism.** The reform was a person, not an institution.
**Early warnings.** System branded around a minister's name; no cross-party legislative buy-in at enactment.
**Design counter.** Enact by statute, not decree, wherever the window allows; embed the data standard in law rather than regulation; internationalize the commitment (OGP action plans raise reversal costs); build the civil-society layer as the continuity mechanism.

---
*Contribute a postmortem: `.github/ISSUE_TEMPLATE/failure-postmortem.md`. Anonymous submission via maintainer proxy is supported.*
