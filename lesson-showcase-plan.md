# Lekcja pokazowa: Mali detektywi, AI i praca testera

## Glowny pomysl

Pokazujemy dzieciom zawod rodzica przez wspolna przygode: klasa zostaje zespolem detektywow, ktorzy z pomoca AI tworza i testuja mini-gre matematyczna. Najwazniejszy moment lekcji to pokazanie, ze z dobrze opisanego pomyslu AI moze przygotowac dzialajaca, bardzo prosta gre w przegladarce.

Nie udajemy, ze AI jest magia. Pokazujemy caly sens pracy: czlowiek wymysla, opisuje, sprawdza, poprawia i decyduje.

## Co dzieci maja zapamietac

- Programy i gry nie powstaja od razu idealne.
- Tester pomaga znalezc bledy, zanim zobacza je inni.
- Tester automatyzujacy uczy komputer powtarzac wazne sprawdzenia.
- AI moze pomoc, ale czlowiek nadal decyduje.
- Z AI trzeba korzystac ostroznie: nie podajemy prywatnych danych i sprawdzamy odpowiedzi.
- Matematyka moze byc kluczem do rozwiazania zagadki.

## Ton lekcji

Cieply, detektywistyczny, prosty. Bez technicznego zargonu. Zamiast "testy regresji" mowimy: "sprawdzamy jeszcze raz, czy po poprawkach gra nadal dziala".

## Plan 45 minut

### 0-4 min: Wejscie w historie

Powiedz:

> Dzisiaj bedziemy detektywami od zagadek i detektywami od bledow. To wlasnie jest bardzo blisko mojej pracy.

Aktywnosc:

- dzieci zgaduja, co robi detektyw,
- krotko laczysz to z praca testera: "Ja szukam tropow w programach".

### 4-9 min: Kim jest tester?

Pokaz prosty obraz:

Pomysl -> budowanie -> sprawdzanie -> poprawianie -> gotowe.

Powiedz:

> Kiedy ktos robi gre albo aplikacje, tester sprawdza, czy wszystko dziala tak, jak powinno.

Pytanie do klasy:

> Co trzeba sprawdzic w grze, zanim zagra w nia cala klasa?

Zbierasz 3-5 odpowiedzi: przycisk, dobra odpowiedz, zla odpowiedz, kolejny poziom, koniec gry.

### 9-14 min: Tester automatyzujacy

Powiedz:

> Czasem sam klikam i sprawdzam. A czasem ucze komputer, zeby sam powtorzyl takie sprawdzanie bardzo szybko.

Mini-gest:

- raz klikamy recznie,
- potem mowimy: "A gdyby komputer mogl zrobic to 100 razy sam?".

### 14-20 min: AI jako pomocnik i prompt

Wyjasnienie:

> AI to komputerowy pomocnik. Potrafi podpowiadac pomysly i tworzyc obrazki z opisu, ale czasem sie myli. Dlatego tester i tworca musza sprawdzac.

Pokaz dzieciom, ze prompt to instrukcja. Zbierz na glos skladniki:

- dla kogo jest gra,
- jaka jest zagadka,
- ile ma byc punktow,
- jakie maja byc zadania matematyczne,
- gdzie gra ma dzialac.

### 20-30 min: Tworzymy gre z AI na zywo

Wklej do AI gotowy prompt z sekcji `Prompt: gra HTML na zywo` w `ai-prompts.md`.

Powiedz:

> Teraz zobaczymy, czy komputerowy pomocnik potrafi zamienic nasz pomysl w mala gre.

Zasada czasu:

- jesli AI generuje kod do 2 minut, czekasz i komentujesz, co sie dzieje,
- jesli trwa dluzej, pokazujesz przygotowany kod awaryjny i mowisz: "AI jeszcze mysli, a my uzyjemy wersji przygotowanej wczesniej".

Po otrzymaniu kodu:

1. kopiujesz kod do pliku `live-game.html`,
2. otwierasz plik w przegladarce,
3. sprawdzasz z dziecmi, czy widac tytul, mape, pierwszy punkt i odpowiedzi.

### 30-38 min: Gramy i testujemy

Rytm kazdego punktu:

1. Dzieci czytaja albo sluchaja tropu.
2. Klasa liczy dzialanie.
3. Wybieracie odpowiedz.
4. Ty pytasz: "Co tester powinien tu sprawdzic?".

Przy jednej odpowiedzi celowo kliknij zla opcje.

Powiedz:

> To nie blad dzieci. To test. Sprawdzamy, czy gra dobrze reaguje na pomylke.

### 38-41 min: Mini-poprawka albo mini-testowanie

Jesli gra ma drobny problem, np. za maly tekst albo niejasny komunikat, uzyj promptu naprawczego:

> Popraw gre tak, zeby tekst byl wiekszy i bardziej czytelny dla dzieci z klasy 1. Nie zmieniaj zasad gry.

Jesli gra dziala dobrze, pokaz jeden prosty test:

- klikamy zla odpowiedz,
- sprawdzamy, czy gra pozwala sprobowac jeszcze raz,
- klikamy dobra odpowiedz,
- sprawdzamy, czy odblokowuje sie kolejny trop.

Powiedz:

> Wlasnie zrobilismy test. Gdyby komputer robil takie sprawdzanie sam, to bylaby automatyzacja testow.

### 41-44 min: Na co uwazac przy AI

Powiedz:

> AI jest pomocnikiem, ale nie wszystko, co powie, musi byc prawda. Dlatego mamy zasady bezpiecznego korzystania.

4 zasady dla dzieci:

- Nie podajemy AI prywatnych informacji: adresu, telefonu, hasel ani nazwiska bez zgody doroslego.
- Sprawdzamy odpowiedzi, bo AI moze sie pomylic.
- Pytamy doroslego, jesli cos jest dziwne, straszne albo niezrozumiale.
- Uzywamy AI do dobrych rzeczy: nauki, pomyslow i tworzenia, a nie do dokuczania innym.

Krotkie porownanie:

> AI jest jak bardzo szybki pomocnik. Ale nawet szybki pomocnik potrzebuje madrego czlowieka obok.

### 44-45 min: Podsumowanie

Trzy zdania do powtorzenia:

- Programy tworzy zespol.
- Tester pomaga znalezc bledy.
- AI pomaga, ale czlowiek mysli, sprawdza i decyduje.

## Wersja 30 minut

- 0-4 min: kim jestem i detektyw od bledow,
- 4-8 min: jak powstaje gra,
- 8-13 min: AI jako pomocnik,
- 13-22 min: generujemy gre z AI,
- 22-27 min: gramy i testujemy,
- 27-29 min: zasady bezpiecznego AI,
- 29-30 min: trzy zdania do zapamietania.

## Slajdy

Rekomendowana prezentacja ma 10 slajdow:

1. Mali detektywi i AI
2. Dzis mamy trzy misje
3. Moja praca: detektyw od bledow
4. Jak powstaje gra
5. Co sprawdza tester
6. Automatyzacja: komputer powtarza test
7. AI jako pomocnik
8. Prompt zamienia pomysl w gre
9. Gramy i testujemy
10. Na co uwazac przy AI
11. Co zapamietujemy

## Materialy do przygotowania

- prezentacja z tego repozytorium,
- prompt HTML z `ai-prompts.md`,
- pusty plik albo edytor do wklejenia kodu,
- awaryjna kopia gry,
- gotowy mini-scenariusz z `ready-mini-case.md`,
- plan awaryjny z `backup-plan.md`.
