# AI & Culture Intelligence Radar

**Independent applied research on how AI systems read Black American and creator culture.**

Led by **Errick Page**, a social and creator strategy leader with 10+ years across global agencies, entertainment, and creator partnerships.

By **culture**, this project means the lived, shared system through which a community signals meaning: vernacular language and register, references, rituals, aesthetics, humor, and norms of belonging, approval, and criticism. The focus is **Black American popular and creator culture**, meaning the vernacular, music, style, gathering traditions, and online vernacular that set the tone for platforms and campaigns, plus the adjacent cultures it constantly exchanges with, including Latino, Caribbean, queer ballroom, and youth internet culture. Not culture as a demographic label, and not a single story about any community: meaning that depends on context, and changes when context is stripped away. Language here means vernacular language and register, including African American Vernacular English (AAVE), a rule-governed variety with its own grammar and norms, not slang as ephemeral vocabulary.

This project documents, in public, how AI systems interpret that context, and what that means for the brands, creators, and audiences who rely on them. Each study publishes its protocol before testing, versions its datasets, separates verified observations from interpretation and hypothesis, and reports limitations alongside findings.

**Status:** Public research project · Study 001 in design and review, Study 002 in design · no empirical findings published yet
**Focus:** Black American and creator culture, model evaluation, consumer trust, and business implications
**Last updated:** December 28, 2026

## Who this is for, and why it matters

This work is for the people who act on cultural signals for a living: **brand and agency strategists, social and creator teams, and the AI product and evaluation teams** whose systems now write, summarize, recommend, and moderate at scale.

They need it because the decisions are expensive and the errors are public. A model, or a team, that misreads vernacular as sentiment, treats acknowledgment as agreement, borrows a reference without its history, or calls a collaboration backlash from a handful of comments will misprice creators, misjudge audiences, waste spend, and damage trust with the very communities whose culture creates the value. As AI moves into briefs, listening tools, and customer-facing copy, those misreadings stop being one person's mistake and become a system repeating itself.

The value is practical: better creator and campaign decisions, earlier warning on appropriation and backlash risk, AI outputs that can be trusted in front of real audiences, and credit and compensation reaching the people who originate the culture brands borrow from.

## Current studies

**Study 001: Can AI models interpret cultural context without overgeneralizing?**

A small, exploratory evaluation of how models handle Black American vernacular and adjacent cultural references with multiple plausible interpretations, and marketing briefs where clarification is more appropriate than a confident guess. The 30-prompt dataset (v0.2) is drafted with paraphrase variants, literal controls, reference interpretations, and failure conditions. Independent cultural review and protocol freeze come before any model testing. No model runs or findings yet.

Read the [research protocol](research/001-cultural-context-evaluation.md).

**Study 002: Script to Social.** Does the marketing speak the same language as the work, who is paid to carry it, and does the audience hear itself or hear a translation? A source-driven study of Black film, series, and podcast culture across four layers: language of the work, language of the social marketing, creator partnership structure, and audience sentiment. Sources are publicly available and credited under the [source protocol](docs/source-protocol.md). Pilot corpus design only; no coding or findings yet.

Read the [study design](research/002-script-to-social.md).

## Research question

How do emerging AI systems interpret Black American and creator culture, shape human behavior, and affect the ways people create, work, and make decisions?

## What this project does

This repository is a working research practice, not a collection of automated headlines. It provides a transparent, repeatable framework for monitoring AI developments and conducting small applied studies that translate evidence into clear, decision-useful research.

What you will find here, as each study progresses:

- **Protocols published before testing**: research questions, hypotheses, methods, and limitations stated up front
- **Versioned datasets**: original prompts with reference interpretations, acceptable alternatives, and failure conditions
- **Evaluation design**: scoring rubrics, model registries, and blinded review procedures
- **Research briefs**: findings, counterexamples, and business and product implications, with sources recorded

Each edition separates **verified observations**, **interpretations**, and **hypotheses that require testing**.

## Research tracks

1. **AI adoption and behavior:** Who uses AI, for what purpose, and why?
2. **Cultural context and model evaluation:** How reliably do AI systems interpret Black American vernacular, adjacent cultural references, and ambiguous briefs?
3. **Work and opportunity:** How are AI tools changing tasks, skills, and access?
4. **Creative ecosystems and business:** How do AI products affect creators, brands, and audiences?

## Repository structure

- [`research/001-cultural-context-evaluation.md`](research/001-cultural-context-evaluation.md): first study protocol, including questions, measures, and limitations
- [`research/002-script-to-social.md`](research/002-script-to-social.md): second study design, scripts to campaigns to creator partnerships to audience sentiment
- [`docs/source-protocol.md`](docs/source-protocol.md): how publicly available scripts, campaigns, partnerships, podcast transcripts, and comments are used and credited
- [`docs/why-this-matters.md`](docs/why-this-matters.md): how this research connects to agencies, cultural moments, and AI systems, and who benefits
- [`docs/methodology.md`](docs/methodology.md): research standards, evidence classifications, and confidence labels
- [`docs/roadmap.md`](docs/roadmap.md): staged project plan
- [`data/README.md`](data/README.md): data standards and privacy guidance
- [`templates/research-brief.md`](templates/research-brief.md): reusable research publication template
- [`templates/source-log.csv`](templates/source-log.csv): evidence and citation tracking template

## Research standards

- Record source URLs, publication dates, access dates, and limitations.
- Distinguish primary evidence from commentary and market speculation.
- Predefine evaluation criteria before testing.
- Report failures, inconclusive findings, and counterexamples.
- Do not collect identifiable user responses or restricted materials without appropriate permission.
- Do not publish client-confidential or proprietary work.

## How to use

Begin with [`docs/roadmap.md`](docs/roadmap.md), then use the research brief and source log templates for each new investigation. To propose a study or correction, open a GitHub Issue.

## About the research lead

Errick Page studies how technology, Black American and creator culture, and consumer behavior shape each other. His work spans social and creator strategy for global brands and entertainment properties, and applied research on how AI systems read, and misread, the cultural signals those audiences send.

New York City · [LinkedIn](https://linkedin.com/in/errickpage)

## License

Research text and templates are available under [CC BY 4.0](LICENSE). Third-party materials remain subject to their original rights.
