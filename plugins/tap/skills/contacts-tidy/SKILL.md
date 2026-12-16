---
name: contacts-tidy
description: Tidy up a TAP contact list - find duplicates, wrong or stale routes, and missing detail. Use when the artist wants their contacts cleaned up, deduplicated or checked.
---

# Contacts tidy

Check `tap_workspace_overview` for the connected workspace name and ID. If either is missing
or the workspace is unexpected, resolve the connection with the user before editing. Match
the artist and release together. Ask which artist when a title matches more than one release.

## Workflow

1. **List and search.** `tap_list_contacts` for the relevant pages and `tap_search_contacts` to check whether a contact you are about to touch already exists under a
   different spelling or outlet name.

2. **Spot duplicates and problems.** Flag likely duplicates (same person or outlet, different
   email or name spelling), contacts with no email or a route that is obviously wrong (a generic
   outlet inbox used as a named contact's address, a dead domain), and contacts with no genre,
   region or outlet type recorded.

3. **Check before merging.** `tap_contact_insights` on each candidate before suggesting a merge -
   a shared name is not proof of the same contact. Present the artist with the proposed merge or
   fix rather than silently collapsing records.

4. **Fix.** `tap_update_contact` to correct a route, name or detail once confirmed. `tap_create_contact`
   / `tap_add_people` only for genuinely new contacts, never as a workaround for an uncertain merge.
   `tap_batch_validate` to check a batch of contacts in one pass before a bulk fix.

5. **Report the cleanup.** List what changed (corrected or flagged for review) and what
   still needs the artist's judgement - a tidy that silently removes relationship history is not
   a safe default.

## Boundaries

- Never delete relationship or correspondence history to make a list look cleaner. When unsure
  whether two records are the same contact, ask rather than merge.
