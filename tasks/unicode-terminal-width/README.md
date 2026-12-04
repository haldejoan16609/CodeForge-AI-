# Unicode-Aware Terminal Display Width

## Project
Click - Python command-line interface toolkit.

## Objective
Improve `term_len()` to measure terminal display width rather than simply counting Python characters.

## Implementation
The implementation is located in `reference/_compat.py`.

It uses Python's built-in `unicodedata` module and preserves ANSI escape-sequence removal through Click's existing `strip_ansi()` functionality.

The width calculation follows these rules:

- Ordinary characters: 1 column.
- East Asian Wide characters: 2 columns.
- East Asian Fullwidth characters: 2 columns.
- Nonspacing combining marks (Mn): 0 columns.
- Enclosing combining marks (Me): 0 columns.
- East Asian Ambiguous characters: 1 column.
- Empty strings: 0 columns.

No external runtime dependency is introduced.

## Automated tests
The `tests` directory contains:

- `test_compat.py` - Unicode display-width tests and ANSI regression tests.
- `test_imports.py` - Import allowlist regression test for `unicodedata`.

## Verification results

Environment: Python 3.13.14

Compatibility tests:
178 passed.

Full Click test suite:
2553 passed, 109 skipped, 31000 deselected, 1 xfailed.

## Scope limitation
Complete emoji grapheme-cluster measurement is outside the scope of this task.
