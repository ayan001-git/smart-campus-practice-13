# Practice 14 — collaboration and review evidence

**Project:** Smart Campus Room Availability Checker  
**Author:** Tursynmamet Ayan · **Student ID:** 24B032074  
**Class:** Tuesday, 1 December 2026, 13:00–16:00  
**AI tool:** ChatGPT Codex · **Model family:** GPT-6 (exact build identifier was not exposed).

## Repository and change trail

- Repository: https://github.com/ayan001-git/smart-campus-practice-13
- Baseline: `main` at `a029f174107d35039890c0ac7fb4913c3102e49f`
- Feature branch: `fix/duration-feedback`
- First feature commit: `fa9f047c77f1ae867a52c1bdf25ebb3e0a9b97fa` — `fix: clarify duration limit feedback`
- Follow-up commits on the branch: `430d2e3` (boundary cases), `699a9e8` (test output), `d74c51d` (Appsmith export), then README/report corrections.
- [Issue #1](https://github.com/ayan001-git/smart-campus-practice-13/issues/1): clearer over-limit feedback; owner `ayan001-git`; acceptance criteria require rejecting 121, stating the allowed 1–120 range, keeping booking logic/data unchanged, and matching the HTML/Appsmith message. Closed by PR #3.
- [Issue #2](https://github.com/ayan001-git/smart-campus-practice-13/issues/2): shared regression tests; owner `ayan001-git`; acceptance criteria cover 0, 1, 1.5, 120 and 121 across all three implementations, plus overlap, blocked room, adjacent interval and booking preservation. Closed by PR #3.
- PR #3: https://github.com/ayan001-git/smart-campus-practice-13/pull/3 — approved by the independent reviewer and merged on 1 December 2026.
- Merge commit: `7ddbdeca015ce7ba4a55e258dc4aef5ecbac875c`; follow-up evidence commit: `099362b557d6041364b044f44adb4a471b7f32ec`.

The single shared feature replaces the over-limit message with “Duration exceeds the 120-minute limit. Enter 1–120 minutes.” in the HTML demo, RoomChecker.js, Appsmith JSObject1.js and the repository’s Appsmith JSON export. The validation rule, schedule and booking decision logic are unchanged.

## Team and independent review

| Member | ID / GitHub | Role and evidence |
|---|---|---|
| Tursynmamet Ayan | 24B032074 · `ayan001-git` | Author: implemented the shared feature, extended and ran regression tests, and updated the evidence. |
| Syrgabayev Nurislam Abdirakhmanuly | 24B032039 · `Nurisssss` | Reviewer: independently reviewed the diff, left two substantive inline comments, re-ran T1–T11, confirmed both comments were addressed, and approved. |

Review evidence: [Appsmith export comment](https://github.com/ayan001-git/smart-campus-practice-13/pull/3#discussion_r4756371448), [boundary test comment](https://github.com/ayan001-git/smart-campus-practice-13/pull/3#discussion_r4756457880), [initial changes requested](https://github.com/ayan001-git/smart-campus-practice-13/pull/3#pullrequestreview-6134230315), and [final approval](https://github.com/ayan001-git/smart-campus-practice-13/pull/3#pullrequestreview-6135362469).

Nurisssss’s initial decision was **CHANGES_REQUESTED**. The export JSON was synchronized with the new text, the Appsmith editor draft was updated, and tests for 1 and 1.5 minutes were added. After checking those changes, Nurisssss confirmed T1–T11 pass, said both review comments were addressed, and submitted **APPROVED**. The PR was then merged; the author did not approve their own PR.

After merge, the Appsmith production app was published and checked using a 121-minute request. It displayed: “Duration exceeds the 120-minute limit. Enter 1–120 minutes.” The live application is [available here](https://smart-campus-practice13.appsmith.com/app/smart-campus-practice-12/page1-6b0582ccb9542a02bf24e57e?environment=production).

## Test evidence

Commands: `node tests/shared-checks.cjs`  
The committed evidence records the command and output; it does not record the Node.js version. No CI status checks are configured.

The baseline output is in [practice-14-baseline-test-results.txt](practice-14-baseline-test-results.txt). It records seven behavior checks plus booking preservation across the original HTML and RoomChecker coverage. The feature output is in [practice-14-test-results.txt](practice-14-test-results.txt): T1–T10 passed across HTML, RoomChecker.js and Appsmith JSObject1.js; T11 confirms the booking stayed unchanged in all three.

| Test | Input / behavior | Result |
|---|---|---|
| T1 | 11:30, 30 minutes | Available in all three |
| T2 | 10:30, 60 minutes | Rejected: overlaps booking |
| T3 | 11:30, 30 minutes, room blocked | Rejected: blocked |
| T4 | 11:30, 0 minutes | Rejected: below minimum |
| T5 | 11:30, 1 minute | Available at lower boundary |
| T6 | 11:30, 1.5 minutes | Rejected: whole number required |
| T7 | 11:30, 120 minutes | Available at upper boundary |
| T8 | 11:30, 121 minutes | Rejected with exact updated 1–120 message |
| T9 | 08:30, 30 minutes | Rejected: start is not in the future |
| T10 | 11:00, 60 minutes | Available: adjacent interval |
| T11 | Existing 10:00–11:00 booking | Unchanged in all three |

## AI review log

The AI review is advisory and was checked against the source files and committed test output.

| Perspective | Finding | Severity | Evidence and classification |
|---|---|---|---|
| Security | The checker uses fictional, fixed booking data and returns a verdict without creating or editing a booking. No credentials or production write calls were introduced by this change. | Informational | **Confirmed:** `index.html:3-4`, `low-code/RoomChecker.js:3, 26-29`, and `low-code/JSObject1.js:3, 5-7`. |
| Performance | The over-limit path adds only a validation result and message; the overlap scan and booking data remain unchanged. | Informational | **Confirmed:** `low-code/RoomChecker.js:17-24` and `low-code/JSObject1.js:5-6`. No new I/O or repeated work was added. |
| Tests | The suite covers duration 0, the valid lower bound 1, fractional 1.5, upper bound 120, over-limit 121, overlap, blocked room, adjacent interval, and booking preservation in all three implementations. | Low | **Confirmed:** `tests/shared-checks.cjs:38-47, 51-52, 76-77`; recorded output is in [practice-14-test-results.txt](practice-14-test-results.txt). No unverified or unsupported finding remains. |

## Bounded background-task specification and safeguards

This is a task specification for optional delegated implementation, not a claim that a separate background agent ran.

- **Task:** add regression coverage for duration 1 and 1.5 to Issue #2.
- **Allowed file:** `tests/shared-checks.cjs` only.
- **Allowed commands:** inspect repository files, run `node tests/shared-checks.cjs`, and run `git diff --check`.
- **Isolation:** use a feature branch and fictional schedule only; no secrets, network, production data or deployment.
- **Forbidden:** editing booking logic/data, pushing to `main`, merging, or approving its own work.
- **Return:** focused diff, test output and a PR linked to Issue #2.
- **Human gate / rollback:** teammate review before merge. If a merged change regresses behavior, revert the merge commit with `git revert <merge-commit-sha>`, rerun tests, and record the rollback.

## Screenshot evidence

The repository includes the reviewer’s final approval and terminal output confirming T1–T11: [approval screenshot](screenshots/reviewer-approval.webp) · [test screenshot](screenshots/tests-T1-T11.jpg).

The live Appsmith production UI was captured at 121 minutes before and after the update. Both screenshots are embedded in the [merged PR description](https://github.com/ayan001-git/smart-campus-practice-13/pull/3):
- **Before:** “Duration must not exceed 120 minutes.”
- **After:** “Duration exceeds the 120-minute limit. Enter 1–120 minutes.”

![Before the update: Appsmith validation message](https://github.com/user-attachments/assets/2c375fcb-748f-4e2c-8907-022ce4dacb1f)

![After the update: Appsmith validation message](https://github.com/user-attachments/assets/c3a607de-7bc5-4fdc-b03d-40db1856935f)

## Reflection

A single shared feature let the team divide implementation and review while keeping one traceable change. The reviewer’s comments improved coverage of the complete integer range, and the aligned Appsmith export reduces drift between the code and deliverable. The reviewer approved before merge, the required screenshots are available with the PR, and the live Appsmith app was published and verified.
