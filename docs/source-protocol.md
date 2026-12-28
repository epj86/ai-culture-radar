# Source Protocol

How this project uses publicly available cultural source material: film and series scripts, social media campaigns, creator partnerships, podcast episodes and transcripts, and public comments.

## Principle

Analyze the work, do not republish the work. Sources are publicly available, credited, and logged. Research outputs publish derived data, coding, paraphrase, and short attributed quotes. Source text, audio, and transcripts stay in private working copies and are never committed to this repository.

No permission or compensation step gates this research. Credit is mandatory and specific: writers, hosts, creators, shows, episodes, timestamps, and links.

## Eligible sources

- Published or publicly posted scripts, including awards-season scripts studios post publicly, published screenplays, and library or licensed copies.
- Public posts from official studio, streamer, network, brand, talent, and creator accounts, including disclosed partnerships and advertising.
- Public podcast episodes and publicly available transcripts, including shows hosted by Black creators.
- Public comments on public posts, analyzed in aggregate.

## Ineligible sources

- Leaked, pirated, or paywalled material obtained by circumventing access controls.
- Private accounts, private groups, direct messages, and deleted content. If a creator deletes a post, it leaves the dataset.
- Internal employer or client material, including campaigns the research lead worked on professionally. Public case studies and award entries are eligible; internal decks and metrics are not.
- Voiceprints, voice cloning, and likeness use of any host, guest, creator, or performer. This project studies language and marketing, never voices as data.

## Use rules by source type

### Scripts

- Code language, do not reproduce it: register, African American Vernacular English (AAVE) grammatical features, code-switching by character and setting, forms of address, humor structure, and who receives vernacular versus standardized English.
- Quote sparingly to support a specific analytical point, with title, writer credit, and page or scene reference.
- Publish scene-level tags, feature counts, and paraphrased examples so others can verify against their own lawful copy.

### Campaigns and creator partnerships

- Record URL, date, account, disclosure status, and campaign phase for every post.
- Code what is observable: message, vernacular use, who is centered, format, call to action, and partnership structure such as paid post, premiere access, product seeding, or ambassador role.
- Label partnership terms verified, reported, or inferred. Do not state contract terms or compensation that cannot be verified.
- Use official APIs or manual coding of public posts. No bulk scraping against platform terms, no circumventing logins or rate limits.

### Podcasts and transcripts

- Working transcripts are private analysis copies, whether publicly provided or generated from lawfully accessed audio. Full transcripts are never published.
- Quote short passages with show, host, episode, and timestamp. Code exchanges in context, not isolated lines: who said it, to whom, in response to what.
- Guests are coded for language patterns, not mined for sensitive personal disclosures. Health, family, trauma, and financial disclosures are not data points and are not quoted out of context.
- Human-verify every quoted or coded segment against the audio. Auto-transcription mishears AAVE at higher rates and struggles with overlapping conversation, so transcript source, corrections, and observed error patterns are logged per episode. Transcription accuracy is reported as a finding, not hidden as a flaw.

### Comments and sentiment

- Aggregate only: sentiment distributions, themes, and coded categories. No dataset of identifiable commenters, no handles, no verbatim comment dumps.
- Paraphrase examples. Public figures and brand accounts may be quoted briefly; everyday commenters are anonymous by default.
- Sample transparently: posts included, date window, comment count, spam and bot handling, and who or what coded sentiment.
- Human-code a validation sample and report the gap between human and model sentiment, because sentiment models misread AAVE in documented ways.
- No demographic inference about commenters. Audience identity questions require consented panels or surveys, not profile guessing.

## Credit and provenance

Every source enters the source log (`templates/source-log.csv`) before analysis, with creator credit, URL, publication and access dates, source type, and verification status. Outputs name writers' rooms, hosts, producers, and creators, not only titles and studios.

## Corrections

Rights holders, creators, and readers can request correction or removal of quoted material through a repository issue. Requests are reviewed and answered, and corrections are recorded in the relevant document's status log.

## Status

Adopted December 28, 2026, for Study 002 and future source-driven studies. Study 001 uses original synthetic prompts and is governed by `docs/provenance.md`.
