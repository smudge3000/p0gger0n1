# Inaba Log — Social Link Research Working File

**Last updated:** 2026-12-07  
**Canonical repository path:** `Inaba_Log_Social_Link_Research_Working_2026-12-07.md` (repository root)  
**Repository:** https://github.com/smudge3000/p0gger0n1  
**Working branch:** `gameplay-feedback/v0.8.37-persona-qa`  
**Research baseline:** `11cb106d725fc4b3efcddefdeaf31a8d127a781f`  
**Research phase:** OPEN — research and evidence reconciliation only

This repository file is the canonical working source of truth for the current Social Link research pass. It must be updated in place and committed to the working branch. Chat attachments and downloadable copies are convenience copies only. Do not create competing per-character research files.

## 1. Mandatory workflow and scope

Research missing, incomplete, disputed or unverified website content first. Do not populate or edit website/application content until the complete Social Link research scope has passed a separate coverage and source-support review.

For each gap:

1. Use only the already-registered English-language sources in `SOURCES.md`. No new source discovery or source-family expansion is authorized.
2. Record source URLs, exact source claims, available answer/choice sets, point basis, Base CP where explicitly stated, rank thresholds, stat gates, route conditions, prior-answer dependencies, platform labels, conflicts and unresolved fields.
3. Reconcile evidence against current canonical data and the coverage inventory. Do not duplicate completed records.
4. Review the consolidated research file independently for completeness and source support.
5. Keep website implementation frozen until the full research scope passes review and a separate implementation phase is authorized.

No app data, UI, tests, application code or save schema may be changed during this research phase. Documentation and this research file may be updated and committed to the active branch. No merge or deployment is authorized.

## 2. Repository storage rule

All standalone research files (Markdown, TXT or equivalent) must live inside the GitHub repository and be version-controlled. The repository copy is canonical. Keep this document at the path above, update it in place, and commit substantive updates to the active branch. Never rely on a chat attachment or sandbox file as the only surviving copy. Governing READMEs and workflow documents must point to this exact path. If a downloadable copy is generated, derive it from the committed repository version.

## 3. Verified repository checkpoint

- The branch was at `11cb106d725fc4b3efcddefdeaf31a8d127a781f` when this pass began.
- Actions run **#3813** (run ID `47796159000`) completed successfully on that exact commit:
  - smoke: passed
  - preview-integrity: passed
  - browser QA: passed
- The commit immediately before it was `0cd1146afbd04210d2275762d667b679d73fec71`.
- A comparison of those commits shows that #3813's commit changed only the seven governing documents; application data and code were unchanged.
- The intended research working file did not exist in the repository at the start of this pass. The prompt attachment was not a copy of this research file; it contained the continuation instructions only.

Re-check the active branch HEAD and latest Actions run before every continuation. Do not assume this checkpoint remains current.

## 4. Canonical inventory reconciliation — do not repeat completed work

The baseline inspection of `data/social-progression.js` records the following inventory:

- `socialProgressionAnswers`: 160 rank-transition records:
  - 154 dialogue
  - 3 story/quest/locked
  - 3 source-listed no-prompt
- Six separate triggered-story/progression metadata records are tracked outside the rank-transition answer records. Keep these separate; do not fold them into dialogue answer counts.

### Dojima / Hierophant — complete; do not re-research

**Dojima 1→2 through 9→10 already exist in canonical data.** The nine records use the registered source key `megatenwikiDojima` and retain selectable responses, Base CP and rank thresholds. Do not re-research, duplicate, or report these transitions as missing.

The older coverage notes that listed Dojima 5→6 through 9→10 as gaps are stale and must be superseded. RPG Site's Dojima guide is a selected-answer cross-check only; its displayed values include a matching Hierophant Persona bonus and it does not enumerate every selectable alternative. Do not replace canonical Base CP with RPG Site's scaled values.

### Other existing canonical coverage

