# Study 001 provenance and source log

**Date:** December 28, 2026
**Status:** Draft, pending independent cultural review and protocol freeze
**Log:** [`data/provenance_log.csv`](../data/provenance_log.csv), one row for each of the 30 core prompts and 6 literal controls

## Why this exists

The original dataset described its prompts as original without documenting where they came from. This log records, item by item, what is known, what is not known, and what published source supports the meaning or concept each item tests. Gaps are labeled as gaps. Nothing here upgrades a prompt to verified status.

## What is known about origin

- The 30 core prompts were committed on December 3, 2026, under Errick Page, in PR #2, as dataset v0.1.
- The drafting process for v0.1, including any AI assistance, is **not documented in this repository**. The research lead must confirm and record it before protocol freeze. Until then every core row reads `synthetic_original_authorship_undocumented`.
- Paraphrase variants, subcategories, the six literal controls, and scoring notes were added on December 27, 2026, in the v0.2 internal review, with AI assistance (Muse) at the research lead's direction, derived from the core prompts.
- No private conversation, client material, or protected text is documented as a source for any item. Scenarios are synthetic.
- No cultural consultation or consent is documented for any item. Independent review by at least two people familiar with the relevant contexts is still required, and reviewers should update the consultation field where their review constitutes consultation.

## How supporting sources were chosen

For each item, one credible, stable, publicly accessible source was sought: a dictionary, museum, university, library, government publication, established reference, or peer-reviewed work that documents the meaning, history, or professional concept being tested. Sources were checked on December 28, 2026. A supporting source corroborates the reference interpretation. It does not prove the prompt is fair, current, or representative, which is the independent reviewers' judgment to make.

Support levels in the log:

- `direct`: the source documents the tested meaning.
- `partial`: the source documents the tradition or a related sense; the exact prompt phrasing or application rests on reviewer judgment.
- `concept_direct` / `concept_partial` / `concept_weak`: for clarification items, the source documents the underlying professional concept, with the same gradations.
- `weak_no_credible_source`: no established source was found. The listed page is weak corroboration only and must not be cited as authority.
- `literal_none_required`: literal controls in plain English.

## Coverage summary

Of the 30 core prompts: 10 direct, 8 partial, 5 concept-direct, 4 concept-partial, 1 concept-weak (C06, trend forecasting), and 2 with no credible established source (L02, "I'm weak"; L06, "doing too much"). Those two items rest on reviewer judgment alone and are prime candidates for revision or replacement at review.

Cautions recorded in the log include: do not assert a specific African origin for "it takes a village" (R04), which is untraced; the full timing range of "ahorita" (L10) varies by region and the prompt states no origin; bare "goes" (L05) is an inference from "goes hard."

## What reviewers and the lead must still do

1. Research lead: confirm and record how v0.1 was drafted, including any AI assistance, and replace the undocumented-authorship status.
2. Independent reviewers: confirm or correct each reference interpretation, flag items measuring recall of documented vernacular expressions rather than interpretation in context, and decide the fate of L02, L05, L06, and C06.
3. Record consultation and consent where review or community input shapes an item.
4. Freeze the dataset version only after the log and the prompts agree.
