> Historical record from an earlier revision. Its test paths, dependencies and results belong to that revision. See the [current reference and test scope](reference/COVERAGE.md).

# Traditional Chinese Lunisolar Calendar verification

The Chinese calendar matches 73,049 daily checks from 1901 to 2100. The Hong Kong Observatory published 73,048 of the dates. The entry for 30 December 2069 follows from its two neighbours.

The reference dates in `tests/published-months.json` are separate from the calculations. Run `make audit-authorities` for the focused authority checks and the full daily comparison. Release qualification repeats these checks on both the portable package and the native build after extraction.

| Check | Cases per module |
| --- | ---: |
| Daily fields | 73,049 |
| Period start and navigation | 54,217 |
| Numeric day display | 4,948 |
| Consecutive months from 1880 through 2119 | 2,969 |

The continuity checks cover both transitions between the phase series and the extended projection. They verify 29 or 30 days per month, reverse navigation, day numbering, period start and zero-step identity. They test internal consistency outside the published date range. See [the model](MODEL.md) for its limits.

The root audit JSON preserves the earlier October assessment of the previous implementation.
