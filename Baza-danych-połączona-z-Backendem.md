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