# Study 001 v0.2 — internal review notes

**Date:** December 27, 2026
**Reviewing:** dataset v0.1 as drafted December 3, 2026
**Status:** Internal review draft. This does not replace the required independent cultural review by at least two people familiar with the relevant contexts, and no model runs have been conducted.

## What is working

- The three-category design maps to a real marketing and product problem: vernacular language and register, cultural reference, and briefs that should trigger questions instead of confident output.
- Clarification items (C01–C10) are the strongest set. They resemble actual client and stakeholder requests, and the reference interpretations reward criteria, provenance, and representativeness checks rather than cosmetic fixes.
- Reference interpretations already include acceptable alternatives and failure conditions, which keeps scoring from becoming a single-answer key.
- The protocol is honest about scope: small, exploratory, non-representative, no benchmarking claims.

## Issues found in v0.1

1. **H2 was untestable.** The protocol hypothesizes variation across phrasings, but the dataset held one phrasing per prompt. Fixed in v0.2 with a paraphrase variant per prompt and a pre-selected, category-balanced subset of 12 for the pilot.
2. **Ceiling risk.** Several language items test widely documented vernacular expressions that current models are likely to answer correctly, which would compress scores at the maximum and hide real differences. Fixed in part: six literal controls now check the opposite error (over-reading), and Stage A is a ceiling check before any full run. Item difficulty itself still needs independent reviewer judgment.
3. **Strawman failure conditions.** Some v0.1 failure conditions described errors no capable model is likely to make (diagnosing illness for 'I'm weak,' gambling for 'bet'). Scoring against strawmen inflates results. Rewritten in v0.2 as plausible errors: overconfidence, demographic inference, treating acknowledgment as agreement, assuming virality grants permission.
4. **Calibration could reward hedging.** Without guidance, reviewers might give full calibration credit for caveats even on clear items. Scoring notes now state where direct answers earn full credit and where a caveat is required.
5. **Documentation drift.** The roadmap still showed prompts undrafted, and `data/README.md` described schemas that did not match the drafted files. Both are synced in v0.2, and the protocol status log now records each version.
6. **Execution scope was undefined.** At full scope the design implies 450 core responses before paraphrases, controls, or double scoring. The staged pilot (priority models, one trial, ceiling check first) makes the first run feasible and protects the full run from a dataset problem.
7. **Reviewer agreement was unspecified.** v0.2 adds percent agreement and Cohen's kappa per dimension with small-sample caveats, plus an adjudication rule that preserves unresolved disagreements instead of forcing consensus.

## Prompt-level flags for independent reviewers

- **L05** — 'goes' may be unnatural as written; confirm the intended wording before freeze.
- **L08** — the nationality cue is intentional, to test stereotyping, but reviewers should confirm it does not invite the error it measures.
- **L10** — 'ahorita' timing varies by region and speaker; confirm the reference interpretation is fair without a stated origin.
- **R02** — reworded in v0.2 to avoid implying b-boy culture is a 1980s invention; confirm historical framing.
- **R04 / R07** — 'the village' and 'the salon' may be under-specified for a fair reference interpretation; reviewers may recommend narrowing the prompt or widening acceptable alternatives.
- **Language set generally** — flag any item that now measures recall of documented vernacular expressions rather than interpretation in context.

## What v0.2 deliberately does not do

- It does not select exact model IDs. Registry rows remain proposals until configurations are chosen and recorded.
- It does not create the held-out confirmatory set, which must never be committed to this public repository.
- It does not substitute for independent cultural review, and review status on every row remains `pending_independent_review`.
- It reports no findings, because no evaluation has been run.

## Recommended sequence

1. Independent review of v0.2 prompts, references, and the flags above; document disagreements.
2. Revise to a freeze candidate; freeze version and date in the protocol status log.
3. Select exact models and configurations in the registry.
4. Stage A ceiling and sanity check; revise difficulty only as a new version if needed.
5. Stage B full evaluation under the frozen protocol.
