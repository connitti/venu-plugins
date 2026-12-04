---
name: fix-a-rejected-land
description: Use when venu_land returns outcome "rejected" or venu_status shows a change was rejected. Explains how to read the reason with venu_why_rejected and fix a failed test or a conflict with main.
---

# Fixing a rejected land

Call `venu_why_rejected` with the `change_id`. Its `kind` says what happened:

- **`test_failed`**: `failed_tests` lists each failing test with its `command`, `exit_code` and the end
  of its output. Reproduce it locally with that command, fix the code (not the test, unless the test is
  wrong), then `venu_save` the fix to the **same** `change_id` and `venu_land` again. Landing again
  without saving a fix returns the same rejection.
- **`conflict`**: a change that landed first touched the same code. Call `venu_checkout` for a fresh
  copy of main (a new `change_id`), re-read the files involved with `venu_read_file`, reapply your
  edit on top, then `venu_save` and `venu_land` with the new `change_id`.
- **`blocked`**: a policy or verification problem, not your code. Stop and tell the person the
  `reason`.

Don't weaken or delete tests to get a change through, and don't edit `.venu/targets.json` unless the
person asked you to: Venu runs tests as main defines them, and edits to that file need a review.
