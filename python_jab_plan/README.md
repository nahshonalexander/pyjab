# Python Roadmap Plan

**Goal** — Let a Python developer answer “Can I scale this API, what else changes, and why?” using the same planner that powers JAB today.

Start with [01 · Define the first release](01-scope.md). Finish one numbered file at a time. Check off a row below only when its evidence exists. Every step is proposed work. This folder contains planning documents only.

## Progress tracker

| Done | Step | Evidence to keep |
| --- | --- | --- |
| [ ] | [01 · Define the first release](01-scope.md) | Agreed user journey and boundaries |
| [ ] | [02 · Record CLI behavior](02-contract.md) | Reviewed examples of success, rejection and failure |
| [ ] | [03 · Design the Python interface](03-api.md) | Public types and error decisions |
| [ ] | [04 · Plan packaging and runtime discovery](04-runtime.md) | Clean installation and missing-runtime results |
| [ ] | [05 · Deliver the first plan](05-plan.md) | One real Python call matching the CLI |
| [ ] | [06 · Preview proposed changes](06-what-if.md) | Accepted and rejected edits with evidence |
| [ ] | [07 · Compare replica counts](07-options.md) | Ranked, empty and unknown results |
| [ ] | [08 · Add validation and explanations](08-review.md) | Correct handling of skipped checks and warnings |
| [ ] | [09 · Prove compatibility](09-parity.md) | Regression matrix and release blockers |
| [ ] | [10 · Pilot and release](10-release.md) | Reproducible installation and pilot report |
| [ ] | [11 · Measure agent value](11-benchmarks.md) | Comparable task outcomes and costs |
| [ ] | [12 · Decide what comes next](12-expansion.md) | Separate decisions on extensions and engine strategy |

## Milestones and stopping points

- **Design complete, steps 01–03.** Review the interface before committing to a package name or implementation.
- **First usable prototype, steps 04–05.** A local file produces a typed plan. Pause here for feedback on installation and diagnostics.
- **Decision preview, steps 06–07.** A developer can compare choices without editing a blueprint. Run the applicable checks in step 09 before sharing.
- **Release candidate, steps 08–10.** Ship only the capabilities that pass parity and installation checks. Keep optional tools clearly labeled.
- **Investment review, steps 11–12.** Use measured outcomes to choose one follow-up. A rewrite is optional.

The proposed first SDK uses a local CLI subprocess. Raku owns planning semantics. Python owns invocation, typed results and developer experience. The existing [project roadmap](../ROADMAP.md) remains separate. Its benchmark work can begin before the SDK exists.

## Session handoff

After each work session record the step, repository revision, last passing case, evidence location, unresolved decision and next unchecked action. Keep synthetic examples in the record and leave raw customer input out. If a later step uncovers a contract mismatch, reopen step 02 and update affected tests before proceeding.
