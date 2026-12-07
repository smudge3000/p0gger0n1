## Mandatory research-before-implementation rule

**Research missing website content first; populate the website only afterward.** If any website content is missing, incomplete, disputed, or not yet verified, the first phase is research only. Record findings in one consolidated standalone Markdown or plain-text working file inside the GitHub repository. For this Social Link pass, the canonical file is `Inaba_Log_Social_Link_Research_Working_2026-12-07.md` at the repository root. Use only the already-registered English-language sources in `SOURCES.md`; do not discover new sources unless the user separately authorizes it. Keep the repository read-only for website content during this phase: do not edit app data, UI, tests, save schema, or other implementation files to fill the gap. Reconcile findings against the existing canonical records and coverage matrix without duplicating completed work. Record exact source claims, all selectable responses (including zero-point options), Base CP/point basis, rank thresholds, option-level gates, branches/routes, prior-answer dependencies, source/platform labels, conflicts, access failures, and genuinely unresolved fields. Never infer an answer or absence from an omitted table, stub, silent section, or failed retrieval.

A separate coverage review must confirm that the research file covers the in-scope content and clearly identifies any source-limited exceptions. Only then may a distinct, explicitly authorized implementation phase transfer the reviewed findings into the website and add the necessary regression tests. Research and website population are separate phases; do not mix them in one batch. To work faster, batch related transitions by link/source, reuse existing evidence and records, prioritize unresolved gaps, and maintain one consolidated working file rather than repeating completed research. Documentation-only edits that establish this workflow are permitted; they do not authorize website-content changes.

**Repository storage and version-control rule:** The repository copy is canonical. Inspect the repository structure, create the working file inside the repository if it does not exist, update the same file in place, and commit substantive research updates to the active branch. Never keep the only copy in a chat attachment, sandbox file, or external download. Continuation prompts must identify the exact repository path. A downloadable copy is optional convenience only and must be generated from the committed repository version. Research-file and documentation commits are permitted; website/application implementation remains frozen until the separate research-completion and authorization gates are satisfied.

# Social Link answer coverage audit — 2026-12-07

## Plain-English status

The current answer finder is not a complete Social Link answer guide. It now has **155 total records**: 149 rank-transition records (145 dialogue, 3 story/quest/locked, 1 source-listed no-prompt) plus 6 separate triggered-story/progression metadata records. These are record counts, not proof of complete prompt or all-link coverage.

## Current canonical data inventory

Source: `data/social-progression.js`, latest answer-data commit `9e960cfe82a7a5a3939960cee64d3ff492444099`.

- Total records: **155** (149 transition records + 6 separate triggered-story/progression metadata records).
- Transition records: **149** (145 dialogue, 3 story/quest/locked, 1 no-prompt).
- Separate metadata/progression records: **6**.
- Updated target-rank distribution across 149 transition records: Rank 2: 17; Rank 3: 17; Rank 4: 17; Rank 5: 16; Rank 6: 13; Rank 7: 16; Rank 8: 17; Rank 9: 18; Rank 10: 18.
- Hanged Man, Tower and Temperance now have continuous dialogue transition coverage from Rank 1→2 through Rank 9→10. This does not establish that all source variants, platform variants or other link data have been independently verified.
- The answer bank remains sparse across some other links and ranks. Missing records do not establish that a game scene, dialogue or answer does not exist.
- All new dialogue records preserve source-listed Base CP. Rank thresholds, option-level stat gates, Social Link start requirements, conditional prompts and branch distinctions remain separate.
- All newly added entries remain single-source, guidebook-derived English secondary evidence. They are not independent guidebook corroboration or direct North American Switch capture.

## Latest earlier-/middle-rank additions — 2026-12-07

- Strength Basketball: 1→2 and 2→3.
- Strength Soccer: 1→2 and 2→3.
- Sun Music: 1→2 and 2→3.
- Sun Drama: 1→2 and 2→3.
- Adachi/Jester: 1→2.
- Marie/Aeon: 1→2, 2→3, 3→4 and time-gated 4→5.
- Naoki/Hanged Man: 2→3 through 6→7.
- Shu/Tower: 2→3 through 6→7.
- Eri/Temperance: 4→5 and 5→6.
- Sayoko/Devil: 2→3 and 4→5 through 6→7.
- Strength Soccer 3→4: source-listed no-prompt finding, separately classified.

The Yumi Rank 2→3 first response selects which of two later prompts appears. Both prompt paths are labelled with the preceding response; they are not represented as three sequential prompts. The Daisuke no-prompt finding is separate from dialogue optimization. The Devil Rank 3→4 table contains one response with a blank Base CP cell; it remains an evidence gap and is not ingested as complete. Marie Rank 4→5 is a complete dialogue transition with a separate July 24 time gate.

## Latest code/data verification — 2026-12-07

Actions #3780 / run `47782468579` passed on exact code/data HEAD `ddb011757eab3599d44b2bfdf7f269223fde29a5`: smoke **1,277/1,277**, preview integrity, desktop/mobile browser QA, offline reload (30 cached assets), zero browser errors. Artifact `16043885340` was inspected; the mobile Social Links navigation drawer is closed. Subsequent changes are documentation-only and require final branch-head verification.

---
## Coverage gaps and limitations

1. The data is sparse across Arcana and rank transitions. There is no complete per-link Rank 1→10 matrix.
2. Rank 8–10 answer coverage now appears on several links, but many links and individual transitions remain unindexed; a missing record is not evidence that a scene or answer does not exist.
3. Rank 5–7 coverage is partial and uneven; records for a target rank do not imply every link reaching that rank is represented.
4. Existing May 28 save notes are a player-specific next-rank snapshot, not a full progression catalogue. Do not use that snapshot as proof that future rank answers do not exist.
5. Existing story, quest, lockout and deadline records are not dialogue-answer sets and must remain separately classified.
6. Basketball/Soccer Strength and Music/Drama Sun branches must remain distinct. Moon Boyfriend and Non-Boyfriend answer sets are separately labelled because the current save schema does not track that route flag; do not infer which route applies.
7. Existing records preserve source provenance, platform labels and confidence. The TenSquare3 response guide is registered as XBSX-labelled shared Golden evidence, not direct North American Switch capture. Keep base CP separate from the matching-Arcana 1.51× multiplier.
8. A failed or incomplete source lookup is not evidence that an answer or event does not exist. The registered TenSquare3 answer page could not be retrieved through the current browser fetch attempt; no new source was substituted and no answers were invented.

## UI defect and bounded correction

The answer finder previously built its rank selector only from records passing `socialProgressionRankAvailable()`, then applied that same current-rank-plus-one gate to every view. Consequently, “All available” silently behaved like “current rank + 1.”

The candidate correction changes the explicit browse mode to **All ranks**. The default remains **Next rank**. In All ranks mode, records are not filtered by current tracked rank; the character/identity confirmation and branch safeguards still apply. Existing per-record future unlock/date messaging is retained. This is a browsing fix, not new answer research.

## Product spoiler rule clarification

Planning information should show the full selected calendar month. Practical missables, dungeon deadlines, prerequisites, and conditional opportunities must not be hidden merely because they are more than seven days away. Keep scene/plot details and dialogue-answer content behind deliberate reveal controls where appropriate. For Social Links, Next rank is a convenience default; all researched ranks must be explicitly browseable.

## Next research work

- Build a link-by-link Rank 1–10 inventory with each transition classified as dialogue, story, quest, automatic, non-point or not yet researched.
- Expand Rank 5–10 first, but fill only source-supported prompts and all selectable responses.
- Record every answer's base CP, stat gate, best currently selectable alternative, source and confidence.
- Cross-check with already registered English-language sources only. Preserve platform provenance and disagreements.
- Add dedicated regression tests for rank visibility, identity confirmation, branch selection, stat gates, story/quest separation, deliberate spoiler reveal and mobile layout.
- Do not claim full answer coverage until the per-link transition matrix is complete and its source coverage has been reviewed.

## Verification status

The audit describes a partial research dataset, not a completed answer bank. The 18-record expansion requires fresh exact-HEAD Actions verification before it can be called verified. No merge or deployment is authorized.


## Late-rank and route-variant expansion — 2026-12-07

Eighteen dialogue transitions were added from already-registered Megami Tensei Wiki P4G Gameplay pages:

- Hierophant: 5→6 through 9→10.
- Lovers: 6→7, 7→8, 8→9, and romance-only 9→10. The source explicitly states there are no friendship prompts at the final transition.
- Chariot, Priestess and Fortune: 6→7 plus separate friendship and romance 9→10 records.

The three ordinary Rank 10 friendship/romance page tables are now represented separately. The source-page caveats about incomplete or uncertain winter dialogue refer to the distinct January post-max Ultimate Persona follow-up; that follow-up remains excluded from dialogue optimization. This distinction does not establish its missing dialogue. Chie's conditional fourth Rank 10 romance prompt, the Lovers friendship no-prompt finding, and all listed Base CP and option-level gates are retained. Rank thresholds remain separate from option-level stat requirements.

