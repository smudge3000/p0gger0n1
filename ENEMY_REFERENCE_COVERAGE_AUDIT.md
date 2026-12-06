# Enemy reference coverage audit — 2026-12-06

## TL;DR

The current enemy reference contains **60 indexed enemy records across three areas**, but that is a working dataset, not a complete-game denominator:

- **14 Castle** records: level, HP and weakness fields; no structured floor map.
- **21 Bathhouse area** records: level, HP and weakness fields; the separate floor index independently lists all 21 unique normal/rain-only enemies across ten floors.
- **25 third-dungeon area** records: level, HP, weakness, floor-band and affinity-note fields. The v0.8.37 candidate now exposes a bounded Marukyu floor selector backed only by these existing floor bands.
- **24 quest enemy-drop route records** already exist in the quest-item dependency crosswalk. These are guide-reported routes, not guaranteed drops or proof of drop rates/repeatability.
- **No enemy skill lists** are structured in the current 60-row enemy dataset.
- Blank weakness fields and missing notes mean **not recorded in this field**, not neutral affinity or proof that no weakness/resistance exists.

No new sources were discovered, no canonical enemy or quest records were changed, and no direct North American Switch verification is claimed.

## Scope and method

Audited the existing candidate-branch data and its registered evidence notes only:

- `index.html`: `shadows` enemy records and the current Combat/Enemies & Floors renderer.
- `data/expansion.js`: `thirdShadows` Marukyu records.
- `data/bathhouse.js`: ten-floor Bathhouse area normal/rain-only encounter and chest index.
- `data/daily-life.js`: 69 quest records and `questItemDependencies`.
- `SOURCES.md`: existing enemy/floor provenance and explicit limitations.
- `ITEM_ACQUISITION_RESEARCH_AUDIT.md`: Q1–69 item-route crosswalk and unresolved dependencies.

This is a field-coverage audit of the current repository, not a claim that all in-game enemies or all source pages have been exhaustively enumerated.

## Current record coverage

| Area | Records | Weakness recorded | Weakness blank | Other notes | Floor data in enemy record |
|---|---:|---:|---:|---:|---|
| Castle | 14 | 12 | 2 | 4 | No structured floor field; a few source notes mention bands |
| Bathhouse area | 21 | 17 | 4 | 9 | Separate ten-floor encounter index |
| third-dungeon area | 25 | 15 | 10 | 22 | Floor bands on all 25 records |
| **Total** | **60** | **44** | **16** | **35** | Mixed by area |

The 60-row count is the current indexed dataset size, **not** a full-game expected count. No source-supported total enemy denominator has been established here. Do not turn the missing rows or blank fields into negative facts.

### Affinity detail

- Castle/Bathhouse's six-field enemy rows have one weakness string and one free-text note. Four notes add affinity-like context (for example, null, drain, repel or resist statements); the rest are encounter labels, quest/material notes, rarity notes or floor hints.
- Marukyu's 25 records have 15 non-empty weakness fields and 10 blank weakness fields. Twenty-two records carry free-text notes; those notes include resist, absorb, reflect, null and rainy-only context. Multiple affinity terms can appear in one note.
- These note fields are not a normalized affinity matrix. Do not display a missing element as normal damage, or convert prose into structured resistance values without field-by-field evidence review.
- The records do not contain enemy skill/attack lists, ailment susceptibility matrices, drop rates, drop probabilities, guaranteed-drop flags, or repeatability conditions.

## Floor and encounter coverage

### Bathhouse area

The existing `data/bathhouse.js` reference contains ten floors, 95 normal-spawn occurrences representing 18 unique enemies, and 17 rainy-only occurrences representing three unique enemies. Together these are 21 unique names, matching the 21 Bathhouse enemy rows in `index.html`.

This is useful positive encounter-presence evidence, not an item-drop table. It also contains regular and rare chest contents. Keep chest contents distinct from enemy drops. The current UI's reached-floor filter is appropriately based on this floor index and the player's explicit highest-reached setting.

Known encounter-versus-quest-floor differences remain unresolved, including:
- the Bathhouse enemy with the Thick Hide route: floor index and quest item route do not have identical floor bands.
- the Bathhouse enemy tied to Q29: floor index and Q29's item-route band differ.

These are not proof that either source is wrong; they describe different evidence types and should remain source-scoped.

### third-dungeon area

All 25 existing `thirdShadows` rows include a floor-band field, alongside level, HP, listed weakness and a short affinity/encounter note. At the time of the original audit, the Combat UI displayed the band but did not offer a selector. The v0.8.37 candidate now exposes 1F–10F and Any/special filtering using only these existing strings.

A later UI pass may expose a Marukyu floor filter using these existing bands, but must preserve:
- comma-separated/disjoint bands (for example, an enemy present on 1–2F and 7–10F);
- rain-only conditions;
- broad bands such as 3–10F;
- the special `Any` floor value;
- the Vita-labelled provenance in `SOURCES.md`.

