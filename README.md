# Traditional Chinese Lunisolar Calendar

The Chinese lunisolar calendar reconciles lunar months with the solar year. The conjunction is shuò. The twenty-four solar terms divide the ecliptic into 15° intervals. The twelve principal terms, zhōngqì, are at multiples of 30°. The winter solstice, Dōngzhì, fixes month eleven. The Heavenly Stems and Earthly Branches advance together in a cycle of sixty.

The InfiltratorOS calendar resource `chinese` implements the rules in the [Traditional Chinese Lunisolar Calendar manual](docs/GUIDE.pdf). The PDF includes the historical convention, calculations, numerical limits, worked examples, vocabulary, public interface, reconstruction procedure and tests.

- [History, cultural use and regional variants](docs/HISTORY.md) · also in the [manual](docs/GUIDE.pdf#page=20) from page 20
- [Source history](SOURCE.md)

## Build and verify

Use a native GNU/Linux C++20 toolchain with Make, Bash and binutils. The public declarations are included. No Common source checkout or third-party development library is required for a normal build or test.

```sh
make -j2
make check
make audit-authorities
make sanitise
```

The portable resource is `build/Traditional Chinese Lunisolar Calendar.so`. Use `make deb` in a clean Git checkout for the portable Debian package or `make native-deb` for profile-guided compilation. The existing release workflow retains its source and Common revision identities.

## Model boundary

The offline almanac derives from the project’s Hong Kong Observatory transcription. The day number for 30 December 2069 was inferred from adjacent published days 16 and 18. Future computed dates can change when conjunctions near midnight are refined. The rows represent published evidence within their stated dates. The astronomical projection is a separate specification.

## Installed files

The portable and native packages install `/System/Libraries/Calendars/Traditional Chinese Lunisolar.so` and `/System/Resources/Manuals/Calendars/Traditional Chinese Lunisolar.pdf`. The package identifier remains `calendar-chinese`.
