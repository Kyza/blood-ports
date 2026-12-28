# Benchmarks

Each library has a `bench.blood` with a deterministic workload covering every ported crate and a `bench_all` function for `blood bench`. The Rust reference harnesses and raw JSON results live in the benchmark workspace used for the port report; the table below records the final numbers with **Blood 0.0.25** (15 runs each, release builds, integer overflow checks enabled, identical workload and matching checksums). The “before” column is the pre-optimization build. Benchmarked on an **Intel(R) Core(TM) Ultra 9 290HX Plus** (x86_64, 24 logical CPUs).

| Library | Iters | Blood before ms | Blood after ms | Rust ms | Blood/Rust wall | Blood/Rust p95 | RSS Blood/Rust KiB | RSS ratio | Checksum |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| hashers | 5000 | 1099.42 | 480.54 | 446.24 | 1.077x | 1.080x | 18708 / 18960 | 0.987x | 302533304675408304 |
| text | 10000 | 683.38 | 589.83 | 717.87 | 0.822x | 0.822x | 18772 / 19024 | 0.987x | 1457166560737650725 |
| unicode | 20000 | 760.18 | 480.27 | 752.67 | 0.638x | 0.660x | 18708 / 19024 | 0.983x | 14253378472646856645 |
| codecs | 20000 | 461.86 | 231.00 | 222.00 | 1.041x | 1.036x | 18920 / 18940 | 0.999x | 3219912529457365413 |
| formats | 180 | 764.02 | 220.26 | 1900.45 | 0.116x | 0.115x | 18772 / 18976 | 0.989x | 961001650321095717 |
| math | 10000 | 1288.83 | 658.75 | 814.16 | 0.809x | 0.821x | 18772 / 19024 | 0.987x | 2793557640276106334 |

All Blood/Rust wall and RSS ratios are within 1.10x (the stated target), and all Blood/Rust checksums match.

## Verification commands

```sh
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
blood bench --samples 5 --warmup-ms 30 --min-ms 30
blood lint
```

Run them from the repository root. Raw benchmark runners, Rust references and JSON results were kept in the benchmark harness workspace.

## Notes

- `hashers`: scalar/reference xxhash path (no SIMD); portable ahash fallback.
- `text`, `unicode`, `formats`, `math`: allocation and lookup optimizations listed in the report.
- `codecs`: scalar T-table AES (not constant-time); no hardware AES-NI intrinsic is exposed to application packages.
- `formats` / `math`: `blood lint` reports advice-only findings; exit status is 0.
