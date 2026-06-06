# 🛠️ Przebudowa bazy: Pokoje, doniczki i ustawianie temperatur

Krótkie podsumowanie ostatnich zmian na naszej gałęzi. Zrobiliśmy porządek z zarządzaniem pamięcią, zabezpieczyliśmy plik JSON i dodaliśmy obsługę temperatur dla całego systemu smart-home.

## 🌡️ 1. Ustawianie i śledzenie temperatur
System od teraz bierze pod uwagę parametry termiczne otoczenia:
* **Gatunki:** Przy tworzeniu nowego gatunku rośliny definiujemy jej **docelową temperaturę** (oraz minimalną wilgotność), w jakiej powinna przebywać.
* **Pokoje:** Każde nowo utworzone pomieszczenie dostaje swoją **temperaturę początkową**.
Dzięki temu w przyszłości łatwo porównamy, czy warunki w danym pokoju (np. w Sypialni gdzie jest 19°C) są odpowiednie dla przypisanej do niego doniczki.

## 🧠 2. Nowy system pamięci (Koniec crashy)
Wyrzuciliśmy płaskie listy i zrobiliśmy wszystko na wskaźnikach (z użyciem operatora `new`). 
* Obiekty nie zmieniają już swojego adresu w pamięci, więc program przestał się wywalać (błąd `abort`) przy dodawaniu nowych roślin. 
* Załataliśmy wycieki pamięci dodając destruktor czyszczący RAM przy wyjściu z programu.

## 🗄️ 3. Zabezpieczenie plików JSON
Program wywalał się, kiedy próbował wczytać pokój, w którym nie było żadnych doniczek. 
* **Fix pustych pokoi:** Zabezpieczyliśmy to – przy zapisie program sam wymusza utworzenie pustej listy, a przy wczytywaniu sprawdza, czy klucz w ogóle istnieje.
* **Zasada UTF-8:** Kategorycznie **nie używamy polskich znaków** w konsoli (np. wpisujemy `Mieta`, a nie `Mięta`). Ogonki psują bibliotekę JSON i blokują program.

## 🪴 4. Logika przypisywania doniczek
Pokój sam teraz potrafi zarządzać przestrzenią. Używamy prostych komend, żeby "wstawić" doniczkę do pokoju, "usunąć" ją stamtąd, albo wygenerować szybki raport w konsoli pokazujący, co aktualnie tam stoi.

## 🎛️ 5. Interaktywne menu z klawiatury
Wywaliliśmy dodawanie roślin "na sztywno" w kodzie. Od teraz mamy w konsoli pętlę z 7 głównymi komendami, które po prostu wpisujemy z klawiatury (np. `1` żeby dodać gatunek, `4` żeby przypisać doniczkę do pokoju, `6` żeby sprawdzić stan pokoju). 
Każda akcja w menu **natychmiast nadpisuje plik bazy danych**, więc nasze zmiany są w 100% bezpieczne nawet przy nagłym zamknięciu.