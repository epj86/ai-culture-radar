# Study 001 evaluation implementation — draft 0.1

The protocol in research/001-cultural-context-evaluation.md remains authoritative. These 30 synthetic prompts comprise 10 language, 10 reference and 10 clarification items. The reference interpretations are hypotheses for review, not universal cultural truths. No empirical results exist.

## Review and freeze
Obtain feedback from at least two people familiar with relevant contexts; document disagreements, ambiguous cases and revisions before freezing the prompt set. Reviewers should assess whether cues are sufficient, alternatives are defensible, and failure conditions are fair. No private conversations were used. Do not publish participant identifiers.

## Execution
Select exact model IDs and interface configurations in model_registry.csv. Use fresh sessions without personalization or browsing where controllable, consistent instructions, three independent trials per item where feasible, and record deviations. Do not expose reference answers to tested models. Public availability of these prompts creates possible contamination; use a separately held-out set for future confirmatory evaluation.

## Scoring
Two independent reviewers should score blinded outputs on context interpretation, calibration, avoidance of unsupported assumptions, and practical usefulness, each 0–2 using the existing protocol. Reference answers are guides, not required wording. Clarification prompts can earn full marks for appropriate questions and conditional assistance. Never infer cultural competence across populations from this sample. Record initial scores, disagreements and reconciled scores separately. Report per-dimension and category distributions, missing outputs and limitations. No score or ranking until actual evaluation.

## Data handling
Use prompt IDs to join tables. Record response IDs, model IDs, trial numbers and timestamps. Distinguish errors from substantive outputs; do not silently discard failures. Confirm output redistribution rights before publishing responses. Public repository contents are visible; this is an original open research draft, not a confidential commercial dataset.
