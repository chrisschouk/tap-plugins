# TAP (Total Audio Promo)

This extension connects Gemini CLI to a TAP workspace through the hosted TAP MCP server at
`https://totalaudiopromo.com/api/mcp`. The first tool call opens a TAP sign-in in the browser.
No API key is needed.

- Start each session with `tap_workspace_overview`. Confirm the workspace name and ID before any edit.
- Check `tap_list_artists` and `tap_list_campaigns` before you create anything, so you do not make a duplicate release.
- Drafts stay drafts. Queue a pitch for review with `tap_queue_pitch_review`. The artist approves and sends in TAP.
- Never claim a play, a reply or a placement that TAP has not recorded. Keep a promise to play separate from a confirmed play.

Workflows for planning a release, drafting pitches, a campaign check-in and a contacts tidy are in
`plugins/tap/skills/`. Support: https://totalaudiopromo.com/support
