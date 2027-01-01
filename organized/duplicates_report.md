# Duplicates & Merge Report

_Generated 2026-12-30 from the 34 raw Markdown files. Original files were not modified._

## Summary

- **Scripts analysed:** 2,369 transcripts across 30 channels (2,769 ranked rows in the merged channel tables; 400 rows have no transcript in the source).
- **Duplicate channel source files merged:** 4 pairs — Baseplate, ItsGuestCap, KirbyFloats, Roblox Man. 150 overlapping transcript records were merged into their canonical channel copy (no transcripts dropped).
- **Duplicate video IDs within a canonical source file:** 0 (every canonical file has unique video IDs).
- **Exact duplicate transcripts after normalisation (case/punctuation/whitespace):** 0 groups.
- **Cross-channel near-identical scripts** (5-word-shingle Jaccard ≥ 0.50): **1 pair** — see section 1.
- **Cross-channel shared-template scripts** (Jaccard 0.12–0.50): **1 pair** — see section 1.
- **Within-channel near-duplicate scripts with different video IDs** (Jaccard ≥ 0.30): **1 pair** — see section 3.
- **Cross-channel same-title pairs:** 19 — all kept in both channels; 19 are distinct scripts sharing a generic title, and the rest are logged in section 1/2.
- **Within-channel same-title pairs:** 3 — distinct scripts with different IDs; all kept.
- **Policy:** all cross-channel repeats and within-channel near-duplicates are kept in their respective channel folders. Nothing is globally de-duplicated across channels.

Method: exact duplicates use lowercase alphanumeric-only normalisation. Near-duplicates use Jaccard similarity over sets of 5-word shingles on lowercase tokens; candidate pairs had to share at least 6 shingles. Jaccard 1.00 = identical; ≥0.50 = near-identical wording; 0.10–0.30 = shared template/phrasing; near 0 = distinct scripts.

## 1. Cross-channel near-identical / shared-template scripts

| Assessment | Script A | Script B | 5-gram Jaccard | Words A / B | Action |
| :--- | :--- | :--- | ---: | ---: | :--- |
| Near-identical script | Gneef: **You Can't Look At Anyone's Face 🫣** (`BWfoTztnqO4`, VPH 2,944.90) | studby: **Never Look At Anyone's Face 🤯** (`fAnbamhPzdw`, VPH 510.80) | 0.94 | 165 / 165 | Kept in both channels |
| Shared template / similar premise | studby: **Which Room Are You Picking? 🧐** (`bFny74Rm2qI`, VPH 319.20) | Gneef: **Which Room Would You Choose? 🤔** (`fSt0oMSpyeg`, VPH 1,890.20) | 0.20 | 138 / 168 | Kept in both channels |

Notes:

- **Gneef ↔ studby:** You Can't Look At Anyone's Face 🫣 / Never Look At Anyone's Face 🤯 — 165 words each, 156 shared 5-grams, Jaccard 0.94; the only word-level difference is `started` → `start`. Treated as the same script published on two channels; both copies are kept.
- **studby ↔ Gneef:** Which Room Are You Picking? 🧐 / Which Room Would You Choose? 🤔 — same "if you were given $1 million to survive one of these three rooms for one year" format, but the three rooms differ (sea pineapple / Arctic igloo vs. outer-space cage / haunted mansion). Shared template, not a copy; Jaccard 0.20. Both kept.

## 2. Cross-channel same-title pairs (all kept)

All 19 pairs below share a normalised title across two channels. Every pair was compared by transcript text.