Do not silently treat an inclusive band as proof of exact spawn frequency, or infer that an enemy appears on every encounter roll.

### Castle

The 14 Castle records have no structured floor-band field. A small number of quest or note records include guide-reported floor ranges, but there is no complete Castle floor index in the current audited data. Do not create a Castle floor selector from those fragments.

## Quest-material and enemy-drop coverage

The current `questItemDependencies` crosswalk contains **24 enemy-drop role records** across Q4, Q5, Q6, Q16, Q17, Q23, Q24, Q26, Q27, Q28, Q29, Q35, Q36, Q39, Q44, Q48, Q49, Q50, Q51, Q52, Q56, Q57, Q58 and Q59. The crosswalk preserves each route's enemy, area/floor wording, source label, platform caveat and known conflict where recorded.

These routes are useful quest-navigation evidence, but:
- they do not establish drop rate, guaranteed drop, repeatability, or exact encounter conditions unless a source explicitly does so;
- a quest material may be separate from a Daidara sale-to-unlock quantity or an optional equipment goal;
- Q47 Power Rock and Q51 Fine Coal share a documented enemy drop-state dependency; finish Q47 before accepting Q51, following the existing source-scoped warning;
- Q33, Q34, Q46, Q47, Q62, Q63 and Q66 include separate material-sale, purchase, hand-in or exchange steps; do not collapse these into one generic drop route;
- Q60/Q67 Guardian consumption and reuse remain unresolved.

At the original audit baseline, only three enemy notes carried explicit numbered quest references. The v0.8.37 candidate now derives additional direct Quest Journal shortcuts from exact-name matches in the existing route records, including separately labelled equipment-unlock material routes. Routes without a matching indexed enemy record remain available through the existing Quest Journal/Inventory crosswalk.

### Farming coverage

The repository supports a **quest-target lookup** for the 24 enemy-drop routes above. It does not support a general farming recommender:
- no drop rates or expected battles are indexed;
- no guaranteed/repeatable drop behavior is established;
- enemy presence and item-drop floor bands sometimes differ;
- rare Shadows, rain-only spawns and quest-state-dependent drop changes need separate conditions;
- some material quantities are reserved for hand-in while additional quantities are sold to unlock equipment.

The correct current presentation is “source-reported quest target / route” with its caveat, not “best farm”, “guaranteed drop” or “farm X on floor Y”.

## Source and platform boundaries

- The Marukyu floor/level/HP/affinity data is attributed in `SOURCES.md` to the existing GameFAQs Persona 4 Golden Dungeons guide, which is Vita-labelled. It is not direct North American Switch evidence.
- The Bathhouse ten-floor normal/rainy encounter and chest reference is attributed to the already-registered Persona 4 Golden Wiki dungeon-floor reference. Its source URL is intentionally omitted from the spoiler-safe source index as already documented.
- Quest enemy-drop routes reuse the already-registered RPG Site and GameRiv Golden quest guides, with platform/build unspecified where the source does not state one. Existing per-quest disagreements and other registered-source caveats remain authoritative.
- Castle enemy record provenance is not fully field-levelled in the current six-column array. Do not assign a source to an individual Castle weakness or floor note unless its existing registered record explicitly supports that attribution.
- No new sources were discovered or added. No direct North American Switch capture was performed.

## Practical gaps and next evidence actions

1. **Enemy-to-quest linking — implemented in v0.8.37:** exact-name matches from existing routes now provide direct Quest Journal shortcuts. Route floors, source, platform and caveat remain visible; links do not imply guaranteed drops.
2. **Marukyu floor filtering — implemented in v0.8.37:** the selector uses only the existing 25 floor-band strings and preserves disjoint ranges, rain-only flags and `Any`.
3. **Castle coverage:** keep area-level navigation until a complete, registered floor reference can support a floor selector. Existing quest-specific fragments can remain clearly labelled as quest-route evidence.
4. **Affinity normalization:** only normalize individual resistance/absorb/reflect/null claims after a source-level comparison. Preserve all current free-text notes until that audit is complete.
5. **Enemy skills and drop behavior:** remain explicit data gaps. Do not add skill lists, ailment immunities, rates, guarantees or farming rankings from inference.
6. **Audit the source owner before changing records:** update `SOURCES.md` and the relevant research ledger with any material provenance/status change. Keep UI display rules, source confidence, player Seen state and encounter-confirmation safeguards separate.

## Disposition

- **Evidence coverage audit:** complete for the current enemy records and existing quest enemy-drop crosswalk.
- **Canonical data changes:** none.
- **New sources:** none.
- **UI changes:** none in this audit.
- **North American Switch verification:** not performed.
- **Next practical candidate:** enemy-to-quest navigation and a bounded Marukyu floor selector, subject to explicit implementation authorization; otherwise retain the current tested UI.


## 2026-12-06 — enemy navigation and floor-filter implementation

