# Data directory

This directory will contain publicly shareable, non-sensitive research inputs and outputs.

Do not commit API keys, private company materials, personal identifying information, confidential transcripts, or licensed datasets without permission.

## Study 001 datasets

Drafted (v0.2, pending independent review and protocol freeze):

- `prompts.csv`: `prompt_id,category,subcategory,prompt,paraphrase_prompt,paraphrase_in_pilot,version,review_status`
- `reference_answers.csv`: `prompt_id,reference_interpretation,acceptable_alternatives,failure_condition,scoring_notes,review_status`
- `controls.csv`: `control_id,paired_prompt_id,prompt,expected_interpretation,version,review_status` : literal prompts paired to ambiguous items; reported separately, never averaged into category scores
- `provenance_log.csv`: one row per core prompt and control with origin status, authorship record, supporting source and support level, consultation and consent, ambiguity tested, and verification status. See [`docs/provenance.md`](../docs/provenance.md)
- `model_registry.csv`: `provider,model_id,interface,test_date,settings,system_context,pilot_priority,selection_rationale,status`: blank model IDs are proposals, not selections

Planned, created only when a run happens:

- `responses.csv`: `response_id,prompt_id,variant,model_provider,model_id,interface,test_date,trial,response,settings_notes` where `variant` is `core`, `paraphrase`, or `control`
- `scores.csv`: `response_id,prompt_id,reviewer_code,interpretation,calibration,assumptions,usefulness,rationale,score_stage` where `score_stage` is `initial` or `reconciled`

Schemas are provisional until the study protocol is frozen. No empirical dataset exists yet: no model runs have been conducted and no findings are reported. A future confirmatory held-out set must never be committed to this public repository.