The new source entries link the exact Dojima and Rise Gameplay pages. These pages attribute Golden Social Link data to the Japanese *Persona 4 The Golden: The Complete Guide*; they remain guidebook-derived English secondary evidence, not independent guidebook corroboration or direct North American Switch capture. Confidence remains single-source. The 1.5× versus 1.51× multiplier disagreement is unchanged.

Updated canonical inventory: **105 total records** (99 rank-transition records: 95 dialogue and 4 story/quest/locked; plus 6 progression/metadata records). Target-rank distribution is Rank 2: 2; Rank 3: 6; Rank 4: 12; Rank 5: 9; Rank 6: 4; Rank 7: 13; Rank 8: 17; Rank 9: 18; Rank 10: 18. These counts do not imply complete per-link coverage.

## Earlier-rank transition audit — 2026-12-07

The nine newly indexed transitions are Hierophant 2→3; Emperor 1→2, 2→3, 4→5 and 5→6; Chariot 5→6; Priestess 5→6; and Fortune 4→5 and 5→6. These are sourced from the already-registered individual Gameplay pages, with all listed answers and Base CP retained. The new entries remain single-source, guidebook-derived secondary evidence.

The Fortune 4→5 relationship-reversal choice is retained as a route decision. Fortune 5→6 explicitly sets Romance flag 1; the existing 7→8 choice “Protect Naoto” explicitly sets Romance flag 2. The conditional third prompt requires both flags and is only exposed by the preceding Protect Naoto choice. The answer renderer now displays these distinctions. No save-schema flag or player route inference was added.

The Emperor Gameplay page's ordinary Rank 9→10 section explicitly states “No prompts.” This is a documented no-prompt finding, not an empty answer record. The separate post-max Ultimate Persona event remains excluded.

## Per-link Rank 1–10 transition inventory — updated 2026-12-07

This is an inventory of what is currently indexed, not a claim that unlisted transitions do not exist. “Not indexed” means this canonical file has no transition record for that link/rank; it does not mean the game has no scene. The current canonical file has 133 rank-transition records, of which 128 are dialogue, 4 are story/quest/locked and 1 is a source-listed no-prompt transition.

| Link / Arcana | Indexed transitions | Classification / limitations |
|---|---|---|
| Fool | 3→4 | Story progression, not selectable dialogue optimization |
| Magician | 3→4, 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 | Dialogue; no indexed 1→2 or 2→3 transitions |
| Priestess | 1→2, 2→3, 3→4, 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 | Dialogue; Rank 10 friendship and romance tables are separate; the January post-max event is not included |
| Empress | None | No transition record indexed |
| Emperor | 1→2, 2→3, 3→4, 4→5, 5→6, 6→7, 7→8, 8→9 | Dialogue; gaps remain at other ranks |
| Hierophant | 1→2, 2→3, 3→4, 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 | Dialogue; later transitions added from the registered Dojima Gameplay page |
| Lovers | 1→2, 2→3, 3→4, 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 (romance only) | Friendship has no prompts at Rank 9→10; route is not inferred |
| Chariot | 1→2, 2→3, 3→4, 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 (friendship and romance) | Separate ordinary Rank 10 route tables; post-max January event remains excluded |
| Justice | 2→3, 3→4, 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 | Dialogue; the newly indexed 5→6 event has an Expression Rank 5 gate |
| Hermit | 2→3 | Quest progression through shrine requests; no dialogue answer list |
| Fortune | 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 (friendship and romance) | Separate ordinary Rank 10 route tables; post-max January event remains excluded |
| Strength — Basketball / Kou | 1→2, 2→3, 3→4, 4→5, 7→8, 8→9, 9→10 | Dialogue; gaps remain at other ranks |
| Strength — Soccer / Daisuke | 1→2, 2→3, 3→4 (no prompts), 7→8, 8→9 | Dialogue plus separately classified source-listed no-prompt 3→4; gaps remain |
| Hanged Man | 1→2, 2→3, 3→4, 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 | Continuous dialogue transition coverage; source lineage/platform caveats remain |
| Death | 1→2 | Dialogue; no other ranks indexed |
| Temperance | 1→2, 2→3, 3→4, 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 | Continuous dialogue transition coverage; daycare is a separate start requirement |
| Devil | 1→2, 2→3, 4→5, 5→6, 6→7, 8→9, 9→10 | Devil 3→4 is not ingested as complete because one source-listed response has a blank Base CP cell |
| Tower | 1→2, 2→3, 3→4, 4→5, 5→6, 6→7, 7→8, 8→9, 9→10 | Continuous dialogue transition coverage; separate Rank 8.5 visit scene remains story progression |
| Star | 3→4 | Automatic/story progression; not selectable dialogue optimization |
| Moon | 1→2, 6→7, 7→8, 8→9, 9→10 | Boyfriend and non-boyfriend route answer sets are separately labelled; route is not inferred from save data |
| Sun — Music / Ayane | 1→2, 2→3, 3→4, 4→5, 6→7, 7→8, 8→9 (romance only) | Friendship Rank 8→9 has no prompts; source states no Rank 9→10 prompts |
| Sun — Drama / Yumi | 1→2, 2→3, 6→7, 7→8, 8→9, 9→10 | Rank 2→3 prompts branch on the preceding response; Rank 9→10 second prompt depends on selecting the preceding romance choice |
| Aeon | 1→2, 2→3, 3→4, 4→5 | Dialogue; 4→5 is hidden behind the source-listed July 24 time gate |
| Jester | 1→2, 2→3, 3→4, 4→5, 5→6 | Dialogue; later ranks remain story-driven, not dialogue optimization |

### What this inventory establishes

- Rank 8–10 dialogue transitions now exist for several links, including Magician, Justice, Hanged Man, Temperance, Devil, Sun Drama and Sun Music romance. Coverage remains uneven and is not a complete per-link chain.
- Rank 5–7 coverage remains uneven. Several late-rank records were added, but substantial early/middle-rank gaps remain across most links.
- There is no complete per-link Rank 1–10 chain. In particular, absence of a transition between two indexed ranks must not be filled by interpolation.
- All currently indexed selectable choices remain attached to their individual prompt records. A scene-level gate, automatic point award, story choice, quest completion or optional hangout must not be fabricated as a selectable CP answer.
- Current branch-specific answer coverage now includes Basketball and Soccer for Strength, and Music and Drama for Sun. Branch records and saved club identity checks remain independent.

## Exact-head verification — 2026-12-07

Actions #3733 / run `47779088073` passed on final exact documentation HEAD `dd474036e58c6ec67b849e2eec505f3fb1a47842`: smoke **1,264/1,264**, preview integrity, desktop/mobile browser QA, offline reload and zero browser errors. Screenshot artifact `16041961140` was inspected; mobile Social Links was captured with the navigation drawer fully closed. The run includes all 12 new dialogue records, the conditional prompt note renderer, separate Social Link start-requirement labels and their regression checks. No assertions were weakened.

## Additional early/middle-rank coverage — 2026-12-07

Seven additional dialogue transitions have now been transcribed in this follow-up from already-registered individual Gameplay pages:

- **Hierophant 1→2:** two prompts, all six selectable responses at 0 Base CP, target Rank 2 threshold 0, separate Expression Rank 2 rank gate, and the Courage Rank 3 option gate on the third response.
- **Justice 5→6:** two prompts and all five selectable responses, target Rank 6 threshold 60, and Expression Rank 5 rank gate.
- **Chariot 1→2:** three prompts and all eight responses, all 0 Base CP.
- **Chariot 3→4:** the regular prompt plus the source's conditional prompt that appears only when Rank 3 is completed after November 7; both conditional responses and their stat gains are preserved.
- **Chariot 4→5:** two prompts and all six responses; target Rank 5 threshold 20.
- **Priestess 1→2:** two prompts and all five responses, all 0 Base CP.
- **Priestess 2→3:** three prompts and all eight responses; target Rank 3 threshold 10 and the separate Courage Rank 4 option gate.

Both remain single-source, guidebook-derived English secondary evidence. The source tables explicitly label Base Points. The newly added source key for Nanako points to the already-registered Gameplay: Nanako Dojima page; no source family or source discovery was added.

The current canonical inventory is **126 records**: 120 rank-transition records (116 dialogue and 4 story/quest/locked) plus 6 separate progression/metadata records. Target-rank distribution across transition records: Rank 2: 11; Rank 3: 9; Rank 4: 13; Rank 5: 12; Rank 6: 9; Rank 7: 13; Rank 8: 17; Rank 9: 18; Rank 10: 18.

