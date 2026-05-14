# Moduł Bazy Danych i Zarządzania Roślinami (Backend)

## Cel modułu
Celem tej części projektu było stworzenie elastycznego i trwałego systemu przechowywania danych o roślinach. System pozwala na odczyt wymagań poszczególnych gatunków, symulację nawadniania oraz trwały zapis informacji o czasie ostatniego podlania. Został zaprojektowany w sposób umożliwiający łatwą integrację z obiektami reprezentującymi fizyczne doniczki (klasa `TDoniczka`).

## Wykorzystane elementy
* **Język:** C++
* **Format danych:** JSON (JavaScript Object Notation)
* **Biblioteka zewnętrzna:** `nlohmann/json`
* **Zarządzanie czasem:** Standardowa biblioteka `<ctime>` do pobierania czasu systemowego.

## Struktura plików
Moduł został zrealizowany w podejściu obiektowym i podzielony na następujące pliki:
1. **`BazaRoslin.h`** – plik nagłówkowy zawierający definicję struktury `Roslina` oraz deklarację klasy `BazaRoslin` zarządzającej wektorem roślin w pamięci RAM.
2. **`BazaRoslin.cpp`** – plik źródłowy z implementacją logiki odczytu/zapisu plików, pobierania czasu oraz obsługi tekstowego interfejsu użytkownika.
3. **`baza.json`** – plik bazy danych przechowujący kluczowe parametry (min. wilgotność, tolerancję, czas pracy pompy wodnej oraz czas ostatniego podlania).

## Struktura danych (JSON)
Dane przechowywane są w łatwym do edycji formacie tekstowym, co umożliwia modyfikację parametrów bez konieczności ponownej kompilacji kodu. Przykładowy wpis dla jednej rośliny wygląda następująco:

```json
{
  "id": "cactus_04",
  "nazwa": "Kaktus",
  "wilgotnosc_min": 20,
  "tolerancja": 5,
  "czas_podlewania_s": 1,
  "ostatnie_podlanie": "2026-05-14 08:40"
}
```

## ⚙️ Interfejs i Komendy (Panel Sterowania)
Z poziomu konsoli użytkownik ma dostęp do interfejsu, który w pętli obsługuje następujące komendy wpisywane ze standardowego wejścia:

* **`lista`** – Wyświetla wszystkie dostępne w bazie rośliny wraz z ich unikalnymi identyfikatorami.
* **`info <id>`** – Wypisuje szczegółowe parametry wybranej rośliny, włączając w to datę i godzinę ostatniego podlania.
* **`podlej <id>`** – Symuluje uruchomienie pompy wodnej na określony dla danego gatunku czas. Odczytuje aktualny czas systemowy komputera i nadpisuje go w obiekcie jako czas podlania.
* **`wyjscie`** – Bezpieczne zakończenie działania programu. Automatycznie wywołuje funkcję zapisu (`zapiszDoPliku()`), nadpisując plik `baza.json` nowymi danymi, co zapewnia pełną persystencję (trwałość) danych po restarcie aplikacji.


## Przykładowe działanie programu w konsoli 

<img width="578" height="580" alt="image" src="https://github.com/user-attachments/assets/e35bef98-f10e-4358-8560-a647da7a19ba" />
