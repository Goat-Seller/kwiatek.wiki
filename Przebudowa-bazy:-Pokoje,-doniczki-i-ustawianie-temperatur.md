# 🛠️ Przebudowa bazy: Pokoje, doniczki i ustawianie temperatur

## 🌡️ 1. Ustawianie i śledzenie temperatur
System od teraz bierze pod uwagę parametry termiczne otoczenia:
* **Gatunki:** Przy tworzeniu nowego gatunku rośliny definiujemy jej **docelową temperaturę oraz minimalną wilgotność**, w jakiej powinna przebywać.
* **Pokoje:** Każde nowo utworzone pomieszczenie dostaje swoją **temperaturę początkową**.
Dzięki temu w przyszłości łatwo porównamy, czy warunki w danym pokoju (np. w Sypialni gdzie jest 19°C) są odpowiednie dla przypisanej do niego doniczki.

## 🧠 2. Nowy system pamięci
Wyrzuciliśmy płaskie listy i zrobiliśmy wszystko na wskaźnikach (z użyciem operatora `new`). 
**Problem i rozwiązanie:** Zwykłe wektory przy braku pojemności przenosiły obiekty w inne miejsce w pamięci, co psuło stare adresy i awaryjnie wyłączało aplikację. Użyliśmy twardej alokacji, dzięki czemu obiekty mają stałe miejsce na stercie, a wektor przechowuje jedynie ich niezmienne wskaźniki.
* Obiekty nie zmieniają już swojego adresu w pamięci, więc program przestał się wywalać (błąd `abort`) przy dodawaniu nowych roślin. 
* Załataliśmy wycieki pamięci dodając destruktor czyszczący RAM przy wyjściu z programu.

## 🗄️ 3. Zabezpieczenie plików JSON i wygląd bazy
Program wywalał się, kiedy próbował wczytać pokój, w którym nie było żadnych doniczek. 
* **Fix pustych pokoi:** Zabezpieczyliśmy to – przy zapisie program sam wymusza utworzenie pustej listy, a przy wczytywaniu sprawdza, czy klucz w ogóle istnieje.
* **Zasada UTF-8:** Kategorycznie **nie używamy polskich znaków** w konsoli (np. wpisujemy `Mieta`, a nie `Mięta`). Ogonki psują bibliotekę JSON i blokują program.

**Tak wygląda struktura naszego pliku z bazą danych:**

<img width="479" height="643" alt="image" src="https://github.com/user-attachments/assets/537236b3-5ccd-4374-9848-edfdba17ca23" />

## 🪴 4. Logika przypisywania doniczek
Pokój sam teraz potrafi zarządzać przestrzenią. Używamy prostych komend, żeby "wstawić" doniczkę do pokoju, "usunąć" ją stamtąd, albo wygenerować szybki raport w konsoli pokazujący, co aktualnie tam stoi.

## 🎛️ 5. Interaktywne menu z klawiatury
Wywaliliśmy dodawanie roślin "na sztywno" w kodzie. Od teraz mamy w konsoli pętlę z 7 głównymi komendami, które po prostu wpisujemy z klawiatury (np. `1` żeby dodać gatunek, `4` żeby przypisać doniczkę do pokoju, `6` żeby sprawdzić stan pokoju). 
Każda akcja w menu **natychmiast nadpisuje plik bazy danych**, więc nasze zmiany są w 100% bezpieczne nawet przy nagłym zamknięciu.

**Lista dostępnych komend w systemie:**
1. **`dodaj_gatunek`** – Tworzy nowy wzorzec rośliny z przypisanymi parametrami.
2. **`dodaj_pokoj`** – Tworzy pomieszczenie z określoną temperaturą.
3. **`dodaj_doniczke`** – Tworzy nową doniczkę i paruje ją z istniejącym gatunkiem.
4. **`przypisz_doniczke`** – Wstawia fizycznie doniczkę do wybranego pokoju.
5. **`usun_z_pokoju`** – Usuwa doniczkę z danego pomieszczenia.
6. **`info_pokoj`** – Zwraca raport o pokoju (temperatura i obecne w nim doniczki).
7. **`wyjscie`** – Zapisuje wszystko do pliku i zamyka system.