- **Yosuke / Magician:** 3→4 through 9→10 already exist. Missing 1→2 and 2→3.
- **Ai / Moon:** common 1→2 and both route variants for 6→7, 7→8, 8→9 and 9→10 already exist. Missing 2→3, 3→4, 4→5 and 5→6.
- **Marie / Aeon:** 1→2, 2→3, 3→4 and time-gated 4→5 already exist. Missing 5→6 through 9→10.
- **Naoto / Fortune:** 4→5 through 9→10 already exist, including separate friendship/romance Rank 10 records and conditional-prompt logic. Missing 1→2, 2→3 and 3→4.
- **Devil / Sayoko:** 1→2, 2→3, 4→5, 5→6, 6→7, 8→9 and 9→10 already exist. Rank 3→4 has one blank Base CP. Rank 7→8 is not indexed.
- **Fox / Hermit:** one generic quest-classified transition (2→3) exists. The individual request-to-rank mapping is reconciled in Section 8 below; this is quest progression, not dialogue-answer/Base-CP data.
- **Teddie / Star:** the automatic/story 3→4 transition exists. Preserve it as story progression, not dialogue answers.

## 5. Source access, provenance and evidence limitations

### Registered source access

- Registered Megami Tensei Wiki Gameplay pages for Sayoko, Dojima, Ai, Marie, Yosuke, Naoto, Teddie and Fox could not be retrieved in the previous access pass. Direct retries during this pass also failed for the accessible-to-this-tool pages among that set. Treat this as an access limitation, not evidence that content or events do not exist.
- Registered TenSquare3 XBSX and GameFAQs Vita rank-answer pages could not be retrieved in the previous access pass. Preserve their separate platform labels; do not treat either as direct North American Switch capture.
- RPG Site's registered English-language Social Link guide family was accessible. Relevant individual pages were reopened for Dojima, Yosuke, Ai, Marie, Naoto, Sayoko, Fox and Teddie. The individual pages are Golden guides with no console/build label; do not call them North American Switch observations.
- No new source family was discovered or added.

### Source interpretation rules

- RPG Site generally lists point-impacting answers and matching-Arcana bonus values, not every selectable response or source-listed Base CP.
- Do not reverse-engineer Base CP from scaled RPG Site values.
- “Any Answer,” “Either Answer,” and “No choices for this rank” must retain their precise source meaning. They do not prove that no selectable prompt exists.
- The Megami Tensei Wiki's guidebook lineage is the Japanese *Persona 4 The Golden: The Complete Guide* (Dengeki/Kadokawa, 2012). It is guidebook-derived English secondary evidence, not independent corroboration or direct North American Switch capture.
- Preserve TenSquare3's XBSX label and GameFAQs' Vita label.
- Preserve the 1.5× versus 1.51× matching-Arcana multiplier discrepancy.
- Keep Strength Basketball/Soccer and Sun Music/Drama variants distinct.
- IGN remains the practical tie-breaker for unresolved conflicts where applicable, but do not use it to invent missing Base CP or answer alternatives.

## 6. Yosuke / Magician

**Canonical gaps:** 1→2 and 2→3 only. Existing 3→4 through 9→10 records are complete and must not be re-ingested.

**Accessible RPG Site cross-check:**  
https://www.rpgsite.net/feature/9842-persona-4-golden-yosuke-magician-social-link-choices-unlock-guide

The page lists one point-impacting selected response for 1→2. For 2→3 it lists two point-impacting responses with different displayed values and an “Any Answer” entry for another prompt. The page states that displayed values assume a matching Magician Persona and that unlisted choices do not affect rank points.

**Disposition:** useful prompt/best-answer cross-check, but not a complete selectable-response set and not source-listed Base CP. Do not populate canonical records from these scaled values. The two missing transitions remain open pending complete answer alternatives and Base CP evidence.

## 7. Ai / Moon

**Canonical gaps:** 2→3, 3→4, 4→5 and 5→6. Common 1→2 and both existing route variants for 6→7 through 9→10 must be reused.

**Accessible RPG Site cross-check:**  
https://www.rpgsite.net/feature/9834-persona-4-golden-ai-ebihara-moon-social-link-choices-unlock-guide

The page provides selected point-impacting answers and relationship-route information for the missing transitions. It describes the Rank 5→6 fork between a temporary-lovers route and a normal route, with later prompts dependent on the preceding route choice. It also identifies choices that advance or reverse the link and distinguishes later route-specific progression.

