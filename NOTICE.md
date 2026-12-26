# NOTICE

These packages are independent Blood reimplementations of the Rust crates listed below.
Each Blood module header names the exact upstream source files used. No upstream Rust source is
compiled into this workspace. The original copyright and licence terms belong to the upstream
authors; the licence texts are reproduced in `LICENSES/`.

All listed crates use permissive licences (MIT, Apache-2.0, BSD-2-Clause, BSL-1.0, Zlib and
Unicode-3.0). No copyleft/GPL crate is included.

## `hashers`

| Crate | Version | Licence | Licence text(s) | Authors | Source repository |
|---|---|---|---|---|---|
| `seahash` | 4.1.0 | MIT | MIT.txt | ticki <ticki@users.noreply.github.com>; Tom Almeida <tom@tommoa.me> | https://gitlab.redox-os.org/redox-os/seahash |
| `twox-hash` | 2.1.5 | MIT | MIT.txt | Jake Goulding <jake.goulding@gmail.com> | https://github.com/shepmaster/twox-hash |
| `xxhash-rust` | 0.8.21 | BSL-1.0 | BSL-1.0.txt | Douman <douman@gmx.se> | https://github.com/DoumanAsh/xxhash-rust |
| `foldhash` | 0.2.0 | Zlib | Zlib.txt | Orson Peters <orsonpeters@gmail.com> | https://github.com/orlp/foldhash |
| `ahash` | 0.8.17 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | Tom Kaitchuck <Tom.Kaitchuck@gmail.com> | https://github.com/tkaitchuck/ahash |
| `fxhash` | 0.2.1 | Apache-2.0/MIT | MIT.txt and/or Apache-2.0.txt | cbreeden <github@u.breeden.cc> | https://github.com/cbreeden/fxhash |
| `rustc-hash` | 2.1.5 | Apache-2.0 OR MIT | MIT.txt and/or Apache-2.0.txt | The Rust Project Developers | https://github.com/rust-lang/rustc-hash |

## `text`

| Crate | Version | Licence | Licence text(s) | Authors | Source repository |
|---|---|---|---|---|---|
| `heck` | 0.5.0 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | upstream maintainers | https://github.com/withoutboats/heck |
| `convert_case` | 0.12.0 | MIT | MIT.txt | rutrum <dave@rutrum.net> | https://github.com/rutrum/convert-case |
| `Inflector` | 0.11.4 | BSD-2-Clause | BSD-2-Clause.txt | Josh Teeter<joshteeter@gmail.com> | https://github.com/whatisinternet/inflector |
| `strsim` | 0.11.1 | MIT | MIT.txt | Danny Guo <danny@dannyguo.com>; maxbachmann <oss@maxbachmann.de> | https://github.com/rapidfuzz/strsim-rs |
| `shlex` | 2.0.1 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | comex <comexk@gmail.com>; Fenhl <fenhl@fenhl.net>; Adrian Taylor <adetaylor@chromium.org>; Alex Touchet <alextouchet@outlook.com>; Daniel Parks <dp+git@oxidized.org>; Garrett Berg <googberg@gmail.com> | https://github.com/comex/rust-shlex |
| `mime` | 0.3.18 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | Sean McArthur <sean@seanmonstar.com> | https://github.com/hyperium/mime |
| `email_address` | 0.3.1 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | upstream maintainers | https://github.com/johnstonskj/rust-email_address.git |
| `textwrap` | 0.16.4 | MIT | MIT.txt | upstream maintainers | https://github.com/mgeisler/textwrap |
| `unindent` | 0.2.5 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | David Tolnay <dtolnay@gmail.com> | https://github.com/dtolnay/indoc |
| `comfy-table` | 8.0.1 | MIT | MIT.txt | Arne Beer <contact@arne.beer> | https://github.com/nukesor/comfy-table |

## `unicode`

