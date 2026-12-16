---
goal: Give DDD (Discagem Direta à Distância), a Brasília boiler-room-style broadcast project, a public site that promotes events and archives past sets.
owner: operator
lead: ddd-lead
status: draft
next: "Site is live at ddd.in.net on Hostinger; resolve the email service status tracked in #12."
decisions_needed: []
blocked_by: []
---

## Open tasks

- [x] Canonical deploy: Hostinger at ddd.in.net; Pages removed and VPS stopped (#9, #10, #11) [T-001]
- [ ] Confirm DDD email subscription/mailbox status and preserve needed data before deciding renewal or migration (#12).
- [ ] Clean up local-only heavy artifacts (1.4GB `JacflxOZHbg.mp4`, `firebase-debug.log`, `recordings/`, `screenshots/`) — already gitignored, safe to delete from disk if not needed for future clip work #autonomous-safe [T-002]
- [ ] Decide fate of `.agents/skills/youtube-clipper` (includes a `.venv/`) — keep as a working tool or archive out of the repo #autonomous-safe [T-003]
- [ ] If another DDD event is planned, restore homepage to pre-event/announcement state; otherwise document "archive mode" explicitly in README [T-004]
- [ ] Review `boiler-room/index.html` — appears to be a secondary/legacy page; confirm it's still linked or remove #autonomous-safe [T-005]

## Path forward

Site currently sits in a stable post-event archive state (DDD 001 concluded), serving video/photo recap content plus a text-scramble-enhanced homepage.
The main open question is operator-level: is this a recurring series (needs "next event" mode restored) or a one-off archive (needs no further content work, just occasional link/asset maintenance).
Hostinger is the sole deploy path since the November cutover (#9–#11). Email still routes to Titan; subscription and mailbox status need follow-up in #12.
No code-quality or security issues surfaced during this pass — the repo is small, static, and low-risk.
Until the operator decides on the event's future, treat this as maintenance-only.

## Decisions (2026-11-17)

- Canonical site: GitHub Pages serving the official domain ddd.in.net, registered at Hostinger (operator, 2026-11-17). The VPS nginx deploy at ddd.grooveops.dev is a second copy to retire. Checked 2026-11-17: ddd.in.net resolves to GitHub Pages and returns 200.
- Next event: none scheduled yet. The site stays in its current post-event state for now (operator, 2026-11-17).
- VPS copy retired 2026-11-17: Dokploy app `app-reboot-online-alarm-rjbizi` stopped, autodeploy off; GitHub Pages was the canonical path at that time (superseded below).

## Current operations (2026-12-16)

- The November 17 move to Hostinger superseded the earlier Pages decision (#9, #10); Pages was removed November 18 (#11). `RUNTIME.md` describes the current deploy.
- Read-only verification: apex and www serve DDD over HTTPS with HTTP 200 via Hostinger CDN; authoritative DNS and a public resolver retain Titan MX. See #12 for the sanitized investigation and pending account checks.
- Keep web hosting, domain/DNS and Titan email subscriptions separate when evaluating expiration notices. The website remaining online does not establish that email works. Resolve the email status before treating maintenance as complete; do not renew or cancel services based on a generic hosting notice.
