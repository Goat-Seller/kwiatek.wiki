Krótkie podsumowanie tego, co pozmienialiśmy w kodzie. Zrobiliśmy porządek z zarządzaniem pamięcią i poprawiliśmy zapis do JSON-a, dzięki czemu program działa stabilnie, ogarnia relacje między obiektami i przestał się crashować.

## 🧠 1. Nowy system pamięci (Wskaźniki)
Zamiast wrzucać całe obiekty do list (co powodowało błędy typu `abort()` przy dodawaniu nowych roślin), przeszliśmy w pełni na wskaźniki.
* **Listy na wskaźnikach:** Nasze wektory w klasie `BazaRoslin` trzymają teraz same adresy w pamięci (np. `std::vector<TDoniczka*>`).
* **Operator new:** Tworzymy obiekty za pomocą `new`. Dzięki temu mają swoje stałe miejsce w pamięci i wektor ich przypadkiem nie nadpisze.
* **Czyszczenie pamięci:** Żeby nie było wycieków, dodaliśmy destruktor `~BazaRoslin()`, który usuwa obiekty z pamięci RAM przy zamykaniu programu.
* Załataliśmy też błąd z linkerem (`LNK2019`) dorzucając brakujące ciało funkcji i deklarację dla `rejestrDoniczek`.

## 🗄️ 2. Zapis i odczyt z pliku JSON
System korzysta z biblioteki `nlohmann::json` i w końcu ogarnia, że obiekty są ze sobą powiązane (doniczka "wie", jakiego jest gatunku, a pokój "wie", jakie ma doniczki).
* **Naprawa pustych pokoi:** Program wywalał się (błąd `Assertion failed`), kiedy próbowaliśmy odczytać pokój, w którym nie było żadnych roślin. Teraz przy zapisie program sam wymusza wstawienie pustych nawiasów `[]` do pliku, a przy odczycie najpierw sprawdza, czy klucz w ogóle istnieje.
* **Brak polskich znaków:** Ważna zasada na przyszłość (zwłaszcza przy spinaniu z mikrokontrolerami) – kategorycznie nie używamy polskich znaków w nazwach wpisywanych do konsoli (np. wpisujemy *Mieta*, a nie *Mięta*). Nasza konsola Windowsa gryzie się z biblioteką JSON (która wymaga czystego UTF-8) i program się od tego zawiesza.

## 🪴 3. Zarządzanie roślinami w pokojach
Dodaliśmy do klasy `TPomieszczenie` proste funkcje, żeby pokój sam zarządzał tym, co w nim stoi:
* `dodajDoniczkePoNazwie()` – wstawia doniczkę do pokoju.
* `usunDoniczkePoNazwie()` – wyrzuca doniczkę z pokoju.
* `wyswietlZawartosc()` – wyrzuca w konsoli fajne, czytelne podsumowanie tego, jakie kwiatki stoją w danym pomieszczeniu.

## 🎛️ 4. Menu w konsoli (Panel Sterowania)
Wywaliliśmy rośliny dodane "na sztywno" w pliku `Main.cpp`. Zamiast tego zrobiliśmy prostą pętlę w konsoli.
Teraz po odpaleniu programu mamy zwykłe menu tekstowe, w którym z klawiatury możemy dodawać gatunki, tworzyć pokoje i stawiać w nich doniczki. Co najważniejsze, po każdej komendzie program **od razu nadpisuje plik `.json`**, więc nawet jak wyłączymy go "z palca", żadne dane nam nie uciekną.