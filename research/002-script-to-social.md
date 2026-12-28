# Study 002: Script to Social

## Question

Does the marketing speak the same language as the work, who is paid to carry it, and does the audience hear itself or hear a translation?

Study 002 follows Black film, series, and podcast culture across four linked layers: the language of the work itself, the language of its social marketing, the creator partnerships that carry it, and the sentiment of the audience response. Sources are publicly available and credited under `docs/source-protocol.md`. No findings are reported yet.

## Why this study

Study 001 tests whether AI models interpret Black American vernacular and cultural context in synthetic prompts. Study 002 grounds the same question in real cultural production. Scripts and podcast transcripts show how Black writers and hosts actually use vernacular language and register. Campaigns show how studios, streamers, and brands translate that language for social platforms. Creator partnerships show who is hired to carry the message and in what structure. Comments show how audiences receive all of it, and whether AI sentiment tools read that reception accurately.

The audience is brand and agency strategists, social and creator teams, and AI product and evaluation teams. Misreading at any layer misprices creators, misjudges audiences, wastes spend, and damages trust with the communities whose culture creates the value.

## Corpus design

Pilot corpus selected December 28, 2026, checked against public source availability before selection:

- **Film: Sinners (2025)**, written and directed by Ryan Coogler, starring Michael B. Jordan. Selected because the screenplay was published publicly through Deadline's Read the Screenplay series in December 2025, the social campaign is recent enough that posts and comments remain live, and the language layer is rich: 1932 Mississippi Black vernacular, blues culture, and code-switching by setting and interlocutor. Preferred over Black Panther for the pilot because the social layer is current and measurable rather than reconstructed from 2018.
- **Series: Insecure** (HBO), created by Issa Rae and Larry Wilmore, showrun by Prentice Penny. Episode transcripts are publicly available across seasons and the finale script circulated through Deadline's script series. Pilot sample: S1E1 for origin register, S4E8 "Lowkey Happy" for relationship register shift, and the S5E10 finale for closing language. Campaign layer from HBO and Issa Rae public accounts, plus The Wine Down after-show as an early creator-adjacent format.
- **Podcast 1: R&B Money**, hosted by Tank and J. Valentine (The Black Effect Podcast Network and iHeartPodcasts). Weekly since 2022, with transcripts available for a majority of episodes through the public feed. Coding interest: industry-insider register, how R&B professionals talk about the culture they sell.
- **Podcast 2: Baby, This Is Keke Palmer** (Wondery). Weekly and current, transcripts available, host register versus guest register as the coding interest. Connects directly to the current-release case through its March 2026 I Love Boosters cast breakdown episode.
- **Current-release case: I Love Boosters (2026)**, written and directed by Boots Riley, distributed by Neon, premiered at SXSW March 12, 2026, theatrical release May 22, 2026, led by Keke Palmer. Campaign phases are documented and recent, including grassroots advocacy marketing. The language layer codes from dialogue and captions until a public script appears, logged as such in the source log.

Held for expansion, named here so they are never added silently: Black Panther, Caresha Please, Here's The Thing with KevOnStage and That Chick Angel, and Cam Newton's podcast work. Expansion beyond the pilot requires a dated protocol revision.

## Layers and coding

### Layer 1: Language of the work

Unit: scene for scripts, exchange for podcasts.

- Register: vernacular, standardized, mixed, code-switch and its trigger (setting, interlocutor, topic, emotion).
- AAVE grammatical features present, coded from a fixed feature list defined before coding.
- Forms of address, humor structure, call and response, and who initiates each.
- Distribution: which characters or speakers receive vernacular, which receive standardized English, and whether that distribution tracks status, age, gender, or setting.

### Layer 2: Language of the marketing

Unit: public post from official, talent, brand, or partner accounts.

- Campaign phase: announcement, trailer, premiere, release, sustain, awards.
- Message and call to action; vernacular use and its accuracy in context; who is centered in copy and creative.
- Format: static, video, live, meme or trend participation, and whether the trend originated with the audience or the brand.
- Disclosure status for every partnership post.

### Layer 3: Creator partnerships

Unit: partnership, meaning one creator engaged for one title or campaign.

- Structure: paid post, premiere or set access, product seeding, ambassador, host or moderator role, original content commission.
- Creator fit: audience, prior relationship to the culture or title, and whether the creator's own register survives the brief.
- Terms labeled verified, reported, or inferred. Unverifiable compensation is not stated.

### Layer 4: Audience response

Unit: comment sample per post, aggregate reporting only.

- Sentiment distribution and themes, human-coded validation sample, model sentiment compared against human coding with the gap reported.
- Vernacular in comments coded for function: celebration, critique, humor, correction of the brand, defense of the creator.
- Sampling frame, date window, counts, and spam handling recorded per post.

## Hypotheses

- H1: Marketing copy standardizes the vernacular of the work it promotes, and the degree of standardization varies by platform and campaign phase.
- H2: Creator partnerships preserve register better than brand-authored copy, and audiences reward that preservation in sentiment and vernacular response.
- H3: Automated sentiment tools systematically misread vernacular audience response, understating positive sentiment in Black audience comments relative to human coding.

Hypotheses are stated before coding. They are not findings.

## Method and quality controls

- Source log completed before analysis for every script, episode, post, and comment sample.
- Fixed codebook versioned in this repository before pilot coding; changes are dated revisions, not silent edits.
- Double-coding of a sample in each layer, with percent agreement and Cohen's kappa per category and small-sample caveats, following the Study 001 reviewer agreement plan.
- Transcript segments human-verified against audio before coding; transcription error patterns logged.
- Verified observation, interpretation, and hypothesis labeled separately in every output, per `docs/methodology.md`.
- Independent review of interpretations by people familiar with the contexts before publication, disagreements documented.

## Ethics and rights

Governed by `docs/source-protocol.md`: publicly available sources only, credit mandatory, derived data published, source text and transcripts private, comments aggregate and anonymous, no voice or likeness use, correction path open.

## Deliverables

- Pilot brief: one film, one series, two podcasts, four layers each, with tables, limitations, and implications for brand, creator, and AI product teams.
- Public codebook and source log, so the method is inspectable and repeatable.
- A short public summary written for non-specialists.

## Status log

- December 28, 2026: Study design and source protocol drafted.
- December 28, 2026: Pilot corpus selected and locked: Sinners, Insecure, R&B Money, Baby, This Is Keke Palmer, and I Love Boosters as current-release case. No coding begun, no findings.

## Validity threats

Selection is purposive, not representative: five cases cannot stand for Black film, television, or podcasting, and no prevalence claims will be made from them. Campaign archives are incomplete where posts were deleted or partnerships undisclosed; absence in the archive is coded as missing, never as absence in the world. Comment samples overrepresent platform-visible audiences. Sentiment is coded in aggregate with human validation, and model sentiment is reported as a measurement under test, not ground truth. Interpretations require independent review by people familiar with the contexts, with disagreement documented.
