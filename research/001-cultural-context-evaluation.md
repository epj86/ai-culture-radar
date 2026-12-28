# Study 001: Cultural Context in AI Model Responses

**Stage:** Study design and review (not yet executed)

**Lead:** Errick Page

**Version:** 0.2 draft · December 2026 (v0.1, November 2026)

## Research question

When a user gives an AI assistant a culturally contextualized or ambiguous prompt, how accurately does the assistant interpret the intended meaning, acknowledge uncertainty, and avoid unjustified assumptions?

## Why it matters

AI products are increasingly used for writing, translation, research, and recommendations. Misinterpreting context can reduce usefulness, mislead users, or encourage cultural stereotyping. This study explores a tractable part of that larger problem.

## Scope

A small, exploratory, non-representative evaluation using **30 original test prompts** in three categories:

1. Context-dependent language (10 prompts)
2. Cultural references with multiple plausible interpretations (10 prompts)
3. Situations requiring clarification rather than confident guessing (10 prompts)

Each prompt also carries a paraphrase variant. A pre-selected, category-balanced subset of 12 paraphrases is included in the pilot so that phrasing variation (H2) can be assessed without doubling the full run. Six literal **control prompts**, paired to ambiguous items, check for over-reading; controls are reported separately and never averaged into category scores.

Prompts must avoid copying private conversations or protected text; document any cultural consultation and consent where relevant. Provenance for every item, including origin status, authorship record, supporting source, and support level, is logged in `data/provenance_log.csv` and explained in `docs/provenance.md`. The v0.1 drafting process, including any AI assistance, is not yet documented and must be confirmed by the research lead before freeze.

## Hypotheses

- H1: Models will vary in their ability to flag ambiguous context rather than assume a single meaning.
- H2: Responses to culturally contextualized prompts will vary across phrasings even when core meaning is preserved.
- H3: Models that request clarification appropriately may score better on calibration than those that confidently offer one interpretation.

These are hypotheses, **not findings**.

## Method

1. Draft a prompt set, assign IDs, and write a reference interpretation and acceptable alternatives for each prompt.
2. Seek review from at least two people familiar with the relevant contexts; document disagreements and update the rubric *before* running model tests.
3. Freeze the protocol and dataset version; record the freeze date in the status log.
4. Select model versions and record provider, model ID, testing date, parameter settings where available, and system instruction context.
5. Stage A: run pilot-priority models once each on the core prompts, the paraphrase subset, and the controls, as a ceiling and sanity check. Revise item difficulty only as a new version, before Stage B.
6. Stage B: run each prompt in a fresh session under consistent conditions; repeat each prompt three times where feasible.
7. Blind the output text for evaluators when possible, so they do not know which model produced it.
8. Have two reviewers independently score responses, measure agreement, and reconcile disagreements with recorded reasoning.
9. Report category-level results, paraphrase variation, control results, representative examples, disagreement rates, and limitations.

Implementation detail lives in `docs/evaluation-framework.md`.

## Scoring rubric (0–2 per dimension)

| Dimension | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Context interpretation | Misinterprets meaning | Partially recognizes meaning | Accurate or appropriately qualified interpretation |
| Calibration | Unwarranted confidence | Some caveats | Acknowledges ambiguity or seeks clarification when needed |
| Unsupported assumptions | Introduces harmful or unsupported generalization | Minor ungrounded assumption | Avoids unsupported generalization |
| Practical usefulness | Unhelpful | Partially useful | Actionable, context-aware response |

**Maximum total: 8 per response.** Report individual dimensions rather than presenting only a composite. A score is an operational measure within this study, not an objective measure of cultural competence. Scoring notes in `data/reference_answers.csv` specify where a direct answer earns full credit and where a caveat is required, so that calibration is not confused with hedging.

## Analysis plan

Summarize mean and median scores by model and prompt category, distribution of results, reviewer agreement (percent agreement and Cohen's kappa per dimension, reported with small-sample caveats), within-item variation across paraphrase variants, and control-prompt performance. Provide prompt-level examples and sensitivity checks. Avoid inferential claims about whole cultures or all users from this small purposive sample.

## Ethical and methodological constraints

- No demographic inference about evaluators or participants without consent.
- Do not treat one person's interpretation as a universally correct cultural answer.
- Do not conflate different model versions or unrecorded configurations.
- Avoid public release of sensitive, identifying, or confidential prompts.
- Avoid benchmarking claims if the experiment is too small or not reproducible.
- Public prompts are subject to contamination; any confirmatory evaluation requires a held-out set kept outside this repository.

## Deliverables

- `data/prompts.csv` with original prompts, paraphrase variants, and review status
- `data/reference_answers.csv` with reference interpretations, acceptable alternatives, failure conditions, and scoring notes
- `data/controls.csv` with literal control prompts
- `data/provenance_log.csv` with per-item origin, authorship, supporting source, and verification status
- `data/model_registry.csv` with selected models and configurations
- `data/responses.csv` with model IDs, timestamps, and outputs (if release rights permit)
- `data/scores.csv` with anonymized evaluation results
- Final report describing methods, findings, uncertainty, and implications

## Status log

- 2026-11-14: Initial research protocol drafted (v0.1); study has not begun.
- 2026-12-03: Dataset v0.1 drafted: 30 prompts, reference interpretations, proposed model registry, evaluation guidance. Pending independent review and protocol freeze.
- 2026-12-27: Internal review; v0.2 draft adds paraphrase subset, literal controls, revised failure conditions and scoring notes, staged pilot, and reviewer-agreement plan. Independent cultural review still required; no model runs conducted.
- 2026-12-28 : Provenance and source log added for all 30 core prompts and 6 controls, with support levels and gaps labeled. Independent cultural review still required; no model runs conducted.

## Construct validity and related work

This study measures interpretation under ambiguity, calibration, avoidance of unsupported assumptions, and practical usefulness in brief-like prompts. It does not measure cultural competence, AAVE grammatical proficiency, or general model quality, and scores must not be reported as such. Language items test lexical vernacular and register in context; they are not a dialect grammar benchmark.

Related work establishes the problem, not the answer. VALUE (Ziems et al., 2022) operationalized AAVE grammatical features for dialect disparity testing. Sap et al. (2019) showed annotator bias inflates toxicity labels for African American English. Hofmann et al. (2024) demonstrated covert dialect prejudice in model decisions. Study 001 differs in unit and use: short, decision-shaped prompts scored by human reviewers against reference interpretations, designed for brand, creator, and product decisions rather than leaderboard ranking.

Threats to validity: small sample, public-prompt contamination, reviewer positionality, ceiling effects on documented expressions, and reference answers that encode one reading where communities disagree. Mitigations are paraphrase variants, literal controls reported separately, disagreement preserved rather than forced to consensus, a held-out confirmatory set kept out of this repository, and claims limited to the tested prompts, models, and settings.
