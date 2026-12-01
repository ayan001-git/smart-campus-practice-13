# Practice 14 — collaboration evidence

**Project:** Smart Campus Room Availability Checker  
**Student:** Tursynmamet Ayan · **ID:** 24B032074 · **Class:** Tuesday, 13:00–16:00  
**AI tool:** ChatGPT Codex, model/version identifier not exposed in this session.

## Repository and change

- Repository: https://github.com/ayan001-git/smart-campus-practice-13
- Baseline: `main` at `a029f174107d35039890c0ac7fb4913c3102e49f`
- Feature branch: `fix/duration-feedback`
- Issue #1: regression test for 121 minutes (owner: `ayan001-git`, label: `tests`, open)
- Issue #2: clearer message above 120 minutes (owner: `ayan001-git`, label: `enhancement`, open)
- PR: to be recorded after the branch commit is published.

The HTML demo and both Appsmith JavaScript objects now use: “Duration exceeds the 120-minute limit. Enter 1–120 minutes.” The validation decision, fixed booking and interval logic are unchanged. The shared test suite now checks that 120 is accepted and 121 is rejected with the full message. `.gitignore` excludes dependency folders, environment files, build output and logs. No secrets or real booking data were added.

## Test evidence

Command: `node tests/shared-checks.cjs`  
Observed: all eight behavior cases and the unchanged-booking assertion passed. Full output is in [practice-14-test-results.txt](practice-14-test-results.txt).

| Case | Expected | Observed |
|---|---|---|
| 11:30, 30 min | Available | Available |
| 10:30, 60 min | Rejected: overlap | Rejected: overlap |
| 11:30, 30 min, blocked | Rejected: blocked | Rejected: blocked |
| 11:30, 0 min | Rejected: invalid duration | Rejected: invalid duration |
| 11:30, 120 min | Available | Available |
| 11:30, 121 min | Rejected with 120-minute limit and allowed range | Rejected with exact expected message in HTML and JavaScript |
| 08:30, 30 min | Rejected: start is not in future | Rejected: start is not in future |
| 11:00, 60 min | Available: adjacent to existing booking | Available |
| Booking data | Remains 10:00–11:00 | Same before and after in both implementations |

## Review log

Read-only review perspectives, checked against the patch and test output:

| Perspective | Finding | Evidence | Classification |
|---|---|---|---|
| Security | The change adds only fixed validation text and a test assertion; no credentials, new inputs, permissions or external access. | Diff limited to `index.html`, `low-code/RoomChecker.js`, `low-code/JSObject1.js`, and `tests/shared-checks.cjs`. | Confirmed |
| Performance | The interval algorithm and runtime work are unchanged. No quantitative speed claim is made. | Diff changes message literals and the test case list only. | Confirmed |
| Tests | 121-minute feedback and the 120-minute boundary are now explicitly checked in both implementations; overlap, blocked-room, adjacent-interval and booking-preservation cases passed. | `node tests/shared-checks.cjs` output. | Confirmed |

No unsupported AI finding was accepted. The review is advisory and does not replace a teammate's code review.

## Human review and merge gate

A real teammate review is required. The author must not self-approve. Until a teammate comments on the diff, responds to at least two substantive review questions, and approves after checks pass, the PR must remain unmerged. Before/after screenshots are not attached yet because the available browser rejected local-file URLs; no mock images are presented as screenshots. Add genuine screenshots before treating the submission checklist as complete.

## Bounded background-agent task for Issue #1

**Allowed files:** `tests/shared-checks.cjs` only.  
**Allowed commands/runtime:** inspect repository files; Node.js 22; run `node tests/shared-checks.cjs`; run `git diff --check`.  
**Sandbox:** isolated feature branch, fictional schedule only, no network, no secrets, no production data.  
**Forbidden:** credential access, production access, deployment, editing booking logic/data, pushing to `main), direct merging or approving its own PR.  
**Required return:** named branch, focused diff, test log and PR description linked to Issue #1.  
**Human gate and rollback:** a teammate reviews and approves before merge. If the change causes a regression after merge, revert the merge commit with `git revert <merge-commit-sha>`, rerun the checks, and record the rollback.

## Reflection

The issue-to-branch-to-commit trail makes the small copy change reviewable. The explicit 120-minute boundary and 121-minute regression case reduce the chance that a later wording edit hides a broken limit. The booking snapshot assertions help show that this validation change did not alter existing bookings.
