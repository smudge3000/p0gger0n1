## Current-HEAD verification follow-up — 2026-12-06

- Actions [#3501 / 47717669549](https://github.com/smudge3000/p0gger0n1/actions/runs/47717669549) ran on exact documentation HEAD `4191281135946cf00265daf1df9edea3db2b68ee`. All three jobs passed: smoke **1,214/1,214**, preview integrity (**24 scripts / 27 offline assets**), and desktop/mobile Playwright browser QA. Offline reload passed, browser errors **0**, and screenshot artifact [16015719799](https://github.com/smudge3000/p0gger0n1/actions/runs/47717669549/artifacts/16015719799) was uploaded.
- The run log confirms checkout of the exact SHA above. This is distinct from #3496, which verified app/test commit `9e8797093098ba2f1f528486dc07e4e969145c8b`; #3501 verifies the later documentation HEAD with unchanged application behavior.
- Browser QA preserved the Boss Guide and Daily Plan navigation, mobile combat dock, date/rescue save persistence, offline reload, and zero browser errors. No application, gameplay-data, or save-schema changes were made in this follow-up.
- The #3501 screenshots include desktop/mobile Boss Guide, Daily Plan, Dungeon Hub, Combat, Calendar, Persona Level Guide, and Social Links. Artifact is the source of truth for the exact current-HEAD captures.
- No merge or deployment. PR #87 remains untouched; PR #107 remains draft. GitHub Pages only; never Netlify.

---

## Final v0.8.37 Boss Guide verification — 2026-12-06

- **Exact-head Actions PASS:** run [#3496 / 47717203133](https://github.com/smudge3000/p0gger0n1/actions/runs/47717203133) ran on exact candidate head `9e8797093098ba2f1f528486dc07e4e969145c8b`: smoke **1,214/1,214**, archived preview integrity passed (**24 scripts / 27 offline assets**), desktop/mobile Playwright browser QA passed, offline reload passed, and browser errors **0**. Screenshot artifact: [16015713747](https://github.com/smudge3000/p0gger0n1/actions/runs/47717203133/artifacts/16015713747).
- Desktop and mobile assertions passed for exactly one reached-gated later-area placeholder, encounter phase visibility after individual confirmation, evidence caveats, and responsive layout. Encounter confirmation and identity/spoiler safeguards remain separate.
- Screenshot review: desktop shows one placeholder and clean two-column layout. Mobile capture begins at the top and stacks the cards correctly; the fixed bottom navigation is captured at its viewport position across the full-page image, partially overlaying the long screenshot. This is a full-page capture artifact; browser assertions and mobile rendering checks passed.
- Actions #3483 remains the earlier pre-fix pass on `d249c5c8e2ddf6c932ed03dfe735c52bfc6fcc5`. Actions #3490 remains a separate documentation-scope failure (1,213/1,214; preview integrity passed; browser QA skipped) on `9c247be2e719dc5399a462b23927ef98d81d6a10`; its README wording issue was corrected afterward. The app/test-only run on `1e79a6b535b713b28d61da963d337b2cf50a278e` was cancelled. None of these older outcomes supersedes the exact-head #3496 PASS.
- Evidence limitations remain unchanged: Encounter 1 and Encounter 2 are unattributed; optional encounter Electric/save-first claims remain unverified; keep the separate later-encounter source cluster separate from the generic placeholder; preserve platform labels and Physical/Almighty disagreement; IGN tie-breaker not applied because no applicable registered boss page was accessible.
- No new sources, gameplay-data/save-schema changes, merge, or deployment. PR #87 untouched; PR #107 remains draft. GitHub Pages only; never Netlify.

---

# Boss Guide coverage and evidence map — 2026-12-06

## Scope and current UI

The Boss Guide remains a small, manually written encounter-note set, not a complete boss database. Its current player-facing cards are intentionally neutral:

- **Encounter 1 · first area:** Tarunda/defensive preparation; avoid Fire and Wind; watch for a dangerous multi-target attack; check the room for the recorded reward.
- **Encounter 2 · second area:** save-first reminder; advisory Normal level 24–27; elemental coverage and poison/rage cures; use magic; guard after Power Charge; maintain attack debuffs; follow the game's door instructions.
- **Optional encounter:** save-first reminder; Electric attacks are suggested; check the area for the recorded reward. The card has its own reached-encounter confirmation.
- **Later-area boss reference:** generic placeholder only, gated by the existing reached-area flag. It must not be populated from an unrelated encounter's source cluster.

Each individual encounter confirmation remains independent. Identity names remain separately gated. The shared checklist remains general HP/SP/cures only. The links to Dungeon Hub, Enemies & floors, and Persona preparation remain visible. Daily Plan remains the primary user workflow.

## Claim-to-encounter mapping

| Current UI entry | Registered evidence that can be assigned | Disposition |
|---|---|---|
| Encounter 1 · first area | No boss-specific registered page can be tied to this anonymized card without inferring its identity. | Keep all current tactical notes as legacy guide-derived prompts. Source, platform and confidence remain unassigned at claim level. Do not infer weakness, resistance, attack cue, role or reward details beyond the text already present. |
| Encounter 2 · second area | No boss-specific registered page can be tied to this anonymized card without inferring its identity. Last Word on Gaming and Evergamer provide general boss-level comparisons, but their named rows cannot be attached to this neutral card. | Keep 24–27 on Normal as advisory legacy guidance, not a mandatory gate or independently verified range. Magic, Power Charge guarding, attack debuffs, poison/rage cures and door instructions remain unverified at claim level. |
| Optional encounter | The already-registered Megami Tensei Wiki TV World reference lists the optional encounter's spawn timing and reward. The existing research ledger separately records the next-TV-entry condition. | Availability/reward context is source-supported, with platform/build unspecified and no direct North American Switch capture. The registered TV World page does **not** support the Electric recommendation or save-first instruction; leave both unverified. Preserve the existing date-visibility and reached-encounter gates rather than changing them from incomplete evidence. |
| Later-area boss reference | No source is mapped to this generic placeholder. | Keep it generic and gated. Do not attach the separate Void Quest boss source cluster or reveal a name, mechanics, weaknesses, rewards or party roles here. |

## Separate registered later-encounter source cluster

The following references are already in `SOURCES.md`. They describe a separate later encounter; they do not identify Encounter 1 or Encounter 2 and must not be attached to the generic later-area placeholder.

| Registered source | Access in this audit | Platform / provenance | Claim coverage and limitations |
|---|---|---|---|
| [Neoseeker Void Quest walkthrough](https://www.neoseeker.com/p4golden/Void_Quest) | Direct page retrieval unavailable. | Platform/build not stated in the register. | Existing source-register notes cover shell break/rebuild, elemental Wall telegraphs, Fear and party-role suggestions. These are indexed source notes, not claims newly re-extracted in this pass. |
| [MTWildwood boss profile](https://persona.mtwildwood.net/p4g/shadows/shadow-mitsuo/) | Accessible. | Community wiki; explicit P4G section. MTWildwood's P4G dataset is Steam-based where previously documented; not direct North American Switch capture. | Summarizes shell stages, two actions per turn, Fear/instant-kill danger and a Black Frost/Power Charge strategy. Community summary of older guide evidence; retain its source lineage. |
| [TenSquare3 August route](https://gamefaqs.gamespot.com/xbox-series-x/370653-persona-4-golden/faqs/81937/august) | Direct page retrieval unavailable. | Explicitly XBSX-labelled. | Existing register describes a detailed boss route and party/level recommendations. Keep the XBSX label; not Switch capture. |
| [Twinfinite supplementary boss guide](https://twinfinite.net/guides/persona-4-golden-shadow-mitsuo-how-beat/) | Accessible. | PC-era article; supplementary, not Switch-specific. | Supports shell break/rebuild, two actions per turn, Fear danger and elemental Wall telegraphs. Its PC-era framing remains attached. |
| [Megami Tensei Wiki boss profile](https://megatenwiki.com/wiki/Shadow_Mitsuo) | Accessible. | P4G-specific section; platform/build not stated. Community-maintained reference. | Supplies profile stats, skills and affinity table. The registered research notes a Physical/Almighty affinity disagreement with MTWildwood; preserve both source claims and do not select a winner. |
| [GameFAQs PC walkthrough](https://gamefaqs.gamespot.com/pc/293013-persona-4-golden/faqs/79084/guide-1st-half) | Direct page retrieval unavailable. | Explicitly PC-labelled. | Existing register describes phase details, Wall colour mapping, Fear threshold, Null Fear and Power Charge suggestions. Keep PC provenance and do not present as Switch capture. |

## Boss-level references

- [Last Word on Gaming — recommended boss levels](https://lastwordongaming.com/2023/02/15/persona-4-golden-recommended-boss-level-guide/) was accessible. It provides editorial level recommendations for named main encounters and explicitly excludes mini-bosses/easier fights. The article does not state a platform/build label. It is level guidance, not proof of a particular card identity, hard gate, mechanic or party role.
- [Evergamer — Golden boss level table](https://persona4revival.evergamer.com/persona-4-bosses) was accessible. The registered table supplies named encounter, dungeon, weakness/resistance and suggested-level comparisons, with no platform/build label. The current page also contains later video/creator-derived tell commentary; that material is excluded under the project's no-video/no-creator-playthrough rule. Use only the registered written table for bounded comparison, and do not map its named rows onto anonymized cards.
- The Encounter 2 level 24–27 note cannot be uniquely reconciled to a named row while the card identity remains intentionally undisclosed. Do not infer an identity from a similar level range.

## Optional-encounter evidence boundary

- The registered [Megami Tensei Wiki TV World page](https://megatenwiki.com/wiki/TV_World) is accessible and lists optional-boss spawn timing and equipment-reward context. The source is Golden-tagged, community-maintained and not platform-labelled; it is not direct Switch observation.
- The existing ledger notes that the encounter becomes fightable after a subsequent TV entry. The Boss Guide's current date visibility is a UI gate, not proof of the exact earliest possible player action. Keep it unchanged until the registered evidence resolves the timing.
- The registered TV World page does not provide this card's Electric weakness, full skill list, ailment profile, exact battle sequence or save-first requirement. These remain unverified. No new boss subpage or source was added to the source register.

## IGN applicability and access

- The registered [IGN June 9 day page](https://www.ign.com/wikis/shin-megami-tensei-persona-4-golden/June_9th) was not directly retrievable in this audit. Its page content, contributor and platform/build therefore remain unverified here.
- The June 9 day page is not established as a boss-specific source. The other registered IGN pages in the current source register concern December dates and do not apply to these encounter mechanics.
- No registered boss-specific IGN page was found for Encounter 1, Encounter 2, the optional encounter or the separate later encounter. IGN remains the accepted practical tie-breaker when a relevant registered page is accessible, but no IGN claim or tie-breaker is attributed in this audit.

## Desktop/mobile screenshot review and correction

- Actions [#3483 / run 47716256296](https://github.com/smudge3000/p0gger0n1/actions/runs/47716256296) passed on pre-correction commit `d249c5c8e2ddf6c932ed03dfe735c52bfc6fcc5`: smoke **1,214/1,214**, preview integrity **24 scripts / 27 offline assets**, desktop and mobile browser QA, offline reload with **30 cached assets**, and **0 browser errors**. Screenshots are in [artifact 16015915777](https://github.com/smudge3000/p0gger0n1/actions/runs/47716256296/artifacts/16015915777).
- Visual inspection found that desktop rendered the generic later-area placeholder twice. The page renderer appended `thirdBossCard()` even though `bosses()` already included it in the grid. The extra append was removed in `index.html` (commit `2c1093523dcc104816e758d4219c72e6bfcadfea`).
- `tests/browser-smoke.cjs` now asserts exactly one later-area placeholder on desktop and mobile when the existing reached-area flag is enabled. The mobile screenshot capture resets scroll to the top so the sticky header does not obscure the full-page capture (test commit `1e79a6b535b713b28d61da963d337b2cf50a278e`).
- **Important:** Actions #3483 predates these corrections. No matching Actions run has yet been returned for `1e79a6b5...`; the corrected code/test head is not yet browser-verified. The regression assertions are present, but do not claim the fix passed until exact-head Actions completes.

## Remaining limitations

- No direct North American Nintendo Switch verification.
- No physical iPhone Safari, touch-device, full keyboard traversal or screen-reader session has been performed. Automated browser QA does not replace these.
- Encounter 1 and Encounter 2 remain unattributed; their legacy mechanics, roles, levels and rewards are not a verified database.
- Optional encounter Electric/save-first advice remains unverified; exact first-action date remains conservative.
- The later-encounter source cluster has not been integrated into an individual player-facing card. Its source disagreements and platform labels remain separate.
- No new source discovery, source-register expansion, canonical gameplay data, save schema, quest/inventory ownership, confirmation gates, PR #87, merge or deployment changed. PR #107 remains draft. GitHub Pages only; never Netlify.


## Later documentation smoke result

Actions [#3490 / run 47717067166](https://github.com/smudge3000/p0gger0n1/actions/runs/47717067166) ran on documentation commit `9c247be2e719dc5399a462b23927ef98d81d6a10`. Preview integrity passed; smoke was 1,213/1,214 because the public README summary included a non-allowlisted dungeon/source label. That wording was removed in commit `d6f4ceb9d8bd637a33ab92f685d46349a6152887`. Browser QA was skipped. No matching Actions rerun has yet been returned for the corrected README or application/test fix.
