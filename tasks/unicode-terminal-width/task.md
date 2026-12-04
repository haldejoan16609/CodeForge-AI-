# Task: Unicode-Aware Terminal Display Width

## Project
Click - Python command-line interface toolkit.

## Objective
Improve the existing `term_len()` utility so that it measures terminal display width rather than simply counting Python characters.

## Background
The current implementation removes ANSI escape sequences and returns the length of the remaining string.

Some Unicode characters occupy two terminal columns, while combining marks may occupy no additional columns. This can cause misalignment in terminal tables, help messages and progress displays.

## Requirements

1. Preserve existing ANSI escape-sequence handling.
2. Count ordinary characters as one terminal column.
3. Count East Asian Wide and Fullwidth characters as two columns.
4. Count nonspacing and enclosing combining marks as zero additional columns.
5. Count East Asian Ambiguous characters as one column.
6. Return zero for an empty string.
7. Use Python's built-in `unicodedata` module.
8. Do not introduce a new runtime dependency.
9. Preserve the existing function signature: `term_len(x: str) -> int`.

## Acceptance Criteria

| Input | Expected width |
|---|---:|
| Hello | 5 |
| U+754C (CJK character) | 2 |
| A + U+754C + B | 4 |
| e + U+0301 (combining acute accent) | 1 |
| Empty string | 0 |
| ANSI-coloured U+754C | 2 |

## Constraints

- Do not change unrelated Click functionality.
- Existing compatibility tests must continue to pass.
- Do not introduce external runtime dependencies.
- Complete emoji grapheme-cluster measurement is outside this task.

## Evaluation

A successful implementation must:
- Meet every acceptance criterion.
- Include automated tests for the new behaviour.
- Preserve existing ANSI-related test behaviour.
- Pass the existing Click test suite.

## Deliverables

1. Reference implementation.
2. Automated feature tests.
3. Regression tests.
4. Documentation of the task and expected behaviour.
