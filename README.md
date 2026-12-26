# blood-ports

Small, dependency-free Blood ports of pure-logic crates from the crates.io top 1,000.

Six generic libraries, 46 source crates, one subagent per library:

| Library | Source crates |
|---|---|
| `hashers` | seahash, twox-hash, xxhash-rust, foldhash, ahash, fxhash, rustc-hash |
| `text` | heck, convert_case, Inflector, strsim, shlex, mime, email_address, textwrap, unindent, comfy-table |
| `unicode` | unicode-ident, unicode-xid, unicode-properties, unicode_categories, unicode-bidi, unicode-linebreak, unicode-segmentation, stringprep |
| `codecs` | cobs, weezl, cesu8, simd_cesu8, half, salsa20, aes, cbc, ctr, block-padding |
| `formats` | plist, rust-ini, jsonptr, json-patch, fax, zopfli, multer |
| `math` | num-complex, smawk, sketches-ddsketch, rand_distr |

Every library is pure Blood (`caps: []`, no FFI, no dependencies beyond `std`). Source files are credited in
each module header; see `NOTICE.md` for versions, licences and upstream repositories, and `LICENSES/` for the licence texts.

## Gates

From the workspace root:

```sh
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
blood lint
```

Individual packages can be tested from their own directory, for example `cd hashers && blood test`.

Benchmark results and verification commands: `BENCHMARKS.md`.
