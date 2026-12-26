# blood-ports

Small, dependency-free Blood ports of pure-logic crates from the crates.io top 1,000.

The workspace is split into generic libraries: `hashers`, `text`, `unicode`, `codecs`, `formats` and `math`.
Each library is self-contained, requires no capabilities or FFI, and exposes simple one-shot APIs plus tests.

Ported sources are credited in each file's header. All original crates are MIT/Apache-2.0 compatible; see the
generated port report for exact versions and licence strings.
