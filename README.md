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

The PR is awaiting a second independent review after requested updates. The Appsmith editor draft and repository export have the updated text; the published app still awaits the review gate and final publish. Do not merge until the teammate approves.
