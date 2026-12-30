# Traditional Chinese Lunisolar Calendar source history

The C++20 implementation replaces the engine at [254caed80cc3](https://github.com/Infiltrator-Projects/Calendar-Chinese/tree/254caed80cc3f80c920f811490c1b6ba8d615f18). That revision supplies the compatibility target, calendar conventions, published data, label vocabulary and regression vectors. Historical audits and the packaged guide describe that lineage.

Common 1.19.98 provides ABI declarations and the external fixture checker. See [the manifest](SOURCE-MANIFEST.json) for the exact revision and compiled inputs. Packaging and ABI test infrastructure follow the World Calendar C++20 project.

Run `bash tools/refresh.sh` after changing tracked build inputs, then run `make check` and `make sanitise`. Generated objects and build directories are disposable.
