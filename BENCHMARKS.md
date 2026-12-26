# Benchmarks

Each library has a `bench.blood` with a deterministic workload covering every ported crate and a `bench_all` function for `blood bench`. The Rust reference harnesses and raw JSON results live in the benchmark workspace used for the port report; the table below records the final numbers (15 runs each, release builds, integer overflow checks enabled, identical workload and matching checksums).

| Library | Iters | Blood before ms | Blood after ms | Rust ms | Blood/Rust wall | Blood/Rust p95 | RSS Blood/Rust KiB | RSS ratio | Checksum |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| hashers | 5000 | 1099.42 | 472.52 | 446.24 | 1.059x | 1.058x | 19120 / 18960 | 1.008x | 302533304675408304 |
| text | 10000 | 683.38 | 604.90 | 717.87 | 0.843x | 0.873x | 19024 / 19024 | 1.000x | 1457166560737650725 |
| unicode | 20000 | 760.18 | 473.31 | 752.67 | 0.629x | 0.636x | 18992 / 19024 | 0.998x | 14253378472646856645 |
| codecs | 20000 | 461.86 | 226.30 | 222.00 | 1.019x | 1.020x | 19036 / 18940 | 1.005x | 3219912529457365413 |
| formats | 180 | 764.02 | 222.42 | 1900.45 | 0.117x | 0.127x | 18788 / 18976 | 0.990x | 961001650321095717 |
| math | 10000 | 1288.83 | 750.59 | 814.16 | 0.922x | 0.926x | 19024 / 19024 | 1.000x | 2793557640276106334 |

All Blood/Rust wall and RSS ratios are within 1.10x (the stated target), and all Blood/Rust checksums match.

## Verification commands

```sh
cd /home/kyza/Projects/blood-ports
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
blood bench --samples 5 --warmup-ms 30 --min-ms 30
blood lint
```

Raw benchmark runners, Rust references and JSON results are under `/home/kyza/Documents/blood-ports-bench/`.

## Notes

- `hashers`: scalar/reference xxhash path (no SIMD); portable ahash fallback.
- `text`, `unicode`, `formats`, `math`: allocation and lookup optimizations listed in the report.
- `codecs`: scalar T-table AES (not constant-time); no hardware AES-NI intrinsic is exposed to application packages.
- `formats` / `math`: `blood lint` reports advice-only findings; exit status is 0.
