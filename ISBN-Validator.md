# ISBN-Validator

*freeCodeCamp debugging lab, September 2026*

## What it does
Validates ISBN-10 and ISBN-13 codes by calculating and comparing check digits. It handles malformed input: wrong length, non-numeric length, input that isn't comma-separated, and invalid characters.

This lab was different from the others: the starter code was broken, and my job was to find and fix the bugs rather than write it from scratch.

## Tools and concepts
Core Python: string slicing and indexing, list comprehensions, `try`/`except`.

## Bugs fixed
| Bug | Cause |
|---|---|
| `TypeError` | Wrong number of arguments passed to `len()` |
| Off-by-one error | A slice was off by one; found by manually counting string indices |
| Unhandled `ValueError` | Bad input such as `int('-')` crashed the program; fixed with `try`/`except ValueError` |
| `IndentationError` | Misaligned block |

## What I learned
Debugging someone else's code is a different skill from writing your own: you have to read carefully, trace values by hand, and work out what the author intended.

[[Home]]
