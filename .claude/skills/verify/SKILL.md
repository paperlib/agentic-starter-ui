---
name: verify
description: End-to-end verifications: Must be invoked automatically after UI or code changes, before reporting a task complete.
when_to_use: After editing any source file, fixing a bug, implementing a feature, or before concluding a task.
---

# Verification Checklist

Run these checks in order before declaring work complete. Do not skip steps<b>
(if an environment tool - eg browser - is unavailable, explicitly report what could not be verified.)

1. **Unit & Static Checks:** Run typechecks & linting and fix any failures.
2. **UI & Runtime Verification:** Start the dev server,<b>
     open the affected page in a Google Chrome browser at desktop widths<b>
     interact with the changed UI element(s), take a screenshots to verify layout against `docs/DESIGN.md`,<b>
     and fix any issues and re-check before saying you're done.<b>
     Then repeat the same verifications at mobile widths.
3. **Log & Console Audit:** Confirm there are zero uncaught console errors or server exceptions.
4. **Final Report:** Summarize exact commands run, user flows tested, and any remaining untested edge cases.
