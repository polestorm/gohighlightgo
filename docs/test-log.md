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

Earlier fuzzing (local runs per stage, and the 24 h campaign queued on the Synology NAS on 2026-11-26) is recorded
in Polish in [testing.md](testing.md); this log starts with the first campaign on a build station.

## Fuzzing

| Fuzzer | Commit | Station | From – to | Wall | Processes | Core-hours | Execs | New inputs | Result |
|---|---|---|---|--:|--:|--:|--:|--:|---|
| `FuzzHTML` | `eb1d318` | M6 (Apple M6, darwin/arm64, Go 1.26.6) | 2026-12-03 21:21 – 2026-12-04 05:21 | 8 h | 3 | 24 h core (8 h × 3) | 75 635 075 | 2 786 | ok |
| `FuzzDefinition` | `eb1d318` | M6 (as above) | 2026-12-03 21:21 – 21:23 | 111 s | 3 | 0.09 h | 8 913 509 | — | **failure**: panic `word COALESCE in two classes` in `foldWords` for `extends Cql` / `keyword COALESCE`; input `highlight/testdata/fuzz/FuzzDefinition/74045868ce9cfc93`; fixed (ADR 0011), see below |
| `FuzzDefinition` | fix (uncommitted tree on top of `eb1d318`) | owner's MacBook (darwin/arm64, Go 1.26.6) | 2026-12-04 14:46 – 14:48 | 90 s | 2 | 0.05 h | 1 743 811 | 55 | ok (check of the fix, local rule: ≤ 2 min, `-parallel 2`) |

After the fix the fuzzing count starts again: `FuzzDefinition` and `FuzzHTML` need a full campaign on the fixed
commit (`FuzzHTML` too, because the fix changes library code).
