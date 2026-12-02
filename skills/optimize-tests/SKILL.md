---
name: optimize-tests
description: Exhaustively review and optimize an existing test suite, removing obsolete, redundant, and ineffective tests while preserving meaningful regression coverage. Use when the user requests a suite-wide test cleanup or value audit, not for routine feature verification.
---

Review all test code exhaustively and implement the cleanup. The goal is a smaller, clearer, faster suite that catches meaningful regressions, not a target test count or a higher coverage percentage.

Inventory the full suite, including skipped tests, fixtures, helpers, snapshots, test configuration, and CI test commands. Review every test file rather than sampling. Compare tests with the current production code and supported behavior; do not assume code is dead because a test is old or a feature was renamed. Track review progress compactly so no area is silently skipped.

For each test, identify the real regression it would catch and whether its assertions would fail if that behavior broke. Look for tests of removed functionality, duplicate scenarios, tautologies, assertions too weak to detect failure, tests that merely repeat the implementation, and mocks that replace the very behavior supposedly under test. Treat these as findings to investigate, not automatic reasons to delete every mock, snapshot, or small unit test.

Remove tests with no remaining purpose. Consolidate overlapping tests when their distinct cases and failure boundaries remain covered. When a test protects an important behavior but tests it poorly, repair or replace it with a focused behavioral test. Preserve valuable edge cases, error paths, integration contracts, and past regression cases. Never delete or weaken a test merely because it fails, runs slowly, or is difficult to maintain.

Remove fixtures, helpers, snapshots, and dependencies made unused by the cleanup after checking their remaining uses. Reduce unnecessary setup, repeated expensive work, and arbitrary waits where practical, without sacrificing isolation or determinism. Keep production changes outside this cleanup unless necessary and within the user's requested scope.

Establish the existing test baseline where feasible. Use targeted runs while editing, then run the full applicable suite once the cleanup is complete. Distinguish pre-existing failures from introduced regressions; report blocked or unrun checks honestly. Do not claim exhaustive review if any areas remain unreviewed.

Summarize what was removed, consolidated, or repaired and why. Report verification results, remaining concerns, and measured changes in test count or runtime when available. Do not invent performance gains or add low-value tests to replace the ones removed.
