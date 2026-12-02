# 0010 Najniższa wersja Go: 1.26

Status: przyjęta · 2026-12-02 (decyzja właściciela z 2026-11-27 dla całej rodziny go*go)

## Kontekst

Moduł główny wymagał Go 1.22 (ustalone przy szkielecie w `.claude/CLAUDE.md`, bez osobnego ADR), a moduł
porównawczy `tools/compare` Go 1.25 (wymóg chroma). CI testował na `["1.22", "stable"]` z akcjami na Node.js 20.
Właściciel ustalił dla całej rodziny jedną najniższą wersję: Go 1.26.

## Decyzja

1. Każdy `go.mod` w repozytorium (moduł główny i `tools/compare`) ma `go 1.26`; starszych wersji nie wspieramy.
2. CI testuje na `["1.26", "stable"]` i używa `actions/checkout@v7` oraz `actions/setup-go@v7` (Node.js 24).
   Moduł porównawczy jest teraz testowany w każdej komórce macierzy, bo 1.26 spełnia wymóg chroma.
3. Wydane wersje v0.1.0–v0.1.2 wymagają Go 1.22 i zostają, jakie są, dla starszego Go; tagów nie przesuwamy.
   Pierwsze wydanie wymagające Go 1.26 to następne wydanie.
4. Zmiana `go.mod` nie dotyka kodu biblioteki, więc nie zeruje licznika fuzzingu na kandydacie do wydania.

## Skutki

+ jedna wersja Go w całej rodzinie i w CI; nowsze możliwości języka i biblioteki standardowej są dostępne;
− użytkownicy na Go starszym niż 1.26 zostają przy v0.1.2.
