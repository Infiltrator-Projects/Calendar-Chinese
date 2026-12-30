# Traditional Chinese Lunisolar Calendar · model

[Complete reference](reference/README.md) · [Rebuild and test](reference/REBUILD.md) · [Coverage register](reference/COVERAGE.md)

The Chinese lunisolar calendar reconciles lunar months with the solar year. The conjunction is shuò. The twenty-four solar terms divide the ecliptic into 15° intervals. The twelve principal terms, zhōngqì, are at multiples of 30°. The winter solstice, Dōngzhì, fixes month eleven. The Heavenly Stems and Earthly Branches advance together in a cycle of sixty.

Number each conjunction by k from January 2000. The first day belongs to the civil date containing the conjunction. Find the lunar months containing consecutive December solstices. Their serial difference must be 12 or 13. Anchor the first at 11. For 13 months repeat the preceding number at the first subsequent month without a principal term and set special only on that second occurrence. Compare floor(solar longitude/30) modulo 12 at the two local midnights that delimit the month. Equal sectors indicate a missing term. A term on the next conjunction date belongs to the next month.

Starting with solstice year G, increment the civil year label Y at month 1. Return year 1+((Y+2636) mod 60) and auxiliary 1+floor((Y+2636)/60). Invert as 60(auxiliary−1)+year−1−2636. For period steps advance physical lunations. For year steps find the same number and leap identity in the target year. An absent leap occurrence moves to the following regular month. Clamp day 30 where necessary.

Solar terms use UTC+8. For modern conjunction coordinates in [2419403,2425613) use 27940 seconds east, the selected historical Beijing mean time. Else use 28800 seconds. The extended orbital calculation uses UTC+8.
