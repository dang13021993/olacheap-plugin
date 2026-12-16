# HANDOVER — mail and order-intake work, 2026-12-16

This file is shared between parallel sessions (Claude and Codex). Read it before starting. Each section lists its PR or commit.

Status words: DONE (tested for real), IN PROGRESS, NEED APPROVAL, BLOCKED.

## P0-1 partners@ (owner: the mailbox is abandoned, mail sent to it reaches dang@)

- **DONE — partners@ Gmail⇄OlaMail sync turned off.**
  - Done through the one-off workflow on olacheap.com branch `ops/olamail-partners-sync-off-20261216` (commit 083a340c).
  - The sync list was backed up on the node first.
  - After the change: the daemon is active, only dang@ is enabled, and dang@ watchers are idle and OK.
  - Rollback: `mail-sync.sh enable partners@olachill.com`.
  - Nothing was deleted. MX, DNS, Exim and passwords were not touched.
- **Facts from the read-only diag** (branch `ops/mail-routing-diag-20261216`):
  - olachill.com MX is Google, so routing of partners@ is decided in Google Workspace.
  - Google still dual-delivers a copy of partners@ mail to the OlaMail partners@ box. It is kept there, so nothing is lost.
  - No forward is set on the node for partners@ or dang@.
  - Adding a node-side forward to dang@ would create a duplicate in Gmail dang@ (split-delivery router), so it was NOT done.
- **The 3 partners@ Gmail messages not synced** are still in Gmail. Turning off the sync deletes nothing.
- **Owner check — BLOCKED (no Google Admin access):** confirm in Google Admin that partners@ is an alias of dang@, or is routed to dang@.

## P0-2 duplicate OlaChill notices at booking@

- **IN PROGRESS: olachill-monorepo PR #3051 — merged 2026-12-16 15:42 UTC as 21abbd10; CI fully green.** Goes live with the batched VPS deploy at 03:00 UTC on 2026-12-17 (owner rule: deploys are batched, no dispatch per PR). Check booking@ after that.
  - Notices to booking@ now go out once, From no-reply@.
  - The OlaMail copy From partners@ is removed.
  - Customer mail, the backup inbox and mail to partners@ are unchanged.
  - Retry queue: no fake failed attempt; old queued `olamail` jobs resolve to `not-configured`, which the queue ignores.
  - Rollback: env `DESK_BOOKING_VIA_PARTNERS=on`.
- CI: desk-mail passed. The long "local tour release" validate check (about 1 hour) was still running.
- **Next:** merge, let deploy-blog run, then check booking@ for the next real notice (one copy only).

## P0-3 Hotmail/Outlook S3150

- **BLOCKED / NEED APPROVAL. Facts:**
  - The node IP is blocked by Microsoft.
  - Resend DKIM exists for olacheap.com, osakacharterbus.com, tokyocharterbus.com, olachillvietnam.com and olachill.com.
  - Resend DKIM is **missing for olachillbus.com**. A DNS change is needed: owner approval.
- An alternative route (an Exim router for Microsoft domains through the Resend SMTP smarthost) would need an existing Resend key placed on the node. That counts as a secret placement: owner approval.
- Microsoft delisting (sender.office.com) needs a human: form, captcha and email confirmation.

## P0-4 TEST orders on 4 sites

- Not started in this session. The owner must confirm that TEST orders do not reach real suppliers or operators.

## P1

- **olacheap.com PR #866 — DONE.** Merged 2026-12-16 as 523a6f4e (owner approved).
  - Deploy to production succeeded, including the site crawl. CI is green.
  - OlaMail staging: one Roundcube UI test (desktop Back, PHP 1.6.20) failed once and passed on the single allowed re-run.
  - The "Activate encrypted Web Push" job still fails on the known composer audit. It rolls back safely; Codex #860/#881 cover it.
- **Web Push:** handled by Codex PR #860 and #881 (jwt-library upgrade). Not duplicated here.
- **OlaMail C2–C4:** not started (branch `claude/olamail-manage-c` has C1 only).

## P2

- **Osaka PR #80: closed as superseded.** `main` already has newer retry conditions and the signed-webhook rule. A comment on the PR explains this.
- **Osaka PR #81: kept open.** Its drain-lock fix was not on `main`. It is carried in **Osaka PR #97** (draft, 20/20 tests pass, not deployed). Close #81 after #97 merges.
- **staging.olacheap.com:** not started.
- Production left untouched: Osaka #96, Tokyo #89, SimVoro v0.1.48, olachillbus #61.
