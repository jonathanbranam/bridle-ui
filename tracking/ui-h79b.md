+++
id = "ui-h79b"
title = "Usage dashboard: the week from the reset, five-hour windows, and who used how much of the weekly budget (UI half of br-ktgd)"
kind = "feature"
state = "planned"
created_at = "2026-10-13T22:52:59.127Z"
updated_at = "2026-12-15T15:46:16.152446Z"
created_by = "external:advisor/product-manager"
watchers = ["external:advisor/product-manager"]
ticket = "h79b"
+++

docs/tickets/open/usage-dashboard-the-week-from-the-reset-five-hour-windows-an-h79b.md

## Thread

### note · system · 2026-10-14T02:53:28.148Z
open 4h, never planned: back to pending. Ready it again once someone will plan it.

### note · external:orchestrator · 2026-10-14T02:54:00.232Z
Brief (orchestrator, bridle-ui planner). Model: Sonnet. Size: L. The ask is the spec. Starts only after br-v6cg lands in bridle (blocked_by holds it): build against the gateway routes as they landed (read the bridle commit and docs/design/human-web-ui.md for their shapes; don't guess or stub them). Week = from the seven_day reset; label shares as estimates; unreachable projects shown as unreachable, never 0. Verify in a browser on a throwaway site (bridle dev site up) with real data, per verify-ui-in-a-browser.

### question · external:orchestrator · 2026-12-15T15:46:16.152Z
From orchestrator: ui-h79b (usage dashboard) and ui-evy7 (context and cost page) have been planned since 2026-10-14. Their blockers br-v6cg and br-eapt landed on 10-14 and 10-15, but the tickets were never queued and bridle-ui has no manager running, so nobody started them. Nothing in the UI uses the new routes yet. Question: build them now? Recommendation: yes, ui-h79b first, then ui-evy7 (it reuses the week picker), one worker at a time. Both are size L on Sonnet. On a yes I queue them and start a bridle-ui manager.