The scoped v0.8.37 candidate UI work now uses the existing evidence without changing canonical records:

- Enemy cards derive direct Quest Journal shortcuts from exact enemy-name matches in existing item routes whose route text identifies the enemy. Matching quest hand-in routes are included as well as rows labelled enemy drop.
- Existing equipment-unlock material routes are shown separately when the indexed enemy is explicitly named in the route location. They are labelled **Equipment-unlock material**, not as quest drops.
- Each route retains its quest ID/title, item and quantity, route/location, source, platform label and existing caveat. A shortcut opens the existing Quest Journal record; it does not change quest status or mark an item collected.
- Encounter and affinity notes remain a separate card section. Missing weakness fields remain “not recorded”, and the UI does not add drop rates, guarantees, skills, or farming recommendations. The weakness filter also labels these blank fields **Unrecorded**, not `None`.
- The Marukyu view now offers numbered floor filters 1F–10F and a separate **Any / special** option, using only the 25 existing floor-band strings. Comma-separated/disjoint ranges are parsed as written; rain-only conditions and full source-reported floor bands are displayed on the cards.
- The Marukyu floor note explicitly retains the Vita-labelled source limitation and states that the bands do not establish encounter frequency or direct North American Switch behavior. Castle remains area-level; the Bathhouse reached-floor filter is unchanged.
- Daily Plan remains the primary landing experience. Dungeon Hub, Boss Guide, Persona preparation and existing enemy cards remain connected.

No new sources or canonical enemy, quest or Persona records were added or changed. The service-worker cache key was refreshed for the UI update. The audit's data coverage counts and limitations remain unchanged. Implementation is a candidate-branch usability layer, not a new evidence claim or a general farming model.


## Exact-head verification — 2026-12-06

The v0.8.37 candidate passed exact-head Actions [#3463](https://github.com/smudge3000/p0gger0n1/actions/runs/47714464209) on `6dfbc528083381f609186e4a225a795c5348c44f`: 1,208/1,208 smoke checks, archived preview integrity (24 scripts / 27 offline assets), desktop/mobile browser QA, Marukyu numbered/Any filtering, disjoint/rain-only behavior, exact-name Quest Journal navigation with source/platform/caveat visibility, and existing Bathhouse reached-floor behavior. Offline reload passed with 30 cached assets and zero browser errors; screenshots are in [artifact 16013889022](https://github.com/smudge3000/p0gger0n1/actions/runs/47714464209/artifacts/16013889022).

No canonical data modules changed relative to the starting candidate checkpoint, no new sources were added, and no direct North American Switch verification is claimed. The Boss Guide remains the next gameplay-feedback priority for a separate evidence and usability audit.


## Boss Guide coverage and usability audit — 2026-12-06

- The Boss Guide is a small legacy set of manually written encounter notes, not a complete boss database. It previously mixed preparation, in-battle actions and follow-up in short paragraphs and placed encounter-specific Tarunda/Rakunda advice in one shared checklist.
- Existing coverage is limited: Encounter 1 records avoiding Fire/Wind, Tarunda/defensive buffs, a dangerous multi-target attack and a room-reward check; Encounter 2 records magic, guarding after Power Charge, door instructions and a final-floor note (Normal 24–27, elemental coverage, attack debuffs, poison/rage cures, save-first); the optional encounter records Electric attacks, save-first and an area reward check. No structured party roles, complete affinity tables, boss skill lists, reward names/quantities or full telegraph sequences exist in these UI records.
- Registered boss references already present in SOURCES.md include Neoseeker Void Quest (platform unspecified), MTWildwood community boss profile (community summary), TenSquare3 August boss route (XBSX-labelled), Twinfinite supplementary boss guide (PC-era supplementary), Megami Tensei Wiki boss profile (affinity disagreement with MTWildwood) and GameFAQs PC boss walkthrough (PC-labelled). These references are not currently mapped claim-by-claim to the legacy Boss Guide cards. No boss-specific IGN tie-breaker claim is attached because no applicable registered IGN boss page is mapped to these cards.
- UI now separates existing facts into Before / During / After phases, moves encounter-specific debuff advice out of the shared supplies checklist, keeps the shared checklist to HP/SP/cures, and displays the missing per-claim source/platform/confidence metadata as an explicit limitation.
- Dungeon Hub, Enemies & floors and Persona preparation links remain visible. Each encounter confirmation remains independent; optional encounter date visibility and identity safeguards are unchanged. Later-area content remains a gated generic placeholder until separately researched.
- Smoke regression coverage now checks phase headings, navigation, provenance caveat, unknown-field language and the optional encounter gate. Responsive layout uses two columns on desktop and one on mobile.
- No new sources, canonical gameplay data, boss mechanics, save fields, PR changes, merges or deployments. No direct North American Switch verification. Manual physical-device/accessibility QA remains outstanding.

See BOSS_GUIDE_COVERAGE_AUDIT.md for the full coverage matrix and limitations.
