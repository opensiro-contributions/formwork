# Optional bounded delegation for external skill revision selection

## Proposal in the project's own terms

Could Formwork support an optional project-role delegation to choose an already-vetted external skill revision within one human-approved brief?

**What exists today:** [Skill import and updates](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/bring-a-skill.md) document manual selection, pinned copies, license and provenance records, and role regeneration. [Project roles](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/roles/HOW-TO-ADD-A-ROLE.md) are developer-composable.
**What may be missing:** An explicit supported delegation of the decision to adopt or retain a skill revision affecting later briefs. The [core rule](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/rules/core.md#L29-L44) permits reversible choices but reserves decisions; the [director](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/roles/method/director.md#L16-L28) proposes rather than decides.
**Closest existing project-native solution:** Use the manual update recipe and a project role to compare candidates. Comparing or staging alone does not establish delegated adaptation authority.
**Existing discussion:** None found in bounded all-state original Issue/PR lists and publication-history search on 2026-12-03; Discussions disabled. Not exhaustive historical coverage.

## How we reached this proposal — Opensiro VSM assessment

Opensiro studies organizational functions and decision ownership using the Viable System Model (VSM), not a quality, safety or maturity score.

**Historical assessment:** [Accepted assessment](https://github.com/opensiro/vsm-harness-index/blob/3c8cf89217a36b73e4c1a381c03354474b0e957d/assessments/fo/formwork.md), Index commit 3c8cf89217a36b73e4c1a381c03354474b0e957d, assessment blob f6746dcc1a803a26fd957459f0c25eaaa065c023, reviewed 2026-12-02 at original ref 11cf438ccad29a5f4f64e575552bcec3dd34e61f; Profile 0.2.4 / Skills Methodology 0.3.8. [Same-ref re-review](https://github.com/opensiro/vsm-harness-index/pull/3734) retained S4=P.
**Boundary:** One installed Formwork project on Claude Code, including optional operations pack; excludes kit maintainer governance and dogfood.
**Current original HEAD:** [11cf438ccad29a5f4f64e575552bcec3dd34e61f](https://github.com/makariim/formwork/commit/11cf438ccad29a5f4f64e575552bcec3dd34e61f), observed 2026-12-03.

| Key | Organizational function | Historical state | Evidence or limitation |
| --- | --- | --- | --- |
| **S1 · Operations** | Doing work | A | [Role implementation and checks](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/FORMWORK.md) |
| **S2 · Coordination** | Avoiding interference | C | [Lead and disjoint lanes](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/roles/method/lead.md) |
| **S3 · Current management** | Supervising work and resources | C(P) | [Operations pack](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/operations/README.md) |
| **S3* · Independent audit** | Checking operational evidence | C | [Review and refutation](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/roles/method/lead.md#L239-L260) |
| **S4 · Future adaptation** | Changing later operational capability | P | [Human-selected skill updates](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/bring-a-skill.md#L101-L111) |
| **S5 · Identity and policy** | Owning direction and ultimate authority | P | [Human decisions](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/roles/method/director.md#L16-L28) |

In Opensiro's Skills notation, `A` is agent-owned closure; `C` is a function-specific developer-composable autonomous construction path; `P` is established parent-governed closure without established A/C autonomy. `A(P)` and `C(P)` add a distinct parent mode. `—` means no material first-party path evidenced at the reviewed boundary; `?` means insufficient evidence. These are ownership arrangements, not ranks.

## Why this particular construction?

**Whole-repository prioritization:** Reuse current operational, coordination, management and review paths; preserve human direction. S4 has a concrete prospective skill lifecycle. Maintainer preference: NOT_STATED.
**Construction hypothesis:** S4=P -> S4=C(P), a proposed future classification if both modes are supported and operationally closed, not a shipped feature or new Index grade. The new developer-composable C mode would coexist with the existing human-owned P mode: the human decides whether and which revision to adopt, updates pinned files and provenance, and regenerates roles/checks so the skill is bound to subsequent work. [Manual update and binding recipe](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/bring-a-skill.md#L63-L111). This is preservation of an existing mode, not a second feature.
**Native building blocks:** Project-role generation, skill binding, UPSTREAM.md, existing brief/report and review/check workflow. The [skill-provenance check](https://github.com/makariim/formwork/blob/11cf438ccad29a5f4f64e575552bcec3dd34e61f/formwork/check/checks/skill-provenance#L6-L26) verifies local recorded hashes, not upstream truth, compatibility or licensing applicability.
**Minimal proposed addition:** An opt-in adaptation authority contract for a developer-composed project role: allow it to choose update, retain or abstain among explicitly permitted pinned candidates, and bind the chosen outcome to a checked effect and return receipt. Reuse existing machinery rather than add a general controller.
**Scope exclusions:** No arbitrary skill installation, new scheduler, expanded role tools, policy edits, or continuation past STOP. The human approves the envelope and starts each new brief; manual selection remains the default.

## Proposed approach and validation

1. A human-approved adaptation brief specifies candidates, permitted files, scope, license constraints and expiry or revocation; the project role chooses among permitted alternatives based on evidence.
2. Stage and independently review permitted files and compatibility. Use existing provenance records, role generation and checks to apply only the selected pinned revision or retain the baseline. Record the actual bound revision or rollback and return evidence to current project control. The next human-approved brief can use the resulting skill.
3. Proposed offline acceptance fixtures: changed compatibility evidence leads to update or retain; stale base, revoked authority, ambiguous license, extra unreviewed files or failed checks leave the baseline intact. Confirm later role binding. With delegation disabled, independently verify that a human-selected pinned revision still reaches later role binding through the existing manual recipe and checks. Native tests NOT_RUN.

**Hypothesized benefit:** Fewer repeated human revision choices in a tightly bounded adaptation brief; not measured or evidence of demand.
**How to falsify:** An existing supported composition already provides the same decision ownership and return, or the proposal still requires human per-revision selection, fails to affect subsequent binding, violates reserved decisions, removes the existing parent-governed update path, or adds unjustified complexity.
**Cost status:** NOT_MEASURED. Compare the same native manual and delegated fixtures before asserting savings.

## Feedback requested

Would this narrowly scoped delegation fit Formwork's distinction between choices and decisions? Is there an existing supported way to achieve it without modifying the kit? Would a smaller change, or keeping the current human-owned approach, be preferable? Corrections to the assessment are welcome. Maintainers alone decide product fit.

## Three independent ways to participate

- Improve the native construction if maintainers want it.
- Challenge the open VSM specification or assessment mapping.
- Explore a legally permitted experimental fork without expecting Formwork to adopt the proposal.

## Research attribution and AI disclosure

[Opensiro Upstream](https://github.com/opensiro/upstream) · [VSM Profile](https://github.com/opensiro/vsm-harness-profile/blob/main/PROFILE.md) · [Skills Methodology](https://github.com/opensiro/vsm-harness-skills/blob/main/skills/assess-vsm-harness/references/autonomy-states.md) · [VSM Index](https://github.com/opensiro/vsm-harness-index)

**AI involvement:** AI-assisted research and drafting. No independent secondary semantic assessment, live integration test, maintainer endorsement, implemented constructor or measured improvement is claimed.
