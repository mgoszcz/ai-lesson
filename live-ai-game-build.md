# Pokaz na zywo: tworzymy gre z AI

## Cel pokazu

Dzieci maja zobaczyc, ze:

- pomysl mozna opisac prostymi slowami,
- AI potrafi zamienic opis w dzialajacy kod,
- czlowiek nadal sprawdza, czy gra dziala dobrze,
- tester pomaga znalezc problemy i poprawic gre.

## Najbezpieczniejszy format

Uzywamy jednej strony HTML:

- bez instalowania bibliotek,
- bez logowania do dodatkowych narzedzi,
- bez obrazkow z internetu,
- wszystko w jednym pliku,
- gra dziala po otwarciu pliku w przegladarce.

## Przebieg

### 1. Zbieramy wymagania od dzieci

Powiedz:

> Zanim AI zrobi gre, musimy mu powiedziec, jaka gra ma byc. To tak, jak w prawdziwej pracy: najpierw ustalamy plan.

Pytania:

- Jaka jest zagadka?
- Ile tropow ma miec gra?
- Czy zadania maja byc z dodawania, odejmowania, czy oba?
- Co ma sie stac po dobrej odpowiedzi?
- Co ma sie stac po zlej odpowiedzi?

### 2. Wklejamy prompt

Uzyj promptu `Prompt: gra HTML na zywo` z `ai-prompts.md`.

Najwazniejsze elementy promptu:

- "jedna strona HTML",
- "CSS i JavaScript w tym samym pliku",
- "bez zewnetrznych bibliotek",
- "duze przyciski",
- "dziala po zapisaniu jako live-game.html".

### 3. Uruchamiamy gre

1. Kopiujesz kod z AI.
2. Wklejasz do pliku `live-game.html`.
3. Otwierasz plik w przegladarce.
4. Powiekszasz widok na 125-150%, jesli sala jest duza.

### 4. Testujemy jak testerzy

Lista testow dla dzieci:

- Czy widac tytul gry?
- Czy pierwszy trop jest dostepny?
- Czy dobra odpowiedz odblokowuje kolejny trop?
- Czy zla odpowiedz nie konczy gry?
- Czy final pojawia sie dopiero na koncu?
- Czy tekst jest wystarczajaco duzy?

### 5. Jesli cos nie dziala

Powiedz:

> To jest swietny moment, bo programy czesto nie dzialaja idealnie za pierwszym razem. Teraz bedziemy testerami.

Uzyj promptu naprawczego z `ai-prompts.md`.

## Plan B

Jesli AI nie odda kodu szybko albo kod nie dziala:

1. Otworz `live-game-backup.html`.
2. Powiedz: "AI jeszcze mysli, a ja mam wersje awaryjna, tak jak prawdziwy zespol ma plan B".
3. Nadal pokaz testowanie i pytania do dzieci.

Nie tlumacz dzieciom bledu technicznego dluzej niz kilkanascie sekund.