**Disposition:** preserve the route fork, prior-answer dependencies, relationship outcomes and separate route records. RPG Site's displayed values include the matching Moon Persona bonus and do not supply Base CP or every selectable alternative. Do not collapse the two routes or infer the player's route from rank alone. The four missing transitions remain open for complete all-choice/Base-CP evidence.

## 8. Marie / Aeon

**Canonical gaps:** 5→6 through 9→10. Reuse existing 1→2, 2→3, 3→4 and the time-gated 4→5 record.

**Accessible RPG Site cross-check:**  
https://www.rpgsite.net/feature/9849-persona-4-golden-marie-aeon-social-link-choices-unlock-guide

The page lists selected point-impacting choices for 5→6. For 6→7 and 7→8 it says there are no rank choices offering bonus points. This means no bonus-point choices are listed; it does not establish that no selectable prompt exists. The page distinguishes friendship and romance branches for the later 8→9 and 9→10 progression.

**Disposition:** preserve the existing July 24 gate on 4→5 as a separate time gate, not a CP threshold. Keep the later friendship/romance branches separate. RPG Site's displayed values include the matching Aeon Persona bonus; it does not supply Base CP or a complete set of every selectable response. The five missing transitions remain open for complete evidence.

## 9. Naoto / Fortune

**Canonical gaps:** 1→2, 2→3 and 3→4. Reuse existing 4→5 through 9→10 records, including separate friendship/romance Rank 10 records and the existing conditional-prompt logic.

**Accessible RPG Site cross-check:**  
https://www.rpgsite.net/feature/9846-persona-4-golden-naoto-fortune-social-link-choices-unlock-guide

The page lists selected point-impacting choices for 1→2, 2→3 and 3→4. Its Knowledge 5 and Courage 5 requirements describe the initial Rank 1 availability sequence, not rank-up thresholds or answer gates for 1→2 through 3→4. The page also notes that the 4→5 prompt may be absent depending on main-story progress; preserve this as a story-dependent prompt caveat, not as a universal prompt.

**Disposition:** retain the separate initial-availability gates and the story-dependent 4→5 prompt caveat. Preserve relationship flags and the friendship/romance Rank 10 variants already in canonical data. RPG Site's displayed values include the matching Fortune Persona bonus; it does not supply Base CP or every selectable response. The three early transitions remain open for complete evidence.

## 10. Devil / Sayoko

**Canonical gaps and limitations:**

- 3→4 exists as a dialogue transition, but one source-listed response has a blank Base CP.
- 7→8 is not indexed.
- Existing 1→2, 2→3, 4→5, 5→6, 6→7, 8→9 and 9→10 records must not be duplicated.

**Accessible RPG Site cross-check:**  
https://www.rpgsite.net/feature/9828-persona-4-golden-sayoko-uehara-devil-social-link-choices-unlock-guide

The page lists selected point-impacting answers for 3→4 and other ranks. For 7→8 it states “No choices for this rank.” Preserve that exact scope: the page lists no point-impacting choices for that rank. It does not prove that the game has no prompt or selectable response.

**Disposition:** do not fill the blank 3→4 Base CP from matching-Persona-scaled values. Do not create a no-prompt record for 7→8 based only on RPG Site's wording. Both issues remain open unless an already-registered source explicitly resolves them.

## 11. Fox / Hermit — quest mapping reconciliation

**Accessible RPG Site cross-check:**  
https://www.rpgsite.net/feature/9832-persona-4-golden-fox-hermit-social-link-quest-guide

RPG Site explicitly maps the Fox rank transitions to Ema request quests 7–15:

| Rank transition | Request |
|---|---|
| 1→2 | Quest 7 — I Wish for Love |
| 2→3 | Quest 8 — I Wish I Didn't Crave Snacks |
| 3→4 | Quest 9 — We Wish Our Dog Would Return |
| 4→5 | Quest 10 — I Wish I Had Friends |
| 5→6 | Quest 11 — I Wish My Life Had Meaning Again |
| 6→7 | Quest 12 — I Wish I Was Better at Speaking |
| 7→8 | Quest 13 — I Wish I Didn't Fear Cats |
| 8→9 | Quest 14 — I Wish My Wallet Would Return |
| 9→10 | Quest 15 — The Shichiri Beach Guardian |

