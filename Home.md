# Założenia Projektowe - Inteligentny System Monitorowania Roślin

## 1. Opis Projektu
Projekt ma na celu stworzenie zintegrowanego systemu (aplikacji) do zarządzania uprawą roślin wewnątrz pomieszczeń. System pozwala na monitorowanie kluczowych parametrów życiowych roślin, automatyzację podstawowych procesów pielęgnacyjnych oraz analizę danych historycznych.

## 2. Wymagania Funkcjonalne

### 2.1. Zarządzanie Zasobami
* **Dodawanie jednostek**: Możliwość wprowadzania do systemu nowych roślin wraz z przypisanymi do nich doniczkami.
* **Identyfikacja**: Każda roślina i doniczka powinny posiadać swoje unikalne identyfikatory lub nazwy.

### 2.2. Monitoring i Wizualizacja
* **Parametry czasu rzeczywistego**: Wyświetlanie aktualnych wartości:
    * Temperatury otoczenia.
    * Wilgotności otoczenia.
    * Wilgotności gleby dla każdej rośliny.
* **Interfejs Graficzny (GUI)**: Czytelna prezentacja danych w oknie aplikacji, zapewniająca intuicyjną nawigację.

### 2.3. Sterowanie i Automatyzacja
* **System nawadniania**: Możliwość zainicjowania procesu podlewania rośliny do momentu osiągnięcia zdefiniowanego poziomu wilgotności gleby.
* **Regulacja temperatury**: Funkcja pozwalająca na zmianę temperatury otoczenia (symulacja sterowania termostatem).

### 2.4. Interfejs Programistyczny (API)
* **Obsługa komend**: Możliwość sterowania systemem poprzez wpisywanie komend tekstowych wywołujących określone funkcjonalności (np. `water_plant(id, level)`, `set_temp(value)`).

## 3. Wymagania Techniczne i Przechowywanie Danych (opcjonalne)

### 3.1. Persystencja Stanu
* **Zapis do pliku**: Aktualny stan aplikacji (lista roślin, parametry, ustawienia) musi być przechowywany w zewnętrznym pliku (np. JSON, CSV lub XML).
* **Ciągłość pracy**: Po ponownym uruchomieniu aplikacja powinna wczytać ostatnio zapisany stan.

### 3.2. Analityka i Raportowanie
* **Wykresy czasowe**: Generowanie wykresów prezentujących zmiany parametrów w funkcji czasu:
    * Zmienność wilgotności gleby.
    * Zmienność temperatury otoczenia.
    * Zmienność wilgotności otoczenia.

## 4. Architektura Systemu (Logika)
System powinien być podzielony na warstwę logiki biznesowej (zarządzanie stanem i obliczenia), warstwę dostępu do danych (zapis/odczyt z pliku) oraz warstwę prezentacji (GUI i konsola API).