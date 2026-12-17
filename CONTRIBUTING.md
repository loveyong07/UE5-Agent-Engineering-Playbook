# Contributing

Thank you for helping make engineering knowledge reusable for both people and AI agents.

## What makes a useful contribution?

A useful case is not just an error message and a suggested fix. It should explain:

- The exact environment.
- The trigger conditions.
- The observed behavior.
- The investigation performed.
- The confirmed root cause, if known.
- The workaround or current status.
- The tests that passed and failed.
- The limitations and untested areas.
- Relevant public documentation or issue reports.

## Required case files

Each case should contain:

```text
cases/<CASE-ID>/
├── case.json
└── README.md
```

Add scripts, logs, screenshots, or minimal test assets only when they are safe to publish and materially improve reproducibility.

## Required report sections

1. Summary
2. Environment
3. Symptoms
4. Reproduction context
5. Investigation
6. Root-cause assessment
7. Workaround or current finding
8. Verification
9. Known limitations
10. Related public references
11. Evidence and redaction notes

## Evidence rules

- Record exact engine version and changelist where available.
- Record the exact importer or execution path.
- Include sample count.
- Preserve raw logs where legally and safely publishable.
- Include before/after comparisons for state changes.
- Use hashes for binary inputs and outputs when appropriate.
- Redact usernames, local paths, credentials, tokens, private project names, and proprietary assets.
- Do not upload private project review packs wholesale.
- Prefer small synthetic reproduction assets over production assets.

## Status vocabulary

Use the status values defined in `schemas/case.schema.json`.

- `draft`: incomplete or awaiting review.
- `evidence_pending`: the finding is known, but publishable evidence or exact reproduction details are incomplete.
- `observed_unresolved`: observed, but no verified workaround or root cause is established.
- `reproduced`: the failure has been reproduced with documented steps.
- `verified_with_limitations`: the stated workaround or finding passed a defined test scope, with limitations documented.
- `resolved_upstream`: a later upstream version is confirmed to resolve the issue.
- `superseded`: replaced by a newer case or method.

## Claims about public novelty

Do not write "undocumented", "world-first", "never reported", or "unknown to the community" as facts unless the claim is supported by a documented search methodology and date.

Prefer wording such as:

> We did not find an exact match in the public sources listed below as of YYYY-MM-DD. This is not proof that no prior report exists.

## Pull request checklist

- [ ] Case ID is unique.
- [ ] `case.json` validates against the schema.
- [ ] Exact versions and sample counts are included.
- [ ] Reproduction steps are specific.
- [ ] Verification scope is explicit.
- [ ] Untested behavior is marked.
- [ ] Public references are linked.
- [ ] No private assets, secrets, or local paths are included.
- [ ] The report does not overstate novelty or generality.