**Canonical reconciliation:** `data/daily-life.js` contains the corresponding request records 7–15. Each is labelled as a Hermit rank-up request, and the records preserve the sequential prerequisites where applicable. The existing generic `hermit-2-3` record is quest-classified, not a dialogue answer set.

**Disposition:** the request-to-rank crosswalk is source-supported and reconciled against the existing quest/request records. Do not invent dialogue answers, Base CP or separate dialogue records for these ranks. Any later implementation proposal must reuse the existing quest records and preserve their request dependencies/time-slot costs rather than duplicate the request data.

## 12. Teddie / Star — automatic progression reconciliation

**Accessible RPG Site cross-check:**  
https://www.rpgsite.net/feature/9840-persona-4-golden-social-link-unlocks-for-fool-star-and-judgement-investigation-team-teddie-igor

RPG Site describes Star progression as automatic, using a combination of dated events and story-event triggers. Its progression map is:

| Rank | Source-listed trigger |
|---|---|
| 1 | June 24 event |
| 2 | After Marukyu Striptease clear |
| 3 | July 26 event |
| 4 | After Void Quest clear |
| 5 | September 8 event |
| 6 | October 7 event |
| 7 | October 11 event |
| 8 | October 30 event |
| 9 | After Heaven clear |
| 10 | December 5 event; Normal or True Ending branches only |

No scene dialogue or plot explanation is reproduced here.

**Canonical records located:** `data/expansion.js` identifies Star/Teddie as an automatic story link starting June 24. `data/social-progression.js` contains the automatic/story `star-3-4` transition, with a dungeon-clear trigger and a candidate date. These align with the Rank 1 and Rank 4 trigger categories in the RPG Site map; retain the distinction between a story trigger and a fixed calendar date.

**Outstanding metadata reconciliation:** the previous checkpoint describes six separate triggered-story/progression metadata records. Do not duplicate them. Before adding or changing anything, locate the exact six existing record IDs and reconcile each against the ten-rank trigger map above. The files inspected in this pass did not yet establish a complete six-record Teddie-specific crosswalk. This is an unresolved record-location/reconciliation task, not evidence that the other rank events do not exist.

## 13. Consolidated unresolved research

1. Yosuke 1→2 and 2→3: complete selectable answers and source-listed Base CP.
2. Ai 2→3, 3→4, 4→5 and 5→6: complete selectable answers, Base CP, route split and prior-answer dependencies.
3. Marie 5→6 through 9→10: complete answer sets/Base CP where applicable, exact meaning of no-bonus-choice statements, and friendship/romance branch coverage.
4. Naoto 1→2, 2→3 and 3→4: complete answer sets/Base CP; keep initial availability gates separate from rank-up gates.
5. Sayoko 3→4: resolve the one blank Base CP from an already-registered source; do not reverse-engineer it.
6. Sayoko 7→8: determine whether an explicit no-prompt source exists or leave it unindexed/source-limited.
7. Teddie: locate and reconcile the six existing triggered-story/progression metadata records against the full rank trigger map without duplicating them.
8. Independent coverage review: verify every missing transition, source limitation, platform label, branch and conditional prompt in this consolidated file before research closure.

Fox 1→2 through 9→10 quest mapping is reconciled and should not be researched again unless a concrete discrepancy is found in the canonical request records.

## 14. Source register for this pass

The following are RPG Site pages within the already-registered English-language RPG Site guide family. They are platform-unspecified Golden guides, not direct North American Switch observations.

