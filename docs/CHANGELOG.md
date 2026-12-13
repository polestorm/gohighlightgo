# Changelog

All notable changes to `gohighlightgo`. Versions follow [Semantic Versioning](https://semver.org/); tags from
v0.2.0 on are signed.

## v0.2.0 — 2026-12-13

The first release with library changes after the 24 h fuzzing condition of ADR 0007: 24 core-hours each for
`FuzzHTML` and `FuzzDefinition` without a failure ([test-log.md](test-log.md)). A program grows by 553 kB instead of
536 kB; the speed is the same.

### Fixed

- `Register` panicked (`highlight: word … in two classes`) when a definition with `extends` listed a word that the
  base language has in another class and the base or the definition uses `fold-case`, for example
  `extends cql` with `keyword COALESCE`. Found by `FuzzDefinition` on 2026-12-03 (see
  [test-log.md](test-log.md)); the input is kept in `highlight/testdata/fuzz/FuzzDefinition/` as a regression test.
  The panic came with the unreleased check for words in two classes; v0.1.0–v0.1.2 instead gave such a word a class
  that depended on map iteration order.

### Changed

- A word listed in a definition with `extends` now replaces the same word of the base language (with `fold-case`,
  in any letter case), even in another class ([ADR 0011](adr/0011-extends-word-class.md)). Two words of the base
  that only `fold-case` in the derived definition puts in two classes are a `*DefinitionError`.
- A word in two of `keyword`, `type` and `builtin` in one definition (with `fold-case`, in any letter case) is a
  `*DefinitionError`; in v0.1.x its class depended on map iteration order (affected the built-in Cassandra CQL and
  UnrealScript definitions).
- `extends` must be the first directive, as documented; a directive before it is a `*DefinitionError`.
- Every module requires Go 1.26 ([ADR 0010](adr/0010-minimum-go-1.26.md)).

## v0.1.2 — 2026-11-26

- English doc comments for pkg.go.dev; no change in behaviour.

## v0.1.1 — 2026-11-26

- README layout and a reproducible comparison: frozen inputs, `rivalbench`, stored results; no change in the library.

## v0.1.0 — 2026-11-25

- First release: `HTML`, `Languages`, `Register`, 298 languages, themes, the `gohighlightgo` command.
