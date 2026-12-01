# Practice 14 — collaboration evidence

**Project:** Smart Campus Room Availability Checker  
**Student:** Tursynmamet Ayan · **ID:** 24B032074 · **Class:** Tuesday, 13:00–16:00  
**AI tool:** ChatGPT Codex · **Model family:** GPT-6 (exact build/version identifier was not exposed in this session).

## Repository and change

- Repository: https://github.com/ayan001-git/smart-campus-practice-13
- Baseline: `main` at `a029f174107d35039890c0ac7fb4913c3102e49f`
- Feature branch: `fix/duration-feedback`
- First feature commit: `fa9f047c77f1ae867a52c1bdf25ebb3e0a9b97fa` — `fix: clarify duration limit feedback`
- Issue #1: clearer feedback above 120 minutes (owner: `ayan001-git`, label: `enhancement`, open)
- Issue #2: 121-minute regression test (owner: `ayan001-git`, label: `tests`, open)
- PR #3: https://github.com/ayan001-git/smart-campus-practice-13/pull/3 (open; awaiting a teammate review)

## Group contributions (updated PDF requirement)

The group works on one shared feature: clearer feedback when a room request exceeds 120 minutes, with a regression test. Members contribute different roles to this same feature; each person does not need a separate feature.

| Member | Role and contribution | PR/commit evidence |
|---|---|---|
| Tursynmamet Ayan (24B032074) | Author: created the issues, implemented the validation feedback, added and ran regression tests, and prepared the AI review and report. | [PR #3](https://github.com/ayan001-git/smart-campus-practice-13/pull/3); feature commit `fa9f047`; report commits are recorded in the branch history. |
| Additional group member | Awaiting the real member's name, role in this shared feature, and evidence link. | Pending user-provided details. |

The updated assignment requires 2–5 real members. The shared feature is implemented; the roster remains incomplete until at least one additional participant and their actual contribution/evidence are recorded.

- Existing HTML demo: https://ayan001-git.github.io/smart-campus-practice-13/
- Existing Appsmith demo: https://smart-campus-practice13.appsmith.com/app/smart-campus-practice-12/page1-6b0582ccb9542a02bf24e57e?environment=production
- Native Appsmith export: [Smart-Campus-Appsmith.json](../low-code/Smart-Campus-Appsmith.json)

These published links still serve the current `main` version; the PR branch is not deployed. Publish the reviewed version after the merge gate is satisfied.

The HTML demo and both Appsmith JavaScript objects now use: “Duration exceeds the 120-minute limit. Enter 1–120 minutes.” The validation decision, fixed booking and interval logic are unchanged. The shared test suite now checks that 120 is accepted and 121 is rejected with the full message. `.gitignore` excludes dependency folders, environment files, build output and logs. No secrets or real booking data were added.

## Test evidence

Baseline command: `node tests/shared-checks.cjs`  
Observed before the change: all seven behavior cases and the unchanged-booking assertion passed. The old HTML and Appsmith messages used different wording; the old 121-minute assertion only checked for “120”. Full baseline output is in [practice-14-baseline-test-results.txt](practice-14-baseline-test-results.txt).

Feature command: `node tests/shared-checks.cjs`  
Observed after the change: all eight behavior cases and the unchanged-booking assertion passed. Full output is in [practice-14-test-results.txt](practice-14-test-results.txt). No CI status checks are configured on this commit; the local command is the recorded check.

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
| Tests | 121-minute feedback and the 120-minute boundary are now explicitly checked in both implementations; overlap, blocked-room, adjacent-interval and booking-preservation cases passed. | Feature test output. | Confirmed |

The AI review is advisory and does not replace a teammate's code review. No unsupported finding was accepted.

## Human review and merge gate

A real teammate review is still required; no reviewer username has been provided yet. The author must not self-approve. The teammate must leave at least two substantive comments or questions; the author should respond and update the branch where needed; the teammate must approve after checks pass. Keep the PR unmerged until then.

Before/after screenshots are not attached yet because the available browser rejected local-file URLs; no mock images are presented as screenshots. Add genuine screenshots before treating the submission checklist as complete.

## Bounded background-agent task for Issue #2

**Allowed files:** `tests/shared-checks.cjs` only.  
**Allowed commands/runtime:** inspect repository files; Node.js 22; run `node tests/shared-checks.cjs`; run `git diff --check`.  
**Sandbox:** isolated feature branch, fictional schedule only, no network, no secrets, no production data.  
**Forbidden:** credential access, production access, deployment, editing booking logic/data, pushing to `main`, direct merging or approving its own PR.  
**Required return:** named branch, focused diff, test log and PR description linked to Issue #2.  
**Human gate and rollback:** a teammate reviews and approves before merge. If the change causes a regression after merge, revert the merge commit with `git revert <merge-commit-sha>`, rerun the checks, and record the rollback.

## Reflection

The issue-to-branch-to-commit trail makes the small copy change reviewable. The explicit 120-minute boundary and 121-minute regression case reduce the chance that a later wording edit hides a broken limit. The booking snapshot assertions help show that this validation change did not alter existing bookings.