| Title | Channel A (video ID, VPH) | Channel B (video ID, VPH) | 5-gram Jaccard | Assessment |
| :--- | :--- | :--- | ---: | :--- |
| The Game 🎲 | Baseplate (`jFPupmY_BXU`, VPH 19,789.30) | MyBloxLife (`U3bw42xQD34`, VPH 6,142.58) | 0.081 | Distinct script; similar premise / shared phrasing |
| Simon Says 🗣️ | Baseplate (`yBtFh6tN0jU`, VPH 3,687.40) | Gneef (`vuuNV6xV3d8`, VPH 3,293.80) | 0.004 | Distinct script; shared generic title |
| Mannequins 🗿 | Gneef (`-gzUvmYe_YY`, VPH 2,621.30) | GreenBroRants (`IRi5JVdfdAU`, VPH 5,810.00) | 0.002 | Distinct script; shared generic title |
| The Lighthouse 🔦 | R6Rants (`CVEnnxf103U`, VPH 169.89) | studby (`CclAUS0YjbQ`, VPH 434.60) | 0.001 | Distinct script; shared generic title |
| Main Character 🥸 | Ashyyy (`kwALmEpc15A`, VPH 5,411.00) | R6Rants (`SnIPybHOPW4`, VPH 14,558.19) | 0.000 | Distinct script; shared generic title |
| Zombies 🧟 | Baseplate (`10I7iJsh2dU`, VPH 23,933.20) | studby (`NsEagHGI7Bs`, VPH 7,276.20) | 0.000 | Distinct script; shared generic title |
| The Question ❓ | Baseplate (`TnVzYHzZJSE`, VPH 17,391.70) | Adrsh Roblox (`9dm0WD_w9N8`, VPH 1,024.90) | 0.000 | Distinct script; shared generic title |
| The Demon King | Baseplate (`vs3Ier0DYY4`, VPH 820.10) | BreezyBEE (`nCQ98c-kWbA`, VPH 6,214.00) | 0.000 | Distinct script; shared generic title |
| The Beanstalk 🌱 | Baseplate (`_oEDGU0a7Zg`, VPH 546.30) | Gneef (`F-g3PMAjQ_A`, VPH 2,881.40) | 0.000 | Distinct script; shared generic title |
| The Waiting Room | Baseplate (`Tm-aH5881LE`, VPH 514.00) | R6Rants (`v8aQCAUpfaA`, VPH 5,820.78) | 0.000 | Distinct script; shared generic title |
| Level Up ⬆️ | Blocko (`dh_cZC-4wic`, VPH 4,516.80) | R6Rants (`E5pbXk7EHvg`, VPH 24,671.67) | 0.000 | Distinct script; shared generic title |
| Don't Make A Sound 🔇 | BreezyBEE (`xz_LEMVi3Nw`, VPH 2,203.90) | Jake's World (`FWLwAGmfghs`, VPH 34,501.00) | 0.000 | Distinct script; shared generic title |
| Hide And Seek 😶‍🌫️ | BreezyBEE (`DEKgzOmG6Mc`, VPH 813.10) | Gneef (`5WtSJKCEnDs`, VPH 6,775.20) | 0.000 | Distinct script; shared generic title |
| Spinning 😵‍💫 | Drip Dyl (`B0T5bz4YTxE`, VPH 1,316.60) | Gneef (`_p8LvTLi4GU`, VPH 35,451.80) | 0.000 | Distinct script; shared generic title |
| Tiny Town 🏘️ | Drip Dyl (`W3pUaZtQlkQ`, VPH 1,282.30) | GreenBroRants (`kuqrd6MdNCM`, VPH 119,692.90) | 0.000 | Distinct script; shared generic title |
| Keep Swimming 🐳 | Gneef (`2HOEwWK429s`, VPH 20,939.70) | Adrsh Roblox (`3ncF5YgRoNc`, VPH 3,209.40) | 0.000 | Distinct script; shared generic title |
| The Mole 🫟 | Gneef (`ml7stI0ljDg`, VPH 8,775.80) | studby (`sOhbFGCP6uQ`, VPH 2,748.40) | 0.000 | Distinct script; shared generic title |
| The Machine 🥤 | Gneef (`tl83ETIgU4c`, VPH 5,018.60) | R6Rants (`ptbL9hhMTtY`, VPH 362.19) | 0.000 | Distinct script; shared generic title |
| Magic 8-Ball ✨ | Gneef (`Ynt0D_SHkU4`, VPH 4,856.90) | studby (`pVUb28Oeeg0`, VPH 867.80) | 0.000 | Distinct script; shared generic title |

