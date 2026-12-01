# Smart Campus — Practice #14

**Student:** Tursynmamet Ayan · **ID:** 24B032074 · **Class:** Tuesday, 13:00–16:00.

## Feature

The educational checker for fictional Study Room A validates a requested duration as a whole number from 1 to 120 minutes. Requests above 120 minutes receive this message: “Duration exceeds the 120-minute limit. Enter 1–120 minutes.” Booking decisions and the fixed 10:00–11:00 demo booking are unchanged.

The standalone demonstration is [index.html](index.html). The low-code implementation and export are in [low-code](low-code/). Run the shared regression checks with:

```sh
node tests/shared-checks.cjs
```

The tests exercise the HTML demo, RoomChecker.js, and Appsmith JSObject1.js, including durations 0, 1, 1.5, 120, and 121, overlap, blocked room, adjacent time, and booking preservation.

## Practice evidence

- [Collaboration report](reports/practice-14-collaboration.md)
- [Feature test output](reports/practice-14-test-results.txt)
- [Baseline test output](reports/practice-14-baseline-test-results.txt)
- [Pull request #3](https://github.com/ayan001-git/smart-campus-practice-13/pull/3)

PR #3 was approved by the teammate and merged on 1 December 2026 (merge commit `7ddbdeca015ce7ba4a55e258dc4aef5ecbac875c`; screenshot evidence commit `099362b557d6041364b044f44adb4a471b7f32ec`). The published Appsmith app was updated and verified with a 121-minute request. The report includes the [Appsmith before/after screenshots](reports/practice-14-collaboration.md#screenshot-evidence), along with the [review and test screenshots](reports/screenshots/).
