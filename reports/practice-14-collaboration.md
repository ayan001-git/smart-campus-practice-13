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
- Issue #1: clearer over-limit message; owner `ayan001-git`.
- Issue #2: shared regression coverage; owner `ayan001-git`. Its acceptance criteria now include duration 1 and 1.5.
- PR #3: https://github.com/ayan001-git/smart-campus-practice-13/pull/3 (open, not merged).

The single shared feature replaces the over-limit message with “Duration exceeds the 120-minute limit. Enter 1–120 minutes.” in the HTML demo, RoomChecker.js, Appsmith JSObject1.js and the repository’s Appsmith JSON export. The validation rule, schedule and booking decision logic are unchanged.

## Team and independent review

| Member | ID / GitHub | Role and evidence |
|---|---|---|
| Tursynmamet Ayan | 24B032074 · `ayan001-git` | Author: implemented the shared feature, extended and ran regression tests, and updated the evidence. |
| Syrgabayev Nurislam Abdirakhmanuly | 24B032039 · `Nurisssss` | Reviewer: independently ran tests T1–T9, reviewed the diff and left two substantive inline comments. |

Review evidence: [Appsmith export comment](https://github.com/ayan001-git/smart-campus-practice-13/pull/3#discussion_r4756371448), [boundary test comment](https://github.com/ayan001-git/smart-campus-practice-13/pull/3#discussion_r4756457880), and [review decision](https://github.com/ayan001-git/smart-campus-practice-13/pull/3#pullrequestreview-6134230315).

Nurisssss’s initial decision was **CHANGES_REQUESTED**. In response, the export JSON was synchronized with the new text, the Appsmith editor draft was updated and its 121-minute preview showed the new message, and tests for 1 and 1.5 minutes were added. I replied to both inline review threads with those results and requested a second review from Nurisssss. A second review and approval are still pending; the author has not approved their own PR. Keep the PR open and unmerged until the reviewer confirms the fixes.

The published Appsmith app has not been updated yet: its live production version remains the pre-review version. Publish the reviewed draft after the human review gate is satisfied, then confirm the live demo and export match.

## Test evidence

Commands: `node tests/shared-checks.cjs`  
Runtime recorded for the feature check: Node.js 24.22.3. No CI status checks are configured.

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

The AI review was advisory and based on the branch diff, test source and recorded test output.

| Perspective | Finding | Evidence / classification |
|---|---|---|
| Security | The change adds fixed feedback text and local tests; it adds no credentials, external access or real booking data. | Confirmed by diff review. |
| Performance | Booking and overlap logic are unchanged; runtime changes replace a string literal. | No new runtime work identified. |
| Tests | Boundary, fractional, overlap, blocked, adjacent and preservation checks run across all three implementations. | Confirmed by test output. |

## Bounded background-task specification and safeguards

This is a task specification for optional delegated implementation, not a claim that a separate background agent ran.

- **Task:** add regression coverage for duration 1 and 1.5 to Issue #2.
- **Allowed file:** `tests/shared-checks.cjs` only.
- **Allowed commands:** inspect repository files, run `node tests/shared-checks.cjs`, and run `git diff --check`.
- **Isolation:** use a feature branch and fictional schedule only; no secrets, network, production data or deployment.
- **Forbidden:** editing booking logic/data, pushing to `main), merging, or approving its own work.
- **Return:** focused diff, test output and a PR linked to Issue #2.
- **Human gate / rollback:** teammate review before merge. If a merged change regresses behavior, revert the merge commit with `git revert <merge-commit-sha>`, rerun tests, and record the rollback.

## Screenshots and remaining evidence

The assignment requests genuine before/after screenshots. They are not in the repository yet, so this evidence item is **incomplete**; no screenshot is claimed or fabricated. Add screenshots of the published before state and reviewed after state, then link them here. After approval, publish the updated Appsmith draft and verify the live page.

## Reflection

A single shared feature let the team divide implementation and review while keeping one traceable change. The reviewer’s comments improved coverage of the complete integer range, and the aligned Appsmith export reduces drift between the code and deliverable. The remaining review, screenshot and production-publish steps are recorded as pending rather than reported as complete.
