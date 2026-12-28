# blood-ports

**Repository: https://github.com/Kyza/blood-ports** · **Full report (Catppuccin Mocha, GitHub Pages): https://kyza.github.io/blood-ports/**

46 pure-logic crates from the crates.io top 1,000, grouped into six dependency-free Blood libraries. Pinned to **Blood 0.0.25** in `workspace.blood`.

Every library is pure Blood: `caps: []`, no FFI, no dependencies beyond `std`. Source files are credited in each module header; see `NOTICE.md` for versions, licences and upstream repositories, and `LICENSES/` for the licence texts.

## Summary

- **46** source crates in **6** generic libraries: `hashers`, `text`, `unicode`, `codecs`, `formats`, `math`
- **117** tests pass; **19,223** Blood lines across **72** files
- **6 / 6** libraries within 1.10x of the Rust originals in both speed and peak RSS (max speed **1.077x**, max RSS **0.999x**); all benchmark checksums match
- All 46 upstream crates are permissively licensed (no GPL)
- Repository: https://github.com/Kyza/blood-ports
- GitHub Pages: https://kyza.github.io/blood-ports/

## Benchmarks vs Rust originals

Blood 0.0.25 release builds vs the original Rust crates. Identical deterministic workloads, 15 runs each, release builds with integer overflow checks, matching checksums. Measured on Intel(R) Core(TM) Ultra 9 290HX Plus (x86_64, 24 logical CPUs).

| Library | Crates | Iters | Rust ms | Blood ms | Blood/Rust wall | Blood/Rust p95 | RSS Blood/Rust KiB | RSS ratio | Checksum |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `hashers` | 7 | 5000 | 446.24 | 480.54 | 1.077x | 1.080x | 18708 / 18960 | 0.987x | `302533304675408304` (MATCH) |
| `text` | 10 | 10000 | 717.87 | 589.83 | 0.822x | 0.822x | 18772 / 19024 | 0.987x | `1457166560737650725` (MATCH) |
| `unicode` | 8 | 20000 | 752.67 | 480.27 | 0.638x | 0.660x | 18708 / 19024 | 0.983x | `14253378472646856645` (MATCH) |
| `codecs` | 10 | 20000 | 222.00 | 231.00 | 1.041x | 1.036x | 18920 / 18940 | 0.999x | `3219912529457365413` (MATCH) |
| `formats` | 7 | 180 | 1900.45 | 220.26 | 0.116x | 0.115x | 18772 / 18976 | 0.989x | `961001650321095717` (MATCH) |
| `math` | 4 | 10000 | 814.16 | 658.75 | 0.809x | 0.821x | 18772 / 19024 | 0.987x | `2793557640276106334` (MATCH) |

Every library stays within 1.10x of Rust in both wall time and peak RSS, with Blood faster on 4 of 6 libraries. All Blood/Rust checksum pairs match.

## What's inside

High-complexity candidates were excluded: 11 entries, including `unicode-normalization` and `hdrhistogram`.

### `hashers`

- **Crates:** 7 · **Files:** 10 · **Lines:** 1,150 · **Tests:** 13 · **vs Rust:** 1.077x speed · 0.987x RSS

#### seahash v4.1.0 (MIT, crates.io #726)

- **Blood modules:** `hashers/seahash.blood`
- **Public API (2):** `fn seahash`, `fn seahash_seeded`
- **Port notes:** Ported from seahash 4.1.0 (MIT): src/reference.rs, src/helper.rs and src/buffer.rs.

#### twox-hash v2.1.5 (MIT, crates.io #474)

- **Blood modules:** `hashers/xxhash.blood`
- **Public API (3):** `fn xxh32`, `fn xxh64`, `fn xxh3_64`
- **Port notes:** Ported from xxhash-rust 0.8.21 (BSL-1.0): src/xxh32.rs, src/xxh64.rs, src/xxh3.rs, src/const_xxh32.rs, src/const_xxh64.rs, src/const_xxh3.rs and src/xxh3_common.rs. Scalar/reference paths only; no SIMD. Cross-checked against twox-hash 2.1.5 (MIT).

#### xxhash-rust v0.8.21 (BSL-1.0, crates.io #759)

- **Blood modules:** `hashers/xxhash.blood`
- **Public API (3):** `fn xxh32`, `fn xxh64`, `fn xxh3_64`
- **Port notes:** Ported from xxhash-rust 0.8.21 (BSL-1.0): src/xxh32.rs, src/xxh64.rs, src/xxh3.rs, src/const_xxh32.rs, src/const_xxh64.rs, src/const_xxh3.rs and src/xxh3_common.rs. Scalar/reference paths only; no SIMD. Cross-checked against twox-hash 2.1.5 (MIT).

#### foldhash v0.2.0 (Zlib, crates.io #125)

- **Blood modules:** `hashers/foldhash.blood`
- **Public API (1):** `fn foldhash`
- **Port notes:** Ported from foldhash 0.2.0 (Zlib): src/lib.rs, src/seed.rs, src/fast.rs and src/quality.rs. Uses the "quality" FoldHasher with the deterministic FixedState seed derivation: per_hasher_seed = folded_multiply(seed, ARBITRARY4) ^ ARBITRARY3 and the fixed shared seed [ARBITRARY6..ARBITRARY11].

#### ahash v0.8.17 (MIT OR Apache-2.0, crates.io #141)

- **Blood modules:** `hashers/ahash.blood`
- **Public API (1):** `fn ahash`
- **Port notes:** Ported from ahash 0.8.17 (MIT OR Apache-2.0): src/fallback_hash.rs, src/operations.rs and src/random_state.rs. This is the portable fallback algorithm only; the AES-NI hardware path (src/aes_hash.rs) was omitted. Keys follow `RandomState::with_seeds(key_a, key_b, 0, 0)`: buffer = [key_a ^ PI2[0], key_b ^ PI2[1]] and keys = [PI2[2], PI2[3]].

#### fxhash v0.2.1 (Apache-2.0/MIT, crates.io #770)

- **Blood modules:** `hashers/fxhash.blood`
- **Public API (2):** `fn fxhash64`, `fn fxhash32`
- **Port notes:** Ported from fxhash 0.2.1 (Apache-2.0/MIT), lib.rs `FxHasher64` and `FxHasher32` (the classic FxHash also shipped by rustc-hash 2.1.5, Apache-2.0 OR MIT). rustc-hash 2.x replaced FxHash with a polynomial byte hash; this module keeps the classic multiply/rotate FxHash named by `fxhash64`/`fxhash32`.

#### rustc-hash v2.1.5 (Apache-2.0 OR MIT, crates.io #95)

