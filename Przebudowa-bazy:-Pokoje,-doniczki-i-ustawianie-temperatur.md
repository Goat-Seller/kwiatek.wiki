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
```json
{
    "system_info": {
        "ostatnia_aktualizacja": "2026-06-09 09:00:00"
    },
    "gatunki": [
        {
            "nazwa": "fikus",
            "min_wilgotnosc": 45.0,
            "temp_docelowa": 20.0
        }
    ],
    "doniczki": [
        {
            "nazwa_doniczki": "fikus_tv",
            "gatunek": "fikus",
            "aktualna_wilgotnosc": 26.1,
            "ostatnie_podlanie": "2026-06-05 15:39:10"
        }
    ],
    "pomieszczenia": [
        {
            "nazwa_pomieszczenia": "salon",
            "temperatura": 20.0,
            "doniczki": [
                "fikus_tv"
            ]
        }
    ]
}
```
## 🪴 4. Logika przypisywania doniczek
Pokój sam teraz potrafi zarządzać przestrzenią. Używamy prostych komend, żeby "wstawić" doniczkę do pokoju, "usunąć" ją stamtąd, albo wygenerować szybki raport w konsoli pokazujący, co aktualnie tam stoi.

## 🎛️ 5. Interaktywne menu z klawiatury
Wywaliliśmy dodawanie roślin "na sztywno" w kodzie. Od teraz mamy w konsoli pętlę z 12 głównymi komendami, które po prostu wpisujemy z klawiatury. Każda akcja w menu **natychmiast nadpisuje plik bazy danych**, więc nasze zmiany są w 100% bezpieczne nawet przy nagłym zamknięciu.

**Lista dostępnych komend w systemie:**
1. **`dodaj_gatunek`** – Tworzy nowy wzorzec rośliny z przypisanymi parametrami.
2. **`dodaj_doniczke`** – Tworzy nową doniczkę i paruje ją z istniejącym gatunkiem.
3. **`usun_doniczke`** – Całkowicie usuwa fizyczną doniczkę z bazy danych.
4. **`status_doniczki`** – Wyświetla szczegóły konkretnej rośliny (w tym status podlewania).
5. **`dodaj_pokoj`** – Tworzy nowe pomieszczenie z określoną temperaturą początkową.
6. **`usun_pokoj`** – Trwale usuwa pomieszczenie z systemu.
7. **`przypisz_doniczke`** – Wstawia fizycznie doniczkę do wybranego pokoju.
8. **`usun_z_pokoju`** – Usuwa doniczkę z danego pomieszczenia.
9. **`info_pokoj`** – Zwraca raport o pokoju (temperatura i obecne w nim doniczki).
10. **`podlej`** – Aktualizuje datę/status nawodnienia dla wybranej doniczki.
11. **`reguluj_termostat`** – Zmienia zadaną temperaturę w konkretnym pomieszczeniu.
12. **`wyjscie`** – Zapisuje wszystko do pliku, czyści pamięć i zamyka system.

## 🛡️ 6. Walidacja danych wejściowych (Odporność na błędy)
Wprowadziliśmy mechanizmy zabezpieczające przed błędami przy ręcznym wpisywaniu parametrów (takich jak temperatura i wilgotność):
* **Blokada znaków tekstowych:** System automatycznie wyłapuje sytuacje, w których zamiast liczby wpisano litery lub ciąg znaków.
* **Ponowienie próby:** W przypadku podania błędnych danych program nie crashuje, lecz informuje o błędzie i prosi o ponowne wpisanie wartości.
* **Wymuszony format:** Wymagamy precyzyjnego formatu wejściowego. Parametry klimatyczne muszą być podane jako liczba zmiennoprzecinkowa z jednym miejscem po kropce (np. `10.2`).

## ⚙️ 7. Klasa BazaRoslin (Główny silnik systemu)
Plik `BazaRoslin.cpp` pełni rolę centralnego zarządcy całej aplikacji. Odpowiada za bezpośrednią komunikację między obiektami w pamięci RAM a plikiem JSON:
* **Automatyczna synchronizacja:** Każda zmiana w systemie (np. funkcje `dodaj...` oraz `usun...`) automatycznie na samym końcu wywołuje metodę `zapiszDoPliku()`, co gwarantuje pełne bezpieczeństwo danych.
* **Odbudowywanie relacji:** Funkcja `wczytajZPliku()` nie tylko czyta suchy tekst, ale w locie od nowa "zszywa" wskaźniki – łączy wczytane doniczki z odpowiednimi gatunkami oraz umieszcza je z powrotem we właściwych pokojach.
* **Głębokie usuwanie:** Metody takie jak `usunDoniczkeZSystemu()` dbają o to, żeby usunięcie rośliny najpierw wypięło ją z przypisanego pokoju, a dopiero potem fizycznie zniszczyło z pamięci i pliku, całkowicie zapobiegając powstawaniu martwych wskaźników.