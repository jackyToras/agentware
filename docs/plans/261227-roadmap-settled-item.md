# Roadmap: remove an item that is settled

- **Plan:** `261227-roadmap-settled-item`
- **Date:** 2026-12-27
- **Type:** change to the package itself (documentation and one test)
- **This pull request delivers:** the whole plan

## Goal

`ROADMAP.md` still lists item 1 of the strategic roadmap as open. It is settled, so it leaves the
list. Nothing else in the roadmap changes.

Done means:

- [x] Item 1 is gone from the table, and the four sentences that counted or named it agree.
- [x] The other items keep their numbers, because other text refers to them by number.
- [x] The test that protects the roadmap checks the new text as strictly as it checked the old one.

## Design

`tests/gates/test_readme_union.py` compares `ROADMAP.md` with the file at the tag `aw-pre-merge`,
line by line, and allowed exactly three changed lines. Every honest update of the roadmap would
turn it red. The updated lines are now declared in `ROADMAP_UPDATES`, by line number and with their
full new text. The test applies them to the tagged file first and then compares as before. An edit
that is not declared still fails, and so does a declared one that did not happen.

Not chosen: removing the comparison, or allowing any change in these lines. Both would let a later
change slip through unseen.

## Tasks

- [x] **1** Update `ROADMAP.md`. *Check:* seven lines differ from before, one of them is gone.
- [x] **2** Declare the update in the test. *Check:* the nine tests of the file pass.
- [x] **3** Prove that the test still protects the file. *Check:* with one more word changed in the
  roadmap it fails; the old test fails on the new roadmap.

## Test proof

- `python3 -m unittest tests.gates.test_readme_union`: 9 tests, OK.
- One undeclared word in line 74: fails with "unexpected change(s) at line(s) [16, 21, 25, 74]".
- The whole suite runs in the checks of this pull request.

## Undo

Revert the commit. Nothing else depends on it.