| Crate | Version | Licence | Licence text(s) | Authors | Source repository |
|---|---|---|---|---|---|
| `unicode-ident` | 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 | MIT.txt or Apache-2.0.txt + Unicode-3.0.txt | David Tolnay <dtolnay@gmail.com> | https://github.com/dtolnay/unicode-ident |
| `unicode-xid` | 0.2.6 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | erick.tryzelaar <erick.tryzelaar@gmail.com>; kwantam <kwantam@gmail.com>; Manish Goregaokar <manishsmail@gmail.com> | https://github.com/unicode-rs/unicode-xid |
| `unicode-properties` | 0.1.5 | (MIT OR Apache-2.0) AND Unicode-3.0 | MIT.txt or Apache-2.0.txt + Unicode-3.0.txt | Charles Lew <crlf0710@gmail.com>; Manish Goregaokar <manishsmail@gmail.com> | https://github.com/unicode-rs/unicode-properties |
| `unicode_categories` | 0.1.1 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | Sean Gillespie <sean@swgillespie.me> | https://github.com/swgillespie/unicode-categories |
| `unicode-bidi` | 0.3.18 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | The Servo Project Developers | https://github.com/servo/unicode-bidi |
| `unicode-linebreak` | 0.1.5 | Apache-2.0 | Apache-2.0.txt | Axel Forsman <axelsfor@gmail.com> | https://github.com/axelf4/unicode-linebreak |
| `unicode-segmentation` | 1.14.0 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | kwantam <kwantam@gmail.com>; Manish Goregaokar <manishsmail@gmail.com> | https://github.com/unicode-rs/unicode-segmentation |
| `stringprep` | 0.1.5 | MIT/Apache-2.0 | MIT.txt and/or Apache-2.0.txt | Steven Fackler <sfackler@gmail.com> | https://github.com/sfackler/rust-stringprep |

## `codecs`

| Crate | Version | Licence | Licence text(s) | Authors | Source repository |
|---|---|---|---|---|---|
| `cobs` | 0.5.1 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | Allen Welkie <>; James Munns <james@onevariable.com>; Robin Mueller <robin.mueller.m@gmail.com> | https://github.com/jamesmunns/cobs.rs |
| `weezl` | 0.2.1 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | The image-rs Developers | https://github.com/image-rs/weezl |
| `cesu8` | 1.1.0 | Apache-2.0/MIT | MIT.txt and/or Apache-2.0.txt | Eric Kidd <git@randomhacks.net> | https://github.com/emk/cesu8-rs |
| `simd_cesu8` | 1.2.1 | Apache-2.0 OR MIT | MIT.txt and/or Apache-2.0.txt | Sean C. Roach <me@seancroach.dev> | https://github.com/seancroach/simd_cesu8 |
| `half` | 2.7.1 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | Kathryn Long <squeeself@gmail.com> | https://github.com/VoidStarKat/half-rs |
| `salsa20` | 0.11.0 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | RustCrypto Developers | https://github.com/RustCrypto/stream-ciphers |
| `aes` | 0.9.4 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | RustCrypto Developers | https://github.com/RustCrypto/block-ciphers |
| `cbc` | 0.2.1 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | RustCrypto Developers | https://github.com/RustCrypto/block-modes |
| `ctr` | 0.10.1 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | RustCrypto Developers | https://github.com/RustCrypto/block-modes |
| `block-padding` | 0.4.2 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | RustCrypto Developers | https://github.com/RustCrypto/utils |

## `formats`

| Crate | Version | Licence | Licence text(s) | Authors | Source repository |
|---|---|---|---|---|---|
| `plist` | 1.11.0 | MIT | MIT.txt | Ed Barnard <me@eab.ie> | https://github.com/ebarnard/rust-plist/ |
| `rust-ini` | 0.21.3 | MIT | MIT.txt | Y. T. Chung <zonyitoo@gmail.com> | https://github.com/zonyitoo/rust-ini |
| `jsonptr` | 0.8.2 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | chance dinkins; André Sá de Mello <codasm@pm.me>; Oliver Wangler <oliver@wngr.de> | https://github.com/chanced/jsonptr |
| `json-patch` | 6.0.0 | MIT/Apache-2.0 | MIT.txt and/or Apache-2.0.txt | Ivan Dubrov <dubrov.ivan@gmail.com> | https://github.com/idubrov/json-patch |
| `fax` | 0.3.0 | MIT | MIT.txt | Sebastian K <s3bk@protonmail.com> | https://github.com/pdf-rs/fax |
| `zopfli` | 0.8.4 | Apache-2.0 | Apache-2.0.txt | upstream maintainers | https://github.com/zopfli-rs/zopfli |
| `multer` | 3.1.0 | MIT | MIT.txt | Rousan Ali <hello@rousan.io> | https://github.com/rwf2/multer |

## `math`

| Crate | Version | Licence | Licence text(s) | Authors | Source repository |
|---|---|---|---|---|---|
| `num-complex` | 0.4.6 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | The Rust Project Developers | https://github.com/rust-num/num-complex |
| `smawk` | 0.3.3 | MIT | MIT.txt | Martin Geisler <martin@geisler.net> | https://github.com/mgeisler/smawk |
| `sketches-ddsketch` | 0.4.2 | Apache-2.0 | Apache-2.0.txt | Mike Heffner <mikeh@fesnel.com> | https://github.com/mheffner/rust-sketches-ddsketch |
| `rand_distr` | 0.6.0 | MIT OR Apache-2.0 | MIT.txt and/or Apache-2.0.txt | The Rand Project Developers | https://github.com/rust-random/rand_distr |

Total: 46 source crates.
