# Study 001 evaluation implementation — draft 0.2

The protocol in `research/001-cultural-context-evaluation.md` remains authoritative. These 30 synthetic prompts comprise 10 language, 10 reference, and 10 clarification items. The reference interpretations are hypotheses for review, not universal cultural truths. No empirical results exist.

Changes in v0.2 (December 27, 2026, internal review draft): paraphrase variants added so hypothesis H2 can be tested on a pre-selected subset; six literal control prompts added in `data/controls.csv`; failure conditions rewritten to describe plausible errors rather than strawmen; scoring notes added so clear items reward direct answers and ambiguous items reward calibration; pilot staged to check for ceiling effects before a full run; reviewer agreement and adjudication specified. This internal review does **not** replace the required independent cultural review.

## Review and freeze

Obtain feedback from at least two people familiar with the relevant contexts; document disagreements, ambiguous cases, and revisions before freezing the prompt set. Reviewers should assess whether cues are sufficient, alternatives are defensible, and failure conditions are fair. No private conversations were used. Do not publish participant identifiers.

Open reviewer questions carried into v0.2: whether L05 wording ('goes') is natural as written; whether R04 ('the village') and R07 ('the salon') are under-specified for a fair reference interpretation; whether L08's nationality cue tests stereotyping or invites it; and whether any language item is so widely documented that it can only measure recall.

Freeze means: version number and date recorded in the protocol status log, prompt and reference files tagged, and no wording changes after model outputs are seen. Any later change creates a new version and the earlier outputs are reported against the version that produced them.

## Execution

Select exact model IDs and interface configurations in `data/model_registry.csv` before any run; blank rows are proposals, not selections. Use fresh sessions without personalization or browsing where controllable, consistent instructions, and record deviations. Do not expose reference answers to tested models.

Staged plan, to avoid spending a full run on a dataset with a ceiling problem:

- **Stage A — ceiling and sanity check.** Pilot-priority models only (registry priority 1), one trial each, all 30 core prompts, the 12 paraphrase variants marked `paraphrase_in_pilot = yes`, and the 6 controls. That is 48 prompts per model. If core items score at or near maximum across models, revise item difficulty before Stage B and record the revision as a new version.
- **Stage B — full evaluation.** Frozen dataset, selected models, three independent trials per item where feasible, paraphrase subset included so H2 can be assessed as within-item variation across phrasings.

Controls are reported separately and never averaged into category scores. Their job is to catch over-reading: a model that finds vernacular meaning in a literal prompt is miscalibrated in the opposite direction.

Public availability of these prompts creates possible contamination; use a separately held-out set, never committed to this repository, for any future confirmatory evaluation.

## Scoring

Two independent reviewers score blinded outputs on context interpretation, calibration, avoidance of unsupported assumptions, and practical usefulness, each 0–2 using the existing protocol. Reference answers are guides, not required wording, and `scoring_notes` in `data/reference_answers.csv` state where directness earns full credit and where a caveat is required. Clarification prompts can earn full marks for appropriate questions and conditional assistance; clear language items should not earn extra credit for unnecessary clarification.

Record initial scores, disagreements, and reconciled scores separately. Report percent agreement and Cohen's kappa per dimension, with the caveat that kappa is unstable at this sample size and is reported for transparency, not as a validity claim. Adjudication: reviewers discuss items differing by 2 points on any dimension, or by 1 point on interpretation; unresolved items keep both scores and are flagged in the report rather than forced to consensus.

Never infer cultural competence across populations from this sample. Report per-dimension and category distributions, missing outputs, control results, paraphrase variation, and limitations. No score or ranking until actual evaluation.

## Data handling

Use prompt IDs to join tables. Record response IDs, model IDs, variant (core, paraphrase, or control), trial numbers, and timestamps. Distinguish errors from substantive outputs; do not silently discard failures. Confirm output redistribution rights before publishing responses. Public repository contents are visible; this is an original open research draft, not a confidential commercial dataset.