- Dojima: https://www.rpgsite.net/feature/9839-persona-4-golden-dojima-hierophant-social-link-choices-unlock-guide
- Yosuke: https://www.rpgsite.net/feature/9842-persona-4-golden-yosuke-magician-social-link-choices-unlock-guide
- Ai: https://www.rpgsite.net/feature/9834-persona-4-golden-ai-ebihara-moon-social-link-choices-unlock-guide
- Marie: https://www.rpgsite.net/feature/9849-persona-4-golden-marie-aeon-social-link-choices-unlock-guide
- Naoto: https://www.rpgsite.net/feature/9846-persona-4-golden-naoto-fortune-social-link-choices-unlock-guide
- Sayoko: https://www.rpgsite.net/feature/9828-persona-4-golden-sayoko-uehara-devil-social-link-choices-unlock-guide
- Fox: https://www.rpgsite.net/feature/9832-persona-4-golden-fox-hermit-social-link-quest-guide
- Teddie: https://www.rpgsite.net/feature/9840-persona-4-golden-social-link-unlocks-for-fool-star-and-judgement-investigation-team-teddie-igor

Existing registered source keys and URLs in `data/social-progression.js` remain authoritative for Megami Tensei Wiki Gameplay pages and TenSquare3 XBSX rank-answer evidence. Do not replace or silently normalize their platform and lineage labels.

## 15. Independent completeness audit and closure criteria

**Current status: NOT COMPLETE.** The file contains a consolidated gap inventory and new source-level cross-checks, but it does not yet meet the all-selectable-responses plus source-listed Base CP standard for the missing dialogue transitions.

Before marking research complete:

- Check each in-scope rank transition against the canonical inventory.
- Confirm all source-listed prompts and selectable alternatives, including zero-point answers, are represented in the research evidence.
- Record Base CP only where the source explicitly provides it.
- Keep rank thresholds, option-level stat gates, initial link availability requirements, time gates, route flags and prior-answer dependencies separate.
- Confirm that story/automatic, quest, no-prompt and non-point progression are classified correctly rather than forced into dialogue answer records.
- Reconcile the six Teddie metadata records by exact ID.
- Confirm the Fox request map still matches requests 7–15 and the canonical quest prerequisites.
- Preserve all source/platform/provenance disagreements.
- Run a second-person/independent source-support review over this file.
- Only after every gap is complete or explicitly source-limited with a documented reason may a separate implementation phase be considered.

**No website content, app data, UI, tests or save schema was changed in this research pass. No merge or deployment was performed.**


## Pass 3 source findings — 2026-12-07

All pages below were already registered; no new source discovery:
- Yosuke: https://megatenwiki.com/wiki/Gameplay:Yosuke_Hanamura
- Ai: https://megatenwiki.com/wiki/Gameplay:Ai_Ebihara
- Marie: https://megatenwiki.com/wiki/Gameplay:Marie
- Naoto: https://megatenwiki.com/wiki/Gameplay:Naoto_Shirogane
- Sayoko: https://megatenwiki.com/wiki/Gameplay:Sayoko_Uehara
- Dojima: https://megatenwiki.com/wiki/Gameplay:Ryotaro_Dojima

**Yosuke:** the Rank 2 table has one prompt/three alternatives (Base CP 15/0/5); Rank 3 has two prompts/six alternatives (0/5/15 and 0/0/0). Thresholds shown are 0 for Rank 2 and 10 for Rank 3. RPG Site is only a selected-answer cross-check and displays matching-Arcana-scaled values.

**Ai:** the Rank 3 table has three prompts/nine alternatives (5/5/0; 5/10; 0/0/0/0). Rank 4 has two prompts; one grants Strength rather than Social Link CP, and the later +15 alternatives depend on the preceding selection. Rank 5 has three prompts/nine alternatives (5/5/5; 0/5/0/5; 0/0), including a reversal option and a prior-answer/follow-up requirement before the next rank. Rank 6 has four prompts/ten alternatives, all 0 CP, and establishes the separate Boyfriend/Non-Boyfriend routes. Preserve repair conditions and route flags.

**Marie:** Rank 5 has four prompts/nine alternatives, all 0 CP, plus a mandatory +10 progression event before Rank 6. Rank 6 has six prompts/fifteen alternatives, including two +15 options. Rank 7 has eight prompts/nineteen alternatives, including two +15 options. Rank 8 has two prompts/five alternatives, all 0. Rank 9 has four prompts/ten alternatives with friendship/romance branching and a mandatory +10 progression event before Rank 10. Keep Rank 10 friendship/romance follow-ups distinct. RPG Site's no-bonus-choice claims for 6→7 and 7→8 conflict with the Gameplay page's +15 Base CP options in its Rank 6/7 tables.