- **Blood modules:** `hashers/rustc_hash.blood`
- **Public API (2):** `fn rustc_hash64`, `fn rustc_hash32`
- **Port notes:** Ported from rustc-hash 2.1.5 (Apache-2.0 OR MIT): src/lib.rs (`FxHasher`, `hash_bytes`, `multiply_mix`, `add_to_hash`, `finish`). `rustc_hash64` is the 64-bit pointer-width configuration (`K = 0xf1357aea2e62a9c5`, finish `rotate_left(26)`); `rustc_hash32` is the 32-bit pointer-width configuration (`K = 0x93d765dd`, `write_u64` mixes low then high 32 bits, finish `rotate_left(15) ^ hash`). The wide `multiply_mix` path used on x86_64/aarch64 is ported; the narrow 32-bit `multiply_mix` fallback is not.

<details><summary>13 tests in hashers</summary>

- seahash empty and multi-byte vectors
- seahash seeded vectors
- seahash 32-byte block boundaries
- xxh32 vectors
- xxh64 vectors
- xxh3_64 vectors
- foldhash empty and multi-byte vectors
- foldhash long input vectors
- ahash empty and multi-byte vectors
- ahash block-boundary vectors
- fxhash empty and multi-byte vectors
- rustc_hash empty and multi-byte vectors
- rustc_hash long input vectors

</details>

### `text`

- **Crates:** 10 · **Files:** 13 · **Lines:** 3,347 · **Tests:** 22 · **vs Rust:** 0.822x speed · 0.987x RSS

#### heck v0.5.0 (MIT OR Apache-2.0, crates.io #26)

- **Blood modules:** `text/case.blood`
- **Public API (15):** `enum Case`, `fn split_words`, `fn to_case`, `fn to_snake`, `fn to_screaming_snake`, `fn to_kebab`, `fn to_pascal`, `fn to_camel`, `fn to_title`, `fn to_train`, `fn to_sentence`, `fn to_upper`, `fn to_lower`, `fn pluralize`, `fn singularize`
- **Port notes:** Case conversion and English inflection for the `text` package. Ported from: - heck 0.5.0 (MIT OR Apache-2.0), Copyright (c) 2016 Varun Sudhakaran, word-boundary transform algorithm (`transform`, `lowercase`, `uppercase`, `capitalize`). - convert_case 0.12.0 (MIT), Copyright (c) 2018 David Parrish, `Case` names and patterns. - Inflector 0.11.4 (BSD-2-Clause), Copyright (c) Josh Teeter, pluralize/singularize rule lists and uncountable word table.

#### convert_case v0.12.0 (MIT, crates.io #249)

- **Blood modules:** `text/case.blood`
- **Public API (15):** `enum Case`, `fn split_words`, `fn to_case`, `fn to_snake`, `fn to_screaming_snake`, `fn to_kebab`, `fn to_pascal`, `fn to_camel`, `fn to_title`, `fn to_train`, `fn to_sentence`, `fn to_upper`, `fn to_lower`, `fn pluralize`, `fn singularize`
- **Port notes:** Case conversion and English inflection for the `text` package. Ported from: - heck 0.5.0 (MIT OR Apache-2.0), Copyright (c) 2016 Varun Sudhakaran, word-boundary transform algorithm (`transform`, `lowercase`, `uppercase`, `capitalize`). - convert_case 0.12.0 (MIT), Copyright (c) 2018 David Parrish, `Case` names and patterns. - Inflector 0.11.4 (BSD-2-Clause), Copyright (c) Josh Teeter, pluralize/singularize rule lists and uncountable word table.

#### Inflector v0.11.4 (BSD-2-Clause, crates.io #862)

- **Blood modules:** `text/case.blood`
- **Public API (15):** `enum Case`, `fn split_words`, `fn to_case`, `fn to_snake`, `fn to_screaming_snake`, `fn to_kebab`, `fn to_pascal`, `fn to_camel`, `fn to_title`, `fn to_train`, `fn to_sentence`, `fn to_upper`, `fn to_lower`, `fn pluralize`, `fn singularize`
- **Port notes:** Case conversion and English inflection for the `text` package. Ported from: - heck 0.5.0 (MIT OR Apache-2.0), Copyright (c) 2016 Varun Sudhakaran, word-boundary transform algorithm (`transform`, `lowercase`, `uppercase`, `capitalize`). - convert_case 0.12.0 (MIT), Copyright (c) 2018 David Parrish, `Case` names and patterns. - Inflector 0.11.4 (BSD-2-Clause), Copyright (c) Josh Teeter, pluralize/singularize rule lists and uncountable word table.

#### strsim v0.11.1 (MIT, crates.io #52)

- **Blood modules:** `text/strsim.blood`
- **Public API (7):** `fn hamming`, `fn levenshtein`, `fn osa_distance`, `fn damerau_levenshtein`, `fn jaro`, `fn jaro_winkler`, `fn sorensen_dice`
- **Port notes:** String similarity metrics for the `text` package. Ported from strsim 0.11.1 (MIT), Copyright (c) 2015 Danny Guo, Titus Wormer, Fredrik Röbergh, Dominik Brämer, et al. Operates on Unicode scalars like the upstream crate.

#### shlex v2.0.1 (MIT OR Apache-2.0, crates.io #67)

- **Blood modules:** `text/shlex.blood`
- **Public API (2):** `fn split_bytes`, `fn split`
- **Port notes:** POSIX shell-like word splitting for the `text` package. Ported from shlex 2.0.1 (MIT OR Apache-2.0), Copyright 2015 Nicholas Allegra (comex).

#### mime v0.3.18 (MIT OR Apache-2.0, crates.io #192)

- **Blood modules:** `text/mime.blood`
- **Public API (17):** `struct Mime`, `fn Mime.parse`, `fn Mime.kind`, `fn Mime.subtype`, `fn Mime.suffix`, `fn Mime.essence`, `fn Mime.to_str`, `fn Mime.param`, `fn text_plain`, `fn octet_stream`, `fn kind`, `fn subtype`, `fn suffix`, `fn essence`, `fn param`, `fn parse`, `fn parse_mime`
- **Port notes:** Media type parsing for the `text` package. Ported from mime 0.3.18 (MIT OR Apache-2.0), Copyright (c) 2014-2018 Sean McArthur. The parser keeps the upstream token grammar, parameter grammar and error kinds; parameters are stored as a simple name/value list, so `to_str` re-serializes them unquoted and with normalized spacing instead of preserving the original source bytes.

#### email_address v0.3.1 (MIT OR Apache-2.0, crates.io #901)

- **Blood modules:** `text/email.blood`
- **Public API (7):** `struct EmailAddress`, `fn EmailAddress.parse`, `fn parse_email`, `fn is_valid`, `fn EmailAddress.is_valid`, `fn to_str`, `fn EmailAddress.to_str`
- **Port notes:** Email address validation for the `text` package. Ported from email_address 0.3.1 (MIT OR Apache-2.0), Copyright 2025 Simon Johnston. Implements the upstream default parser options: display names allowed, domain literals allowed, minimum sub-domains 0, local part limited to 64 bytes. The diesel/sqlx/serde/ utoipa/zeroize integrations are not ported.