- **Hanged Man 1→2:** two prompts and six responses, all 0 Base CP; Understanding Rank 3 is the separate Social Link start gate.
- **Temperance 1→2:** two prompts and five responses, all 0 Base CP; the daycare job is a separate start requirement.
- **Devil 1→2:** one prompt and three responses, all 0 Base CP; the hospital job is a separate start requirement.
- **Tower 1→2:** two prompts and six responses; the Courage Rank 4 option gate and Diligence +3 stat gain are retained.
- **Moon 1→2:** three common pre-route prompts and six responses, all 0 Base CP; no relationship route is inferred.

- Social Link start requirements are now structured separately from rank gates: Naoki's Understanding Rank 3, the daycare job, hospital job and tutor job are displayed as start conditions; they are not mislabeled as rank-up or option gates.
### Registered Gameplay-page scan disposition

The current matrix is being checked against the 22 individual Gameplay pages already listed in SOURCES.md. This pass confirms two previously unindexed, fully transcribable transitions in the Dojima and Nanako tables. The remaining visible gaps are research leads only: remaining leads include additional gaps in the Kanji, Justice, Strength, Temperance and other non-party tables, plus links whose Gameplay pages have not yet been fully compared. A page's table heading is not enough to assume every rank is a point-bearing dialogue transition; verify rank thresholds, automatic/quest/story sections and no-prompt statements before indexing.

No missing scene is inferred from an absent record. No save-schema changes, merge or deployment.

## Latest UI and test follow-up — 2026-12-06

Actions #3515 / run 47719804525 completed with failure on exact head 6908ca593392207fd95f2f55b04bfc1bcc0ffec3: smoke 1,215/1,216; preview integrity passed; browser QA was skipped. The sole failing assertion expected the old “Next-rank answers” column label; the rendered Social Link table now uses “Choices / answers”. The assertion has been updated.

The Social Link planning reference was also changed so practical future milestones, hard cutoffs, conservative targets, and temporary lockout/return dates are not suppressed solely by the seven-day horizon. Encounter confirmation still gates character-specific deadline details. The new exact-head Actions run is required before verification can be claimed.

The registered TenSquare3 rank-answer URL remains inaccessible in the latest browser fetch. The registered Vita GameFAQs Social Links guide remains a separate platform-labelled source and is not silently promoted to direct North American Switch evidence. No new sources or guessed answers were added.
## Accessible registered-source findings — 2026-12-06

Two already-registered sources were readable in this pass, but neither supplies the complete record shape required for canonical dialogue optimization:

- **Nanako / Justice:** ArcanaFuse provides best-choice entries for Ranks 2–10, including Rank 5–10 leads and the Expression gates for starting Ranks 4 and 6. It does not enumerate every selectable response or provide source-listed base CP values. It is useful for a rank-completeness cross-check, not sufficient by itself to populate every choice/base-CP record. <https://arcanafuse.com/p4-golden/social-links/nanako-dojima/>
- **Dojima / Hierophant:** RPG Site provides rank-impacting dialogue for Rank 1→2 through Rank 9→10, including the later Rank 5→10 prompts and option-specific Courage 5 requirement. Its point values are expressed with a matching Hierophant Persona already present (+2/+3), not as the base CP values required by the canonical TenSquare3 data model; it also omits choices it says award no bonus. Do not relabel those scaled values as base CP or pretend the list contains every selectable answer. <https://www.rpgsite.net/feature/9839-persona-4-golden-dojima-hierophant-social-link-choices-unlock-guide>
- The registered TenSquare3 XBSX rank-answer URL and registered GameFAQs Vita Social Links URL both failed direct retrieval in this pass. The Vita source remains platform-labelled supplementary evidence, not direct North American Switch capture.
- Consequently, no new dialogue records were added from these pages in this batch. Their supported rank/answer leads are preserved here for a later claim-level cross-check; unsupported base CP values, omitted alternatives and unlisted scene choices remain gaps. No source-pool expansion occurred.

## Registered-source retry and Rank 5–10 findings — 2026-12-06

### Nanako / Justice — ArcanaFuse

The registered ArcanaFuse page is now directly readable. It labels Rank 1 automatic with no point-bearing choices, and supplies one recommended answer for each rank 2–10. It also lists Expression 3 as the start gate for Rank 4 and Expression 5 for Rank 6. Its coverage is useful for checking that later-rank scenes exist and for identifying candidate best responses, but it does not enumerate every selectable response, base CP, or a complete set of alternative choices. Therefore it cannot populate canonical all-choice dialogue records. Keep the Rank 5–10 answers as research leads only.

### Dojima / Hierophant — RPG Site

The registered RPG Site page is directly readable and lists rank-impacting choices for every transition from 1→2 through 9→10. It includes the later Rank 5→6, 6→7, 7→8, 8→9 and 9→10 dialogue prompts, plus an option requiring Courage 5 at 7→8. It states that the displayed values are what the player receives with a Hierophant Persona present, and that unlisted choices award no bonus. Thus its +2/+3 values are matching-Persona-scaled values, not base CP; and its list omits zero-bonus selectable alternatives. It is a strong rank/prompt/best-choice cross-check, but insufficient for canonical records requiring every selectable response and source-listed base CP. Do not reverse-engineer base CP by dividing or rounding the displayed values.

### Registered GameFAQs retry

The registered TenSquare3 XBSX `Social Links - Rank Up Events: Base Values and Responses` URL and the registered GameFAQs Vita Social Links URL both remained inaccessible on direct retry. Keep XBSX and Vita provenance distinct. Access failure is not evidence that a rank, answer, or choice does not exist.

### Canonical disposition

No new dialogue records were added in this pass. The accessible pages do not satisfy the required all-selectable-responses plus base-CP evidence standard. At that Dec 6 checkpoint, the canonical inventory was 33 transition records plus six separate non-dialogue metadata records, with target ranks 2–7 represented and no Rank 8–10 dialogue transitions indexed. Rank 5–10 leads now exist for Nanako and Dojima, but they are not canonical answer records. No full Rank 1–10 answer coverage claim is warranted.

Preserve Basketball and Soccer Strength branches separately; preserve Music and Drama Sun branches separately; keep the matching-Arcana 1.51× multiplier separate from base CP. Story, automatic, quest, non-point and optional-hangout records remain outside dialogue optimization.

### Verification and scope

Actions #3525 / run `47720264673` passed on exact head `3acabcff38dcd997455126c660496dc2cbf33a6d`: smoke, preview integrity and desktop/mobile browser QA. Browser QA reports offline reload passed with 30 cached assets, zero browser errors, and 17 screenshots (artifact `16017001854`). No app/test/data/save-schema changes were made in this research-only pass. The full-month Social Link practical milestone/deadline horizon remains in place; this targeted source pass is not a fresh exhaustive audit of every calendar, missable and dungeon-planning surface. No merge or deployment.


## Additional registered-source recovery — 2026-12-06

This follow-up expanded the accessible-source comparison, not the canonical answer dataset.

### Newly reopened registered RPG Site pages

- **Shu / Tower:** The registered page is directly accessible and provides rank-specific prompt sections through Rank 9→10. It includes selected answer values and a Diligence gate for one Rank 1→2 response. The page explicitly states that its displayed values include the matching Tower Persona bonus. It also uses “Any Answer” for prompts where the guide says the choice does not affect relationship points, but it does not enumerate every selectable option in the game. It does not provide source-listed base CP. Treat as a rank/prompt/gate and best-answer cross-check, not a canonical all-choice record source.
- **Adachi / Jester:** The registered page is directly accessible and lists selected point-bearing choices through Rank 5→6. It says Ranks 7–10 progress automatically with story progression and vary by story direction. These later ranks are story/automatic progression and remain outside dialogue optimization. The page does not establish a complete all-selectable-response/base-CP matrix. Its path scope and cutoff note should remain source-specific and spoiler-gated.

### Reconfirmed registered pages

- **Dojima / Hierophant — RPG Site:** accessible through Rank 9→10, with rank-impacting choices and Expression/Courage gates. Displayed +2/+3 values assume a matching Hierophant Persona; the page says unlisted choices award no bonus but does not enumerate every selectable alternative. These values are not base CP.
- **Nanako / Justice — ArcanaFuse:** best-choice leads for Ranks 2–10, automatic Rank 1, Expression 3 at Rank 4 and Expression 5 at Rank 6. It does not enumerate every selectable response or provide base CP.
- **TenSquare3 XBSX rank-answer page** and **GameFAQs Vita Social Links page:** direct retrieval failed again. Preserve their platform labels and do not infer source silence or answer absence.

### Coverage disposition

No newly accessible registered source meets the canonical requirement of every selectable response, source-listed base CP, stat gates and best currently selectable alternatives in a rank-complete sequence. No canonical dialogue records were added. No point values were reverse-engineered or inferred. The matching-Arcana 1.51× multiplier remains separate from base CP.

