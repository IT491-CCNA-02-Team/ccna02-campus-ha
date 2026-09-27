# Team Working Rules

## The .pkt file
- Packet Tracer files **cannot be merged**. Only one person edits `pkt/ccna02-master.pkt` at a time.
- Everyone else builds in a personal copy (`pkt/sandbox-<name>.pkt` — ignored by git) and hands
  changes to the PM for integration.
- Before editing the master, post **"🔒 master checked out"** in the team channel. Post **"🔓 released"** when done.
- **Commit the .pkt at the end of every working session.** A broadcast storm should cost a rollback, not a rebuild.
- **Pull before you start, push when you finish.** Always.

## Source of truth
- `docs/design/root-hsrp-table.md` holds every STP priority and HSRP role.
- A value changed in the simulation but not in the table is a **defect**.

## Commits
- All five members commit regularly. A history showing only one or two contributors is a graded
  deliverable failure, even if the network works.
- Message format: `[area] what changed`, e.g. `[stp] set VLAN 20 root priority on DIST-2`
- Areas: `stp` · `etherchannel` · `trunk` · `hsrp` · `protection` · `test` · `docs` · `pm`

## Evidence
- Save captures to `evidence/T-xx/` named `T-xx_<device>_<what>_run<#>.png` or `.txt`
  e.g. `T-09_DIST-1_show-standby-brief_run2.txt`
- The Test & QA Lead reviews evidence before a test is marked Pass in `docs/testing/test-plan.md`.
- Label all timings as Packet Tracer simulation figures.

## Independent testing
Whenever possible, the person who runs and signs off a test is **not** the person who configured
that feature. That's the point of having a QA lead.