#### textwrap v0.16.4 (MIT, crates.io #342)

- **Blood modules:** `text/textwrap.blood`
- **Public API (4):** `fn wrap`, `fn fill`, `fn indent`, `fn dedent`
- **Port notes:** Word wrapping, filling, indenting and dedenting for the `text` package. Ported from textwrap 0.16.4 (MIT), Copyright (c) 2017 Martin Geisler. Uses the upstream first-fit greedy algorithm with ASCII-space word separation, hyphen splitting and long-word breaking. No optimal-fit, hyphenation dictionaries, terminal-size detection, unicode-linebreak or ANSI escape skipping.

#### unindent v0.2.5 (MIT OR Apache-2.0, crates.io #587)

- **Blood modules:** `text/unindent.blood`
- **Public API (1):** `fn unindent`
- **Port notes:** Common-indentation removal for the `text` package. Ported from unindent 0.2.5 (MIT OR Apache-2.0), Copyright (c) 2018 David Tolnay. Follows the upstream rules: count leading whitespace on every line after the first, ignoring whitespace-only lines; take the minimum; drop the first line when the text starts with a newline; remove that minimum from every line after the first; keep blank lines and CRLF line endings.

#### comfy-table v8.0.1 (MIT, crates.io #914)

- **Blood modules:** `text/comfy_table.blood`
- **Public API (6):** `struct Table`, `fn Table.new`, `fn Table.header`, `fn Table.row`, `fn Table.set_max_width`, `fn Table.render`
- **Port notes:** ASCII table rendering for the `text` package. Ported from comfy-table 8.0.1 (MIT), Copyright (c) 2020 Nils André. Uses the upstream `ASCII_FULL` preset (`+---+` top/bottom, `| cell |` rows with one space of padding on each side, `+===+` header separator, `|---+---|` row separators) and left alignment. Dynamic content arrangement is replaced by a simple `set_max_width` that shrinks the widest columns and wraps wrapped cell lines with `textwrap.wrap`; colours, styling and terminal-width detection are not ported.

<details><summary>22 tests in text</summary>

- case: heck word boundaries and all cases
- case: heck upstream vectors
- pluralize: Inflector rule vectors
- singularize: Inflector rule vectors
- strsim: hamming and levenshtein upstream vectors
- strsim: osa and damerau upstream vectors
- strsim: jaro and jaro-winkler upstream vectors
- strsim: sorensen-dice upstream vectors
- shlex: upstream split vectors
- shlex: errors and byte splitting
- mime: constants and accessors
- mime: parsing and parameters
- mime: rejects empty and invalid tokens
- email: upstream valid examples
- email: upstream invalid examples and error kinds
- email: parse wraps the original text
- textwrap: upstream wrap vectors
- textwrap: fill, indent and dedent
- unindent: upstream behaviour
- comfy_table: simple table matches comfy-table ASCII_FULL
- comfy_table: missing columns and single column
- comfy_table: multi-line cells and max width wrapping

</details>

### `unicode`

- **Crates:** 8 · **Files:** 16 · **Lines:** 6,546 · **Tests:** 21 · **vs Rust:** 0.638x speed · 0.983x RSS

#### unicode-ident v1.0.27 ((MIT OR Apache-2.0) AND Unicode-3.0, crates.io #18)

