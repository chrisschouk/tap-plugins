---
name: draft-and-refine-pitches
description: Draft and refine pitch emails for a TAP campaign, following TAP's voice rules. Use when the artist wants a pitch written, rewritten, tightened or checked before review.
---

# Draft and refine pitches

Check `tap_workspace_overview` for the connected workspace name and ID. If either is missing
or the workspace is unexpected, resolve the connection with the user before editing. Match
the artist and release together. Ask which artist when a title matches more than one release.

## Voice rules

- Specific, not hype. Name the release, the date, the sound, the comparison that actually fits -
  never "exciting new single" or "don't miss this".
- UK spelling throughout (colour, organised, favourite).
- Every factual claim is either verified against TAP's own record for this campaign and contact,
  or left out. Never invent a release date, a biography detail, a support slot, a placement or an
  asset link.
- No lyric excerpts in pitch emails.
- Short. A pitch is an introduction, not the press release.

## Workflow

1. **Ground the draft in real data.** `tap_get_campaign` for the release facts, `tap_contact_insights`
   and `tap_get_campaign_correspondence` for what this contact already knows or has said. Use
   `tap_list_pitch_drafts` to see what already exists for this campaign before writing a duplicate.

2. **Draft.** `tap_draft_pitch` for one contact, `tap_batch_draft_pitches` for several contacts at
   once against the same campaign. Apply the voice rules above to every draft.

3. **Refine.** Use `tap_update_pitch_draft` on the existing draft. Editing clears any prior
   approval. Summarise the change and flag when the artist needs to review it again.

4. **Queue for review.** Use `tap_queue_pitch_review` when requested. The artist reviews and
   sends in TAP. A queued pitch has not been sent.

## Boundaries

- If a fact is missing (no confirmed date, no verified support slot), say so and leave it out of
  the draft rather than guessing.
