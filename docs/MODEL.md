# Traditional Chinese Lunisolar Calendar — computational and historical model

| Field | Value |
| --- | --- |
| Stable provider ID | `chinese` |
| Resource kind | `calendar` |
| Canonical compiled name | `Traditional Chinese Lunisolar Calendar.so` |
| Intended installation | `/System/Resources/Calendars/Traditional Chinese Lunisolar Calendar.so` |

## Calculation

This calendar calculates new moons and solar terms locally. Month eleven contains the December solstice. When thirteen lunar months separate two solstice months, the first month without a principal solar term repeats the previous month number.

The model assigns solar terms to days at UTC+8. For new moons from 1912 through 1928 it uses Beijing mean time (7 h 45 min 40 s east of Greenwich). This distinction reproduces the recorded midnight boundaries in 1914, 1916 and 1920.

The phase calculation uses the new-moon series in chapter 49 of *Astronomical Algorithms* and the [NASA estimates of TT minus UT](https://eclipse.gsfc.nasa.gov/SEcat5/deltatpoly.html). The midnight date follows from the conjunction time after conversion to local time. The provider determines the principal terms from apparent solar longitude at local midnight. Serial zero denotes the new moon in January 2000. Serials −1249 through 1262 cover 1900–2100 with a margin for the solstices. Farther from the modern interval the provider uses its extended solar and lunar longitude model.

## Navigation

Month steps include leap months. Year steps from a leap month missing in the destination year select the following ordinary month. The day is limited to the destination month length. Unsupported inputs leave caller output unchanged.

## Limits

The Chinese calendar matches 73,049 daily checks from 1901 to 2100. The Hong Kong Observatory published 73,048 of the dates. The entry for 30 December 2069 follows from its two neighbours. See [the test record](FORENSIC-AUDIT.md) for details. Offsets are conventions of this model. Projection outside the checked range does not establish an official historical or future date.
