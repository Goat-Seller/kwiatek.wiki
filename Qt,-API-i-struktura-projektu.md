# Architektura integracji warstwy logicznej (C++) z interfejsem użytkownika (Qt/QML)

## 1. Topologia warstw i przepływ sterowania (Flow aplikacji)

System został podzielony na trzy główne komponenty komunikujące się jednokierunkowo, co minimalizuje sprzężenie kodu.

### A. Backend: Abstrakcja Logiki (Czysty C++)
Klasy takie jak `TDoniczka` i `TGatunek` operują wyłącznie w domenie standardowej biblioteki C++ (`<string>`, wektory). Hermetyzuje ona stan obiektu oraz logikę proceduralną.
Backend jest niezależny od pozostałych części kodu więc może być kompilowany osobno jako biblioteka statyczna.

### B. Middleware: Warstwa Adaptacyjna
Obiekty typu `DoniczkaWrapper` dziedziczą po `QObject` i pełni rolę pomostu pomiędzy systemem meta-obiektów Qt (MOC) a natywnym obiektem C++.
* **Kompozycja:** Wrapper przechowuje wskaźnik na instancję klasy bazowej `TDoniczka* m_doniczka`.
* **Ekspozycja metod (Q_INVOKABLE):** Metody takie jak `podlej()` lub `aktualizujCzujniki()` są rejestrowane w systemie meta-obiektów, co pozwala na ich asynchroniczne wywoływanie bezpośrednio z silnika JavaScript/QML.
* **Hermetyzacja właściwości (Q_PROPERTY):** Makro to definiuje interfejs odczytu (np. `READ getWilgotnosc`) oraz mechanizm notyfikacji (`NOTIFY wilgotnoscChanged`) wymagany do prawidłowego działania reaktywnych interfejsów QML.

### C. Frontend: Warstwa Prezentacji (QML)
Plik `main.qml` deklaruje interfejs graficzny. Parametry wyświetlania są dynamicznie bindowane (ang. *property binding*) z eksponowanymi zmiennymi kontrolera (np. `text: "Wilgotność: " + DoniczkaController.aktualnaWilgotnosc + "%"`).

---

## 2. Inicjalizacja i wstrzykiwanie zależności (Dependency Injection)

W cyklu życia aplikacji (zdefiniowanym w `Main.cpp`), proces integracji przebiega następująco:
1. **Instancjacja statyczna:** Tworzony jest obiekt domeny `TDoniczka`.
2. **Deklaracja Wrappera:** Instancja bazowa jest przekazywana do konstruktora `DoniczkaWrapper` poprzez wskaźnik.
3. **Rejestracja w kontekście:** Za pomocą metody `engine.rootContext()->setContextProperty("DoniczkaController", &uiDoniczka);`, obiekt wrappera jest wstrzykiwany globalnie do maszyny stanów QML pod stałym identyfikatorem. 

## 3. Mechanizm obustronnej komunikacji

### Przepływ QML -> C++ (Wyzwalanie akcji)
1. Użytkownik inicjuje interakcję z komponentem UI (np. kliknięcie `Button` powoduje wywołanie zdarzenia `onClicked`).
2. Silnik QML asynchronicznie wywołuje metodę oznaczoną jako `Q_INVOKABLE`: `DoniczkaController.podlej()`.
3. W ciele tej metody we Wrapperze, następuje wywołanie funkcji czystego C++ na wskaźniku: `m_doniczka->Podlewanie()`.

### Przepływ C++ -> QML (Propagacja stanu)
1. Metoda natywna modyfikuje zmienne wewnątrz klasy `TDoniczka`.
2. Natychmiast po wykonaniu logiki C++, Wrapper emituje sygnał Qt: `emit wilgotnoscChanged();`.
3. Silnik QML, nasłuchujący tego sygnału ze względu na powiązanie typu *property binding*, automatycznie odpytuje metodę `getWilgotnosc()` (zdefiniowaną w `Q_PROPERTY`) i odświeża wyrenderowane węzły graficzne (np. uaktualnia element `Text`).

## Podsumowanie
Powyższa architektura spełnia rygorystyczne normy projektowania oprogramowania inżynierskiego. Separacja intefejsu od algorytmiki znacząco ułatwia procedury testowania jednostkowego domeny, co jest kluczowe w pracy czy podczas późniejszego modelowania np. zamkniętych pętli sprzężenia zwrotnego dla elementów wykonawczych.