At the earlier Dec 6 checkpoint, the canonical inventory was **39 total records: 33 transition records and 6 non-dialogue metadata/progression records**. Indexed transition targets then spanned Ranks 2–7; the Dec 7 Magician batch adds the first Rank 8–10 transitions. Nanako and Dojima now have additional source-supported Rank 5–10 leads, Shu has rank/prompt leads through 9→10, and Adachi has partial point-bearing leads through 5→6 followed by story/automatic progression. These leads are not canonical all-choice answer records.

Preserve Strength Basketball and Soccer branches separately, and Sun Music and Drama branches separately. Story, automatic, quest, non-point and optional-hangout material remains outside dialogue optimization. The seven-day spoiler boundary and deliberate reveal remain. Practical full-month milestones/deadlines remain visible; this was not an exhaustive audit of every calendar, missable or dungeon-planning surface.

### Verification and change scope

Documentation branch head `77127c7c069672aaea052c82425063b088c0aea4` passed Actions #3531 / run `47720623960`. The previous full code/test/browser checkpoint remains Actions #3525 / run `47720264673` on `3acabcff38dcd997455126c660496dc2cbf33a6d`. This follow-up changes documentation only: no app, test, canonical gameplay data or save schema changed. No merge or deployment is authorized.


## Public-document smoke correction — 2026-12-06

Actions #3538 / run `47725016143` ran on documentation head `da69f944410ca706ea1cf0090ed673bae5c20b42`. Preview integrity passed; smoke failed **1,212/1,213** on the existing public-facing overview spoiler-identity check because the newly appended README research note included an unallowlisted character name. The README note was rewritten to use Arcana/link labels; no test was weakened. Corrected current branch head: `7ec23d2731e0e3e7cb659bb517fea709cb607d5e`. No Actions result has yet been returned for this exact corrected head, and #3538 browser QA was skipped. The previous full browser QA checkpoint remains #3525 on `3acabcff38dcd997455126c660496dc2cbf33a6d`.


## Additional registered-source review — 2026-12-06

### RPG Site guide-family recovery

Following the already-registered RPG Site Persona 4 Golden Social Link index exposed accessible individual rank-choice pages for additional Arcana. The newly reviewed pages are:

- Chariot — point-impacting options through Rank 9→10; selected alternatives and Courage gates.
- Magician — point-impacting options through Rank 9→10; several later transitions are marked Any Answer / non-impacting.
- Priestess — point-impacting options through Rank 9→10; selected alternatives and some Courage gates.
- Emperor — point-impacting options through Rank 8→9; Rank 9→10 is described as having no point-impacting choices.
- Lovers — point-impacting options through Rank 8→9; includes Understanding and Courage gates.
- Fortune — point-impacting options through Rank 8→9; includes late-rank stat and relationship-path conditions.
- Strength — separate Soccer and Basketball branch tables, with distinct rank answers and progression.
- Sun — separate Drama and Music branch tables, with distinct rank answers and automatic/relationship-path progression.

Previously reviewed RPG Site references remain Tower (rank prompts through 9→10), Jester (selected point-bearing choices through 5→6; later story/automatic progression), and Hierophant (rank-impacting choices through 9→10). ArcanaFuse Justice remains a best-answer reference through Rank 10 with Expression gates.

### What this evidence can and cannot establish

- **Best-answer alternatives:** useful source-backed selected options and point-bearing alternatives are now available for more links and late ranks. Where multiple alternatives have the same listed value, retain them as tied best choices. Where a stat gate is listed, record it as a gate on that option/rank, not as a universal rank requirement.
- **Stat gates:** RPG Site and ArcanaFuse list some gates, but this is not proof that every gate or every conditional choice has been enumerated across all links.
- **Every selectable response:** not established. The guides often use “Any Answer” / “Either Answer” or state that unlisted choices do not affect points instead of enumerating every UI response verbatim.
- **Base CP:** not established by the newly reviewed RPG Site pages. Their displayed +2/+3-style values include the matching-Arcana Persona bonus. Do not reverse-engineer base CP or conflate scaled values with the separate 1.51× multiplier.
- **Platform:** these are P4G-labelled English guides with no explicit build/platform statement on the individual pages. They are not direct North American Switch capture.
- **Branch handling:** Strength Basketball/Soccer and Sun Music/Drama remain separate. Automatic/story progression and relationship-path flags are not dialogue point optimization.

No new source site was added; the individual pages belong to the already-registered RPG Site source family. TenSquare3 XBSX and GameFAQs Vita answer pages remain inaccessible on direct retry. No canonical dialogue record, CP value or save-schema field was added. The answer dataset remains incomplete.


## 2026-12-06 — Additional registered base-CP reference recovered

### Finding

The already-registered English-language Megami Tensei Wiki source family is a viable source for expanding rank-up answer records. Its individual P4G Gameplay pages contain rank-up dialogue tables with a column explicitly labelled **Base Points**, list the available answer alternatives for many rank-up prompts, and record rank-level point thresholds and stat requirements in the answer notes where applicable. The wiki's general [Social Link mechanics page](https://megatenwiki.com/wiki/Social_Links) states that these character Gameplay pages list the base points before bonus multipliers.

This resolves the central limitation of the RPG Site guide family: RPG Site's displayed +2/+3 values include a matching-Arcana Persona bonus and cannot be converted into base CP. The wiki tables provide base CP directly; do not infer it from RPG Site.

### Pages inspected

Accessible P4G Gameplay pages reached from the already-registered Megami Tensei Wiki Social Link index include:

