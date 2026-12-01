# Practice 14 — collaboration evidence

**Project:** Smart Campus Room Availability Checker  
**Student:** Tursynmamet Ayan · **ID:** 24B032074 · **Class:** Tuesday, 13:00–16:00  
**AI tool:** ChatGPT Codex · **Model family:** GPT-6 (exact build/version identifier was not exposed in this session).

## Repository and change

- Repository: https://github.com/ayan001-git/smart-campus-practice-13
- Baseline: `main` at `a029f174107d35039890c0ac7fb4913c3102e49f`
- Feature branch: `fix/duration-feedback`
- Feature commit: `fa9f047c77f1ae867a52c1bdf25ebb3e0a9b97fa` — `fix: clarify duration limit feedback`
- Issue #1: clearer feedback above 120 minutes (owner: `ayan001-git`, label: `enhancement`, open)
- Issue #2: 121-minute regression test (owner: `ayan001-git`, label: `tests`, open)
- PR #3: https://github.com/ayan001-git/smart-campus-practice-13/pull/3 (open; teammate has the PR link)

## Group contributions

The group works on one shared feature: clearer feedback when a room request exceeds 120 minutes, with regression coverage. Members contribute different roles to this same feature; each person does not need a separate feature.

| Member | Role and contribution | PR/commit evidence |
|---|---|---|
| Tursynmamet Ayan (24B032074) | Author: created the issues, implemented the validation feedback, added and ran regression tests, and prepared the AI review and report. | [PR #3](https://github.com/ayan001-git/smart-campus-practice-13/pull/3); feature commit `fa9f047`; test and report commits are in the branch history. |
| Teammate | One additional group member has joined. Record their real name, GitHub username, and actual review contribution after the review is complete. | PR review evidence is pending. |

The updated assignment requires 2–5 real members. The team has two members; add the teammate's name and actual review evidence to complete the roster.

- Existing HTML demo: https://ayan001-git.github.io/smart-campus-practice-13/
- Existing Appsmith demo: https://smart-campus-practice13.appsmith.com/app/smart-campus-practice-12/page1-6b0582ccb9542a02bf24e57e?environment=production
- Native Appsmith export: [Smart-Campus-Appsmith.json](../low-code/Smart-Campus-Appsmith.json)

These published links still serve the current `main` version; the PR branch is not deployed. Publish the reviewed version after the merge gate is satisfied.

The HTML demo and both Appsmith JavaScript objects use: “Duration exceeds the 120-minute limit. Enter 1–120 minutes.” The validation decision, fixed booking and interval logic are unchanged. The shared test suite exercises the HTML, `RoomChecker.js`, and Appsmith `JSObject1.js`; it checks duration 0, 120 and 121 and confirms that the booking remains unchanged in all three. `.gitignore` excludes dependency folders, environment files, build output and logs. No secrets or real booking data were added.

## Test evidence

**Baseline command:** `node tests/shared-checks.cjs`  
Observed before the feature change: all seven behavior cases and the booking-preservation assertion passed in the original HTML and RoomChecker test coverage. The old HTML and Appsmith messages differed; the old 121-minute assertion only checked for “120”. Full baseline output is in [practice-14-baseline-test-results.txt](practice-14-baseline-test-results.txt).

**Feature command:** `node tests/shared-checks.cjs`  
**Runtime:** Node.js 24.22.3.  
Observed after the test-coverage update: all eight behavior cases passed across the HTML demo, RoomChecker.js and Appsmith JSObject1.js; the booking remained 10:00–11:00 in all three. Full output is in [practice-14-test-results.txt](practice-14-test-results.txt). No CI status checks are configured; the local command is the recorded check.

| Case | Expected | Observed |
|---|---|---|
| 11:30, 30 min | Available | Available in all three |
| 10:30, 60 min | Rejected: overlap | Rejected in all three |
| 11:30, 30 min, blocked | Rejected: blocked | Rejected in all three |
| 11:30, 0 min | Rejected: invalid duration | Rejected in all three |
| 11:30, 120 min | Available | Available in all three |
| 11:30, 121 min | Rejected with 120-minute limit and allowed range | Exact expected message in all three |
| 08:30, 30 min | Rejected: start is not in future | Rejected in all three |
| 11:00, 60 min | Available: adjacent to existing booking | Available in all three |
| Booking data | Remains 10:00–11:00 | Unchanged in all three |

## AI review log

Read-only review perspectives, verified against the code diff and test output:

| Perspective | Finding | Evidence | Classification |
|---|---|---|---|
| Security | The change adds fixed validation text and local assertions; it adds no credentials, new inputs, permissions or external access. | Diff is limited to the message, shared tests, `.gitignore`, and report evidence. | Confirmed |
| Performance | The interval algorithm and runtime work are unchanged. No quantitative speed claim is made. | Runtime edits change only a message literal; added test calls run in the test harness. | Confirmed |
| Tests | 120 and 121 minute boundaries and the full over-limit message are checked in HTML, RoomChecker.js and JSObject1.js; overlap, blocked room, adjacent interval and booking preservation pass. | Feature test output. | Confirmed |

The AI review is advisory and does not replace the teammate's independent review. No unsupported claim was accepted.

## Human review and merge gate

The repository and PR link have been shared with the teammate. Their GitHub username and review are not recorded yet. They should independently read the diff and acceptance criteria, leave at least two substantive comments or questions, and provide a justified review decision after the author responds. The author must not self-approve. Keep the PR unmerged until the human review and required checks are complete.

Before/after screenshots are not attached yet because the available browser rejected local-file URLs; no mock images are presented as screenshots. Add genuine screenshots before treating the submission checklist as complete.

## Bounded background-agent task for Issue #2

**Allowed files:** `tests/shared-checks.cjs` only.  
**Allowed commands/runtime:** inspect repository files; Node.js; run `node tests/shared-checks.cjs`; run `git diff --check`.  
**Sandbox:** isolated feature branch, fictional schedule only, no network, no secrets, no production data.  
**Forbidden:** credential access, production access, deployment, editing booking logic/data, pushing to `main`, direct merging or approving its own PR.  
**Required return:** named branch, focused diff, test log and PR description linked to Issue #2.  
**Human gate and rollback:** a teammate reviews and approves before merge. If the change causes a regression after merge, revert the merge commit with `git revert <merge-commit-sha>`, rerun the checks, and record the rollback.

## Reflection

The issue-to-branch-to-commit trail makes the single shared change reviewable. The explicit 120-minute boundary and 121-minute regression case reduce the chance that a later wording edit hides a broken limit. Testing all three implementations catches drift between the live HTML, reusable checker and Appsmith object; booking snapshot assertions verify that the change leaves existing bookings alone.
