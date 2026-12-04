# Pytania otwarte

Pytania 2, 4, 5 i 7 rozstrzygnął ADR 0002, pytanie 1 ADR 0003 i 0004 (2026-11-25): Pascal/Delphi w etapie 2,
XML ogólny, bez wiedzy o JPK. Pytanie 8 (wielkość liter w `gomdgo`) rozstrzyga ADR 0018 w `gomdgo`: `Config.CodeBlocks`
porównuje język bez rozróżniania wielkości liter. Pytanie 3 (motywy) rozstrzyga ADR 0006: jasny (domyślny),
ciemny i `auto`.

6. **Wyjście inne niż HTML**: czy `gopdfgo` potrzebuje listy tokenów zamiast HTML?

9. **Stały kod w `DefinitionError`** (2026-12-04, z ADR 0011): reguła rodziny wymaga komunikatów po angielsku
   ze stałym kodem; `DefinitionError` ma dziś tylko `Line` i `Msg`. Dodać pole `Code` (np. `unknown-directive`,
   `word-in-two-classes`) w następnym wydaniu?