- Magician: [Gameplay: Yosuke Hanamura](https://megatenwiki.com/wiki/Gameplay:Yosuke_Hanamura)
- Priestess: [Gameplay: Yukiko Amagi](https://megatenwiki.com/wiki/Gameplay:Yukiko_Amagi)
- Chariot: [Gameplay: Chie Satonaka](https://megatenwiki.com/wiki/Gameplay:Chie_Satonaka)
- Emperor: [Gameplay: Kanji Tatsumi](https://megatenwiki.com/wiki/Gameplay:Kanji_Tatsumi)
- Hierophant: [Gameplay: Ryotaro Dojima](https://megatenwiki.com/wiki/Gameplay:Ryotaro_Dojima)
- Lovers: [Gameplay: Rise Kujikawa](https://megatenwiki.com/wiki/Gameplay:Rise_Kujikawa)
- Justice: [Gameplay: Nanako Dojima](https://megatenwiki.com/wiki/Gameplay:Nanako_Dojima)
- Fortune: [Gameplay: Naoto Shirogane](https://megatenwiki.com/wiki/Gameplay:Naoto_Shirogane)
- Strength / Basketball: [Gameplay: Kou Ichijo](https://megatenwiki.com/wiki/Gameplay:Kou_Ichijo)
- Strength / Soccer: [Gameplay: Daisuke Nagase](https://megatenwiki.com/wiki/Gameplay:Daisuke_Nagase)
- Hanged Man: [Gameplay: Naoki Konishi](https://megatenwiki.com/wiki/Gameplay:Naoki_Konishi)
- Temperance: [Gameplay: Eri Minami](https://megatenwiki.com/wiki/Gameplay:Eri_Minami)
- Devil: [Gameplay: Sayoko Uehara](https://megatenwiki.com/wiki/Gameplay:Sayoko_Uehara)
- Tower: [Gameplay: Shu Nakajima](https://megatenwiki.com/wiki/Gameplay:Shu_Nakajima)
- Moon: [Gameplay: Ai Ebihara](https://megatenwiki.com/wiki/Gameplay:Ai_Ebihara)
- Sun / Drama: [Gameplay: Yumi Ozawa](https://megatenwiki.com/wiki/Gameplay:Yumi_Ozawa)
- Sun / Music: [Gameplay: Ayane Matsunaga](https://megatenwiki.com/wiki/Gameplay:Ayane_Matsunaga)
- Death: [Gameplay: Hisano Kuroda](https://megatenwiki.com/wiki/Gameplay:Hisano_Kuroda)
- Jester: [Gameplay: Tohru Adachi](https://megatenwiki.com/wiki/Gameplay:Tohru_Adachi)

Additional pages checked to classify exclusions: Teddie/Star is explicitly automatic with story progression; Fox/Hermit is quest-driven; Marie/Aeon answer tables show no point-bearing choices; Death/Hisano ranks up each time the player meets her regardless of dialogue choices. These are not ordinary rank-up answer optimization records. Fool and Judgement are also automatic; Empress progression is request-driven.

### What this source can establish

- **Selectable answer alternatives:** the rank-up sections enumerate answer choices for many transitions, including zero-point choices, branching follow-up prompts, and separate friendship/romance or club-route variants where applicable. Only the P4G rank-up sections are in scope.
- **Base CP:** values are explicitly labelled “Base Points” and are stated to be before bonus multipliers.
- **Stat gates:** rank-level gates appear in the rank threshold section; option-level gates appear in the answer notes where known. Record the two separately. If a page does not list a gate, do not infer that none exists.
- **Best currently selectable alternative:** once a player's current stat ranks are known, filter out gated answers and compare the remaining base CP values. The best selectable answer may be lower than a higher-point locked answer; ties must remain ties.
- **Branching:** Strength Basketball and Soccer are separate pages; Sun Music and Drama are separate pages. Keep branch IDs separate throughout source records and UI.

### Limitations and provenance

- The wiki states that its Golden Social Link information was compiled from *Persona 4 The Golden: The Complete Guide* (Dengeki Playstation Editorial Staff, Kadokawa, 2012; Japanese). It is an English-language derivative/community reference, not direct North American Switch capture and not independent verification of the Japanese guidebook.
- Individual page stubs identify omissions. Examples include optional evening-hangout dialogue, certain special winter scenes, and other page-specific gaps. Some optional-event rows use generic “Option” placeholders. Do not use optional-hangout tables for rank-up answer optimization, and do not mistake placeholders for known selectable wording.
- Some pages contain unexplained stubs or incomplete side sections. A transition is eligible for canonical ingestion only after its complete P4G rank-up section, rank gate, branch variant and answer alternatives have been inspected. No omitted answer or gate may be reconstructed by guesswork.
- The wiki's general mechanics page says the matching-Arcana multiplier is 1.5x; the registered TenSquare3 guide states 1.51x. Preserve this source disagreement. Treat the wiki answer values as base CP, keep the project's existing 1.51x multiplier as a separate source-backed modifier, and do not reverse-engineer CP from RPG Site's scaled values.
- Story/automatic progression, quest progression, relationship/route-only choices, non-point scene branches and optional hangouts remain outside dialogue optimization. Adachi's story-dependent later ranks are not normal dialogue answer transitions.
- These pages are not direct North American Nintendo Switch observations. Preserve source-family lineage, platform ambiguity, confidence and any disagreement with existing records.

### Audit decision

**Source recovery: PASS WITH PAGE-LEVEL LIMITATIONS.** This registered source family can support base-CP answer records for many P4G rank-up transitions, including listed alternatives and explicit gates. It does not justify a blanket “complete all links/all ranks” claim. The next data pass should compare each source page against the existing canonical inventory transition by transition, starting with missing ranks, and ingest only fully enumerated P4G rank-up sections. No canonical records or CP values were added during this source audit.


### Page-level completeness flags found during the deeper read

- **Hanged Man / Naoki:** the P4G rank-up table reaches Rank 10 and includes base CP and explicit Courage 4 / Expression 4 gates, but two Rank 4 answer labels are rendered with empty parentheses (“Talk back to the lady ()” / “Flatter the lady ()”). Preserve the listed CP and gates as source evidence, but do not claim the exact full selectable wording for those two responses until another already-registered source establishes it.
- **Emperor / Kanji:** the Rank 7 first prompt is explicitly unavailable starting in November and requires Nanako to be available. Preserve this conditional prompt/branch; do not treat the missing prompt as a missing answer or as a universal always-selectable option.
- **Moon / Ai:** the page distinguishes boyfriend and non-boyfriend routes around the later ranks. Keep these branches and relationship flags separate; relationship-only choices with zero CP are not point optimization.
- **Chariot / Chie:** preserve the conditional Rank 3 prompt that appears when the rank event occurs after November 7, and the separate friendship/romance Rank 10 scripts. The page also notes a missing P4G winter friendship scene, which is outside ordinary rank-transition dialogue unless separately scoped.
- **Priestess / Yukiko:** preserve separate friendship/romance Rank 10 scripts. The page's missing optional evening-hangout entries and winter friendship scene are not evidence that those optional scenes do not exist.
- **Fortune / Naoto:** preserve separate friendship/romance Rank 10 scripts and any path-specific zero-point choices; do not merge them into a single generic transition.
- **Strength and Sun:** use the separate source pages for Basketball versus Soccer and Music versus Drama. Do not copy choices or point values across branches.
- **Death / Hisano:** the page explicitly says the link ranks up every time the player meets her, regardless of answers. Although it lists dialogue base points, these do not gate the next rank and are outside rank-up optimization.
- **Jester / Adachi:** use the listed base-CP dialogue only for the player-initiated rank-up transitions through Rank 6. Later story-driven ranks and route decisions are not dialogue optimization.
- **Star / Teddie, Fool and Judgement:** automatic story progression, not player-selected answer transitions.
- **Hermit / Fox and Empress:** quest/request progression, not dialogue-answer transitions.
- **Aeon / Marie:** the inspected rank-up answer tables list zero-point choices; no point-bearing answer optimization is established by this page.

These flags refine the audit decision: the wiki family is a strong base-CP source, but every transition still needs its own completeness check. A transition with a missing answer label, conditional prompt, branch split or page-level omission cannot be promoted to complete merely because the rest of the page has a full table.

## Transition-by-transition ingestion batch — 2026-12-07

### Accepted additions and cross-checks

The canonical answer array now contains four additional player-initiated dialogue transitions for the Magician link, plus a second registered source on its existing Rank 4→5 and Rank 5→6 records. The four new records are Rank 6→7, 7→8, 8→9 and 9→10. They were transcribed from the corresponding P4G rank-up sections on the already-registered Megami Tensei Wiki Gameplay page. Each table explicitly labels the values as Base Points.

- **Rank 6→7:** all three first-prompt responses are retained, including the Understanding 3 and Expression 3 option gates; the second prompt has three tied +15 CP answers. The rank-level threshold is 30 points.
- **Rank 7→8:** all responses are retained. A third prompt appears only if the player chose “You were just upset” in the previous rank event; that dependency is encoded rather than flattened into an always-present prompt. All listed choices are 0 CP. Rank-level threshold: 30 points.
- **Rank 8→9:** all listed responses are retained; the best listed answer is +15 CP, with two +10 CP alternatives in the second prompt. Rank-level threshold: 20 points.
- **Rank 9→10:** both listed prompts and every response are retained; all are 0 CP. The separate post-max-rank January Ultimate Persona event is excluded. Rank-level threshold: 40 points.

The source page also independently matches the existing TenSquare3 answer text and base CP for the Magician Rank 4→5 and Rank 5→6 records. This is recorded as an additional source, but the records retain their conservative single-source confidence label because the guidebook-derived wiki is not independent direct gameplay capture.

### Best currently selectable alternatives

The newly ingested Magician Rank 6→7 record has three tied +15 CP choices in its second prompt; these choices have no listed stat gates. Its first-prompt stat-gated choices are all 0 CP. Rank 7→8 and Rank 9→10 contain only 0 CP responses. Rank 8→9 has a +15 CP best answer in the second prompt. The Rank 7→8 conditional third prompt is shown only when its previous-answer condition is met. No player-specific “currently selectable” claim is made from the old May 28 save snapshot; the app must filter option-level gates against the user's live tracked stats.

### Provenance and limitations

Source: [Megaten Wiki Gameplay page](https://megatenwiki.com/wiki/Gameplay:Yosuke_Hanamura), P4G Rank Up Events and Rank Up Effects/Points sections. The page attributes its Golden Social Link data to the Japanese *Persona 4 The Golden: The Complete Guide* (Dengeki Playstation Editorial Staff / Kadokawa, 2012). It is derivative secondary evidence, not independent corroboration of that guidebook and not direct North American Switch capture. The page's generic 1.5x matching-Arcana statement remains in disagreement with the registered TenSquare3 1.51x value; no multiplier was changed and all ingested CP remains base CP.

This batch does not establish coverage for other links or branches. No inference is made about missing choices, gates or scenes on other pages. Strength Basketball/Soccer and Sun Music/Drama remain separate. Story/automatic, quest-driven, non-point and optional-hangout content remains outside dialogue optimization.

### Updated inventory

- Total canonical records: **43** (37 transition records + 6 separate non-dialogue metadata/progression records).
- The Magician link now has indexed transitions 3→4 through 9→10 in an unbroken sequence, though the source remains guidebook-derived and platform-ambiguous.
- Rank 8, 9 and 10 transitions are now indexed only for the Magician link; coverage for all other links remains link/rank-specific and incomplete.
- The full answer bank remains incomplete. No app UI, save schema, player progress or deployment changes were made.

## Justice late-rank ingestion — 2026-12-07

The canonical answer array now includes three additional Justice dialogue transitions: Rank 7→8, 8→9 and 9→10. Each record preserves every response listed in the registered P4G Gameplay table, source-labelled base CP, and rank-level thresholds (30, 50 and 60 points respectively). The Rank 7→8 record keeps the separate Hierophant side effect as a side effect, not Justice CP. No option-level stat gate is listed for these three transitions; that is recorded conservatively and is not treated as proof that no unlisted gate exists.

Source: [Megami Tensei Wiki — Gameplay: Nanako Dojima](https://megatenwiki.com/wiki/Gameplay:Nanako_Dojima), Rank Up Points and Rank Up Events. The page cites the Japanese *Persona 4 The Golden: The Complete Guide* (Dengeki Playstation Editorial Staff / Kadokawa, 2012). This remains guidebook-derived secondary evidence, not direct North American Switch capture or independent confirmation of the guidebook. Optional garden, shopping, homework and other hangout material is excluded from dialogue optimization.

Updated inventory: **46 total records** — 40 rank-transition records (including dialogue and separately classified story/automatic progression) plus 6 progression/metadata records. The three new records add late Justice coverage but do not establish complete Rank 1–10 coverage for Justice or the overall Social Link set. Other links and alternate Strength/Sun branches remain incomplete. Do not claim the answer bank is complete.

Actions #3563 / run 47733433417 passed on the prior documentation HEAD ce7fbdae9b98d5bf35ed07e3ac4e091c37bfbd35; all three jobs checked out that exact SHA. Browser QA passed on desktop/mobile, offline reload passed and browser errors were 0. Screenshot artifact 16022601942 was inspected: desktop Social Links layout is clean; the mobile screenshot captured with the navigation drawer open, consistent with the known screenshot-state issue tracked separately in draft PR #107. The new data commit and documentation updates require a fresh exact-HEAD Actions run. No merge or deployment in this batch.


## Late-rank transition expansion — 2026-12-06

Twenty-three additional dialogue transitions have been added from ten already-registered individual Megami Tensei Wiki P4G Gameplay pages. This is a transition-by-transition expansion, not a claim of complete coverage.

**Current inventory:** 87 total records — 81 records with rank-transition IDs (77 dialogue records and 4 separately classified story/quest/locked records), plus 6 separate progression/metadata records. The late-rank batches add 41 dialogue transitions: 23 initial, 7 Sun and 11 Moon/Tower. Target-rank distribution across the 81 transition records: Rank 2: 2; Rank 3: 6; Rank 4: 12; Rank 5: 9; Rank 6: 3; Rank 7: 8; Rank 8: 15; Rank 9: 16; Rank 10: 10.

New dialogue transitions:

| Link / branch | Added transitions |
|---|---|
| Chariot — Chie | 7→8, 8→9 |
| Priestess — Yukiko | 7→8, 8→9 |
| Fortune — Naoto | 7→8, 8→9 |
| Emperor — Kanji | 6→7, 7→8, 8→9 |
| Strength — Basketball / Kou | 1→2, 2→3, 3→4, 4→5, 7→8, 8→9, 9→10 | Dialogue; gaps remain at other ranks |
| Strength — Soccer / Daisuke | 1→2, 2→3, 3→4 (no prompts), 7→8, 8→9 | Dialogue plus separately classified source-listed no-prompt 3→4; gaps remain |
| Temperance — Eri | 7→8, 8→9, 9→10 |
| Hanged Man — Naoki | 7→8, 8→9, 9→10 |
| Devil — Sayoko | 8→9, 9→10 |
| Jester — Adachi | 5→6 |

**Preserved conditions and boundaries:**
- All source-listed selectable responses and Base CP values are retained, including zero-point alternatives. Rank-point thresholds are stored separately from option-level stat gates.
- Kanji's Rank 7→8 first prompt is conditional on Nanako being available and is unavailable starting in November. The Rank 8→9 Courage, Knowledge and Expression gates remain attached to their individual choices.
- Naoto's Rank 7→8 third prompt requires both romance flags; the preceding choice that exposes or skips that prompt remains explicit. Chie and Yukiko relationship-unlock choices are retained as zero-CP branch decisions.
- Strength Basketball and Soccer remain separate records with distinct characters, branch labels, thresholds and answer tables. The Soccer page's statement that the following rank has no prompts is not converted into a guessed Rank 9→10 answer record.
- Adachi Rank 5→6 is the final player-initiated dialogue transition indexed here. Later story-driven progression remains outside dialogue optimization.
- Chie, Yukiko and Naoto Rank 9→10 friendship/romance variants are not added in this batch. Their source pages flag missing or uncertain P4G winter rank-up friendship/romance dialogue; a partial table is not treated as complete branch coverage.
- Optional hangouts remain metadata-only. Story/automatic, quest-driven and other non-point content remains outside dialogue optimization.

**Source/provenance:** The ten individual Gameplay pages were already registered under the English-language Megami Tensei Wiki source family. Their Golden rank-up tables label Base Points and rank thresholds and attribute the Golden Social Link material to the Japanese *Persona 4 The Golden: The Complete Guide* (Dengeki Playstation Editorial Staff / Kadokawa, 2012). This is guidebook-derived secondary evidence, not independent confirmation of the guidebook or direct North American Switch capture. Exact page links are stored with each new data record. CP confidence remains single-source; do not describe the new records as independently cross-checked.

The app now links each new record to its exact Gameplay page, shows the source note, guidebook lineage and platform scope, uses source-neutral single-source confidence without incorrectly labelling Megami Tensei Wiki evidence as GameFAQs, and displays relationship/conditional branch labels. The UI also keeps the 1.5× versus 1.51× matching-Arcana discrepancy visible; Base CP values are not changed or reverse-engineered.

Actions #3570 / run 47734421455 passed on the prior baseline SHA `522c96d1be409c631311957fbd033c3ecfd204c5` (smoke 1,213/1,213; preview integrity; desktop/mobile browser QA; offline reload; zero browser errors). Its screenshots were inspected: desktop Social Links is clean; the mobile capture has the navigation drawer open over part of the page. That run predates the 22-record expansion and the app/test updates. A fresh exact-HEAD Actions run and screenshot review are still required.

No save-schema change, merge or deployment. PR #87 remains untouched; PR #107 remains draft. GitHub Pages only; never Netlify.


## Sun branch late-rank answer expansion — 2026-12-07

Seven source-backed dialogue transitions have been added from the two already-registered English Megami Tensei Wiki character pages. These are separate branch-specific tables, not shared Sun answers.

| Link / branch | Added transitions | Source coverage note |
|---|---|---|
| Sun — Music / Ayane | 1→2, 2→3, 3→4, 4→5, 6→7, 7→8, 8→9 (romance only) | Friendship Rank 8→9 has no prompts; source states no Rank 9→10 prompts |
| Sun — Drama / Yumi | 1→2, 2→3, 6→7, 7→8, 8→9, 9→10 | Rank 2→3 prompts branch on the preceding response; Rank 9→10 second prompt depends on selecting the preceding romance choice |

All listed choices and Base CP are retained. Target-rank thresholds remain separate from individual answer gates. Ayane's relationship choice and Yumi's preceding-answer dependency are preserved. The pages cite the Japanese *Persona 4 The Golden: The Complete Guide* and do not identify a North American Switch build. Optional evening hangouts remain excluded. No no-prompt friendship/story statements were converted into invented dialogue rows. The answer bank remains partial.


## Moon route and Tower late-rank answer expansion — 2026-12-07

Eleven additional dialogue records were added from the already-registered [Gameplay: Ai Ebihara](https://megatenwiki.com/wiki/Gameplay:Ai_Ebihara) and [Gameplay: Shu Nakajima](https://megatenwiki.com/wiki/Gameplay:Shu_Nakajima) pages. Moon adds 6→7, 7→8, 8→9 and 9→10 separately for the Boyfriend and Non-Boyfriend routes. Both route alternatives remain visible and explicitly labelled; the player's route is not inferred because the existing save schema does not track that route flag. Tower adds 7→8, 8→9 and 9→10. The separate Tower Rank 8.5 visit scene is not a rank-up dialogue prompt and remains outside the answer set.

All source-listed selectable responses, Base CP and rank thresholds are retained. The Moon Rank 8→9 Boyfriend-route response labelled “Broken” is not assigned a numeric CP value in the UI. Source-listed repeat-until-selected behavior is documented rather than treated as player progress. Tower's Expression 5 option gate remains attached only to its individual response. Both pages cite the Japanese *Persona 4 The Golden: The Complete Guide* and do not identify a North American Switch build. The answer bank remains partial.


## Registered-page re-audit — 2026-12-07

The 22 individual Gameplay pages already listed in the registered Megami Tensei Wiki source family were reopened. This was a page-comparison pass only: no new source family or site was discovered. It confirms that the existing transition inventory is still not complete and identifies several source tables that should be transcribed before this audit can close.

### Newly confirmed, complete rank-up tables to ingest

These rank headings are the event at the current rank and therefore map to the following transition:

- **Strength / Basketball:** source tables for current Rank 5 and Rank 6 are present and enumerate their selectable responses and Base Points (transitions 5→6 and 6→7). These are missing from the current canonical inventory.
- **Strength / Soccer:** source tables for current Ranks 4, 5 and 6 are present and enumerate their selectable responses and Base Points (transitions 4→5, 5→6 and 6→7). The source separately states that the current Rank 3 event has no prompts (already represented as a no-prompt finding for 3→4).
- **Sun / Drama:** source tables for current Ranks 3, 4 and 5 are present and enumerate their selectable responses and Base Points (transitions 3→4, 4→5 and 5→6). Preserve all prompt order and the existing branch dependency at 2→3.
- **Sun / Music:** the page contains a current Rank 5 event table with the CP-bearing prompt and a preceding scene-level choice. Keep that scene-level choice separate from the point-bearing prompt; do not flatten it into an ordinary CP answer.
- **Emperor:** the ordinary Rank 9 section explicitly says there are no prompts. This should be recorded as a separate no-prompt transition only after the canonical no-prompt schema/test path is checked; it is not an answer table.

The source page confirms that Strength Basketball and Soccer use different point thresholds and different answer tables. Do not reuse one branch's values for the other. The source tables explicitly label their point values as Base Points; preserve all zero-point alternatives and any listed social-stat gains.

### Other page-level findings reaffirmed

- The Adachi/Jester Gameplay page provides player-initiated rank-up answer tables through Rank 6; later ranks are story-driven and remain outside dialogue optimization.
- The Death link advances on meeting rather than by reaching a dialogue-point threshold; its answer text is not a conventional rank-up optimization target.
- The Fox/Hermit link is request/quest progression, and Teddie/Star is automatic story progression; neither belongs in the dialogue answer bank.
- The Marie/Aeon page separates rank-up events from intermediate story visits and records explicit time gates. Do not convert intermediate story visits into rank transitions or point prompts.
- Some individual Gameplay pages have incomplete sections or missing P4G-specific optional material. Optional evening hangouts remain metadata-only. A stub, missing subsection, or inaccessible page is not proof that a scene or response does not exist.
- The registered Ryotaro Dojima Gameplay page remained inaccessible in this re-open attempt; existing registered alternate sources and already-ingested records remain the only evidence for that link. No substitute source was sought.

### Status and next action

The current 155-record inventory is unchanged by this review. The answer bank is **not complete**. The next implementation batch should transcribe the five newly confirmed dialogue transitions (Basketball 5→6 and 6→7; Soccer 4→5, 5→6 and 6→7), then the Drama 3→4, 4→5 and 5→6 tables, preserving every listed response and option note. Separately assess the Sun Music Rank 5 event and Emperor Rank 9 no-prompt statement against existing record classification and tests. Do not mark the research closed until those records, the remaining page gaps, and the blank Base CP in Devil 3→4 have been resolved or explicitly documented as source-limited.


## Recovered mid-rank tables ingested — 2026-12-07

The complete tables confirmed in the registered Gameplay pages are now transcribed into `data/social-progression.js`:

- Strength / Basketball: 5→6 and 6→7.
- Strength / Soccer: 4→5, 5→6 and 6→7.
- Sun / Drama: 3→4, 4→5 and 5→6.
- Sun / Music: 5→6. The scene-level `Talk to her` / `Leave her alone` decision is stored separately in `sceneChoices`; only the following prompt is a CP-bearing dialogue prompt.
- Strength / Soccer: 9→10 is explicitly classified as no-prompt, not dialogue.
- Emperor: 9→10 is explicitly classified as no-prompt, not dialogue.

All selectable responses, including zero-CP options, are retained. Basketball and Soccer, Music and Drama remain separate branches. The Soccer 5→6 Understanding 4 requirement remains attached to that option only; the Soccer 6→7 Expression +3 effect is retained. Sun Music's CP-bearing prompt preserves the Expression +3 and Courage +3 stat gains and the Understanding 3 option gate. Rank thresholds remain separate from option gates.

### Canonical inventory after ingestion

- `socialProgressionAnswers`: **160 rank-transition records** — **154 dialogue**, **3 story/quest/locked**, and **3 no-prompt**.
- The six separate triggered-story/progression metadata records remain in their own collection; they are not rank-transition answer records.
- The previous 155-record combined inventory therefore becomes **166 records across both collections** (160 rank transitions + 6 separate triggered-story/progression metadata records).

### Remaining Devil 3→4 limitation

Devil 3→4 remains deliberately un-ingested as complete. The registered Sayoko Gameplay table has a blank Base CP cell for one selectable response. The other already-registered Social Link answer sources do not provide an exhaustive Base CP table for Sayoko; the registered RPG Site rank-answer pages display matching-Arcana-scaled values and omit zero-bonus choices. The registered TenSquare3 XBSX page and GameFAQs Vita page remain inaccessible on the current re-audit. No registered alternative supplies a trustworthy Base CP for that missing response. Do not infer or reverse-engineer it.

### Classification and completeness boundary

The 22 registered individual Gameplay pages have been re-opened and reviewed for rank-up evidence, but the per-link full-gap audit is **still in progress**. Existing source coverage is not uniformly exhaustive: several pages have stubs, missing sections, branch-specific omissions or story/quest-driven progression. Classify explicit no-prompt findings only where the page says so; classify automatic, story, quest and non-point progression separately; keep inaccessible or silent source sections as not yet researched rather than “no event.” Optional hangouts remain metadata-only. The current answer bank is **not complete**, and this ingestion does not authorize merge or deployment.



## Full 22-page transition classification audit — 2026-12-07

This section supersedes the earlier 133-transition snapshot above. The audit covers all nine possible rank transitions (1→2 through 9→10) for each of the 22 already-registered individual Gameplay pages. It is a classification pass, not a claim that every transition has a complete answer table.

**Classification key:** **Dialogue** = a source-backed point-bearing rank-up answer table is indexed; **No-prompt** = the registered source explicitly says the transition has no prompts; **Story/automatic** = story progression rather than player-selected rank-up answers; **Quest** = request/quest progression; **Non-point** = progression not optimized through dialogue CP; **Not yet researched** = the available registered evidence does not yet establish the transition's full classification. **Dialogue*** means the transition is dialogue, but at least one source-listed Base CP remains blank and the answer record must not be treated as complete.

| Registered Gameplay page / link | 1→2 | 2→3 | 3→4 | 4→5 | 5→6 | 6→7 | 7→8 | 8→9 | 9→10 |
|---|---|---|---|---|---|---|---|---|---|
| Yosuke Hanamura / Magician | Not yet researched | Not yet researched | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue |
| Chie Satonaka / Chariot | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue — friendship and romance variants |
| Yukiko Amagi / Priestess | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue — friendship and romance variants |
| Kanji Tatsumi / Emperor | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | No-prompt |
| Ryotaro Dojima / Hierophant | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue |
| Rise Kujikawa / Lovers | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue — romance; friendship is source-listed no-prompt |
| Nanako Dojima / Justice | Automatic | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue |
| Naoto Shirogane / Fortune | Not yet researched | Not yet researched | Not yet researched | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue — friendship and romance variants |
| Kou Ichijo / Strength — Basketball | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue |
| Daisuke Nagase / Strength — Soccer | Dialogue | Dialogue | No-prompt | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | No-prompt |
| Naoki Konishi / Hanged Man | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue |
| Eri Minami / Temperance | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue |
| Sayoko Uehara / Devil | Dialogue | Dialogue | Dialogue* | Dialogue | Dialogue | Dialogue | Not yet researched | Dialogue | Dialogue |
| Shu Nakajima / Tower | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue |
| Ai Ebihara / Moon | Dialogue | Not yet researched | Not yet researched | Not yet researched | Not yet researched | Dialogue — both routes | Dialogue — both routes | Dialogue — both routes | Dialogue — both routes |
| Yumi Ozawa / Sun — Drama | Dialogue | Dialogue — preceding-answer branches | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue — second prompt is conditional on the preceding relationship choice |
| Ayane Matsunaga / Sun — Music | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue — romance; friendship is no-prompt | No-prompt |
| Hisano Kuroda / Death | Dialogue | Non-point | Non-point | Non-point | Non-point | Non-point | Non-point | Non-point | Non-point |
| Tohru Adachi / Jester | Dialogue | Dialogue | Dialogue | Dialogue | Dialogue | Story/automatic | Story/automatic | Story/automatic | Story/automatic |
| Teddie / Star | Not yet researched | Not yet researched | Story/automatic | Not yet researched | Not yet researched | Not yet researched | Not yet researched | Not yet researched | Not yet researched |
| Marie / Aeon | Dialogue | Dialogue | Dialogue | Dialogue — July 24 time gate | Not yet researched | Not yet researched | Not yet researched | Not yet researched | Not yet researched |
| Fox / Hermit | Quest | Quest | Quest | Quest | Quest | Quest | Quest | Quest | Quest |

### Audit notes and unresolved cells

- The matrix deliberately distinguishes a transition's broad progression type from completeness of its detailed event/answer record. In particular, Fox is quest-driven throughout, but only the indexed request progression is represented in the canonical transition collection; the remaining request-to-rank mapping still needs claim-level review.
- Nanako's Rank 1→2 is automatic, not a dialogue answer event. Hisano's later progression is meeting/non-point based; do not treat it as a missing CP answer table.
- Adachi's later ranks are story/automatic. Teddie's Star link is broadly story/automatic, but only the indexed 3→4 transition is presently mapped at transition level; the other rank-specific cells remain not yet researched rather than being filled by assumption.
- Dojima / Hierophant 1→2 through 9→10 are already present in canonical data under `megatenwikiDojima`, with selectable responses, source-listed Base CP and rank thresholds. RPG Site remains a selected-answer cross-check only; its displayed values include the matching-Persona bonus and omit some selectable alternatives. Do not treat Dojima 5→6 through 9→10 as missing, and do not re-research or duplicate those records.
- Sayoko 3→4 is a real dialogue transition in the registered table, but one selectable response has a blank Base CP. It is marked Dialogue* and remains excluded from a complete canonical answer record. No registered alternative provides the missing Base CP; do not infer or reverse-engineer it. Sayoko 7→8 remains not yet researched.
- Rise, Chie, Yukiko and Naoto preserve separate friendship/romance variants where registered. Ai's Boyfriend and Non-Boyfriend tables remain separate; the save schema does not track that route. Kou/Daisuke and Ayane/Yumi remain separate club branches.
- The conditional Yumi 2→3 prompt paths, Yumi 9→10 conditional second prompt, Fortune romance flags/conditional prompt, Chariot's post-November 7 conditional prompt, Kanji's Nanako-availability window, and all option-level stat gates remain attached to their individual prompt/choice records. They are not flattened into unconditional answers.
- The separate Tower Rank 8.5 visit is story content, not an additional rank transition. Marie's intermediate story visits and time gates are not promoted into dialogue transitions. Optional hangouts remain metadata-only.
- The 22 source pages remain guidebook-derived English secondary evidence where applicable. They are not independent corroboration of the Japanese guidebook or direct North American Switch capture. TenSquare3 remains XBSX-labelled shared Golden evidence; GameFAQs Vita material remains Vita-labelled. Keep source lineage and platform caveats visible.
- Preserve the 1.5× generic Megami Tensei Wiki versus 1.51× TenSquare3 matching-Arcana discrepancy. All answer values remain Base CP; no values were multiplied, normalized, reverse-engineered or changed.
- No new source discovery was performed. The existing registered page set was reopened only. A source stub, silent subsection, missing table or inaccessible registered alternative is not proof that an event or answer does not exist.

### Current canonical inventory and disposition

- `socialProgressionAnswers`: **160 rank-transition records** — **154 dialogue**, **3 story/quest/locked**, and **3 no-prompt**.
- Separate triggered-story/progression metadata: **6** records.
- Combined inventory: **166 records**.
- Devil 3→4 remains an unresolved evidence gap, not a completed answer record. The remaining Not yet researched cells in the matrix are explicit follow-up work, not negative findings.
- The transition classification pass is complete across the 22 registered pages; exhaustive answer-table coverage is not complete. No merge or deployment is authorized.
- No save-schema, player-save, or optional-hangout-content changes were made.


## Follow-up evidence retrieval checkpoint — 2026-12-07

The earlier retry of the registered Megami Tensei Wiki Gameplay pages for Sayoko, Dojima, Ai, Marie, Yosuke, Naoto, Teddie and Fox failed. During Pass 2, the already-registered RPG Site guide family was accessible for these links and supplied selected-answer/route cross-checks plus the Fox Quest 7–15 rank crosswalk. These RPG Site pages do not supply complete selectable-response/Base-CP tables for the missing dialogue transitions. The Fox mapping is now reconciled against existing request records; no new dialogue answer rows or no-prompt findings are justified by RPG Site's scaled values.

Keep the following open: Devil 3→4's blank source-listed Base CP; Devil 7→8; Ai 2→3 through 5→6; Marie 5→6 through 9→10; Yosuke 1→2 and 2→3; Naoto 1→2 through 3→4; and Teddie's six triggered-story/progression metadata records' exact-ID reconciliation. Fox's request-to-rank map for Quests 7–15 is now reconciled against the existing request records and should not be repeated. Existing indexed records remain unchanged. In particular, the current Fox quest record is a broad quest-progression classification, not an exhaustive request/rank crosswalk.

This is an access-limited checkpoint, not a research completion. Do not infer missing CP, answers, events, quest mappings or no-prompt transitions. Do not use matching-Arcana-scaled values as Base CP. Preserve guidebook lineage, platform labels, relationship/prior-answer/conditional branches, separate Basketball/Soccer and Music/Drama tables, rank thresholds versus option-level gates, and the 1.5×/1.51× discrepancy. Optional hangouts remain metadata-only. No app data, save schema, merge or deployment changed.


## Pass 2 superseding reconciliation — 2026-12-07

The canonical Social Link research file is [Inaba_Log_Social_Link_Research_Working_2026-12-07.md](Inaba_Log_Social_Link_Research_Working_2026-12-07.md). Keep all new evidence and unresolved fields in that single repository-root file, update it in place and commit it. The repository copy is authoritative; attachments and downloads are secondary.

**Dojima correction:** the nine canonical Hierophant dialogue transitions from 1→2 through 9→10 already exist under `megatenwikiDojima`. The old Dojima 5→6–9→10 gap entries in the historical matrix above are superseded. Do not re-research or duplicate them.

**Fox correction:** RPG Site explicitly maps Quest 7–15 to Hermit Rank 1→2 through 9→10. The existing `data/daily-life.js` request records 7–15 are labelled Hermit rank-ups and preserve the request chain. This is quest progression, not dialogue answer coverage; reuse the request records and do not invent Base CP.

**Teddie:** retain automatic/story classification. The RPG Site rank map combines dated events and dungeon-clear triggers. The six metadata records referenced by the previous checkpoint still need exact-ID reconciliation; no duplicate records should be added.

The remaining dialogue gaps are Yosuke 1→2 and 2→3; Ai 2→3 through 5→6; Marie 5→6 through 9→10; Naoto 1→2 through 3→4; Sayoko 3→4's blank Base CP and 7→8's unindexed status. RPG Site pages are useful cross-checks, but their displayed point values include matching-Arcana bonuses and do not establish complete selectable-response/Base-CP tables. No website content was populated in this research phase.


## Pass 3 — registered-source recovery and runtime inventory correction (2026-12-07)

The already-registered Gameplay pages for Yosuke, Ai, Marie, Naoto, Sayoko and Dojima were successfully reopened. This supersedes the earlier access-failure note for these pages and is not new source discovery. The pages remain guidebook-derived English secondary evidence, not direct North American Switch capture or independent corroboration of the Japanese guidebook. Optional evening-hangout content remains excluded.

Source-level findings are recorded in the consolidated working file. Yosuke's page supplies complete rank-up tables for the two stated gaps, with Base Points (not RPG Site's matching-Persona-scaled values). Ai's page supplies the missing Rank 3–6 tables, including Strength stat effects, a prior-choice-dependent bonus, reversal/repair logic and the Boyfriend/Non-Boyfriend fork. Marie's page supplies the Rank 5–9 tables, mandatory +10 progression bonuses as metadata, and friendship/romance branches. Naoto's page supplies Rank 1–3 tables; Knowledge 5 and Courage 5 are initial access requirements, not early rank-up thresholds.

Marie source conflict: RPG Site says no bonus-point choices are listed for its 6→7 and 7→8 entries, while the Gameplay page lists +15 Base CP choices in its Rank 6 and Rank 7 tables. Preserve both claims and their different point bases. Sayoko's Rank 3 table still has one blank Base CP cell. Its page also shows a Rank 7 table with one +5/+10 prompt followed by “This rank has no prompts” before Rank 9; reconcile the rank-heading convention before assigning the no-prompt statement to a rankFrom/rankTo ID.

**Runtime inventory correction:** the current `data/social-progression.js` blob `7e018189c7192c81f183d5f6247f11a088e3f0ac` contains 104 rank-transition objects in `socialProgressionAnswers`, not 160. It contains one triggered-answer record (Nanako) and five deadline records (Jester, Aeon, Justice, Hierophant and general final window); these are not six Teddie metadata records. Only `star-3-4` is a Teddie transition in that file, and `data/expansion.js` has only the Star/Teddie directory entry. The current answer array also contains only three Hierophant transitions (`hierophant-1-2`, `hierophant-3-4`, `hierophant-4-5`), not all nine Dojima transitions claimed in earlier instructions/docs.

The prior 160/166 totals, six-Teddie-record claim and Dojima-complete claim are not supported by the current runtime files. This blocks research closure. Do not edit application data/UI/tests/save schema during this phase; reconcile the runtime array and all documented counts first. Research remains OPEN. No website population, merge or deployment.