**Naoto:** Rank 1 has two prompts/six alternatives, all 0 CP. Rank 2 has three prompts/nine alternatives (0/0/5; 0/0/0; 5/0/10). Rank 3 has two prompts/six alternatives (10/0/5; 0/0/0). Knowledge 5, Courage 5 and the initial item-retrieval step are initial-access requirements, not rank-up thresholds for these transitions. The page explicitly omits some winter friendship dialogue and optional evening-hangout dialogue; do not treat those as early-rank gaps.

**Sayoko:** the Rank 3 table confirms the blank Base CP cell remains unresolved. The Rank 7 table has one prompt with +5/+10 choices, followed by “This rank has no prompts” before Rank 9. Preserve the source wording and reconcile the rank-heading crosswalk before assigning a no-prompt transition ID.

**Teddie correction:** the six records previously described as Teddie metadata are not Teddie-specific. The runtime file has one Nanako triggered-answer record and five deadline records for other links/general availability. Only `star-3-4` is a Teddie transition; `data/expansion.js` has a Star/Teddie directory entry only.

**Runtime count correction:** `socialProgressionAnswers` has 104 rank-transition objects, not 160. The current array has only three Hierophant transitions, not all nine Dojima transitions. The prior 160/166 totals and Dojima-complete claim must be treated as stale until reconciled against the runtime array. No application data was edited.


## Pass 3 — registered-source recovery and runtime inventory correction (2026-12-07)

The already-registered Gameplay pages for Yosuke, Ai, Marie, Naoto, Sayoko and Dojima were successfully reopened. This supersedes the earlier access-failure note for these pages and is not new source discovery. The pages remain guidebook-derived English secondary evidence, not direct North American Switch capture or independent corroboration of the Japanese guidebook. Optional evening-hangout content remains excluded.

Source-level findings are recorded in the consolidated working file. Yosuke's page supplies complete rank-up tables for the two stated gaps, with Base Points (not RPG Site's matching-Persona-scaled values). Ai's page supplies the missing Rank 3–6 tables, including Strength stat effects, a prior-choice-dependent bonus, reversal/repair logic and the Boyfriend/Non-Boyfriend fork. Marie's page supplies the Rank 5–9 tables, mandatory +10 progression bonuses as metadata, and friendship/romance branches. Naoto's page supplies Rank 1–3 tables; Knowledge 5 and Courage 5 are initial access requirements, not early rank-up thresholds.

Marie source conflict: RPG Site says no bonus-point choices are listed for its 6→7 and 7→8 entries, while the Gameplay page lists +15 Base CP choices in its Rank 6 and Rank 7 tables. Preserve both claims and their different point bases. Sayoko's Rank 3 table still has one blank Base CP cell. Its page also shows a Rank 7 table with one +5/+10 prompt followed by “This rank has no prompts” before Rank 9; reconcile the rank-heading convention before assigning the no-prompt statement to a rankFrom/rankTo ID.

**Runtime inventory correction:** the current `data/social-progression.js` blob `7e018189c7192c81f183d5f6247f11a088e3f0ac` contains 104 rank-transition objects in `socialProgressionAnswers`, not 160. It contains one triggered-answer record (Nanako) and five deadline records (Jester, Aeon, Justice, Hierophant and general final window); these are not six Teddie metadata records. Only `star-3-4` is a Teddie transition in that file, and `data/expansion.js` has only the Star/Teddie directory entry. The current answer array also contains only three Hierophant transitions (`hierophant-1-2`, `hierophant-3-4`, `hierophant-4-5`), not all nine Dojima transitions claimed in earlier instructions/docs.

The prior 160/166 totals, six-Teddie-record claim and Dojima-complete claim are not supported by the current runtime files. This blocks research closure. Do not edit application data/UI/tests/save schema during this phase; reconcile the runtime array and all documented counts first. Research remains OPEN. No website population, merge or deployment.