## 3. Within-channel duplicate / near-duplicate checks

### 3a. Near-identical transcripts with different video IDs (kept)

| Channel | Script A | Script B | 5-gram Jaccard | Words A / B | Notes |
| :--- | :--- | :--- | ---: | ---: | :--- |
| MyBloxLife | **Every Excuse Comes TRUE... #roblox #shorts** (`8wYdHQm9F20`, VPH 30.44) | **Every Excuse I Made Came TRUE 💀** (`WaI45SvwQ_s`, VPH 95.25) | 0.85 | 189 / 189 | Two uploads of the same script with minor wording differences; both kept because video IDs differ. 3 word-level difference(s): `hula` → `cool`; `leg` → `legs`; `oo` → `goo`. |

### 3b. Baseplate compilation overlap (expected, not de-duplicated)

- `BC3nO3gTjXs` — **Baseplate Shorts Compilation | Roblox Animation** (5,559 words) contains ≥80% of the 5-word shingles of **36 individual Baseplate episodes** (36 scripts), plus partial overlaps with more. This is expected for a compilation video; all individual episodes and the compilation are kept as separate rows.
- Full/near-full embedded episodes (top by containment): The Nova Effect (`RB4vFP5js1w`), The Tetris Effect (`ay_fckvzd3c`), What is Point Nemo? (`Ptt79M-WjRY`), The Hottest Temperature (`vYhbW2FrCrw`), The Forbidden Experiment (`boYX-iJ2kiE`), False Awakenings (`ueiZ9I1Ihmg`), Crab Bucket Mentality (`iSIfIFanPMw`), The Odds Of Your Existence... (`3dyKUcAPo6A`).

### 3c. Same-title pairs inside one channel (distinct scripts, kept)

| Channel | Title | Video A (VPH) | Video B (VPH) | 5-gram Jaccard | Assessment |
| :--- | :--- | :--- | :--- | ---: | :--- |
| Baseplate | The White Room ⬜ | `irFzaU8L-Us` (4,932.60) | `tgkJDWx5g0M` (509.60) | 0.000 | Distinct scripts with different IDs; kept. |
| Baseplate | The Hat Man 🎩 | `ckedFLnHX7o` (1,455.90) | `xDYalG4-Fvw` (498.50) | 0.000 | Distinct scripts with different IDs; kept. |
| Gneef | Your Nightmares Become Real 😈 | `Xrr5rIh-cCQ` (1,761.10) | `-5UfahjVX5U` (719.00) | 0.000 | Distinct scripts with different IDs; kept. |

## 4. Duplicate channel source-file merge log

When a channel had two source files, the file with the newer snapshot and/or fuller coverage was kept as canonical; the other was merged into it by video ID. Canonical files listed first below supplied all rows, VPH values, and transcript text in `organized/`.

### Baseplate

- **Canonical kept:** `baseplate-transcripts-ranked-by-views-per-hr.md` — 375 ranked rows, 375 transcripts; snapshot: 2026-12-30 13:00:57 IST (2026-12-30T07:30:57Z UTC).
- **Secondary merged:** `baseplate-story-transcripts-ranked-by-vph.md` — 25 ranked rows, 25 transcripts; snapshot: 2026-12-30T07:30:00Z (2026-12-30 13:00:00 IST).
- **Overlap:** 25 video IDs ranked in both files; 25 transcripts present in both. IDs/rows unique to canonical: 350; IDs/rows unique to secondary: 0; transcripts unique to canonical: 350; transcripts unique to secondary: 0.
- **Title differences on shared IDs:** 0. **VPH differences on shared IDs** (recomputed at different snapshot times): average absolute difference 31.60, max 313.10; canonical VPH used.
- **Transcript text difference on shared ID:** `-cgy0Jn6zoU` — Krampus 🎅 (canonical 3,402 chars vs secondary 3,407 chars); canonical text kept.
- **Notes:** canonical adds 350 rows/transcripts not present in the 25-row secondary file. The 25 shared IDs all kept once from canonical.