- **Blood modules:** `unicode/xid.blood`, `unicode/tables_xid.blood`
- **Public API (2):** `fn is_xid_start`, `fn is_xid_continue`
- **Port notes:** XID_Start / XID_Continue (UAX #31). Ported from: - unicode-ident 1.0.27 (`src/lib.rs`, `src/tables.rs`), UCD 18.0.0, licence: (MIT OR Apache-2.0) AND Unicode-3.0, Copyright (c) David Tolnay. - unicode-xid 0.2.6 (`src/lib.rs`, `src/tables.rs`), UCD 16.0.0, licence: MIT OR Apache-2.0, Copyright 2012-2024 The Rust Project Developers. The lookup uses unicode-ident's 2-level trie over 512-bit leaf chunks; unicode-xid is the older equivalent range-table implementation of the same properties. Code points above U+10FFFF return `false`. XID_Start / XID_Continue trie tables for `xid.blood`. Ported verbatim from unicode-ident 1.0.27 `src/tables.rs` (UCD 18.0.0; MIT OR Apache-2.0 AND Unicode-3.0, Copyright (c) David Tolnay). The 2-level trie indexes 512-bit leaf chunks; `TRIE_*` holds chunk numbers and `LEAF` holds the packed bitmaps (XID_Start and XID_Continue share `LEAF`).

#### unicode-xid v0.2.6 (MIT OR Apache-2.0, crates.io #231)

- **Blood modules:** `unicode/xid.blood`, `unicode/tables_xid.blood`
- **Public API (2):** `fn is_xid_start`, `fn is_xid_continue`
- **Port notes:** XID_Start / XID_Continue (UAX #31). Ported from: - unicode-ident 1.0.27 (`src/lib.rs`, `src/tables.rs`), UCD 18.0.0, licence: (MIT OR Apache-2.0) AND Unicode-3.0, Copyright (c) David Tolnay. - unicode-xid 0.2.6 (`src/lib.rs`, `src/tables.rs`), UCD 16.0.0, licence: MIT OR Apache-2.0, Copyright 2012-2024 The Rust Project Developers. The lookup uses unicode-ident's 2-level trie over 512-bit leaf chunks; unicode-xid is the older equivalent range-table implementation of the same properties. Code points above U+10FFFF return `false`. XID_Start / XID_Continue trie tables for `xid.blood`. Ported verbatim from unicode-ident 1.0.27 `src/tables.rs` (UCD 18.0.0; MIT OR Apache-2.0 AND Unicode-3.0, Copyright (c) David Tolnay). The 2-level trie indexes 512-bit leaf chunks; `TRIE_*` holds chunk numbers and `LEAF` holds the packed bitmaps (XID_Start and XID_Continue share `LEAF`).

#### unicode-properties v0.1.5 ((MIT OR Apache-2.0) AND Unicode-3.0, crates.io #508)

- **Blood modules:** `unicode/categories.blood`, `unicode/tables_categories.blood`
- **Public API (10):** `enum Category`, `fn category`, `fn is_letter`, `fn is_mark`, `fn is_number`, `fn is_punctuation`, `fn is_symbol`, `fn is_separator`, `fn is_other`, `fn is_emoji`
- **Port notes:** General_Category groups and emoji properties. Ported from: - unicode-properties 0.1.5 (`src/lib.rs`, `src/tables.rs`), UCD 18.0.0, licence: (MIT OR Apache-2.0) AND Unicode-3.0, Copyright (c) The Rust Project Developers. - unicode_categories 0.1.1 (`src/lib.rs`, `src/tables.rs`), licence: MIT OR Apache-2.0 (the older per-category implementation of the same General_Category property). The 30 General_Category values are grouped into the 7 `GeneralCategoryGroup`s (`Category`). The range tables (flat `[lo, hi, ...]` plus parallel value arrays) are in `blood`. General-category and emoji-property range tables for `categories.blood`. Ported from unicode-properties 0.1.5 `src/tables.rs` (UCD 18.0.0; (MIT OR Apache-2.0) AND Unicode-3.0, Copyright (c) The Rust Project Developers). Each range table is flat `[lo0, hi0, lo1, hi1, ...]` inclusive code-point ranges, sorted and non-overlapping, with a parallel value array. `GC_GROUPS` values index the `Category` enum order (0 Letter .. 6 Other). `EMOJI_STATUS` values index the EmojiStatus variant order: 0 NonEmoji, 1 NonEmojiButEmojiComponent, 2 EmojiPresentation, 3 EmojiModifierBase, 4 EmojiPresentationAndModifierBase, 5 EmojiOther, 6 EmojiPresentationAndEmojiComponent, 7 EmojiPresentationAndModifierAndEmojiComponent, 8 EmojiOtherAndEmojiComponent

#### unicode_categories v0.1.1 (MIT OR Apache-2.0, crates.io #909)

- **Blood modules:** `unicode/categories.blood`, `unicode/tables_categories.blood`
- **Public API (10):** `enum Category`, `fn category`, `fn is_letter`, `fn is_mark`, `fn is_number`, `fn is_punctuation`, `fn is_symbol`, `fn is_separator`, `fn is_other`, `fn is_emoji`
- **Port notes:** General_Category groups and emoji properties. Ported from: - unicode-properties 0.1.5 (`src/lib.rs`, `src/tables.rs`), UCD 18.0.0, licence: (MIT OR Apache-2.0) AND Unicode-3.0, Copyright (c) The Rust Project Developers. - unicode_categories 0.1.1 (`src/lib.rs`, `src/tables.rs`), licence: MIT OR Apache-2.0 (the older per-category implementation of the same General_Category property). The 30 General_Category values are grouped into the 7 `GeneralCategoryGroup`s (`Category`). The range tables (flat `[lo, hi, ...]` plus parallel value arrays) are in `blood`. General-category and emoji-property range tables for `categories.blood`. Ported from unicode-properties 0.1.5 `src/tables.rs` (UCD 18.0.0; (MIT OR Apache-2.0) AND Unicode-3.0, Copyright (c) The Rust Project Developers). Each range table is flat `[lo0, hi0, lo1, hi1, ...]` inclusive code-point ranges, sorted and non-overlapping, with a parallel value array. `GC_GROUPS` values index the `Category` enum order (0 Letter .. 6 Other). `EMOJI_STATUS` values index the EmojiStatus variant order: 0 NonEmoji, 1 NonEmojiButEmojiComponent, 2 EmojiPresentation, 3 EmojiModifierBase, 4 EmojiPresentationAndModifierBase, 5 EmojiOther, 6 EmojiPresentationAndEmojiComponent, 7 EmojiPresentationAndModifierAndEmojiComponent, 8 EmojiOtherAndEmojiComponent

#### unicode-bidi v0.3.18 (MIT OR Apache-2.0, crates.io #285)

- **Blood modules:** `unicode/bidi.blood`, `unicode/tables_bidi.blood`
- **Public API (3):** `enum BidiClass`, `fn bidi_class`, `fn reorder_line`
- **Port notes:** Unicode Bidirectional Algorithm (UAX #9), simplified. Ported from unicode-bidi 0.3.18 (`src/lib.rs`, `src/char_data/mod.rs`, `src/char_data/tables.rs`, `src/explicit.rs`, `src/prepare.rs`, `src/implicit.rs`, `src/level.rs`), UCD 16.0.0, licence: MIT OR Apache-2.0, Copyright 2015 The Servo Project Developers. `bidi_class` returns the Bidi_Class property (`BIDI_RANGES`/`BIDI_VALUES` in `tables_bidi.blood`, default L). `reorder_line` applies a simplified UAX #9 to the string: paragraph splitting on class B, paragraph base direction from the first strong character (P2/P3), X1-X8 explicit embeddings/overrides and isolates, W1-W7 weak resolution, N1-N2 neutral resolution, I1-I2 implicit levels, L1 resets and L2 reordering, one line per paragraph. Explicit formatting controls (LRE/RLE/LRO/RLO/PDF) are resolved to BN for class resolution as UAX #9 X9 specifies. Simplifications: bracket-pair rule N0 is not implemented (no BidiBrackets table), and L3/L4 (combining marks / mirroring) are left to the caller. Bidi_Class range table for `bidi.blood`. Ported from unicode-bidi 0.3.18 `src/char_data/tables.rs` (UCD 16.0.0; MIT OR Apache-2.0, Copyright 2015 The Servo Project Developers). `BIDI_RANGES` is flat `[lo0, hi0, lo1, hi1, ...]` inclusive ranges; `BIDI_VALUES` indexes the `BidiClass` enum order (0 L, 1 R, 2 AL, 3 EN, 4 ES, 5 ET, 6 AN, 7 CS, 8 NSM, 9 BN, 10 B, 11 S, 12 WS, 13 ON, 14 LRE, 15 LRO, 16 RLE, 17 RLO, 18 PDF, 19 LRI, 20 RLI, 21 FSI, 22 PDI). Code points not listed default to L (UAX #9).

#### unicode-linebreak v0.1.5 (Apache-2.0, crates.io #832)

- **Blood modules:** `unicode/linebreak.blood`, `unicode/tables_linebreak.blood`
- **Public API (3):** `enum BreakClass`, `fn linebreak_class`, `fn break_opportunities`
- **Port notes:** Unicode Line Breaking Algorithm (UAX #14) pair table. Ported from unicode-linebreak 0.1.5 (`src/lib.rs`, `src/shared.rs`, `src/tables.rs`), UCD 15.0.0, licence: Apache-2.0, Copyright (c) 2017-2019 Wim Looman. `linebreak_class` returns the Line_Break property from the 3-level trie in `tables_linebreak.blood`. `break_opportunities` returns the byte offsets at which a line break is allowed (including end-of-text), using the crate's `PAIR_TABLE` and state machine. UAX #14 line-break property tables for `linebreak.blood`. Ported from unicode-linebreak 0.1.5 `src/tables.rs` and `src/shared.rs` (UCD 15.0.0; Apache-2.0, Copyright (c) 2017-2019 Wim Looman). `BREAK_PROP_TRIE_INDEX` and `BREAK_PROP_TRIE_DATA` are the 3-level trie used by `break_property`; data values index the `BreakClass` enum order (0 Mandatory .. 42 Unknown). `PAIR_TABLE[row][col]` is the pair table entry: bit 7 (`0x80`) allows a break, bit 6 (`0x40`) makes it mandatory, and the low 6 bits are the next state index. Row/column 43 is end-of-text (`eot`) and row 44 is start-of-text (`sot`).

#### unicode-segmentation v1.14.0 (MIT OR Apache-2.0, crates.io #224)

- **Blood modules:** `unicode/segmentation.blood`, `unicode/tables_segmentation.blood`
- **Public API (2):** `fn word_boundaries`, `fn sentence_boundaries`
- **Port notes:** UAX #29 word and sentence boundaries. Ported from unicode-segmentation 1.14.0 (`src/word.rs`, `src/sentence.rs`, `src/tables.rs`), UCD 18.0.0, licence: MIT OR Apache-2.0, Copyright 2012-2018 The Rust Project Developers. Grapheme clusters are already provided by `std.text`; this file ports the word and sentence boundary state machines. `word_boundaries` and `sentence_boundaries` return boundary byte offsets in ascending order, including `0` and `s.len()` (an empty string returns `[0]`). The crate's per-block lookup tables are replaced by a binary search over the same range tables in `tables_segmentation.blood`. UAX #29 word/sentence break property tables for `segmentation.blood`. Ported from unicode-segmentation 1.14.0 `src/tables.rs` (UCD 18.0.0; MIT OR Apache-2.0, Copyright 2012-2018 The Rust Project Developers). The crate's per-block lookup tables are pure speed optimisations and are replaced by a binary search over the same sorted range tables. `WORD_TABLE_VALUES` indexes the WordCat enum order: 0 ALetter, 1 Any, 2 CR, 3 DoubleQuote, 4 Extend, 5 ExtendNumLet, 6 Format, 7 HebrewLetter, 8 Katakana, 9 LF, 10 MidLetter, 11 MidNum, 12 MidNumLet, 13 Newline, 14 Numeric, 15 RegionalIndicator, 16 SingleQuote, 17 WSegSpace, 18 Zwj `SENTENCE_TABLE_VALUES` indexes the SentenceCat enum order: 0 ATerm, 1 Any, 2 CR, 3 Close, 4 Extend, 5 Format, 6 LF, 7 Lower, 8 Numeric, 9 OLetter, 10 SContinue, 11 STerm, 12 Sep, 13 Sp, 14 Upper `PICTOGRAPHIC_RANGES` is the `EC_Extended_Pictographic` subset of `emoji_cat_table` (flat inclusive `[lo, hi]` pairs).

#### stringprep v0.1.5 (MIT/Apache-2.0, crates.io #493)

- **Blood modules:** `unicode/stringprep.blood`, `unicode/tables_stringprep.blood`
- **Public API (5):** `fn map`, `fn is_prohibited`, `fn check_prohibited`, `fn check_bidi`, `fn is_unassigned`
- **Port notes:** RFC 3454 stringprep helpers. Ported from stringprep 0.1.5 (`src/lib.rs`, `src/tables.rs`, `src/rfc3454.rs`), licence: MIT/Apache-2.0. The B.1, C.* and D.* character sets are the constants from `src/tables.rs`; the A.1 unassigned table is in `tables_stringprep.blood`. Limitation: NFKC normalization is NOT implemented (it lives in the excluded high-complexity unicode-normalization crate). `map` applies only the B.1 "commonly mapped to nothing" mapping; it does not replace non-ASCII space characters with U+0020 and performs no case folding or normalization. `check_bidi` implements RFC 3454 section 6 using `bidi.bidi_class`. `is_prohibited` checks the C.1.2-C.9 prohibited tables; C.5 (surrogate codes) is checked explicitly because `u32` (unlike Rust `char`) can hold surrogate values. RFC 3454 A.1 table for `stringprep.blood`. Ported from stringprep 0.1.5 `src/rfc3454.rs` (`A_1`: unassigned code points in Unicode 3.2; MIT/Apache-2.0). `A1_RANGES` is flat inclusive `[lo, hi]` pairs. The B.1, C.* and D.* character sets live in `stringprep.blood` as in the crate's `src/tables.rs`.

<details><summary>21 tests in unicode</summary>

- XID basics
- XID_Start matches unicode-xid upstream vectors
- XID_Continue matches unicode-xid upstream vectors
- XID distinguishes start from continue for marks and symbols
- General_Category groups
- Category convenience predicates
- Emoji property
- unicode_categories upstream vectors
- Bidi class lookups
- reorder_line keeps pure LTR unchanged
- reorder_line reorders RTL runs
- reorder_line handles embedding and isolate controls
- Line break classes
- Line break opportunities
- Word boundaries
- Word boundaries for emoji sequences
- Sentence boundaries
- stringprep B.1 mapping removes soft hyphen and other ignorables
- stringprep prohibited output checks
- stringprep bidirectional check
- stringprep A.1 unassigned code points

</details>

### `codecs`

- **Crates:** 10 · **Files:** 14 · **Lines:** 2,487 · **Tests:** 25 · **vs Rust:** 1.041x speed · 0.999x RSS

#### cobs v0.5.1 (MIT OR Apache-2.0, crates.io #923)

- **Blood modules:** `codecs/cobs.blood`
- **Public API (4):** `fn cobs_max_encoding_length`, `fn cobs_encode`, `fn cobs_decode`, `fn cobs_decode_with_sentinel`
- **Port notes:** Ported from cobs 0.5.1 (MIT OR Apache-2.0): src/enc.rs (EncoderState / CobsEncoder) and src/dec.rs (decode_in_place_report / decode). The crate's flat public names `encode` / `decode` are prefixed with `cobs_` because Blood has a single flat namespace per package and weezl also exports `encode` / `decode`.

#### weezl v0.2.1 (MIT OR Apache-2.0, crates.io #609)

- **Blood modules:** `codecs/weezl.blood`
- **Public API (2):** `fn lzw_encode`, `fn lzw_decode`
- **Port notes:** Ported from weezl 0.2.1 (MIT OR Apache-2.0): src/encode.rs (LsbBuffer / EncodeState / Tree) and src/decode.rs (LsbBuffer / Table / DecodeState). GIF-style LZW: LSB-first packing, clear code = 1 << min_code_size, end code = clear + 1, code widths grow from min_code_size + 1 up to 12 bits, and the dictionary resets at 4096 entries. The crate's flat names `encode` / `decode` are prefixed with `lzw_` because Blood has one flat namespace per package and cobs also exports `encode` / `decode`.

#### cesu8 v1.1.0 (Apache-2.0/MIT, crates.io #810)

- **Blood modules:** `codecs/cesu8.blood`
- **Public API (3):** `fn to_cesu8`, `fn from_cesu8`, `fn cesu8_needs_encoded`
- **Port notes:** Ported from cesu8 1.1.0 (MIT OR Apache-2.0, Copyright 2012-2014 The Rust Project Developers and Eric Kidd): src/lib.rs (to_cesu8_internal, from_cesu8_internal, decode_from_iter, dec_surrogate, dec_surrogates, enc_surrogate) and src/unicode.rs. The scalar scanning helpers also match simd_cesu8 1.2.1 (MIT OR Apache-2.0) src/implementation/fallback.rs (contains_utf8_4_byte_char_header) and src/internal.rs. simd_cesu8's SIMD/word-at-a-time paths are omitted; this file is the portable scalar path.

#### simd_cesu8 v1.2.1 (Apache-2.0 OR MIT, crates.io #976)

- **Blood modules:** `codecs/cesu8.blood`
- **Public API (3):** `fn to_cesu8`, `fn from_cesu8`, `fn cesu8_needs_encoded`
- **Port notes:** Ported from cesu8 1.1.0 (MIT OR Apache-2.0, Copyright 2012-2014 The Rust Project Developers and Eric Kidd): src/lib.rs (to_cesu8_internal, from_cesu8_internal, decode_from_iter, dec_surrogate, dec_surrogates, enc_surrogate) and src/unicode.rs. The scalar scanning helpers also match simd_cesu8 1.2.1 (MIT OR Apache-2.0) src/implementation/fallback.rs (contains_utf8_4_byte_char_header) and src/internal.rs. simd_cesu8's SIMD/word-at-a-time paths are omitted; this file is the portable scalar path.

#### half v2.7.1 (MIT OR Apache-2.0, crates.io #281)

- **Blood modules:** `codecs/half.blood`
- **Public API (16):** `struct Half`, `struct Bfloat16`, `fn Half.from_bits`, `fn Half.bits`, `fn Half.is_nan`, `fn Half.is_infinite`, `fn Half.is_sign_negative`, `fn Half.from_f32`, `fn Half.to_f32`, `fn Bfloat16.from_bits`, `fn Bfloat16.bits`, `fn Bfloat16.is_nan`, `fn Bfloat16.is_infinite`, `fn Bfloat16.is_sign_negative`, `fn Bfloat16.from_f32`, `fn Bfloat16.to_f32`
- **Port notes:** Ported from half 2.7.1 (MIT OR Apache-2.0): src/binary16.rs (f16::from_f32, to_f32, is_nan, is_infinite, is_sign_negative), src/binary16/arch.rs (f32_to_f16_fallback, f16_to_f32_fallback, nearest-even rounding), src/bfloat.rs (bf16 flags) and src/bfloat/convert.rs (f32_to_bf16, bf16_to_f32). Hardware f16c/fp16/SIMD intrinsics are omitted; the portable scalar fallback is used.

#### salsa20 v0.11.0 (MIT OR Apache-2.0, crates.io #917)

- **Blood modules:** `codecs/salsa20.blood`
- **Public API (3):** `fn salsa20_block`, `fn salsa20_xor`, `fn xsalsa20_xor`
- **Port notes:** Ported from salsa20 0.11.0 (MIT OR Apache-2.0): src/lib.rs (SalsaCore: state words, CONSTANTS, counter state[8..10]), src/backends/soft.rs (quarter_round, run_rounds) and src/xsalsa.rs (hsalsa, XSalsaCore). Salsa20/20 and XSalsa20 only; the RustCrypto SIMD/backend dispatch is omitted.

#### aes v0.9.4 (MIT OR Apache-2.0, crates.io #346)

- **Blood modules:** `codecs/aes.blood`
- **Public API (4):** `struct AesKey`, `fn AesKey.new`, `fn AesKey.encrypt_block`, `fn AesKey.decrypt_block`
- **Port notes:** Ported from aes 0.9.4 (MIT OR Apache-2.0): FIPS-197 key expansion and block cipher (src/backends/soft.rs / fixslice backend); this port uses the standard FIPS-197 S-box tables and scalar rounds instead of the fixsliced constant-time backend.

#### cbc v0.2.1 (MIT OR Apache-2.0, crates.io #716)

- **Blood modules:** `codecs/cbc.blood`
- **Public API (2):** `fn cbc_encrypt`, `fn cbc_decrypt`
- **Port notes:** Ported from cbc 0.2.1 (MIT OR Apache-2.0): src/encrypt.rs and src/decrypt.rs (CBC chaining: encrypt XORs each block with the previous ciphertext block then encrypts; decrypt decrypts then XORs with the previous ciphertext block).

#### ctr v0.10.1 (MIT OR Apache-2.0, crates.io #495)

- **Blood modules:** `codecs/ctr.blood`
- **Public API (1):** `fn ctr_xor`
- **Port notes:** Ported from ctr 0.10.1 (MIT OR Apache-2.0): src/ctr_core.rs (next_block/current_block) and src/flavors/ctr128.rs (Ctr128BE, big-endian full-block counter).

#### block-padding v0.4.2 (MIT OR Apache-2.0, crates.io #523)

- **Blood modules:** `codecs/block-padding.blood`
- **Public API (2):** `fn pkcs7_pad`, `fn pkcs7_unpad`
- **Port notes:** Ported from block-padding 0.4.2 (MIT OR Apache-2.0): src/lib.rs (`Pkcs7::raw_pad`, `Pkcs7::raw_unpad` in strict mode). PKCS#7 pads with `block_size - (len % block_size)` bytes, each equal to the pad length (always 1..=block_size bytes).

<details><summary>25 tests in codecs</summary>

- cobs upstream encode pairs
- cobs upstream decode and round-trip with zeros
- cobs 254-byte maximal run and sentinel decode
- cobs invalid frame fails
- lzw upstream exact bytes
- lzw decode exact upstream streams and round-trips
- lzw code-width growth and 4096-entry dictionary reset match weezl
- lzw invalid code fails
- cesu8 encodes BMP unchanged and supplementary chars as surrogate pairs
- cesu8 decodes upstream vectors and round-trips
- cesu8 malformed input fails
- half special values and flags
- half to_f32 exact values, subnormals and flags
- half nearest-even rounding ties
- bfloat16 conversion, truncation, rounding and flags
- salsa20 upstream 256-bit key vectors
- salsa20 upstream 256-byte long vector and counter increments
- salsa20 128-bit key vector and XSalsa20 vectors
- salsa20 invalid key and nonce lengths fail
- aes FIPS-197 AES-128/192/256 encrypt and decrypt vectors
- aes invalid key length fails
- cbc NIST SP 800-38A F.2.1 AES-CBC vector
- ctr NIST SP 800-38A F.5.1 AES-CTR vector and big-endian counter
- pkcs7 pad and unpad round-trips
- pkcs7 rejects bad padding and block sizes

</details>

### `formats`

- **Crates:** 7 · **Files:** 11 · **Lines:** 4,052 · **Tests:** 22 · **vs Rust:** 0.116x speed · 0.989x RSS

#### plist v1.11.0 (MIT, crates.io #924)

- **Blood modules:** `formats/plist.blood`
- **Public API (4):** `enum Value`, `fn parse_xml`, `fn to_xml`, `fn parse_binary`
- **Port notes:** Apple property list (`plist`) XML and binary-bplist00 reader/writer. Ported from plist 1.11.0 (MIT), Copyright (c) 2015 Edward Barnard. Supported XML elements: plist, dict, array, key, string, integer, real, true, false, data (RFC 4648 base64 via std.enc), date (kept as its raw ISO-8601 text). XML declarations, doctypes, comments, CDATA and entities are handled. Binary subset: bplist00 trailer/offset table, booleans, 1/2/4/8-byte integers, f32/f64 reals, data, ASCII/UTF-8 strings, arrays and dicts. Unsupported binary tag types (null/fill, 16-byte integers, dates, UTF-16 strings, UIDs) fail with `Error.UnsupportedObject`.

#### rust-ini v0.21.3 (MIT, crates.io #821)

- **Blood modules:** `formats/ini.blood`
- **Public API (6):** `struct Ini`, `fn Ini.parse`, `fn Ini.get`, `fn Ini.set`, `fn Ini.sections`, `fn Ini.to_str`
- **Port notes:** INI parser and writer. Ported from rust-ini 0.21.3 (MIT), Copyright (c) 2014 Y. T. CHUNG. Simplified single-pass subset: whole-line `;`/`#` comments, `[section]`, `key=value` / `key:value`, single/double quoted values (including multi-line quoted values), partial quoting, and basic backslash escapes. The general/default section is named `""`.

#### jsonptr v0.8.2 (MIT OR Apache-2.0, crates.io #936)

- **Blood modules:** `formats/jsonptr.blood`
- **Public API (4):** `fn parse`, `fn to_str`, `fn resolve_tokens`, `fn resolve`
- **Port notes:** JSON Pointer (RFC 6901) parsing, escaping and resolution over `std.json.Value`. Ported from jsonptr 0.8.2 (MIT/Apache-2.0), Copyright (c) 2022 Chance Dinkins. Also serves the RFC 6901 resolution example in jsonptr's documentation: `/foo/0`, `/`, `/a~1b`, `/c%d`, `/e^f`, `/g|h`, `/i\j`, `/k"l`, `/ `.

#### json-patch v6.0.0 (MIT/Apache-2.0, crates.io #822)

- **Blood modules:** `formats/json-patch.blood`
- **Public API (2):** `fn apply`, `fn merge_patch`
- **Port notes:** JSON Patch (RFC 6902) and JSON Merge Patch (RFC 7396) over `std.json.Value`. Ported from json-patch 6.0.0 (MIT/Apache-2.0), Copyright (c) 2017 Ivan Dubrov. All operations rebuild the document functionally so a failed patch leaves the caller's original document untouched.

#### fax v0.3.0 (MIT, crates.io #987)

- **Blood modules:** `formats/fax.blood`
- **Public API (2):** `fn decode_g4`, `fn encode_g4`
- **Port notes:** CCITT Group 4 (MMR) bilevel image decoder and encoder. Ported from fax 0.3.0 (MIT), Copyright (c) 2021 The pdf-rs contributers. Only Group 4 is ported; Group 3 (`decode_g3`) is omitted. Decoded output is one byte per pixel, row-major: `0` for black, `255` for white. The encoder reads the same representation (`0` = black, any other byte = white). Code tables come from fax's `src/maps.rs` (T.6 run-length and mode codes).

#### zopfli v0.8.4 (Apache-2.0, crates.io #674)

- **Blood modules:** `formats/zopfli.blood`
- **Public API (1):** `fn compress`
- **Port notes:** Zopfli-style DEFLATE/zlib compressor. Ported and simplified from zopfli 0.8.4 (Apache-2.0), Copyright (c) 2011 Google Inc. Implements: hash-chain LZ77 match finder, three optimal-parse passes (cost model from symbol statistics), length-limited Huffman code lengths with overflow repair, dynamic Huffman tree encoding with RLE code lengths, fixed Huffman and stored block selection, and a zlib (RFC 1950) wrapper with the `0x78 0x9c` header and big-endian Adler-32. Simplifications vs upstream: no block splitting, no longest-match cache / randomizing cost perturbation, no `OptimizeHuffmanForRle`, and a fixed hash-chain limit of 256 hits.

#### multer v3.1.0 (MIT, crates.io #817)

- **Blood modules:** `formats/multipart.blood`
- **Public API (2):** `struct Part`, `fn parse_multipart`
- **Port notes:** Synchronous in-memory `multipart/form-data` parser (RFC 7578 subset). Ported from multer 3.1.0 (MIT), Copyright (c) 2020 Rousan Ali. Supports preamble, `--boundary` delimiters with transport padding, part headers, `Content-Disposition` `name`/`filename`, `Content-Type`, body, closing `--boundary--` and epilogue. Content-Transfer-Encoding other than identity is ignored. Size and field constraints are not ported.

<details><summary>22 tests in formats</summary>

- ini parses sections, separators, quotes, comments and default section
- ini parses multiline quoted values and CRLF endings
- ini set and to_str preserve order and match rust-ini write_to
- jsonptr parses and encodes tokens with RFC 6901 escapes
- jsonptr rejects invalid pointers and escapes like jsonptr
- jsonptr resolves the RFC 6901 example document
- json_patch applies RFC 6902 examples
- json_patch reports missing paths, failed tests and malformed ops
- json_patch merge_patch matches the RFC 7396 / json-patch README example
- plist parses XML dict with every supported scalar and nested collections
- plist to_xml emits the Apple plist prologue, escaping and indent
- plist XML accepts CDATA and rejects malformed input
- plist parses a bplist00 binary fixture and rejects bad magic
- fax G4 encodes and decodes a known all-white vector
- fax G4 round-trips a 16x4 pattern
- zopfli compresses empty input into a valid zlib stream
- zopfli round-trips hello, repeated text and random-ish bytes
- zopfli selects dynamic Huffman and beats the baseline on varied text
- multipart parses a field and a file part from multer's integration test
- multipart supports preamble, transport padding, empty closing boundary and errors
- fax G4 round-trips mixed run lengths including makeup codes
- bench workload checksum matches the Rust reference

</details>

### `math`

- **Crates:** 4 · **Files:** 8 · **Lines:** 1,641 · **Tests:** 14 · **vs Rust:** 0.809x speed · 0.987x RSS

#### num-complex v0.4.6 (MIT OR Apache-2.0, crates.io #315)

- **Blood modules:** `math/complex.blood`
- **Public API (11):** `struct Complex`, `fn Complex.new`, `fn Complex.add`, `fn Complex.sub`, `fn Complex.mul`, `fn Complex.div`, `fn Complex.conj`, `fn Complex.norm_sqr`, `fn Complex.norm`, `fn Complex.arg`, `fn Complex.from_polar`
- **Port notes:** Complex numbers in Cartesian form. Ported from num-complex 0.4.6 (`src/lib.rs`), MIT OR Apache-2.0, Copyright the Rust Project Developers. Formulas match upstream: `mul` is `(ac - bd) + (ad + bc)i`, `div` is `((ac + bd) + (bc - ad)i) / (c*c + d*d)`.

#### smawk v0.3.3 (MIT, crates.io #913)

- **Blood modules:** `math/smawk.blood`
- **Public API (2):** `fn row_minima`, `fn column_minima`
- **Port notes:** SMAWK (Aggarwal, Klawe, Moran, Shor and Wilber, 1987) minima in totally monotone matrices. Ported from smawk 0.3.3 (`src/lib.rs`, `smawk_inner`), MIT, Copyright Martin Geisler. The Rust crate works over a generic `Matrix` trait and closures; this port is concrete over `Vec<Vec<i64>>` and selects row/column access with a `transposed` flag. The reduction, odd-column recursion and interpolation are unchanged (O(rows + cols) matrix probes). Empty matrices (0 rows or 0 columns) return an empty result instead of trapping.

#### sketches-ddsketch v0.4.2 (Apache-2.0, crates.io #941)

- **Blood modules:** `math/ddsketch.blood`
- **Public API (7):** `enum Error`, `struct DDSketch`, `fn DDSketch.new`, `fn DDSketch.add`, `fn DDSketch.count`, `fn DDSketch.quantile`, `fn DDSketch.merge`
- **Port notes:** A DDSketch quantile sketch with relative-error guarantees. Ported from sketches-ddsketch 0.4.2 (`src/config.rs`, `src/ddsketch.rs`), Apache-2.0, Copyright Mike Heffner. Uses the upstream logarithmic mapping `gamma = (1 + alpha) / (1 - alpha)`, `key = floor(ln(|v|) / ln(gamma))`, `value = gamma^key * 2*gamma/(1 + gamma)`. Differences from upstream: bins are a sorted `(key, count)` vector instead of the collapsing dense store (no `max_num_bins` limit), and there is no binary encoding. Negative values are handled symmetrically like upstream. `quantile` returns `std.f64.NAN` for an empty sketch or for `q` outside `[0, 1]` instead of the upstream `Result<Option<f64>>`.

#### rand_distr v0.6.0 (MIT OR Apache-2.0, crates.io #668)

- **Blood modules:** `math/distributions.blood`
- **Public API (6):** `fn uniform`, `fn normal`, `fn exponential`, `fn bernoulli`, `fn poisson`, `fn gamma`
- **Port notes:** Continuous and discrete distribution samplers over `std.rand.Rng`. Ported from rand_distr 0.6.0, MIT OR Apache-2.0, Copyright the Rand project developers: - `Normal::sample` (`src/normal.rs`): `mean + std_dev * zscore`, using `std.rand.Rng.normal` (the `std` Marsaglia polar standard normal). - `Exp::sample` (`src/exponential.rs`): exponential variate via `-ln(U) / lambda` (`Exp1`). - `Gamma::sample` (`src/gamma.rs`): Marsaglia and Tsang (2000) method, including the `shape < 1` boost `Gamma(shape + 1) * U^(1/shape)` and the `shape == 1` exponential path. - `Poisson::sample` (`src/poisson.rs`): Knuth's product method for `lambda < 12` (the upstream rejection method for larger `lambda` is not ported; Knuth is used for all accepted `lambda`). - `Uniform`: `low + (high - low) * U` via `std.rand.Rng.range_f64` (in `[low, high)`). - `Bernoulli`: `rng.unit() < p`. Invalid parameters do not fail or trap (the signatures have no `fails` row): they return a documented sentinel. `uniform` returns `NaN` unless `low < high` and both bounds are finite; `normal` returns `NaN` unless `std_dev >= 0` is finite; `exponential` returns `NaN` for `lambda < 0` or non-finite `lambda` (and `+infinity` for `lambda == 0`, matching upstream); `bernoulli` clamps outside `[0, 1]` (`p <= 0` or `NaN` is always `false`, `p >= 1` is always `true`); `poisson` returns `0` unless `lambda > 0` is finite; `gamma` returns `NaN` unless `shape > 0` and `scale > 0` are both finite.

<details><summary>14 tests in math</summary>

- num-complex arithmetic matches upstream vectors
- num-complex conjugate, norm, argument and polar conversion match upstream
- smawk README and doc examples match upstream minima
- smawk agrees with brute-force oracle on deterministic totally monotone matrices
- smawk handles empty matrices without trapping
- ddsketch upstream quartiles, negative quartiles and simple quantile
- ddsketch quantiles are monotonic and every rank is within relative error
- ddsketch merge sums counts and rejects mismatched configs
- ddsketch empty quantile and invalid relative accuracy
- rand_distr fixed-seed samples are deterministic
- rand_distr ranges and 1000-draw sample means
- rand_distr invalid parameters return documented sentinels
- ziggurat normal and exponential match moments over 10000 draws
- bench_workload checksum is deterministic and matches the Rust reference

</details>

## Verification

```text
$ blood --version
blood 0.0.25 (store vintage #e480e909)
$ blood check
ok: check
$ BLOOD_NO_VERDICT_CACHE=1 blood test
ok listed=0 picked=117 executed=117 passed=117 failed=0 skipped=0 refused=0
```

`blood bench` runs all 6 library benchmarks. `blood lint` exits 0 (advice-only findings in `formats`/`math`).

## Licensing

All 46 upstream crates use permissive licences: MIT, Apache-2.0, BSD-2-Clause (Inflector), BSL-1.0 (xxhash-rust), Zlib (foldhash), and Unicode-3.0 (Unicode data in unicode-ident and unicode-properties). **No GPL/copyleft crate is included.** `NOTICE.md` lists versions, licences, authors and repositories; `LICENSES/` contains the licence texts; every Blood source file names its upstream crate, version, licence and source files.

## Repository

`https://github.com/Kyza/blood-ports` — public, default branch `trunk`. GitHub Pages: `https://kyza.github.io/blood-ports/`. Topics: `blood`, `blood-lang`, `crates-io`, `ports`, `library`.

## Notes and limits

- APIs are intentionally small one-shot functions and plain structs, not full Rust API parity. Traits, iterator adapters, SIMD, hardware-specific paths, async/streaming and optional integrations were dropped.
- Remaining performance caveats: scalar/reference xxhash (SSE2 XXH3 not ported), portable ahash fallback (AES-NI not ported), and scalar AES/Salsa20 reference code that is correctness-tested but not constant-time or audited.
- Coverage simplifications: `unicode` stringprep omits NFKC, `unicode.reorder_line` omits UAX #9 N0 bracket-pair resolution, and `formats.fax` covers Group 4 only.

---
Generated 2026-12-26 from the merged `blood-ports` workspace and the crates.io top-1,000 candidate evidence. Report is self-contained.
