# Logika aplikacji

Niniejsza dokumentacja opisuje architekturę, klasy oraz logikę aplikacji stworzonej w ramach projektu.

## 1. Architektura Systemu
Projekt został podzielony na trzy główne moduły logiczne, co zapewnia separację logiki biznesowej od prezentacji danych:

* **backend (Biblioteka Statyczna):** Serce systemu. Zawiera całą logikę obliczeniową, definicje roślin, obsługę czujników oraz algorytmy sterowania. Jest niezależny od interfejsu użytkownika.
* **kwaitek (Aplikacja Konsolowa):** Moduł testowy i sterujący. Służy do interakcji z użytkownikiem za pomocą konsoli systemowej.
* **frontend (Projekt Qt):** Moduł interfejsu graficznego (GUI). Pozwala na wizualizację stanu roślin w formie okienkowej (obecnie w fazie konfiguracji).

## 2. Dokumentacja Klas

### TGatunek
Klasa pełniąca rolę bazy wiedzy o wymaganiach konkretnych roślin.
* **Dane:** Nazwa gatunku, minimalna wymagana wilgotność, docelowa temperatura.
* **Baza danych:** Przechowuje statyczną listę predefiniowanych gatunków (np. Kaktus, Paproć, Monstera).
* **Logika:** Posiada statyczną funkcję `znajdzPoNazwie', która zwraca obiekt gatunku lub rzuca wyjątek `std::invalid_argument`, jeśli gatunek nie jest obsługiwany.

### TDoniczka
Reprezentuje fizyczną jednostkę, w której rośnie roślina.
* **Dane:** Nazwa własna doniczki, przypisany gatunek, aktualna wilgotność (symulowana).
* **Rejestr:** Klasa posiada statyczny wektor `rejestrDoniczek`. Każda stworzona doniczka automatycznie dopisuje się do tej listy, co pozwala na jej późniejsze znalezienie przez pokój.
* **Temperatura:** Doniczka nie generuje własnej temperatury – pobiera ją z otoczenia (pokoju), w którym się znajduje.
* **Funkcje:** `Podlewanie()` (uzupełnia brakującą wilgotność).

### TPomieszczenie
Klasa zarządzająca grupą doniczek i kontrolująca warunki klimatyczne.
* **Dane:** Nazwa pomieszczenia, aktualna temperatura, lista wskaźników na doniczki znajdujące się wewnątrz.
* **Mechanizm dodawania:** Doniczki dodawane są za pomocą funkcji `dodajDoniczkePoNazwie`. Pokój przeszukuje globalny rejestr klasy `TDoniczka` i "wciąga" obiekt do siebie.
* **Termostat:** Najważniejsza funkcja klasy. Oblicza średnią temperaturę potrzebną wszystkim roślinom w pokoju i ustawia ją jako temperaturę pomieszczenia.

### BazaRoslin
Klasa przygotowana pod trwałe przechowywanie danych.
* **Zadanie:** Obsługa zapisu i odczytu danych z plików formatu JSON (wykorzystuje bibliotekę `json.hpp`).

## 3. Kluczowa Logika Aplikacji

### Mechanizm Rejestru Doniczek
Zamiast ręcznie przekazywać obiekty, system korzysta z wzorca rejestru. Gdy użytkownik chce dodać doniczkę do pokoju po nazwie (np. "Kaktus Marka"), klasa `TPomieszczenie` pyta klasę `TDoniczka`: "Czy masz w swojej bazie kogoś o takiej nazwie?". Jeśli tak, pokój otrzymuje wskaźnik na ten obiekt.

### Algorytm Inteligentnego Termostatu
System automatycznie dba o komfort roślin w pomieszczeniu:
1.  Pobiera docelowe temperatury od wszystkich roślin w pokoju.
2.  Wylicza średnią arytmetyczną tych wartości.
3.  Zmienia temperaturę w pokoju na wyliczoną średnią.
4.  Wymusza tę temperaturę na każdej doniczce, symulując wyrównanie temperatury otoczenia.

## 4. Obsługa Błędów
Aplikacja wykorzystuje mechanizm wyjątków (`try-catch`). W przypadku próby stworzenia doniczki z nieistniejącym gatunkiem, system przerywa proces tworzenia obiektu i wyrzuca czytelny komunikat o błędzie, co zapobiega powstawaniu "pustych" obiektów w pamięci.