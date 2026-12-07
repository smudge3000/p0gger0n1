# Social Link answer coverage audit — 2026-12-06

## Plain-English status

The current answer finder is not a complete Social Link answer guide. It has 39 records, but those records mix dialogue answer sets with story/quest progression and deadline/lockout metadata. The 39-record total must not be presented as 39 dialogue rank answers.

## Current canonical data inventory

Source: `data/social-progression.js` at the pre-audit candidate checkpoint `56fc5daedf140996f433baa1dfb87a30a6ada5c6`.

- Total records: **39**.
- Records with rank-transition IDs: **33**.
- Separate non-dialogue metadata/progression records: **6** — a post-quest story progression note, a hard cutoff, a conservative target, two temporary lockouts and a general final-window record.
- The transition inventory includes target ranks 2–7. There are **no indexed rank 8, 9 or 10 transitions** in this file.
- Target-rank distribution previously measured from the structured records: Rank 2: 2; Rank 3: 6; Rank 4: 12; Rank 5: 9; Rank 6: 2; Rank 7: 2. This is a record count, not a count of every individual prompt or selectable response.
- Dialogue records preserve prompt text, selectable answers, source-listed base CP, and stat gates where encoded. Some records are explicitly single-source; do not upgrade them to cross-checked.
- The two Rank 6→7 records are isolated late-rank entries; their existence does not establish complete coverage of the relevant links or ranks.

## Coverage gaps and limitations

1. The data is sparse across Arcana and rank transitions. There is no complete per-link Rank 1→10 matrix.
2. Rank 8–10 answer coverage is absent from this file.
3. Rank 5–7 coverage is partial and uneven; records for a target rank do not imply every link reaching that rank is represented.
4. Existing May 28 save notes are a player-specific next-rank snapshot, not a full progression catalogue. Do not use that snapshot as proof that future rank answers do not exist.
5. Existing story, quest, lockout and deadline records are not dialogue-answer sets and must remain separately classified.
6. Basketball/Soccer Strength and Music/Drama Sun branches must remain distinct. An unconfirmed club selection must not cause one branch to be shown as the other.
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

This audit describes the starting data and the bounded UI correction. It does **not** claim that the full answer bank has been researched or completed. The candidate implementation and tests require a new exact-HEAD Actions run before they can be called verified. No merge or deployment is authorized.
