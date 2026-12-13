# Test log

Releases, fuzzing campaigns and corpus runs, newest last. Entries are appended, never corrected. Core-hours are the
sum over processes of their wall-clock time (owner's decision of 2026-12-01); on the Synology NAS time is counted
wall-clock only.

## Releases

| Version | Date | Commit | Fuzzing before release |
|---|---|---|---|
| v0.1.0 | 2026-11-25 | `bc1f263` | local runs of up to a few minutes only ([ADR 0007](adr/0007-first-release.md)) |
| v0.1.1 | 2026-11-26 | `b3e7860` | as v0.1.0; no library change |
| v0.1.2 | 2026-11-26 | `e4940c8` | as v0.1.0; no library change |
| v0.2.0 | 2026-12-13 | tag `v0.2.0` | 24 h core each for `FuzzHTML` and `FuzzDefinition` on `2f5d777`, no failure; same library code |

Earlier fuzzing (local runs per stage, and the 24 h campaign queued on the Synology NAS on 2026-11-26) is recorded
in Polish in [testing.md](testing.md); this log starts with the first campaign on a build station.

## Fuzzing

| Fuzzer | Commit | Station | From – to | Wall | Processes | Core-hours | Execs | New inputs | Result |
|---|---|---|---|--:|--:|--:|--:|--:|---|
| `FuzzHTML` | `eb1d318` | M6 (Apple M6, darwin/arm64, Go 1.26.6) | 2026-12-03 21:21 – 2026-12-04 05:21 | 8 h | 3 | 24 h core (8 h × 3) | 75 635 075 | 2 786 | ok |
| `FuzzDefinition` | `eb1d318` | M6 (as above) | 2026-12-03 21:21 – 21:23 | 111 s | 3 | 0.09 h | 8 913 509 | — | **failure**: panic `word COALESCE in two classes` in `foldWords` for `extends Cql` / `keyword COALESCE`; input `highlight/testdata/fuzz/FuzzDefinition/74045868ce9cfc93`; fixed (ADR 0011), see below |
| `FuzzDefinition` | fix (uncommitted tree on top of `eb1d318`) | owner's MacBook (darwin/arm64, Go 1.26.6) | 2026-12-04 14:46 – 14:48 | 90 s | 2 | 0.05 h | 1 743 811 | 55 | ok (check of the fix, local rule: ≤ 2 min, `-parallel 2`) |
| `FuzzHTML` | `2f5d777` | M5 Pro (Apple M5 Pro, darwin/arm64, Go 1.26.6) | 2026-12-04 14:48 – 18:48 | 4 h | 6 | 24 h core (4 h × 6) | 64 192 276 | 2 666 | ok |
| `FuzzDefinition` | `2f5d777` | M5 Pro (as above) | 2026-12-04 14:48 – 18:48 | 4 h | 6 | 24 h core (4 h × 6) | 3 316 930 406 | 3 753 | ok |

After the fix the fuzzing count starts again: `FuzzDefinition` and `FuzzHTML` need a full campaign on the fixed
commit (`FuzzHTML` too, because the fix changes library code).

2026-12-13: the campaign on the fixed commit `2f5d777` (the last two rows) ended on 2026-12-04 without a failure and is
recorded only now. No library code has changed since that commit, so the condition of ADR 0007 for the next release
(24 h of fuzzing per fuzzer) is met.

Also recorded late, the Synology campaign on `8b29301` (DS224+, linux/amd64, 3 processes, **without coverage
guidance**): `FuzzHTML` 2026-11-26 13:04 – 2026-11-27 09:04, 20 h wall-clock, ok; `FuzzDefinition` 2026-11-27 09:04,
**failure** after 6 s, panic `word RETURN in two classes` for `extends ABl` / `name 0` / `type RETURN`. It is the same
defect as the one found on M6; the input passes on `2f5d777`.
