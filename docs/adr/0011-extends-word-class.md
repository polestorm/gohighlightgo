# 0011 Słowo definicji pochodnej zastępuje słowo bazy z innej klasy

Status: przyjęta · 2026-12-04 (rozstrzygnięcie Claude'a na prośbę właściciela, do potwierdzenia)

## Kontekst

Kampania fuzzingu na M6 (commit `eb1d318`, 2026-12-03 od 21:21) po 110 s znalazła panikę w `FuzzDefinition`:

```
extends Cql
name 0
keyword COALESCE
```

`cql` to alias Cyphera, który ma `fold-case` i `coalesce` na liście `builtin`. Sprawdzenie „słowo w dwóch klasach”
z commitu `8b29301` (`DEF-002`) obejmowało tylko słowa z samej definicji, a `foldWords` dostawał mapę bazy
z dopisanym `COALESCE` i panikował. To samo dałoby `fold-case` dopisane w definicji pochodnej do bazy bez
`fold-case`, w której np. `Set` i `set` są w różnych klasach. Od `8b29301` `Register` z taką definicją kończył program paniką; to commity
po v0.1.2, nie wydane. W v0.1.0–v0.1.2 `foldWords` nie panikował, tylko wybierał klasę takiego słowa według
kolejności mapy, czyli niepowtarzalnie (ten sam błąd co Cassandra w `docs/testing.md`, ale dla `extends`).

Dwie możliwości: błąd definicji albo zastąpienie klasy słowa z bazy.

## Decyzja

1. **Słowo z list `keyword`, `type`, `builtin` definicji pochodnej zastępuje słowo bazy** o tym samym kluczu
   (przy `fold-case` bez względu na wielkość liter), także gdy baza miała je w innej klasie. Po to jest `extends`:
   dialekt zmienia język bazowy, a wiersz definicji pochodnej jest widoczny dla czytelnika, więc wynik nie zależy
   od kolejności, której nie widać. Tak samo działają już inne dyrektywy po `extends` (np. `operators` zastępuje
   operatory bazy).
2. **Wewnątrz jednej definicji słowo w dwóch klasach dalej jest błędem** (`DEF-002`, bez zmian).
3. **Dwa słowa bazy, które dopiero `fold-case` z definicji pochodnej zrównuje w różnych klasach, to błąd**
   `*DefinitionError` z wierszem `fold-case`; definicja rozstrzyga go, wymieniając słowo na jednej ze swoich list.
   Nie wybieramy klasy za autora, bo żadna z dwóch nie wynika z jego wierszy.
4. Przy okazji `extends` musi być naprawdę pierwszą dyrektywą, jak mówi `docs/definitions.md`; dotąd przechodziło
   np. `fold-case` przed `extends`, które kopia bazy po cichu kasowała.
5. `DefinitionError` nie ma dziś stałego kodu (tylko wiersz i opis po angielsku); dodanie pola z kodem to zmiana
   publicznego API i osobna decyzja (`open-questions.md`, pytanie 9).

## Skutki

+ `Register` nie panikuje dla żadnej definicji z `extends`; dialekt może przenieść słowo do innej klasy;
+ `foldWords` panikuje już tylko przy błędzie w tabeli pisanej w Go (tam to błąd programisty, łapany przy starcie testów);
− słowa nie da się usunąć z bazy, tylko przenieść do innej klasy (jak dotąd).
