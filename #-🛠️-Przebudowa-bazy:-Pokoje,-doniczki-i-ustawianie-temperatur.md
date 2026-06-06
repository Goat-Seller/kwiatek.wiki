Poniższa dokumentacja podsumowuje kluczowe zmiany wprowadzone w silniku naszej aplikacji. Głównym celem było stworzenie w pełni relacyjnej bazy danych z zapisem do pliku `.json`, wyeliminowanie błędów pamięci oraz zbudowanie interaktywnego panelu sterowania.

## 🧠 1. Nowa architektura pamięci (Wskaźniki)
Aby zapobiec krytycznym błędom pamięci (tzw. *Pointer Invalidation*), które powodowały crashowanie aplikacji (`abort()`) podczas dodawania nowych roślin, zmieniliśmy całkowicie sposób zarządzania pamięcią:
* **Wektory wskaźników:** Listy w klasie `BazaRoslin` przechowują teraz wskaźniki (`std::vector<TGatunek*>`, `std::vector<TDoniczka*>`, `std::vector<TPomieszczenie*>`), a nie kopie obiektów.
* **Twarda alokacja:** Tworzenie nowych obiektów odbywa się za pomocą operatora `new`, co daje im stały i niezmienny adres na stercie (heap).
* **Destruktor:** Dodano `~BazaRoslin()`, który sprząta pamięć przy zamykaniu programu, eliminując wycieki pamięci (memory leaks).
* **Fix Linkera:** Naprawiono błąd kompilacji `LNK2019` poprzez dopisanie logiki `TDoniczka::znajdzDoniczke` oraz twardej deklaracji statycznego wektora `rejestrDoniczek`.

## 🗄️ 2. Obsługa bazy JSON (Relacje i Edge Case'y)
System zapisu i odczytu (`nlohmann::json`) obsługuje teraz pełne relacje: Pokoje zawierają listę Doniczek, a Doniczki odwołują się do wspólnych definicji Gatunków.
* **Odporność na "puste pokoje":** Naprawiono błąd `Assertion failed`. System przy zapisie wymusza tworzenie pustej tablicy (nawet jeśli nie ma w niej kwiatków: `temp["doniczki"] = json::array();`), a przy wczytywaniu aplikacja weryfikuje bezpieczeństwo klucza (`if (p.contains("doniczki"))`).
* **Standard UTF-8:** Aplikacja akceptuje wyłącznie nowoczesny format UTF-8. **Zasada inżynierska zespołu:** W nazwach zmiennych i tworzonych obiektów (kwiatków, pokoi) kategorycznie **nie używamy polskich znaków** (np. wpisujemy *Mieta*, a nie *Mięta*). Unikamy w ten sposób wyjątków i zacinania się biblioteki JSON.

## 🪴 3. Dynamiczne zarządzanie przestrzenią
Klasa `TPomieszczenie` zyskała nowe narzędzia do zarządzania swoimi doniczkami:
* `dodajDoniczkePoNazwie(string nazwa)` – przypina wskaźnik doniczki do danego pokoju.
* `usunDoniczkePoNazwie(string nazwa)` – bezpiecznie usuwa powiązanie wskaźnika z pokoju.
* `wyswietlZawartosc()` – generuje szczegółowy, czytelny raport pokoju w konsoli.

## 🎛️ 4. Interaktywny Panel Sterowania
Kod testowy z obiektami "na sztywno" w `Main.cpp` został zastąpiony w pełni interaktywnym menu tekstowym, opartym na pętli `while` i komendach wejściowych `std::cin`.
Dostępne akcje pozwalają na dodawanie gatunków, pokoi oraz doniczek z poziomu klawiatury. Każda poprawnie wykonana akcja wykonuje **natychmiastowy zrzut zmienionych danych do pliku JSON**, co skutecznie zabezpiecza stan systemu na wypadek awarii zasilania.