### ItsGuestCap

- **Canonical kept:** `itsguestcap-story-shorts-ranked-by-views-per-hour.md` — 79 ranked rows, 79 transcripts; snapshot: 2026-12-30 07:50:48 UTC (2026-12-30 13:20:48 IST).
- **Secondary merged:** `itsguestcap-story-shorts-ranked.md` — 75 ranked rows, 75 transcripts; snapshot: 2026-12-30T07:48:38Z (2026-12-30 13:18:38 IST).
- **Overlap:** 75 video IDs ranked in both files; 75 transcripts present in both. IDs/rows unique to canonical: 4; IDs/rows unique to secondary: 0; transcripts unique to canonical: 4; transcripts unique to secondary: 0.
- **Title differences on shared IDs:** 0. **VPH differences on shared IDs** (recomputed at different snapshot times): average absolute difference 1.69, max 96.22; canonical VPH used.
- **Transcript text differences on shared IDs:** none.
- **Notes:** canonical adds 4 scripts beyond the 75-row secondary file (`_DBWKm5a5Oo`, `hMEOIKMF8Pk`, `uOsvdd5U-Tc`, `ypc6Wh02RCA`); all 75 shared transcripts are identical in text.

### KirbyFloats

- **Canonical kept:** `kirbyfloats-story-transcripts-ranked-by-views-per-hour.md` — 53 ranked rows, 53 transcripts; snapshot: 2026-12-30 13:23 IST (2026-12-30T07:53:34Z).
- **Secondary merged:** `kirbyfloats-story-transcripts-ranked-by-vph.md` — 25 ranked rows, 25 transcripts; snapshot: 2026-12-30T07:53:00Z (2026-12-30 13:23:00 IST).
- **Overlap:** 25 video IDs ranked in both files; 25 transcripts present in both. IDs/rows unique to canonical: 28; IDs/rows unique to secondary: 0; transcripts unique to canonical: 28; transcripts unique to secondary: 0.
- **Title differences on shared IDs:** 0. **VPH differences on shared IDs** (recomputed at different snapshot times): average absolute difference 3.80, max 71.30; canonical VPH used.
- **Transcript text difference on shared ID:** `IHQiGcmQgzk` — My Class Kept Getting Smaller (canonical 2,989 chars vs secondary 2,992 chars); canonical text kept.
- **Notes:** canonical adds 28 scripts/transcripts beyond the 25-row secondary file; the 25 shared IDs are kept once from canonical.

### Roblox Man

- **Canonical kept:** `roblox_man_ranked_by_vph.md` — 111 ranked rows, 25 transcripts; snapshot: 2026-12-30 13:28:46 IST (2026-12-30T07:58:46Z).
- **Secondary merged:** `roblox_man_top25_story_shorts_ranked.md` — 25 ranked rows, 25 transcripts; snapshot: December 30, 2026, 07:57:16 UTC (13:27:16 IST).
- **Overlap:** 25 video IDs ranked in both files; 25 transcripts present in both. IDs/rows unique to canonical: 86; IDs/rows unique to secondary: 0; transcripts unique to canonical: 0; transcripts unique to secondary: 0.
- **Title differences on shared IDs:** 0. **VPH differences on shared IDs** (recomputed at different snapshot times): average absolute difference 0.83, max 13.17; canonical VPH used.
- **Transcript text differences on shared IDs:** none.
- **Notes:** canonical ranks all 111 videos but includes transcripts for the top 25; the secondary top-25 file covers the same 25 transcript IDs with identical text, and adds no new IDs. Canonical also supplies 86 lower-ranked rows without transcripts.
